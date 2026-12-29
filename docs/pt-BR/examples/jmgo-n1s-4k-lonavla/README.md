> Tradução para o português do Brasil de [examples/jmgo-n1s-4k-lonavla/README.md](../../../../examples/jmgo-n1s-4k-lonavla/README.md). Em caso de divergência, prevalece a página em inglês.

# Projetor JMGO N1S 4K (S91A, lonavla, MediaTek m7632)

Google TV no Android 14 (SDK 34), firmware `UKNV.260415.001`. `ro.product.model` é `S91A`, `ro.product.device` é
`lonavla`, `ro.product.manufacturer` é `JMGO`. O painel é 3840x2160, com um override de `wm size` original de 1920x1080
a 320 dpi: isso é configuração do próprio firmware, não algo que sobrou de uma sessão.

Os dez pacotes em [`debloat.txt`](../../../../examples/jmgo-n1s-4k-lonavla/debloat.txt) foram desativados e o launcher (tela inicial) de referência assumiu a tela inicial. As duas coisas se mantiveram
após uma reinicialização e ao longo de vários dias de uso, e nada precisou ser reativado. É uma placa diferente da
do N1S em [`jmgo-n1s-holan/`](../../../../examples/jmgo-n1s-holan/debloat.txt) (K80A, `holan`, m7332), mas o conjunto de pacotes é
quase o mesmo, e aquela lista foi o ponto de partida.

## ADB pela rede

- A porta 5555 abre quando a **Depuração sem fio** é ligada, sem pareamento, enquanto `adb_enabled` (Depuração USB)
  continua em 0. `ro.adb.secure=1`: a primeira conexão pede confirmação no projetor.
- Diferentemente da unidade `holan`, a porta 5555 estava **fechada após uma reinicialização**, e a Depuração sem fio tinha se desligado
  sozinha. Ligá-la de novo em Developer options (Opções do desenvolvedor) abre a 5555 outra vez.
- `getprop service.adb.tls.port` fica vazio neste firmware, e `adb mdns services` não listou nada. A porta da
  Depuração sem fio apareceu como uma de três portas altas em `netstat -tln`. Depois de desligar a Depuração sem fio,
  o `tools/adb-closed.py` encontrou essa porta e a 5555 recusando conexões. As outras duas continuaram abertas e reiniciavam um
  `CNXN` do ADB em vez de respondê-lo, então não são ADB.

## Tela inicial

- Candidatos a HOME: `com.google.android.apps.tv.launcherx` (prioridade 2),
  `com.google.android.tungsten.setupwraith/.RecoveryActivity` (prioridade 1) e FallbackHome do `com.android.tv.settings`.
- **O setupwraith era o dono da rede Wi-Fi salva** (`dumpsys wifi | grep -o 'cname=[^ ]*'`). Na unidade `holan`,
  a rede sobreviveu mesmo assim. Aqui, o dono esqueceu a rede e se conectou de novo nas Configurações primeiro.
  Depois disso, a rede passou a pertencer a `android.uid.system:1000`, e desativar o setupwraith manteve o Wi-Fi.
- Ordem que funcionou: setupwraith com `tools/disable.sh`, depois
  `STOCK_LAUNCHER=com.google.android.apps.tv.launcherx launcher/build-and-install.sh`. `mFocusedApp` indicou
  `com.gathin.tvhome` imediatamente e de novo após uma reinicialização.
- Ao ligar: FallbackHome e depois o novo launcher (`wm_set_resumed_activity`). Nenhum app de TV ao vivo assume, já que
  não há sintonizador. Deixe `live_tv_package` vazio; a única entrada HDMI é `com.mediatek.tvinput/.hdmi.HDMIInputService/HW4`.
- A localização está desligada (`location_mode 0`), então a pílula de Wi-Fi mostra "Wi-Fi" em vez do nome da rede.

## Mantidos de propósito

- Escolhas do dono: Google Assistente (`com.google.android.katniss`), Chromecast
  (`com.google.android.apps.mediashell`), atualizações de firmware (`com.jmgo.update`), Atmosphere
  (`com.jmgo.overseas.atmosphere`) e a proteção de tela ambiente do Google (`com.google.android.apps.tv.dreamx`).
- Óptica e controle, como na lista `holan`: `com.jmgo.hippo`, `com.jmgo.tofautofocus`, `com.jmgo.autokeystone`,
  `com.jmgo.dewarping`, `com.jmgo.ptz`, `com.jmgo.autobrightness`, `com.jmgo.autocolortemp`,
  `com.jmgo.aieyeprotector`, `com.jmgo.a2dpsinkservice`, `com.jmgo.remotecontrolota`,
  `com.jmgo.android.tv.globalkeyoverlay` e todos os pacotes `com.mediatek.*` e `com.dolby.*`, exceto o
  personalizador da fileira de parceiros.
- `com.jmgo.factory`, `mediatek.factorymenu.ui` e `com.jmgo.customizationsetupwizard` não foram tocados nem abertos.

## Botões do controle depois que o launcherx sai

`getevent -lt` no dispositivo "JMGO Remote Consumer Control":

| Botão | O que chega | Resultado |
|---|---|---|
| Engrenagem | uso HID `0x0C00BE`, evdev `BTN_MISC` (scancode 256), sem keycode do Android | não faz nada; `settings_key_scancodes` 256 com `HOME_KEY_SERVICE=1` abre as Configurações |
| Menu (hambúrguer) | `KEY_MENU`, `KEYCODE_MENU` 82 | não faz nada na tela inicial, continua funcionando nos apps; não mapeado, pois os apps o usam |
| YouTube, Prime Video, Input, microfone | | continuam funcionando sem assistente |

A troca descrita na [nota do G09](../../devices/tcl-55p71b-g09-key-repeat.md) vale aqui também. Com o `HomeKeyService` vinculado
(`capabilities=8`), manter Volume + pressionado move um passo por pressionamento. `consume_volume_keys` true não trouxe a rampa
de volta, e um toque continuou sendo um passo. Com o assistente desvinculado (`enabled_accessibility_services` de volta a vazio, o
valor anterior à sessão), a rampa voltou. O dono manteve a rampa e abre as Configurações pela
pílula Configurações do launcher. O `JmgoKeyAccessibilityService` do `com.jmgo.hippo` é declarado, mas não estava em
`enabled_accessibility_services` antes da sessão.

## Firmware Android 11 (RTMA.250416.195)

Um segundo S91A (`lonavla`) saiu de fábrica com Google TV no Android 11 (SDK 30), firmware `RTMA.250416.195`, região de
mercado `us`. A mesma lista foi aplicada, com estas diferenças:

- `com.android.tv.feedbackconsent` não está instalado neste firmware.
- Após uma reinicialização, a Depuração sem fio estava desligada, como acima, mas a porta 5555 continuou aberta enquanto a Depuração USB estava ligada.
  Desligue a Depuração USB também; o `tools/adb-closed.py` então informou a 5555 fechada.
- O setupwraith era o dono da rede Wi-Fi salva aqui também (um hotspot de celular). Esquecê-la e reconectar a transferiu
  para o `com.android.tv.settings`, e desativar o setupwraith manteve o Wi-Fi.
- O botão de engrenagem é o mesmo `BTN_MISC`, scancode 256. Com `settings_key_scancodes` 256,
  `settings_key_panel` true e `HOME_KEY_SERVICE=1`, ele abre o painel de configurações sobre qualquer app, ao custo da
  rampa de volume com tecla mantida descrita acima.
- A temperatura de cor não sobrevive à espera no modo de imagem Movie: a cada vez que a tela liga, o `com.jmgo.hippo`
  reaplica o valor do próprio modo (`JmGOTvSettingService: setPictureModeRelated mode:9, colorTemperature:2`,
  Warm), então uma escolha User volta para Warm. O firmware não tem modo de imagem User para evitar isso. Isso é do
  firmware, não do debloat: o hippo continua ativado.
