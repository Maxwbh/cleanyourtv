> Tradução para o português do Brasil de [docs/devices/estream4k-sei500l.md](../../devices/estream4k-sei500l.md). Em caso de divergência, prevalece a página em inglês.

# eSTREAM4K SEI500L (SEI Robotics, Android TV 10): `pm disable-user` é recusado, então o conjunto é suspenso

Três unidades do mesmo box (duas no Wi-Fi, uma na Ethernet), um dia, [relatado na #4861](https://github.com/Gathin23/cleanyourtv/issues/4861).
Por isso esta é uma nota e não uma pasta em `examples/`: o CONTRIBUTING pede alguns dias convivendo com uma
lista, e de qualquer forma o `tools/disable.sh` não consegue aplicar uma aqui - cada linha de uma lista é
recusada, então os pacotes abaixo foram suspensos manualmente, uma chamada de shell cada. O mesmo aparelho já
foi relatado uma vez antes, sem que o ADB fosse alcançado
([#2312](https://github.com/Gathin23/cleanyourtv/issues/2312), mesmo `SEI500L`, mesmo build `6945`).

## Identifique o aparelho

| Campo | Valor |
|---|---|
| Tipo de aparelho | Set-top box de operadora (o box `+móvil` da Liberty), middleware NES |
| Fabricante | SEI Robotics, device `SEI500L`, hardware Amlogic |
| Android | 10 (SDK 29), build `QTT8.201201.004.6945 release-keys`, patch de segurança 2024-10-05 |
| ABI | somente 32 bits (`armeabi-v7a`) |
| Home original | `com.tivo.hydra.app/.MainActivity`, que também é o app de TV ao vivo |
| Unidades | três, 2026-12-07: duas por Wi-Fi, uma por Ethernet, todas se comportando do mesmo jeito |

## `pm disable-user` é recusado

Todo `pm disable-user` responde `This command is illegal!`, e desinstalar é pior: `pm uninstall --user 0`
responde `core application` e `pm uninstall` responde `DELETE_FAILED_INTERNAL_ERROR`. É a mesma recusa que o
[TiVo Stream 4K](../../../examples/tivo-stream-4k/README.md), o
[Nokia Streaming Box 8000](../../../examples/nokia-streaming-box-8000/README.md) e os
[boxes waipu.tv](waipu-tv-stick.md) dão: firmware construído sobre o middleware NES, com os serviços `com.nes.*`.

O que funciona, por pacote: `pm suspend --user 0 <pkg>`, `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore` e
`am force-stop <pkg>`. Os onze abaixo continuaram suspensos ao longo dos reinícios daquela sessão.

O próprio Apps > Desativar das Configurações é uma segunda alavanca, mas só para três deles:
`com.google.android.videos`, `com.google.android.play.games` e `com.google.android.youtube.tvmusic`
desativados lá continuam desativados (esse caminho também remove as atualizações deles). Os três desativados
assim por causa de telemetria - `com.google.android.feedback`, `com.google.android.tvrecommendations` e
`com.google.android.katniss` - voltaram **ativados** depois de um boot, e é por isso que estão na lista de
suspensos.

Um pacote suspenso ainda recebe os broadcasts de boot: o `com.nes.tvbugtracker` e o processo `:interactor` do
`katniss` iniciam novamente depois de um reinício. Eles não conseguem desenhar nada, então a suspensão vale no
que diz respeito à tela.

## Suspensos

| Pacote | O que é |
|---|---|
| `com.nes.tvbugtracker` | rastreador de bugs do fabricante (telemetria) |
| `com.google.android.feedback` | feedback do Google |
| `com.google.android.tv.bugreportsender` | relatórios de bugs do Google TV |
| `com.google.android.tvrecommendations` | fileiras de recomendações |
| `android.autoinstalls.config.sei` | instalações pré-carregadas da operadora |
| `com.google.android.play.games` | Play Games |
| `com.android.printspooler` | spooler de impressão |
| `com.google.android.youtube.tvmusic` | YouTube Music |
| `com.google.android.katniss` | Assistant; limpá-lo também limpou `voice_interaction_service` e `voice_recognition_service` |
| `com.google.android.videos` | Play Movies |
| `com.google.android.backdrop` | proteção de tela ambiente; antes, a proteção de tela foi trocada para `com.android.dreams.basic/.Colors` |

Para desfazer, usa-se o mesmo que as notas dos SEI irmãos usam, por pacote: `pm unsuspend --user 0 <pkg>` e
`cmd appops set <pkg> RUN_ANY_IN_BACKGROUND allow`; o `com.google.android.backdrop` também precisa que a
proteção de tela volte a apontar para ele.

## Home

`com.tivo.hydra.app` é ao mesmo tempo a tela inicial e o app de TV ao vivo, então continua sendo a Home: o
launcher daqui é aberto a partir dele, em vez de substituí-lo.

O launcher foi compilado a partir de `launcher/` com `STOCK_LAUNCHER=none INPUT_KEY_SERVICE=1`, e `app_keys`
definido como `284:library`. `cmd package set-home-activity --user 0 com.tivo.hydra.app/.MainActivity` mantém o
app da operadora como Início, e a tecla Apps do controle (scancode 580, que o layout informa como
`KEYCODE_ALL_APPS`, 284) abre o launcher através do `InputKeyService`.

`am force-stop com.gathin.tvhome` desvincula o `InputKeyService` junto; gravar `enabled_accessibility_services`
novamente traz o serviço de volta. O `com.nes.coreservice` **não** removeu o launcher ao longo de dois
reinícios neste box, ao contrário do que o TiVo Stream 4K faz.

## Mantidos

Play Store e Play services, o teclado, o Chromecast (`com.google.android.apps.mediashell`), QuickSet/CEC,
pareamento do controle, os dois atualizadores OTA e o próprio `com.tivo.hydra.app`.

## O que esta nota não é

A execução do próprio autor do relato em três unidades, um dia: não há lista de vários dias, e nada disso foi
executado de novo para esta página. Ela registra a recusa e o caminho da suspensão para um modelo que nenhuma
outra página da árvore menciona.
