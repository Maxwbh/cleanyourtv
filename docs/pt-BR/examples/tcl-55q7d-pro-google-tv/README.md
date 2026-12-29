> Tradução para o português do Brasil de [examples/tcl-55q7d-pro-google-tv/README.md](../../../../examples/tcl-55q7d-pro-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55Q7D Pro (G08, G08_4K_GB), Google TV 14, build europeu

Q7D Pro de 55", string de modelo "Smart TV Pro": produto `G08_4K_GB`, client type `TCL-EU-MT9653-S1`, firmware
`UTT2.250416.001 AU02`, placa G08 / MediaTek `tcl9618`, controle `BT_RC833A_B5` (Bluetooth). A mesma placa da
lista `G08_4K_US` dos EUA e das listas C755 / QM6K / 85RM7L com Google TV, no build europeu, que vem com menos
apps pré-instalados que o americano. Uma segunda unidade, um 50QM8B da Alemanha com o mesmo firmware, está na
seção no final.

`debloat.txt` é a lista: 33 pacotes, desativados com `tools/disable.sh` em lotes, conferidos com
reinicialização. Desfazer:

```bash
TV_HOST=<tv ip> tools/restore.sh examples/tcl-55q7d-pro-google-tv/debloat.txt com.google.android.apps.tv.launcherx
```

## Botões do controle

Medidos neste aparelho com `getevent` e `logcat` e depois pressionados no controle real. O `BT_RC833A_B5`
informa todas as teclas com scancode 240 e `KEY_UNKNOWN` no nível do dispositivo de entrada; o keycode vem do
`TclKeyLayoutMap` no `logcat`.

| Botão | Keycode do Android | Tratado por |
| --- | --- | --- |
| D-pad, OK, Voltar, Início, volume, liga/desliga | — | o firmware |
| Netflix | 4062 | `app_keys`, ou o receptor do próprio Netflix o inicia |
| Prime Video | 4099 | `app_keys` |
| Disney+ | 4141 | o próprio TCL inicia o Disney+ |
| TCL Channels | 4020 | `app_keys` |
| YouTube | 190 (`BUTTON_3`, uma tecla global) | `app_keys` via `InputKeyService` |
| Ícone de TV | 4001 | `app_keys` via `InputKeyService`, veja abaixo |
| Configurações (engrenagem) | 83 (`NOTIFICATION`) | `settings_key_keycodes` e `83:settings` em `app_keys` |
| Input / Source | — | o firmware; desativar `com.tcl.interactive` não o quebra neste build |

4062, 4099, 4141 e 4020 chegam à janela em foco, então o launcher (tela inicial) pode mapeá-los sem nenhum
assistente. 190 e 4001 são consumidos antes disso, e é para isso que serve o `InputKeyService`
(`INPUT_KEY_SERVICE=1`). O 83 chega à janela, mas só o launcher o atende ali, então `settings_key_keycodes`
abre as Configurações apenas no Início; `83:settings` em `app_keys` acrescenta o caminho do assistente para
todos os apps, e a entrada `settings_key_keycodes` é mantida como alternativa só no Início para quando o
assistente estiver desligado.

### O botão do ícone de TV não faz nada

O próprio `TclShortCutKeyManager` do TCL, dentro do `system_server`, pega o keycode 4001 em
`interceptKeyBeforeDispatching`: o `logcat` mostra `handle custom key in press down:4001`,
`start PackageName:null`, um aviso de `startForegroundService` vindo de `handleKeyBehavior` e depois
`not continue dispatch`. Nada é aberto e nenhuma janela vê a tecla, então nem `VIEW_INPUTS` nem `com.tcl.tv`
iniciam.

O app de TV ao vivo em si está bem — `am start -n com.tcl.tv/com.tcl.player.TVActivity` o mostra, e a entrada é
`com.tcl.channelplus/com.tcl.iptv.service.InputService`. Com `key_filter` ligado (o padrão), o assistente de
acessibilidade ainda recebe o 4001 antes de a política consumi-lo, então esta entrada no `config.json` do tema
traz o botão de volta, a partir de qualquer app:

```json
"app_keys": ["4001:com.tcl.tv/com.tcl.player.TVActivity"]
```

`app_keys` é lido de um tema enviado com `tools/theme.sh` ou de
`launcher/app/src/main/res/values/config.xml` quando o launcher é compilado.

## O que mudou neste aparelho

- Launcher `com.gathin.tvhome` (Clean Your TV) como Início, o original `com.google.android.apps.tv.launcherx`
  desativado.
- Tema `config.json`: fundo preto, quatro apps por fileira, quatro blocos na dock, TV ao vivo = `com.tcl.tv`.
- Os 33 pacotes do `debloat.txt`, com `com.tcl.ttvs` mantido como atualizador de firmware, além do Assistente,
  Cast, TTS, AirPlay/Miracast, a Play Store e os apps de streaming.
- O volume mantido pressionado avança um passo por toque, em vez de subir continuamente, enquanto o
  `InputKeyService` está vinculado; esse é o custo dos botões YouTube e ícone de TV neste firmware.

## Segunda unidade: TCL 50QM8B (Alemanha)

50QM8B de 50", modelo "Smart TV Pro", produto `G08_4K_GB`, fingerprint
`TCL/G08_4K_GB/G08:14/UTT2.250416.001/AU02:user/release-keys`, patch de segurança 2025-12-05, cerca de 2,4 GB
de RAM, controle `BT_RC833_U1` (Bluetooth LE). O mesmo firmware da lista acima, então a mesma lista se aplica;
este proprietário partiu da lista do QM6K e comparou as duas depois.

- **O que foi aplicado:** os 21 pacotes de `examples/tcl-qm6k-google-tv/debloat.txt` que existem neste build
  (`com.tcl.tv.plus`, `com.tcl.smartlink.core`, `com.tcl.hotelmenu` e `com.tcl.browser` não existem), em
  20 de outubro de 2026, com `tools/disable.sh`. Dezesseis estão nesta lista. O `pm list packages -d` de 13 de
  novembro mostrava todos ainda desativados, depois de uma reinicialização e vários ciclos de espera.
- **O `com.tcl.ttvs` ficou desligado nesses 24 dias, e ele é o atualizador do TCL.**
  `dumpsys package com.tcl.ttvs` lista atividades `versionUpdateApp` (`SystemUpdateActivity`,
  `NetworkUpdateActivity`, `CheckoutVersionActivity`) neste build, o que concorda com o cabeçalho acima. O
  firmware e o patch de segurança não mudaram nesse período; isso não mostra se o TCL tinha uma atualização,
  apenas que nenhuma chegou. Ele foi religado em 13 de novembro
  (`pm enable --user 0 com.tcl.ttvs`). Mantenha-o, como esta lista faz.
- **O `com.tcl.channelplus` também ficou desligado.** A entrada "Live TV" dele
  (`com.tcl.iptv.service.InputService`) então some do `dumpsys tv_input`; as entradas HDMI e a entrada do
  sintonizador de `com.tcl.tvinput` estão lá. A TV aberta não foi testada, então mantenha-o, a menos que você
  use apenas HDMI e apps.
- **`com.tcl.smartalexa` e `com.tcl.ui_mediaCenter`** (Alexa e o player do TCL para pendrives) ficaram
  desligados nos 24 dias sem nenhuma perda, porque este proprietário não usa nenhum dos dois. São linhas
  opcionais comentadas no fim do `debloat.txt`.
- **`com.google.android.tungsten.setupwraith`** pôde ser desativado sem a TV perder o Wi-Fi: a rede salva dela
  não pertencia ao assistente de configuração aqui, então o `tools/disable.sh` não o segurou.
- **O Assistente** (`com.google.android.katniss`, mantido) respondeu à tecla de microfone do controle com
  "not available in this profile" nos primeiros dias. Religar `launcherx` e `setupwraith` por alguns minutos
  não mudou isso, e a tecla funcionou depois sem nenhuma mudança de pacotes, portanto não foi a lista. A causa
  não foi encontrada.
- **ADB:** este aparelho oferece apenas Depuração sem fio. Pareie com o código (`adb pair <ip>:<port>`); uma
  porta 5555 comum aparece depois do pareamento, e a porta de conexão muda após uma reinicialização ou queda do
  Wi-Fi. No macOS, o `adb` original perdeu a rota até a TV depois que o Mac dormiu ("No route to host",
  `kill-server` resolveu); o `tools/tv.py` continuou funcionando.

## Terceira unidade: TCL 65Q7D Pro, Google TV mantido como Início

Q7D Pro de 65", modelo "Smart TV Pro", produto `G08_4K_GB`, client type `TCL-EU-MT9653-S1`, firmware
`UTT2.250416.001 AU02`, cerca de 2,4 GB de RAM. O mesmo build da primeira unidade: todos os 33 pacotes do
`debloat.txt` estão neste aparelho, e nada vinha desativado de fábrica.

- **Início original mantido.** Este proprietário fica no Google TV, então `com.google.android.apps.tv.launcherx`
  e `com.google.android.tungsten.setupwraith` ficaram fora dos lotes. O `dumpsys wifi` mostrou que a rede Wi-Fi
  salva pertencia ao setupwraith neste aparelho (`cname=com.google.android.tungsten.setupwraith`), então
  desativá-lo teria tirado a TV do Wi-Fi; se você for substituir o launcher, primeiro esqueça a rede e conecte
  de novo nas Configurações.
- **O que foi aplicado, em 24 de novembro de 2026:** o restante do `debloat.txt` menos uma linha (veja a
  proteção de tela abaixo), mais `tv.mopa.ginga` e `com.tcl.magiconnectfree` das linhas opcionais, em três
  lotes com `tools/disable.sh` e uma captura de tela entre eles; depois, as escolhas do próprio proprietário em
  um quarto: Netflix, Prime Video, HBO Max, AirPlay e Miracast. Após `sync` e uma reinicialização, todos
  continuavam desativados; o Início, o painel de entradas (`com.tcl.suspension`), o YouTube e o YouTube Music
  funcionaram, e o Cast e o `com.tcl.ttvs` continuaram ligados. Mais tarde naquela noite, saíram também
  `com.netflix.tokenmanager` (sem utilidade sem o Netflix), `com.tcl.smartalexa` e `com.tcl.gallery`.
- **O TCL Channel** sumiu da fileira de apps depois dos lotes, enquanto o `com.tcl.channelplus` continuou
  ativado.
- **Proteção de tela:** com `com.google.android.apps.tv.dreamx` desativado, o botão de proteção de tela no topo
  da tela inicial da Google TV não fazia nada, e `settings get secure screensaver_default_component` ainda o
  indicava. O proprietário quis de volta: `pm enable --user 0 com.google.android.apps.tv.dreamx` trouxe o botão
  de volta, e `dumpsys dreams` mostrou o `Backdrop` dele rodando. Deixe essa linha de fora se você mantém o
  Google TV e quer a proteção de tela. `com.tcl.gallery` guarda as proteções de tela do próprio TCL; com ele
  desligado, a do Google continua rodando.
- **O `com.tcl.ttvs` religa apps do TCL desativados quando os atualiza.** Além do firmware, o atualizador do
  TCL instala versões mais novas dos próprios apps em `/data/app`, desativados ou não, e a atualização deixa o
  pacote ativado. O `dumpsys package` mostra isso: um novo `versionName` sob um `codePath` em `/data/app`,
  `lastUpdateTime` naquele momento e `lastDisabledCaller: com.tcl.ttvs`. Neste aparelho, `com.tcl.exhibit` e
  `com.tcl.messagebox` voltaram assim cerca de dois minutos depois da reinicialização, e `com.tcl.esticker` e
  `com.tcl.waterfall.overseas` no dia seguinte, 17 horas depois. Basta desativá-los de novo, e eles continuam
  desligados até a próxima atualização; mantenha o `com.tcl.ttvs` por causa do firmware e confira o
  `pm list packages -d` contra a lista de vez em quando.
- **Player de mídia:** `com.tcl.ui_mediaCenter` (a linha opcional acima) foi religado. O painel de entradas
  sempre mostra um bloco "Media player", que apenas fecha o painel enquanto o pacote está desligado.

## Calibração de imagem neste build: o menu DDC e a importação da LUT 3D

Medido na terceira unidade (65Q7D Pro) em 24 e 25 de novembro de 2026 com um X-Rite i1 Display Pro, DisplayCAL
e HCFR. Nada disso precisa de um pacote da lista de debloat: o menu fica no app de Configurações do TCL
(`com.android.tv.settings`, classes `PictureManager2`, `DDCFileUtil` e `AutoCalibration*VM`) e no serviço de
imagem nativo (`tcl_tv_display_service`, que registra como `VIDEOFUNC: TclDDC`). A importação abaixo funcionou
com `com.tcl.ui_mediaCenter` desativado. É uma página comum de ajustes de imagem, não um menu de fábrica.

### Onde fica e o que guarda

Configurações → Imagem → **DDC** (visto nos modos Movie e Game), com cinco itens: conectar um cliente DDC
(software de calibração pela rede), data da calibração, importar dados, exportar dados e apagar dados. Antes de
qualquer importação a data estava vazia, e a exportação continuava esmaecida com "check the USB drive" mesmo com
um pendrive FAT32 funcionando conectado: a exportação só aparece quando a TV tem dados de calibração
(`hasCalibrationData` lê `getCalStatus`, que registrou 1 depois da importação). A página de importação diz que
aceita LUTs e dados de Dolby Vision de um pendrive FAT16 ou FAT32.

### O arquivo que a importação procura

A importação lê a raiz do primeiro volume USB e mantém apenas arquivos cujo nome é exatamente

```
PID<projectId>_<signal>_Movie_<type>
```

- `<projectId>` vem das informações de dispositivo do TCL. Ele é impresso quando você aperta importar:
  `adb logcat -d | grep 'projectId = '` dá `Util: projectId = 376061` neste 65Q7D Pro. Leia o seu em vez de
  copiar esse número, e a mesma linha mostra `fileNameStart = PID<projectId>_SDR_Movie_`, que é o prefixo que
  ele quer.
- `<signal>` é o tipo do sinal na tela quando você aperta importar: `SDR`, `HDR` (HDR10) ou `HLG`. O Dolby
  Vision passa por uma busca separada com `_DV_Movie_`.
- `<type>` é um de `3DLUT.cube` (um cube IRIDAS, o que o DisplayCAL grava), `3DLUT.3tcl`, `POST1D.1tcl` ou
  `CMS.dat`; os três últimos são formatos próprios do TCL. O código também cita um
  `Movie_EndUserCalibration.cfg`; o que ele guarda não foi investigado.
- Há um slot por tipo de sinal, e ele é `Movie` em todos os modos de imagem: apertada no modo Game, a
  importação ainda pediu `PID376061_SDR_Movie_` (`PictureMode = GAME` no mesmo log), e uma cópia chamada
  `PID376061_SDR_Game_3DLUT.cube` ao lado não foi oferecida.

Portanto, a LUT 3D SDR deste aparelho é `PID376061_SDR_Movie_3DLUT.cube`, importada enquanto uma imagem SDR
está na tela. O `logcat` confirma a importação com `importCalFile type=2` e depois
`getCalFileList ret=[PID376061_SDR_Movie_3DLUT.cube]`.

### A LUT precisa ser 17×17×17

A TV mantém uma grade de 17 pontos (o log imprime os valores dos nós 0, 64, … 960, 1023). Um cube 33³ é aceito
mesmo assim e lido como se fosse 17³: as primeiras 4913 linhas caem nos nós 17³, então o nó 16, que deveria
conter vermelho total, recebe a linha de meio vermelho. A importação então registra uma sequência de
`TclDDC [save3dlutByData] … negative overrange! … value=1023 , cal value = 492 ,new value = 511`, porque nenhum
nó pode se afastar mais que ±511 (de 1023) do valor nominal, e a imagem fica errada. Escolha **3D LUT
resolution 17x17x17** no DisplayCAL.

Um cube 33³ já pronto não precisa de nova medição: a grade de 17 pontos (j/16) é exatamente os nós pares da
grade de 33 pontos (2j/32), então pegar um nó sim, outro não, dá os mesmos valores que o DisplayCAL teria
calculado em 17. As linhas do `.cube` correm com o vermelho variando mais rápido, depois o verde, depois o
azul:

```python
rows = [l.split() for l in open("in-33.cube") if l[:1] in "0123456789.-"]
with open("PID376061_SDR_Movie_3DLUT.cube", "w", newline="\n") as f:
    f.write("LUT_3D_SIZE 17\nDOMAIN_MIN 0.0 0.0 0.0\nDOMAIN_MAX 1.0 1.0 1.0\n")
    for b in range(0, 33, 2):
        for g in range(0, 33, 2):
            for r in range(0, 33, 2):
                f.write(" ".join(rows[r + 33 * g + 33 * 33 * b]) + "\n")
```

O cube 17³ por trás dos resultados abaixo foi feito assim.

### Onde a LUT se aplica

Depois de uma importação bem-sucedida, a TV adiciona um modo de imagem próprio, exibido como "Калибровка
фильма" na interface em russo (aproximadamente "calibração de filme"; o rótulo em inglês não foi visto), e os
resultados abaixo foram medidos ali. Se os outros modos também recebem a LUT não foi verificado. A LUT corrige
a TV como ela foi medida, então o gama, o balanço de branco, o backlight, o local dimming e o brilho de pico
desse modo precisam corresponder ao modo em que o perfil foi feito. Uma LUT de um perfil anterior, feito antes
de o balanço de branco ser alterado, levou o branco de 6355 K para 6216 K por esse motivo.

### Ajustes que funcionaram

DisplayCAL 3.x, perfil feito em Movie com o menu fechado, LUT apagada, janela de medição na TV:

| Aba | Ajuste |
|---|---|
| Display & instrument | i1 Display Pro, modo Refresh (generic), correção `Samsung Q9 75_ (i1 Pro).ccss` ("LCD Quantum Dot LED (Samsung QLED Q9)" do banco de dados online do DisplayCAL) |
| Calibration | ponto de branco 6500 K; nível de branco, nível de preto e curva de tom todos *As measured* (sem curvas de placa de vídeo; a TV não recebe nenhuma) |
| Profiling | XYZ LUT + matrix, gráfico de teste otimizado automaticamente, 175 patches |
| 3D LUT | fonte Rec. 709, curva de tom Rec. 1886, gama 2.4 absoluto, offset de saída de preto 0 %, device-to-PCS inverso, colorimétrico absoluto com escala do ponto de branco, IRIDAS `.cube`, faixa completa na entrada e na saída, **17x17x17** |
| Verification | gráfico de teste de verificação estendido, perfil de simulação Rec. 709 usado como perfil de display, Rec. 1886 gama 2.4 |

Resultado, ambos relatórios de verificação do DisplayCAL com a mesma correção, brilho 11 (cerca de 143 cd/m²),
local dimming Medium, brilho de pico Minimum:

| | Apenas calibração pelo menu | Com a LUT 17³ |
|---|---|---|
| Branco | 6542 K, ΔE00 0.57 em relação a D65 | 6463 K, ΔE00 0.44 |
| ΔE00 médio | 1.50 | 0.70 |
| ΔE00 máximo | 4.93 (azul 0/0/128) | 1.87 (azul 0/0/255) |
| Azul 0/0/255 | 4.26, 14 % escuro demais no HCFR | 1.87 |
| Cinza 10–95 % | ΔE00 1.0–2.3 | 0.19–1.03 |
| Gama | 2.36 nas sombras, caindo para 2.07 perto do branco | 2.37–2.43 |

Os valores do menu são deste painel, não uma receita: meça o seu.

### O que o menu consegue e não consegue corrigir

- O **balanço de branco** é de dois pontos: ganho e offset para R, G e B. Isso ajustou bem o branco e a
  tonalidade do cinza, mas não a lombada de gama perto do branco nem o azul.
- **Não há CMS por cor neste build.** O menu de imagem tem um único ajuste de matiz global (`PICTURE_TINT` é a
  única chave de matiz no app de Configurações). O azul neste painel fica cerca de 14 % escuro demais e levemente
  arroxeado; só a LUT o corrige.
- O **gama** oferece 2.2, 2.4 e BT.1886. Com 2.4 em vez de BT.1886, o cinza de 10 a 50 % acompanhou dentro de
  2 %, e a faixa de 60–90 % continuou 6–15 % clara demais até a LUT. O Movie ficou em BT.1886 para o perfil, e o
  alvo Rec. 1886 da LUT (2.4 puro com o preto de 0 cd/m² deste aparelho) faz o resto.
- **Local dimming e brilho de pico mudam a leitura.** Com o menu de imagem aberto sobre o patch, o branco leu
  ΔE 0.1; com o menu fechado, 1.1. Um patch pequeno sobre preto é o pior caso para um backlight Mini LED, então
  ajuste o balanço de branco com o menu fechado e o patch que o perfil vai usar.

### A correção do colorímetro decide o branco

A primeira LUT piorou as coisas no HCFR (branco ΔE 0.4 → 2.1) porque o HCFR estava definido como "LCD PFS
Phosphor IPS", enquanto o DisplayCAL usava a correção quantum-dot: cada um chamava um branco diferente de D65.
Use uma única correção em todas as ferramentas. O TCL vende este modelo como Mini LED com quantum dot, por isso
a correção QD foi escolhida; só um espectrômetro diria qual está certa. O HCFR lista o mesmo `.ccss` do Argyll
quando ele está em `%APPDATA%\color`, sob o campo `TECHNOLOGY` e o nome do display entre parênteses, então o
arquivo da Samsung aparece como "Unknown (SAMSUNG)".

### Outras coisas vistas nos ajustes de imagem

- O app de Configurações relata cada menu que você abre, e quanto tempo você fica nele, por meio de
  `DataReportImpl: reportFocusedData` e `doReportQualityData`. Isso faz parte do `com.android.tv.settings`, que a
  lista mantém.
- Os modos de imagem internos, segundo o `logcat`: `SDR_AI_ADAP, VIVID, STANDARD, STADIUM, SDR_FILMMAKER, STUDIO, GAME, PC`.
