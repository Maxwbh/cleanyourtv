> Tradução para o português do Brasil de [examples/sony-kdl-55w805c/README.md](../../../../examples/sony-kdl-55w805c/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony KDL-55W805C (BRAVIA 2015, firmware UE 5.433)

Uma unidade, build `SVPDTV15_EU-user 7.0 NRD91N.S34 5.433`, configurada com um agente de código de 25 de
outubro a 1º de novembro de 2026. A lista está em [`debloat.txt`](../../../../examples/sony-kdl-55w805c/debloat.txt); estas são as coisas ao redor
dela.

## Home no Android 7

O launcher publicado precisa do Android 8 (minSdk 26). Este aparelho roda o launcher atual recompilado com
minSdk 24 e as quatro mudanças de [`docs/devices/mtek-mk32cs1nb.md`](../../devices/mtek-mk32cs1nb.md):
core library desugaring e proteções em torno de `getChangedPackages`, `Resources.getFont`,
`Files.readAllLines` e `Bitmap.Config.HARDWARE`. `testReleaseUnitTest`, `lintRelease` (sem erros NewApi) e
`assembleRelease` passam; o APK tem cerca de 715 KB, acima do limite de tamanho, então continua sendo uma
build local (o fork [`cleanyourtv-legacy`](../../SHOWCASE.md) faz o mesmo para esta plataforma).

- Home, a tecla Início, o D-pad a partir de todas as bordas, Inputs para HDMI 1 e os temas funcionam.
- D-pad ao longo da dock: quadro mediano de 5 ms e cerca de 15 % de quadros com engasgo, igual no Aurora, no
  Minimal e no visual padrão; o launcher ocupa cerca de 33 MB.
- Um cartão de módulo instalado enquanto a tela inicial estava rodando só perguntou "Show card" (Mostrar
  cartão) depois que o launcher foi reiniciado (`am force-stop com.gathin.tvhome`, depois Home).

## Album e a fileira de entradas

`com.sony.dtv.osat.album` responde a `ACTION_VIEW` com o tipo `vnd.android.cursor.item/channel` e sem dados,
então `tools/disable.sh` o mantém como o handler de entradas da TV. Com a tela Início original (ou uma tela Início de
terceiros que abre as entradas por meio dele), mantenha-o. O popup Inputs do launcher do repositório envia a
URI passthrough com esse tipo, e neste aparelho ela resolve para
`com.sony.dtv.tvx/.tvplayer.main.TvxLauncherActivity`: com o Album desativado (`HANDLERS_ALLOW=1`), o HDMI 1
ainda abriu a partir do popup. Ele está no último bloco comentado da lista.

## HbbTV desligado por ADB

Settings → Channel setup → Digital setup é um menu nativo da MediaTek (`NativeMTKActivity`) que nem o
`uiautomator` nem o `screencap` conseguem ler, ao lado da busca de canais. A mesma chave tem uma tela comum do
Android:

```bash
TV_HOST=<tv ip> tools/tv.py "am start -a com.sony.dtv.intent.action.HBBTV_CONFIRMATION"
```

Ela pergunta "Enable interactive broadcast application". No chama `setHbbTvDisagree`, que define o valor
MtkTvConfig `g_menu__hbbtv` como 0 (o logcat mostra). O navegador HbbTV nativo
(`/3rd/internet_browser/browser -x hbbtv`, cerca de 13 MB) parou e não voltou depois de um reinício. Yes na
mesma tela liga o HbbTV de novo.

## O reconhecimento de conteúdo da Sony

`com.sony.dtv.interactivetvplatform` roda `SambaTvRCR`, `NativeVideoShm` (quadros de vídeo por memória
compartilhada) e plugins de descoberta para Kantar, Kuyun e ShopTV. `com.sony.dtv.interactivetvutil` roda
coletores de log (transmissão, aplicativo, ação, eventos internos). A plataforma está no último bloco
comentado da lista; `interactivetvutil` fica, porque outros apps da Sony leem o provedor de tokens dele (veja
`examples/sony-bravia-4k-vh21-eu`).

## Uma soundbar USB

Um alto-falante USB (um Dell AC511, aqui) é enumerado como uma placa ALSA, e o Android o lista como
`AUDIO_DEVICE_OUT_USB_DEVICE` com uma saída aberta, mas nada toca nele. O motor de políticas da MediaTek
(`Engine::getAudioOutputDevice` em `libaudiopolicyenginedefault.so`) monta a saída de mídia apenas a partir
de alto-falante, fone de ouvido, line-out, ARC/SPDIF e A2DP, com base em `persist.svp.aout` (`tv_speakers` ou
`audio_system`), então nenhuma configuração de Sound alcança o USB.

- **Apps:** um app pequeno que mantém uma faixa de mídia silenciosa roteada para a barra com
  `AudioTrack.setPreferredDevice` puxa toda a estratégia de mídia para ela (o roteamento explícito do Android
  7), então YouTube, Prime Video, Spotify, AirPlay e os cliques de menu tocam na barra. O firmware não aplica
  volume à saída USB, então o app define o volume do stream naquela thread por meio de `IAudioFlinger`
  (`MODIFY_AUDIO_SETTINGS`) e as teclas de volume do controle funcionam; ele também define o volume UAC da
  própria barra no máximo (ela liga a −39 dB, o Windows usa −13 dB). Código-fonte e notas: o app
  tv-usb-speaker de ansar-rezaei; o repositório no GitHub já não é público.
- **Live TV e HDMI** não podem ir para a barra sem root. O som deles é misturado no chip da MediaTek, e a
  única cópia que um app consegue ler (a entrada `tv_record` da HAL, aberta como sintonizador de TV ou entrada
  HDMI com `RECORD_AUDIO`) vem depois do volume e da chave dos alto-falantes da TV: índice de música 40 deu
  −29 dBFS, índice 1 deu −78 dBFS, e Speakers → Audio system o silenciou. Enquanto a barra detém a rota de
  mídia, o volume dos alto-falantes da TV fica onde estava, então o app solta a rota enquanto
  `com.sony.dtv.tvx` está na frente.

## AirPlay

[jqssun/android-airplay-server](https://github.com/jqssun/android-airplay-server) v0.0.36 (minSdk 23) compila
para `armeabi-v7a` (8.8 MB) e roda aqui: o espelhamento de tela do iPhone funciona, com o som na barra USB.
Compilá-lo em um container exige `python3`, `patch` e `gcc` além do Android SDK; o NDK 27 e o SDK 37 são
baixados na primeira compilação. O `AirCast` (`com.smartdevice.tv.aircast`, Play Store), o receptor que o dono
tinha antes, é um app da Coocaa/Skyworth com endpoints de log em `sc-clog.skysrt.com` e `cloud.coocaa.com`; o
dono o removeu.

## Play Store neste aparelho

Verificado em novembro de 2026 na própria Play Store da TV:

- Oferece Instalar: ARD Mediathek, ZDF, Pluto TV, Plex, VLC, Kodi, TuneIn Radio, Twitch, Send files to TV,
  Aerial Views.
- "Your device isn't compatible with this version": Radio Garden, ARTE, X-plore.
- "Isn't available on Google Play on this device": WELT (o canal ao vivo dele toca no app do YouTube).
- Não oferecido neste país: Joyn.

## Proteção de tela

`screensaver_components` apontava para `com.google.android.backdrop/.Backdrop`, que já estava desativado,
então o aparelho não tinha proteção de tela. O Aerial Views da Play Store funciona como uma:

```bash
TV_HOST=<tv ip> tools/tv.py "settings put secure screensaver_components com.neilturner.aerialviews/.ui.screensaver.DreamActivity"
```

## A KDL-43W808C de 43 polegadas de varejo, mesma placa e firmware

A `KDL-43W808C` de varejo (SVP-DTV15, Android TV 7.0 / API 24, firmware UE 5.433) é um segundo aparelho desta
placa. O relato do dono não traz lista de pacotes, então esta pasta continua entregando uma única lista - a de
cima, que rodou no aparelho de 55 polegadas - e o mínimo de Android 8 do launcher vale sem mudanças para o
aparelho de 43 polegadas.

- 19 linhas `pm disable-user --user 0` persistiram através do reinício de verificação do relato. Uma sessão,
  não uma semana de uso.
- A pílula de Entradas naquele aparelho, com os IDs de hardware que `dumpsys tv_input` informa:

| Entrada do menu | Sessão de entrada | O que foi verificado |
| --- | --- | --- |
| HDMI 1/MHL | `ExternalTvInputService/HDMI100008`, o filho CEC da HW2 | Selecionada: imagem e som do stick externo |
| HDMI 2 | HW3 | Apenas listada |
| HDMI 3 | HW4 | Apenas listada |
| HDMI 4/ARC | HW5 | Apenas listada |
| AV 1, AV 2/Component | HW6, HW8 | As duas listadas, nenhuma roteada |
| Live TV | os serviços de sintonizador estão presentes | Apenas listada |

- O botão Source físico abre o seletor próprio da Sony, e nenhum assistente de teclas de acessibilidade esteve
  envolvido. Home a partir do HDMI voltou para `com.gathin.tvhome/.MainActivity`, e `screencap` sobre a
  entrada HDMI retornou zero byte, como em outros aparelhos.
