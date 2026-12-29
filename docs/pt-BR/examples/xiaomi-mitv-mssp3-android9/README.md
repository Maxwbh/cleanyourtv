> Tradução para o português do Brasil de [examples/xiaomi-mitv-mssp3-android9/README.md](../../../../examples/xiaomi-mitv-mssp3-android9/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MSSP3 (machuca): uma segunda unidade no firmware Android 9 mais antigo, PI.4663

O `debloat.txt` desta pasta foi escrito no PI.7524, e o cabeçalho dele traz notas sobre o build PI.4663, mais antigo,
de uma unidade. Esta página é sobre uma segunda unidade PI.4663: a **Mi TV 4S 55" (L55M5-5ASP)** do varejo da UE, que o
`tools/tv.py --probe` informa como `ro.product.model = MiTV-MSSP3`, `ro.product.device = machuca`, Android 9
(SDK 28), `ro.build.display.id = PI.4663 release-keys`, `ro.adb.secure = 1`, 1,8 GB de RAM, em Wi-Fi.

**Situação:** aplicado em 2026-10-28 em quatro lotes (telemetria; PatchWall e fileiras de conteúdo; TV Manager, o assistente
de voz e apps pré-carregados; a antiga tela inicial leanback quando o `launcher/` já era o dono da tela Início), com uma captura de tela da tela inicial depois
de cada lote, duas reinicializações com `pm list packages -d` inalterado, HDMI 1, TV ao vivo e cada botão do controle
real verificados no mesmo dia. Atualizado em 2026-11-02 após cinco dias de uso diário: sem problemas, nada reativado;
tela inicial, HDMI, TV ao vivo, Chromecast e o controle funcionam como no primeiro dia.

## O que esta unidade executa

O conjunto abaixo é o `debloat.txt` menos o atualizador, a proteção de tela Ambient e os pacotes que este build não
tem, mais a antiga tela inicial leanback. Para usá-lo, copie-o para um arquivo seu e aplique com `tools/disable.sh`
(`tools\disable.ps1` no Windows), ou comente as linhas do `debloat.txt` que não estão aqui.

```
# Xiaomi + Google telemetry
com.miui.tv.analytics
com.xiaomi.statistic
com.google.android.feedback
# PatchWall, content rows, sponsored rows
com.mitv.tvhome.atv                         # PatchWall app and its home-screen rows
com.xm.webcontent
com.xiaomi.floatingframe
com.google.android.tvrecommendations
android.autoinstalls.config.xiaomi.amelie   # Play auto-install of partner apps
# Xiaomi background services and voice assistant
com.xiaomi.mitv.tvmanager                   # "TV Manager" cleaner
com.google.android.katniss                  # voice assistant, by the owner's choice; stayed off across both reboots
# Preloaded apps
com.xiaomi.mimusic2
com.google.android.play.games
com.mitv.gallery                            # Media Player still opens USB photos
# The older Android TV home, disabled only once launcher/ was confirmed as Home
com.google.android.leanbacklauncher
com.google.android.leanbacklauncher.recommendations
```

O `com.google.android.tvlauncher` foi desativado pelo `launcher/build-and-install.sh` depois que o `com.gathin.tvhome` foi
confirmado como Home.

## Diferenças em relação ao `debloat.txt` e às primeiras notas do PI.4663

- Não instalados nesta unidade: `com.mitv.tvhome.michannel`, `com.mitv.dream` (como o cabeçalho diz para o PI.4663),
  e também `com.mitv.tvhome.mitvplus`, `com.google.android.youtube.tvmusic`, `com.xiaomi.mitv.smartshare`,
  `com.mitv.milinkservice` e Alexa. `com.google.android.music` e `com.google.android.videos` já vinham
  desativados de fábrica, então não estão no conjunto acima.
- Mantidos por escolha do dono: o atualizador de firmware (`com.xiaomi.mitv.updateservice`), a proteção de tela Ambient
  (`com.google.android.backdrop`, a proteção de tela ativa neste build), o Chromecast integrado
  (`com.google.android.apps.mediashell`), Netflix, Prime Video e YouTube. O `com.mstar.netflixobserver` fica
  junto com a Netflix: é o botão Netflix do controle.
- O `com.google.android.katniss` continuou desativado nas duas reinicializações, como o cabeçalho já relata para o PI.4663.
  `voice_interaction_service` ainda o nomeia, o que não causou nenhum dano.
- Só `com.google.android.tvlauncher` e `com.android.tv.settings/.system.FallbackHome` reivindicam HOME; o assistente
  de configuração (`setupwraith`) não, mas ele é o dono da rede Wi-Fi salva (`dumpsys wifi` mostra
  `cname=com.google.android.tungsten.setupwraith`), então precisa continuar ativado, o que o `tools/disable.sh` impõe.
- Ao ligar, a TV mostra o FallbackHome por alguns segundos e depois a nova tela inicial sozinha
  (`logcat -b events`: `am_set_resumed_activity` FallbackHome e depois `com.gathin.tvhome/.MainActivity`).
- `android.autoinstalls.config.xiaomi.amelie` e `com.google.android.leanbacklauncher.recommendations` não têm bloco de
  permissões em `dumpsys package`, então o `tools/disable.sh` pula os dois com o aviso de driver de entrada. Eles
  foram desativados com `TVINPUT_ALLOW=1` somente depois que HDMI 1 e TV ao vivo tinham sido abertas a partir do novo launcher (tela inicial) e
  funcionaram.

## Mantidos deliberadamente, verificados com `dumpsys package`

| Pacote | Por quê |
|---|---|
| `com.mediatek.wwtv.tvcenter`, `com.mediatek.tvinput`, `com.mediatek.tvinputservice.arbitratorservice`, `mitv.service`, `com.mediatek.tv.agent`, `com.mediatek.wwtv.setupwizard` | HDMI 1-3, AV, os sintonizadores e a configuração de canais |
| `com.xiaomi.android.tvsetup.partnercustomizer` | `GlobalKeyReceiver` dos botões Settings, Input e de apps do controle (`dumpsys window policy`, `mKeyMapping`), pareamento do controle Bluetooth |
| `com.mediatek.hotkey.dispatcher`, `com.mstar.netflixobserver` | as outras teclas globais do controle |
| `com.mitv.tvlock`, `com.xiaomo.tv.milegal` | controle dos pais; a web view do aviso legal (`mitv.action.VIEW_WEB`) |
| `com.xiaomi.mitv.mediaexplorer`, `com.mitv.videoplayer` | Media Player e o reprodutor de vídeo que ele usa para arquivos USB |
| `com.mediatek.androidbox` | `WFDSinkTest`, um app de teste de Miracast da MediaTek: nem iniciado nem desativado |
| `mediatek.factorymenu.ui`, `com.mediatek.tv.factory` | menus de fábrica: nunca iniciados, nunca desativados |
| `com.google.android.tv.remote.service`, `com.google.android.apps.mediashell` | o app de controle pelo celular e o Chromecast |
| `com.google.android.marvin.talkback`, `com.google.android.tts`, `com.google.android.speech.pumpkin` | acessibilidade e fala; não mexidos |

## Launcher e botões do controle

O launcher foi instalado com `handle_view_inputs` ligado, como recomenda a seção do botão Input no cabeçalho, e
sem `INPUT_KEY_SERVICE` nem `HOME_KEY_SERVICE`. A pílula de Entradas lista HDMI 1, HDMI 2 (ARC), HDMI 3, AV e
TV ao vivo; HDMI 1 e TV ao vivo abrem o `com.mediatek.wwtv.tvcenter` (`TurnkeyUiMainActivity`), e as capturas de tela de HDMI
saem vazias, como em todo aparelho MediaTek. O direcional (D-pad) a partir de cada borda foi verificado via ADB.

No controle Bluetooth real, com a nova tela inicial, o dono relata que Netflix, Prime Video, Início, Voltar e o
botão Settings fazem o que deveriam e que um Volume + mantido pressionado continua repetindo, então nenhum assistente de
acessibilidade e nenhuma entrada `app_keys` foram necessários nesta unidade: os botões de apps passam por
`com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver` e `com.mstar.netflixobserver`, que continuam
ativados. O microfone não faz nada por projeto, já que o assistente de voz está desativado. Um `KEYCODE_TV` injetado
via ADB não abre a TV ao vivo aqui, o que não diz nada sobre o controle; a pílula de Entradas a abre.

---

## Unidade do varejo indiano com o firmware Android 9 mais antigo, PI.3591

Uma terceira unidade `MiTV-MSSP3` (`machuca`) com o build Android 9 mais antigo do varejo indiano:
`ro.product.model = MiTV-MSSP3`, `ro.product.device = machuca`, Android 9 (SDK 28),
`ro.build.display.id = PI.3591 release-keys`, `ro.build.version.security_patch = 2020-01-05`, 1,8 GB de RAM, em Wi-Fi.

**Situação:** aplicado em 2026-11-05 em lotes; provisório, nenhuma reinicialização ou acompanhamento de vários dias relatado ainda.
`com.google.android.tungsten.setupwraith`, `mitv.service`, `com.xiaomi.android.tvsetup.partnercustomizer`,
`com.xiaomo.tv.milegal` e `com.mitv.videoplayer` continuam ativados, como na tabela acima.

### O que a unidade PI.3591 executa

```
# Xiaomi + Google telemetry
com.miui.tv.analytics
com.xiaomi.statistic
com.google.android.feedback
com.google.android.tv.bugreportsender
# PatchWall, Sensara EPG and content rows
com.mitv.tvhome.atv                         # PatchWall
com.mitv.tvhome.mitvplus                    # Xiaomi TV+
co.sensara.tv.mitv                          # Sensara Live TV / EPG daemon (_sensy-remote._tcp on port 7367)
co.sensara.tv.mitv.res                      # Sensara resources
com.xm.webcontent
com.xiaomi.floatingframe
com.google.android.tvrecommendations
android.autoinstalls.config.xiaomi.amelie   # Play auto-install of partner apps
# Xiaomi background services
com.xiaomi.mitv.tvmanager                   # "TV Manager" cleaner
# Ambient screensaver
com.google.android.backdrop
# Preloaded apps
com.xiaomi.mimusic2
com.google.android.music                    # Play Music (enabled from factory on PI.3591)
com.google.android.videos                   # Play Movies & TV (enabled from factory on PI.3591)
com.google.android.play.games
com.mitv.gallery                            # Media Player still opens USB photos
# The older Android TV home, disabled only once the new Home is set
com.google.android.leanbacklauncher
com.google.android.leanbacklauncher.recommendations
```

### Diferenças no PI.3591 (Índia)

- Como no `PI.4663`, `com.mitv.tvhome.michannel` e `com.mitv.dream` não estão instalados no `PI.3591`, e tanto
  `com.google.android.leanbacklauncher` quanto `com.google.android.leanbacklauncher.recommendations` estão presentes e
  ativados ao lado de `com.google.android.tvlauncher`.
- Diferentemente do `PI.4663`, `com.mitv.tvhome.mitvplus`, `com.google.android.music` e `com.google.android.videos` estão
  instalados e ativados de fábrica no `PI.3591`, ao lado de `com.google.android.tv.bugreportsender`.
- Os builds do varejo indiano incluem o **Sensara** (`co.sensara.tv.mitv` e `co.sensara.tv.mitv.res`) para a integração
  do guia de TV ao vivo do PatchWall; ele mantém um processo residente em segundo plano (~13 MB de PSS) e escuta na porta TCP 7367
  (mDNS `_sensy-remote._tcp`). Os dois pacotes são desativados sem problemas com `tools/disable.sh`.
- Os apps de streaming regionais pré-carregados no sistema neste build (`com.fancode.tv`, `com.graymatrix.did` [ZEE5],
  `com.sonyliv`, `tv.airtel.xstream.tvapp`, `com.lionsgateplay.videoapp`, `in.startv.hotstar`,
  `com.apple.atve.androidtv.appletv`) são mantidos por escolha ou podem ser adicionados à lista se não forem usados.
- No `PI.3591`, `dumpsys wifi` registra `cname=android.uid.system:1000` (e
  `com.google.android.apps.nbu.smartconnect.tv`) nas redes salvas, em vez de
  `com.google.android.tungsten.setupwraith`; o `setupwraith` continua ativado mesmo assim.

**Unidade PI.7274 (@cetrulin, #3434):** a lista também rodou no firmware PI.7274; `com.google.android.tv.bugreportsender` foi adicionado a partir dessa unidade.
