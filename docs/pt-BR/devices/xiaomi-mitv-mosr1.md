> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mosr1.md](../../devices/xiaomi-mitv-mosr1.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MOSR1: Android TV 11

Firmware `RTT8.210119.001.1239`, Android 11 / SDK 30. Uma unidade, configuração inicial em
26 de outubro de 2026 e um acompanhamento do dono em 27 de outubro. São observações de sessões curtas
daquela unidade, não uma lista de debloat de vários dias nem uma recomendação para aplicar a lista de outro
modelo: a lista para este modelo é
[`examples/xiaomi-mitv-mosr1/debloat.txt`](../../../examples/xiaomi-mitv-mosr1/debloat.txt), seis
pacotes que uma unidade diferente no build `.1453` ainda tinha desativados depois de sete dias. Esta página
registra os pacotes da Xiaomi, o comportamento do PatchWall e a contrapartida do assistente de teclas que
aquela lista deixa de fora.

## Passagem da tela inicial

O componente original da tela inicial era `com.google.android.tvlauncher/.MainActivity`. O launcher (tela
inicial) de referência, `com.gathin.tvhome/.MainActivity`, foi instalado e iniciado com sucesso. Ele foi
verificado com uma captura de tela da TV e `mFocusedApp` enquanto o launcher original ainda estava ativado.

Com a tela inicial original ativada, `cmd package set-home-activity` imprimiu `Success`, mas a resolução da
tela inicial ainda retornava `com.google.android.tvlauncher/.MainActivity`. Depois que o launcher original
foi desativado pelo `tools/disable.sh` e a preferência definida de novo, um toque na tecla Início trouxe o
launcher de referência e `mFocusedApp` confirmou.

Outros candidatos a tela Início incluíam `com.duokan.factorytest/.FactoryLauncher` e
`com.android.tv.settings/.system.FallbackHome`. Nenhum dos dois é um launcher substituto; a activity de
fábrica nunca foi iniciada. `com.google.android.tungsten.setupwraith` estava instalado, mas não aparecia
entre os candidatos a tela Início, então foi deixado ativado.

## Mudanças de pacotes e reinício

A lista original de pacotes desativados estava vazia. Estes nove pacotes foram desativados para o usuário 0,
em pequenos lotes com capturas de tela entre eles, e todos os nove continuaram desativados depois de um
reinício:

| Pacote | Motivo nesta sessão |
| --- | --- |
| `com.miui.tv.analytics` | Analytics da Xiaomi |
| `com.xiaomi.statistic` | Estatísticas / envio de logs da Xiaomi |
| `com.mitv.tvhome.michannel` | Fileiras de recomendações da Xiaomi |
| `com.xm.webcontent` | WebView promocional da Xiaomi |
| `com.xiaomi.mitv.tvmanager` | Limpador do TV Manager |
| `com.google.android.tvlauncher` | Somente depois que a tela inicial substituta estava instalada e rodando |
| `com.google.android.videos` | Google Play Filmes, desativado por escolha do dono |
| `com.jio.media.stb.ondemand` | JioCinema, desativado por escolha do dono |
| `com.google.android.play.games` | Play Games, desativado por escolha do dono |

Netflix, Prime Video, Hotstar, Crunchyroll e YouTube foram mantidos. O dono relatou reprodução de streaming
funcionando e controles normais depois da configuração. Voz, Chromecast, Miracast, atualizações de
firmware, o teclado, Play Store, Play Services, Bluetooth e os serviços de TV/entrada foram mantidos.
Nenhum pacote do sistema foi desinstalado.

A tela inicial continuava sendo resolvida para o launcher de referência depois do reinício, mas a activity em
primeiro plano era `com.mitv.tvhome.atv/.app.BannerLogoA`: a TV tinha aberto o PatchWall. Uma captura de tela
confirmou o PatchWall na tela. Ser o dono da tela inicial, por si só, não estabeleceu a tela exibida ao
ligar.

## PatchWall e entradas

`com.mitv.livetv` foi mantido e usado como o `live_tv_package` do launcher.
O menu suspenso Inputs listava HDMI 1, HDMI 2, AV e Live TV. Os serviços de entrada da MediaTek continuaram
ativados. Este relato não estabelece um teste de imagem separado em cada entrada física.

O PatchWall, `com.mitv.tvhome.atv`, foi mantido ativado porque a inspeção do pacote encontrou
`.app.tv.InputSourcePopupActivity`, e o intent de entrada dele ainda era resolvido para essa activity.
Em vez disso, o pacote foi ocultado dos blocos do launcher substituto com `hidden_apps`.
Desativar o pacote inteiro não foi testado, então isto é uma precaução e não uma evidência de que o
PatchWall seja necessário para todo caminho de entrada neste modelo.

Uma tentativa de desativar apenas `com.mitv.tvhome.atv/.app.BannerLogoA` foi recusada com
`SecurityException: Shell cannot change component state`; ela não mudou o estado de nenhum componente.
`com.mitv.tvhome.mitvplus` também foi mantido porque registrava um `LiveTVInputService`.

## Assistente de teclas e volume mantido pressionado

O dono relatou inicialmente que os botões de atalho disponíveis de Início, entrada/configurações e streaming
funcionavam, e que manter o volume pressionado repetia normalmente. Para resolver o PatchWall aparecendo na
inicialização, `power_on_home_always` foi ativado com `HOME_KEY_SERVICE=1`.

O `dumpsys accessibility` mostrava o `HomeKeyService` ativado e vinculado, com `capabilities=8`.
Com esse serviço vinculado, o dono testou o controle real, e manter o volume para cima ou para baixo
pressionado avançava apenas um passo por toque. O serviço foi então desativado e `power_on_home_always`
voltou para false. O `dumpsys accessibility` não mostrava serviços ativados nem vinculados, e o dono
confirmou que o volume mantido pressionado voltou a funcionar. Nenhum assistente de teclas foi deixado
ativado.

Esta é a mesma contrapartida observada no
[relato de repetição de tecla da TCL G09](tcl-55p71b-g09-key-repeat.md). O redirecionamento automático ao
ligar não foi testado com reinício com o assistente ativado, e o `InputKeyService` não foi testado nesta
unidade. O comportamento mantido é pressionar Início se o PatchWall aparecer depois de um reinício completo.

## Botão físico Apps

O botão Apps não tinha nenhuma ação visível depois que o launcher original foi desativado. Uma captura só
desse botão mostrou o scancode `000c0199`, com eventos de baixar/soltar `EV_KEY KEY_CHAT` do Linux. Esse
rótulo do Linux não é um keycode Android verificado; o arquivo de layout de teclas do controle não podia ser
lido pelo shell. Nenhum remapeamento funcional foi estabelecido. O dono manteve os assistentes de teclas
desativados para preservar a repetição do volume mantido pressionado e usou Início e depois Baixo a partir da
dock para chegar à grade de apps.

## PatchWall ligado de novo depois do atualizador de apps da Xiaomi (build `.4499`)

Uma terceira unidade, no firmware `RTT8.210119.001.4499`, rodava uma lista maior que as duas acima: 33
pacotes desativados em 21 de outubro de 2026, entre eles o PatchWall (`com.mitv.tvhome.atv`) e o Mi TV+
(`com.mitv.tvhome.mitvplus`), com o launcher de referência como Home. Um mês depois, em 21 de novembro, a TV
apareceu no PatchWall quando foi ligada. O `tools/check.py` na lista apontou três pacotes ativados de novo:
`com.mitv.tvhome.mitvplus`, `com.mitv.tvhome.atv` e `ru.start.androidmobile` (START, um app pré-instalado). A
própria tela inicial não tinha mudado e o launcher original continuava desativado.

O `dumpsys package` dá `installerPackageName=com.xiaomi.mitv.updateservice` para os dois apps da Xiaomi, com
uma atualização datada depois que a lista foi aplicada:

| Pacote | `versionName` agora | `lastUpdateTime` |
| --- | --- | --- |
| `com.mitv.tvhome.mitvplus` | `100001` | 2026-10-26 02:26:11 |
| `com.mitv.tvhome.atv` | `4.21.148` | 2026-11-09 05:00:34 |

Ou seja, o atualizador de apps da Xiaomi substituiu os dois apps no lugar, e eles ficaram ativados de novo
depois. Qual passo os ativou não está demonstrado: o atualizador tem
`CHANGE_COMPONENT_ENABLED_STATE`, e o START voltou ativado sem nenhuma atualização (a última dele é de 2022,
instalada por `mitv.service`). Um aparelho que só roda o `tools/disable.sh` uma vez não vai perceber; o
`tools/check.py` percebe, e `tools/venv/bin/python -I tools/check.py --fix <list>` desativou os três de novo.

O dono então também desativou o `com.xiaomi.mitv.updateservice` (21 de novembro). Em 26 de dezembro, 35 dias
depois, o `tools/check.py` não apontou nada fora do lugar: todos os 34 pacotes, o atualizador incluído, ainda
estavam desativados e a tela inicial não tinha mudado.

Desativar o atualizador é escolha daquele dono, não uma recomendação para a lista deste modelo: ele tem
`RECOVERY`, `REBOOT`, `INSTALL_PACKAGES` e `DELETE_PACKAGES`, as mesmas concessões de sistema que o
atualizador de firmware `com.mitv.upgrader`, que continuou ativado. O *System update* das Configurações abre
`com.google.android.gms/.update.SystemUpdatePanoActivity`. Se as atualizações de firmware ainda chegam com o
atualizador de apps desativado não foi testado; a lista
[`xiaomi-mitv-afmu1`](../../../examples/xiaomi-mitv-afmu1/) trata o mesmo pacote como o atualizador de firmware
naquele stick. Os apps do Google Play continuam se atualizando pela Play.

### Liga sozinha às 05:00

O horário da atualização do PatchWall, 05:00:34, cai logo depois de um temporizador que esta TV mantém. O
`dumpsys alarm` mostra o `com.mediatek.tv.agent` com um alarme que desperta, `mtk.intent.rtctimer.set.bgm`:
dois despertares nos dois dias desde o último boot, o mais recente às 05:00:01 de 26 de dezembro, com a tela
permanecendo desligada. O dono também já encontrou a TV ligada à noite. O `persist.sys.boot.reason.history`
guarda uma inicialização datada de 2026-12-21 05:00:14, o que se encaixa com o mesmo temporizador ligando a TV
a partir de um desligamento completo, tela incluída. O log daquela noite já não existia, então isto é uma
coincidência de horários, não um rastro. `com.mediatek.tv.agent` é um pacote persistente da plataforma e foi
deixado como estava.

## Limitações

Esta é uma sessão curta de configuração e um relato do dono no dia seguinte, com uma verificação de
persistência de pacotes após reinício. Ela não estabelece estabilidade a longo prazo, todo caminho de
HDMI/sintonizador, um boot com ida automática para a tela inicial bem-sucedido nem o comportamento em outro
firmware ou controle. A lista em
[`examples/xiaomi-mitv-mosr1/`](../../../examples/xiaomi-mitv-mosr1/debloat.txt) é o conjunto de seis pacotes de
sete dias de um build posterior, então não diz nada sobre os pacotes da Xiaomi, o PatchWall ou o assistente
de teclas que esta página descreve; como o [CONTRIBUTING.md](../CONTRIBUTING.md) pede, uma lista para os
pacotes deste build ainda espera vários dias de uso comum.
A seção `.4499` é uma unidade e um retorno do PatchWall, e 35 dias sem outro depois que o atualizador foi
desativado; ela não mostra com que frequência o atualizador traz pacotes de volta em outros aparelhos.
