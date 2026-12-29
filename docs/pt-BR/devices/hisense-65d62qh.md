> Tradução para o português do Brasil de [docs/devices/hisense-65d62qh.md](../../devices/hisense-65d62qh.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 65D62QH (China, JuUI 9): debloat e o custo de trocar o launcher

Relato de um proprietário sobre um Hisense 65D62QH do mercado chinês rodando 聚好看 JuUI 9. A lista de pacotes
testada para esta unidade está em [`examples/hisense-65d62qh/debloat.txt`](../../../examples/hisense-65d62qh/debloat.txt)
e a configuração do launcher (tela inicial) em
[`examples/hisense-65d62qh/config.json`](../../../examples/hisense-65d62qh/config.json). **Essa lista é apenas de
debloat: ela mantém o Início original `com.jamdeo.tv.vod` ativado.** A troca de launcher mais
abaixo foi testada neste mesmo aparelho como um experimento separado e *não* faz parte da lista — está aqui
porque as duas falhas que ela encontra são comportamento do firmware que nenhuma lista de pacotes consegue
contornar.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo comercial informado pelo proprietário | Hisense 65D62QH (65", 4K, Dolby Atmos / dts:X, 200 W) |
| Fabricante | `Hisense` |
| Modelo Android | `VIDAA_TV` |
| Dispositivo | `MT9653` |
| Android / API | `11` / `30` |
| Build display id | `RP1A.200720.011 release-keys` |
| Versão da interface | JuUI 9.0.10.845 |
| ABIs de aplicativos | `arm64-v8a, armeabi-v7a, armeabi` |
| `ro.adb.secure` | `0` |
| `service.adb.tcp.port` | `5555` |
| Pacotes instalados | 131 |
| Desativados de fábrica | nenhum (`pm list packages -d` estava vazio) |

Mesma plataforma e build que [`examples/vidda-mt9653/`](../../../examples/vidda-mt9653/debloat.txt) e
[`examples/hisense-e5q-pro/`](../../../examples/hisense-e5q-pro/debloat.txt) — dispositivo `MT9653`, build
`RP1A.200720.011`, namespace de pacotes `com.jamdeo.*` / `com.hisense.*`. Sem GMS e sem Play Store; a
camada de conta e loja é a JuUI (`com.hisense.hitv.*`, `com.jamdeo.tv.vod`).

Ativar a depuração USB abre a porta 5555 diretamente. **`ro.adb.secure=0` significa que a TV nunca mostra o
aviso "Allow USB debugging?": qualquer aparelho na rede local ganha um shell.** Desative a depuração quando o
trabalho terminar e confirme que a porta recusa conexões (`tools/adb-closed.py <tv ip>`).

### Acesso ADB nesta unidade

- A **chave de depuração USB também abre a porta TCP 5555**; não há uma opção separada de depuração de rede em
  que se apoiar. Desligar essa chave fecha a 5555 e o ADB USB ao mesmo tempo, então ela é a única chave
  que não deve ser mexida enquanto se trabalha na TV.
- O próprio conector USB **não** é enumerado em um PC: com a depuração USB ligada e um cabo de dados
  comprovadamente bom, `adb devices` continua vazio e o Windows não mostra nenhuma interface Android. Todas as
  sessões nesta unidade foram feitas por Wi-Fi.
- A página moderna de **Depuração sem fio (código de pareamento)** existe e o `adb pair` funciona, mas a
  porta de conexão muda a cada ativação/desativação e reinicialização, e ela não expõe a 5555 por conta
  própria. Use `adb mdns services` para ler a porta atual em vez de copiá-la da tela.
- `adb tcpip 5555` depois de uma sessão com código de pareamento é a forma mais rápida de voltar à porta 5555
  simples.

### Um mouse USB congelou a entrada uma vez, com um segundo serviço de acessibilidade rodando

Em uma configuração deste aparelho, conectar um dispositivo USB HID congelou **toda** a entrada: o vídeo
continuou tocando, mas o mouse, o teclado e o controle remoto pararam de responder, e a tela apagou no tempo
limite de tela algum tempo depois. Só um ciclo de energia na tomada (desconectar por ~30 s, não apenas espera)
trouxe a entrada de volta. O Bluetooth HID fez o mesmo, então o problema ia além da porta USB.

Não é uma propriedade desta TV: no sistema de fábrica um mouse funciona, inclusive com a depuração USB ligada.
Depois de uma redefinição de fábrica, a mesma configuração foi refeita e **três inicializações a frio, com um
mouse conectado em cada vez, não congelaram nada** — launcher em foco, 28 pacotes desativados, Início pronto
em ~37 s em todas as rodadas.

A única diferença na configuração que falhou é visível no `logcat`: o serviço de acessibilidade do fabricante
também estava ativado na época —

```text
I HisXiaoJu: initAccessibilityService(), services = com.hisense.vidaaassistant/…AppAccessibilityService : com.gathin.tvhome/.HomeKeyService
```

Dois serviços filtrando eventos de tecla ao mesmo tempo é o modo de falha que este repositório registra para
outros firmwares. Portanto, neste aparelho, mantenha `enabled_accessibility_services` apenas com o único
serviço necessário e mantenha `key_filter` desligado no tema. Se aparecer um congelamento, confira essa lista
primeiro. Até isso ser entendido, um app de controle remoto no celular (ele passa pela rede, não pela pilha de
entrada) é a forma mais segura de digitar ou clicar nesta TV, e é melhor deixar a porta USB vazia.

## O Início original e a troca que foi testada

**Não faz parte da lista.** Tudo abaixo é o que aconteceu neste mesmo aparelho quando o Início foi substituído
à mão, registrado para que o próximo proprietário saiba no que está se metendo antes de desativá-lo.

```text
com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity
```

O `com.jamdeo.tv.vod` (聚好看) é o launcher original e também desenha as fileiras patrocinadas e o banner VIP
na tela inicial — eles são buscados pelo próprio launcher, não pelos componentes de anúncio que uma lista de
debloat desativa, então só substituir o launcher os remove. Essa é a única razão pela qual alguém tentaria.

Os scripts de instalação não reconhecem o `com.jamdeo.tv.vod` automaticamente, mas aceitam um launcher
original explícito (`-StockLauncher` no Windows ou `STOCK_LAUNCHER` no Unix). Os comandos abaixo foram
executados manualmente porque esta TV também exige desativar `com.keylab.speech.view.vidaa` separadamente; os
scripts não conhecem esse pacote do fabricante:

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py 'cmd package set-home-activity com.gathin.tvhome/.MainActivity'
tools\venv\Scripts\python.exe -I tools\tv.py 'pm disable-user --user 0 com.jamdeo.tv.vod'
tools\venv\Scripts\python.exe -I tools\tv.py 'pm disable-user --user 0 com.keylab.speech.view.vidaa'
```

O `com.keylab.speech.view.vidaa` precisa ir junto: ele inicia `com.ju.secondscreen.HomeActivity` na
inicialização, e isso toma o primeiro plano por cima do novo launcher. A desativação em nível de componente é
recusada neste firmware (`SecurityException: Shell cannot change component state ... to 2`), então ele só pode
ser desativado como pacote inteiro, o que também remove a interface do assistente de voz e a tecla de
microfone do controle remoto.

Ativar `com.jamdeo.tv.vod` novamente faz a TV retomar o Início mesmo depois de um `set-home-activity`
explícito: desative-o primeiro e depois defina o Início.

### Comportamento na inicialização com o launcher original desativado

Com o `com.jamdeo.tv.vod` desativado, **nada inicia o Início na inicialização**. Medido no aparelho, 99 s após
a inicialização:

```text
mWakefulness=Awake
Display Power: state=ON
mCurrentFocus=null
mFocusedApp=null
$ ps -A | grep gathin        (no output — the launcher process does not exist)
```

O menu de energia ainda era desenhado, então a tela e o SystemUI estavam bem; simplesmente não havia janela. A
TV ficou assim até o controle remoto despertá-la, o que fez o sistema resolver HOME novamente.

Este firmware inicia seu launcher pelo nome do componente em vez de pedir ao sistema a atividade HOME, e usa
seu próprio broadcast de inicialização:

```text
I hiservice: <BootReceiver> ... onReceive:android.intent.action.HISENSE_BOOT_COMPLETED
I hiservice: <BootReceiver> default vision -->-100, vidaa-->1, googletv-->-100
```

O que **não** funcionou:

- Um receptor `BOOT_COMPLETED` que chama `startActivity`. Tanto `BOOT_COMPLETED` quanto
  `LOCKED_BOOT_COMPLETED` foram enviados (visíveis em `logcat -b events`) e o receptor estava registrado no
  manifest com `RECEIVE_BOOT_COMPLETED granted=true`, mas a abertura foi descartada em silêncio: nem uma
  única linha do registro do próprio receptor apareceu. `BOOT_COMPLETED` não está na lista de exceções do
  Android para abertura de atividades em segundo plano.
- `appops set com.gathin.tvhome SYSTEM_ALERT_WINDOW allow`: recusado neste firmware (a op continua
  `default`, e seu `rejectTime` registra a abertura em segundo plano recusada).

Um build local do launcher com uma mudança experimental `boot_start_home` foi testado separadamente, mas essa
mudança não está incluída no launcher upstream representado por este envio de lista de TV. O build upstream
não age com base nessa opção. Com um build sem modificações, mantenha `com.jamdeo.tv.vod` ativado, a menos que
você aceite que o Início não vai abrir automaticamente e que a tela pode ficar em branco até você apertar o
controle remoto.

Consequências que vale a pena saber antes de fazer isso: o **botão Início do controle para de funcionar** (a
tecla física é o scancode 102 do Linux, que este keylayout mapeia para `KEYCODE_F12` para o app SysUIMerge do
fabricante trocar para o app anterior — o launcher original, até ser desativado), e **a voz deixa de existir**
com o `com.keylab.speech.view.vidaa`. Os dois voltam ao reativar esses dois pacotes:

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py 'pm enable com.keylab.speech.view.vidaa'
tools\venv\Scripts\python.exe -I tools\tv.py 'cmd package set-home-activity com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity'
tools\venv\Scripts\python.exe -I tools\tv.py 'pm enable com.jamdeo.tv.vod'
```

## Entradas

`dumpsys tv_input` está completamente vazio neste firmware: nenhuma entrada do `TvInputManager`, então a
pílula Inputs do launcher não tem nada para listar. Em vez disso, ela usa o painel de fontes do fabricante —
veja [`config.json`](../../../examples/hisense-65d62qh/config.json):

```json
"source_panel_service": "com.hisense.tv.inputs/com.hisense.tv.InputsUIService",
"source_panel_action": "com.hisense.tv.start_inputs"
```

O próprio painel faz a troca. Mantenha `com.hisense.tv.tiletransition` ativado: o nome parece o de uma camada
de anúncio de inicialização, mas ele hospeda o `TileAnimationService`, ao qual o painel se vincula antes de
trocar — desativado, o painel ainda abre e anima, mas escolher HDMI não faz nada.

## 魔镜 (`com.hisense.tv.mirror`)

O Início original esconde este; o launcher de referência lista todos os apps que podem ser abertos, então ele
aparece como um bloco com um ícone de espelho (`com.hisense.tv.mirror/.PreviewActivity`). É o receptor de
espelhamento de tela, por isso é ocultado do Início em vez de desativado (`hidden_apps` em `config.json`);
desativá-lo custa a transmissão a partir de um celular.

## Peculiaridades do firmware

- `com.android.calendar`, `com.android.deskclock` e `com.android.music` são reativados a cada inicialização.
  Desativados, o aparelho foi reiniciado, e `pm list packages -d` não os listava mais. Eles ficam fora da
  lista em vez de serem desativados de novo após cada inicialização: não ficam em segundo plano, e o ganho é
  um relógio, um calendário e um app de música que ninguém abre.
- `com.hisense.tv.baseservice` lança uma exceção uma vez na inicialização
  (`RecentService`: `IndexOutOfBoundsException: Index: 0, Size: 0`) porque a lista de recentes fica vazia
  com o launcher original desativado. Uma única ocorrência, não um loop, e não impediu o Início de abrir — a
  tela em branco teve outra causa, acima.
- `install_black_list` em `settings global` bloqueia `com.dangbeimarket` (当贝市场) e
  `com.dangbei.tvlauncher` (当贝桌面) neste firmware, junto com uma longa lista de apps de IPTV.
- Nenhuma loja de aplicativos vem pré-instalada: nem `com.android.vending`, nem pacote de loja do fabricante.
  Os apps são instalados via ADB ou a partir de um pendrive.
