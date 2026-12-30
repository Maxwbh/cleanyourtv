> Tradução para o português do Brasil de [docs/devices/haier-matrixtv-ce-android11.md](../../devices/haier-matrixtv-ce-android11.md). Em caso de divergência, prevalece a página em inglês.

# Haier MatrixTV CE (`deto`, Android 11 `RTM9.241015.206`): uma nota de estado observado

Do relato de @ihimranhossain em [#5171](https://github.com/Gathin23/cleanyourtv/issues/5171),
2026-12-22. Isto **não** é um `debloat.txt`: o relato responde "Debloat worked, launcher did not",
não nomeia nenhum pacote que tenha desativado e não traz saída de erro nem captura de tela, então não há
nada que o [`tools/disable.sh`](../../../tools/disable.sh) possa aplicar. Ele é registrado porque a string do
modelo e o device são os de um aparelho que este repositório já lista com um firmware mais novo, e porque o
relato traz a lista de pacotes de fábrica daquele build.

## Identifique o firmware

| Campo | Valor relatado |
| --- | --- |
| Modelo (como relatado) | Haier MatrixTV CE |
| `ro.product.device` | `deto` |
| Android / SDK | 11 / 30 |
| Build | `RTM9.241015.206` |
| Plataforma (nomes de pacotes) | pilha de TV MediaTek com middleware CVTE (`com.cvte.tv.at`, `com.cvte.autobacklight`) |
| Inventário | 130 pacotes: 71 do fabricante e do Google, 59 do núcleo do Android; 8 apps instalados pelo usuário não listados |
| Relato | um aparelho, lista de pacotes exportada pelo Tellyscope 0.18.0 |

[`examples/haier-h32s80efx/`](../../../examples/haier-h32s80efx/debloat.txt) é o mesmo
`ro.product.model` ("Haier MatrixTV CE") e device `deto` no Google TV 14 (API 34), build
`UKNV.260302.001`; esta unidade informa Android 11, build `RTM9.241015.206`, uma linha de firmware mais
antiga. O relato não dá o código do produto, então não está estabelecido se é o mesmo produto HRT56EU
daquela pasta. Nada nesta página foi medido aqui: o relato é a única fonte, e nenhum estado de pacote foi
lido.

## O que o inventário traz

- **Google TV sobre uma base Android 11, não Android TV.** `com.google.android.apps.tv.launcherx`,
  `com.google.android.apps.tv.dreamx` e `android.autoinstalls.config.google.gtvpai` estão presentes e
  `com.google.android.tvlauncher` não. Nenhum dos pré-instalados do lado da Haier do build Android TV 11
  em [`examples/haier-android-tv-dvb2k/`](../../../examples/haier-android-tv-dvb2k/debloat.txt) está aqui:
  `android.autoinstalls.config.haier.hanyang`, `com.haier.yudee.tv`, `com.haier.sharetv.webview`,
  `com.cvte.haier.tv.appmanager`, `tv.anoki.acr.controller`, `com.google.android.tvrecommendations`
  e `com.google.android.partnersetup` estão ausentes.
- **O par de tela inicial original que o cabeçalho da entrada do Google TV 14 discute** está instalado:
  `com.google.android.apps.tv.launcherx` e `com.google.android.tungsten.setupwraith`.
  `com.haier.launcher.haiermatrix` está instalado ao lado deles; a lista do Android TV 11 o chama de
  launcher de conteúdo da Zeasn, não a tela inicial do sistema.
- **Os apps de fábrica são o conjunto CVTE/Haier**: `com.cvte.tv.at`, `com.cvte.autobacklight`,
  `com.at.factory.androidtvaidlservice`, `com.at.factory.factorymanager`, `mediatek.factorymenu.ui`,
  e `com.haier.hkcfac` (um receptor global de teclas, segundo as notas do aparelho com Google TV 14). O app
  da tecla de fábrica que a nota da Durabrand e a nota `dupont` da Haier documentam é
  `com.cvte.tv.hkcfac`; este inventário não tem esse pacote. Não abra nenhum deles:
  [TROUBLESHOOTING.md](../TROUBLESHOOTING.md) ("Working on the TV") registra o que abrir o app de produção
  fez com um aparelho Haier/CVTE.
- **A pilha de TV ao vivo e de entradas** é a que as duas listas da Haier citam:
  `com.mediatek.wwtv.tvcenter`, `com.mediatek.wwtv.setupwizard`, `com.mediatek.wwtv.mediaplayer`,
  `com.mediatek.wwtv.webview`, `com.mediatek.tvinput`, `com.mediatek.tv.service`,
  `com.mediatek.tv.oneworld.tvcenteroverlay`, `com.mediatek.overlay.tvcenter`, `com.mediatek.autopair`,
  `com.mediatek.androidbox`, `com.mediatek.network`,
  `com.mediatek.android.leanbacklauncher.partnercustomizer` e
  `com.mediatek.android.boot.appsplashscreen`.
- **Apps da Haier e de parceiros**: `com.haier.appmanager.dispatcher`, `com.haier.apps`,
  `com.haier.apps.evoSmart`, `com.haier.oemtabprovider`, `com.haier.tv.hmagicboard`,
  `com.haier.tvhousekeeper`, `com.haier.emanual`, `com.haier.bt_pair_tips`,
  `com.haierubic.usmartdevice`, `it.hon.service` e `it.hon.onboarding`. Apps de streaming pré-instalados:
  `com.netflix.ninja`, `com.google.android.youtube.tv`, `com.google.android.youtube.tvmusic`,
  `com.amazon.amazonvideo.livingroom` e `com.google.android.play.games`.

Dos 14 pacotes que a lista do Google TV 14 desativa, 13 estão instalados nesta unidade; só falta
`com.google.android.videos`. Dos 14 da lista do Android TV 11, 8 estão instalados. Se as escolhas da lista do
Google TV 14 valem no `RTM9.241015.206` não foi testado: a execução do próprio relato não citou nenhum
pacote.

## A metade do launcher não é respondida pelo relato

O relato diz apenas "Debloat worked, launcher did not", então esta página não tenta adivinhar onde ele
parou. Duas coisas medidas em outro lugar são o que um leitor com esta unidade vai querer, e nenhuma foi
confirmada no `RTM9.241015.206`:

- No aparelho `deto` com Google TV 14, a tecla Início vai para o `launcherx` com prioridade 2 e depois para
  `setupwraith/.RecoveryActivity` com prioridade 1, um filtro HOME de terceiros tem prioridade 0, então
  `set-home-activity` sozinho não faz nada, e desativar apenas aquele componente é recusado para o shell
  (o cabeçalho daquela lista).
- Em placas CVTE, identificadas por qualquer pacote `com.cvte.*`, o launcher original continua ativado, a
  menos que a pasta do próprio modelo o desative; as entradas sobre tela inicial em branco e animação de
  boot em [TROUBLESHOOTING.md](../TROUBLESHOOTING.md) são o caminho de volta.

## Unidades relacionadas

- [`examples/haier-h32s80efx/`](../../../examples/haier-h32s80efx/debloat.txt) - MatrixTV CE, HRT56EU,
  `deto`, Google TV 14 `UKNV.260302.001`, Tailândia; a lista testada para este modelo.
- [`examples/haier-android-tv-dvb2k/`](../../../examples/haier-android-tv-dvb2k/debloat.txt) -
  HaierATVT56DVB, `broadway`, Android TV 11 `RTMA.250416.179`.
- [`docs/devices/haier-haieratvt32dvb.md`](haier-haieratvt32dvb.md) e
  [`docs/devices/durabrand-durat32isdb.md`](durabrand-durat32isdb.md) - as notas das placas Haier/CVTE
  `dupont`.
