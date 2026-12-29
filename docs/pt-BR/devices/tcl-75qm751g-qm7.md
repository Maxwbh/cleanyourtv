> Tradução para o português do Brasil de [docs/devices/tcl-75qm751g-qm7.md](../../devices/tcl-75qm751g-qm7.md). Em caso de divergência, prevalece a página em inglês.

# TCL 75QM751G (QM7, 2024): a lista da QM6K na mesma placa G08

Relato de um dono ([#453](https://github.com/Gathin23/cleanyourtv/issues/453)), aplicado e conferido no mesmo dia e
**não** usado por vários dias, então não é uma lista própria. Rode
[`examples/tcl-qm6k-google-tv/debloat.txt`](../../../examples/tcl-qm6k-google-tv/debloat.txt) (mesma placa `G08`,
mesmo build `AU14`) e leia as diferenças e as duas armadilhas abaixo. Um segundo dono confirmou o sintoma do
receptor de transmissão (cast) em uma TCL BeyondTV2 no mesmo tópico. Uma segunda unidade, uma 55QM751G no mesmo
build, está [mais abaixo](#uma-segunda-unidade-55qm751g-mesmo-build): persistência após reinicialização, os keycodes do
controle, o microfone e a troca do volume com um assistente de teclas. Uma terceira, uma
[65QM7K (2025)](#uma-terceira-unidade-65qm7k-2025-mesmo-build), acrescenta quais botões ainda funcionam sem assistente. Uma
quarta, uma [65QM7K ainda no Android 12](#uma-quarta-unidade-65qm7k-no-android-12-stt2230203001), registra o que o
`com.tcl.ttvs` detém nela e um pacote da TCL que a desativação não interrompe.

## Identifique o firmware, não o nome de varejo

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `75QM751G` (QM7, 2024, EUA), informado pelo dono |
| `ro.product.model` | `Smart TV Pro` |
| `ro.product.device` | `G08` |
| `ro.product.manufacturer` | `TCL` |
| Android / SDK | `14` / `34` |
| `ro.build.display.id` | `tcl9618-user 14 UTT2.250416.001 AU14 release-keys` |
| `ro.adb.secure` | `1` |

`Smart TV Pro` é compartilhado entre várias linhas da TCL, então sozinho não decide nada. O que importa aqui é
`G08` + `AU14`: esse é o par no qual a lista da QM6K já foi aplicada (o #23 relatou a mesma placa no AU14), e é
por isso que essa lista é o ponto de partida neste aparelho.

## Conexão

O ADB de rede respondeu por Ethernet sem a etapa de pareamento da Depuração sem fio. `ro.adb.secure=1` ainda
significa que o aviso RSA na TV precisa ser aceito. Não foi testado se uma configuração apenas sem fio em outra
unidade deste modelo precisa de pareamento.

## O que a lista da QM6K precisou neste aparelho

Todos os pacotes da lista da QM6K foram desativados, com uma operação sem efeito: o `com.tcl.repairguide` **não
está instalado** neste pré-carregamento (`Unknown package`), então a entrada do manual eletrônico está ausente, e
não desativada. O dono também descomentou estas linhas opcionais da lista:

| Pacote | O que vai junto |
|---|---|
| `com.netflix.ninja`, `com.netflix.tokenmanager` | Netflix (as duas linhas andam juntas) |
| `com.google.android.katniss` | Voz do Google Assistant |
| `com.google.android.tv.remote.service` | Controle pelo app de celular do Google TV; na lista da C755, ele também carrega o microfone do controle |
| `com.tcl.airplay2`, `com.mediatek.AirplayAPK`, `com.mediatek.airplaydaemon` | AirPlay (três linhas juntas) |

O receptor de Cast (`com.google.android.apps.mediashell`) foi mantido, e mesmo assim a transmissão quebrou; veja
abaixo.

## O setupwraith é pulado enquanto for dono do Wi-Fi salvo, com Ethernet ou não

A primeira execução de `launcher/build-and-install.sh` foi revertida como projetado: o Início foi para
`com.google.android.tungsten.setupwraith/.RecoveryActivity`. O `tools/disable.sh` então pulou o setupwraith porque
a rede Wi-Fi salva durante a configuração pertencia a ele. A TV estava na Ethernet e isso não mudou nada: a
proteção pergunta quem é o dono da rede salva, não qual interface está ativa. Só depois de esquecer essa rede nas
Configurações a segunda execução desativou o setupwraith e fez do `com.gathin.tvhome` o Início.

Então, em um aparelho assim, decida antes da instalação, não depois da reversão:

- confira primeiro o dono da rede salva:
  `tools/tv.py "dumpsys wifi" | grep -o 'cname=[^ ]*'`;
- esqueça a rede e conecte-se de novo a ela na TV (assim ela passa a pertencer a `android.uid.system`), que foi o
  que este dono fez, e o que mantém o Wi-Fi funcionando depois;
- como alternativa, `FORCE_SETUPWRAITH=1` pula a proteção, o que é aceitável em um aparelho que fica na Ethernet e
  não perde nada quando essa rede salva é apagada.

## Configurações do launcher que funcionaram

`INPUT_KEY_SERVICE=1`, `live_tv_package` `com.tcl.tv` (o reprodutor; o `com.tcl.tvinput` não tem activity de
launcher) e `settings_key_keycodes` `83` para o botão de engrenagem. Isso coincide com as outras listas G08, e o
dono relata a TV ao vivo, as entradas e o launcher (tela inicial) funcionando com elas; as teclas individuais do
controle não foram enumeradas além disso.

## Transmissão: o receptor pode estar rodando e ainda assim invisível

Depois da lista, celulares e um PC não conseguiam ver a TV. O `com.google.android.apps.mediashell` estava rodando
e escutando em 8008/8009, então "o processo está ativo" não prova nada. Também não era a falha de credenciais do
setupwraith: reativar brevemente o setupwraith não ajudou, e o log não tinha linhas `No private key` nem
`CastInfoProvider`. O receptor tinha parado de responder ao mDNS: as conexões dele estavam em `CLOSE_WAIT` na
8009 com dados não lidos. `am force-stop com.google.android.apps.mediashell` o reiniciou, a TV voltou a se
anunciar em segundos, e a transmissão a partir de um PC funcionou, sem reiniciar.

Verifique a descoberta, não o processo:

```sh
tools/tv.py "logcat -d -s cast_shell | grep -E 'Done announcing|responses sent'"
tools/tv.py "dumpsys activity service com.google.android.apps.mediashell | grep WargService"
```

Um receptor que está se anunciando registra `MdnsAppFilter: Done announcing.`,
`responses sent in 60 seconds: N` e `Gcm.Register.Success=2`, com o `WargService` ativo. A falta de
`Done announcing` enquanto o processo está vivo é o travamento que este dono encontrou. O segundo dono não
reproduziu o travamento (a lista dele deixa a pilha de Cast intacta) e não transmitiu vídeo, então a evidência dos
logs cobre a descoberta, não a reprodução.

## Uma segunda unidade: 55QM751G, mesmo build

Uma 55QM751G informou o mesmo `ro.product.device` `G08`, `ro.product.model` `Smart TV Pro` e
`tcl9618-user 14 UTT2.250416.001 AU14 release-keys`, SDK 34, `ro.adb.secure=1`. Também conferida no mesmo dia e
não usada por vários dias, por um dono em uma sessão.

**Conexão.** O ADB de rede respondeu na 5555 por Wi-Fi sem etapa de pareamento. A Depuração sem fio também estava
ligada (`adb_wifi_enabled=1`), em uma porta própria. O `wm size` mostrava uma substituição de 1920x1080 no painel
de 3840x2160, sem substituição de densidade; foi deixada como estava e o launcher se ajustou normalmente.

**A lista.** A lista da QM6K foi aplicada em três lotes, com uma captura de tela do Início depois de cada um, e o
`com.tcl.repairguide` novamente não estava instalado. Mantidos por escolha do dono: Netflix, Chromecast
(`com.google.android.apps.mediashell`), Assistant (`com.google.android.katniss`), o controle pelo celular
(`com.google.android.tv.remote.service`), AirPlay, YouTube Music, o reprodutor de mídia USB
(`com.tcl.ui_mediaCenter`) e o modo ambiente (`com.google.android.apps.tv.dreamx`). Do bloco opcional, foram
desativados `com.tcl.gamebar`, `com.tcl.UpdatePeripheral` e `com.google.android.marvin.talkback`. O Prime Video
vem pré-instalado como `com.amazon.amazonvideo.livingroom`, que a lista não nomeia. Com o launcherx, 25 pacotes
foram desativados; depois de um `sync`, uma espera de 15 segundos e uma reinicialização, `pm list packages -d`
mostrava os mesmos 25, e a TV iniciou direto no novo Início (o `wm_set_resumed_activity` mostrou `FallbackHome`,
depois `com.gathin.tvhome`), não na TV ao vivo.

**setupwraith sem perder o Wi-Fi.** O setupwraith era dono de uma rede salva, mas não daquela em que a TV estava:
o `dumpsys wifi` mostrava `cname=com.google.android.tungsten.setupwraith` para uma rede salva durante a
configuração e que não era mais usada, e `cname=android.uid.system:1000` para a conectada. O dono não a encontrou
nas Configurações, então ela foi removida pelo shell: `cmd wifi list-networks` para obter o id e depois
`cmd wifi forget-network <id>`. Depois disso, o `dumpsys wifi` mostrava apenas `android.uid.system`, o
`tools/disable.sh` desativou o setupwraith sem `FORCE_SETUPWRAITH=1`, o Wi-Fi continuou conectado, e o
`launcher/build-and-install.sh` fez do `com.gathin.tvhome` o Início na primeira execução.

**As teclas do controle.** O controle Bluetooth se identifica como `BT_RC923_M2` (layout de teclas
`Vendor_0417_Product_0304.kl`). Os botões de aplicativos e de engrenagem são `KEY_UNKNOWN` (scancode 240) no
`getevent -lt`, sem entrada nesse layout; o firmware lhes dá keycodes próprios, que o `logcat` imprime como
`InputReader: TIDD: keyCode=...` com o uso HID ao lado:

| Botão | Uso HID | Keycode |
|---|---|---|
| Netflix | `0x000c0051` | 4062 |
| Prime Video | `0x000c005f` | 4099 |
| YouTube | `0x000c0057` | 190 (`KEYCODE_BUTTON_3`) |
| Engrenagem | `0x000c0055` | 83 (`KEYCODE_NOTIFICATION`) |

Com o launcherx desativado e sem assistente de teclas, os botões Netflix, Prime Video e YouTube não faziam nada,
e o Input ainda funcionava. A engrenagem envia 83 ao SystemUI, que registra `TvNotificationPanel: Not launching
notification handler activity: Could not resolve activityInfo for intent
android.app.action.TOGGLE_NOTIFICATION_HANDLER_PANEL`. Sem assistente, o próprio Início atende
`settings_key_keycodes` 83 e os `app_keys` com keycodes de 1000 em diante; assim, com `83` e
`4062:com.netflix.ninja`, `4099:com.amazon.amazonvideo.livingroom` no `config.xml`, os botões de engrenagem,
Netflix e Prime Video funcionavam a partir do Início. O YouTube (190) precisa do assistente. Com
`INPUT_KEY_SERVICE=1`, os três botões de aplicativos funcionaram, e o volume mantido pressionado subia um passo
por toque, como na 75Q7CXB em [a nota sobre a repetição de teclas](tcl-55p71b-g09-key-repeat.md); limpar
`enabled_accessibility_services` trouxe a rampa de volta. O dono ficou com a rampa e sem assistente.

**O microfone.** Com o launcherx desativado, o microfone não fazia nada: cada toque registrava
`AtvRemote.AppOpsDisclosureService: com.google.android.katniss doesn't have access to the on-remote
mic`, o caso descrito em [TROUBLESHOOTING](../TROUBLESHOOTING.md). Ligar o acesso ao microfone em
Configurações > Privacidade o trouxe de volta, e o Assistant respondeu a uma pergunta falada. A recusa
"not available in this profile" vista no build AU02 não apareceu neste.

**DNS privado e Prime Video.** Com o DNS privado definido como `dns.adguard-dns.com` (`private_dns_mode`
`hostname`), outro aplicativo de streaming reproduzia, mas o Prime Video (`com.amazon.amazonvideo.livingroom`) não.
Com o `private_dns_mode` de volta a `opportunistic`, ele reproduziu. Qual domínio a lista do AdGuard bloqueia não
foi investigado. Este build não tem a entrada DNS privado em Configurações > Rede e internet, então desligá-lo de
novo exige ADB: `settings put global private_dns_mode opportunistic`.

**Fechando o ADB.** Desligar a Depuração sem fio fechou a porta dela (`tools/adb-closed.py` recusada). O dono então
revogou as autorizações, desligou a Depuração USB e reiniciou a TV, e a 5555 ainda respondia: a Depuração USB
estava ligada de novo nas Opções do desenvolvedor. Desligada uma segunda vez, ela continuou desligada após uma
reinicialização, e o `tools/adb-closed.py` informou a 5555 fechada. Não se distinguiu se o primeiro desligamento
não pegou ou se a reinicialização a religou.

## Uma terceira unidade: 65QM7K (2025), mesmo build

Uma 65QM7K, vendida como modelo de 2025 nos EUA, informou o mesmo `ro.product.device` `G08`, `ro.product.model`
`Smart TV Pro` e `tcl9618-user 14 UTT2.250416.001 AU14 release-keys`, SDK 34, `ro.adb.secure=1`, com o produto
`G08_4K_US`. O `ro.odm.tcl.model.year` mostra `2024` nela, então o ano de varejo também não serve de guia. Um
dono, limpa em 4 de novembro de 2026 e conferida novamente no dia seguinte, ou seja, dois dias de uso, não uma
semana.

**Conexão.** O ADB de rede respondeu na 5555 por Wi-Fi sem etapa de pareamento, com a Depuração sem fio desligada
(`adb_wifi_enabled=0`). O `wm size` mostrava a mesma substituição de 1920x1080 no painel de 3840x2160, deixada
como estava.

**A lista.** A lista da QM6K foi aplicada a partir do Windows com `tools/disable.ps1` em quatro lotes, com uma
captura de tela do Início depois de cada um. Não instalados neste pré-carregamento: `com.tcl.repairguide`,
`com.tcl.smartalexa` e `com.google.android.youtube.tvmusic`. Instalados, mas fora da lista da QM6K, e mantidos:
`com.tcl.hearaid` (as configurações da TCL para alto-falante sem fio e campo sonoro) e `com.tvos` (um pacote de
recursos do framework). Mantidos por escolha do dono: Chromecast (`com.google.android.apps.mediashell`), AirPlay
(`com.tcl.airplay2` e os dois pacotes da MediaTek), Assistant (`com.google.android.katniss`) e o reprodutor de
mídia USB (`com.tcl.ui_mediaCenter`). Do bloco opcional, foram desativados
`com.google.android.tv.remote.service`, `com.tcl.gamebar`, `com.tcl.UpdatePeripheral` e
`com.google.android.marvin.talkback`. Com o setupwraith, o modo ambiente (`com.google.android.apps.tv.dreamx`,
depois que a proteção de tela de relógio do launcher foi definida) e o launcherx, 26 pacotes foram desativados.
Depois de um `sync`, uma espera de 15 segundos e uma reinicialização, `pm list packages -d` era o mesmo, e de novo
um dia depois. A TV iniciou no novo Início (`FallbackHome`, depois `com.gathin.tvhome`), e depois de desligar e
ligar com o controle também voltou ao Início.

**setupwraith.** Como na 55QM751G, ele era dono de uma rede salva que a TV não estava usando.
`cmd wifi forget-network <id>` a removeu, o `tools/disable.ps1` então desativou o setupwraith sem
`FORCE_SETUPWRAITH=1` enquanto o launcherx ainda era o Início, o Wi-Fi continuou conectado, e o novo launcher
passou a ser o Início na primeira execução de `launcher/build-and-install.ps1`.

**As teclas do controle.**

| Configuração | Engrenagem (83) | YouTube (190) | Prime Video (4099) | Volume mantido |
|---|---|---|---|---|
| Os dois assistentes, `app_keys` para os três | funciona em todo lugar | funciona em todo lugar | funciona em todo lugar | um passo por toque |
| Os dois assistentes, `"consume_volume_keys": true` | funciona em todo lugar | funciona em todo lugar | funciona em todo lugar | um passo por toque |
| Sem assistente, `settings_key_keycodes` `[83]` e `app_keys` `4099:com.amazon.amazonvideo.livingroom` | só a partir do Início | nada | só a partir do Início | em rampa |

O `consume_volume_keys` não trouxe a rampa de volta neste build do Android 14, como no aparelho G08 com Android 12
em [a nota sobre a repetição de teclas](tcl-55p71b-g09-key-repeat.md), ao contrário do G09. O dono ficou com a
rampa, sem assistente vinculado. O botão Disney+ do controle abria o Disney+ de qualquer tela com o launcherx
desativado e sem assistente, então o próprio firmware atende esse botão. O keycode dele não foi lido. O Input
continuou funcionando em todas as configurações.

**O microfone.** Com o `com.google.android.tv.remote.service` e o launcherx desativados, o dono apertou o botão de
microfone do controle e o Assistant respondeu. Não foi verificado se o acesso ao microfone em Configurações >
Privacidade já tinha sido ligado.

**Fechando o ADB.** Depois que a depuração de rede e a Depuração USB foram desligadas, as autorizações revogadas e
a TV reiniciada, o `tools/adb-closed.py` informou a 5555 fechada.

## Uma quarta unidade: 65QM7K no Android 12 (STT2.230203.001)

Uma 65QM7K, vendida nos EUA como QM765QM7K, informou `ro.product.model` `Smart TV Pro` e
`STT2.230203.001 release-keys` no Android 12, ou seja, não tinha recebido o build `AU14` do Android 14 que a
terceira unidade roda. Lida de novo em 1º de dezembro de 2026, é a mesma placa `G08` e o mesmo produto
`G08_4K_US` da terceira unidade, com `TCL/G08_4K_US/G08:12/STT2.230203.001/AS101:user/release-keys`,
`ro.board.platform` `merak`, `ro.boot.hardware` `mt5896` (MediaTek), SDK 31 e `ro.adb.secure=1`, e o
`ro.odm.tcl.model.year` também mostra `2024` aqui. Ela ainda estava nesse build na época, com o `com.tcl.ttvs`
desativado desde março. Um dono, lida em 26 de março de 2026 por ADB de rede na 5555 e limpa no mesmo dia com
chamadas simples de `pm disable-user --user 0` em vez de `tools/disable.sh`.

**A lista.** Doze pacotes da TCL: `com.tcl.ttvs`, `com.tcl.tv.tclhome_passive`, `com.tcl.useragreement`,
`com.tcl.logkit`, `com.tcl.channelplus`, `com.tcl.tv.plus`, `com.tcl.exhibit`, `com.tcl.smartlink.core`,
`com.tcl.esticker`, `com.tcl.hotelmenu`, `com.tcl.ocean.instructions` e `com.tcl.initsetup`.
O `com.tcl.ttvs` foi desligado por escolha do dono. Ele é o atualizador de firmware neste build também, então as
atualizações da TCL param até que ele seja reativado, e uma lista compartilhada o mantém comentado. Depois de uma
reinicialização no mesmo dia, `pm list packages -d` estava inalterado e nenhum processo `com.tcl.ttvs` rodava,
enquanto AirPlay (`com.tcl.airplay2`), a barra de jogo (`com.tcl.gamebar`), `com.tcl.tv` e `com.tcl.tvinput`
estavam.

**O `com.tcl.ttvs` volta depois de um force-stop.** Ele roda como `android.uid.system` e declara
`tcl.permission.SambaVideoService` e um receiver `com.ttvs.datatrack.fetchdata`. Concedidas neste build:
`ACCESS_SURFACE_FLINGER`, `PACKAGE_USAGE_STATS`, `READ_LOGS`, `ACCESS_FINE_LOCATION`, `BLUETOOTH_SCAN` e
`com.google.android.gms.permission.AD_ID`. Ele solicita `FAKE_PACKAGE_SIGNATURE`, que não foi concedida.
O `com.tcl.tv` e o `com.android.tv.settings` mantêm vínculos com o `.bi.core.BIService` dele (registros de conexão
`CR WACT` em `dumpsys activity services`). Depois de `am force-stop`, ele não estava rodando 15 segundos depois,
mas estava de volta com um novo PID na verificação seguinte, 76 segundos após a parada. O `pm disable-user` se
manteve depois da reinicialização.

**Um socket de saída.** Na primeira leitura, `/proc/net/tcp6` mostrava um socket estabelecido do UID 1000 para um
endereço do Google Cloud na porta 6178, uma porta não padrão. O UID 1000 é compartilhado por todos os pacotes
`android.uid.system`, então isso não diz qual deles o abriu. Depois da reinicialização, com os doze desativados,
nenhum socket para essa porta estava aberto.

**O `com.tcl.onlinesupport` continua rodando quando desativado.** O agente de suporte on-line da TCL, outro pacote
`android.uid.system`, roda o `com.tcl.guard.commonware.BroadcastDispatchService`, que era iniciado a partir de
`BOOT_COMPLETED`. Depois de `pm disable-user --user 0` e uma reinicialização, ele aparecia em
`pm list packages -d` e estava rodando de novo com um novo PID. Neste build, adicioná-lo a uma lista não muda
nada.

## Limites do teste

- Um aparelho, um firmware, uma sessão, mesmo dia. Nada aqui foi usado por dias.
- Builds regionais, outros tamanhos de painel, pareamento da Depuração sem fio, Wi-Fi depois que o setupwraith é
  desativado, persistência dos pacotes desativados após reinicialização, os botões de aplicativos do controle e a
  reprodução pelo Netflix, Assistant ou AirPlay depois que esses pacotes foram desligados não foram testados.
- A transmissão foi verificada apenas a partir de um PC, para descoberta e um fluxo; a transmissão a partir de um
  celular e depois de uma reinicialização não foi conferida de novo.
- A 55QM751G também é um aparelho, um firmware, uma sessão. Ela cobre o que a primeira deixou em aberto sobre
  persistência após reinicialização, Wi-Fi depois que o setupwraith foi desativado e os botões de aplicativos,
  apenas para aquela unidade. Ela manteve Netflix, Assistant, AirPlay e Chromecast ativados, então não diz nada
  sobre desligá-los. A transmissão, o AirPlay e o travamento do receptor de Cast acima não foram verificados nela.
  O microfone foi testado antes da reinicialização, não depois. A reprodução foi verificada uma vez por caso: um
  aplicativo com o AdGuard DNS ligado, e o Prime Video com ele ligado (falhou) e desligado (reproduziu).
- A 65QM7K também é um aparelho e um firmware, com dois dias de uso. Ela manteve Chromecast, AirPlay e o
  Assistant ativados; a transmissão, o AirPlay e o travamento do receptor de Cast acima não foram verificados
  nela, e o DNS privado não foi configurado. A tabela de teclas foi pressionada no controle de verdade, uma vez
  por configuração.
- A 65QM7K no Android 12 é um aparelho e um firmware, lida e limpa em um único dia com chamadas simples de `pm`,
  não com as ferramentas deste repositório, então nem a lista da QM6K nem o launcher foram testados nela. A troca
  de HDMI, o controle, o AirPlay e o Início foram conferidos à mão depois de uma rodada de force-stop, não depois
  da reinicialização; a verificação após reinicialização é a listagem de pacotes e processos acima.
