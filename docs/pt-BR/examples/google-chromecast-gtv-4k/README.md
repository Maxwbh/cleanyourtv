> Tradução para o português do Brasil de [examples/google-chromecast-gtv-4k/README.md](../../../../examples/google-chromecast-gtv-4k/README.md). Em caso de divergência, prevalece a página em inglês.

# Google Chromecast com Google TV 4K (Google TV 14): notas depois do debloat

Visto no `sabrina`, Google TV 14, `UTTC.250917.004`, com uma TV LG por HDMI. Os comandos das duas listas
estão nos cabeçalhos de [`debloat.txt`](../../../../examples/google-chromecast-gtv-4k/debloat.txt) e [`debloat-keep-cast.txt`](../../../../examples/google-chromecast-gtv-4k/debloat-keep-cast.txt).

- **Manter Início pressionado não faz nada depois que `com.google.android.apps.tv.launcherx` é desativado.**
  O toque longo do Android na tecla Início abre o painel por trás de
  `android.app.action.TOGGLE_NOTIFICATION_HANDLER_PANEL`, e neste box só o painel do launcherx responde a
  ele. Com [`debloat.txt`](../../../../examples/google-chromecast-gtv-4k/debloat.txt), o toque é simplesmente ignorado; as configurações da TV continuam a
  um toque de distância no botão Configurações do launcher (tela inicial).
  [`debloat-keep-cast.txt`](../../../../examples/google-chromecast-gtv-4k/debloat-keep-cast.txt) mantém o launcherx, e o painel com ele.
- **A TV só desliga junto com o box se o HDMI-CEC estiver ligado na TV.** A espera no Chromecast (pela
  tecla liga/desliga dele, ou um timer) só desligou a TV LG depois que o SIMPLINK foi ativado nas
  configurações da própria TV; outras marcas o chamam de Anynet+, BRAVIA Sync e afins.
- **O botão Input do controle é infravermelho, apontado para a TV.** Ele nunca chega ao box, então nada no
  Chromecast, nem um assistente de teclas, consegue remapeá-lo.
