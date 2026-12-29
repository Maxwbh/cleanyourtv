> Tradução para o português do Brasil de [examples/tcl-c755-google-tv/README.md](../../../../examples/tcl-c755-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL C755 (G08, Google TV 14), também vendido como C805

O C755 é vendido como C805 na Europa: a mesma placa G08 e família de firmware. As notas das unidades
australiana e dos Emirados Árabes Unidos estão no cabeçalho do `debloat.txt` desta pasta. Esta página é sobre
a terceira unidade, um 55C805 com lista própria, `examples/tcl-c755-google-tv/debloat-55c805.txt`. Um
[relato de compatibilidade do 50C805](../../../../examples/tcl-55c7k-uk/#compatibility-report-tcl-50c805-wi-fi), na AU02, está na
pasta do 55C7K.

## Terceira unidade: 55C805, Europa, Wi-Fi

Um TCL 55C805: modelo `Smart TV Pro`, dispositivo `G08`, produto `G08_4K_GB`, Google TV 14 (SDK 34), build
`UTT2.250416.001 AU04` (software `V8-T653T01-LF1V670`), firmware europeu. A lista dele foi aplicada em 13 de
novembro de 2026 e usada desde então, passando por reinicializações e espera, com o launcher (tela inicial) de
referência como Início (`launcher/build-and-install.sh` com o assistente de teclas).

Ela partiu da lista europeia em `examples/tcl-65c7k-google-tv/debloat-75t8c-eu.txt`, cuja seção DO NOT DISABLE
cita pacotes que quebraram algo naquele aparelho. Esta unidade testou seis deles, um de cada vez, na TV ao vivo,
com o log sendo observado, e conviveu com o resultado por três reinicializações:

| Pacote | Nesta unidade |
|---|---|
| `com.tcl.interactive` (TIAS) | **Ligado.** Desligado, o app de TV e o `vendor.tcl.tvinput.extend-service` registravam uma busca falha de `tcl_tias_tbrowser` cerca de 35 vezes por segundo, sem fim (cerca de 1-3% de um núcleo), como no 75T8C. O `debloat.txt` o desativa; a unidade AU02 dele viu apenas alguns segundos disso a cada vez que o player de TV iniciava. |
| `com.tcl.ttvs` | **Desligado, mas como comentário na lista**, pois ele guarda o atualizador de firmware da TV. Também a análise do TCL, estatísticas de uso, dados de rastreamento, identificadores do aparelho, T-Cast e o ACR da Samba TV (não rodando aqui). Sem erros de TIAS com ele desligado: o próprio app de TV inicia o `com.tcl.interactive`. Com ele desligado, Settings > System > About > System update não faz nada, inclusive para atualização por pendrive, e Settings > Apps (onde ele é "TCSCore") não tem Enable para ele, então ele é religado por ADB antes de uma atualização: `tools/tv.py 'pm enable com.tcl.ttvs'`. |
| `com.tcl.channelplus` | **Desligado.** TCL Channel, canais gratuitos pela internet como fonte na TV ao vivo. Essa fonte some; a antena, o guia e o HDMI não mudaram. |
| `com.tcl.waterfall.overseas` | **Desligado.** O navegador de filmes e séries do TCL. |
| `com.tcl.guard` | **Desligado.** O limpador e gerenciador de apps do TCL. A queixa do 75T8C, o Android tentando de novo o TGuardService dele, não apareceu: o `com.tcl.guard` deste build não tem esse serviço. |
| `com.tcl.dashboard` | **Desligado.** TCL Home: mensagens, promoções, conta e controles de casa inteligente. O botão TCL Home do controle agora não faz nada; o painel de fontes da tecla Input (`com.tcl.suspension`, mantido), a engrenagem, Início e Voltar continuam funcionando. O `debloat.txt` o mantém. |

Com o `com.tcl.ttvs` desligado, o controle de inicialização do TCL (`TclAppBoot` no `system_server`) se
recusava a iniciar apps sem a permissão de início automático dele: a proteção de tela Koi Pond (a proteção de
tela nunca aparecia) e os receptores de um complemento para fones Bluetooth e para a inicialização. Religar o
`com.tcl.guard`, com uma reinicialização, não mudou isso. A correção é a mesma que o
`launcher/build-and-install.sh` faz para o próprio launcher:

```sh
TV_HOST=<tv ip> tools/tv.py 'appops set <package> AUTO_START allow; appops write-settings'
TV_HOST=<tv ip> tools/tv.py 'logcat -d' | grep TclAppBootInfo     # which apps were refused, and why
```

O proprietário também mantém Chromecast, AirPlay, Miracast e a barra de jogos (`com.tcl.gamebar`, para um PS5:
com os seis acima como na tabela, o Game Master continuou ativando para o PS5 e a barra de jogos abriu sobre
ele), que o `debloat.txt` desativa por escolha do primeiro proprietário. O YouTube Music está desligado aqui
também: neste firmware ele só abria a aba Music do app YouTube. O Smart View da Samsung espelha por Miracast
(`com.tcl.miracast`): desligado para um teste, a TV sumiu do Smart View, e o "Cast my screen" do Google Home não
espelhou no lugar. Além do `debloat.txt`, esta lista desativa a telemetria da MediaTek
(`com.mediatek.backgrounddetection`), o instalador silencioso de apps parceiros do TCL
(`com.tcl.smartlink.core`), o segundo WebView da MediaTek (`com.mediatek.support.webview`; o WebView do Google
continua sendo o ativo), o "listen alone" do TCL (`com.tcl.t_solo`), o spooler de impressão e a sincronização
de agenda. O navegador do TCL também está desligado nesta unidade, mas deixado como comentário na lista: é o
único navegador da TV.

O que foi verificado nesta unidade:

- TV ao vivo pela antena, HDMI com um PS5 nomeado por HDMI-CEC e a troca entre eles; uma soundbar no eARC.
- Chromecast, AirPlay e Miracast: um Mac espelhado na TV por AirPlay e um celular Samsung pelo Smart View.
  O primeiro pareamento do AirPlay funcionou com o app AirPlay do TCL aberto na TV (com um código de 4
  dígitos); depois de pareado, ele espelhou direto do Início.
- Fones Bluetooth: a espera derruba a conexão deles, então ficam desconectados enquanto a TV está desligada.
- Wi-Fi: a rede de 2,4 GHz salva durante a primeira configuração pertencia ao setupwraith (`dumpsys wifi`),
  então foi esquecida antes de a lista entrar; a rede de 5 GHz que a TV usa era do sistema.

Controle remoto: um TCL RC902N comprado à parte, não o controle que veio com a TV (aquele tem botões numéricos
e não foi verificado). Sem o launcher da Google TV, os botões do RC902N enviam keycodes que o `app_keys`
consegue mapear com o assistente de teclas ligado: Configurações 83, TV 4001, YouTube 190, Netflix 4062, Prime
Video 4099, o botão de painel rápido abaixo do Início 4139, o botão de favorito 174 e TCL Home 4137. Com
`com.tcl.dashboard` desligado, TCL Home não faz nada a menos que seja mapeado; aqui ele abre a barra de jogos
do TCL (`4137:com.tcl.gamebar/.activity.MainActivity`), que aparece apenas sobre um jogo. Um
`input keyevent 4139` injetado vai para o tratamento de atalhos do próprio TCL, então teste esse com o controle
real. Com o assistente ligado, uma tecla de Volume mantida avança um passo, como na unidade AU02;
`volume_pauses_filter` devolve a rampa depois de um toque e então manter pressionado.

Um adaptador USB Ethernet (Realtek r8152, 1 Gbit/s) levou o ADB com a Depuração USB ligada. No fim, a
Depuração USB foi desligada e as autorizações revogadas, e o `tools/adb-closed.py` informou a porta 5555
fechada antes e depois de uma reinicialização.
