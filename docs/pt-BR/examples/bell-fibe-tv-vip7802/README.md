> Tradução para o português do Brasil de [examples/bell-fibe-tv-vip7802/README.md](../../../../examples/bell-fibe-tv-vip7802/README.md). Em caso de divergência, prevalece a página em inglês.

# Bell Fibe TV (ARRIS VIP7802): Android TV 11

O set-top box de IPTV da Bell Canada, fabricado pela ARRIS (hoje CommScope), rodando Android TV 11 (SDK 30),
firmware `RTT4.240509.001` (build `11.02.02.02.160-RC.149`, `release-keys`). Ele é um receptor de TV, não uma
TV: não tem tela nem sintonizador próprio, apenas saída HDMI para a tela em que estiver ligado.
O launcher (`com.custom.tvlauncher`) e o roteamento dos botões do controle e da tecla Netflix
(`com.arris.globalkeyactions`) são da própria ARRIS/Bell, e não há entrada de sintonizador HDMI/AV a proteger -
`pm query-services --components -a android.media.tv.TvInputService` não lista nada neste box. O conteúdo da
Fibe TV é reproduzido por `ca.bell.chiclet.fibehelper`, mantido ativado - veja "Não desativados" abaixo.

## O que esta lista realmente remove: 12 pacotes, nenhum app

O `debloat.txt` desativa a telemetria e os relatórios da ARRIS/CommScope (5 pacotes, os que registram
`BOOT_COMPLETED` ou reportam o uso de volta à CommScope), dois pacotes confirmados como stubs mortos
(`com.arris.android.stb.fti`, que vem como `SetupCustomizerRecoveryStub`, um stub e não o app real de primeira
instalação; e `com.arris.quickactions`, cujo nome sugere um menu de ações rápidas, mas que não declara
nenhuma activity, serviço ou receiver capaz de mostrar um), e cinco serviços do Google TV de que a maioria dos
proprietários não sentiria falta, mas que são coisas reais e separadas, não telemetria:

| Pacote | O que é |
|---|---|
| `com.google.android.play.games` | Google Play Games: conquistas, placares, saves na nuvem para jogos Android - raramente usado em um box de TV. |
| `com.google.android.videos` | Google Play Filmes e TV, a própria loja do Google de aluguel/compra de filmes. Não afeta a Netflix, o Prime Video nem nenhum app da Bell. |
| `com.google.android.youtube.tvmusic` | YouTube Music, um app separado do app principal do YouTube (`com.google.android.youtube.tv`, que não é tocado). |
| `com.google.android.feedback` | O próprio enviador de falhas/feedback do Android TV para o Google, separado de tudo o que a Bell/ARRIS coleta. |
| `com.google.android.tvrecommendations` | Alimenta as fileiras "recomendado para você" da tela inicial original do Google TV; este box roda o launcher da própria Bell, não o do Google, então essas fileiras provavelmente nem são mostradas. Ele se reativa a cada boot neste firmware (veja "O que um reinício de fato mostrou" abaixo); desativá-lo de novo após cada boot só dura até o próximo. |

Comente qualquer um desses cinco se quiser mantê-los; essa é a convenção que as outras listas deste
repositório usam para algo que é de fato uma escolha pessoal (veja `examples/anker-nebula-d2140`,
`examples/xiaomi-mi-tv-4a`, `examples/onn-4k-streaming-box-2023`, com os mesmos pacotes tratados da mesma
forma: desativados por padrão com um comentário na linha, não separados à parte).

Este box realmente não traz muito bloat da ARRIS/CommScope além da telemetria e dos dois stubs mortos. Em
comparação com as listas de Fire TV deste repositório, que têm 150-250+ linhas porque a Amazon traz metrics,
crashmanager, logmanager, wirelessmetrics, telemetry.emitter e mais uma dúzia de pacotes de telemetria
independentes, além de serviços de conteúdo patrocinado no próprio launcher, a pegada de telemetria confirmada
deste box é de cinco pacotes, e também não há fileira patrocinada visível neste launcher para bloquear com DNS.

## Uma dependência que passou despercebida: `com.arris.oemdata` quebra o `com.arris.remoteservice`

Rascunhos anteriores tinham `com.arris.oemdata` no bloco de telemetria desativado por padrão. Pelo manifesto,
ele parecia telemetria pura (sem componentes próprios, sem permissões incomuns), então ficou ali por várias
versões desta lista. Rodar o SmartTube (um cliente de YouTube de terceiros sem relação, instalado à parte para
teste) em um box já debloatado foi o que revelou o problema: a reprodução parecia lenta, e o `top` mostrava o
`logd` preso em ~80% de um núcleo de CPU com o sistema ocioso no resto.

A causa, confirmada no código-fonte descompilado dos dois APKs (`jadx`, extraídos direto deste box):
`com.arris.oemdata` é uma ponte fina para um serviço HIDL do fabricante (`vendor.arris.oemdata@1.0`), que
expõe seis pequenos dados de hardware por um content provider: modelo do receptor IR, estado do LED, rede,
SoC, temperatura e dados de HDMI. O `com.arris.remoteservice` (um pacote `PERSISTENT`, mantido ativado - veja
"Mantidos de propósito" abaixo) lê exatamente um deles na inicialização: o número do modelo do receptor IR,
de `content://com.arris.oemdata.provider/ir`, para decidir qual estratégia de pareamento Bluetooth o controle
físico deve usar (`VIP7802wBell.loadConfig`) - pareamento assistido por IR se houver um modelo de receptor IR,
pareamento puro por anúncio Bluetooth se não houver. Com o `oemdata` desativado, essa consulta retorna `null`
em vez de um `Cursor`, a linha logo seguinte (`cursorQuery.moveToFirst()`) lança uma `NullPointerException`
sem verificação de nulo, e, como o `remoteservice` é `PERSISTENT`, o Android o reinicia imediatamente - um
loop de falhas rápido que nunca para sozinho, registrando um stack trace completo e uma entrada no DropBox a
cada ciclo. Esse volume de log é o que prendia a CPU do `logd`, e o próprio loop de falhas disputava CPU com
tudo o mais que estava em execução, incluindo o SmartTube (um cliente de YouTube de terceiros sem relação,
instalado para um teste separado) - foi isso que primeiro revelou a reprodução lenta que levou a esta
investigação. O custo prático, além da CPU: se algum dia o controle precisar ser pareado de novo (troca de
pilhas, restauração de fábrica) com o `oemdata` desativado, o `remoteservice` não consegue saber qual método
de pareamento usar para ele.

Confirmado nas duas direções, duas vezes cada: desativar o `oemdata` reproduziu o loop de falhas todas as
vezes (mais de 300 linhas de stack trace correspondentes em segundos depois de desligá-lo); reativá-lo parou o
loop imediatamente, o que foi confirmado pelo `logcat` voltando às linhas normais de reprodução e pelo `top`
mostrando o tempo ocioso do núcleo de CPU se recuperar de cerca de 88% para mais de 300% (de 400% em quatro
núcleos) em segundos. `com.arris.oemdata` foi removido totalmente desta lista - nem desativado, nem opcional -
e agora está em "Mantidos de propósito" abaixo com esta evidência. Se você já aplicou uma versão anterior desta
lista e tudo parece lento, execute
`TV_HOST=<box ip> tools/venv/bin/python -I tools/tv.py "pm enable --user 0 com.arris.oemdata"` e
procure no `logcat` os rastros de falha do `com.arris.remoteservice` para confirmar antes e depois.

## O que um reinício de fato mostrou

Rascunhos anteriores deste README diziam que os apps de conteúdo e os serviços do Google TV foram "conferidos
uma vez, sem uso prolongado" e paravam por aí. Dois ciclos reais de reinício (ativar os 13 pacotes que esta
lista tinha na época, incluindo `com.arris.oemdata`, reiniciar, medir; desativá-los, reiniciar, medir de novo)
mostraram um comportamento real e específico que vale registrar no lugar de uma ressalva genérica. O `oemdata`
foi depois removido totalmente desta lista (veja acima); as medições abaixo são anteriores a essa correção e
são relatadas como foram feitas, sem ajuste, já que os seis processos a seguir não incluem o próprio `oemdata`:

- **`com.google.android.tvrecommendations` se reativa a cada boot neste firmware.**
  Desativado com `pm disable-user`, confirmado `enabled=3` (desativado) logo antes de cada reinício,
  confirmado `enabled=1` (ativado de novo) logo depois - em dois reinícios separados. O mesmo padrão que
  `examples/anker-nebula-d2426` e `examples/anker-nebula-mars-3-air` deste repositório documentam para
  `com.google.android.katniss`: desativá-lo após cada boot só dura até o próximo. Ainda vale listá-lo, já que
  `tools/venv/bin/python -I tools/check.py --fix` (ou rodar esta lista de novo) o desativa novamente, e o
  launcher deste box nem tem onde mostrar as fileiras que ele alimentaria.
- **Três pacotes continuaram rodando por um tempo mesmo depois de desativados.** `com.commscope.report.bell`,
  `com.commscope.notification.bell.merlin` e `com.arris.quickactions` têm a flag `PERSISTENT` no manifesto.
  Depois de um reinício em que já estavam com `pm disable-user`, na *próxima* vez que foram conferidos ainda
  estavam vivos como processos (`ps -A` os mostrava `S`leeping, cada um ocupando 4-7 MB de PSS), e
  `am force-stop` também não conseguia matá-los - o Android protege processos `PERSISTENT` das duas coisas.
  Só se confirmou que tinham sumido depois de mais um reinício completo. Se você aplicar esta lista e conferir
  o `ps -A` imediatamente, não se surpreenda ao ver esses três por mais um ciclo de boot; um segundo reinício
  os elimina.
- **Em um box recém-iniciado com todos os 13 (a composição da lista na época) reativados**, seis processos
  começaram automaticamente sem ninguém abrir nada: `com.commscope.report.bell`,
  `com.commscope.notification.bell.merlin` e `com.arris.quickactions` (os três pacotes `PERSISTENT` acima),
  mais `com.google.android.tvrecommendations`, `com.google.android.videos` e
  `com.google.android.play.games`, juntos ocupando cerca de 103 MB de PSS (9+4+11+18+34+27 MB). Nenhum desses
  seis é o `com.arris.oemdata`, então este número não é afetado pela remoção posterior dele da lista. Os demais
  pacotes (o resto do conjunto de telemetria/stubs, YouTube Music, feedback) não iniciaram sozinhos; só rodam
  se algo os chamar. Desativar os 12 pacotes da lista atual remove esses ~103 MB e o custo de CPU/tempo de
  boot de seis processos a menos iniciando, algo modesto em um box de 3,9 GB, mas real, não uma economia
  teórica.

## Não desativados por padrão, mas cada um com sua linha opcional: apps de conteúdo pré-instalados

Rascunhos anteriores desta lista colocavam CTV, TSN, Noovo, TOU.TV, o Weather Network, iHeartRadio, Tubi e o
próprio player Fibe da Bell no nível padrão, com o raciocínio de que a Bell os tinha pré-instalado. Isso estava
errado e foi corrigido: ser pré-instalado não faz de um app um bloat. São serviços gratuitos e reais que as
pessoas no Canadá usam, e cada um agora tem a própria linha comentada no `debloat.txt` se você quiser
removê-lo - só o texto, sem uma linha para descomentar, não é uma opção de verdade:

| Pacote | O que é |
|---|---|
| `ca.bell.chiclet.fibehelper` | O próprio player da Fibe TV. Desativá-lo remove totalmente a TV ao vivo. |
| `ca.bellmedia.cravetv` | CraveTV, um serviço pago da Bell Media - precisa de assinatura, como a Netflix (opcional mais abaixo, também não desativado por padrão). |
| `ca.ctv.ctvgo` | CTV, o app gratuito com anúncios da emissora da Bell Media. |
| `ca.tsn.mobile.android` | TSN: placares e melhores momentos gratuitos, um nível por assinatura para jogos ao vivo. |
| `com.vmediagroup.noovo` | Noovo, a emissora gratuita da Bell Media em francês. |
| `tv.toutv.androidtv` | ICI TOU.TV, o app de streaming gratuito da Radio-Canada. |
| `com.clearchannel.iheartradio.tv` | iHeartRadio: rádio gratuita, não é específica da Bell, mas ainda é um serviço real. |
| `com.pelmorex.WeatherEyeAndroid.tv` | The Weather Network: o app de clima mais usado do Canadá. |
| `com.tubitv` | Tubi: filmes e TV gratuitos com anúncios, não é específico da Bell. |
| `com.quickplay.android.bellmediaplayer` | Também é conteúdo, não telemetria; veja as permissões dele abaixo. |

Nenhum deles abre sozinho um player ou uma interface no boot. Seis dos sete registram
`androidx.work.impl.background.systemalarm.RescheduleReceiver`, o código padrão da própria biblioteca
AndroidX WorkManager para reagendar tarefas em segundo plano após um reinício - normal para qualquer app que
use a biblioteca, não é evidência de um comportamento específico do app. Dois (`tv.toutv.androidtv`,
`com.clearchannel.iheartradio.tv`) também registram um receiver próprio de atualização de recomendações, que
poderia preencher uma fileira em um launcher que o lesse; este launcher não lê. Nenhum dos dez apareceu no
`ps -A` nos dois ciclos de reinício descritos em "O que um reinício de fato mostrou" acima, nos quais seis
pacotes sem relação iniciaram sozinhos - um ponto de comparação real, não apenas um retrato de um momento.

Isso segue a forma como as próprias listas de Fire TV deste repositório tratam os pré-instalados da Amazon:
Prime Video, Amazon Music, Amazon Kids e Luna continuam ativados por padrão, e uma lista só anota "escolha do
proprietário, mantenha se usar" em vez de desativá-los.

Um exemplo do repositório desativa por padrão os apps de streaming pré-instalados: `examples/homeplus-stb-6252c`,
um set-top box Android TV com 1,85 GB de RAM, cujo mantenedor encontrou esses apps residentes com 130-170 MB
ociosos cada um depois do boot - a justificativa dada é a pressão de RAM em um box com pouca memória, não o
simples fato de serem pré-instalados. Este box tem cerca de 3,9 GB de RAM, e em dois ciclos completos de
reinício nenhum dos dez apps de conteúdo acima iniciou sozinho como fizeram seis pacotes do Google/ARRIS sem
relação (veja "O que um reinício de fato mostrou") - sem evidência do mesmo custo de processo residente, então
eles continuam opcionais em vez de desativados por padrão aqui. Se você notar algum deles residente e pesado
depois de uso real, isso seria motivo para rever a decisão, como fez a lista do Início+.

## Opcionais: três pacotes da ARRIS com uma função real, ainda que dispensável

Um bloco comentado traz três pacotes que fazem algo real, só que não é algo de que todo mundo precisa:
`com.arris.upnpapp` (descoberta UPnP/DLNA - permite que outros aparelhos da sua rede encontrem este box, e que
ele encontre servidores de mídia UPnP; pule esta linha se você não usa nenhum dos dois),
`com.arris.customizer.rro.merlin` (o Runtime Resource Overlay de `com.arris.customizer`, abaixo - desativar o
overlay sem o app deixa o `customizer` rodando com os recursos padrão, então desative os dois juntos se for
desativar um deles) e `android.autoinstalls.config.arris.vip7802w` (configuração do Play Auto Install: em um
box novo ou depois de uma restauração de fábrica, é o que reenvia silenciosamente pela Play Store o conjunto
de apps escolhido pela Bell; se o seu box já passou da primeira configuração, ele já fez seu único trabalho e é
inofensivo desativá-lo agora, mas reative-o antes se algum dia quiser que o conjunto de apps da Bell seja
restaurado automaticamente após uma restauração).

## Fora deste arquivo: sete pacotes da ARRIS/CommScope que não são bloat

Um rascunho anterior desta lista oferecia `com.arris.gtvs`, `com.arris.chmframework`,
`com.commscope.rcu.bell`, `com.commscope.android.fti.bell.merlin`,
`com.commscope.network.bell.merlin`, `com.commscope.nexusservice` e `com.arris.oemdata` como opcionais ou
(no caso do `oemdata`) desativados por padrão. Isso estava errado nos dois casos: o `debloat.txt` é uma lista
de bloat, e nenhum desses sete é bloat em nenhuma definição - seis sustentam uma função normal do aparelho, e o
sétimo (`oemdata`) parecia telemetria, mas acabou sendo uma dependência real de outro pacote mantido (veja
acima). É a mesma categoria que o CONTRIBUTING.md manda os contribuidores deixarem totalmente de fora para os
pacotes essenciais do próprio AOSP:

| Pacote | O que faz |
|---|---|
| `com.arris.gtvs` | Traz um `MasterClearReceiver` (restauração de fábrica) e um `CustomizerReceiver`. |
| `com.arris.chmframework` | Traz um `DiagReceiver` e um `DevUnlockReceiver`: diagnóstico e desbloqueio de desenvolvedor. |
| `com.commscope.rcu.bell` | O app de gestão do próprio controle: `FindRemoteReceiver` ("encontrar meu controle") e um `FirmwareUpgradeReceiver` para o firmware do próprio controle. |
| `com.commscope.android.fti.bell.merlin` | O assistente de configuração inicial de rede/Wi-Fi do box (`NetworkSetupActivity`, `WifiHandoffWaitActivity`, `UpgradeActivity`) - o equivalente da Bell/ARRIS ao setupwraith do Google TV, abaixo. |
| `com.commscope.network.bell.merlin` | Tem uma `MainActivity` ativa, não é um serviço adormecido - provavelmente uma tela de diagnóstico de rede que o suporte da Bell poderia pedir para você abrir. |
| `com.commscope.nexusservice` | Solicita `RECEIVE_KEY_PRESS`, `RECEIVE_POWER_BUTTON_OVERRIDE`, `SWITCH_DISPLAY_MODES` e `HDMI_CEC`: tratamento das teclas do controle, do botão de energia e do modo de exibição. |
| `com.arris.oemdata` | Faz a ponte de seis pequenos dados de hardware (modelo do receptor IR, LED, rede, SoC, temperatura, HDMI) de um serviço HIDL do fabricante para um content provider. O `com.arris.remoteservice` lê o modelo IR para escolher a estratégia de pareamento Bluetooth do controle físico; desativado, essa consulta o faz travar (veja "Uma dependência que passou despercebida" acima). |

`com.arris.customizer` (solicita `com.netflix.ninja.permission.NETFLIX_KEY` junto com suas próprias
permissões de reinício/recuperação) e `com.arris.remoteservice` (traz `ArrisRemoteBroadcastReceiver` e
`ArrisRemoteContentProvider`; confirmado no código descompilado: a classe Application dele
(`VIP7802wBell`) lê o modelo do receptor IR de `com.arris.oemdata` a cada inicialização e escolhe o gatilho de
pareamento Bluetooth conforme o resultado, portanto ele é o serviço de parear/desparear/encontrar o controle
Bluetooth, não o roteamento de teclas sempre ativo, que é o `com.arris.globalkeyactions` e continua ativado)
foram excluídos pelo mesmo motivo: ambos mexem com o controle, e nenhum deles é telemetria nem app de
conteúdo.

Esta seção existe para que um revisor ou um futuro contribuidor veja o que foi analisado e descartado, sem
repetir as mesmas verificações. Seis dos sete não mostraram nada parecido com telemetria ou pressão de RAM; o
sétimo mostrou algo pior do que as duas coisas - uma dependência forte de outro pacote mantido.

## Retido: o atualizador de firmware

`com.arris.arus.updater` está comentado, então as atualizações de firmware continuam chegando por padrão,
conforme a própria regra deste repositório contra desativar atualizações para todos. Descomente a linha você
mesmo se quiser interrompê-las; veja `docs/firmware-updates.md`.

## Nem sequer oferecidos: três recursos populares do Google TV

A busca por voz do Assistente, a transmissão pelo Chromecast e o app de controle pelo celular não estão no
`debloat.txt`, nem comentados nem de outra forma. Um rascunho anterior os oferecia como opcionais, ao lado do
UPnP e do Play Auto Install; pensando melhor, isso não se sustenta, porque, ao contrário desses dois, são
recursos populares que a maioria dos proprietários usaria e sentiria falta na hora, não pequenas
conveniências:

| Pacote | O que é | O que você perderia se o desativasse mesmo assim |
|---|---|---|
| `com.google.android.katniss` | O backend de busca por voz do Google Assistente no Android TV/Google TV. | O botão de microfone do controle deixa de fazer qualquer coisa; não há busca por voz em nenhum lugar do box. |
| `com.google.android.apps.mediashell` | Chromecast integrado: permite que um celular ou notebook transmita vídeo/áudio para este box por Wi-Fi. | A transmissão de qualquer app do celular (YouTube, Spotify, uma aba do navegador) para este box deixa de funcionar. |
| `com.google.android.tv.remote.service` + `.rro` | Permite que o app de celular "Android TV Remote" controle este box por Wi-Fi. | O celular deixa de funcionar como segundo controle ou teclado. O controle físico da própria Bell (`com.arris.globalkeyactions`) é um pacote separado, não afetado de qualquer forma. |

## Opcionais: apps de streaming populares

Um bloco comentado traz `com.netflix.ninja` (Netflix), `com.amazon.amazonvideo.livingroom`
(Prime Video) e `com.google.android.youtube.tv` (YouTube). São os serviços que a maioria das pessoas neste box
realmente usa, então não são desativados por padrão - mas várias outras listas deste repositório também
oferecem a Netflix e o Prime Video como removíveis (`examples/acer-ar3-r3`, `examples/benq-qs01`,
`examples/dexp-a651`), para um proprietário que de fato não use um deles. Descomente apenas o que você tem
certeza de que não usa. Desativar `com.netflix.ninja` não afeta, de qualquer forma, o
`com.arris.globalkeyactions`, o botão Netflix dedicado do controle da Bell - esse pacote continua ativado de
todo modo, já que também cuida do roteamento comum dos botões.

O box em que isto foi testado roda a lista padrão de 12 pacotes mais as linhas opcionais da ARRIS, com
Netflix, Prime Video e YouTube todos mantidos - essa é a escolha de um proprietário, não o padrão
recomendado. A maioria das pessoas deve parar nos 12 e decidir o resto linha por linha.

## Nem sequer oferecido: o assistente de configuração (`com.google.android.tungsten.setupwraith`)

Um rascunho anterior desta lista o colocava no bloco opcional do Google TV, ao lado do Chromecast e do
Assistente. Pensando melhor, isso não se sustenta, e ele não é oferecido aqui: este é o próprio fluxo de
primeira configuração do Google (pareamento Wi-Fi, login na conta Google, configuração assistida pelo
celular), e roda uma vez, na configuração inicial. Uma restauração de fábrica devolve a partição de sistema à
imagem de fábrica, o que traz este pacote de volta seja qual for o estado de `pm disable-user` em que estava
antes da restauração - então desativá-lo hoje não sobrevive ao único evento (uma restauração) em que voltaria a
importar. O que sobra é só o lado ruim, sem o lado bom:

- Se a rede Wi-Fi foi salva durante o fluxo de primeira execução do próprio setupwraith, desativá-lo apaga
  essa rede e tira o box do Wi-Fi.
- No Google TV, se nenhum outro launcher estiver instalado e ativado ainda, ele pode assumir a HOME e fazer o
  `system_server` entrar em loop de falhas (`docs/TROUBLESHOOTING.md`).

Peso morto depois que a configuração termina, risco real sem ganho duradouro - não vale a pena oferecê-lo como
troca.

## Situação

Aplicada e conferida após reinício: em dois ciclos completos de reinício com a lista na composição de 13
pacotes da época (13 ativados e reiniciado; 13 desativados e reiniciado de novo), `pm list packages -d`
manteve 12 dos 13 - `com.google.android.tvrecommendations` se reativa a cada boot neste firmware, veja "O que
um reinício de fato mostrou" acima. Um desses 13, `com.arris.oemdata`, depois se mostrou capaz de colocar
`com.arris.remoteservice` em loop de falhas quando desativado (veja acima) e foi removido totalmente da lista;
a lista atual tem 12 pacotes. As configurações abriram pelo launcher
(`com.android.tv.settings/.MainSettings`, ainda o único app que responde a `android.settings.SETTINGS`),
e `com.custom.tvlauncher` continuou sendo o único app a responder à HOME o tempo todo, inclusive enquanto o
`remoteservice` estava em loop de falhas. `com.google.android.tungsten.setupwraith` por acaso já estava
desativado no box do testador, por um trabalho anterior sem relação, com a rede Wi-Fi salva já esquecida e
conectada de novo antes; nada quebrou, mas veja acima por que isso não é oferecido como algo a fazer de
propósito. Provisória além desses ciclos de reinício: ninguém usou esta lista no dia a dia ainda; acrescente
uma nota aqui se você usar.

## Mantidos de propósito, não oferecidos nem como opcionais

| Pacote | Motivo |
|---|---|
| `com.arris.globalkeyactions` | Solicita `ca.bell.fiberemote.permission.BUTTON` e `com.netflix.ninja.permission.NETFLIX_KEY`: o roteamento dos botões do controle da Bell e da tecla Netflix. |
| `com.arris.oemdata` | O `com.arris.remoteservice` lê o modelo do receptor IR por este provider para escolher a estratégia de pareamento Bluetooth do controle; veja "Uma dependência que passou despercebida" acima. |
| `com.broadcom.nrdphelper` | Solicita `android.permission.HDMI_CEC`. |
| `com.custom.tvlauncher` | O único pacote que responde à HOME neste box. |
| `com.apple.atve.androidtv.appletv` | App Apple TV pré-instalado com acesso de escrita ao EPG (`com.android.providers.tv.permission.WRITE_EPG_DATA`); conteúdo, não telemetria, como os apps pré-instalados da Bell acima. |
| `ca.bell.chiclet.fibehelper`, `ca.bellmedia.cravetv`, `ca.ctv.ctvgo`, `ca.tsn.mobile.android`, `com.vmediagroup.noovo`, `tv.toutv.androidtv`, `com.clearchannel.iheartradio.tv`, `com.pelmorex.WeatherEyeAndroid.tv`, `com.tubitv`, `com.quickplay.android.bellmediaplayer` | Apps de conteúdo pré-instalados, opcionais - veja "Não desativados por padrão" acima. |
| `com.netflix.ninja`, `com.amazon.amazonvideo.livingroom`, `com.google.android.youtube.tv` | Apps de streaming populares, opcionais - veja "Opcionais: apps de streaming populares" acima. |
| `com.google.android.katniss`, `com.google.android.apps.mediashell`, `com.google.android.tv.remote.service` + `.rro` | Recursos populares do Google TV, não oferecidos nem como opcionais - veja "Nem sequer oferecidos" acima. |
| Os pacotes `*.rro.merlin` que não estão neste arquivo (`com.arris.arus.updater.rro.merlin`, `com.commscope.tvsettings.bell.rro.merlin`, `com.android.wifi.resources.bell.merlin`) | Runtime Resource Overlays, não apps, e não são agentes de telemetria por si sós (diferente de `com.arris.customizer.rro.merlin`, que é opcional - veja "três pacotes da ARRIS com uma função real, ainda que dispensável" acima). |

Apps instalados por sideload que já estavam neste box (Termux styling, o Firefox do F-Droid, um layout de
teclado Colemak) são instalações do próprio proprietário, não pré-instalados da Bell/ARRIS, e não fazem parte
desta lista.

## As permissões do `com.quickplay.android.bellmediaplayer`

Este é o próprio player da Fibe TV (`ca.bell.fiberemote.tv.MainTvActivity`), não um app paralelo, e por isso é
mantido em vez de desativado. Ainda assim, vale conhecer o conjunto de permissões: ele declara um
`NotificationListenerService` (`SystemNotificationListenerService`) que, se algum dia fosse concedido,
poderia ler o conteúdo de todas as notificações do box. `settings get secure
enabled_notification_listeners` voltou vazio neste box, o que significa que nada está registrado atualmente
como listener ativo por esse caminho - declarar a capacidade no manifesto não é o mesmo que usá-la, e não se
observou que ele lesse notificações. Ele também detém `ACCESS_ALL_EPG_DATA` e `SYSTEM_ALERT_WINDOW`
(desenhar sobre outros apps), ambas plausivelmente explicadas por um overlay de "tocando agora" e pela
necessidade do guia de programação completo, e tem dois canais de notificação próprios
(`REMINDERS_CHANNEL_ID`, `DOWNLOAD_AND_GO_CHANNEL_ID`), ou seja, publica lembretes e status de download, algo
comum em um app de streaming. Nada disso é desativado aqui; está registrado para que um proprietário que queira
olhar mais de perto saiba por onde começar.

## Testado depois do debloat

As configurações abriram pelo launcher, o launcher continuou como Início em dois reinícios, e
`adb shell getprop ro.adb.secure` lê `1` (o ADB de rede ainda exige a confirmação "Allow" na tela).
O HDMI-CEC e a tecla Netflix do controle não foram exercitados separadamente com eventos reais de hardware
nesta sessão; os dois pacotes foram deixados ativados especificamente por causa das permissões acima, não
porque foram testados e considerados necessários.
