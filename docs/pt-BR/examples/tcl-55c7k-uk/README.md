> Tradução para o português do Brasil de [examples/tcl-55c7k-uk/README.md](../../../../examples/tcl-55c7k-uk/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL C7K (G08, Google TV, Android 14), firmware do Reino Unido e da UE

Um [relatório de compatibilidade da 50C805](#relatório-de-compatibilidade-tcl-50c805-wi-fi) abaixo cobre um
subconjunto conservador no mesmo build AU02; ele não valida a lista de debloat completa desta pasta.

TCL C7K QD-Mini LED, device `G08`, modelo "Smart TV Pro", firmware `UTT2.250416.001 AU02`, MediaTek, cerca de
2.4 GB de RAM. Quatro unidades já rodaram esta lista: uma 55C7K-UK no Wi-Fi (a primeira, veja o cabeçalho de
`debloat.txt`), uma 50C7K em Ethernet na Polônia, uma C6K em Ethernet no Brasil e uma 65P89L em Ethernet na UE
(as três abaixo). As duas metades funcionam neste aparelho: a lista de debloat e o launcher Clean Your TV como
Home.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os pacotes que foram desativados, agrupados e comentados |
| `config.json` | Blocos da TCL ocultos, o app de TV ao vivo e os botões Settings, Netflix e YouTube; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP da TV em `TV_HOST` e a Depuração USB
ligada.

## Instalar

A ordem importa: o setupwraith sai enquanto a tela Início do Google TV ainda é dona da tela Início, depois o
`build-and-install.sh` inicia o launcher novo e só então desativa o launcherx.

```bash
TV_HOST=<tv ip> tools/disable.sh examples/tcl-55c7k-uk/debloat.txt
HOME_KEY_SERVICE=1 TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/tcl-55c7k-uk
tools/tv.py "cmd appops set com.gathin.tvhome AUTO_START allow; cmd appops write-settings; settings put secure accessibility_enabled 1"
```

O `disable.sh` pula o launcherx na primeira execução (a proteção de Home dele), e o dreamx só deve sair depois
que a proteção de tela for trocada para `com.gathin.tvhome/.ClockDream`
(`settings put secure screensaver_components ...`). A última linha é necessária para os botões do controle
continuarem funcionando depois de reiniciar; veja abaixo. Na 50C7K, as chaves de `config.json` foram definidas
em `launcher/app/src/main/res/values/config.xml` e o envio do tema não foi executado; as chaves são as mesmas.

## Segunda unidade: 50C7K, Polônia, Ethernet

TCL 50C7K, product `G08_4K_GB`, MediaTek `mt5896`, o mesmo `UTT2.250416.001 AU02`, região UE, na porta Ethernet
integrada. Configurada em 23 de outubro de 2026, em seis lotes com capturas de tela entre eles, e reiniciada
duas vezes depois: todos os 34 pacotes continuaram desativados, nada se reativou sozinho, e a tela Início, a Ethernet,
a proteção de tela Relógio e os botões do controle voltaram. Isso é um dia de uso, não semanas.

**Escolhas diferentes da unidade do Reino Unido:** Netflix (as duas linhas) e a game bar mantidos (as linhas
deles em "Off by choice" comentadas), e Prime Video, Chromecast e AirPlay desativados (as linhas de "Kept on
this unit" descomentadas, com o atualizador da soundbar e o YouTube ainda mantidos). Os apps locais (Canal+,
TVP Sport) foram instalados pelo dono e não estão na lista. `tv.mopa.ginga` e `com.tcl.android.webview` também
estão neste build e não foram tocados.

O que foi verificado na TV: o painel de fontes do botão Input depois de cada lote, a tela Início, o menu Entradas
(HDMI 1-4 com as portas conectadas marcadas, e TV ao vivo), a troca para HDMI 1 (`com.tcl.tv/.TVActivity` na
frente), o D-pad a partir de cada borda, a proteção de tela Relógio e a reprodução do YouTube com o DNS privado
do AdGuard ligado.

Notas desta unidade:

- **O setupwraith era dono de uma rede Wi-Fi salva**, embora o aparelho funcione em Ethernet. O `disable.sh` o
  pula; com a TV em Ethernet e o dono de acordo em perder essa rede, `FORCE_SETUPWRAITH=1` o desativou e o ADB
  continuou de pé.
- **Botões do controle**: todos chegam no scancode 240 com keycodes distintos: Settings 83
  (`KEYCODE_NOTIFICATION`), Netflix 4062, YouTube 190. Lidos do `logcat` (o `TclKeyLayoutMap` e o `InputReader`
  imprimem cada tecla no nível de log padrão deste build). Com o launcherx desligado, eles não fazem nada até o
  `HomeKeyService` mapeá-los (`config.json`). O botão Input continua abrindo o painel de fontes da TCL de
  qualquer forma.
- **O assistente custa a rampa de volume**: com o `HomeKeyService` vinculado, manter o volume pressionado move
  um passo por toque em vez de subir em rampa, como na
  [nota do G09](../../devices/tcl-55p71b-g09-key-repeat.md). O dono preferiu manter os botões. Para trocar,
  limpe `enabled_accessibility_services` e defina `accessibility_enabled 0`.
- **O assistente não estava vinculado depois de reiniciar**: `[TclAppBoot]:forbid bind service ...HomeKeyService`
  com `callee_does't_have_OP_AUTO_START_permission`, e depois o `TalkbackManager` de `com.tcl.tv` definiu
  `accessibility_enabled` como 0. O op `AUTO_START` que o `build-and-install.sh` concede não tinha chegado ao
  disco. Permitir de novo com `appops write-settings` (como na C89B, mesmo build) e gravar
  `accessibility_enabled 1` fez o assistente se vincular depois de mais duas reinicializações, a última com a
  Depuração USB desligada.
- `wm size` informa um override de 1920x1080 no painel 3840x2160 com densidade 320 direto de fábrica. Não é uma
  sobra; deixe como está.

## Terceira unidade: C6K, Brasil, Ethernet

TCL C6K, modelo "Smart TV Pro", device `G08`, product `G08_4K_GB`, o mesmo `UTT2.250416.001 AU02`, mercado
pt-BR, na porta Ethernet integrada. Configurada em 24 de outubro de 2026 em cinco lotes com capturas de tela
entre eles, depois o launcher; reiniciada duas vezes. Depois da primeira reinicialização, todos os pacotes da
lista continuavam desativados e a tela Início, a Ethernet e o DNS privado voltaram. Um dia de uso, não semanas.

**Escolhas diferentes da unidade do Reino Unido:** `com.tcl.ttvs` mantido, para atualizações de firmware, ao
preço do rastreamento do Samba TV que ele carrega. Mantidos nesta unidade: Netflix, Prime Video, YouTube Music,
Assistente (`katniss`), Chromecast, AirPlay, a game bar, o player de mídia e galeria USB e o dreamx. Desligado
por escolha, além dos da unidade do Reino Unido: o app de filmes da Google TV (`com.google.android.videos`). O
`com.tcl.channelplus` (TCL Live) foi desativado e depois reativado: ele se registra como uma entrada de TV
(`com.tcl.iptv.service.InputService`) e não tem entrada no launcher, então os canais dele só tocam pela TV ao
vivo. O `tv.mopa.ginga` não foi tocado, como na lista da 65C7K do Brasil.

O que foi verificado na TV: a tela Início depois de cada lote, o menu Entradas (HDMI 1-4 e TV ao vivo), a troca para
HDMI 1 (`com.tcl.tv/com.tcl.player.TVActivity` na frente), o TCL Live na TV ao vivo depois de reativá-lo, o
D-pad a partir de cada borda e uma tecla do Android TV Remote do Home Assistant ainda chegando à TV.

Notas desta unidade:

- **ADB de rede sem Depuração sem fio**: com a TV em Ethernet, a chave de Depuração sem fio voltava a desligar
  na hora, e ligar só a Depuração USB abriu a porta 5555. `ro.adb.secure` é 1, então o aviso de autorização
  ainda aparece.
- **O setupwraith não era dono de nenhuma rede** aqui (nunca se salvou um Wi-Fi), então o `disable.sh` não tinha
  nada a pular. Com o launcherx desligado, a tela Início resolvia para a `RecoveryActivity` do setupwraith até o
  setupwraith sair também.
- **Botões do controle sem o assistente**: com o launcherx desligado, Settings, Input, o botão do GloboPlay e o
  mic continuaram funcionando; Netflix, YouTube, Prime, TCL e Disney não faziam nada. O dono manteve a rampa de
  volume e não ativou nenhum assistente de teclas; assim, o volume mantido sobe em rampa normalmente.
- `wm size` mostra o mesmo override de fábrica de 1920x1080, densidade 320.

## Relatório de compatibilidade: TCL 65P8L-UK, Wi-Fi

Confirmado em 28 de outubro de 2026: TCL 65P8L-UK, device `G08`, product `G08_4K_GB`, Google TV 14
(SDK 34), firmware `UTT2.250416.001 AU02`. O launcher de referência foi instalado com sucesso e continuou como
Home depois de reiniciar, inclusive depois de uma última reinicialização com a depuração desativada. O dono
confirmou que a reprodução de streaming, o Google Cast, o AirPlay, o Miracast, o controle pelo celular da Google
TV, o Assistente, a TV ao vivo e o HDMI funcionavam.

O Wi-Fi salvo pertencia ao setupwraith; esquecer e conectar de novo pelas Configurações transferiu a
propriedade antes da passagem do launcher. O `InputKeyService` restaurou Netflix (4062), Prime Video (4099),
YouTube (190) e Settings (83), ao custo da repetição com o volume mantido pressionado; o dono aceitou essa
troca. O ADB de rede foi confirmado como fechado depois da última reinicialização. Este é um relatório de
compatibilidade de sessão única, não uma confirmação de que a lista de debloat completa acima foi aplicada ou
testada por vários dias.

## Relatório de compatibilidade: TCL 55P8K, Ethernet

Confirmado em 29 de outubro de 2026: TCL 55P8K, device `G08`, modelo `Smart TV Pro`, MediaTek `tcl9618`,
Google TV 14 (SDK 34), firmware `UTT2.250416.001 AU02`, na porta Ethernet integrada. O launcher de referência
foi instalado com sucesso, assumiu a tela Início do `launcherx` depois que o `setupwraith` foi desativado e continuou
como Início depois de reiniciar e depois de uma última reinicialização com a depuração desativada. O dock de seis
colunas e a navegação com o D-pad foram verificados do dock até a grade de apps e até a barra superior.

Trinta pacotes continuaram desativados depois de reiniciar. Escolhas diferentes da primeira unidade:
`com.tcl.ttvs` e `com.tcl.channelplus` foram mantidos, para atualizações de firmware e a entrada de TV do TCL
Live; Chromecast e AirPlay foram mantidos; Assistente, Miracast/T-Cast, Game Bar, os apps de mídia USB, Play
Movies, Play Games, YouTube Music e Spotify foram desativados. O `dreamx` continuou ativo. O DNS privado do
AdGuard foi validado e o YouTube abriu com ele ativo.

O `dumpsys wifi` não mostrou nenhum dono de rede salva, e a Ethernet continuou de pé quando
`FORCE_SETUPWRAITH=1` desativou o setupwraith. O botão Input do controle de verdade continuou abrindo a lista de
fontes da TCL. Os botões de atalho Netflix, YouTube e Settings pararam de funcionar com o `launcherx`
desligado; o dono deixou o assistente de teclas desativado porque ele custa a repetição com o volume mantido
neste firmware, então manter o Volume pressionado ainda sobe em rampa normalmente. A porta 5555 do ADB de rede
foi confirmada como fechada antes e depois da última reinicialização. Este é um relatório de compatibilidade de
sessão única, não uma confirmação de que a lista completa acima foi aplicada sem mudanças ou testada por vários
dias.

## Quarta unidade: 65P89L, UE, Ethernet

TCL 65P89L, product `G08_4K_GB`, MediaTek `tcl9618` / `mt5896`, SoC MT9689, o mesmo `UTT2.250416.001 AU02`
(software `V8-T653T01-LF1V641`, tipo de cliente `TCL-EU-MT9653-S1`), cerca de 2.4 GB de RAM, em Ethernet.
Configurada em 27 de outubro de 2026 com esta lista como ponto de partida, depois o launcher com o
`build-and-install.sh`, e reiniciada três vezes: a tela Início, a Ethernet e a proteção de tela Relógio voltaram, o
botão Input abria o painel de fontes da TCL e o logcat não mostrava nenhuma `FATAL EXCEPTION`.

**Escolhas diferentes da unidade do Reino Unido:** Google Assistente mantido (`katniss` comentado). Sem
`HomeKeyService`.

Notas desta unidade:

- **setupwraith e Ethernet**: o `disable.sh` pulou o setupwraith com "could not check which app owns the saved
  Wi-Fi networks": o `dumpsys wifi` não imprimiu nenhum `cname=` neste build. `cmd wifi list-networks` disse
  "No networks" e a TV estava em `eth0`, então `FORCE_SETUPWRAITH=1` o desativou e o ADB continuou de pé.
- **O dreamx voltou depois de reiniciar**: duas vezes a TV foi reiniciada poucos segundos depois do
  `pm disable-user` em `com.google.android.apps.tv.dreamx`, e nas duas ele iniciou ativo (`enabled=0`) e rodou
  a partir do `BackdropBootReceiver`. Desativado de novo, esperados dois minutos, depois reiniciada: continuou
  desligado. A configuração ainda não tinha sido gravada no disco. Nada na TV o reativa.
- **O serviço de inicialização do logkit**: `GeorgedebugLogkitInputEvent`
  (`/system_ext/etc/init/hw/logkit.rc`, roda `/system_ext/bin/LogkitInputEvent` como root) roda em toda
  inicialização com o `com.tcl.logkit` desativado. Ele observa `/dev/input` esperando a sequência de teclas que
  abre `com.tcl.logkit/.MainActivity`. O `logkit.sh` não tem código de rede (ele copia para USB ou
  `/data/tcl_log`), `persist.sys.normallog`, `persist.sys.usblog` e `persist.sys.perfettolog` não estão
  definidos, e `ro.feature.user_logkit` é `false`.

## Relatório de compatibilidade: TCL 55C61K, Portugal, Wi-Fi

TCL 55C61K, modelo "Smart TV Pro", device `G08`, product `G08_4K_GB`, Google TV 14 (SDK 34), firmware
`UTT2.250416.001 AU02`, em Wi-Fi de 5 GHz. Configurada em 29 de outubro de 2026 em uma sessão: esta lista e a
da 65C6K como ponto de partida, aplicadas em cinco lotes com capturas de tela entre eles, depois o launcher com
o `build-and-install.sh`. Reiniciada duas vezes: todos os 38 pacotes continuaram desativados, nada se reativou
sozinho, e a tela Início e o Wi-Fi voltaram. O `tools/check.py` não informou nenhum desvio depois. Este é um relatório
de sessão única, não de vários dias de uso.

**Escolhas diferentes da unidade do Reino Unido:** todo app de streaming pré-instalado desligado (Netflix, Prime
Video, YouTube, YouTube Music e os apps de parceiros que vêm no aparelho), Assistente (`katniss`), Miracast e
T-Cast desligados; Chromecast, AirPlay, a game bar, o player de mídia e galeria USB, o T-Solo e o atualizador da
soundbar mantidos. `com.tcl.ttvs` desativado, como na unidade do Reino Unido, e `com.tcl.dashboard` deixado
ativo.

Notas desta unidade:

- **ADB de rede**: ligar só a Depuração USB abriu a porta 5555 no Wi-Fi, como na C6K.
- **O setupwraith era dono da rede Wi-Fi salva** (`cname=com.google.android.tungsten.setupwraith`). Esquecer a
  rede e conectar-se a ela de novo nas Configurações a passou para `com.android.tv.settings`; o setupwraith foi
  então desativado sem `FORCE_SETUPWRAITH` e a TV continuou no Wi-Fi.
- **Somente 32 bits**: `ro.product.cpu.abilist` é `armeabi-v7a,armeabi`, então apps instalados por sideload
  precisam do APK `armeabi-v7a` (ou universal); um build `arm64-v8a` não instala.
- **Botão Settings**: keycode 83 no scancode 561 aqui, lido do `InputReader` (linhas `TIDD:` no nível de log
  padrão). Com o launcherx desligado, ele não fazia nada dentro dos apps; o `HomeKeyService` com
  `settings_key_keycodes: [83]` e `settings_key_panel: true` o trouxe de volta. Os botões Netflix (4062) e
  YouTube (190) foram remapeados com `app_keys` para outros apps e funcionaram no controle de verdade.
- **`com.tcl.dashboard/.MainActivity`** iniciava (`topResumedActivity`), mas não mostrava nada na tela, e a
  janela dele bloqueia o `screencap`.
- `wm size` mostra o mesmo override de fábrica de 1920x1080, densidade 320.

## Relatório de compatibilidade: TCL 50C71K, Países Baixos, Ethernet

TCL 50C71K QD-Mini LED (2025), modelo "Smart TV Pro", device `G08`, MediaTek `tcl9618`, Google TV 14 (SDK 34),
firmware `UTT2.250416.001 AU02`, cerca de 2.4 GB de RAM, somente 32 bits (`armeabi-v7a,armeabi`), na porta
Ethernet integrada e sem Wi-Fi salvo. Configurada em 30 de outubro de 2026 em uma sessão: esta lista como ponto
de partida, aplicada em seis lotes com capturas de tela entre eles, depois o launcher com o
`build-and-install.sh` (compilado em Docker com o `tools/docker-build.sh`, depois
`SKIP_BUILD=1 HOME_KEY_SERVICE=1`). Reiniciada uma vez: todos os pacotes continuaram desativados, nada se
reativou sozinho, a tela Início voltou como a primeira activity retomada depois do `FallbackHome` e a Ethernet voltou.
Este é um relatório de sessão única, não de vários dias de uso.

**Escolhas diferentes da unidade do Reino Unido:** `com.tcl.ttvs` mantido, para atualizações de firmware.
Netflix, YouTube, Chromecast e Assistente (`katniss`) mantidos; Prime Video, AirPlay (os três pacotes) e o
atualizador da soundbar desativados. Também desativados nesta unidade, como faz a lista G08 dos EUA
(`examples/tcl-g08-us-google-tv`): `com.android.adservices.api`, `com.android.federatedcompute.services` e
`com.android.ondevicepersonalization.services`. Nem a lista desta pasta nem a da C755
(`examples/tcl-c755-google-tv`) os aplica, então adicione essas três linhas para o mesmo resultado.

O que foi verificado na TV: a tela Início e o painel de fontes do botão Input depois de cada lote, o menu Entradas
(HDMI 1-4 e TV ao vivo), a troca para HDMI 1 (`com.tcl.tv/.TVActivity` na frente), o D-pad do dock até a grade,
até a barra superior e contra as duas pontas dela, a configuração da proteção de tela Relógio, a validação do
DNS privado do AdGuard e a reprodução do YouTube com ele ligado.

Notas desta unidade:

- **setupwraith e Ethernet**: como na 65P89L, o `disable.sh` pulou o setupwraith porque o `dumpsys wifi` não
  imprimiu nenhum `cname=`. `cmd wifi list-networks` disse "No networks" e a TV estava em `eth0`, então
  `FORCE_SETUPWRAITH=1` o desativou e o ADB continuou de pé.
- **ADB de rede**: neste firmware, ligar só a Depuração USB abre a porta 5555 (a Depuração sem fio continuou
  desligada). Desligue a Depuração USB de novo quando terminar.
- **Botões do controle com o `HomeKeyService`**: as teclas Settings (83), Netflix (4062) e YouTube (190) do
  `config.json` funcionaram no controle de verdade, assim como Input e o mic. O assistente estava vinculado
  depois de reiniciar, sem recusa do `TclAppBoot`. O dono ajusta o volume no controle próprio de um sistema de
  som conectado por cabo óptico, então a troca do volume mantido não se aplicou.
- `wm size` mostra o mesmo override de fábrica de 1920x1080, densidade 320.

## Relatório de compatibilidade: TCL 55Q6C, Países Baixos, Wi-Fi

TCL 55Q6C QD-Mini LED (2025), product `G08_4K_GB`, Google TV 14, `UTT2.250416.001 AU02`, no Wi-Fi. Configurada
em 27 de outubro de 2026 a partir da [lista G08 dos EUA](../../../../examples/tcl-g08-us-google-tv/debloat.txt), 31 entradas em
quatro lotes, todas ainda desativadas depois de reiniciar, depois o setupwraith e o launcher. Mantidos: `ttvs`,
`interactive`, Chromecast, AirPlay, a game bar e os principais apps de streaming. Desligados por escolha:
Assistente, `com.tcl.eva`, Miracast, Alexa, MagiConnect, Disney+.

- **ADB** somente por Depuração sem fio (`tools/native-adb.md`); a porta muda depois de cada reinicialização.
- **O setupwraith era dono das quatro redes salvas.** Conectar-se de novo à atual nas Configurações passou as
  quatro para `com.android.tv.settings`, e a TV continuou no Wi-Fi depois que o setupwraith foi desativado.
- **Controle** (scancode 240, launcherx desligado): Settings 83, Netflix 4062 e YouTube 190 não fazem nada;
  Prime Video 4099 e o player de mídia 4057 são abertos pela própria TCL; TCL Channel 4020 e Disney+ 4141 tentam
  os apps deles (desativados). `app_keys` com `INPUT_KEY_SERVICE=1` traz de volta os três primeiros.
- **O `InputKeyService` sozinho custa a rampa de volume**: o volume mantido subia em rampa sem assistente, um
  passo por toque com ele, no controle de verdade.

## Relatório de compatibilidade: TCL 55Q6C, Índia, Wi-Fi

TCL 55Q6C QD-Mini LED, product `G08_4K_GB`, MediaTek `tcl9618`, Google TV 14 (SDK 34), `UTT2.250416.001 AU02`,
no Wi-Fi. Configurada em 2 de novembro de 2026 a partir desta lista em lotes, depois o setupwraith, o launcher e
o dreamx; todos continuavam desativados depois de reiniciar (o Play Movies foi desativado mais tarde, depois da
última reinicialização). Mantidos por escolha: Assistente (`katniss`), Netflix, YouTube Music, a game bar, o
player de mídia e galeria USB, Chromecast e AirPlay. Também desligados: o MX Player pré-instalado na Índia
(`com.mxtech.videoplayer.television`) e o Play Movies (`com.google.android.videos`). JioHotstar, SonyLIV, ZEE5 e
Apple TV também vêm pré-instalados aqui e foram mantidos.

- **O setupwraith era dono do Wi-Fi salvo** (`cname=...setupwraith`). Conectar-se a ele de novo nas
  Configurações o passou para `com.android.tv.settings`, e a TV continuou no Wi-Fi depois que o setupwraith foi
  desativado.
- O **TCL Channel** (`com.tcl.channelplus`) foi desativado e depois religado a pedido do dono. Ele não tem
  entrada no launcher, só uma entrada de TV (`com.tcl.channelplus/com.tcl.iptv.service.InputService`), então o
  bloco `com.tcl.tv` do launcher foi apontado para ela com `launch_actions` (`input:` esse id) e renomeado com
  `app_labels`. O primeiro toque depois de reativar recorreu ao sintonizador e abriu a tela de busca de canais
  do `com.tcl.tv` (fechada sem buscar): a entrada ainda não tinha canais. Depois que o player do próprio TCL
  Channel rodou uma vez (`am start -a android.intent.action.VIEW -d app://com.tcl.iptv/tune`), o mesmo bloco
  mudou para ela e tocou.
- **O bloco `com.tcl.tv` reabre a última fonte**, que aqui era o AirPlay
  (`com.mediatek.AirplayAPK/.AirPlayTvInputService`), então sem nenhuma mudança ele abre a tela do AirPlay.
- **Controle** (todas no scancode 240): o botão Custom é 4166, TCL Channel 4020, Web 4159 (sem navegador neste
  aparelho), Settings 83. Com `HOME_KEY_SERVICE=1`, `settings_key_keycodes` 83 com `settings_key_panel` e
  `app_keys` para 4062, 190, 4099, 4166, 4159 e `4020:input:` o id do TCL Channel acima, todos funcionaram no
  controle de verdade. O assistente estava vinculado de novo depois de reiniciar (`AUTO_START: allow` se
  manteve). O botão Subtitle é 175 (`KEYCODE_CAPTIONS`) e chega ao app que está tocando (o Netflix abre o menu
  de legendas), então não precisa de mapeamento. O dono aceitou a troca do volume mantido descrita acima; ela
  não foi medida nesta unidade.

Este é um relatório de compatibilidade de sessão única, não de vários dias com a lista.

## Relatório de compatibilidade: TCL 75C81K, Países Baixos, Ethernet

TCL 75C81K QD-Mini LED (2025), modelo "Smart TV Pro", device `G08`, product `G08_4K_GB`, MediaTek `tcl9618`,
Google TV 14 (SDK 34), firmware `UTT2.250416.001 AU02`, na porta Ethernet integrada e sem Wi-Fi salvo.
Configurada em 2 e 3 de novembro de 2026 a partir desta lista, 25 das 32 entradas em três lotes com capturas de
tela entre eles, depois o setupwraith, o launcher (compilado localmente com JDK 17 e SDK 34,
`HOME_KEY_SERVICE=1`) e o dreamx, depois que a proteção de tela foi trocada para
`com.gathin.tvhome/.ClockDream`. Mantidos por escolha: Assistente (`katniss`), Netflix (os dois pacotes),
Miracast, MagiConnect/T-Cast, a game bar e o T-Solo. O `ttvs` foi desativado por causa do ACR do Samba TV que
ele carrega; o dono aceita que atualizações de firmware exigem reativá-lo antes. Três reinicializações nos dois
dias: todos os pacotes continuaram desativados (26 no usuário 0, os 25 da lista mais o launcherx), a tela Início voltou
como `com.gathin.tvhome/.MainActivity` depois do `FallbackHome`, e a Ethernet e a porta 5555 voltaram em cerca
de 20 s.

- **setupwraith e Ethernet**: como na 50C71K, o `disable.sh` pulou o setupwraith porque o `dumpsys wifi` não
  imprimiu nenhum `cname=`. `cmd wifi list-networks` disse "No networks" e a TV estava em `eth0`, então
  `FORCE_SETUPWRAITH=1` o desativou e o ADB continuou de pé.
- **ADB de rede**: ligar só a Depuração USB abriu a porta 5555, com a Depuração sem fio desligada.
- **Usuários ocultos**: este firmware tem dois usuários Android extras, 10 (`configured_user`) e 11
  (`new_user`), nos quais a fábrica deixou pacotes do sistema como `com.android.tv.settings` desativados.
  `pm list packages -d` sem `--user 0` lista esses também e parece um estrago;
  `pm list packages -d --user 0` mostra só o que a lista desativou.
- **Botões do controle com o `HomeKeyService`**: `settings_key_keycodes` 83 e `app_keys` 4062 (Netflix), 190
  (YouTube) e 4099 (Prime Video) no `config.json`, instalado com `HOME_KEY_SERVICE=1` e a linha de
  `AUTO_START` mais `appops write-settings` da seção Instalar. O assistente estava vinculado de novo depois de
  reiniciar, sem recusa do `TclAppBoot`, e o dono confirmou os quatro botões no controle de verdade. O volume
  mantido move um passo por toque com o assistente vinculado, como descrito acima; o dono manteve os botões.
- **Blocos da grade**: MagiConnect e TCL HOME (`com.tcl.dashboard`) foram ocultados com `hidden_apps` em vez de
  desativados, então o T-Cast continua funcionando.

Este é um relatório de compatibilidade de duas sessões, não de vários dias com a lista.

## Relatório de compatibilidade: TCL 85C81K, Países Baixos, Wi-Fi

TCL 85C81K QD-Mini LED (2025), modelo "Smart TV Pro", device `G08`, product `G08_4K_GB`, MediaTek `tcl9618` /
`mt5896`, Google TV 14 (SDK 34), firmware `UTT2.250416.001 AU02` (software `V8-T653T01-LF1V641`, tipo de
cliente `TCL-EU-MT9653-S1`, como na 65P89L), cerca de 2.4 GB de RAM, somente 32 bits (`armeabi-v7a,armeabi`),
no Wi-Fi. Configurada em 7 de novembro de 2026 em uma sessão a partir desta lista como o relatório da 75C81K
acima a aplicou: 22 das 32 entradas, mais `com.android.adservices.api`,
`com.android.federatedcompute.services` e `com.android.ondevicepersonalization.services` como na 50C71K, em
três lotes com capturas de tela e o painel de fontes do botão Input verificado entre eles. Depois o
setupwraith, o launcher (compilado em Docker com o `tools/docker-build.sh`, instalado com
`SKIP_BUILD=1 HOME_KEY_SERVICE=1`) e o dreamx, depois que a proteção de tela foi trocada para
`com.gathin.tvhome/.ClockDream`. Reiniciada uma vez com ADB: todos os pacotes continuaram desativados (26 no
usuário 0, os 25 que o dono aplicou mais o launcherx), a tela Início voltou como `com.gathin.tvhome/.MainActivity`, e
o Wi-Fi e a porta 5555 voltaram em cerca de 35 s. Seguiu-se uma última reinicialização com as Opções do
desenvolvedor desligadas.

**Escolhas diferentes da unidade do Reino Unido:** `com.tcl.ttvs` mantido, para atualizações de firmware, como
na C6K, 55P8K e 50C71K. Também mantidos: Assistente (`katniss`), Netflix (os dois pacotes), Prime Video,
YouTube, Chromecast, AirPlay, Miracast, MagiConnect/T-Cast, a game bar, o player de mídia e galeria USB, o
T-Solo e o atualizador da soundbar.

- **O setupwraith era dono da rede Wi-Fi salva** (`cname=com.google.android.tungsten.setupwraith`). Esquecer a
  rede e conectar-se a ela de novo nas Configurações a passou para `com.android.tv.settings`; o setupwraith foi
  então desativado sem `FORCE_SETUPWRAITH` e a TV continuou no Wi-Fi.
- **ADB de rede**: ligar só a Depuração USB abriu a porta 5555 no Wi-Fi. No final, depois que o dono desligou a
  Depuração USB e reiniciou, o `tools/adb-closed.py` ainda encontrou a 5555 aberta; com a chave principal das
  Opções do desenvolvedor desligada e mais uma reinicialização, ele informou a porta fechada. Não se determinou
  se o primeiro desligamento não tinha pegado ou se a chave principal é necessária neste build.
- **Controle** (`BT_RC933B_B1`): `HOME_KEY_SERVICE=1` com `settings_key_keycodes` 83 e `app_keys` 4062
  (Netflix), 190 (YouTube) e 4099 (Prime Video) no tema, e a linha de `AUTO_START` mais
  `appops write-settings` da seção Instalar. O dono confirmou Settings, Netflix, YouTube, Prime Video, Input, o
  mic, Home, Voltar e o volume no controle de verdade, e os quatro botões de atalho de novo depois da última
  reinicialização com a depuração desligada. O volume mantido move um passo por toque com o assistente
  vinculado; o dono manteve os botões.
- **Um force-stop aqui apaga a configuração do assistente, não só o vínculo**: depois de `am force-stop
  com.gathin.tvhome`, `settings get secure enabled_accessibility_services` respondeu `null`, então o assistente
  também não voltaria na inicialização seguinte. Gravar `com.gathin.tvhome/.HomeKeyService` de volta em
  `enabled_accessibility_services`, com `accessibility_enabled` 1, vinculou-o de novo na hora.
- **Painel de entradas**: o painel de fontes da TCL (`com.tcl.suspension`) continuou abrindo depois de cada
  lote. Os atalhos TCL Channel e User Guide dele ainda aparecem no painel com `com.tcl.channelplus` e
  `com.tcl.ocean.instructions` desativados.
- **Usuários ocultos** 10 e 11, como na 75C81K: `com.android.tv.settings` aparece desativado neles de fábrica,
  então `pm list packages -d` sem `--user 0` o lista.
- `wm size` mostra o mesmo override de fábrica de 1920x1080, densidade 320.
- **Medido** com o `tools/bench.py` (`--keys 36 --series 3`), launcherx antes e o launcher de referência depois,
  com um tema de fotos em `wallpaper_moods` e `app_glow` e `ambient_glow` desligados: movimento de foco p50 de
  876 para 450 ms e p95 de 1264 para 462 ms, quadros com engasgo de 1.55% para 0%, PSS do launcher de 109 para
  24 MB e a CPU ociosa dele de 3.2% para 0%. Resposta do primeiro quadro p50 de 83 para 89 ms, e a
  inicialização a frio do launcher de 448 para 634 ms, com esse tema decodificando antes uma imagem de
  1920x1080 em cores reais.

Este é um relatório de compatibilidade de sessão única, não de vários dias com a lista.

## Relatório de compatibilidade: TCL 50C805, Wi-Fi

Verificado em 4 de novembro de 2026: modelo comercial TCL 50C805, modelo informado `Smart TV Pro`, device
`G08`, product `G08_4K_GB`, Google TV 14 (SDK 34), build `tcl9618-user 14 UTT2.250416.001 AU02 release-keys`.
As verificações iniciais de compatibilidade cobriram uma sessão e uma reinicialização. O dono relatou depois um
par de dias de uso normal com a configuração pessoal posterior e sem outros problemas; isso não confirma que a
lista completa acima foi aplicada. O relatório mais antigo da 50C805X1 na
[pasta Android 12 da UE](../tcl-g08-eu-android12/README.md) descreve um firmware diferente (`AS34`).

O launcher de referência foi instalado pelo instalador protegido, assumiu a tela Início da Google TV e voltou como
Home depois de reiniciar. A navegação com o D-pad pelo dock, pela grade de apps e pela barra superior foi
verificada. O dono confirmou os botões Início, Input/Source, microfone/Google Assistente e Settings do controle de
verdade, os atalhos de Netflix e YouTube e a reprodução de streaming. Input/Source continuou abrindo o painel de
fontes da TCL; o launcher também exibia as entradas HDMI. Isso não comprova a recepção do sintonizador nem a
reprodução por todas as portas HDMI.

**Escolhas conservadoras de pacotes:** a sessão desativou `com.tcl.logkit`, `com.tcl.messagebox`,
`com.tcl.usercenter`, `com.tcl.tv.tclhome_passive`, `com.tcl.esticker`, `com.tcl.exhibit`,
`com.tcl.waterfall.overseas`, `com.google.android.feedback` e `com.android.tv.feedbackconsent`.
A passagem protegida da tela Início também desativou `com.google.android.tungsten.setupwraith` e
`com.google.android.apps.tv.launcherx`. A propriedade do Wi-Fi salvo foi verificada antes de desativar o
setupwraith, e a conexão continuou disponível. Essas escolhas continuaram desativadas depois de reiniciar.
O Prime Video já estava desativado antes da sessão e não é uma remoção recém-testada.

O `com.tcl.ttvs` continuou ativo para preservar os serviços da TCL e o caminho de atualização de firmware que
ele hospeda. Assistente, Play Services, os serviços de TV/entrada, serviços do controle, teclado, pacotes de
transmissão/espelhamento e atualizador de periféricos continuaram ativos; mantê-los não é um teste abrangente de
transmissão ou de atualizações de firmware. O Google Ambient (`dreamx`) também continuou instalado e ativo. O
DNS não mudou. Nenhum pacote foi desinstalado.

Comportamento do controle nesta unidade:

- Com o launcher da Google TV desativado, Settings/engrenagem, Netflix, YouTube e Person/Profile pararam de
  fazer as ações originais. O `HomeKeyService` restaurou os atalhos pedidos usando o keycode 83 de Settings,
  Netflix 4062 e YouTube 190. Person/Profile envia 288 e foi reaproveitado como um atalho de app configurável;
  o painel de perfis da Google TV não foi mantido.
- `AUTO_START` foi permitido e persistido com `appops write-settings`; o `HomeKeyService` foi ativado e estava
  vinculado depois de reiniciar. O dono testou os botões físicos depois da reinicialização.
- Volume Up/Down mantido pressionado deixou de subir em rampa com o assistente ativado; cada toque movia um
  passo. O dono aceitou essa troca para manter os botões remapeados. Isso concorda com os outros relatórios AU02
  acima; não é uma afirmação de que a repetição de volume foi corrigida.

O YouTube para Android TV 5.30.340 depois abriu em uma tela cinza lisa, inclusive quando aberto diretamente.
Parar e reabrir apenas o YouTube restaurou o seletor de perfis que ele já tinha e a tela inicial conectada, sem
limpar dados do app, mudar pacotes ou mudar o DNS. O dono confirmou depois o funcionamento normal. A causa não
foi determinada; isso não é evidência de estabilidade do YouTube a longo prazo.

Extensões pessoais posteriores do launcher/proteção de tela estão fora deste relatório do launcher de
referência; o retorno do dono cobre essa configuração personalizada, não vários dias rodando um launcher de
referência sem modificações.

## Relatório de compatibilidade: TCL 55C7K, Ethernet

TCL 55C7K QD-Mini LED, modelo "Smart TV Pro", device `G08`, product `G08_4K_GB`, MediaTek `tcl9618` / `mt5896`,
Google TV 14 (SDK 34), firmware `UTT2.250416.001 AU02` com o software TCL mais novo `V8-T653T01-LF1V643` (tipo
de cliente `TCL-EU-MT9653-S1`, patch de segurança de 5 de dezembro de 2025), somente 32 bits
(`armeabi-v7a,armeabi`), na porta Ethernet integrada com o Wi-Fi desligado. Configurada em 28 de novembro de
2026 em uma sessão a partir do Windows com as versões PowerShell: 23 das 32 entradas desta lista em três lotes
com capturas de tela e o painel de fontes do botão Input verificado entre eles, mais
`com.android.adservices.api`, `com.android.federatedcompute.services` e
`com.android.ondevicepersonalization.services` como na 50C71K, e os apps pré-instalados iQIYI
(`com.iqiyi.i18n.tv`) e Google TV / Play Movies (`com.google.android.videos`), que o dono não usa. Depois o
setupwraith, o launcher (compilado localmente com JDK 21, instalado com `-HomeKeyService -RestoreKeyServices`)
e o dreamx, depois que a proteção de tela foi trocada para `com.gathin.tvhome/.ClockDream`.

**Escolhas diferentes da unidade do Reino Unido:** `com.tcl.ttvs` mantido, para atualizações de firmware. Também
mantidos: Assistente (`katniss`), YouTube, YouTube Music, Prime Video, Chromecast, AirPlay, Miracast,
MagiConnect/T-Cast, a game bar, o player de mídia e galeria USB, o T-Solo e o atualizador da soundbar. Netflix
(os dois pacotes) desativado.

- **Duas reinicializações**: depois dos três lotes, todos os pacotes continuaram desativados; depois da passagem
  do launcher, todos os pacotes dos cinco lotes mais o launcherx continuavam desativados, a tela Início voltou como
  `com.gathin.tvhome/.MainActivity`, o `HomeKeyService` estava vinculado de novo, a proteção de tela Relógio
  continuava definida e a TV estava de volta na Ethernet.
- **O setupwraith era dono das redes Wi-Fi salvas** (`cname=com.google.android.tungsten.setupwraith`). O
  aparelho é cabeado e o Wi-Fi dele estava desligado, então o dono concordou em perdê-las e ele foi desativado
  com `FORCE_SETUPWRAITH=1`; a Ethernet e o ADB continuaram de pé.
- **Sem Samba TV nesta unidade**: `pm list features` não tem `com.tcl.software.sambatv_acr`, `tv.samba.ssm.ui`
  não está instalado e nenhum `SambaVideoService` roda. O `ttvs` ainda roda `BIService`, `TrackDataService`,
  `UsagestService` e `IdentifierService` da própria TCL ao lado do T-Cast e do atualizador.
- **Controle** `BT_RC833A_B5`: todo botão de app envia o scancode 240 e aparece como `KEY_UNKNOWN` no
  `getevent`; o keycode está só no `logcat`
  (`TclKeyLayoutMap: mapKey ... usageCode=... ~ Result keyCode=...`), não no `Vendor_0417_Product_0304.kl` do
  controle. Netflix é 4062 (usage `0x0c0051`), Disney+ 4141 (`0x0c004d`), TCL Channel 4020 (`0x0c0053`) e o
  botão azul de tira de filme 4057 (`0x0c0058`, o player de mídia USB da TCL). Com `HOME_KEY_SERVICE` e
  `settings_key_keycodes` 83, `app_keys` `190:` SmartTube, `4099:` Prime Video,
  `4020:com.tcl.ui_mediaCenter` e `4057:input:com.tcl.tvinput/.TvPassThroughService/HW15` funcionaram todos no
  controle de verdade. `HW15` é o HDMI 1 aqui (`dumpsys tv_input` o lista com `hdmi_port=1`). O Disney+
  continuou abrindo o Disney+ sozinho com o launcherx desligado.
- **Entradas**: o painel de fontes da TCL (`com.tcl.suspension`) continuou abrindo depois de cada lote; os
  atalhos TCL Channel e User Guide dele ainda aparecem com `com.tcl.channelplus` e
  `com.tcl.ocean.instructions` desativados, como na 85C81K.
- **Protocolo Google TV Remote**: o serviço de controle pelo celular não foi tocado, e uma integração Android TV
  Remote do Home Assistant continuou enxergando o aparelho e informava `com.gathin.tvhome` como o app atual.
- `wm size` mostra o mesmo override de fábrica de 1920x1080, densidade 320.

O comportamento do volume mantido com o assistente vinculado não foi medido nesta unidade. Este é um relatório
de compatibilidade de sessão única, não de vários dias com a lista.
