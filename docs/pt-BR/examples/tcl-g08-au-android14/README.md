> Tradução para o português do Brasil de [examples/tcl-g08-au-android14/README.md](../../../../examples/tcl-g08-au-android14/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL Smart TV Pro (G08, Android 14), firmware australiano

TV TCL `G08`, modelo "Smart TV Pro", produto `G08_4K_GB`, firmware `UTT2.250416.001 AU02`, Android 14 com a
tela inicial do Google TV (`launcherx`), userspace de 32 bits. É o mesmo modelo de
[`tcl-g08-au-android12`](../../../../examples/tcl-g08-au-android12/) depois da atualização para o Android 14 da TCL, que traz os
serviços de anúncios e personalização do Android, o cliente Alexa da TCL, uma conta TCL e o assistente de voz e
o Cast do Google.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 25 pacotes a desativar (o MagiConnect é um comentário), agrupados e comentados |

**Quanto teste há por trás:** uma TV, desde 30 de outubro de 2026, usada por duas semanas sem nada quebrado e
sem nada reativado. A lista foi aplicada com `tools/disable.sh` em quatro lotes com uma captura de tela depois
de cada um, depois o launcher com `launcher/build-and-install.sh`. Conferidos depois: o painel da tecla Input do
controle, HDMI 1 e HDMI 2, os botões de apps e de configurações com o controle real, os apps de streaming e o
DNS privado no AdGuard. Não verificados: TV ao vivo (sem antena), sessões de Chromecast, AirPlay e Miracast.

```sh
TV_HOST=<tv ip> tools/disable.sh examples/tcl-g08-au-android14/debloat.txt
TV_HOST=<tv ip> launcher/build-and-install.sh
```

## Notas

- **Wi-Fi e o assistente de configuração.** Nesta TV, a rede salva pertencia ao `setupwraith`
  (`tools/tv.py "dumpsys wifi" | grep -o 'cname=[^ ]*'`). Ela foi esquecida e conectada de novo pelas
  configurações antes de o assistente ser desativado; o `disable.sh` pula o assistente sozinho enquanto ele for
  dono da rede.
- **Botões do controle.** Ao contrário do firmware com Android 12, os botões de apps e o botão de
  configurações continuaram funcionando com o `launcherx` desligado, e a tecla Input ainda abre o painel da
  própria TCL, então não é preciso assistente de teclas (`HOME_KEY_SERVICE`) e manter o volume pressionado
  continua subindo progressivamente.
- **Game bar.** `com.tcl.gamebar` foi desativado com os extras e religado para um console no HDMI 2; ele está
  comentado na lista.
- **TV ao vivo.** Sem antena, TCL Live e TCL Channel são os únicos canais ao vivo, então ambos foram mantidos.
- **Espera profunda.** `com.mediatek.backgrounddetection` está comentado na lista desde a
  [#4499](https://github.com/Gathin23/cleanyourtv/issues/4499): o `QhbReceiver` dele faz parte do caminho de
  espera da TCL neste firmware, e, com o pacote desativado, toda suspensão é abortada (`dumpsys batterystats`:
  *One or more tasks refusing to freeze*, `Device alarmtimer.0.auto failed to suspend: error -16`), então a TV
  fica meio acordada e os fones Bluetooth nunca desconectam. Com ele ativado, e depois de um reinício com
  cerca de 40 s entre o `pm enable` e o toque no botão de energia, o relógio elapsed do `dumpsys alarm` volta a
  correr à frente do uptime enquanto a TV está em espera.
- **O SmartTube** precisa do build de 32 bits (`armeabi-v7a`). O build do F-Droid (`app.smarttube.fdroid`)
  instala e reproduz; instale um APK grande com o `adb install` do SDK, já que `tools/tv.py --push` é feito para
  arquivos pequenos.
- As imagens de TV ao vivo e HDMI voltam como capturas de tela vazias: a TV protege o vídeo.

## Segunda unidade: 55C61K em Portugal

Uma TCL 55C61K (`ro.odm.tcl.panel_size` 55, `ro.odm.tcl.model.year` 2023), produto `G08_4K_GB`, tipo de
cliente `TCL-EU-MT9653-S1`, SoC MT9689, o mesmo fingerprint e build `UTT2.250416.001 AU02` da primeira unidade,
vendida em Portugal e no Wi-Fi. Configurada em 5 de dezembro de 2026: `debloat.txt` com o MagiConnect
descomentado (`com.tcl.hotelmenu` não existe nesta TV), aplicado com `tools/disable.sh` em quatro lotes com uma
captura de tela depois de cada um, depois `launcher/build-and-install.sh`. 25 pacotes desativados. Reiniciada
duas vezes: todos os 25 continuaram desativados, a tela Início voltou no launcher, o Wi-Fi voltou sozinho. Um dia de
uso, não semanas. Mantidos por aquele proprietário: todos os apps de streaming, o assistente de voz, Google
Cast, AirPlay, Miracast, TCL Live e TCL Channel, a game bar e `com.tcl.gallery`.

- **Wi-Fi.** A rede salva pertencia ao `setupwraith`, como na primeira unidade. Depois de esquecida e conectada
  de novo nas configurações, passou a pertencer a `com.android.tv.settings`, mas o `setupwraith` ainda era dono
  de um hotspot de celular salvo na primeira configuração, então o `disable.sh` continuou a pulá-lo. Com a rede
  em uso conferida (`tools/tv.py "dumpsys wifi"`, o `cname=` no bloco dela), a lista foi executada com
  `FORCE_SETUPWRAITH=1`; o hotspot sem uso foi apagado junto, e a TV continuou no Wi-Fi.
- **Transmissão.** Uma transmissão do YouTube pelo celular tocou com o `setupwraith` desativado, depois de dois
  reinícios, e a TV continuou anunciando `_googlecast._tcp` (portas 8008 e 8009). Só o YouTube foi testado.
- **Botões do controle.** Ao contrário da primeira unidade, Netflix, YouTube, Prime Video e o botão de
  configurações (engrenagem) não fizeram nada depois que o `launcherx` foi desligado. Input (o painel da
  própria TCL), o microfone, Disney+, TCL Channel e o botão do reprodutor de mídia continuaram funcionando sem
  assistente. Todo botão de app neste controle informa **scanCode 240**
  (`TclKeyLayoutMap: mapKey: scanCode=240, usageCode=...`), então entradas `scan:` nunca correspondem; os
  keycodes é que os diferenciam. Lidos do `logcat` (`handleKeyBeforeQueueing`) enquanto os botões reais eram
  apertados:

  | Botão | Keycode | Mapeado para |
  |---|---|---|
  | Netflix | 4062 | `app_keys`: `4062:com.netflix.ninja` |
  | Prime Video | 4099 | `app_keys`: `4099:com.amazon.amazonvideo.livingroom` |
  | YouTube | 190 (`KEYCODE_BUTTON_3`, não 4065 como nas TVs G08 com Android 12) | `app_keys`: `190:com.google.android.youtube.tv` |
  | Configurações (engrenagem) | 83 (`KEYCODE_NOTIFICATION`) | `app_keys`: `83:settings` |
  | Mic | 4514 | não precisa de nada |
  | Input | `KEYCODE_TV_INPUT` | não precisa de nada |

  Instalado com `INPUT_KEY_SERVICE=1`; os quatro botões mapeados passaram a abrir seus destinos.
- **Volume.** Com o `InputKeyService` vinculado, uma tecla de volume mantida pressionada andava um passo por
  toque, como na 75Q7CXB e na 55QM8B da
  [nota sobre repetição de teclas](../../devices/tcl-55p71b-g09-key-repeat.md). `volume_pauses_filter`
  como true deu a mesma correção parcial da 55QM8B: um toque e depois manter pressionado dentro de 4 s sobe
  progressivamente, manter pressionado a frio anda um passo, e os botões mapeados continuam funcionando. O
  proprietário manteve assim.
