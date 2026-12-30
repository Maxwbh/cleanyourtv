> Tradução para o português do Brasil de [examples/xiaomi-mi-tv-4a/README.md](../../../../examples/xiaomi-mi-tv-4a/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi TV 4A (MiTV-MOOQ1, tarzan): Android TV 11

O `debloat.txt` desta pasta foi escrito para Android TV 10 (firmware `QTG3.200305.006.2591`). Uma segunda
unidade roda Android TV 11, SDK 30, firmware `RTM4.220307.164.9021` (`release-keys`), a mesma linha
`RTM4.220307.164` das listas Android 11 do [MOOQ0](../../../../examples/xiaomi-mitv-mooq0/debloat.txt) e do
[MOOQ2](../../../../examples/xiaomi-mitv-mooq2/debloat.txt). A lista do Android 10 não foi aplicada inteira a ela. O subconjunto
abaixo foi aplicado em uma sessão, em quatro lotes com uma captura de tela e uma verificação de Home, Wi-Fi,
Bluetooth e entradas da TV depois de cada um, e sobreviveu a um reinício: `pm list packages -d` era idêntico
antes e depois. Trate-o como provisório até que alguém o tenha usado por mais tempo.

Para usá-lo no Android TV 11, copie a lista para um arquivo próprio e aplique-o com `tools/disable.sh`, ou
comente as linhas do `debloat.txt` que não estão aqui.

## O que foi desativado no Android TV 11

```
# telemetry
com.miui.tv.analytics
com.xiaomi.statistic
com.google.android.feedback
# Xiaomi promo
com.xm.webcontent
android.autoinstalls.config.xiaomi.amelie
com.mitv.tvhome.michannel                     # not on the Android 10 list
# background services and vendor preloads (none of these is on the Android 10 list)
com.xiaomi.mitv.tvmanager
com.mitv.dream                                # Mi screensaver; the active one was Google Backdrop
fusion.android.tv.demo
com.mstar.android.tv.disclaimercustomization
com.mediatek.wwtv.webview
# by the owner's choice
com.mitv.tvhome.atv                           # PatchWall: the remote's PatchWall button then does nothing
com.mitv.tvhome.mitvplus
com.mitv.milinkservice                        # Mi Cast; Chromecast (mediashell) is separate and kept
com.xiaomi.mitv.smartshare                    # on this build it is the Miracast receiver (WfdActivity)
com.xiaomi.wfdsinkhelperservice
```

Alexa, Prime Video e Netflix já estavam desativados antes deste trabalho. `com.google.android.tvlauncher` foi
desativado pelo `launcher/build-and-install.sh` depois que `com.gathin.tvhome` foi confirmado como Home.

## Diferenças em relação à lista do Android 10

- `com.xiaomi.floatingframe` não está instalado neste build. No `RTM4.220307.164.8277` (abaixo), o pacote está
  na imagem de sistema, mas não instalado para o usuário 0: só `pm list packages -u` o lista.
- `com.xiaomi.mitv.updateservice` foi mantido ativado (atualizações de firmware).
- `com.google.android.tvrecommendations`, `com.google.android.play.games`, `com.xiaomi.mimusic2` e
  `com.google.android.apps.tachyon` (não instalado aqui) não foram tocados, assim como os reprodutores de mídia
  USB (`com.xiaomi.mitv.mediaexplorer`, `com.mitv.videoplayer`, `com.mitv.gallery`).
- Só `com.google.android.tvlauncher` e `com.android.tv.settings/.system.FallbackHome` reivindicam HOME; o
  setupwraith não, então ele ficou ativado e a rede Wi-Fi salva não foi tocada.

## Mantidos de propósito, conferidos com `dumpsys package`

| Pacote | Motivo |
|---|---|
| `com.mediatek.tvinput`, `com.mediatek.tv.service`, `com.mediatek.wwtv.tvcenter`, `mitv.service`, `com.mitv.livetv.ci_mediatek` | HDMI 1-3, AV, os sintonizadores e o slot CI |
| `com.xiaomi.android.tvsetup.partnercustomizer` | `BleRcActivity`, o pareamento do controle Bluetooth |
| `com.mi.bluetooth`, `com.android.bluetooth` | Bluetooth |
| `com.mitv.overseaservice` | hospeda o `netflixService`, a tecla Netflix |
| `com.xiaomi.tvqs.overseas` | receivers das configurações rápidas |
| `com.google.android.apps.mediashell`, `com.google.android.tv.remote.service` | Chromecast e o controle pelo celular |
| `com.google.android.katniss` | assistente de voz, mantido por escolha do proprietário |
| `mediatek.factorymenu.ui` | menu de fábrica: nem iniciado nem desativado |

## Testado depois do debloat

Com o controle real: navegação, volume, o botão do microfone e a troca para HDMI. A tela Início era
`com.gathin.tvhome` depois da instalação do launcher, e Cima e Baixo no D-pad se moviam entre o dock, a grade e
a barra superior como esperado. Chromecast e Miracast não foram testados de novo separadamente.

## Uma terceira unidade: Android TV 11, firmware `RTM4.220307.164.8277`

MiTV-MOOQ1 no SDK 30, `release-keys`, via Ethernet. O subconjunto inteiro acima foi aplicado, mais os pacotes
abaixo, em cinco lotes com uma captura de tela da tela Início depois de cada um. Sobreviveu a um reinício:
`pm list packages -d` era idêntico antes e depois (29 pacotes, contando os três que já estavam desligados).
Também provisório: aplicado e conferido após reinício em uma sessão. Alexa, Prime Video e Netflix já estavam
desativados nesta unidade também.

```
# Xiaomi preloads
com.xiaomo.tv.milegal                         # Xiaomi legal / privacy screens
# stock launcher plumbing, disabled after com.gathin.tvhome was confirmed as Home
com.google.android.tvrecommendations
# by the owner's choice; keep them for a set you share
com.mitv.tvlock                               # Xiaomi TV lock / parental PIN
com.google.android.apps.mediashell            # Chromecast built-in
com.xiaomi.mitv.updateservice                 # firmware updates
com.google.android.youtube.tvmusic
com.google.android.videos                     # Play Movies & TV
com.google.android.play.games
com.xiaomi.mimusic2
```

- Mantidos pelo proprietário: Google Assistente (`com.google.android.katniss`), o app oficial do YouTube e os
  reprodutores de mídia USB (`com.xiaomi.mitv.mediaexplorer`, `com.mitv.videoplayer`, `com.mitv.gallery`).
- `android.autoinstalls.config.xiaomi.amelie` e `com.mstar.android.tv.disclaimercustomization` não solicitam
  permissões. Nenhum deles fornece uma entrada de TV:
  `pm query-services --components -a android.media.tv.TvInputService` cita apenas `com.mediatek.tvinput`,
  `com.mediatek.tv.service` e as entradas de prévia de `com.google.android.videos` e `com.vk.tv`. Quando esta
  unidade foi limpa, o `tools/disable.sh` ainda pulava os dois
  ("neither a requested nor a granted permission block"), então eles foram desativados com `TVINPUT_ALLOW=1`
  depois que o HDMI mostrou imagem após o reinício. Desde a correção da
  [#2398](https://github.com/Gathin23/cleanyourtv/issues/2398), o script lê um pacote assim como um que não
  pede nada no Android 6 e mais novos, e a lista se aplica por completo sem `TVINPUT_ALLOW`.
- Só `com.google.android.tvlauncher` e `com.android.tv.settings/.system.FallbackHome` reivindicam HOME, como no
  `.9021`.
- Ao ligar, antes do debloat, a primeira activity retomada era a `com.mitv.tvhome.atv/.app.BannerLogoB` do
  PatchWall, depois o launcher original. Depois, `logcat -b events | grep wm_set_resumed_activity` vai de
  `FallbackHome` direto para `com.gathin.tvhome`; a TV não abre a TV ao vivo sozinha, então nem
  `power_on_home` nem `boot_to_live_tv` são necessários.
- Com o controle real depois do debloat e do launcher, sem nenhum assistente de teclas ativado (sem
  `HOME_KEY_SERVICE` nem `INPUT_KEY_SERVICE`): Home, o microfone, o botão Input/Source e manter o volume
  pressionado (continua repetindo) funcionaram, e o HDMI mostrou imagem pelo menu Entradas do launcher, que
  lista HDMI 1-3, AV e TV ao vivo.
