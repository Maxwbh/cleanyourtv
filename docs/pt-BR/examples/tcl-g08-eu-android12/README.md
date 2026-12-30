> Tradução para o português do Brasil de [examples/tcl-g08-eu-android12/README.md](../../../../examples/tcl-g08-eu-android12/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL Smart TV Pro (G08, Android TV 12), firmware europeu

Aparelho TCL `G08`, modelo "Smart TV Pro", produto `G08_4K_GB`, firmware `STT2.221228.001 AS34`, Android 12.
A mesma família de placas G08 das listas C755, QM6K, 85RM7L e dos EUA, na build europeia mais antiga com
Android 12 — a lista dos EUA só bate em parte: esta build não tem o payload ttvs de ACR da Samba, nem
`AirplayAPK`, nem os pré-instalados hotelmenu/channelplus/e-sticker/TV+/usercenter, nem serviços de anúncios
do Android 14.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 31 pacotes a desativar: os 24 do primeiro aparelho e oito da terceira unidade, menos `com.mediatek.backgrounddetection`, que agora fica ligado (#4499); agrupados e comentados |

**Quanto teste há por trás:** um aparelho, 21 de outubro de 2026. Todos os 24 pacotes estão desativados no
aparelho real (`pm list packages -d` verificado) e a TV inicia, toca Live TV/HDMI, e a tecla Source do
controle abre o QuickPanel (verificado por injeção com log `input keyevent 178` → `QuickPanelDialog`).
Aplicado à mão com `pm disable-user --user 0`, não por `tools/disable.sh`.

**O que nos pegou:** uma passagem anterior usando a lista G08 dos EUA desativou `com.tcl.suspension`,
`com.tcl.interactive` e `com.tcl.ttvs`, o que matou a tecla Source do controle (o QuickPanel vive em
`com.tcl.suspension`, iniciado por `TclShortCutKeyManager` como `com.tcl.suspension/.DismissService`) e fez o
`vendor.tcl.tvinput.extend-service` despejar NPEs de null-binder + `com.tcl.tbrowser` a ~10 Hz. Os três foram
reativados e estão listados em `debloat.txt` como linhas comentadas DO-NOT-DISABLE, com a assinatura da
falha.

**Não feito aqui:** nenhum launcher personalizado instalado; o `launcherx` original continua ativado. O
assistente de configuração (`setupwraith`) é mantido ativado aqui, e só deve ser desativado antes de instalar
um launcher personalizado.

Aplicar: `TV_HOST=<tv ip> tools/disable.sh examples/tcl-g08-eu-android12/debloat.txt`
Desfazer: `TV_HOST=<tv ip> tools/restore.sh examples/tcl-g08-eu-android12/debloat.txt`

## Segunda unidade: 75Q7C com AS36, com o launcher

TCL 75Q7C, mesmo produto `G08_4K_GB` e modelo "Smart TV Pro", firmware `STT2.221228.001 AS36` (uma build mais
nova), Espanha, em Ethernet. Testada em 25 de outubro de 2026, um dia, um reinício.

- **A lista foi aplicada sem mudanças.** `com.tcl.browser` não está no AS36. O AS36 acrescenta
  `com.tcl.channelplus`, `com.tcl.esticker`, `com.tcl.usercenter`, `com.tcl.waterfall.overseas` e
  `com.tcl.guard`, que as listas Q7C e G08 dos EUA desativam; eles foram desativados aqui também, e ficaram
  comentados em `debloat.txt` até que alguém convivesse com eles por mais tempo (quatro estão na lista desde a
  terceira unidade). `com.tcl.suspension`, `com.tcl.interactive` e `com.tcl.ttvs` continuaram ativados: a tecla
  Input abriu o painel de fontes o tempo todo.
- **Escolhas do dono, fora da lista:** Chromecast (`com.google.android.apps.mediashell`), AirPlay
  (`com.mediatek.AirplayAPK`, `com.tcl.airplay2` com o daemon), Miracast (`com.tcl.miracast`), YouTube Music,
  o player de mídia USB (`com.tcl.ui_mediaCenter`) e `com.tcl.gallery` foram desativados; a barra de jogos foi
  mantida. `com.google.android.apps.tv.dreamx` (a proteção de tela de fotos do Google) foi desativada e depois
  reativada: ela funciona sem o `launcherx`, depois do `screen_off_timeout` do sistema.
- **Launcher como Home.** Nenhuma rede Wi-Fi estava salva (`dumpsys wifi` não mostrou `cname=`), então
  `FORCE_SETUPWRAITH=1 tools/disable.sh` com `launcherx` e `setupwraith` foi seguro. Ele desativou o
  `launcherx` na mesma execução: o Projectivy Launcher estava instalado, então a proteção da tela Início viu outro app
  que poderia assumir a tela Início, como projetado. Depois,
  `STOCK_LAUNCHER=none INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 launcher/build-and-install.sh`
  (`STOCK_LAUNCHER=none` porque o script não conhece o Projectivy). Depois de um reinício a tela Início era o novo
  launcher, os dois assistentes de teclas estavam vinculados, e todos os pacotes desativados continuaram
  desativados.

### Botões do controle (o controle desta unidade)

Lidos do `logcat` (`handleKeyBeforeQueueing ... keyCode=`) enquanto se apertavam os botões reais. Home, Input,
o microfone, Netflix, Prime Video e Disney+ funcionaram sem nenhum mapeamento (o firmware da TCL os trata).

| Botão | Keycode | Mapeado com |
|---|---|---|
| Configurações (engrenagem) | 83 | `settings_key_keycodes: [83]`, `HOME_KEY_SERVICE=1` |
| YouTube | 4065 (não 190 como na lista Q7C) | `app_keys`, `INPUT_KEY_SERVICE=1` |
| TCL | 4020 | `app_keys` |
| Media | 4057 | sem mapeamento |

**A troca:** com os assistentes vinculados, manter Volume + pressionado anda um passo por aperto em vez de
subir continuamente, como na G09 em
[`docs/devices/tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md). O `logcat`
mostrou um `ACTION_DOWN` e uma mudança de volume para um manter de dois segundos. `consume_volume_keys` não
trouxe a subida de volta: a repetição do próprio launcher nunca rodou, então os assistentes não parecem ver a
tecla de volume nesta build. O dono ficou com os botões.

## Terceira unidade: 50C805X1 com AS34, com o launcher

TCL 50C805X1, mesmo produto `G08_4K_GB` e modelo "Smart TV Pro", firmware `STT2.221228.001 AS34` como o
primeiro aparelho, França, no Wi-Fi. Aplicado em 23 de outubro de 2026 com `tools/disable.sh` e usado até 26
de outubro; todos os pacotes desativados continuavam desativados depois de dois reinícios.

- **Os pré-instalados do AS36 também estão neste aparelho AS34.** Ele traz `com.mediatek.AirplayAPK`,
  `com.tcl.channelplus`, `com.tcl.esticker`, `com.tcl.usercenter`, `com.tcl.waterfall.overseas` e
  `com.tcl.guard`, então eles dependem do aparelho ou da região, não da build. Os quatro primeiros ficaram
  desativados por três dias sem que nada fizesse falta e agora estão em `debloat.txt`. `com.tcl.guard` não:
  desativado, o sistema tentava iniciar o `.memorymanager.TGuardService` dele a cada 5 segundos
  (`Unable to start service ... not found` no `logcat`), e as tentativas pararam quando ele foi reativado.
- **Acrescentados à lista:** o feedback do Google, a sincronização do calendário, `onetimeinitializer` e Play
  Games.
- **Escolhas do dono, fora da lista:** YouTube Music, Rakuten TV (`tv.wuaki.apptv`) e o player de mídia USB
  (`com.tcl.ui_mediaCenter`) foram desativados; TTS, AirPlay (`com.mediatek.airplaydaemon` com `AirplayAPK` e
  `com.tcl.airplay2`) e MagicConnect foram mantidos. `com.tcl.browser` não está neste aparelho.
- **Launcher como Home.** O `setupwraith` era dono de uma rede Wi-Fi salva que a TV não usava mais
  (`dumpsys wifi`, `cname=com.google.android.tungsten.setupwraith`). Depois que ela foi esquecida nas
  Configurações, `tools/disable.sh` desativou o `setupwraith` sem `FORCE_SETUPWRAITH`, e
  `launcher/build-and-install.sh` encontrou o `launcherx` e o desativou.
- **A transmissão continua funcionando com o `setupwraith` desativado**, depois de um reinício: o YouTube em um
  celular passou na verificação do dispositivo Cast (challenge e response `CastV2.Authenticate` no log do
  `cast_shell`) e tocou, e o mesmo aconteceu com uma transmissão para o Default Media Receiver. Este aparelho
  não mostra a falha "Untrusted device" (dispositivo não confiável) de
  [TROUBLESHOOTING](../../TROUBLESHOOTING.md); o único vestígio é o app de voz (`katniss`) registrando
  `Failed to get cast id and certificate from Content Provider`, sem nada visível.
- **Voz, com `com.tcl.eva` desativado:** o microfone funciona e os comandos de apps ("open Netflix")
  funcionam. Uma busca por um filme não abre nada, porque a página de resultados é do `launcherx` (a entrada
  sobre busca por voz em TROUBLESHOOTING).

### Botões do controle (o controle desta unidade)

Com o `launcherx` desativado e sem assistente de teclas, Netflix, Prime Video, YouTube, TCL Channel e TCL Home
não faziam nada. Web ainda abria a Play Store. Códigos lidos do `logcat`
(`handleKeyBeforeQueueing ... keyCode=`, `scanCode=`) enquanto se apertavam os botões reais:

| Botão | Keycode | Scancode |
|---|---|---|
| Netflix | 4062 | 242 |
| Prime Video | 4099 | 752 |
| YouTube | 4065 | 245 |
| TCL Channel | 4020 | 456 |
| TCL Home | 4137 | 204 |
| Configurações (engrenagem) | 83 | |

`app_keys` por scancode (`scan:242:...`) com `INPUT_KEY_SERVICE=1` os fez funcionar, ao custo da subida do
volume, como na segunda unidade: com qualquer assistente de teclas vinculado, manter o volume pressionado
andava um passo; sem nenhum, ele sobe continuamente. Reativar o `launcherx` para atender os botões também não
funciona: ele toma a tela Início de volta assim que é ativado.

## Quarta unidade: 55C7K com STT2.221228.001, com o launcher

TCL 55C7K, mesma família de build `STT2.221228.001` (firmware europeu com Android 12), no Wi-Fi. Aplicado em
26 de outubro de 2026 em duas sessões com `tools/disable.sh` e `launcher/build-and-install.sh`; reiniciado
duas vezes, todos os pacotes desativados continuaram desativados, e a tela Início e o Wi-Fi voltaram a cada vez. Um
dia, não semanas.

- **O modelo 55C7K também vem com este firmware Android 12**, não só com o Android 14 /
  build `UTT2.250416.001 AU02` de [`examples/tcl-55c7k-uk`](../../../../examples/tcl-55c7k-uk). O launcher original
  (`com.google.android.apps.tv.launcherx`) e o assistente de configuração
  (`com.google.android.tungsten.setupwraith`) são os mesmos das outras unidades daqui.
- **A limpeza cresceu de pontual para ampla.** A primeira sessão desativou cinco apps por escolha
  (`com.google.android.play.games`, `com.google.android.videos`, `com.tcl.smartalexa`,
  `com.tcl.magiconnectfree`, `com.tcl.gamebar`). Uma segunda sessão acrescentou a limpeza de
  rastreamento/telemetria do `debloat.txt` desta pasta: `com.tcl.logkit` (o envio de logs da TCL),
  `com.tcl.dashboard` e `com.tcl.messagebox` (promoções push), os de demo de loja
  `com.tcl.exhibit`/`com.tcl.esticker`, `com.tcl.usercenter`, `com.tcl.waterfall.overseas`,
  `com.tcl.partnercustomizer`, `com.tcl.tv.tclhome_passive`, os apps de ajuda, `com.tcl.UpdatePeripheral`, as
  sobras de parceiro/feedback do Google, os `backgrounddetection`/`network` da MediaTek, as três webviews
  duplicadas e `com.android.printspooler` — mais `com.google.android.apps.tv.dreamx` depois que a proteção de
  tela ClockDream assumiu. Apps opcionais que o dono não usa também foram desativados: AirPlay (os três
  pacotes), `com.tcl.channelplus`, `com.tcl.ui_mediaCenter`, `com.tcl.gallery`, `com.tcl.t_solo`. Mantidos a
  pedido do dono: Miracast (`com.tcl.miracast`) e a camada de voz da TCL (`com.tcl.eva`). 37 pacotes
  desativados no total; `android.autoinstalls.config.google.gtvpai` foi pulado pela verificação de segurança
  de driver de entrada do `disable.sh`. As listas de aplicar/desfazer do dono ficam em uma pasta `work/`
  privada (no gitignore), não nesta pasta.
- **Launcher como Home.** O `setupwraith` era dono da rede Wi-Fi salva (`dumpsys wifi` →
  `cname=com.google.android.tungsten.setupwraith`); depois que o dono a esqueceu e se conectou de novo nas
  Configurações, `tools/disable.sh` desativou o `setupwraith` sem `FORCE_SETUPWRAITH`.
  `launcher/build-and-install.sh` foi executado com `STOCK_LAUNCHER=none` (o `launcherx` deste aparelho não
  está na lista de originais conhecidos do script); depois de um reinício a tela Início era
  `com.gathin.tvhome/.MainActivity`, confirmada por `dumpsys activity activities`.
- **Atalho de Live TV** definido como `com.tcl.tv` em `launcher/app/src/main/res/values/config.xml` para este
  aparelho (o padrão embutido aponta para um pacote MediaTek que não está presente aqui). Uma recompilação
  precisa dessa edição de uma linha, ou de `live_tv_package` em um tema enviado.
- **Layout de seis colunas + papel de parede nature-calm** por meio de um tema pessoal mesclado de
  `themes/nature-calm`: dock = Netflix, Prime Video, YouTube, JioHotstar, SmartTube, Sun NXT. Doze fotos
  calmas de natureza (Wikimedia Commons, CC BY/CC BY-SA) se alternam a cada 5 minutos com legendas de lugar +
  fotógrafo, sobre uma dock de vidro fosco a 40% de opacidade; `wallpaper_true_color` está ligado (o aparelho
  tem ~2.4 GB de RAM). A mesclagem mantém as seis colunas, a ordem da dock e os remapeamentos de botões
  abaixo. A proteção de tela de fotos do Google (`dreamx`) foi desativada; a proteção de tela do sistema foi
  definida como `com.gathin.tvhome/.ClockDream` com `clock_wallpaper: true`, então o relógio flutua sobre as
  imagens do papel de parede em vez de um preto liso.
- **Botões do controle.** Com o `launcherx` desligado, os botões YouTube e Disney+ não faziam nada até o
  `HomeKeyService` mapeá-los. Scancodes lidos com `getevent -lt`:

  | Botão | Scancode | Mapeado com |
  |---|---|---|
  | YouTube | 245 | `app_keys: scan:245:org.smarttube.stable` |
  | Disney+ | 762 | `app_keys: scan:762:in.startv.hotstar` |
  | Configurações (engrenagem) | 233 | `app_keys: scan:233:settings` |

  O scancode do YouTube bate com o da terceira unidade. `HomeKeyService` está vinculado sozinho
  (`InputKeyService` não é necessário para estes), e `app_keys` é lido pelo `HomeKeyService` também (ele trata
  primeiro as entradas por scancode, HomeKeyService.java linha 263). `APP_AUTO_START` foi definido como
  `allow` com `appops write-settings`, como na unidade C7K-UK, para o assistente se revincular depois de um
  reinício.

  **O botão de engrenagem deste controle envia o scancode 233 (`KEY_FORWARDMAIL`), não o keycode 83
  (`KEYCODE_NOTIFICATION`) como faz o botão de engrenagem da terceira unidade.** Como `settings_key_keycodes`
  (uma chave de tema, keycodes do Android) não consegue corresponder a um scancode que mapeia para
  `KEYCODE_UNKNOWN`, e `settings_key_scancodes` só existe no `config.xml`, o botão de engrenagem é mapeado via
  `app_keys` com a ação `settings`: `scan:233:settings`. Outros donos de 55C7K cujo botão de engrenagem não
  faz nada depois que o `launcherx` é desativado devem capturar o scancode deles com `getevent -t`
  (`adb shell 'timeout 12 getevent -t'`; a linha `0001 <hex> 00000001` é o scancode, em hexadecimal: escreva-o
  em decimal, `00e9` é 233) e usar a mesma forma `scan:<code>:settings`.
- **A troca do volume vale aqui também.** Com o `HomeKeyService` vinculado, manter o volume pressionado anda um
  passo por aperto em vez de subir continuamente; limpar o assistente restaura a subida. O dono manteve os
  dois mapeamentos de botões e aceitou o volume em passos, como na segunda e na terceira unidades.
