> Tradução para o português do Brasil de [examples/tcl-55p7k/README.md](../../../../examples/tcl-55p7k/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55P7K / 55C655 (G10, Google TV 12)

Notas da segunda unidade, um **TCL 55C655** (2024, Itália) no mesmo build do 55P7K:
`G10_4K_GB`, `STT2.230203.001 AS16`, Realtek RTD2875P, controle Bluetooth `BT_RC833_U1` (vendor `0x0417`,
product `0x0304`). Ele rodou o `debloat.txt` com os apps de streaming, a Alexa e o T-Solo mantidos, mais os
extras no final, por um dia e dois reinícios, com o launcher Clean Your TV como Início e o `HomeKeyService` ligado
(`launcher/build-and-install.sh` com `HOME_KEY_SERVICE=1`).

## Ordem que funcionou

- O `tools/disable.sh` pulou `android.autoinstalls.config.google.gtvpai` na primeira execução: o `dumpsys` dele
  não tem bloco de permissões para a verificação de driver de entrada. Com a TV ao vivo e o HDMI verificados no
  controle real depois de um reinício, `TVINPUT_ALLOW=1` o desativou.
- A rede Wi-Fi salva já pertencia a `android.uid.system` (`dumpsys wifi | grep -o 'cname=[^ ]*'`), então o
  setupwraith foi junto com o launcherx em uma única execução, sem precisar reconectar.
- Com o launcherx ainda ativado, o `build-and-install.sh` para na verificação da tela Início (a tela Início ainda resolve para
  o launcherx), antes de ligar o assistente de teclas. Desativar o setupwraith e o launcherx em uma única execução
  do `disable.sh` passa a tela Início para o launcher; rode o script de instalação de novo para o `HomeKeyService`.

## Teclas do controle

Com o launcherx desativado, as teclas de app não fazem nada: a TCL envia os próprios keycodes e só o launcherx
respondia a eles. O `HomeKeyService` as traz de volta a partir de `app_keys` e `settings_key_keycodes` no
`config.xml`. Scancodes de `getevent -lt`, nomes de `/system/usr/keylayout/Generic.kl` (o
`Vendor_0417_Product_0304.kl` do próprio controle não pode ser lido pelo shell), números de
`KeyEvent.keyCodeFromString` executado na TV pelo `app_process`. Cada linha foi verificada com o controle real.

| Tecla | Scancode | Nome | Keycode | Entrada `app_keys` usada |
|---|---|---|---|---|
| YouTube | 245 | `TCL_YOUTUBE` | **4065** | `4065:com.google.android.youtube.tv`; esta unidade usou `4065:org.smarttube.stable` |
| Netflix | 242 | `TCL_NETFLIX` | **4062** | `4062:com.netflix.ninja` |
| Prime Video | 752 | `TCL_PRIMEVIDEO` | **4099** | `4099:com.amazon.amazonvideo.livingroom` |
| TCL Channel | — | `TCL_QUICK_MENU` | **4020** | `4020:com.tcl.tv` (TV ao vivo) |
| Guide | 365 | `TCL_EPG` | **4001** | `4001:com.tcl.tv` e `front:4001:guide:com.tcl.tv`: TV ao vivo, depois o guia dela |
| TCL Home | 204 | `TCL_DASHBOARD` | **4137** | `4137:com.gathin.tvhome/.QuickSettingsActivity` (o painel do launcher) |
| Web | 651 | `TCL_BROWSEHERE` | **4159** | qualquer app; esta unidade não tem navegador e usou `4159:com.esaba.downloader` |
| Settings (engrenagem) | 233 | `NOTIFICATION` | **83** | `settings_key_keycodes` 83 |
| Profile (ícone de pessoa) | 653 | `PROFILE_SWITCH` | 288 | não mapeada: os perfis do Google TV sumiram com o launcherx |

- **O YouTube é 4065 aqui, não 190** (`KEYCODE_BUTTON_3`, o valor do Chromecast e do G08): uma entrada para 190
  não faz nada.
- **TCL Home** ainda abre o painel lateral da própria TCL (`com.tcl.dashboard`) sem nenhuma entrada, mas o ícone
  de usuário dele leva a `com.tcl.usercenter`, que a lista desativa; esta unidade deu a tecla ao painel do
  launcher.
- **Web** abre o BrowseHere em aparelhos que têm `com.tcl.browser`. Este não tem: com `com.tcl.interactive`
  desativado, um toque só faz o `com.tcl.tv` tentar `tcl_tias_tbrowser` por cerca de 13 segundos e depois parar.
- Home, Home mantida (`3:home` mais `hold:3:com.gathin.tvhome/.QuickSettingsActivity`), Input, D-pad e o
  microfone funcionam. O Assistant responde por voz com o launcherx desativado.
- **Preço:** com o `HomeKeyService` filtrando teclas, o Volume + mantido pressionado move um passo por toque,
  como no TCL G09 (`docs/devices/tcl-55p71b-g09-key-repeat.md`).
- O painel de notificações e os perfis do Google TV eram do launcherx e sumiram.

## Ligar

- A partir da espera (a tecla de energia do controle), o aparelho volta de onde parou: ele nunca desliga de fato.
- Depois de um reinício completo, o firmware traz o `com.tcl.tv` para a frente cerca de sete segundos depois que
  a tela Início inicia (`logcat -b events | grep wm_set_resumed_activity`). Esta unidade manteve isso; `power_on_home` o
  mandaria de volta para a Home.

## Terceira unidade: TCL 55T7B (Turquia)

Um **TCL 55T7B** (2024) no mesmo build `G10_4K_GB`, `STT2.230203.001` incremental AS50, no Wi-Fi. Ele rodou o
`debloat.txt` com `com.tcl.ttvs`, Spotify, Google TV / Play Movies e Play Games mantidos, mais os extras do 55T7B
no final, por quatro dias e quatro reinícios, no último dia com o launcher Clean Your TV como Início e os dois
assistentes de teclas (`InputKeyService` e `HomeKeyService`) ligados.

- **`com.tcl.ttvs` mantido.** O `dumpsys package` dele lista `SystemUpdateActivity` e `SystemUpdateReceiver`,
  então neste build ele é o atualizador de firmware, além das análises da TCL.
- **O setupwraith era dono da rede Wi-Fi salva** aqui (`cname=com.google.android.tungsten.setupwraith`), ao
  contrário do 55C655. A primeira execução de `launcher/build-and-install.sh` parou na verificação da tela Início (a
  Home foi para `setupwraith/.RecoveryActivity`) e devolveu o launcherx. Esquecer a rede e conectar de novo nas
  Configurações a moveu para `com.android.tv.settings`; então o setupwraith foi desativado, a TV continuou online,
  e a segunda execução passou a tela Início para o launcher.
- **A transmissão (cast) a partir de um celular continua funcionando** com o setupwraith desativado (YouTube a
  partir de um celular).
- **Com o launcherx ativado, ele sempre ganha a tela Início** (prioridade 2 do intent-filter): tanto
  `cmd package set-home-activity` quanto o Choose default home do launcher respondem Success, e a tela Início continua no
  launcherx. Voltar para a tela inicial original por um tempo significa `pm enable` e depois
  `pm disable-user` pelo ADB.
- **Controle:** os mesmos keycodes da tabela acima. A tecla Guide (4001) mapeada para `4001:com.tcl.tv` abre a TV
  ao vivo; sem uma entrada, o `GlobalKeyService` do `com.tcl.tv` a transforma em `KEYCODE_GUIDE`, a que nada
  responde na Home. A engrenagem (83) com `settings_key_keycodes` e `settings_key_panel` abre o painel do
  launcher. O volume mantido pressionado move um passo por toque com os assistentes ligados, como no 55C655.
- `com.tcl.channelplus` (TCL Live): logo depois de desativado, os canais dele continuaram na lista da TV ao vivo
  sem reproduzir; depois do reinício seguinte, sumiram.

## Quarta unidade: TCL 43T69C (Itália)

Um **TCL 43T69C** (2024) no product `G10_4K_GB_NF_32BIT` (o build de 32 bits da mesma plataforma, 1,8 GB),
firmware `STT2.230203.001` incremental AS50, no Wi-Fi. Ele rodou o `debloat.txt` com Netflix e Prime Video
mantidos e os extras do 43T69C no final, por três dias e três reinícios, com o launcher Clean Your TV como Início e
o `HomeKeyService` ligado.

- **Wi-Fi:** a rede salva pertencia ao setupwraith (`cname=com.google.android.tungsten.setupwraith`), como no
  55T7B. Esquecê-la e conectar de novo nas Configurações a moveu para `com.android.tv.settings`; setupwraith e
  launcherx então foram em uma única execução de `tools/disable.sh`, e a TV continuou online.
- **`com.tcl.interactive`: reativado nesta unidade.** Com ele desligado, apertar Cima em um canal de transmissão
  não mostrava nada, e o `com.tcl.tv` registrava `tias_sdk ... getService failure` a cada toque. Ele é o motor
  HbbTV da TCL, além do TIAS: Cima abre a página HbbTV do próprio canal (RaiPlay nos canais da Rai, a da Mediaset
  nos da Mediaset).
  Na Rai 1 o app HbbTV às vezes também pega o OK, então o OK só abre a lista de canais em parte das vezes ali;
  Settings, System, HbbTV settings desliga o HbbTV. O `com.tcl.channelplus` (TCL TV+) não é necessário para
  nenhuma das duas teclas.
- **`com.tcl.gamebar` voltou uma vez:** uma atualização de app da TCL enviada pelo `com.tcl.ttvs` o reinstalou, o
  que o reativou (`dumpsys package com.tcl.gamebar` mostrava `lastDisabledCaller: com.tcl.ttvs`). Verifique
  `pm list packages -d` depois de uma atualização da TCL.

### Teclas do controle (o controle desta unidade)

Lidas no `logcat` (`WindowManager: handleKeyBeforeQueueing ... ACTION_DOWN`) enquanto o dono apertava cada tecla;
cada linha foi verificada com o controle real, com o launcherx desativado.

| Tecla | keyCode | scanCode | Com o launcherx desativado | Mapeada com |
|---|---|---|---|---|
| YouTube | 4065 | 569 | morta | `4065:org.smarttube.stable` |
| Netflix | 4062 | 242 | morta | `4062:com.netflix.ninja` |
| Prime Video | 4099 | 752 | morta | `4099:com.amazon.amazonvideo.livingroom` |
| Disney+ | 4141 | | morta | `4141:<any app>` |
| TCL Channel | 4020 | | morta (`com.tcl.waterfall.overseas` está desativado) | `4020:<any app>` |
| TV | 4001 | 365 | morta: o firmware a transforma em `KEYCODE_GUIDE` | `4001:com.tcl.tv` e `front:4001:guide:com.tcl.tv` |
| Engrenagem | `KEYCODE_NOTIFICATION` (83) | 233 | morta | `settings_key_keycodes` 83 |
| Player de mídia | 4057 | 236 | funciona (abre `com.tcl.ui_mediaCenter`) | |
| ☰ | 4514 | | funciona (menu rápido da TCL: brilho da tela, modo de imagem, som, timer para dormir) | |
| Input | `KEYCODE_TV_INPUT` | 417 | funciona | |

- O YouTube é o scancode 569 aqui, não 245 como no 55C655: mapeie-o pelo keycode.
- **Volume:** com o `HomeKeyService` vinculado, o Volume + mantido pressionado move um passo por toque, como nas
  outras unidades. `volume_pauses_filter` devolveu a rampa depois de um toque: toque uma vez, depois segure
  dentro de quatro segundos, e ele repete na velocidade do firmware; uma pressão mantida a frio ainda é um passo.
  As teclas de app continuaram funcionando. O dono manteve essa configuração.

### Configurações que vale conhecer

- **LED de espera:** Settings, System, Advanced video, "Standby indicator bar" (em italiano: "Barra per
  l'indicazione dello standby"), Off. Isso grava `tcl_sys_lights_led_indicator_standby=0`. Não há configuração
  para uma luz enquanto a TV está ligada: gravar `tcl_sys_lights_led_indicator_working=1` à mão não muda nada.
- **Modo loja automático** ("Modalità Negozio Automatica") vem ligado de fábrica na mesma página.
- **O painel lateral Display & Sound** (Picture, Screen, Sound, Audio output), que a engrenagem do launcherx
  abria, é o `ShowWindowService` da TCL:
  `am start-foreground-service -a com.tcl.settings.SHOW_WINDOW -p com.android.tv.settings
  --es Type device_display_sound`. A tecla de engrenagem, Settings, Display & Sound também o abre.
- A interface roda em 1920x1080 no painel 3840x2160 (`wm size` mostra o override 1080p de fábrica).

## Quinta unidade: TCL 43P7LS (Austrália)

Um **TCL 43P7LS** (2026, Austrália) no product `G10_4K_GB_NF_32BIT`, Realtek `rtd6748`,
firmware `STT2.230203.001` incremental AS50, software `V8-R75PT01-LF1V545`, controle Bluetooth + IR
`BT_RC833A_B2`, no Wi-Fi com uma caixa de som HDMI ARC/eARC. Ele rodou a própria lista de 29 pacotes
por dois dias, com vários reinícios, com o launcher Clean Your TV como Início; a tela Início e o
Wi-Fi se mantiveram e o firmware não reativou nada. `com.tcl.ttvs` foi mantido para atualizações
de firmware e AirPlay, e os apps de streaming da Austrália (Stan, ABC iview, SBS On Demand, 9Now,
10 Play, 7plus) ficaram comentados para cada dono escolher.

- **Wi-Fi:** a rede salva pertencia ao setupwraith, como no 55T7B. Esquecê-la e
  conectar de novo nas Configurações a moveu para `com.android.tv.settings`; desativar o setupwraith
  então manteve o Wi-Fi e o ADB ativos ao longo dos reinícios.
- **Proteção de tela:** antes de desativar `com.google.android.apps.tv.dreamx`, troque
  `screensaver_components` para `com.gathin.tvhome/.ClockDream`.
- **Controle:** Netflix 4062, YouTube 4065, Prime Video 4099, Disney+ 4141, Stan 4136,
  TCL Channel 4020, engrenagem de Settings 83, verificados no controle real contra
  `/system/usr/keylayout/Generic.kl`. Com `HOME_KEY_SERVICE=1`, `settings_key_keycodes: [83]`,
  `settings_key_panel: true` e `volume_pauses_filter: true`, a engrenagem abre a sobreposição
  Quick Settings do launcher dentro de todos os apps, e um toque seguido de uma pressão mantida dentro de 4
  segundos sobe o volume suavemente por HDMI eARC; uma pressão mantida a frio ainda move um passo.
- O comportamento IR da tecla de energia e a % de CPU ausente em `show_stats` no `rtd6748` estão em
  `docs/TROUBLESHOOTING.md`.

## TCL 65C655 Pro (Turquia)

Um **TCL 65C655 Pro** no mesmo build `G10_4K_GB`, `STT2.230203.001` incremental AS50, no Wi-Fi. O que ele rodou
e o que manteve está no cabeçalho de `debloat.txt`. Os pacotes foram em pequenos lotes em 2026-12-24, com um
reinício antes de o launcher ser instalado e um depois; os pacotes desativados, a tela Início e o Wi-Fi se mantiveram
nas duas vezes.

- **O mesmo nome é vendido em duas plataformas.** O 65C655 Pro em `examples/tcl-55c725/` é um aparelho
  `G03_4K_GB` no Android 11; este é `G10_4K_GB` no Android 12. Verifique `ro.product.name` antes de escolher uma
  lista.
- **Wi-Fi:** a rede salva pertencia a `android.uid.system`, como no 55C655 e ao contrário do 55T7B, então
  setupwraith e launcherx foram em uma única execução, sem precisar reconectar.
