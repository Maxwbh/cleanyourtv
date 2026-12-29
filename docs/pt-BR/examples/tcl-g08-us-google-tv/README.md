> Tradução para o português do Brasil de [examples/tcl-g08-us-google-tv/README.md](../../../../examples/tcl-g08-us-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 75T7 (G08, Google TV, Android 14), firmware dos EUA

TCL 75" T7 Series 4K 144Hz QLED (`75T7`), device `G08`, modelo "Smart TV Pro", product `G08_4K_US`, firmware
`UTT2.250416.001 AU16`, MediaTek `tcl9618` / `mt5896`, cerca de 2,4 GB de RAM. A mesma placa G08 das listas C755,
QM6K e 85RM7L, no build dos EUA.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 37 pacotes desativados, agrupados e comentados |

**Quanto teste há por trás:** um aparelho, 20 e 21 de outubro de 2026. Os primeiros 35 pacotes foram desativados
e sobreviveram a um reinício; o launcher original e o assistente de configuração foram desativados depois, para
um launcher próprio, e ainda não passaram por um reinício. Foi feito à mão com `pm disable-user`, não com
`tools/disable.sh`, então as linhas Apply e Undo no cabeçalho da lista são as padrão do repositório, não algo
executado neste aparelho.

## O que é diferente das outras listas G08

- **Pré-cargas de streaming dos EUA** (Disney+, Hulu, Tubi, Max, Prime Video, YouTube TV, Google TV, Play Games)
  estão no aparelho e aqui estão desligadas por escolha. Comente-as se você as usa.
- **`com.tcl.dashboard`, `com.tcl.hearaid` e `com.tcl.t_solo`** estão desativados aqui; a lista do C755 os
  mantém. Nenhum problema foi notado em uso leve (Home, YouTube, Netflix e outros apps abrindo), mas as entradas
  HDMI, a TV ao vivo, a voz, a transmissão, as caixas de som sem fio da TCL e o auxiliar auditivo não foram
  testados especificamente depois. `com.tcl.channelplus` (a entrada FAST TCL Live) foi desativado, então
  verifique se a TV ao vivo ainda abre para você.
- **Deixados como estavam:** `com.tcl.ttvs`, `com.tcl.partnercustomizer`, `com.tcl.interactive`,
  `com.tcl.smartlink.core`. A lista do C755 desativa alguns deles; eles não foram tentados neste aparelho.

## Notas para este aparelho

- A rede Wi-Fi salva pertence a `com.google.android.tungsten.setupwraith` (`dumpsys wifi | grep cname`).
  Esqueça a rede e conecte-se a ela de novo nas Configurações antes de desativar o assistente, ou ela some junto
  com ele e o ADB vai junto.
- Desativar só a `RecoveryActivity` do assistente é recusado: `Shell cannot change component state`. Com o
  launcherx desligado e o assistente ainda ligado, a tela Início cai em `setupwraith/.RecoveryActivity`.
- A Depuração sem fio se desliga sozinha a cada reinício e volta em uma nova porta: anote a porta nas Opções do
  desenvolvedor a cada vez.
- O assistente de configuração, o launcherx e a proteção de tela Ambient (`dreamx`, deixada ativada aqui) são os
  primeiros a olhar se a tela Início ou a proteção de tela se comportarem mal depois de uma atualização do sistema.

## Segunda unidade: TCL 55Q77K

TCL 55Q77K, 55", modelo "Smart TV Pro", product `G08_4K_US`, tipo de cliente `TCL-NA-MT9653-S1` (MediaTek
MT9653), o mesmo firmware `UTT2.250416.001 AU16`. Na porta Ethernet, alto-falantes da TV, nada no USB.
Configurado em 23 de outubro de 2026: esta lista sem os pacotes do AirPlay, o navegador da TCL e os apps de
streaming (mantidos por aquele dono), depois o launcherx e o assistente de configuração para um launcher próprio.
Tudo passou por um reinício no mesmo dia.

- **O Wi-Fi salvo pelo assistente de configuração em um aparelho com Ethernet.** Quatro redes salvas pertenciam a
  `com.google.android.tungsten.setupwraith` (`dumpsys wifi | grep cname`), embora o aparelho estivesse na
  Ethernet. Desativar o assistente as apagou, como o Android faz, e nada mais: o endereço em `eth0` e o ADB
  continuaram. Conecte-se ao Wi-Fi de novo nas Configurações se o aparelho algum dia voltar a ele; uma rede salva
  lá pertence às Configurações e permanece.
- **O modo somente apps** (Configurações > Contas e login > a conta) vive no launcherx. Com o launcherx
  desativado, a chave some; ative o launcherx, mude, desative o launcherx de novo. O Google TV retoma a tela Início no
  momento em que o launcherx é ativado, com ou sem `set-home-activity`, então torne o novo launcher a tela Início de
  novo depois e verifique `mFocusedApp`.
- **A depuração de rede** na porta 5555 voltou sozinha depois do reinício nesta unidade.

### As teclas do controle com o launcherx desativado

O controle é o `BT_RC923A_B1` por Bluetooth (vendor `0x0417`, product `0x0304`). O layout de teclas dele não tem
entrada para as teclas de app, então o kernel informa `KEY_UNKNOWN` (scancode 240) e a camada de entrada da TCL
mapeia o HID usage (`MSC_SCAN` em `getevent -lt`) para um keycode; o `logcat` mostra cada um como uma linha
`TIDD:`.

| Tecla | HID usage | Keycode | Com o launcherx desativado |
| --- | --- | --- | --- |
| Settings | `0x000c0055` | `NOTIFICATION` (83) | chega à janela em foco; `settings_key_keycodes` do launcher a atende na tela Início |
| Netflix | `0x000c0051` | 4062 | chega à janela em foco, nada abre |
| Prime Video | `0x000c005f` | 4099 | chega à janela em foco, nada abre |
| YouTube | `0x000c0057` | `BUTTON_3` (190) | uma tecla global: o Android a envia ao `GlobalKeyListener_Receiver` do launcherx, nenhuma janela a vê |
| Apple TV | `0x000c0086` | 4160 | chega à janela em foco, nada abre |
| TCL tv+ | `0x000c0150` | 4184 | o `TclShortCutKeyManager` da TCL inicia `tcl://com.tcl.tvplus`, que falha com o TCL TV+ desativado |
| Disney+ | `0x000c004d` | 4141 | ainda abre: a própria TCL o inicia (códigos da sexta unidade) |

Input, Voltar, Home, a tecla do Assistant e o volume funcionam como antes. `dumpsys window policy` lista as teclas
globais que vão para o launcherx neste build: `GUIDE`, `BUTTON_3`, `PROFILE_SWITCH`, `FEATURED_APP_1` e
`MACRO_1`.

Como quatro das teclas chegam à janela em foco, uma tela inicial pode atendê-las enquanto está na tela, sem nenhum
assistente de acessibilidade; dentro de outro app elas vão para aquele app. O YouTube precisa de um assistente que
filtre teclas (`InputKeyService` com `app_keys` `190:com.google.android.youtube.tv`), e, com só esse assistente
vinculado, uma tecla de volume mantida pressionada também deu um passo por toque aqui, com os alto-falantes da TV
e sem soundbar
([TROUBLESHOOTING](../../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir)).
Aquele dono manteve a rampa do volume e ficou sem a tecla YouTube.
## Terceira unidade: TCL 55Q77K no Wi-Fi

TCL 55Q77K, modelo "Smart TV Pro", o mesmo firmware `UTT2.250416.001 AU16`, no Wi-Fi. Configurado em 25 de
outubro de 2026 com esta lista menos os apps de streaming, o AirPlay e a Alexa (mantidos por aquele dono), depois
o assistente de configuração e o launcherx para o launcher de referência. Tudo passou por um reinício no mesmo
dia.

- **Uma rede pertencente ao assistente que as Configurações não listam.** Depois de esquecer e conectar de novo a
  rede atual nas Configurações, o `tools/disable.sh` ainda pulava o assistente: uma rede mais antiga salva durante
  a configuração inicial também pertencia a ele, e Configurações > Rede e Internet lista só redes ao alcance,
  então não dava para esquecê-la ali. `tools/tv.py 'cmd wifi list-networks'` mostra todas as redes salvas com o
  id; `tools/tv.py 'cmd wifi forget-network <id>'` removeu a obsoleta, a rede atual continuou conectada, e o
  `tools/disable.sh` então desativou o assistente sem `FORCE_SETUPWRAITH`.
- **Ligar a TV** cai na nova tela Início (`logcat -b events -d | grep wm_set_resumed_activity`); o firmware não abre a TV
  ao vivo sozinho, então nem `power_on_home` nem `boot_to_live_tv` são necessários.
- **Todas as teclas de app de volta com um assistente.** Com `INPUT_KEY_SERVICE=1` e estes `app_keys`, a Netflix,
  o YouTube, o Prime Video, o Apple TV e a tecla Settings voltaram a abrir os destinos, apertadas no controle
  real. O TCL TV+ é desativado por esta lista, então a tecla dele (4184) pode abrir qualquer outro app;
  `83:settings` atende a tecla Settings pelo mesmo assistente, sem `HOME_KEY_SERVICE`. O Disney+ não precisa de
  entrada: a TCL ainda o abre sozinha.

  ```xml
  <string-array name="app_keys" translatable="false">
      <item>4062:com.netflix.ninja</item>
      <item>190:com.google.android.youtube.tv</item>
      <item>4099:com.amazon.amazonvideo.livingroom</item>
      <item>4160:com.apple.atve.androidtv.appletv</item>
      <!-- the TCL TV+ button, free once TCL TV+ is disabled: 4184:<package of your choice> -->
      <item>83:settings</item>
  </string-array>
  ```

  A troca do volume mantido descrita acima se aplica a este assistente; ela não foi medida nesta unidade.

## Quarta unidade: Cast e o freezer

Outro aparelho `G08_4K_US` no `UTT2.250416.001 AU16`, no modo básico do Google TV sem conta, com o launcherx e o
assistente de configuração desativados para um app de Home próprio. Visto em 22 e 23 de outubro de 2026.

- **O Cast congelou.** Com o launcherx desligado, o `com.google.android.apps.mediashell` ficava no estado em cache
  e o freezer do Android 14 o parava a cada poucos minutos (`isFrozen=true`, `curProcState=19`, e
  `ActivityManager: freezing <pid> com.google.android.apps.mediashell` no `logcat`). Os celulares encontravam a TV
  devagar ou nem a encontravam, e uma vez as conexões 8009 dele ficaram em `CLOSE_WAIT`. Fazer o app de Home se
  vincular ao `.CastReceiverService` (ação `com.google.cast.action.BIND`) o manteve em `vis (service)` em
  `dumpsys activity oom`, e ele não congelou desde então. Detalhes e a limitação em
  [TROUBLESHOOTING](../../TROUBLESHOOTING.md#trabalhando-na-tv), em "Casting disappears although the Cast
  receiver is still running".
- **Reinstalar o app de Home pode mudar a TV para uma entrada.** Enquanto a tela Início reinicia, o player `com.tcl.tv`
  da TCL é o próximo na pilha de volta: ele retoma, sintoniza de novo a última entrada (aqui, a entrada AirPlay) e
  fica na frente. `am force-stop com.tcl.tv` antes de `pm install -r` evita isso.

## Quinta unidade: um aparelho de 98 polegadas no AU14

Um aparelho `G08_4K_US` de 98 polegadas, modelo "Smart TV Pro", tipo de cliente `TCL-NA-MT9653-S1`, firmware
`UTT2.250416.001 AU14` (mais antigo que o AU16 acima), no Wi-Fi, com uma soundbar em HDMI eARC. O firmware dele
informa `ro.odm.tcl.panel_size` 55, então essa propriedade não diz nada sobre o tamanho real. Configurado em 13 de
novembro de 2026 com esta lista menos AirPlay e Prime Video (mantidos pelo dono), mais `com.tcl.ttvs` e
`com.tcl.UpdatePeripheral`, que o dono queria desligados (sem atualizações de firmware nem de soundbar); depois
o launcherx e o assistente de configuração para o launcher de referência. Dois dias de uso, vários reinícios.

- **O `com.tcl.ttvs` foi desligado sem problemas.** `dumpsys package` mostra o que ele carrega: o atualizador de
  firmware da TCL (`versionUpdateApp`, as telas de atualização do sistema), telemetria de BI, o serviço ACR da
  Samba TV (`SambaVideoService`), ganchos de T-Cast e Alexa. Com ele desativado, a tela Início, o menu Input, a TV ao
  vivo, a troca de HDMI a partir de um app, as Configurações, o Cast e o AirPlay continuaram funcionando. O custo:
  Configurações > Sistema > Sobre > Atualização do sistema precisa dele, então a TV não recebe atualizações de
  firmware até que seja ativado de novo.
- **O AirPlay nunca apareceu, e o debloat não era o motivo.** O `logcat` repetia
  `FAIRPLAY_CA: ... Failed to call MTTZ_MFI_CopyCertFromTEE()` e `FairplayKey status = false`: o aparelho não
  tinha a chave Apple AirPlay instalada. Reativar todos os pacotes desta lista e reiniciar não mudou nada. Abrir
  Configurações > Sistema > AirPlay and HomeKit Settings > Apple AirPlay and HomeKit fez o `com.tcl.airplay2`
  baixar a chave da TCL e gravá-la no TEE (negações do SELinux em `/dev/tee0` são registradas durante a gravação,
  mas ela dá certo). A TV então anunciou `_airplay._tcp`, e a chave continuou depois de reinícios com
  `com.tcl.ttvs` desativado. Detalhes em
  [TROUBLESHOOTING](../../TROUBLESHOOTING.md#trabalhando-na-tv).
- **Energy Modes > Increased ("Always connected") deixa o Low Power Standby ligado.** `low_power_standby_enabled`
  continua em 1 e o firmware o devolve a 1 a cada boot, então os apps perdem a rede enquanto a TV dorme
  (`blocked=LOW_POWER_STANDBY` em `dumpsys netpolicy`). Só o sistema e o shell podem gravar essa configuração.
## Sexta unidade: TCL 55Q77K com a tela inicial do Google TV mantida

TCL 55Q77K, modelo "Smart TV Pro", product `G08_4K_US`, o mesmo firmware `UTT2.250416.001 AU16`, no Wi-Fi, com os
alto-falantes da TV, controle `BT_RC923A_B1`, uma conta Google conectada. Configurado em 14 de novembro de 2026
com `tools/disable.sh`: esta lista sem o AirPlay (mantido por aquele dono) e com o launcherx mantido ativado, mais
o Pluto TV e o app Roku, que este aparelho tinha em /data/app (comentados na lista). A rede Wi-Fi salva pertencia
ao assistente de configuração, então foi esquecida e conectada de novo nas Configurações antes de o assistente ser
desativado, como nas notas acima. Tudo passou por um reinício no mesmo dia, e cada tecla abaixo foi apertada no
controle real.
### Por que o launcherx ficou ativado
Com o launcherx desativado e o novo launcher como Início, o microfone mostrava o ícone de escuta no canto e mais
nada. O Assistant encerra a sessão alguns milissegundos depois de iniciá-la, e o `logcat` traz:
```
I/katniss_search_KatnissVoiceInteractionSession: #onHandleAssist
I/katniss_search_KatnissVoiceInteractionSession: AccountIdMissing
```
Parece ser uma terceira forma das falhas de voz em
[TROUBLESHOOTING](../../TROUBLESHOOTING.md#trabalhando-na-tv) ("Sorry, not available in this profile yet"
e os resultados de voz que nunca abrem): a conta estava conectada, e ativar o launcherx de novo resolveu. As
teclas Settings, Netflix e YouTube não faziam nada no mesmo estado. O que manteve todas:
- launcherx ativado, e `stock_home_redirect` definido como `com.google.android.apps.tv.launcherx` em
  `launcher/app/src/main/res/values/config.xml`.
- `launcher/build-and-install.sh` executado em `launcher/` com `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1`. O script
  verifica que a tela Início resolve para o novo launcher, então foi executado enquanto o launcherx ainda estava
  desativado, e o launcherx foi ativado depois com `pm enable --user 0 com.google.android.apps.tv.launcherx`.
- A tela Início e o ligar da TV caem no novo launcher. O Google TV aparece por um instante no boot antes do
  redirecionamento.
- O microfone e as teclas Netflix, YouTube, Settings e Apple TV então funcionam como num aparelho de fábrica. Ao
  contrário do Philips TA5 em
  [As teclas de app pararam de funcionar depois que o launcherx foi reativado para o redirecionamento](../../TROUBLESHOOTING.md#os-botões-de-apps-pararam-de-funcionar-depois-que-o-launcherx-foi-reativado-para-o-redirecionamento),
  nenhum passo de `appops` foi necessário.
- O mesmo assistente atende os `app_keys` das teclas cujos apps a lista desativa. Estas foram as escolhas do
  dono; qualquer pacote funciona:
  ```xml
  <item>4099:com.stremio.one</item>          <!-- Prime Video button -->
  <item>4141:com.spotify.tv.android</item>   <!-- Disney+ button, free once Disney+ is disabled -->
  <item>4184:com.cbs.ott</item>              <!-- TCL TV+ button, free once TCL TV+ is disabled -->
  ```
### Volume mantido com as teclas remapeadas
A troca que a terceira unidade não mediu, medida aqui com `key_filter` ligado:
- Enquanto o assistente filtra teclas, uma tecla de Volume mantida pressionada move um passo e para.
- `consume_volume_keys` não mudou nada: o assistente nunca recebe as teclas de volume nesta placa, como no Xiaomi
  MOEU0 e no Sony VU3 em
  [TROUBLESHOOTING](../../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir).
- `"volume_pauses_filter": true` no `config.json` do tema, enviado com `tools/theme.sh`, traz a rampa de volta
  como toque-e-segure: toque em Volume uma vez, depois segure dentro de 4 s. Uma pressão mantida a frio ainda move
  um passo. Durante esses 4 s uma tecla remapeada vai para a TCL em vez disso e nada abre; aperte-a de novo depois
  da pausa.
- É uma chave de tema, então um tema enviado depois também precisa dela no próprio `config.json`.
### Mais teclas do controle
Lidas de `getevent -lt` e das linhas `TIDD:` no `logcat`, como na segunda unidade, com o launcherx ativado:
| Tecla | HID usage | Keycode | Faz |
| --- | --- | --- | --- |
| Input | `0x000c0049` | `TV_INPUT` (178) | a barra de entradas da TCL na parte de baixo (`com.tcl.suspension`) |
| ☰ | `0x000c0050` | 4514 | o painel de configurações rápidas da TCL |
| 123 | `0x000c0052` | 4056 | fora da TV ao vivo, a TCL mostra "This page does not support virtual remote" |
| ⓘ | `0x000c0076` | `INFO` (165) | nada na tela Início |
| Channel + / - | `0x000c009c` / `0x000c009d` | `CHANNEL_UP` (166) / `CHANNEL_DOWN` (167) | nada na tela Início |
### Configurações de privacidade
- **TCL:** Configurações > Privacidade > Terms & Privacy (`com.tcl.useragreement`). Desmarcar "Terms of User
  Experience Improvement Program" e "Share Diagnostics Data" e apertar Agree muda
  `settings get global tcl_uxp_status` de 1 para 0. O `com.tcl.ttvs` ainda inicia `BIService`, `UsagestService` e
  `TrackDataService` depois de um reinício, então não dá para ver pelo shell se eles enviam menos. O
  `SambaVideoService` dele (ACR da Samba TV) não estava rodando.
- **Google:** Usage & Diagnostics (Configurações > Privacidade) é um slice do assistente de configuração
  (`com.google.android.settings.usage.UsageDiagnosticsPreferenceProvider` no setupwraith), então, com o
  assistente desativado, o OK nele não abre nada. Desligue antes de aplicar a lista, ou ative o setupwraith,
  mude e aplique a lista de novo.

## Sétima unidade: TCL 75QM8K no Canadá, sem assistente de teclas

TCL 75" QM8K, modelo "Smart TV Pro", device `G08`, product `G08_4K_US`, firmware `UTT2.250416.001 AU14` (como na
quinta unidade), Android 14, no Wi-Fi, nada no USB, áudio por uma soundbar. Configurado em 11 de novembro de 2026
com `tools/disable.sh` em três lotes, depois o launcherx e o assistente de configuração desativados para o
launcher de referência com `launcher/build-and-install.sh`. Observado de 11 a 29 de novembro de 2026, em uso
diário com vários reinícios.

- **O que foi aplicado:** esta lista menos Disney+, Prime Video, Play Games e os três pacotes do AirPlay (mantidos
  pelo dono). O Assistant e o Chromecast foram mantidos como a lista já faz. `com.tcl.repairguide`,
  `com.hulu.livingroomplus`, `com.wbd.stream`, `com.google.android.videos` e
  `com.google.android.youtube.tvunplugged` não estão neste aparelho; os apps de streaming canadenses que ele
  tinha eram instalações do próprio dono e foram deixados como estavam.
- **Assistente de configuração e Wi-Fi:** como em "Notas para este aparelho". A rede salva pertencia ao
  setupwraith; esquecê-la e conectar de novo nas Configurações bastou aqui (sem rede obsoleta como na terceira
  unidade). A primeira execução de `launcher/build-and-install.sh`, feita antes de o assistente ser desativado,
  parou com a tela Início em `setupwraith/.RecoveryActivity` e devolveu o launcherx; depois que o assistente foi
  desativado, a segunda execução tornou o novo launcher a Home.
- **Reinícios:** os mesmos pacotes desativados antes e depois do primeiro reinício, e ligar a TV cai na nova
  Home, como na terceira unidade. Em quase três semanas, nada voltou a se ligar sozinho.
- **As teclas do controle funcionaram sem assistente de teclas.** Com o launcherx desativado e sem usar nem
  `INPUT_KEY_SERVICE` nem `HOME_KEY_SERVICE`, as teclas de app, Input e Settings abriram os destinos no controle
  real, no dia e ainda em 29 de novembro. Isso difere da terceira unidade (teclas de app de volta só com o
  assistente) e da sexta (as teclas não faziam nada até o launcherx ser ativado de novo). Os apps por trás das
  teclas de app foram todos mantidos ativados aqui. A voz não foi testada. O volume mantido não foi verificado: o
  controle da própria soundbar faz o volume.
- **A transmissão (cast) a partir de um celular funcionou** com o launcherx desativado e nada se vinculando ao
  receptor Cast, em uso normal ao longo dessas semanas. O estado de freezer do `mediashell` (quarta unidade) não
  foi verificado.
- **A TV ao vivo e as entradas HDMI** continuam trocando pelo menu Input.
- **Depuração sem fio depois de um reinício:** como nas notas, ela se desliga sozinha. Também mostrou "IP address
  unavailable" enquanto o aparelho estava no Wi-Fi, até ser desligada e ligada de novo. O pareamento com código
  funcionou.
- **O DNS privado** (`dns.adguard-dns.com`) funciona neste aparelho; o YouTube e os outros apps reproduzem com
  ele ligado.

## Oitava unidade: TCL 65Q750G com o assistente de teclas

TCL 65" Q750G, modelo "Smart TV Pro", device `G08`, product `G08_4K_US`, firmware `UTT2.250416.001 AU14` (como
na quinta e na sétima unidades), Android 14, no Wi-Fi. Configurado em 5 de dezembro de 2026 com `tools/disable.sh`
em quatro lotes, com uma captura de tela depois de cada um, depois o launcherx e o assistente de configuração para
o launcher de referência. Todos os 26 pacotes desativados continuavam desativados depois de um reinício. Um dia
de uso até agora.

- **O que foi aplicado:** esta lista menos as pré-cargas de streaming, o AirPlay, o navegador da TCL,
  `com.google.android.onetimeinitializer` e `com.google.android.syncadapters.calendar` (mantidos pelo dono, assim
  como o Assistant, o Chromecast, a barra de jogos, o atualizador da soundbar e o atualizador de firmware da TCL).
  `com.tcl.repairguide` não está neste aparelho. Além da lista: `com.tcl.smartlink.core` (o instalador silencioso
  de apps da TCL) e os webviews sobressalentes `com.tcl.android.webview` e `com.mediatek.support.webview`, que
  ficam comentados no fim do grupo de extras até terem mais de um dia de convivência.
  `com.mediatek.backgrounddetection` foi mantido ligado para a espera profunda, como a
  [lista AU Android 14](../tcl-g08-au-android14/README.md) explica.
- **Assistente de configuração e Wi-Fi:** a rede salva pertencia ao setupwraith, como em "Notas para este
  aparelho".
- **As teclas de app precisaram do assistente, como na terceira unidade.** Com o launcherx desativado, Netflix,
  YouTube, Prime Video, Apple TV e Settings não faziam nada; a sétima unidade, no mesmo firmware AU14, não viu
  isso. O `InputKeyService` do launcher com os `app_keys` da terceira unidade (`4062`, `190`, `4099`, `4160`,
  `83:settings`) volta a atendê-las: cada uma foi apertada no controle real e abriu o destino. Input e o microfone
  funcionam como antes.
- **Volume mantido:** com o assistente ligado, uma pressão mantida a frio move um passo.
  `volume_pauses_filter` definido como `true` em `launcher/app/src/main/res/values/config.xml` dá o
  toque-e-segure, como medido na sexta unidade. Um tema enviado depois sobrepõe o `config.xml`, então precisa de
  `"volume_pauses_filter": true` no próprio `config.json`.
- **Blocos ocultos:** `com.tcl.tv` (Inputs > Live TV já o cobre) e `com.tcl.partnercustomizer` ("TCL Channel"),
  por meio de `hidden_apps`; `live_tv_package` é `com.tcl.tv`.
- **Ligar a TV** cai na nova tela Início; o firmware não abre a TV ao vivo sozinho.
- **Tela:** `wm size` informa 3840x2160 físico com um override de 1920x1080. O override já estava lá antes de
  qualquer mudança e é uma configuração da própria TCL; deixe-o.
- **Ainda não verificado:** transmissão (cast) a partir de um celular ao longo de vários dias (o problema do
  freezer da quarta unidade), TV ao vivo com antena e as entradas HDMI além da abertura do painel Input.
## Nona unidade: TCL 55A400U, uma tela Início própria com o papel de Assistant repassado
TCL 55A400U (série A400, 55"), device `G08`, product `G08_4K_US`, firmware `UTT2.250416.001 AU16` (como na
primeira unidade), Android 14, patch de segurança 2025-12-05, MediaTek MT9653, cerca de 2,4 GB de RAM, no Wi-Fi
com os alto-falantes da TV. Configurado a partir de 3 de dezembro de 2026 à mão com `pm disable-user --user 0`,
um pacote por chamada, e observado até 7 de dezembro de 2026. Os pacotes continuaram desativados após reinícios e
ligar a TV cai na nova Home. Isso são dias de uso, não semanas. YouTube, Netflix, Prime Video e Peacock
reproduzem, e a tecla Input e as entradas HDMI funcionam.
- **Mesmo firmware, então nenhuma lista nova.** Este aparelho desativou estas linhas de `debloat.txt`: as
  mensagens da TCL, o e-sticker, o dashboard, `tclhome_passive`, a captura de logs, o feedback e o consentimento
  de feedback, os serviços de anúncios e privacidade do Android 14, o manual e o guia de reparo, a conta e o
  navegador da TCL, o Channel+, a Alexa, o Tubi, o YouTube TV, o Play Games, a sincronização do Calendar, o
  launcherx e o assistente de configuração. Ele manteve de propósito o TCL TV+, os apps de demonstração e de
  hotel, o auxiliar auditivo, o T-Solo, o AirPlay e o `ttvs`. Também desligados aqui, e fora de `debloat.txt`:
  `com.tcl.smartlink.core` (ele também tirou a aba de anúncios "TCL" da tela Início), `com.tcl.gamebar`,
  `com.tcl.ui_mediaCenter` (o player USB), `android.autoinstalls.config.google.gtvpai` (instalador automático de
  parceiros), `com.android.settings.intelligence` (sugestões de configurações; as Configurações em si funcionam),
  `com.google.android.youtube.tvmusic`, `com.haystack.android`, `com.instagram.airwave` e
  `com.google.android.apps.mediashell` (Chromecast). Desligue esses por sua própria escolha.
- **A rede Wi-Fi salva** pertencia ao assistente de configuração aqui também. Desativar o assistente a apagou;
  conectar a rede de novo nas Configurações resolveu de vez, como em "Notas para este aparelho".
- **Definindo a Home: o que não funcionou.** Enquanto o launcherx (prioridade 2) e a `RecoveryActivity` do
  assistente (prioridade 1) estão ativados, um launcher de terceiros (prioridade 0) não recebe a tela Início por
  `cmd package set-home-activity` nem por `cmd role add-role-holder android.app.role.HOME <package> 0`: o Android
  classifica a prioridade do intent-filter antes da escolha do usuário. Desativar só a `RecoveryActivity` do
  assistente é recusado (`Shell cannot change component state`). Um assistente de acessibilidade que sobrepõe a
  Home também não era saída: o `TalkbackManager` da TCL remove serviços de acessibilidade que não são do
  TalkBack, e o `TclAppBoot` impede o serviço do app de iniciar até que a app op de início automático da TCL seja
  permitida (abaixo).
- **Definindo a Home: o que funcionou.** Com o assistente e o launcherx ambos desativados, todos os candidatos
  ficam na prioridade 0 e o papel decide:
  ```
  cmd role add-role-holder android.app.role.HOME <launcher package> 0
  ```
  Sobreviveu a reinícios, e a tecla Início abre o novo launcher. O `launcher/build-and-install.sh` faz isso por
  você; a nota é para um launcher instalado de outra forma.
- **A app op de início automático da TCL é `AUTO_START` neste build do Android 14** (a nota do G03 com Android 11,
  [`docs/devices/tcl-55s450g.md`](../../devices/tcl-55s450g.md), tem `APP_AUTO_START`):
  `cmd appops set <package> AUTO_START allow; appops write-settings`, antes de ativar um assistente de teclas de
  acessibilidade.
- **Teclas de app do controle:** os códigos são os das tabelas da segunda e da sexta unidades acima (Netflix
  4062, Prime Video 4099, YouTube `BUTTON_3` 190, Disney+ 4141 aberto pela própria TCL). Com o launcherx
  desligado, o YouTube precisa de um assistente de teclas, e a tecla Settings é enviada só ao launcherx (ele
  transforma a engrenagem em "abrir o painel de notificações").
- **A tecla do microfone sem o Assistant do Google.** O microfone do controle envia `KEYCODE_ASSIST`, que o
  Android entrega a quem detém o papel de Assistant. Um launcher que traz a própria activity de busca por voz
  pode detê-lo: `cmd role add-role-holder android.app.role.ASSISTANT <launcher package>`. A tecla do microfone
  então abriu essa activity sem assistente de teclas, e um pedido falado foi reconhecido na TV. Depois disso,
  `com.google.android.katniss` e `com.google.android.tts` foram desativados e a tecla do microfone continuou
  funcionando. Desfazer: faça `com.google.android.katniss` ser de novo o detentor do papel de Assistant e ative
  os dois pacotes.
- **Sem microfone embutido.** O Android não informou nenhum microfone na própria TV, só o do controle. Com o
  Assistant do Google ativo, `top` o mostrava usando cerca de 19% de uma CPU em repouso em 4 de dezembro (uma
  sessão de palavra de ativação que não consegue ouvir nada); isso não foi medido de novo depois que o katniss
  foi desativado.
- **Uma proteção de tela própria.** O `dreamx` do Google assumia depois do tempo ocioso e largava a imagem do
  launcher. `settings put secure screensaver_components <package>/<DreamService class>` apontou o Android para o
  `DreamService` do próprio launcher, e um teste com tempo limite de 30 segundos o mostrou. O `dreamx` foi
  desativado depois; ele também hospeda o modo Ambient, então mantenha-o se você usa esse modo (veja
  TROUBLESHOOTING).
- **HDMI a partir de um launcher.** As entradas são listadas pelo `TvInputManager`, e a troca envia
  `android.intent.action.VIEW` na URI do canal passthrough da entrada para
  `com.tcl.tv/com.tcl.player.TVActivity`, a intent que a barra de entradas da própria TCL usa (lida no `logcat`).
- **Play Store e Play Services desligados.** Este dono desligou os dois em 4 de dezembro (as regras do
  repositório os mantêm ligados, então nenhum está na lista). Com `com.google.android.gms` desligado, YouTube,
  Netflix, Prime Video e Peacock iniciaram a reprodução e o teclado na tela funcionou; o YouTube também não tinha
  nenhuma conta conectada com ele ligado. O que para: atualizações da Play Store, login do Google dentro dos apps
  e o Chromecast. Apps que o Android tinha arquivado automaticamente porque nunca foram abertos (Disney+, Hulu,
  HBO Max aqui) não podem voltar sem a loja. Desfazer: `pm enable --user 0 com.android.vending` e
  `pm enable --user 0 com.google.android.gms`.
