> Tradução para o português do Brasil de [docs/devices/hisense-70v1f-s-nova72691-android9.md](../../devices/hisense-70v1f-s-nova72691-android9.md). Em caso de divergência, prevalece a página em inglês.

# Hisense VIDAA_TV / NOVA72691 (70V1F-S, Android 9): o launcher original segura o HOME e a inicialização

Nota observada pelo dono, medida em 2026-10-28/29. O fluxo sem root do CleanYourTV **não consegue** assumir
o HOME neste aparelho. Esta nota é propositalmente longa: os modos de falha neste firmware não são óbvios, e
a maioria deles parece que "a ferramenta está quebrada" quando na verdade é o firmware que se recusa a
deixar uma janela de terceiros virar a tela inicial.

Tudo abaixo foi reproduzido com a TV na bancada, ADB por TCP e um controle físico para as checagens de
teclas. Os comandos podem ser copiados e colados. Nada aqui precisa de root.

---

## 1. Aparelho

| Campo | Valor observado |
|---|---|
| Modelo / device Android | `VIDAA_TV` / `NOVA72691` |
| Modelo de varejo | 70V1F-S (BOM 0008) |
| Android / API | 9 / 28 |
| Fingerprint da build | `Hisense/VIDAA_TV/NOVA72691:9/PPR2.180905.006.A1/04.02.60.03:user/release-keys` |
| Versão de software da TV | 04.02.60.03 |
| Patch de segurança | 2021-01-05 |
| SoC / ABI | Novatek n62020 (NT72691) / somente `armeabi-v7a` (32 bits) |
| Kernel | `4.9.118+` #1, compilado em 2024-02-20 |
| SELinux | `ro.boot.selinux=permissive` (permissivo em tempo de execução) |
| ADB | `ro.adb.secure=1`, `persist.adb.tcp.port=5555`, o dono aceitou o aviso |
| Launcher original | `com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity` (聚好看), prioridade HOME 50 |

---

## 2. Resumo para quem vier depois neste firmware

1. **Não é possível assumir o HOME sem root.** Nem com `set-home-activity`, nem com prioridade de
   intent-filter, nem com o ponteiro de configurações do fabricante, nem com um guarda de acessibilidade.
   Mantenha o launcher original e dê ao usuário uma entrada secundária (um ícone de app na tela inicial
   original, um atalho por tecla do controle ou um mapeamento no estilo "fonte de sinal").
2. **Não desative `com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity`.** Isso não libera o HOME;
   remove a única janela que a sequência de inicialização aceita desenhar, e a TV nunca termina de
   inicializar. Não há caminho de volta sem root.
3. **Um guarda de acessibilidade não vai salvar você aqui.** Ele se vincula, mas este firmware nunca entrega
   a ele os eventos de janela do launcher original (§3).
4. **Uma pista não testada**: a propriedade do fabricante `persist.vt.use_home_pkg` é relatada como
   funcional em aparelhos Hisense com Android 11 nas notas do aerial-tv. Ela não foi testada nesta build
   Android 9 (§5).

---

## 3. Sem root: o que foi tentado e o que realmente aconteceu

| # | Tentativa | Comando | Resultado |
|---|---|---|---|
| 1 | Ler os candidatos a HOME | `cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME` | Launcher original `priority=50`; HOME de terceiros `priority=0` |
| 2 | Escolher uma tela inicial substituta | `cmd package set-home-activity --user 0 <launcher>/.MainActivity` | Mostra `Success`; **sem efeito**. `package-restrictions.xml` só ganha `always="false"`; o HOME continua abrindo o launcher original |
| 3 | Ponteiro "pacote de inicialização personalizado" do fabricante | `settings put system settings_startup_source_custom_pkg_key <launcher>` (e `startup_source_is_custom` já estava em `1`) | **Sem efeito** após duas reinicializações pré-configuradas; a inicialização ainda resolveu para o launcher original |
| 4 | Remover o launcher original do conjunto de candidatos | `pm disable --user 0 com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity` | A tecla HOME para de funcionar **e** a inicialização nunca termina (veja §4) |
| 5 | Deixar o sistema resolver outra tela inicial embutida | `pm enable com.android.settings` (ativa `.FallbackHome`) + desativar o componente original | A inicialização resolve para `FallbackHome`, mas ele se força a encerrar em loop e a inicialização ainda nunca termina |
| 6 | Guarda de acessibilidade | serviço de acessibilidade de terceiros observando `TYPE_WINDOW_STATE_CHANGED` | O serviço se vincula, mas **nenhum evento de janela chega** para o launcher original |
| 7 | Injetar HOME para testar o comportamento | `input keyevent 3` | **Engolido pelo firmware.** Nenhum `START` aparece no logcat, com o componente original ativado ou desativado — o comportamento da tecla só pode ser checado com o controle físico |

### Por que os caminhos sem root falham (mecanismos)

- **Limite de prioridade.** O firmware reescreve os filtros HOME de terceiros para prioridade 0; o launcher
  original fica em 50, então a resolução simples nunca chega a um substituto.
- **A activity preferida é gravada como não fixa.** `set-home-activity` produz uma entrada `always="false"`,
  que não se sobrepõe à comparação de prioridade.
- **O ponteiro do fabricante é só registro.** `settings_startup_source_custom_pkg_key` fica no namespace
  `system` e não mudou o launcher de inicialização em duas reinicializações controladas.
- **Sem eventos de janela para serviços de terceiros.** Mesmo comportamento do relato do Vidda C1S em
  [pengchujin/aerial-tv#545](https://github.com/pengchujin/aerial-tv/pull/545): o guarda se vincula, mas
  nunca vê o `TYPE_WINDOW_STATE_CHANGED` do launcher original, então não consegue voltar para a frente.

---

## 4. Por que a TV trava quando o componente do launcher original é desativado

Esta é a nota de segurança mais importante deste arquivo.

A inicialização normal emite um início de HOME **implícito**:

```console
I ActivityManager: START u0 {act=android.intent.action.MAIN cat=[android.intent.category.HOME]
  flg=0x10000100 cmp=com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity} from uid 0
```

Com a `LauncherActivity` original desativada, **nenhum início de HOME é emitido**. Nenhuma janela de
aplicativo é desenhada, a animação de inicialização nunca recebe o primeiro quadro, e `sys.boot_completed`
continua vazio. Medido duas vezes, em duas inicializações, com amostragem a cada 15 s durante quatro
minutos: todas as amostras vazias.

Não é que "não exista uma activity de tela inicial" — é que "nada desenhou um quadro". Prova: ativar o
`com.android.settings/.FallbackHome` do sistema faz a inicialização emitir

```console
START u0 {act=android.intent.action.MAIN cat=[android.intent.category.HOME]
  flg=0x10000100 cmp=com.android.settings/.FallbackHome} from uid 0
```

ou seja, o caminho de inicialização resolve o intent HOME; o `FallbackHome` simplesmente não tem uma tela
inicial de verdade por trás, se força a encerrar e é reiniciado para sempre.

Desbrickar esse estado não é possível sem root: o componente precisa ser ativado de novo, e o único jeito
de fazer isso de fora da interface é um shell privilegiado. Trate como uma porta de mão única e não a abra.

---

## 5. Notas de campo / armadilhas

1. **Nunca desative o componente do launcher original** (§4). Esta é a única mudança que quebra a sequência
   de inicialização sem corromper nada, e não é recuperável sem root.
2. **`input keyevent 3` é engolido** neste firmware; verifique o HOME com o controle, não com o adb.
3. **O `adbd` mora em `/system`** (`/system/bin/adbd`; `/sbin` só tem `charger`, `ueventd`, `watchdogd`).
   Qualquer coisa que impeça a montagem de `/system` também remove o ADB, então trate `/system` como
   território somente leitura.
4. **Espere que o launcher original desenhe primeiro em toda inicialização.** Ele é o dono do primeiro
   quadro; qualquer substituto precisa ser trazido para a frente depois, e neste firmware o app de terceiros
   só pode ser iniciado cerca de 8–10 s após `boot_completed` (até lá, `am start` informa
   `Activity class ... does not exist`).
5. **O processo do launcher original é preso por um serviço keep-alive.** `am force-stop com.jamdeo.tv.vod`
   realmente o encerra (~180–217 MB de PSS aqui), mas a TV o inicia de novo como parte da próxima
   inicialização — isso é esperado, não uma falha da limpeza.
6. **`persist.vt.use_home_pkg` (não testado aqui).** As notas do aerial-tv dizem que aparelhos Hisense com
   Android 11 / MT9653 aceitam `adb shell setprop persist.vt.use_home_pkg <launcher package>` para escolher
   o pacote da tela inicial. Isso **não foi testado** nesta build Android 9. Se existir aqui, é o único
   caminho sem root que poderia funcionar, então vale a pena verificar antes de desistir:
   ```console
   adb shell getprop persist.vt.use_home_pkg
   adb shell setprop persist.vt.use_home_pkg <your launcher package>
   ```

---

## 6. Receituário de diagnóstico

```console
# who is home, and at what priority
adb shell cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME

# what the boot actually started
adb shell logcat -b system -d | grep 'START u0' | grep -i home

# did boot finish?
adb shell getprop sys.boot_completed

# is the stock launcher's process still around?
adb shell ps -A | grep com.jamdeo.tv.vod
adb shell dumpsys meminfo com.jamdeo.tv.vod | grep -m1 TOTAL
```

---

## 7. Não avaliado

Nenhum pacote do fabricante foi avaliado para uma lista de debloat nesta sessão, e nenhum é proposto: não há
aqui evidência para desativar `com.jamdeo.tv.vod` nem para copiar listas de pacotes de outra placa Hisense.
Esta nota omite o número de série da unidade, o endereço de rede e as capturas da tela Sobre.
