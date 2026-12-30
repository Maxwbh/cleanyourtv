> Tradução para o português do Brasil de [docs/TROUBLESHOOTING.md](../TROUBLESHOOTING.md). Em caso de divergência, prevalece a página em inglês.

# Solução de problemas

Coisas que já nos pegaram, ou pegaram quem contribui, para que não peguem você. Os comandos usam
`tools/tv.py`; veja no [README](../../README.pt-BR.md#fazendo-manualmente) como configurá-lo.

## Conexão

- **macOS: "No route to host" (`EHOSTUNREACH`)** embora a porta esteja aberta. O macOS recente impede um
  processo de acessar a sub-rede local por causa da privacidade de Rede Local, e o kernel informa isso com
  este erro, o mesmo que uma TV desligada dá. `tools/tv.py` **não** evita o problema: a
  permissão pertence ao app que executa o cliente (Terminal, iTerm2, VS Code), não ao binário `adb`
  nem ao `python`, então trocar de cliente ADB não faz diferença. Autorize esse app em Ajustes do
  Sistema > Privacidade e Segurança > Rede Local, depois feche-o e abra de novo; uma recusa permanece
  depois que acontece, e um pedido sem janela onde aparecer é recusado por você.
  Confirme antes de mudar qualquer coisa na rede, usando o **gateway padrão**: na prática ele
  continua respondendo enquanto todos os outros endereços da sub-rede dão este erro, então, se o roteador
  conecta e nada mais conecta, é a permissão e não a rede. ARP e mDNS continuam
  funcionando o tempo todo, e é isso que faz parecer isolamento de AP ou firewall do roteador: `arp -an`
  mostra o MAC da TV e `dns-sd -B _androidtvremote2._tcp` ainda a encontra pelo nome, enquanto nenhuma porta
  dela pode ser aberta. Visto no macOS 26 (Darwin 25.6) com um aparelho Hisense `hengshan`, Google TV 12,
  em que o `adb` original e o `tools/tv.py` falharam de forma idêntica.
  A verificação de fechamento é negada do mesmo jeito, e é ela que o procedimento aceita: `tools/adb-closed.py
  <tv ip>` responde `could not check <ip>:5555 ([Errno 65] No route to host). Is the TV on and on this
  network?` seguido da observação sobre a Rede Local, com saída 2, então uma máquina sem a permissão não pode
  confirmar nem negar que a porta está fechada. Conceda-a ao terminal, abra-o de novo e verifique outra vez: só
  vale um "closed" vindo de um terminal autorizado.
  Se `tools/tv.py` alcança a TV a partir desse terminal mas o `adb` original ainda responde `No route to host
  (65)`, o terminal tem a permissão e o servidor que o `adb` deixa rodando não tem, então concedê-la
  de novo não adianta: [tools/native-adb.md](tools/native-adb.md#macos-um-adb-padrão-que-não-alcança-a-rede-local)
  traz um relay de loopback para esse caso ([#3336](https://github.com/Gathin23/cleanyourtv/issues/3336)).
- **Não há a opção "wireless debugging" (depuração sem fio)** em algumas TVs, entre elas as Xiaomi. A
  Depuração USB sozinha abre o ADB de rede na porta 5555.
- **A Depuração USB está esmaecida e também não há a entrada Depuração sem fio**, visto em um box de
  operadora ([Airtel Xstream, Android 11](https://github.com/Gathin23/cleanyourtv/issues/227)). Alguns
  firmwares de provedor removem as duas opções, e aí não se chega a nenhum shell: `tools/tv.py` falha,
  `adb connect <ip>:5555` esgota o tempo, e uma verificação de porta também. Esse tempo esgotado é o firmware,
  não o Wi-Fi, o roteador ou o cabo, então não refaça a rede por causa disso. Esmaecida, em vez de
  ausente, indica uma política de proprietário do dispositivo ou um bloqueio de provisionamento; a opção volta
  depois de uma atualização de firmware do provedor, ou não volta. Sem uma das duas opções, este repositório
  não tem com o que conversar.
- **Ligar a Depuração USB reinicia o box, e ele volta com a opção desligada**, então o item acima, "a
  Depuração USB sozinha abre a 5555", não tem de onde partir. Visto em um Xiaomi TV Box S 3ª geração
  (`MiTV-AFMU0`, `twilight`, Google TV 14) no build `UKG3.250107.001.V816.0.11.0.UZFAABX`, um build Android
  mais antigo que o `UKG3.250826.001` das [notas da pasta](examples/xiaomi-mitv-afmu0/README.md)
  ([#4863](https://github.com/Gathin23/cleanyourtv/issues/4863)). Toda vez que era ligada, o box reiniciava em
  segundos, depois do boot as Opções do desenvolvedor mostravam a Depuração USB desligada, e esse firmware
  também não tem a entrada Depuração sem fio, então nada mais abre a porta. Um build que não consegue manter a
  opção ligada não tem como entrar, e este repositório não contorna isso. Um segundo dono relatou o mesmo
  reinício em dezembro de 2026, em um box que também mostra `UKG3.250826.001.V816.0.11.0.UZFAABX`, com patch de
  segurança de 1º de junho de 2026; sete toques em Número da versão não fizeram nada ali, e, depois de abrir as
  Opções do desenvolvedor por um app da Play Store que abre atividades ocultas (como o próximo item descreve),
  ligar a Depuração USB reiniciou o box.
  Essa string de build, portanto, não é garantia: vale tentar a opção depois de uma atualização, e um box
  que ainda reinicia com ela não tem como entrar.
- **As Opções do desenvolvedor estão ocultas, ou o Número da versão pede senha**, visto em um box de provedor
  (FPT Play 650, Android TV 14): tocar sete vezes em Build abre um pedido de senha em vez de liberar o menu.
  Muitas vezes só o caminho de entrada está bloqueado, não a tela em si: o TvSettings ainda tem
  `com.android.tv.settings/.system.development.DevelopmentActivity`, e qualquer app pode abri-la pelo
  nome ou com a ação `android.settings.APPLICATION_DEVELOPMENT_SETTINGS`. Instale da Play Store um app que
  abra activities pelo nome (Activity Launcher), abra essa tela e ligue ali a
  Depuração USB. Quando nenhum app consegue abri-la também, veja o item do box de operadora acima.
- **Fire TV: a opção se chama "ADB debugging", não "USB debugging", e o menu do início rápido não
  leva até ela.** Em um stick ou box Fire TV, a página é Settings > My Fire TV > Developer options >
  **ADB debugging**, igual no Fire OS 6, 7 e 8. Onde essa entrada Developer options ainda não está no menu,
  Settings > My Fire TV > About e sete toques no botão de seleção sobre a primeira entrada a adicionam
  ([o cabeçalho do stick 4K de 2018](../../examples/amazon-fire-tv-stick-4k-2018/debloat.txt) para o Fire OS 6,
  [o de 2023](../../examples/amazon-fire-tv-stick-4k-2023/debloat.txt) para o 8). Uma *televisão* Fire TV mantém as
  mesmas opções em Settings > Device & Software > Developer options
  ([a nota da Insignia](devices/insignia-ns55f301na22-aftdct31.md)). A porta é 5555 e `ro.adb.secure=1`, então a
  TV mostra o pedido de autorização e não há código de pareamento para digitar. Um cabo de dados na porta USB do
  stick também transporta ADB, mas só para o `adb -d shell` original: todo script daqui fala TCP
  ([#2950](https://github.com/Gathin23/cleanyourtv/issues/2950)). Desligue de novo nesse mesmo menu, ou pelo
  shell com `settings put global adb_enabled 0`, que fecha a 5555
  ([o cabeçalho do Lite](../../examples/amazon-fire-tv-stick-lite-2020/debloat.txt)).
- **A opção `ADB debug` do próprio firmware e as Opções do desenvolvedor do Android existem ao mesmo tempo, e o
  pareamento do Android nunca se completa enquanto a opção do fabricante está ligada.** Em um
  [Magcubic HY300 PRO (não o Plus)](https://github.com/Gathin23/cleanyourtv/issues/4296), Android 14,
  build não informado, a opção do fabricante (Other settings > Developer mode) estava ligada e o código de
  pareamento da página Depuração sem fio do próprio Android nunca deixou o computador entrar. A ordem que
  funcionou: **desligue o ADB do fabricante**; abra o app Configurações original do Android com o Activity
  Launcher e ative ali as opções do desenvolvedor; ligue "USB debug" e "Wireless debug" - a primeira ativação de
  Wireless debug congela o projetor, então segure o botão liga/desliga até ele reiniciar, volte e ative a
  Depuração sem fio de novo; abra "Pair device with pairing code", pareie pelo computador com o endereço que a
  tela mostra, incluindo a porta, que não é a porta de conexão; depois `adb connect <tv ip>` sem porta, e
  `adb shell` responde. Esse aparelho então passou pela limpeza e instalou o launcher. Os dois comportamentos - o
  congelamento na primeira ativação e a opção que volta desligada a cada reinício - também ocorrem na unidade
  Plus da família, como registra o [cabeçalho do HY300 Pro+](../../examples/magcubic-hy300-pro-plus/debloat.txt). Desligue de
  novo a Depuração sem fio e a Depuração USB quando terminar.
- **A Depuração USB nunca abre a porta 5555** em alguns aparelhos Google TV (entre eles um Philips fabricado pela
  Skyworth). Pareie uma vez pela Depuração sem fio com o `adb` original (`adb pair <ip>:<port> <code>`,
  depois `adb connect`), execute `adb tcpip 5555`, e o `tools/tv.py` funciona dali em diante. Mantenha a 5555
  fechada se preferir não abri-la, já que o pareamento basta por si só: com `TV_ADB_BINARY` apontando para
  esse mesmo `adb` do platform-tools e `TV_HOST` apontando para a porta de conexão da Depuração sem fio, as
  ferramentas alcançam a TV pelo transporte pareado, nada escuta na 5555 e não há `adb tcpip` para executar
  de novo ([tools/native-adb.md](tools/native-adb.md)); leia essa porta outra vez quando a Depuração sem fio
  for desligada e ligada, pois ela muda. `dns-sd -B _adb-tls-pairing._tcp` (ou `adb mdns services`) mostra a
  porta de pareamento enquanto o código está na tela.
  O Android desliga a Depuração sem fio sempre que o Wi-Fi cai; ligue-a de novo e o `adb` reconecta
  sem um código novo. A porta 5555 aberta por `adb tcpip` normalmente dura só até o próximo reinício. Ao
  encerrar, desligue a Depuração sem fio separadamente: em um Chromecast com Google TV 4K (`sabrina`),
  desligar a Depuração USB deixou a porta da Depuração sem fio aceitando conexões, e
  `tools/adb-closed.py` verifica a 5555, a menos que receba essa porta. `adb mdns services` lista a porta
  como `_adb-tls-connect._tcp` enquanto está aberta: anote-a antes de desligar a Depuração sem fio, e
  execute `tools/adb-closed.py <tv ip> <port>` logo em seguida, antes de reiniciar. Depois do reinício, o número
  antigo aparece fechado de qualquer jeito, porque a Depuração sem fio usa uma porta nova a cada início.
- **Depois que `adb_enabled` foi desligado pelo shell, o menu diz que a Depuração USB está ligada e a porta 5555
  continua fechada.** Em um [projetor Aurzen BOOM Air (BOOMAIR, Android 11, `RTMA.250416.043`)](https://github.com/Gathin23/cleanyourtv/issues/2632),
  `settings put global adb_enabled 0` tinha fechado a porta como devia, e, quando o ADB foi necessário de novo,
  as Opções do desenvolvedor mostravam a Depuração USB como ligada, mesmo após um reinício, enquanto
  `tools/adb-closed.py <tv ip>` continuava respondendo que estava fechada. A porta só voltou depois que a
  Depuração USB foi desligada e ligada de novo nesse menu e o projetor foi reiniciado mais uma vez. Um menu que
  mostra ligado depois que a flag foi limpa pelo shell não é, portanto, prova de que a porta está aberta:
  verifique com `tools/adb-closed.py <tv ip>` antes e depois de alternar a opção, e confie no que a TV responde,
  não na tela. Faça isso primeiro; o item abaixo é para um aparelho cujo firmware não abre porta nenhuma.
- **A porta 5555 continua fechada e também não há a entrada Depuração sem fio**, então a receita de parear uma
  vez, acima, não tem com o que parear: um [Philips 58PUS8505/62 The One, Android TV 12,
  `STT2.230526.001`](https://github.com/Gathin23/cleanyourtv/issues/1489) informava Depuração USB ligada, nenhuma
  tela de Depuração sem fio, `adb connect <tv ip>:5555` recusado, e um cabo USB até o computador que também não
  conseguiu conexão. Restam dois caminhos, e o firmware precisa oferecer um deles. O primeiro é o
  item da varredura de portas, mais abaixo nesta seção: alguns firmwares rodam o `adbd` em uma porta própria,
  então faça a varredura e tente cada porta aberta com `TV_PORT=<port> tools/tv.py --probe`. O segundo é o cabo,
  quando `adb devices` lista o aparelho com a Depuração USB ligada: `adb tcpip 5555` com o `adb` original então
  abre a porta, o cabo sai, e o `tools/tv.py` alcança a TV pela rede. O cabo é só um meio de abrir a porta, nunca
  um meio de executar estas ferramentas: `tools/tv.py` conecta com `AdbDeviceTcp(HOST, PORT)` - `<tv ip>:5555`,
  ou `TV_PORT` para outra porta - e não tem transporte USB, então nenhum script daqui fala com uma TV por USB. Um
  aparelho que não é enumerado por USB nem roda o `adbd` em alguma porta TCP não tem como entrar, e este
  repositório não tenta contornar isso.
- **O `ping` responde, a porta 5555 recusa, e também não há a entrada Depuração sem fio para parear**,
  relatado em um [Panasonic GX655, Android 9,
  `PTT1.181130.001`](https://github.com/Gathin23/cleanyourtv/issues/2930) com a TV na Ethernet e o
  computador no Wi-Fi: os dois ficam na mesma LAN, e só uma rede de convidados ou uma VLAN separada os
  isola (o item da VLAN abaixo), então esta é uma TV que foi alcançada sem porta ADB, não uma falha de rede.
  As ferramentas dizem qual dos dois é o caso: uma recusa imprime `<tv ip>:5555 refused the connection: nothing
  listens for ADB there`, um aparelho que não pode ser alcançado imprime `could not reach`, e
  `tools/adb-closed.py <tv ip>` responde no código de saída - 0, a própria TV recusou; 1, a porta está
  aberta; 2, não foi possível saber.
- **A depuração está desligada, então a verificação de fechamento deveria dizer "closed", mas responde 2 repetidas
  vezes: o aparelho descarta pacotes para portas fechadas em vez de recusá-los.** Visto em um [Philips
  58PUS7304/12, TPM191E (`PH9M_EA_5599`), Android TV 12,
  `STT2.230526.001`](https://github.com/Gathin23/cleanyourtv/issues/3890) na Ethernet: Depuração USB
  desligada, autorizações revogadas, `adb_wifi_enabled` 0, e esse firmware também não tem entrada de Depuração
  de rede nem sem fio. `tools/adb-closed.py <tv ip>` respondeu `could not check <tv ip>:5555: it did
  not answer in 3 s` antes e depois de um reinício e a partir de um terminal comum, e as portas 1 e 5556
  esgotaram o tempo do mesmo jeito, enquanto a 1925 aceitou uma conexão no mesmo segundo - ou seja, a TV estava
  acordada e alcançável, e o silêncio era comportamento do próprio aparelho, não da rede, do roteador ou de uma
  VPN. `adb connect <tv ip>:5555` também deu `WSAETIMEDOUT` (10060), e a 5555 tinha aceitado na hora enquanto
  a depuração ainda estava ligada. Em uma placa assim, o passo de fechamento não consegue chegar a "closed" ao pé
  da letra da regra, e um tempo esgotado não diz nada em nenhum sentido, então leia como não comprovado, e não
  como ainda aberta: diga isso ao devolver a TV, em vez de informar a porta como confirmadamente fechada, deixe a
  depuração desligada e verifique mais uma vez depois do reinício. A única coisa que vale ler nesse estado é uma
  porta sabidamente aberta naquela placa respondendo enquanto a 5555 não responde - em um Philips, é a 1925
  (ou 1926), a API JointSpace que o `tools/philips-api.py` lê.
- **Um cabo até o computador não mostra nenhum dispositivo em `adb devices`**: as portas USB-A de uma TV
  normalmente são portas host, para um drive, um teclado ou um adaptador Ethernet, e o caminho do cabo no item
  acima precisa de uma que ofereça o modo de dispositivo ADB - a exceção, como nos boxes Xiaomi abaixo. Importa
  qual cabo: no GX655, o do primeiro dono não mostrou dispositivo, enquanto um segundo dono do mesmo modelo e
  versão do Android relatou em 2026-11-19 que um cabo **USB-A macho-macho** (A-para-A) até um PC Windows
  funcionou - a TV mostrou o pedido de autorização da Depuração USB assim que foi conectada, `adb devices`
  listou o aparelho, e `adb tcpip 5555` a partir dessa sessão foi o que permitiu executar os scripts
  ([aquela conversa](https://github.com/Gathin23/cleanyourtv/issues/2930#issuecomment-7016611639)). Um cabo
  A-para-A também foi o que abriu a porta em um Kodak 55CA0909, um aparelho diferente que informa o mesmo
  build `PTT1.181130.001` ([seu cabeçalho](../../examples/kodak-55ca0909/debloat.txt); ligado diretamente ao
  computador, já que um hub ali redefinia a configuração USB da TV). Então tente um antes de concluir
  que um firmware não oferece entrada (um cabo A-para-A une duas fontes de alimentação USB: ligue-o direto no
  computador, sem hub, e desconecte-o se nenhum pedido aparecer; a porta que `adb tcpip 5555` abre dura até a TV
  reiniciar, então reinicie-a quando terminar); a varredura de portas acima é a verificação seguinte, e sem nenhum
  dos dois caminhos não há nada para desativar nesse aparelho. Todo passo daqui passa pela porta ADB, então um
  aparelho não é alterado por essas verificações e nenhuma lista é aplicada até que `tools/tv.py --probe` responda.
- **Dispositivos USB param de funcionar enquanto a Depuração USB está ligada**, visto no Xiaomi Mi Box S e no
  Xiaomi TV Box S 3ª geração ([MiTV-AFMU0, Google TV 14](https://github.com/Gathin23/cleanyourtv/issues/737)):
  o firmware deles passa a porta USB para o modo de dispositivo ADB, o que corta a energia de uma caixa de som ou
  drive USB. Um **adaptador Ethernet USB fica nessa mesma porta**, então a rede vai junto e o box
  volta para o Wi-Fi sem avisar. `dumpsys usb | grep host_connected` imprime `false`;
  `dumpsys connectivity | grep -o 'Transports: [A-Z]*'` imprime `WIFI` em um aparelho que o dono diz estar no
  cabo. Um `eth0` sozinho preso em `NO-CARRIER` é o MAC sem conector da própria placa, não o adaptador - na
  TCL 65C735 o adaptador apareceu como `eth1`. Quanto tempo a porta sobrevive à depuração varia por firmware:
  os dois boxes Xiaomi a perdem assim que a depuração é ligada, enquanto a 65C735 manteve o adaptador até que um
  reinício com a depuração ainda ligada pôs a porta em modo gadget (`sys.usb.config=adb`, `Mstar-udc`), e
  ela nunca voltou ([cabeçalho dessa lista](../../examples/tcl-65c735/debloat.txt)). Em ambos os casos não há
  volta pelo shell em um aparelho sem Depuração sem fio, e desligar a Depuração USB
  também para o `adbd`, então planeje uma sessão só, em vez de duas: desligue a depuração no fim, reconecte o
  adaptador e confirme a Ethernet antes de devolver a TV. O launcher nunca precisa de depuração.
  Um Chromecast com Google TV 4K (`sabrina`, `UTTC.250917.004`) manteve o adaptador Ethernet USB com a
  Depuração USB ligada: `eth0` continuou listado, e a Ethernet conectou com a depuração ainda ligada. Ele imprimia
  `host_connected=false` com o adaptador presente como `eth0`, então ali `host_connected=false` não
  era prova de que o adaptador tinha sumido ([sua lista](../../examples/google-chromecast-gtv-4k/debloat.txt)).
  A porta também pode parar de enumerar qualquer coisa, não só perder a energia: em uma Xiaomi TV A Pro 55"
  2026 (`MiTV-MZTU1`, MediaTek MT5873, Android TV 14, `UKN1.240806.017.V816.0.26.6.8.3.UZTMBTV`), nenhum
  teclado, pen drive ou mouse apareceu enquanto a depuração estava ligada, `/dev/bus/usb` nunca ganhou um
  dispositivo e `/dev/block/sd*` continuou vazio. O `/vendor/etc/init/hw/init.common.usb.rc` dela carrega o
  controlador de função dupla `mtu3` como gadget (`mtu3_dev_en=1`) sempre que `persist.sys.usb.config=adb`, e como
  host (`mtu3_dev_en=0`) só em `none` - o log do kernel mostra `[Vbus] port0 ... [off]` - então, nessa placa,
  o ADB e uma porta USB host não podem estar ligados ao mesmo tempo. Definir a propriedade pelo shell é recusado
  (`avc: denied { set } for property=sys.usb.config ... tclass=property_service`), e reativar todos os
  pacotes que a lista daquele aparelho tinha desativado deixou a porta morta, então a causa é o firmware, não a
  lista ([#3368](https://github.com/Gathin23/cleanyourtv/issues/3368)).
- **A porta 5555 recusa a conexão embora a depuração de rede esteja ligada**, e nenhuma Depuração sem fio é
  anunciada, visto em um [projetor Wanbo T6R Max](devices/wanbo-t6r-max.md) (MediaTek MT5862, Android 9,
  `TVOS-04.16.031.01.12`): o firmware inicia o `adbd` em uma porta própria, 5877 ali (`service.adb.tcp.port`),
  e a TV nunca a mostra. Faça a varredura das portas TCP da TV (`nmap -p- <tv ip>`, ou um pequeno loop em Python
  com `socket.connect_ex`; evite o `nc` no macOS) e tente cada porta aberta com `TV_HOST=<tv ip> TV_PORT=<port>
  tools/tv.py --probe`: a do ADB responde, as outras esgotam o tempo. Um shell em sandbox pode fazer a própria
  sonda de descoberta por ping do `nmap` falhar de vez ("Network is down", SO_ERROR 50) antes de varrer qualquer
  coisa; `nmap -sT -Pn` (uma varredura TCP connect simples, sem ping, sem raw sockets) ou o loop em Python acima
  ainda funcionam ali. Todo script daqui respeita `TV_PORT`, e
  a verificação de fechamento é `tools/adb-closed.py <tv ip> <port>`. Nem toda porta que responde é ADB: um
  Philips mantém sua API JointSpace aberta na 1926, e na 1925 em aparelhos mais antigos, digam o que disserem as
  opções de depuração (`tools/philips-api.py` lê a API ali), então `tools/adb-closed.py <tv ip> 1925` informa
  essa porta como aberta, não como ADB de rede - a ferramenta diz qual porta verificou, e a 5555 é a que deve ser
  fechada.
- **A porta 5555 recusa conexões em um box KBS AndroidTV (`Hi3798MV310`) com a Depuração USB ligada.**
  No firmware `Hi3798MV310-eng 9 PPR1.180610.011 20261124 test-keys`, o ADB usava a **porta 7637** pelo Wi-Fi.
  `TV_HOST='<tv ip>' TV_PORT=7637 tools/tv.py --probe` confirmou a porta e informou Android 9
  (API 28), embora as Configurações mostrassem Android 15. Depois de desligar a depuração, execute
  `tools/adb-closed.py '<tv ip>' 7637` para verificar que essa porta está fechada.
- **Feche a porta 5555 quando terminar**: é texto puro, e um shell para qualquer um na LAN quando `ro.adb.secure=0`, ou quando não está definido em um build de depuração ou no Android 4.4 (`tools/disable.sh` avisa sobre os dois casos). Passos no FAQ do README.
- **A TV fica em uma VLAN separada ou rede de IoT** e o `tools/tv.py` esgota o tempo embora a depuração
  esteja ligada: o roteador impede o computador de alcançá-la. Adicione uma regra de firewall temporária do seu
  computador para a TV, só em tcp/5555, e remova-a quando fechar o ADB. Abrir o segmento
  inteiro, ou mover a TV de vez para a rede principal, desfaz o motivo de ela estar separada.
- **Nada na rede responde enquanto uma VPN está rodando no computador**, nem mesmo o roteador: o `ping`
  imprime `General failure` no Windows e a porta 5555 esgota o tempo, embora a TV esteja no mesmo Wi-Fi e
  `arp -a` a liste. Visto com o plano gratuito do Proton VPN no Windows 11, trabalhando em uma Sankey SMART_TV
  (CVTE, HiSilicon Hi3751V350, Android 12). O firewall do cliente VPN bloqueia a rede local; marcar o
  Wi-Fi como rede privada não muda isso. Ative a opção de rede local do cliente e
  reconecte: o Windscribe tem Allow LAN traffic (Preferences > Connection) no plano gratuito; o
  Allow LAN connections do Proton VPN é só para planos pagos. Ou desconecte a VPN durante a sessão. Desative a
  opção de novo depois, se você usa Wi-Fi público.
- **O `tools/tv.py` esgota o tempo depois que a TV aceitou a conexão** (`ADB did not finish the handshake`,
  `TcpTimeoutException: Reading from <tv ip>:5555 timed out`) e nenhum pedido "Allow USB debugging?" (Permitir
  depuração USB?) está esperando: outro cliente ADB pode estar ocupando a TV, já que o `adbd` de alguns firmwares
  atende um cliente por vez. Pare esse cliente durante a sessão e execute `tools/tv.py --probe` de novo. O
  servidor `adb` original é um deles: se `adb devices` lista a TV, execute `adb kill-server` antes. Uma
  [Xiaomi Mi TV 4A, Android 6.0.1](https://github.com/Gathin23/cleanyourtv/issues/1185) esgotava o tempo
  sempre que esse servidor mantinha uma conexão com a mesma porta. A integração Android Debug Bridge do Home
  Assistant é outro (a integração Android TV Remote dele não usa ADB): o dono de uma
  [TCL 55C61B, Google TV 12](https://github.com/Gathin23/cleanyourtv/issues/1526) precisou desativá-la
  primeiro no Home Assistant, porque ela estava ocupando a conexão ADB da TV.
- **O Windows PowerShell 5.1 adiciona uma marca de ordem de bytes (BOM)** ao texto passado por pipe a um programa,
  o que transformava o primeiro comando do lote em algo ilegível. O `tv.py` agora a remove, e os scripts `.ps1`
  passam UTF-8 limpo.
- **"Allow USB debugging?" volta a aparecer**, ou a TV responde `unauthorized` embora `adb devices` já
  funcione: o `tv.py` mantém uma chave própria em `tools/adbkey/` e oferece a `~/.android/adbkey` original
  ([#105](https://github.com/Gathin23/cleanyourtv/issues/105)) depois dela, então um aparelho que confia em
  qualquer uma das chaves conecta sem pedido. Cópias mais antigas só ofereciam a chave original enquanto
  `tools/adbkey` não existia, o que manteve uma TCL 55C61B em `unauthorized`
  ([#1526](https://github.com/Gathin23/cleanyourtv/issues/1526)),
  então atualize o checkout primeiro. Quando a TV não confia em nenhuma das chaves, o pedido é para a do próprio
  `tv.py`. Para fazê-la registrar a chave original, de modo que `adb` e `tv.py` compartilhem uma só aprovação,
  apague a pasta: `rm -rf tools/adbkey` (`Remove-Item -Recurse -Force tools\adbkey` no PowerShell,
  `rmdir /s /q tools\adbkey` no Prompt de Comando), depois `tools/tv.py --probe`
  (`tools\venv\Scripts\python.exe -I tools\tv.py --probe` no Windows) e aceite esse único pedido. Cada
  tentativa com uma chave não aceita põe mais um pedido na fila da TV, então dispense todos (Voltar) antes de
  testar com toques de tecla. No Windows, o Acesso a Pastas Controladas (Segurança do Windows, proteção contra
  ransomware) pode proteger um checkout em `Documents`: o `python.exe` então vê a chave de `tools/adbkey` mas não
  consegue abri-la, os avisos `could not restrict permissions` vêm primeiro e a pasta também não se deixa apagar.
  O `tv.py` usa só a `~/.android/adbkey` original quando não consegue abrir a própria chave, então crie a chave
  original uma vez
  (`tools\venv\Scripts\python.exe -I -c "import os; from adb_shell.auth.keygen import keygen; d = os.path.expanduser('~/.android'); os.makedirs(d, exist_ok=True); keygen(os.path.join(d, 'adbkey'))"`)
  e aceite o pedido dela, ou autorize o `python.exe` ali, ou mantenha o checkout fora de `Documents`.
- **O Git Bash reescreve caminhos** como `/data/local/tmp` para caminhos do Windows. Os scripts definem
  `MSYS_NO_PATHCONV=1` por você. Defina `JAVA_HOME` e `ANDROID_HOME` antes de compilar ali.
- **`pip install -r tools/requirements.txt` falha no Windows em ARM** com `Failed building wheel for
  cryptography` ([#2855](https://github.com/Gathin23/cleanyourtv/issues/2855)). O build ARM64 do Python
  informa `win_arm64`, o wheel `win_arm64` mais novo de `cryptography` no PyPI é o 46.0.3, e o arquivo pede
  `>=46.0.7`, então o pip recorre ao tarball de código-fonte, que precisa de Rust e OpenSSL. Nada disso envolve a
  TV, e a solução está no PC: crie `tools\venv` com o build x64 do Python
  de python.org. O Windows 11 em ARM o executa, e a 46.0.7 tem um wheel `win_amd64`. Se esse mínimo pode baixar é
  a pergunta da [#2855](https://github.com/Gathin23/cleanyourtv/issues/2855) para o mantenedor, não um passo
  de uma limpeza.

## Trabalhando na TV

- **Sony: as teclas 4K, terrestre, BS e CS do controle não mostram imagem ou voltam para a tela Início** (KJ-48A9S,
  Japão, Android 10, `BRAVIA_UR3_JP`). `tools/tv.py 'logcat -d -b crash'` mostra o app de TV da Sony,
  `com.sony.dtv.tvx`, morrendo com uma `NullPointerException` em `XmlBlock.nativeGetStyleAttribute`, sob
  `TvView.resetSurfaceView` e `TvView.tune`; quando ele morre, a TV volta para a Home. Não foi o debloat: a
  configuração global `debug_view_attributes` estava em `1` (a inspeção de atributos de view do Android, uma
  configuração de desenvolvedor; não se sabe o que a ligou ali). Verifique com
  `tools/tv.py 'settings get global debug_view_attributes'` e, se disser `1`, desfaça com
  `tools/tv.py 'settings delete global debug_view_attributes'`. As teclas voltaram a funcionar,
  também depois de reiniciar.
- **Comandos `pm` encadeados** (`pm disable a; pm disable b`) podem parar em silêncio depois do primeiro. Execute
  um por chamada de shell; `--batch` faz exatamente isso.
- **O YouTube Kids abre um aviso "YouTube Kids has moved" em vez de vídeos.** O app independente
  `com.google.android.youtube.tvkids` está mostrando seu aviso de migração; essa tela sozinha não é
  indício de falha do launcher ou do debloat. [As instruções do Google para TV](https://support.google.com/youtubekids/answer/9618031?hl=en)
  agora usam um perfil do YouTube Kids dentro do app comum do YouTube. Mantenha o YouTube ativado, saia do aviso
  com Home e abra o YouTube. Escolha o perfil da criança em "Who's Watching?" (Quem está assistindo?), ou abra a
  foto do perfil no menu da esquerda se o YouTube já estiver com a conta conectada. Se não existir perfil Kids,
  siga as instruções de configuração do Google; o dono deve configurar o perfil e o controle dos pais na TV.
  Se o dono quiser ocultar o atalho obsoleto da tela inicial, remova `com.google.android.youtube.tvkids`
  de `dock_apps` e adicione-o a `hidden_apps` em
  [config.xml](../../launcher/app/src/main/res/values/config.xml), depois recompile e reinstale com o
  instalador do launcher já existente. Um [tema](themes/README.md) ativo pode sobrepor essas mesmas chaves.
  Em um aparelho TCL Google TV 11, a tarefa em segundo plano com falha dele também travava o sistema a cada poucos
  minutos; veja
  [Uma tecla segurada continua depois de solta](#uma-tecla-segurada-continua-depois-de-solta-a-cada-poucos-minutos-com-um-assistente-de-teclas-vinculado-tcl).
  Isso oculta blocos da tela inicial sem desativar o pacote nem limpar os dados do app; não é uma restrição de
  controle dos pais. Desfaça removendo-o de `hidden_apps` e restaurando sua entrada no dock, depois recompilando
  (ou restaurando as chaves do tema). Visto na Xiaomi MiTV-AXSO0 (`dangal`, Android TV 9, `PI.6036`),
  com o pacote Kids ainda ativado.
- **A atualização de software da TCL diz "Local network or server abnormal" depois do debloat**, enquanto a
  rede funciona. O atualizador da TCL obtém o número do dispositivo da TV (dnum) de
  `com.tcl.xian.StartandroidService`, que as listas desativam por ser de envio de relatórios; sem ele, a
  verificação para com `dnum is null!` no logcat. Ative-o, reinicie uma vez (ele inicia no boot), execute
  Settings > About > Software Update > Network Update e depois desative-o
  de novo. Visto em uma TCL Smart TV Pro (`G03_4K_US`, Google TV 11, GTV93).
- **O relógio da faixa de canal da TV ao vivo fica em UTC depois do debloat**, enquanto os outros relógios da TV e
  o launcher mostram a hora certa. `com.mediatek.agent` faz mais do que enviar relatórios: seu
  `TimeActionReceiver` passa o fuso horário do Android para a pilha de TV nativa da MediaTek
  (`syncTimeZoneFromAndroidToLinux`), que mantém o próprio deslocamento e desenha a faixa, no boot, a cada minuto e
  quando a hora ou o fuso mudam. Essa pilha começa com deslocamento 0 a cada boot, então, com o pacote desativado,
  a faixa fica em UTC; quem relatou viu o agente defini-lo em 7200 cerca de 55 segundos depois do início do boot,
  13 segundos depois de a TV ao vivo abrir, e até então a faixa mostrava UTC. Ative-o de novo
  (`pm enable com.mediatek.agent`) e mude o fuso horário uma vez para disparar uma sincronização: isso corrigiu a
  faixa no relato, e resistiu a um reinício. Um aparelho em um fuso UTC+0 não mostra nada errado, então uma lista
  testada ali ainda pode desativá-lo: deixe
  `com.mediatek.agent` ativado se o relógio da faixa importa. Visto em uma Sony BRAVIA KD-49XD7005
  (`BRAVIA_ATV3_4K`, Android TV 9, `PTT1.190515.001.S54 672201`,
  [#5208](https://github.com/Gathin23/cleanyourtv/issues/5208)).
- **O painel do Google Home (luzes) sumiu das configurações rápidas** no Google TV. Ele fica em
  `com.google.android.apps.tv.dreamx`, o mesmo pacote da proteção de tela promocional, e o modo Apps only (Somente
  apps) também o oculta. Reative o dreamx e desligue o modo Apps only para trazê-lo de volta; a proteção de tela
  pode continuar no relógio do launcher. Visto em uma TCL Smart TV Pro (`G03_4K_US`, Google TV 11, GTV93).
- **O painel do Google Home abre e fecha na hora, embora o dreamx ainda esteja ativado**, depois que o launcher
  original é desligado: o dreamx (`com.google.android.apps.tv.dreamx`) carrega a conta do painel e a confiança do
  dispositivo pelo launcherx, então, com `com.google.android.apps.tv.launcherx` desativado, o logcat mostra
  `Failed to find provider info for
  com.google.android.apps.tv.launcherx.coreservices.account.AccountModeContentProvider`, depois
  `EligibilityManagerImpl: SmartHome: Error loading account`, e um `bindService` para o
  `TrustedNetworkStateService` do launcherx retornando false. Reativar o launcherx traz o painel de volta na hora,
  sem reiniciar. Poupar o pacote e desligar só a atividade Home do launcherx também é recusado (`Shell cannot change
  component state`, como no item sobre `pm disable <package>/<class>` abaixo), então é o pacote inteiro
  ou o painel: se a casa usa as luzes do Google Home, mantenha o launcherx ativado e entregue a tela Início ao novo
  launcher com `stock_home_redirect` (`themes/README.md`) em vez de desativá-lo. Visto em uma TCL Smart TV
  Pro (`G03_4K_US`, Google TV 11, GTV93,
  [#1653](https://github.com/Gathin23/cleanyourtv/issues/1653)).
- **Depois que o launcherx é ativado de novo, Apps não oferece Disable (Desativar) para ele, então a tela Início não pode
  ser devolvida sem ADB** (TCL Smart TV Pro, `G10_4K_GB`, Android 14, `UTT2.250416.001`). Settings > Apps > See all
  apps > Google TV mostra Enable enquanto o pacote está desativado, e, depois de ativado, a mesma tela só oferece
  Force stop e Uninstall updates: não há Disable para apertar, e Uninstall updates reverte o launcherx para
  a versão de fábrica, deixando-o instalado e ativado, então ele ainda ganha a tela Início pela prioridade. Nem
  `cmd role add-role-holder android.app.role.HOME com.gathin.tvhome` nem
  `cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity` mudam a tela Início enquanto o launcherx está
  ativado: o detentor da função é registrado no novo launcher e a tela Início ainda abre o launcherx, e
  `set-home-activity` responde `Success` e não muda nada, então o seletor de Home do sistema por trás dele se
  comporta igual. Só desativar o pacote resolve, o que, depois de ativá-lo de novo, precisa de ADB:
  `pm disable-user --user 0 com.google.android.apps.tv.launcherx`, depois
  `cmd package clear-package-preferred-activities`, porque o registro de atividade preferida ainda aponta para o
  launcherx e, sem isso, a tela Início cai no `FallbackHome`, uma tela vazia. Planeje isso antes de ativar o
  launcherx em um aparelho em que a pessoa não consegue reabrir o ADB por conta própria.
- **Desativar o launcherx no Android 14 deixa o aparelho em loop de boot em vez de entregar a tela Início** (TCL 55" 4K
  Google TV dos EUA, `G10_4K_US_NF`, Android 14 / SDK 34, `UTT2.250416.001 AU12`, 2026-12-01). Como na unidade
  `G10_4K_GB` acima, um launcherx ativado segura a tarefa Home e nada mais a move:
  `set-home-activity` respondeu `Success` e `cmd role get-role-holders android.app.role.HOME` apontou o
  novo launcher, enquanto `dumpsys activity activities` manteve o novo launcher em uma tarefa `type=standard` e o
  launcherx em `type=home` sob `rootTaskId=1`; `am force-stop com.google.android.apps.tv.launcherx`
  fez o sistema recriar o launcherx como a tarefa Home em segundos; e um build local com
  `android:priority="3"` no filtro HOME do launcher (o launcherx é 2) também foi ignorado. Neste
  build, `pm disable-user --user 0 com.google.android.apps.tv.launcherx` então pôs o aparelho em loop de boot
  (logotipo da TCL, logotipo do Google TV, tela preta, repetindo), e `logcat -b crash` mostrou
  `FATAL EXCEPTION IN SYSTEM PROCESS: android.display` e `IllegalArgumentException: positionChildAt:
  container=Task=2250 is not a child of container=Task=1 current parent=null` em `Task.positionChildAtBottom`
  a partir de `Task.moveTaskToBack`. Reativar o pacote pelo ADB o recuperou sem redefinição de fábrica; o
  aparelho perdia a conexão ADB a cada reinício nesse estado, então foi preciso repetir a ativação. Uma
  unidade `G10_4K_GB_NF_32BIT` em `UTT2.250416.001 AU02` (#4426) iniciou com o launcherx desligado, então confira o
  build antes de desativá-lo. Manter o launcherx ativado com `stock_home_redirect` apontado para ele, compilado com
  `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1`, funcionou aqui: a tela Início cai no novo launcher sem que a janela do
  launcherx chegue a ficar visível.
- **"Select albums" (Selecionar álbuns), do modo ambiente, fecha na hora ou diz "Unable to load content"**,
  enquanto a apresentação de slides continua tocando com o launcherx e o setupwraith desligados. Screen saver >
  configurações do Ambient mode (`am start -a dreamx.two.panel.SETTINGS -p com.google.android.apps.tv.dreamx`) >
  Google Photos Settings > Select albums inicia `PhotosSetupActivityV2`, que para com o mesmo
  `Failed to find provider info for
  com.google.android.apps.tv.launcherx.coreservices.account.AccountModeContentProvider` que o item do painel do
  Google Home acima cita: a lista de álbuns é do launcherx. O setupwraith também é necessário - com o
  launcherx ligado e o assistente de configuração desligado, a verificação de identidade passa, e então a
  `OnboardingActivity` do launcherx responde "Unable to load content. There was a problem loading your albums."
  Ligue os dois (`pm enable com.google.android.apps.tv.launcherx`,
  `pm enable com.google.android.tungsten.setupwraith`), force a parada do launcherx para que a introdução dele não
  apareça no lugar do seletor, troque os álbuns, depois volte à tela Início e deixe o `check.py --fix`
  desativar os dois de novo e pôr o novo launcher de volta na Home. A tela Início é
  do launcherx enquanto ele está ativado. Visto em uma Sony XR-77A80L (`BRAVIA_VH22`, Google TV 12,
  `STT2.230505.001.S136`,
  [#2854](https://github.com/Gathin23/cleanyourtv/issues/2854)).
- **A página do Google Fotos no modo ambiente diz "link your account to this TV", ou "No albums found in your
  Google Photos"**, com o launcherx e o setupwraith ligados. O seletor olha para a conta que a TV está usando:
  essa conta precisa estar no Google Home a que a TV pertence, e ele lista só os álbuns dessa conta.
  Em um aparelho com duas contas Google, o álbum estava na que não fazia parte da casa, e "Request invite
  to home" no app Google Home, que a mensagem sugere, só respondeu "Precondition check failed."
  Trocar a TV para a conta do dono da casa passou da mensagem, para uma lista de álbuns vazia. O que funcionou: no
  app Google Home, o dono da casa adiciona a conta do álbum como membro da casa, e essa conta aceita
  o convite; troque a TV para essa conta
  (`tools/tv.py 'am start -n com.google.android.apps.tv.launcherx/.profile.chooser.ProfileChooserActivity'`
  abre o seletor de contas); depois escolha o álbum em Settings > System > Ambient mode > Settings > Source >
  Google Photos.
  Depois de um reinício completo, a TV pede a conta de novo: escolha a mesma. Visto em uma TCL 55" Smart TV Pro
  (`G08_4K_US`, Google TV 14, `UTT2.250416.001 AU14`), com o novo launcher na tela Início por meio de
  `stock_home_redirect`.
- **Envios grandes travam** pelo cliente Python. Use `tools/b64push.py` para APKs.
- **`tools/tv.py reboot` nunca volta.** `reboot` é um comando de shell, e o adbd para antes de
  enviar o último `CLSE` do shell, então o cliente espera uma resposta que não pode chegar: dois minutos,
  depois um erro, em uma TCL 65C935 (`G05_4K_GB`, Google TV 11, AR2101,
  [#995](https://github.com/Gathin23/cleanyourtv/issues/995)). Uma cadeia que reinicia e depois verifica
  algo empaca aí. Use `tools/tv.py --reboot`: ele envia o reinício pelo serviço do próprio ADB
  e retorna assim que o pedido é aceito. A TV ainda está reiniciando nesse ponto, então espere que ela
  responda de novo (`tools/tv.py --probe`) antes do próximo comando.
- **O `logcat` se enche de `Failed to find provider info for
  com.google.android.tungsten.setupwraith` cerca de duas vezes por segundo depois que o assistente de configuração
  é desativado.** Em uma Sony XR-77A80L (`BRAVIA_VH22`, Google TV 12, `STT2.230505.001.S136 682241`),
  `com.sony.dtv.sonysystemservice` pede esse provider a cada 500 ms enquanto
  `com.google.android.tungsten.setupwraith` está desativado:
  começa cerca de três minutos depois do boot e acumulou 3.617 linhas na primeira meia hora, umas 7.000 por
  hora, todas desse único processo (`pidof com.sony.dtv.sonysystemservice` era o único que o chamava). O assistente
  desligado é a causa inteira, e nada está quebrado: `pm enable com.google.android.tungsten.setupwraith`
  parou aquilo no mesmo segundo e desativá-lo de novo fez recomeçar, nada muda na tela, e a CPU em
  repouso da TV inteira ainda caiu de 22,6% para 9% depois do debloat e da troca do launcher. Religar o
  assistente também não é a saída silenciosa, já que a `.RecoveryActivity` dele toma a tela Início do
  launcher: deixe-o desligado e deixe a linha se repetir. Visto nesse aparelho
  ([#2853](https://github.com/Gathin23/cleanyourtv/issues/2853)) e em um VH2, uma XR-55X90JK (`BRAVIA_VH2_SA`, Google TV 12,
  build `STT2.230505.001.S136 682241`) com setupwraith e launcherx desativados: ali a linha vinha a cada 500 ms de um único
  processo, sempre com `CountrySettingsModule: SetupProviderGateway getCountryCode() failed to query
  SetupProvider.`, e nada na tela estava errado. Ainda não há relato sobre se as unidades VH21 fazem o mesmo.
- **A TV continua lenta depois do debloat, o `system_server` mantém um núcleo ocupado, e o `logcat` repete
  `IpClient.eth0: ERROR IPv4 configuration failed: java.lang.IllegalStateException: Null LinkAddress given`.**
  A porta Ethernet não usada está definida com um endereço estático sem endereço nenhum: `tools/tv.py 'dumpsys ethernet'`
  mostra `eth0: IP assignment: STATIC` acima de uma `Static configuration` vazia. O Android inicia o `IpClient` em
  `eth0`, falha na hora e o inicia de novo, em rajadas com dezenas de milissegundos de intervalo, sem cabo
  conectado. Em uma Vu Premium FHD de 43 polegadas (`Smart_2K_ATV4`, `hamamatsucho`, Android TV 9,
  `PTM3.190725.242`) eram 166 erros por minuto, `system_server` em 121% e `netd` em 27% no `top` (de 400% para
  quatro núcleos), e 189% ocioso na tela inicial. Já estava assim antes de qualquer coisa ser desativada, e
  nenhuma lista de pacotes mexe nisso. A correção está no menu da própria TV, sem cabo: Settings > Network &
  Internet > Ethernet > IP settings > DHCP. Logo depois,
  `dumpsys ethernet` mostrou `IP assignment: DHCP`, o erro parou (0 no minuto seguinte) e o ocioso subiu para
  356-365% em três amostras. Ainda não verificado após um reinício. Não se sabe como a porta ficou estática nesse
  aparelho.
- **Todo `dumpsys` responde `Service dumps disabled due to hung system process.`**, e o `tools/disable.sh`
  pula todos os pacotes da lista e diz para reiniciar primeiro (cópias mais antigas do script diziam "the TV's dumpsys
  shows neither a requested nor a granted permission block" e citavam o Android 5.x). O watchdog do Android
  desliga os dumps de serviço depois de ver o `system_server` travar, e eles ficam desligados até o `system_server`
  reiniciar. `dumpsys activity` e `dumpsys connectivity` também não imprimem nada útil, então a verificação da tela Início
  não consegue ler o app em foco. Em uma Xiaomi Mi TV 4A (MiTV-MOOQ1, Android TV 11, `RTM4.220307.164.8277`) ligada
  havia quase oito dias, a carga média estava em torno de 62 e o `logcat` tinha linhas repetidas do watchdog vindas do
  `system_server`. Reinicie antes de mudar qualquer coisa (`tools/tv.py --reboot`); o `dumpsys` voltou a funcionar
  logo depois. Não passe por cima dos pacotes pulados com `TVINPUT_ALLOW=1`: a verificação não pôde ser executada, o
  que não é o mesmo que ter passado.
- **Um `logcat` sem a linha que você esperava não prova que nada aconteceu.** Em uma TCL 55C728
  (`G05_4K_GB`, Google TV 11), o buffer principal é de 1 MiB (`persist.logd.size.main`), e os próprios registros de
  HDMI, ARC e mídia da TV o enchem em bem menos de um minuto; perto do momento de ligar, ele guardava cerca de 30
  segundos. Um evento de despertar ou de boot lido um minuto depois já se foi. Aumente o buffer durante a
  sessão com `tools/tv.py 'logcat -G 16M'` (`logcat -g` mostra o tamanho; um reinício traz de volta o do
  firmware), ou deixe o `logcat` rodando desde antes do evento. Para som, `dumpsys audio` mantém um
  histórico de eventos de player que dura mais que o log.
- **Toda forma de desativar um pacote é recusada**, não só uma. Em um Fire TV Box 2015 (`sloane`,
  Fire OS 5 / Android 5.1), `pm disable-user --user 0` retorna `SecurityException`,
  `pm uninstall --user 0` retorna `DELETE_FAILED_INTERNAL_ERROR`, e `pm hide` informa sucesso
  enquanto `pm list packages -d` continua vazio ([#577](https://github.com/Gathin23/cleanyourtv/issues/577)).
  Leia `pm list packages -d` depois de cada tentativa em vez do código de saída - `pm hide` é o que
  mente. Quando os três recusam, esse firmware simplesmente não aceita uma lista de debloat: não há caminho
  pelo shell que contorne isso, as fileiras patrocinadas ficam na tela inicial, e o único trabalho útil que resta
  são as opções de privacidade da própria TV mais o bloqueio por DNS (Pi-hole com uma lista de anúncios de smart TV;
  o relato usou a lista `AmazonFireTV` do Perflyst). O Fire OS 6 é o caso oposto: `pm disable-user` funciona e cerca
  de dez pacotes da Amazon são protegidos, os quais
  [`examples/amazon-fire-tv-stick-4k-2018/debloat.txt`](../../examples/amazon-fire-tv-stick-4k-2018/debloat.txt)
  lista, com a mesma alternativa por DNS para os endpoints deles.
- **`pm disable-user` responde `Warning! This command is illegal!`**, e `pm list packages -d` continua
  vazio depois, então a lista inteira não mudou nada. Visto em todos os builds da SEI Robotics daqui: o
  [waipu.tv Stick](devices/waipu-tv-stick.md) (SEI700WP, Android 11), o
  [waipu.tv Box](devices/waipu-tv-box.md) (SEID00BWP, Android 14), o NetTV
  [SEI700NTV](devices/nettv-sei700ntv.md) (Android 14), o
  [Nokia Streaming Box 8000](examples/nokia-streaming-box-8000/README.md) (SEI600NK4, Android TV 14,
  `UKG3.240613.001`) e o [TiVo Stream 4K](examples/tivo-stream-4k/README.md) (SEI400TV, Android
  TV 12, `SC.1272`). Ali, `/system/bin/pm` é um repasse de duas linhas para `cmd package "$@"`, e a
  recusa está no `PackageManagerService` modificado pelo fabricante: `pm disable`, `pm disable-until-used`
  e `pm hide` também são recusados, e `pm uninstall --user 0` é recusado para os apps essenciais dele.
  Diferente do box Fire OS 5 acima, este firmware deixa um caminho. Por pacote,
  `pm suspend --user 0 <package>`, `cmd appops set <package> RUN_ANY_IN_BACKGROUND ignore` e
  `am force-stop <package>` funcionam todos, e resistem a um reinício (verificado no box Nokia, no TiVo
  e no waipu.tv Stick; ainda não no waipu.tv Box). Desfaça com `pm unsuspend --user 0 <package>`
  e `cmd appops reset --user 0 <package>`. É mais fraco que desativar - um pacote suspenso ainda
  recebe seus broadcasts de boot, então alguns voltam depois de cada boot e precisam de outro `am force-stop` -
  e o `tools/disable.sh` registra os pacotes e não desativa nenhum, por isso essas pastas trazem
  seus próprios loops de Aplicar e Desfazer em vez de reverter pelo `tools/restore.sh`.
- **`pm disable <package>/<class>` é recusado com `Shell cannot change component state`**, a
  `SecurityException` que você recebe ao tentar manter um pacote e desligar só a atividade Home ou o
  receptor de boot dele. As notas daqui a registram para a `.RecoveryActivity` do setupwraith (TCL G08, Chromecast com
  Google TV HD, Google TV Streamer), a `.home.HomeActivity` do launcherx (XGIMI MoGo 4), receptores de boot em um
  Fire TV Stick Lite (Fire OS 7) e em um Motorola MT4310 (Android TV 11), e o receptor de boot da TV ao vivo do
  ERGO DVB92YC, abaixo. Não é coisa daquele firmware: desde o Android 7.0, o `PackageManagerService` do AOSP deixa
  o shell mudar só um pacote inteiro, e só entre padrão, ativado e disabled-user (desde o 8.0,
  um APK somente de teste é a exceção). A mesma verificação recusa `pm disable` e `pm disable-until-used` em
  um pacote inteiro, que pedem outros estados, e qualquer mudança, `pm enable` incluído, em um pacote que
  já está `disabled` (`enabled=2` em `dumpsys package`, como o `tvrecommendations` em um Chromecast
  com Google TV 4K). Não há caminho pelo shell que contorne isso, então não tente de novo com outras flags: desative
  o pacote inteiro com `pm disable-user --user 0`, ou mantenha-o.
- **`pm disable-user` responde `Error: java.lang.IllegalArgumentException: Unknown package: <package>`**,
  à mão ou em uma linha de uma lista ([#1880](https://github.com/Gathin23/cleanyourtv/issues/1880), uma Konka
  B50U). Nada com esse nome está instalado para o usuário que o comando indica, então essa linha não mudou
  nada - e as linhas em volta dela ainda são executadas: `tools/disable.sh` passa a lista por pipe ao
  `tools/tv.py --batch`, que executa cada linha como uma chamada de shell própria e segue para a próxima seja qual
  for a resposta desta, então uma lista com três nomes desconhecidos ainda termina, e o código de
  saída do cliente não diz nada sobre eles. O que vale na linha é o nome que ela traz. Duas causas. A lista foi
  escrita em outro aparelho: toda lista daqui cita o modelo e o build do firmware no cabeçalho, os apps
  pré-instalados diferem entre builds regionais do mesmo modelo, e
  [`examples/tcl-c845x2-google-tv/debloat.txt`](../../examples/tcl-c845x2-google-tv/debloat.txt) chama seus
  dois erros `Unknown package` de inofensivos exatamente por esse motivo. Ou o nome nem é um pacote:
  um título da loja, um bloco da tela inicial, ou um nome adivinhado pela aparência do app, como
  `com.vendor.recommendations` era. `pm list packages` é a única lista de nomes a que a TV responde, e um
  fragmento do nome do app normalmente o encontra:
  ```sh
  tools/tv.py 'pm list packages | grep -i recommend'
  tools/tv.py 'pm list packages -u --user 0 <package>'    # -u: um removido antes ainda aparece
  ```
  Nada no primeiro comando significa que o app não está nesta TV, então comente a linha dele na lista
  em vez de tentar de novo - e confira o modelo e a versão do Android que `tools/tv.py --probe` imprime com
  o cabeçalho da lista que você está seguindo. Um nome que a TV lista é o caso que o item abaixo cobre:
  `tools/recovery.py` registra como `absent` um pacote listado que já não existia antes da primeira execução,
  e `restore.sh` e `check.py` dizem isso com as próprias palavras.
- **Um pacote removido com `pm uninstall --user 0`, à mão ou por outra ferramenta de debloat, continua ausente
  depois do `tools/restore.sh`.** A nota da [Toshiba 55Z500QF](devices/toshiba-55z500qf-cn.md) (firmware
  Hisense, Android 11, `RD2A.211001.002`) tem 23 pacotes pré-instalados que o dono removeu assim. O
  comando tira um pacote só do usuário 0, e um pré-instalado mantém o APK na partição do
  sistema. `pm list packages -u --user 0 <package>` ainda o mostra (`-u` inclui pacotes desinstalados)
  e o mesmo comando sem `-u` não; a linha `User 0:` de `dumpsys package <package>` diz
  `installed=false`. `tools/recovery.py` registra como `absent` um pacote listado que já não existe quando
  `tools/disable.sh` é executado pela primeira vez, então `restore.sh` imprime
  `leaving <package> alone (absent when the record was taken)`, e `tools/check.py` o lista em
  "not installed any more". Traga-o de volta com
  `tools/tv.py 'cmd package install-existing --user 0 <package>'` (o `cmd package` do AOSP o tem desde o
  Android 8.0; o aparelho com Android 6 em [#1185](https://github.com/Gathin23/cleanyourtv/issues/1185) não tinha
  esse comando; nenhuma TV daqui o executou ainda). Ele volta sem os dados, a menos que a desinstalação tenha usado
  `-k`, e desativado se uma lista que o cita passou pelo `disable.sh` desde que foi removido: essa
  execução lhe enviou `pm disable-user --user 0`, que o AOSP também aplica a um pacote removido do usuário 0 (a
  [lista da Shield](../../examples/nvidia-shield-tv-pro-2019/debloat.txt) registra o `disable.sh` informando
  "disabled-user" para pacotes assim), e install-existing o marca como instalado sem mudar esse
  estado. `pm list packages -d --user 0 <package>` o mostra se ele voltou desativado. Para mantê-lo, comente
  a linha dele na sua lista e depois execute `tools/tv.py 'pm enable --user 0 <package>'`: com a linha ainda
  lá, `check.py` informa que ele voltou a ficar ligado, e `--fix` ou a próxima execução do `disable.sh` o desativa
  de novo. Se você não o quer, mantenha a linha: a lista o desativa, ou o mantém desativado, o que as
  configurações da própria TV podem desfazer. `--fix` ou uma execução do `disable.sh` que o encontre ativado
  primeiro muda o registro dele de absent para enabled, então `restore.sh` também o liga de volta. Até lá, ou em um
  registro atualizado por uma versão mais antiga, ele continua absent, e `restore.sh` não mexe nele:
  `pm enable --user 0 <package>` é a forma de desfazer. Dois casos que isto não cobre. Um app sem cópia na partição
  do sistema que só o usuário 0 tinha é apagado junto com o APK: o comando responde
  `Package <package> doesn't exist`, e só
  reinstalar o APK o traz de volta (o `com.hisense.business.ad` da Toshiba). E uma linha `User 0:`
  com `installed=true hidden=true` indica que foi oculto, não desinstalado. install-existing não muda nada ali,
  embora imprima `Package <package> installed for user: 0`, e o shell não consegue reexibi-lo:
  `pm unhide` precisa de `MANAGE_USERS`, que o shell não tem desde o Android 7.0. Reexiba-o pelo app
  proprietário do dispositivo que o ocultou, ou deixe-o assim, como a
  [lista do Chromecast com Google TV 4K](../../examples/google-chromecast-gtv-4k/debloat.txt) faz com o
  `cast2class` (`hidden=true` e `enabled=2` ali).
- **Um segundo perfil do Google TV mantém os pacotes listados ativados para si.** As listas,
  `tools/disable.sh`, `tools/restore.sh` e `tools/check.py` agem no usuário 0, o perfil principal da TV. Um
  perfil adicionado no Google TV é um usuário próprio (tipo `com.android.tv.profile` em `dumpsys user`), com
  seu próprio estado de ativação para cada pacote, então a lista nunca chega a ele. Em um Chromecast com Google TV
  4K (`sabrina`, Google TV 14, `UTTC.250917.004`) com um perfil desses, seis pacotes que a lista tinha
  desativado para o usuário 0 ainda estavam ativados para esse perfil, o usuário 10: `com.google.android.videos`,
  `com.android.tv.feedbackconsent`, `com.google.android.adservices.api`,
  `com.google.android.ext.adservices.api`, `com.google.android.federatedcompute` e
  `com.google.android.ondevicepersonalization.services`. Eles só rodam enquanto esse perfil está em uso; ele
  não tinha sido usado desde a configuração. Veja quais perfis existem e o que cada um ainda tem ligado:
  ```sh
  tools/tv.py 'pm list users'                    # UserInfo{10:...} depois do usuário 0 é um segundo perfil
  tools/tv.py 'pm list packages -e --user 10'    # o que esse perfil tem ativado
  ```
  Para limpar esse perfil também, execute à mão os nomes da lista para o usuário dele (as duas linhas abaixo foram
  executadas nesse Chromecast). O registro de recuperação, `restore.sh` e `check.py` não o enxergam, então desfaça
  do mesmo jeito:
  ```sh
  tools/tv.py 'pm disable-user --user 10 com.google.android.videos'
  tools/tv.py 'pm enable --user 10 com.google.android.videos'          # desfazer
  ```
- **A tecla de entrada (Input) e o CEC morrem depois que o menu de fábrica oculto é aberto**, visto em um aparelho
  Haier/CVTE (Durabrand `DURAT32ISDB`, `dupont`, Android TV 11 build `RTM6.230109.232`,
  [#470](https://github.com/Gathin23/cleanyourtv/issues/470)). `com.cvte.tv.hkcfac` é o
  app de produção do fabricante: `dumpsys package` o mostra como componente de fábrica, e ele tem uma
  atividade que pode ser aberta, então "deixa eu ver o que este pacote faz" basta para dispará-lo. Abri-lo
  define `customer_factory_mode=true` em `/vendor/tvcertificate/fdata.ini` e
  `vendor.mtk.factory.disable.input=1`. O botão de entrada então não faz nada e o HDMI-CEC fica desligado, e,
  no boot seguinte, `com.at.factory.factorymanager` desativa o Play Services, a Netflix,
  `com.google.android.katniss` e `com.google.android.apps.mediashell` - `pm enable` pelo shell
  é recusado para eles, então a transmissão e a loja continuam ausentes até que o modo seja limpo. Leia o
  pacote em vez de iniciá-lo. Se ele já foi aberto, inicie-o, envie o keycode de saída do modo de fábrica
  duas vezes **com ele em primeiro plano**, reinicie e depois ligue o CEC de novo:
  ```sh
  tools/tv.py 'am start -n com.cvte.tv.hkcfac/.MainActivity'
  tools/tv.py 'input keyevent 218; input keyevent 218'
  tools/tv.py --reboot             # retorna assim que o ADB aceita; espere a TV voltar
  tools/tv.py 'settings put global hdmi_control_enabled 1'
  ```
  Depois, aperte o botão de entrada no controle de verdade e verifique se os pacotes voltaram:
  `tools/tv.py 'pm list packages -e | grep -E "gms|netflix|mediashell|katniss"'`. Mais sobre a unidade nas
  [notas do dispositivo](devices/durabrand-durat32isdb.md).
- **O Stremio parece estar com o servidor morto depois do debloat**, visto em uma Xiaomi MiTV-MZTU0 (`river`,
  Google TV 14, [lista](../../examples/xiaomi-tv-a-pro-2026/debloat.txt)). O app abre, os complementos
  carregam, e nada nunca toca, o que parece uma falha do servidor local. Não é: com
  `com.google.android.apps.mediashell` desativado, o `stremio_server_process` do próprio Stremio ainda está
  rodando, ainda escuta em 11470/12470, ainda mantém conexões ESTABLISHED com `api.strem.io`,
  e `logcat -b crash` está limpo. O build do Stremio para Android TV reproduz pelo mediashell, então o servidor
  está saudável e o caminho de reprodução é que sumiu. `pm enable --user 0 com.google.android.apps.mediashell`
  resolveu nesse aparelho, sem reiniciar nem reinstalar. Verifique isto antes de culpar seus complementos ou
  a rede:
  ```sh
  tools/tv.py 'pm list packages -d | grep mediashell'     # se sair algo aqui = esta é a causa
  tools/tv.py 'pm enable --user 0 com.google.android.apps.mediashell'
  ```
  Deixe o pacote fora da sua lista se você usa o Stremio na TV, ou transmite do celular.
- **As portas HDMI detectam o cabo e o dispositivo CEC, mas mudar para uma entrada HDMI mostra "No Signal"** em uma
  TV OnePlus (65" C00 `Cebu`, Android TV 11 build `RTM8.240401.135`,
  [#321](https://github.com/Gathin23/cleanyourtv/issues/321); [lista](../../examples/oneplus-tv-cebu/debloat.txt)).
  `dumpsys hdmi_control` ainda vê o dispositivo conectado (por exemplo, um PlayStation 5 no HDMI 3,
  `physical_address: 0x3000`, `port_id: 3`), mas abrir a porta mostra `"No Signal, please check the
  connection of input source."` depois de três segundos. Quando o app de TV ao vivo / entrada da OnePlus
  (`com.heytap.tv.livetv`) abre uma porta HDMI, seu `IPCManager` se vincula a
  `com.heytap.tv.support/.server.TvSupportService` (`action: com.heytap.tv.ACTION_SUPPORT`) antes de
  sintonizar a sessão de hardware da MediaTek (`com.mediatek.tvinput/.hdmi.HDMIInputService/HDMI300004`). Com
  `com.heytap.tv.support` desativado (o nome parece de um app de atendimento ao cliente, então uma execução à mão ou
  por um assistente que chame `pm disable-user` diretamente pode desativá-lo; o `tools/disable.sh` o pula porque ele
  pede `android.permission.TV_INPUT_HARDWARE`), o `logcat` imprime
  `Unable to start service Intent { cmp=com.heytap.tv.support/.server.TvSupportService } U=0: not found`
  e `IPCManager: [IPCManager.java.bind#177]bind:: tv start service is null`, e `dumpsys tv_input`
  mostra `mainSessionToken: null`. Não é preciso uma restauração completa nem um boot a frio — reativar esse único
  pacote restaura o sinal HDMI imediatamente, sem reiniciar:
  ```sh
  tools/tv.py 'pm list packages -d | grep com.heytap.tv.support'
  tools/tv.py 'pm enable --user 0 com.heytap.tv.support'
  ```
- **O menu Inputs (Entradas) lista HDMI 1, HDMI 2 e AV, mas não tem entrada para TV, sintonizador ou TV ao vivo**,
  em uma TCL U49C70 (Android 8, [#2716](https://github.com/Gathin23/cleanyourtv/issues/2716)). Esse menu é
  montado a partir das entradas passthrough da TV, então um sintonizador nunca é uma linha própria; a última linha é
  o app de TV ao vivo, e ela só é adicionada quando `live_tv_package` - o valor em `config.xml`, ou no
  `config.json` de um tema - indica um app que está na TV. O padrão de fábrica é
  `com.mediatek.wwtv.tvcenter`, o app de sintonizador da própria MediaTek, então um aparelho cujos canais ficam em um
  app do fabricante mostra as portas e nada mais, enquanto o sintonizador continua registrado. Dois comandos dizem
  qual dos dois é o caso de um aparelho:
  ```sh
  tools/tv.py 'cmd package query-activities --brief -a android.intent.action.VIEW -t vnd.android.cursor.dir/channel'
  tools/tv.py 'dumpsys tv_input | grep -iE "inputId|type"'
  ```
  Nessa TCL, o primeiro indicou `com.tcl.tv/.TVActivity` e o segundo a entrada do sintonizador
  `com.tcl.tvinput/.TDTVInputService/HW1413742848`, então o que falta nesse aparelho é o pacote, não o
  sintonizador. Informe o app que o primeiro comando imprimiu no `config.json` de uma pasta de tema e envie-o com
  `tools/theme.sh`:
  ```json
  { "live_tv_package": "com.tcl.tv" }
  ```
  Esse pacote é o que trouxe a linha de volta em outra TCL ([a nota da
  75C63B](devices/tcl-75c63b.md)), que também registra a armadilha: indicar o serviço do sintonizador
  (`com.tcl.tvinput`) oculta a linha de novo, porque ele não tem atividade de launcher, e os dois pacotes
  precisam continuar ativados. Um app de TV ao vivo sem entrada leanback usa `live_tv_action` para a ação
  que o inicia, e um aparelho que você prefira operar pelo painel de fontes do próprio firmware usa
  `source_panel_service`, que faz a pílula Inputs abrir esse painel. Ainda não confirmado no aparelho da
  #2716.
- **Escolher HDMI 1 no menu Inputs abriu um app sem relação**, visto em uma RCA Android TV 9
  (firmware Toptech/Zeasn `RTK2851P`, Realtek RTD2851P,
  [#805](https://github.com/Gathin23/cleanyourtv/issues/805)). O launcher muda para uma entrada
  passthrough com um `ACTION_VIEW` *implícito* na URI de canal da entrada
  (`vnd.android.cursor.item/channel`), e só envia o `input_action` do tema quando nada reivindica
  esse intent. "Nada o reivindica" é a pegadinha: esse firmware não tem app de TV ao vivo para a URI,
  e o ES File Explorer (`com.estrongs.android.pop/.app.transferstation.FileTransferStationActivity`)
  declara um filtro `VIEW` para o mesmo tipo MIME, então HDMI 1 abria o gerenciador de arquivos e o
  `input_action` nunca era alcançado. Um aparelho sem nenhum app que responda ao menos mostra "Not available on this
  TV" (Não disponível nesta TV); um aparelho com um app errado respondendo abre esse app. Pergunte qual app
  assumiria uma linha antes de culpar o launcher:
  ```sh
  tools/tv.py 'cmd package query-activities --brief -a android.intent.action.VIEW -t vnd.android.cursor.item/channel'
  ```
  `live_tv_package` não ajuda: ele é aplicado como `setPackage` só na linha da TV ao vivo, e as
  linhas HDMI e AV não levam pacote. Até que o launcher verifique se quem responde é um app de entrada de TV,
  oculte as linhas: um tema com `source_panel_service` definido e `live_tv_package` vazio faz
  a pílula Inputs abrir o painel de fontes da própria TV (o que fez quem relatou), ou desative o app que
  responde quando ele não é um app de TV ao vivo ou de entrada. O `tools/disable.sh` (`disable.ps1`) mantém qualquer
  app listado que essa consulta indique e o pula com "the TV opens its HDMI/AV inputs and channels with it", então
  ponha a linha dele em uma lista própria e aplique essa lista com `HANDLERS_ALLOW=1` (`$env:HANDLERS_ALLOW`):
  o resto da sua lista mantém a proteção. Execute `tools/venv/bin/python -I tools/check.py --fix` nessa lista com a mesma
  opção, ou ele deixa o app ligado e sai com 1. O `disable.ps1` lê a opção uma vez e a limpa
  do ambiente, então um `$env:HANDLERS_ALLOW=1` cobre só aquela execução (#1845); o `check.py
  --fix` ainda a lê, e no PowerShell ela continua definida até a janela ser fechada: execute
  `Remove-Item Env:HANDLERS_ALLOW` depois desses dois, ou um `check.py --fix` posterior na sua lista principal
  também pula a proteção. Para ligar o app de volta, use
  `tools/tv.py 'pm enable --user 0 <package>'`. O `tools/restore.sh` com essa lista também o liga
  de volta, e deixa a tela Início no launcher deste projeto: ele liga o launcher original de volta e o torna
  Home só se o launcher original estava ligado quando a lista foi aplicada (#1714).
  Relate se encontrar outro, em vez de tomar como peculiaridade do firmware: o caso do app errado respondendo precisa
  de uma mudança no código, não de uma configuração.
- **`adb exec-out screencap -p` gera um PNG quebrado** em alguns aparelhos MediaTek (Xiaomi, e as próprias
  smart TVs Fire TV da Amazon): o binário imprime antes `Init wrapper sys mutex successful` no stdout.
  Salve na TV e baixe o arquivo: `screencap -p /data/local/tmp/s.png`, ou corte
  tudo antes do cabeçalho `\x89PNG`. `tools/tv.py --screenshot shots/home.png` faz o salvamento,
  o download e a limpeza em um só comando, e avisa quando a captura tem 0 bytes.
- **O Gradle diz "Your project path contains non-ASCII characters" no Windows** antes de compilar o
  launcher. As ferramentas de build do Android rejeitam um checkout sob uma pasta localizada como `桌面` (Área de
  Trabalho). Isto foi visto durante a instalação em uma Sony KM-55X85J (Google TV 12, firmware de Taiwan); a TV não é
  alterada quando o build para aqui ([#1777](https://github.com/Gathin23/cleanyourtv/issues/1777)).
  Clone o repositório em um caminho só com ASCII, como `C:\cleanyourtv`, ou mapeie uma letra de unidade para a
  pasta-mãe do checkout e execute o build por ela:
  ```powershell
  subst X: 'C:\Users\<user>\OneDrive\桌面\sideproject'
  Set-Location X:\cleanyourtv
  powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost <tv ip>
  Set-Location C:\
  subst X: /D  # depois que o build terminar
  ```
- **O Play Protect bloqueou o launcher** ("unsafe app blocked, built for an older version of Android")
  e o `pm install` travou, depois falhou com `INSTALL_FAILED_VERIFICATION_FAILURE`, enquanto ele tinha como alvo o
  SDK 29. Agora o alvo é o 34; se você compilou um checkout antigo, recompile.
- **`pm install` falha com `INSTALL_FAILED_OLDER_SDK`** em um aparelho mais antigo que o launcher: o
  `minSdk` do APK é um mínimo definido na compilação, então uma TV com Android 7.0/7.1 (SDK 24/25) não consegue
  receber o build publicado ([#576](https://github.com/Gathin23/cleanyourtv/issues/576)). Leia os dois números antes
  de mudar qualquer coisa: `tools/tv.py 'getprop ro.build.version.sdk'` e
  `grep minSdk launcher/app/build.gradle` (26, isto é, Android 8.0, no momento em que isto foi escrito).
  O `launcher/build-and-install.sh` agora pergunta à TV primeiro e para com os dois números, então nada é
  compilado nem enviado para um aparelho que vai recusar; o `build-and-install.ps1` só informa isso depois do
  `pm install`, que falha com segurança, sem tocar no launcher original. Baixar o `minSdk` é uma mudança no
  código, não uma configuração, e significa manter sua própria cópia: o launcher usa AndroidX e
  chamadas do framework mais novas que a API 25, então espere erros de compilação ou um launcher que inicia e depois
  trava. Um APK produzido recompilando o projeto em outro lugar (um assistente, um compilador online, um
  zip "rebuilt for API 25" de um fórum) não é algo que este repositório possa verificar, e os scripts de
  instalação só enviam o APK que eles mesmos compilaram: um build assinado com outra chave não
  se instala por cima deste (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`), então desinstale o antigo primeiro se
  você for por aí, e mantenha o launcher original ativado até o novo realmente iniciar. Em um aparelho abaixo do
  `minSdk`, a metade de debloat e privacidade ainda se aplica, a partir da tela inicial da própria TV: é o
  launcher que não pode ser instalado, não as listas. Se a linha `Failure [...]` citar
  `INSTALL_FAILED_VERIFICATION_FAILURE`, é o item acima - o verificador do instalador do
  firmware, não o nível da API.
- **`pm install` falha com `Requested internal only, but not enough space`**, visto em uma Hitachi
  CDH-LE32SMART21 (TCL C06, `/data` de 2,5 GB, 93% cheia), uma Sony KD-55X80J e uma KD-65X80J (`/data` 99%
  cheia) e na segunda unidade da TCL 32S5400A (`/data` de 2,7 GB, reserva de 500 MB): a partição é pequena nesta
  classe de aparelho, e o Android recusa a instalação em vez de enchê-la. Leia a reserva antes de
  culpar o APK. `dumpsys devicestoragemonitor` na unidade TCL mostra um `lowBytes=524288000` fixo,
  e toda instalação abaixo dele falha, `launcher/build-and-install.sh` incluído; o
  `sys_storage_threshold_percentage` da unidade Hitachi é 10, então cerca de 270 MB dos 2,5 GB ficam retidos.
  `tools/tv.py 'pm trim-caches 4G'` libera os caches de apps e bastou ali e na KD-65X80J
  (~450 MB), mas exige o sufixo (`1G`, `4G`; um número puro responde `Invalid suffix` em uma Whaley
  WTV55K1) e liberou só ~100 MB na unidade Hitachi, em que o dono precisou desinstalar apps de usuário que
  não queria (~470 MB, nenhum deles naquela lista). O `build-and-install.sh` instala o APK separadamente
  por esse motivo, então uma instalação recusada deixa o launcher original ativado e a tela Início intocada, e ele
  informa apenas `pm install failed; the stock launcher was left untouched`. Em um aparelho cujo shell não tem a
  permissão `CLEAR_APP_CACHE` (uma Xiaomi MiTV4-ANSM0 com Android 6 recusa `pm trim-caches` com uma
  `SecurityException`), limpe o cache pelas Configurações da própria TV. O aviso "TV storage Low" do TGuard
  lê o mesmo monitor e ainda apareceu uma vez com `com.tcl.guard` desativado.
- **As informações do app abrem com metade da largura e um retângulo escuro** a partir do menu de toque longo de um
  bloco em uma TCL G07 (`55P61B`, Android 11, [#1696](https://github.com/Gathin23/cleanyourtv/issues/1696)). A
  `AppManagementActivity` da TV aparece do mesmo jeito quando aberta pelo intent padrão
  `android.settings.APPLICATION_DETAILS_SETTINGS` via `adb`, com o launcher fora do
  caminho. Para ver os detalhes de um app neste firmware, abra as Configurações da TV > Apps e selecione o app ali:
  as Configurações usam sua `AppsActivity` com um painel de detalhes embutido, que o dono verificou aparecer em
  largura total. Mudar as flags do intent do launcher não resolveria a tela independente de
  informações do app deste firmware.
- **As capturas de tela saem vazias** enquanto a TV ao vivo, uma entrada HDMI ou a Netflix está na tela, visto em TCL
  e em uma [Sony KDL-49W800G](https://github.com/Gathin23/cleanyourtv/issues/92). Aperte Home antes do
  `screencap`. Uma captura vazia não diz nada sobre a conexão ADB nem sobre a reprodução; verifique isso
  separadamente.
- **As capturas de tela saem idênticas em vez de vazias**, visto em um Amazon Fire TV Stick 4K 2ª geração
  (AFTKRT, karat, Fire OS 8) logo após um reinício: `screencap -p` continuava retornando o mesmo PNG não vazio,
  byte a byte (mesmo MD5), com atividades em primeiro plano completamente diferentes, com minutos de intervalo.
  Parecia uma captura real (preta) e custou tempo de depuração de verdade até que comparar dois arquivos por `md5`
  revelasse o problema. `dumpsys SurfaceFlinger --display-id` mostrava `no identification data` para o Display 0
  naquele momento. Não confie em um `screencap` sozinho aqui: compare-o com outro, ou
  verifique `dumpsys activity activities | grep mResumedActivity` e eventos de tecla reais
  (`adb shell getevent -lt`).
- **A interface inteira fica enorme e cortada, e a culpa não é do launcher**, visto em uma Sony K-85XR70
  (`BRAVIA 4K AE2`, Android 14, firmware da China,
  [#590](https://github.com/Gathin23/cleanyourtv/issues/590)). A interface dela roda em 1920×1080 num painel
  4K de propósito ([#29](https://github.com/Gathin23/cleanyourtv/issues/29)), e duas inicializações
  confirmadas subiram com uma densidade forçada (override) de 640 onde 320 funcionava: tudo dobra de tamanho,
  os blocos ficam cortados e parece um bug da grade. Leia os overrides antes de mexer no layout:
  ```sh
  tools/tv.py 'wm size'          # Physical size (tamanho físico) x Override size (tamanho forçado)
  tools/tv.py 'wm density'       # Physical density (densidade física) x Override density (densidade forçada)
  tools/tv.py 'settings --user 0 get secure display_density_forced'
  ```
  Um `Override size` deixado por um antigo experimento de resolução é a primeira coisa a explicar, e uma
  densidade salva vazia é o padrão normal do Android, não um dano. `wm density reset` corrige a
  sessão; neste firmware ela voltou como 640 na inicialização seguinte, e `wm density 320` sozinho não
  permaneceu porque deixou vazia a configuração salva. Coloque `settings --user 0 put secure
  display_density_forced 320` depois dele, reinicie e leia as três linhas de novo antes de acreditar.
  Não copie o número para outra TV: anote antes os três valores e desfaça com `wm density reset`
  mais `settings delete secure display_density_forced`. Nota do aparelho:
  [Sony K-85XR70](devices/sony-k85xr70-ae2.md).
- **Desative o launcher original só depois que o novo estiver instalado**, ou o botão Início vai parar em
  um app de teste de fábrica. Abra o substituto manualmente primeiro. `set-home-activity` pode informar
  `Success` enquanto o HOME ainda resolve para o launcher original (prioridade 2) até que ele seja desativado.
  E confira quais pacotes de fato respondem ao HOME antes de desativar qualquer coisa pelo nome: na Sony
  acima, `com.google.android.leanbacklauncher` tem um receptor de boot, mas nenhuma activity HOME.
  O `tools/disable.sh` agora faz essa verificação sozinho: quando a lista contém o app que é dono da tela Início e
  nada mais na TV responde ao HOME, ele pula essa entrada e avisa (`FORCE_HOME=1` ignora essa proteção),
  então aplicar uma lista antes da troca não deixa mais a TV sem launcher. Aplique a lista
  de novo depois que o script de instalação tiver tornado o novo launcher a tela Início, para desativar o antigo. Um
  app de teste de fábrica não conta como "algo mais": em uma Xiaomi Mi TV 4A,
  `com.duokan.factorytest/.FactoryLauncher` responde ao HOME, então a proteção o deixa de fora, junto com
  qualquer pacote chamado `*factorytest*`, `*factory_test*` ou `*factorymode*`.
- **A instalação para em `Home currently resolves to '<package>', which is not a stock launcher this
  script knows`** (a tela Início resolve hoje para um pacote que não é um launcher original conhecido pelo script),
  visto em um "Z1 4K" baseado em Allwinner (Android 11,
  [#3471](https://github.com/Gathin23/cleanyourtv/issues/3471)). O `launcher/build-and-install.sh` pergunta
  à TV qual app é dono da tela Início e só desliga um launcher original que ele conheça pelo nome (README, "How the
  scripts protect Home"), porque a resposta também pode ser o seletor do Android, um assistente de
  configuração ou outro launcher, e nenhum deles deve ser desativado por acidente. Duas respostas aparecem na
  prática: um stub de configuração do fabricante que ainda é dono da tela Início, `com.softwinner.provision` nesse
  box, e o `com.google.android.tungsten.setupwraith` do Google TV, que a própria mensagem do script cita e
  que responde ao HOME à frente de um launcher que ainda não é a Home. Conclua ou pule a configuração da
  própria TV para que o stub pare de responder ao HOME, liste os candidatos com
  `tools/tv.py 'cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME'`,
  depois rode o instalador de novo informando o pacote que ele deve desligar:
  `STOCK_LAUNCHER=com.google.android.tvlauncher launcher/build-and-install.sh` (`-StockLauncher` com
  o `.ps1`), ou `STOCK_LAUNCHER=none` para deixar todos os launchers ligados, o que mantém o launcher original
  como Início (`stock_home_redirect`). Um palpite errado é recuperável: depois da instalação, o script lê onde a
  Home foi parar e reativa o pacote que mandaram desativar quando o novo launcher não é a tela Início,
  deixando esses comandos em um `cleanyourtv-handover-<address>.txt` quando não consegue confirmar que a troca
  foi revertida. Nada aqui exige desativar o assistente de configuração: a instalação só precisa que a tela Início
  seja respondida por um launcher, e uma lista que traz uma linha `setupwraith` é aplicada com essa linha
  pulada enquanto a rede Wi-Fi salva pertencer a ele (`FORCE_SETUPWRAITH=1` ignora isso em Ethernet).
- **A TV não inicia mais depois de uma lista que desativou pacotes centrais do Android** (Mi TV
  Stick original, [#884](https://github.com/Gathin23/cleanyourtv/issues/884)). A lista de um agente levou
  `com.google.android.permissioncontroller`, `com.google.android.packageinstaller`,
  `com.google.android.ext.services`, `com.google.android.ext.shared`,
  `com.google.android.modulemetadata` e os overlays `com.google.android.overlay.modules.*`, mais
  o launcher original e o setupwraith, e o stick nunca mais voltou. Eles fazem parte do próprio
  Android, não são bloat. `tools/disable.sh`, `disable.ps1` e `check.py --fix` agora recusam qualquer lista
  que os cite (ou `com.android.providers.*` que não sejam calendário, contatos, dicionário do usuário e
  números bloqueados, `com.android.systemui`, `com.android.shell`, `com.android.phone`,
  `com.android.settings`, `com.android.tv.settings` ou `android`), sem nenhuma opção para contornar, e
  desde a [#1578](https://github.com/Gathin23/cleanyourtv/issues/1578) a mesma recusa cobre o middleware de
  TV: `com.cltv.mal`, `com.mediatek.tis`, `com.mediatek.tv.service` e
  `com.mediatek.tv.agent` (o item abaixo). As três ferramentas dizem "core Android or TV middleware
  packages" (pacotes centrais do Android ou do middleware de TV) nessa mensagem, então uma execução que recusa
  um dos quatro mostra o mesmo texto que esta.
  O sdk sandbox do Android é um pacote que parece bloat e não é: uma build AOSP traz
  `com.android.sdksandbox`; uma imagem Google GMS, `com.google.android.sdksandbox` (`SdkSandboxGoogle.apk`).
  O Android não termina de iniciar sem exatamente um deles e diz isso no logcat —
  `java.lang.RuntimeException: There should exactly one sdk sandbox package; found 0` de
  `PackageManagerService.getRequiredSdkSandboxPackageName` — então uma lista que desativa qualquer um dos dois
  nomes deixa o aparelho na animação de inicialização, sem nada na tela dizendo o motivo
  ([#3881](https://github.com/Gathin23/cleanyourtv/issues/3881), na imagem de emulador do Android TV 16 /
  API 36). Procure os dois nomes na lista antes de aplicá-la.
  Se um aparelho já está travado e ainda responde ao ADB, rode `pm enable` em cada um desses pacotes e
  reinicie; se o ADB também sumiu, uma restauração de fábrica pelo menu de recovery costuma ser o único
  caminho de volta.
- **A TV reinicia sozinha a cada poucos minutos enquanto está em Ethernet, e o debloat não é a
  causa**, visto em uma Motorola SWTV-24AE-4K (Skyworth `eleonas`, MediaTek MT5896 `merak`, Google TV 14,
  build `UKN7.260716.014`, kernel `5.15.192-android14-11`,
  [discussions/4396](https://github.com/Gathin23/cleanyourtv/discussions/4396)); o relato diz que é
  a mesma placa e build de [examples/motorola-swtv-24ae-4k](../../examples/motorola-swtv-24ae-4k/debloat.txt).
  A primeira reinicialização veio antes de qualquer coisa ser desativada, e todas estão registradas como
  `kernel_panic,fatal_exception_in_interrupt` em `getprop persist.sys.boot.reason.history`, enquanto
  `dumpsys dropbox --print SYSTEM_LAST_KMSG` mostra o mesmo trace todas as vezes, no caminho de recepção do
  driver da Ethernet integrada - `mtk_dtv_gmac_napi_poll_rx ... [mtk_gmac_mt5896]`, `skb_release_data` acima
  dele, depois `Kernel panic - not syncing: Fatal exception in interrupt`. Um módulo fechado da MediaTek não é
  alcançado por nenhuma lista, restauração ou configuração, então não desfaça nada só por causa de uma
  reinicialização: leia primeiro o motivo do boot e entenda um `kernel_panic` ali como sendo do firmware, não
  do lote. Naquele aparelho, quatro panics ocorreram com o cabo, de 2 a 12 minutos após uma inicialização,
  nenhum em cerca de 1,5 hora no Wi-Fi, e nenhum nos 48 minutos depois que o cabo foi retirado de novo;
  portanto a saída é o Wi-Fi, com a porta LAN vazia até uma atualização de firmware; um adaptador USB no
  driver `r8152` ou `aqc111` do kernel é a alternativa não testada. Uma reinicialização que essa propriedade
  não explica, em um aparelho que acabou de receber uma lista, é o item abaixo.
- **A TV reinicia em loop depois de um debloat**, visto uma vez, em uma Haier H50H5F (Google TV 14,
  MediaTek, [#1578](https://github.com/Gathin23/cleanyourtv/issues/1578)). Não se sabe o que o agente
  desativou. A resposta na issue cita oito pacotes da lista de pacotes desativados anexada
  ao relato: `com.cltv.mal` (middleware de TV), `com.cltv.hybrid` (Live TV), as entradas de sintonizador
  ISDB e ATSC e quatro apps da Haier. Mas os seis arquivos anexados correspondem ao backup que o PROMPT.md
  manda o agente salvar antes de mudar qualquer coisa, e na [AQUA MatrixTV EE
  50](../../examples/aqua-matrixtv-ee-50/debloat.txt), fabricada pela Haier, cinco desses oito vêm desativados de
  fábrica. Então a lista pode ser o estado da TV antes do debloat: nesse caso ela não diz nada sobre a
  causa, e reativar esses oito ligaria o que a fábrica deixou desligado em vez de
  desfazer o debloat. Se o aparelho ficar ligado tempo suficiente entre as reinicializações, rode `pm enable`
  com o `adb` padrão em cada pacote da lista que foi aplicada (ou rode o script de restauração do agente) e
  reinicie. A Depuração sem fio normalmente se desliga a cada reinicialização e recebe uma porta nova cada vez
  que é ligada, então leia a porta na tela dela ou em `adb mdns services`. Este aparelho nunca ficou ligado
  tempo suficiente para reativá-la, e depois reiniciou no menu de recovery, onde uma restauração de fábrica
  reativa todos os pacotes desativados (nada foi desinstalado). Um desses oito, `com.cltv.mal`, está na
  lista que `tools/disable.sh`, `disable.ps1` e `check.py --fix` recusam (o item acima), então um debloat
  não consegue mais tirá-lo; os outros sete não são protegidos.
- **A TV fica no logotipo de inicialização depois de uma lista, e desativar o único app Home basta para
  isso**, visto em um aparelho da época do KitKat ([COOP COTV-0001](https://github.com/Gathin23/cleanyourtv/issues/795):
  Realtek `rtd298x`, Android 4.4.2, SDK 19). 17 pacotes foram desativados por ADB via Ethernet, cada um
  respondeu `new state: disabled-user` e `pm list packages -d` leu de volta todos os 17; o launcher
  de fábrica `com.haiersoft.launcherproject2995hk` estava entre eles, sem substituto, porque o
  launcher daqui precisa do Android 8.0. Depois de cortar e religar a energia, o aparelho ficou no robô verde
  e em `INICIALIZANDO` por mais de 20 minutos, mesmo após um corte de energia direto e outro desligar/ligar
  pelo controle. Quem relatou então isolou a causa: desativar só esse pacote reproduz o travamento e
  reativá-lo faz o aparelho iniciar, então o tamanho do lote e o corte de energia não foram a causa. Duas
  lições ficam. Primeiro, a tela travada não significa que o aparelho se perdeu: este ainda respondia ao ADB
  na Ethernet enquanto dizia `INICIALIZANDO`, e `pm enable` em cada pacote do backup feito antes da mudança,
  mais uma reinicialização, o trouxe de volta (os passos de recuperação estão nas
  [notas do aparelho](devices/coop-cotv-0001.md)). Segundo, um
  pacote do fabricante que parece não ter relação pode ser aquilo de que o launcher depende - aqui, desativar
  `com.tsb.tv` parou o launcher com "Se ha detenido la aplicación lancherProject" em vez de quebrar a
  inicialização - e é por isso que uma lista é aplicada em lotes, com uma reinicialização e uma olhada na tela
  entre eles, principalmente em um aparelho que não aceita o launcher: não mexa no launcher original e
  mantenha o ADB na Ethernet (o KitKat não tem opção de depuração de rede, e o Wi-Fi fechou a 5555 neste).
  O `tools/disable.sh` pula o dono da tela Início quando consegue identificá-lo; desde a
  [#795](https://github.com/Gathin23/cleanyourtv/issues/795) ele consulta `dumpsys activity` quando `cmd
  package` não existe (Android 6 e anteriores, que não têm esse comando) e avisa quando nenhum dos dois
  responde. Esse aviso significa que a proteção não rodou, não que a lista é segura. Sem ADB e
  sem uma imagem de recovery do fabricante, um aparelho travado assim continua fora de alcance.
- **A TV e o decodificador na entrada HDMI dela reiniciam juntos depois que o spooler de impressão é
  desativado**, visto uma vez, em uma Sony BRAVIA 2015 (KDL-43W807C, plataforma `SVP-DTV15`, Android 7.0,
  API 24, build `SVPDTV15_EU-user 7.0 NRD91N.S34 5.433 release-keys`,
  [#3504](https://github.com/Gathin23/cleanyourtv/issues/3504)). O lote que o dono aplicou tinha
  `com.android.printspooler` e, nas palavras dele, desativá-lo "caused a device
  (a Pepephone set-top box) to restart both the TV and the set-top box itself" (fez um aparelho, um
  decodificador da Pepephone, reiniciar tanto a TV quanto o próprio decodificador). O pacote é
  suspeito, não comprovado: o relato traz o inventário de apps instalados do aparelho e nenhum `logcat`,
  então nem o lote nem o que o antecedeu está registrado. Um aparelho que reinicia sinaliza suas mudanças
  de energia na linha CEC, e um box configurado para acompanhar a energia da TV desliga e volta junto com ela,
  que é a hipótese a verificar primeiro - `logcat -b all` em torno de um único
  `pm disable-user --user 0 com.android.printspooler`, e o log do próprio box procurando `CEC` nos mesmos
  segundos. `pm enable com.android.printspooler` traz o pacote de volta, um comando por pacote. Muitas
  listas daqui trazem essa linha (`grep -l '^com.android.printspooler' examples/*/debloat*.txt` imprime o
  conjunto atual) e este é o único relato de efeito colateral, então em um aparelho com um box, uma soundbar
  ou um console nas portas HDMI a linha é uma escolha a fazer, não espaço livre de graça.
- **Xiaomi do mercado chinês rejeita uma tela Início padrão apesar de `set-home-activity` informar sucesso**,
  verificado na MiTV-AETP0 (dofus), Android 9, firmware 22.9.2.851: o framework filtra candidatos
  HOME de terceiros por uma lista de nomes de pacote permitidos. Desativar o launcher original então seleciona
  `FallbackHome`. Uma build opcional com outro ID de aplicativo funcionou com o launcher original ainda
  ativado; veja as [notas do aparelho e os passos de reversão](devices/xiaomi-mitv-aetp0-dofus.md). Isso é
  diferente de faltar o seletor de Home padrão ou de um controle que emite ALL_APPS.
- **Xiaomi do mercado chinês recusa de vez o novo launcher como Início**, visto em um Laser Cinema 2 4K
  (`nemo`, Android 9, firmware `2.1.3.4134`): `cmd package set-home-activity` responde `cannot be
  home on user 0`, embora o APK declare `MAIN`/`HOME`/`DEFAULT` e esteja instalado e ativado.
  O `PackageManagerService.applyPostResolutionFilter` deste firmware remove todo candidato HOME que
  não seja `FLAG_SYSTEM` quando `ro.formovie.launcher_type` não é `AndroidTV` (aqui ele vale `Patchwall`,
  e um `setprop` pelo shell é recusado), então este é um teste de flag, e não a lista de nomes de pacote
  permitidos acima, e o ID de aplicativo alternativo que ela aceitava não ajuda. `query-activities -c
  android.intent.category.HOME` lista apenas o PatchWall e `FallbackHome`. Mantenha o launcher original
  ativado - desativá-lo deixa só `FallbackHome` - e veja as
  [notas do aparelho](devices/xiaomi-nemo-laser-cinema2.md) para as consultas e o código do firmware.
- **ColorOS TV recusa a instalação de uma HOME, ou só inicia um launcher que declare a categoria dela**,
  verificado em uma OPPO K9 55 (`OPPOCNM632`), Android 9. A build padrão `com.gathin.tvhome` não é
  aceita como Home. A build que funciona é
  `-PlauncherApplicationId=com.oneplus.tv.launcher2`, e o filtro HOME da `MainActivity` também declara
  `com.heytap.tv.launcher.category.MODERN_HOME` (sem essa categoria, a inicialização do ColorOS fica parada na
  animação da marca). Deixe `com.heytap.tv.launcher` instalado e ativado: ele é a tela Início original, e
  compilar com esse nome de pacote o substitui. O `launcher/build-and-install.sh` instala
  `com.gathin.tvhome` e desativaria um launcher original que você indicasse, então não informe
  `com.heytap.tv.launcher` como `STOCK_LAUNCHER`. Os outros ids permitidos são
  `com.heytap.tv.launcher` (original, não sobrescreva) e `com.oppo.tv.launcher2`. A lista está em
  [`examples/oppo-k9-55-oppocnm632/`](../../examples/oppo-k9-55-oppocnm632/) e a nota completa é
  `docs/devices/oppo-k9-55-oppocnm632.md`.
- **`set-home-activity` responde `cannot be home on user 0` e nenhum app assume a tela Início**, visto em
  duas builds Coocaa do mercado chinês (`com.tianci.*` / `com.coocaa.*`, ambas Android 8.0): uma Skyworth
  8R40_K5C (Realtek `rtd285x`) e uma Skyworth 8N05 Q30 (`sky8N05`, Novatek NT72671). É a
  mensagem que as duas entradas da Xiaomi acima relatam, por uma causa diferente. `cmd package
  resolve-activity -c android.intent.category.HOME` responde "No activity found" na unidade 8R40 -
  esse firmware não traz nenhum pacote que declare HOME, nem o launcher original - e a página inicial é
  aberta por `com.tianci.system` a partir de `persist.service.homepage.pkg` / `.cls`. Essas props até aceitam
  um launcher de terceiros em tempo de execução, mas são reescritas a cada inicialização a partir de
  `DEFAULT_HOMEPAGE` no arquivo somente leitura `/system/pcfg/<board>/config/general_config.xml`, e qual home
  de fato abre vem de `/system/etc/bootintent.xml`, então uma mudança dura um ciclo de energia e torná-la
  permanente exige root. Desativar `com.tianci.movieplatform` não é a saída: deixa uma tela preta
  com `sys.boot_completed` nunca definido na unidade 8R40, e a sessão da 8N05 não mexeu nele porque
  um dono com a mesma família de firmware teve esse resultado com uma única desativação, e aí o aparelho
  precisa de uma restauração de fábrica. O redirecionamento por acessibilidade também está fora: a build da
  8N05 não vincula nenhum serviço de acessibilidade de terceiros (a gravação de
  `enabled_accessibility_services` é aceita, `dumpsys
  accessibility` continua informando `services:{}`, e não existe tela de configurações de acessibilidade por
  onde vincular um). O que resta é o que a nota da 8R40 traz: mantenha o launcher original instalado e
  ativado e abra outro launcher por My Apps (Meus apps); nessa unidade, um `KEYCODE_HOME` injetado é
  ignorado pela home original, enquanto `am start -a android.intent.action.MAIN -c
  android.intent.category.HOME` de fato traz para a frente um launcher instalado por sideload. A recusa
  pertence à linha de firmware do Android 8.0, e não à marca - a unidade Coocaa com Android 11 na
  [#417](https://github.com/Gathin23/cleanyourtv/issues/417) aceitou `set-home-activity` - então leia
  a build antes de descartar o aparelho. Notas completas:
  [8R40_K5C](devices/skyworth-8r40-k5c.md) e [8N05 Q30](devices/skyworth-8n05-q30.md).
- **O novo launcher ainda não é dono da tela Início** depois que o original é desativado, visto no Google TV
  (Xiaomi MiTV-MOOR2). Outro app do sistema responde ao HOME: `com.google.android.tungsten.setupwraith`,
  com `.MainActivity` na prioridade 4 do intent-filter e `.RecoveryActivity` na prioridade 1. Você
  não consegue superá-lo, e os contornos óbvios não ajudam: o Android ignora `android:priority` em
  filtros HOME de apps que não estão na imagem do sistema, `cmd package set-home-activity` imprime
  `Success` sem mudar nada (nem depois de reiniciar), e `pm disable-user` em um dos componentes do
  setupwraith é recusado com uma SecurityException. Desativar o pacote
  `com.google.android.tungsten.setupwraith` inteiro é o que libera a vaga. Ele é o assistente de
  configuração do primeiro uso, então o dia a dia não é afetado, mas reative-o antes de uma restauração de
  fábrica - coloque-o no seu `debloat.txt` e o `tools/restore.sh` faz isso por você. Medido de novo em um
  Google TV Streamer (`kirkwood`, `UTTK.260317.003`): um launcher compilado com `android:priority="3"` no
  filtro HOME (`aapt2 dump xmltree` encontra isso no APK instalado) continua sem linha `mPriority` em
  `dumpsys package`, e `cmd role get-role-holders android.app.role.HOME` cita o novo launcher
  enquanto a tecla HOME vai parar em `setupwraith/.RecoveryActivity` mesmo assim. `cmd package resolve-activity`
  e `query-activities` respondem com o vencedor da tabela do resolver, que não é necessariamente a
  activity que recebe o foco: `dumpsys activity activities | grep mFocusedApp` é a verdade definitiva,
  e é o que verificar antes de dizer que a troca funcionou.
- **A tela Início funciona com um toque rápido, mas não faz nada quando pressionada com firmeza**, depois que o
  launcher original é desativado, visto em uma Philips 65OLED804/12 (TPM191E, Android TV 12,
  `STT2.230526.001`) com um controle de terceiros lento cujos toques duram de 430 a 550 ms. O Android
  transforma um toque em Home mantido por mais de 400 ms na ação de toque longo, e `dumpsys window policy`
  mostra que ela é `mLongPressOnHomeBehavior=LONG_PRESS_HOME_ALL_APPS`.
  `PhoneWindowManager.launchAllAppsAction` envia
  `ACTION_ALL_APPS` só para a tela Início da imagem do sistema (`MATCH_SYSTEM_ONLY`), que com o launcher
  original desativado é `com.android.tv.settings/.system.FallbackHome`, e nada responde ali:
  o logcat mostra `START u0 {act=android.intent.action.ALL_APPS pkg=com.android.tv.settings}` 400 ms
  depois de cada tecla pressionada e a TV fica onde estava. Antes do debloat, o launcher original respondia
  com a grade de apps dele, então parecia a Home. Um `input keyevent --longpress KEYCODE_HOME` injetado
  reproduz o problema e um simples `input keyevent KEYCODE_HOME` não. `settings put secure
  long_press_timeout 800` não muda o limite, nem depois de reiniciar. `home_long_press_home`
  no `config.xml` ou em um tema, com `HOME_KEY_SERVICE=1` na instalação, faz o `HomeKeyService` capturar todo
  toque em Home e abrir a tela Início ao soltar. Para isso o assistente precisa filtrar teclas, então custa a
  repetição de tecla mantida, descrita na [seção sobre repetição de teclas](#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir).
  Confirmado neste aparelho: com o `HomeKeyService` vinculado, Volume Down mantido por 3 s deu um passo em
  `dumpsys audio`; desvinculado, 1,07 s mantido deu 14 repetições com 50 ms de intervalo. Toques únicos avançam
  um passo nos dois casos, também por HDMI ARC para um home cinema. Escolha entre um toque firme em Home e o
  volume que sobe ao manter pressionado; este aparelho não pode ter os dois. Uma 50PUS7354 na mesma placa e
  firmware faz o mesmo com o controle Philips original, então não é preciso um controle lento: toques firmes
  também enviavam `ALL_APPS` para a FallbackHome ali, e `home_long_press_home` corrigiu.
- **A TV sai do Wi-Fi de vez no momento em que o setupwraith é desativado**, visto no Google TV 14 (Sony
  BRAVIA 9 II, Philips R8G, Skyworth SWTV-24NA-4K NF, Xiaomi TV Box S 3ª geração MiTV-AFMU0) e em uma TCL
  G07 com Google TV 11 (build AR17; na AR20 a rede pertencia a `android.uid.system`). Uma rede Wi-Fi
  salva durante o assistente do primeiro uso pertence ao setupwraith, e o Android apaga as redes salvas de um
  app quando ele é desativado. A TV está bem, mas offline, então o ADB e o controle pelo celular param de
  funcionar, e reiniciar não traz a rede de volta. Verifique antes de desativá-lo: `tools/tv.py "dumpsys wifi" | grep -o 'cname=[^ ]*'`.
  Se aparecer o setupwraith, esqueça a rede e conecte-se de novo em Settings > Network & Internet
  (Configurações > Rede e Internet; ela passa então a pertencer a `android.uid.system`), ou use Ethernet. O
  `tools/disable.sh` pula o setupwraith enquanto ele for dono da rede (`FORCE_SETUPWRAITH=1` ignora isso). Já
  está offline? Reconecte pela própria TV, com o controle dela ou um teclado USB, e depois ligue de novo a
  Depuração sem fio se ela estava em uso. Reconectar não basta;
  esqueça a rede primeiro (Xiaomi MiTV-MOSR4, onde isso também desligou a Depuração USB).
- **Reiniciar na tela de recuperação do setupwraith restaurou a TV para o padrão de fábrica** (Xiaomi
  MiTV-MOSR4). Desative o setupwraith antes do launcherx. Se `mFocusedApp` mostrar `.RecoveryActivity`,
  reative o launcherx primeiro e não reinicie. [Notas](devices/xiaomi-mitv-mosr4.md). O mesmo acontece no
  sentido inverso: reativar o setupwraith com o launcherx ainda desativado (para transmitir, por exemplo) fez a
  Home resolver para `.RecoveryActivity` em uma Xiaomi MiTV-MOEU0 (`V816.0.26.10.12.1`), `set-home-activity`
  não mudou isso, e depois de uma reinicialização a TV nunca mais saiu da animação de inicialização e só uma
  restauração de fábrica a trouxe de volta
  ([#3578](https://github.com/Gathin23/cleanyourtv/issues/3578)). Reative o launcherx primeiro, sempre.
- **A tela Início funcionou por dias e ficou preta depois de uma queda de energia** (Acer R4G e Panasonic 4KTV-3MUP,
  MOKA `R4_GTV`, Google TV 14): o firmware reativa o setupwraith a cada inicialização a frio e a
  `.RecoveryActivity` dele toma a Home. `logcat | grep RecoveryActivity` mostra ela sendo iniciada várias vezes
  por segundo. Reative o launcherx como acima. [Notas](devices/acer-r4g.md).
- **A TV volta no assistente de configuração e fica preta depois da escolha do idioma**, visto em uma
  TCL 55DC760 (produto "Percee TV", `tcl_eu`, `mt5891`, Android TV 8.0,
  `V8-T658T01-LF1V602` / `OTT1.180130.001`, a mesma plataforma de
  [`tcl-50dp660`](../../examples/tcl-50dp660/debloat.txt),
  [#4071](https://github.com/Gathin23/cleanyourtv/issues/4071)). Uma lista baseada na dessa pasta tinha
  rodado por uma semana e passado por uma reinicialização de controle, com `com.google.android.tvlauncher`,
  `com.tcl.partnercustomizer`, `android.autoinstalls.config.tcl.device` e dois dos três
  pacotes PERSISTENT desativados e `com.gathin.tvhome` como Início, quando uma reinicialização espontânea caiu
  no assistente do primeiro uso: a escolha do idioma funciona, e então a tela fica preta, só com o botão de
  energia funcionando, a cada ciclo de energia, e a 5555 recusa conexão. Nada está brickado. Com o launcher
  original desativado, o assistente não tem Home para a qual passar, então termina no vazio, e o
  `tools/restore.sh` não pode rodar porque `adb_enabled` voltou a 0. A explicação que combina com os três
  sintomas é o RescueParty do Android, cuja escalada devolve as configurações salvas aos valores padrão
  antes de oferecer uma limpeza total: `user_setup_complete` e `adb_enabled` de volta a 0, os pacotes
  desativados intactos. Nenhum log sobreviveu à recuperação, então a causa não está comprovada, mas esta build
  traz o RescueParty (`getprop sys.rescue_boot_count` respondeu 1 no aparelho regravado). Nenhum comando
  alcança um aparelho nesse estado: a restauração de fábrica do menu de recovery reativa todos os pacotes
  desativados, e nesta plataforma o firmware completo via USB faz o mesmo e provisiona de novo os dados do
  fabricante (passo 3 da sequência de reset da NVM nas [notas dela](../devices/tcl-50dp660.txt)). Para evitar
  isso nesta placa, mantenha o launcher original: a mesma unidade refez a lista com
  `com.google.android.tvlauncher`, `com.tcl.partnercustomizer`,
  `android.autoinstalls.config.tcl.device` e os três pacotes PERSISTENT deixados ativados, chegou à
  Home por `stock_home_redirect` com o assistente de teclas filtrando os toques em Home e
  `home_long_press_home`, e passou por três reinicializações de controle com `user_setup_complete`
  e `adb_enabled` ainda em 1.
- **Tela preta em toda inicialização depois da troca de launcher, LED aceso, controle sem resposta** (Vision
  2024VISION43STV, CVTE, Android 13: [a lista dela](../../examples/vision-2024vision43stv/debloat.txt) tem os
  detalhes). Com criptografia baseada em arquivos (`getprop ro.crypto.type` diz `file`), o Android inicia a
  Home antes do primeiro desbloqueio, e só uma activity compatível com direct boot pode iniciar nesse momento.
  A maioria dos firmwares tem uma `FallbackHome` que fica no lugar até o desbloqueio; alguns, como esta placa
  CVTE, não têm, e aí a inicialização nunca se completa. O launcher deste repositório só é parcialmente
  compatível com direct boot: o `HomeKeyService` declara
  a flag, então o Android o vincula com o usuário ainda bloqueado, e o `GuardRevival` também a declara
  (nem esse listener nem [a opção de espera](#a-tecla-de-energia-não-acorda-a-tv-enquanto-o-assistente-de-teclas-está-vinculado)
  ficam ligados em uma instalação comum). A `MainActivity`, a activity que
  responde ao HOME, não a declara. Por isso o segundo comando abaixo imprime
  `PARTIALLY_DIRECT_BOOT_AWARE` para este launcher e não consegue dizer se a tela Início existe antes do
  desbloqueio; em um aparelho sem `FallbackHome`, é o primeiro comando que decide. Verifique os dois
  antes de desativar o launcher original:
  ```sh
  tools/tv.py 'cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME'
  tools/tv.py 'dumpsys package <new.launcher.package> | grep -o "[A-Z_]*DIRECT_BOOT_AWARE"'
  ```
  Se não houver `FallbackHome` no primeiro e nada vier do segundo: mantenha o launcher original ativado e
  defina a tela Início só com `cmd package set-home-activity`. Essa linha não prova que a troca aconteceu: em um
  aparelho cujo launcher original declara uma prioridade HOME, ela pode imprimir `Success` e não mudar nada,
  com o papel de Home já citando o novo launcher enquanto a tela Início ainda abre o original, então leia o resolver
  (`tools/tv.py 'cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME'`).
  Quando ele continua citando o launcher original, o aparelho fica só com o debloat até que uma inicialização
  com o launcher original desativado tenha sido testada exatamente nessa placa - o que não significa que o
  launcher seja inutilizável ali: ele ainda abre pela lista de apps e roda, com a tela Início deixada onde está. As
  duas verificações foram feitas na Thomson 40FG2S14W (Expressluck `nagata`, Android TV 14 `UKNV.260317.001`)
  e as duas alternativas de reserva existem lá, mas essa inicialização não foi testada
  ([notas](devices/thomson-40fg2s14w.md),
  [#1350](https://github.com/Gathin23/cleanyourtv/issues/1350)).
  A inicialização que tira a dúvida precisa ser de verdade: o botão de energia do controle põe a maioria dos
  aparelhos em espera, onde o Android nunca reinicia, então uma troca pode parecer certa por semanas e o
  primeiro `reboot` ou corte de energia na tomada é o que deixa a tela preta, com o usuário 0 preso em
  `BOOTING` (um projetor que por três semanas só despertou da espera rápida,
  [#4478](https://github.com/Gathin23/cleanyourtv/issues/4478),
  [notas](devices/xgimi-z9x-dohko-android14.md)).
- **Travada na animação de inicialização depois da troca de launcher, sem ADB** (JVC LT-43N7115, CVTE
  `TP.SK706S.PC822`, Android 11, [#741](https://github.com/Gathin23/cleanyourtv/discussions/741)): o launcher
  original `com.cvte.tv.launcher.space` foi desativado e um assistente de teclas do controle foi ativado antes
  de uma única reinicialização. Nada foi desinstalado, então tente nesta ordem: espere dez minutos uma vez;
  inicie em modo de segurança (segure Power no controle durante a animação, em muitos aparelhos), que desliga
  os apps adicionados, e então reative o launcher original em Settings > Apps > show system apps
  (Configurações > Apps > mostrar apps do sistema); continue tentando `adb connect <ip>:5555` por alguns
  minutos logo depois de ligar e rode `pm enable com.cvte.tv.launcher.space` e
  `settings put secure enabled_accessibility_services ""` se ela responder (um ponto de acesso do celular com o
  nome e a senha da rede antiga substitui um roteador ausente); limpe a partição de cache pelo menu de
  recovery. Uma restauração de fábrica também funciona, mas apaga tudo, então fica por último.
  O mesmo estado apareceu um passo antes em uma NOVA 32" (CVTE `Hi3751V350`, Android 14, build
  `20241015_034630`): `com.cvte.tv.launcher.space` foi desativado e o FLauncher
  (`me.efesser.flauncher`) definido como Início, e uma queda de energia ocorreu durante a reinicialização que
  teria aplicado as duas coisas. O painel fica no logotipo animado `WISDOM SHARE smart cloud tv`, com o Wi-Fi
  sem nunca subir, o que deixa o `adb connect` acima sem um endereço para alcançar, e as combinações
  que o relato tentou - Power por 30 s, SOURCE e MENU no controle, Power junto com o
  Power do controle, F12/F2/Del/Esc, Shift ou Ctrl mantidos desde a ligação - deixaram tudo igual. O aparelho
  também não tem furo de RESET nem botão SERVICE, e Ctrl+Alt+Del em um teclado USB o reinicia, e foi
  assim que se mostrou que o kernel e a entrada USB estavam vivos. O relato não sabe dizer se o corte
  interrompeu uma inicialização que teria dado certo. Nenhuma combinação de recovery para uma `Hi3751V350` com
  um único botão de energia foi publicada ([#2516](https://github.com/Gathin23/cleanyourtv/issues/2516)), e
  o menu de fábrica pelo qual aquela sessão tinha ativado o ADB - `MENU`, depois `1147`, depois `DEBUG`, como
  [`examples/sankey-smart-tv-hi3751v350/README.md`](examples/sankey-smart-tv-hi3751v350/README.md)
  descreve no mesmo SoC - é desenhado pela TV em funcionamento, então também não é um caminho de volta.
  Não é uma combinação de botões, mas um dono recuperou um aparelho assim pela porta **Ethernet**
  ([#2516](https://github.com/Gathin23/cleanyourtv/issues/2516), uma HQ HQS32NKHM da mesma família de SoC,
  CVTE `Hi3751V352E`, Android 14 SDK 34, launcher original `com.cvte.tv.launcher.brhq`): o `adbd` e a
  interface com fio sobem muito antes de `sys.boot_completed`, então um aparelho travado na animação ainda tem
  a interface com fio transmitindo `DISCOVER` de DHCP e ainda anuncia `_adb._tcp` na 5555 (`adb mdns services`
  o encontra) - falta um endereço ao qual se conectar, não falta shell. Um cabo direto do aparelho para um
  notebook e uma resposta DHCP nesse link lhe dão um endereço: leia o MAC do aparelho em
  `sudo tcpdump -i <en0> -ne 'udp port 67 or udp port 68'`, depois sirva uma única concessão com
  `sudo dnsmasq --interface=<en0> --bind-interfaces --dhcp-authoritative --dhcp-host=<the set's MAC>,169.254.130.100 --dhcp-range=169.254.130.100,169.254.130.199,255.255.0.0,12h --log-dhcp`.
  `adb connect 169.254.130.100:5555` respondeu ali, e `pm enable com.cvte.tv.launcher.brhq` por essa conexão
  deixou a inicialização terminar (`sys.boot_completed=1`) sem menu de recovery, sem abrir a carcaça e sem
  regravar o firmware. É a chave em que o aparelho já confiava que autoriza o shell, então isso alcança um
  aparelho cuja depuração já estava ligada e nada além disso, e o Wi-Fi continua morto nesse estado - ele
  precisa do framework, e por isso o caminho é só com fio. É o que tentar quando a inicialização já está
  travada, não um motivo para considerar mais seguro desativar um launcher CVTE.
  Um segundo dono, na mesma issue, recuperou um aparelho cujo launcher original é
  `com.cvte.tv.launcher.haumea` sem nenhum servidor DHCP: no Linux, `nmcli connection add type
  ethernet ifname <iface> con-name eth0-ll ipv4.method link-local` seguido de
  `nmcli connection up eth0-ll` pôs a interface do notebook em endereçamento link-local,
  `arp-scan -I <iface> --localnet` encontrou o aparelho em um endereço `169.254.x.x`, e
  `adb connect 169.254.10.20:5555` seguido de `adb shell pm enable --user 0 com.cvte.tv.launcher.haumea`
  o trouxe de volta.
  Por isso o prompt mantém o launcher original ativado em placas CVTE sem uma lista testada.
- **Accounts & profiles (Contas e perfis) fica vazio depois que o launcher original é desativado** (TCL
  75C845X2, `G08_4K_GB`, Google TV 14,
  [#304](https://github.com/Gathin23/cleanyourtv/discussions/304)). As contas continuam
  lá (`dumpsys account` as lista); a página fica em `com.google.android.apps.tv.launcherx`, e enquanto
  o launcherx está ativado ele toma a tela Início de volta (`set-home-activity` imprime `Success` e não muda nada, e
  a activity home dele não pode ser desativada pelo shell). Para trocar de perfil: `pm enable --user 0
  com.google.android.apps.tv.launcherx`, troque em Configurações, depois desative-o de novo e defina a tela Início
  por último.
- **Adicionar uma segunda conta Google fecha e volta para a tela Início em vez da tela de conta** (Xiaomi
  TV S Mini LED 65 2025, `MiTV-MOEU0` / `ladybird`, Google TV 14, build
  `UKN1.240806.017.V816.0.26.10.12.1.ULBMIXM` - a quarta unidade que `examples/xiaomi-mitv-moeu0` traz,
  [#4744](https://github.com/Gathin23/cleanyourtv/issues/4744)). Com uma conta já conectada,
  Settings > Accounts & sign-in (Configurações > Contas e login) e depois a linha da conta existente (o
  caminho para "+ Add account") volta para a tela Início, e o logcat tem uma `NullPointerException` em
  `com.android.tv.settings.accounts.SyncStateSwitchPreference.onBindViewHolder`, uma `ImageView` que está
  nula em `SyncStateSwitchPreference.java:67`. `com.android.tv.settings` nunca está em uma lista, e o resto
  da lista deste modelo também não é a causa: a mesma falha voltou com o `setupwraith` reativado,
  com `com.google.android.play.games` reativado e depois de reiniciar. O que muda o resultado é qual app é dono
  da tela Início - `com.android.tv.settings` desenha um fluxo Add account diferente enquanto o launcherx é o dono.
  Então a ida e volta é a da entrada acima: dê a tela Início ao launcherx (`pm enable --user 0
  com.google.android.apps.tv.launcherx`, depois `cmd package set-home-activity
  com.google.android.apps.tv.launcherx/.home.HomeActivity`, já que ele imprime `Success` mas não muda nada
  sozinho), adicione a conta, depois desative o launcherx de novo e devolva a tela Início por último. Só o launcherx:
  neste modelo, reativar o `setupwraith` com o launcherx desligado terminou em uma restauração de fábrica
  (`examples/xiaomi-mitv-moeu0`, "Fourth unit").
- **A busca por voz de uma música ou vídeo diz "Google Assistant is having trouble processing your request"**
  (o Google Assistente está com problemas para processar seu pedido) depois que o launcherx é desativado,
  enquanto comandos de app ("open YouTube") ainda funcionam. Visto em um onn 4K Streaming
  Box (`YOC`, Google TV 14, `URO4.260304.011.B1.15051976`). O Google TV mostra esses resultados na própria
  tela inicial: o Assistente envia `VIEW https://tv.google.com/...` ao launcherx
  (`.gateway.LauncherDeepLink`, depois `.home.HomeActivity` lista os resultados, e escolher um abre o YouTube
  pelo pacote). Com o launcherx desativado não há o que abrir, e o logcat mostra `Failed to execute
  provider.OPEN with status: UNKNOWN_ERROR` em até 100 ms. Duas coisas fazem parecer outro problema:
  logo depois de o launcherx ter rodado, o Assistente continua entregando resultados por um tempo mesmo com ele
  desativado de novo, e a falha só volta depois de reiniciar; e nada na lista de debloat importa - com todos os
  outros pacotes reativados, falha do mesmo jeito. O modo só de apps (Apps only mode, em Settings > Accounts &
  sign-in) não é saída: ele desliga o Assistente. O que funciona: deixar o launcherx ativado (ele então é a
  Home, veja a entrada acima) e abrir este launcher pela fileira de apps dele, onde a busca por voz funciona
  normalmente porque a tela de resultados aparece por cima; ou buscar dentro do YouTube com o microfone na tela
  dele. A comunidade do Projectivy chegou à mesma conclusão (os resultados de voz "need the launcher X search
  results page", ou seja, precisam da página de resultados do launcher X).
- **Todo toque no microfone responde "Sorry, not available in this profile yet"** (desculpe, ainda não
  disponível neste perfil) depois que o launcherx é desativado, visto em uma
  TCL 75Q7CXB (G08, Google TV 14, `UTT2.250416.001 AU02`) com este launcher como Home. O Assistente abre e
  percebe o toque, mas desiste antes de ouvir: o logcat tem `katniss_interactor_KatnissVoiceInteractionUtilsImpl:
  Assistant is not enabled in LauncherX kids mode or privacy mode. Will punt.` Ele lê esse modo do launcherx,
  então com o launcherx desativado não tem como saber e recusa, seja qual for o perfil conectado. Nada na lista
  de debloat está envolvido; `katniss` e `com.google.android.tv.remote.service` estavam ambos ativados. O que
  funciona é o mesmo da entrada acima: launcherx ativado, com este launcher aberto pela fileira dele ou
  alcançado por `stock_home_redirect` (veja `examples/tcl-q7c-google-tv`, "Working alternative").
- **Apertar o microfone não mostra nenhum indicador de escuta**, visto na mesma 75Q7CXB
  antes da entrada acima: cada toque registra `AtvRemote.BleRemoteDevice: HTT session initiated`, então o
  controle envia, depois `AtvRemote.AppOpsDisclosureService: com.google.android.katniss doesn't have access to the
  on-remote mic` e uma linha do `SensorPrivacyService` dizendo que o katniss começou a usar o sensor 1 (o
  microfone). Ligar o acesso ao microfone (Microphone access) nas Configurações da TV (Privacy > Microphone,
  Privacidade > Microfone) trouxe o botão de volta, e ele continuou assim depois de reiniciar. Não julgue por
  `dumpsys sensor_privacy`: aquele aparelho mostrava `state_type=1` para o
  microfone antes e depois, enquanto o botão falhava e enquanto funcionava.
- **O botão de microfone do controle não faz nada, ou abre o Assistente e ele nunca ouve você**, visto em um
  Xiaomi TV Box S 3ª geração (`MiTV-AFMU0`, `twilight`, Google TV 14, `V816.0.7.0.UZFAABX`). Dois
  pacotes precisam ficar ativados, e reativar só um deles é o que torna isso difícil de
  diagnosticar: `com.google.android.katniss` é o próprio Assistente, e
  `com.google.android.tv.remote.service` é a ponte do Google TV para o controle físico, que
  transporta o microfone Bluetooth do controle. Com os dois desativados, o botão não faz nada. Com só
  o `katniss` de volta, o Assistente abre, assume o `AudioRecord` (`inputSource 6`, VOICE_RECOGNITION) e
  grava silêncio, porque o áudio nunca sai do controle. `pm enable` nos dois restaura o
  botão sem reiniciar (rode `pm enable` uma vez por pacote). Para distinguir as duas falhas: `dumpsys package
  com.google.android.katniss | grep enabled` e o mesmo para `tv.remote.service` (`enabled=3` é
  desativado), depois `logcat -d | grep AudioRecord` logo após apertar o botão: uma sessão que
  abre e fecha sem reconhecimento é a ponte faltando, não um Assistente quebrado. A lista do AFMU0
  agora mantém os dois; entre as listas que ainda desativam `com.google.android.tv.remote.service` estão
  `liberton-ltv-24h01at`, `panavox-google-tv`, `rca-ai-pont`, `sharp-aquos-tve21f`,
  `sony-bravia-4k-gb-us`, `sony-xbr-65x900f`, `sony-xbr-x900e`, `tcl-32s5k`, `tcl-40s5400a`,
  `tcl-55s470g`, `tcl-65ep640`, `tcl-beyondtv2-android-11`, `tcl-g09-google-tv`,
  `xgimi-horizon-s-pro`, `xgimi-mogo-3-pro`, `xgimi-mogo-4`, `xiaomi-mi-box-3` e
  `xiaomi-mi-box-s`, e `grep -l '^com.google.android.tv.remote.service' examples/*/debloat*.txt`
  imprime o conjunto atual, incluindo as pastas que trazem uma segunda lista ao lado do `debloat.txt`. Essas
  TVs não foram testadas quanto a isso, mas qualquer uma cujo controle tenha microfone pode mostrar o mesmo
  sintoma. A lista G10 já foi testada pelo outro lado: em uma
  43T6C (G10, Realtek, build `STT2.230203.001`), um toque no microfone com `com.google.android.tv.remote.service`
  desativado registra `Unable to start service Intent { act=...AtvSearchAssistantService ... } U=0: not found`
  — esse serviço vive no pacote — e reativar só ele, com todas as outras linhas aplicadas, trouxe
  o botão de volta, então `tcl-g10-google-tv` agora o mantém. Um Mi Box S 2ª geração (`MiTV-AFKR0`, `jaws`,
  Android 11, `RTT0.211222.001.774`) relatou a mesma falha pelo outro lado
  ([#1441](https://github.com/Gathin23/cleanyourtv/issues/1441)): com
  `com.google.android.tv.remote.service` desativado e o `katniss` reativado, o Assistente abria, mas o
  microfone do controle físico e a busca por voz do YouTube não recebiam áudio, o logcat mostrava que
  `AtvSearchAssistantService` e `IAtvAudioProviderService` não conseguiam iniciar e o AudioFlinger com
  `framesRead=0`, e `pm enable --user 0 com.google.android.tv.remote.service` iniciou os dois, depois do que a
  entrada de voz funcionou no Assistente e no YouTube. A lista própria desse box mantém o pacote; a lista que o
  havia desativado era de quem fez o relato.
- **O botão de voz do controle para de funcionar depois que o pacote dono da tela Início é instalado ou atualizado,
  e volta depois de uma reinicialização** ([#1869](https://github.com/Gathin23/cleanyourtv/issues/1869), uma TCL
  BeyondTV2, placa `rtd285o`, Android TV 11, `PPR1.180610.011`/`AR05`, mesmo modelo e build de
  `examples/tcl-beyondtv2-android-11/`). Nesta build o botão é do firmware, não do Assistente:
  `KEYCODE_SEARCH` (84) leva o sistema à activity que é dona da tela Início, que clica no próprio botão de voz,
  então só a `ACTION_ASSIST` disparada ali grava - uma em segundo plano é recusada com
  `Recording audio is not allowed for this invocation on R.`. Instalar ou atualizar esse pacote, inclusive uma
  recompilação sobre uma chave de assinatura diferente, deixa esse roteamento desatualizado: todo toque é
  negado até a TV reiniciar, e aí 3 de 3 toques gravaram com um fluxo mono de 16 kHz e nenhuma recusa. Reinicie
  uma vez antes de julgar o botão, e não considere reinstalar o launcher como correção - trocar qual launcher
  é dono da tela Início não é o que quebra isso, `cmd package set-home-activity` nos dois sentidos gravou normalmente.
  Se o botão já estava morto antes disso, verifique primeiro `com.google.android.katniss`: as listas que
  desligam a voz, `tcl-beyondtv2-android-11` entre elas, o desativam de propósito. `input keyevent 84` passa
  por esse caminho do firmware e não pelo do launcher (veja "Assistente de acessibilidade ativado, mas o botão do controle não faz nada" abaixo), então o botão físico é o único teste.
- **Transmitir de um celular falha com "Untrusted device" (dispositivo não confiável) depois que o setupwraith
  é desativado**, visto em um Chromecast with Google TV HD (`boreal`) com Google TV 14 build UTTC.250917.004, a
  build em que a lista `examples/google-chromecast-gtv-4k/` foi feita. O YouTube no celular diz "Untrusted device.
  ... couldn't be verified", e o logcat repete `cast_ClientAuthCredsProvisioning: Loading factory
  credentials for 1P device`, `Failed to find provider info for ...CastInfoProvider` e
  `cast_shell: No private key, hence empty signature`. O receptor Cast
  (`com.google.android.apps.mediashell`) carrega as credenciais de fábrica do dispositivo de um content provider
  dentro do setupwraith (`...tv.setupwraith.libs.castinfo.CastInfoProvider`), então desativar o assistente de
  configuração leva as credenciais junto. Reative-o e em até um minuto o log mostra
  `SetupWraith|CastInfoProvider: querying cast infos` e `Created singleton instance of
  ClientAuthSigner`, e a transmissão funciona. Se o launcherx estiver desativado, ative-o antes do setupwraith e
  mantenha-o ativado até o setupwraith estar desligado de novo, inclusive na sequência após cada inicialização
  abaixo: com o setupwraith ligado e o launcherx desligado, a tela Início resolve para a `.RecoveryActivity` do
  setupwraith, e uma reinicialização nesse estado terminou em
  uma restauração de fábrica em uma Xiaomi MiTV-MOEU0 ([#3578](https://github.com/Gathin23/cleanyourtv/issues/3578)).
  Antes de atribuir o problema de transmissão ao setupwraith, verifique o congelador de apps em cache (abaixo):
  naquele aparelho o receptor carregou as chaves sem o setupwraith. Você não pode manter o provider e abrir mão
  só da Home: `pm disable-user` em `setupwraith/.RecoveryActivity` é recusado com `SecurityException: Shell
  cannot change component state`. Então, ou faça o debloat sem o setupwraith e o launcherx (para o 4K:
  [`debloat-keep-cast.txt`](../../examples/google-chromecast-gtv-4k/debloat-keep-cast.txt)), ou reative o
  setupwraith após cada inicialização, espere o `ClientAuthSigner` e desative-o de novo: o receptor mantém
  as credenciais na memória, então a transmissão sobrevive até a próxima reinicialização - e só nesse processo.
  `am force-stop com.google.android.apps.mediashell`, seguido da volta do receptor, imprime
  `Retry loading factory credentials` e `No private key, hence empty signature` de novo, então qualquer coisa
  que o reinicie (uma falha, um force-stop, uma atualização) precisa da mesma sequência. Reativar o
  assistente de configuração nem sempre basta depois de reiniciar: em um Chromecast with Google TV 4K (`sabrina`,
  UTTC.250917.004), nenhuma linha `ClientAuthSigner` apareceu em 3 minutos e os celulares nem listavam o
  aparelho. Em vez disso, reinicie o receptor com o setupwraith ativado: `pm enable
  com.google.android.tungsten.setupwraith`, `logcat -c`, depois `am crash $(pidof
  com.google.android.apps.mediashell)`. O sistema inicia o receptor de novo com um pid novo, e `Created
  singleton instance of ClientAuthSigner` aparece em segundos. Derrube-o pelo pid: `am crash
  com.google.android.apps.mediashell`, com o nome do pacote, atingiu um dos processos auxiliares do receptor
  (`:privileged_process1`, visto no `sabrina` UTTC.250917.004) e deixou o próprio receptor rodando com
  o pid antigo, então o pid precisa mudar depois da queda. Antes de confiar nessa linha, verifique se o pid (`pidof
  com.google.android.apps.mediashell`) continua o mesmo 30 s depois, então `pm disable-user --user 0
  com.google.android.tungsten.setupwraith`; sem nenhuma linha `No private key` depois disso, a transmissão funciona
  ([#2615](https://github.com/Gathin23/cleanyourtv/issues/2615)). Não o reinicie com `am force-stop`
  mais `am start-foreground-service -n com.google.android.apps.mediashell/.CastReceiverService`: iniciado
  assim, o receptor nunca chama `startForeground()`, o Android o encerra depois de 30 s
  (`ForegroundServiceDidNotStartInTimeException`), e a cópia que volta quando o setupwraith está desligado
  não tem credenciais, embora a encerrada tivesse registrado a linha do signer. `am kill` o deixa rodando
  com o mesmo pid. Relatado no hardware Chromecast
  do próprio Google (`boreal`) e, com as mesmas linhas de log, em um Google TV Streamer
  (`kirkwood`, `UTTK.260317.003`), onde o `CastInfoProvider` também vive dentro do APK do
  setupwraith; a lista do Xiaomi Mi Box S 2ª geração diz que transmitir de um Pixel ainda funciona lá com
  o setupwraith desligado. Uma TCL 65Q7CX1 (G08, Google TV 14, `UTT2.250416.001 AU02`) também transmite com ele
  desligado: o receptor dela assina com `jni_client_auth_creds_mediadrm` (`examples/tcl-q7c-google-tv`, oitava
  unidade).
  Em um Google TV Streamer, a falta do provider também leva junto o controle do aparelho pelo **app Google
  Home**, e isso acontece a cada reinicialização, não só quando alguém transmite: o receptor continua de pé
  e o aparelho ainda anuncia `_googlecast._tcp` com o próprio nome, mas o app Home o lista como
  sem resposta, e o receptor registra o mesmo `Failed to find provider info for
  ...CastInfoProvider` na inicialização que quebrou isso ([#2991](https://github.com/Gathin23/cleanyourtv/issues/2991)).
  Ali, em um aparelho recém-reiniciado com o assistente de configuração desativado, `pm enable
  com.google.android.tungsten.setupwraith` e `am force-stop com.google.android.apps.mediashell`,
  seguidos de cerca de 45 s para o receptor reiniciado não registrar erro de provider, devolveram o controle, e
  `pm disable-user --user 0 com.google.android.tungsten.setupwraith` depois disso o manteve naquela inicialização:
  as credenciais vivem no processo do receptor, então o que quebra é a reinicialização seguinte. O simples
  `pm disable` é recusado para este pacote; `pm disable-user --user 0` é a forma que funciona, e a
  que as listas usam.
- **A transmissão some embora o receptor Cast continue rodando**, visto em uma TCL 75QM751G (QM7,
  Google TV 14) depois da lista dela, e a mesma conclusão de que "estar vivo não é estar visível" em uma TCL
  BeyondTV2 (Android TV 9, R851T02 V660) na mesma conversa. Celulares e um PC param de ver a TV,
  `com.google.android.apps.mediashell` está de pé e escutando em 8008/8009, e não há nenhuma
  linha `No private key` ou `CastInfoProvider` — portanto não é o caso do setupwraith acima, e
  reativar o setupwraith não ajuda. Verifique a descoberta em vez do processo:
  `tools/tv.py "logcat -d -s cast_shell | grep -E 'Done announcing|responses sent'"` e
  `tools/tv.py "dumpsys activity service com.google.android.apps.mediashell | grep WargService"`.
  Um receptor que está se anunciando registra `MdnsAppFilter: Done announcing.`,
  `responses sent in 60 seconds: N` e `Gcm.Register.Success=2`, com o `WargService` de pé. Se isso
  falta enquanto o processo vive, o receptor está travado: o relato da QM7 viu as conexões dele paradas
  em `CLOSE_WAIT` na 8009 com dados não lidos. `tools/tv.py "am force-stop
  com.google.android.apps.mediashell"` o reinicia (a TV o inicia de novo sob demanda), e
  o anúncio voltou em segundos, sem reiniciar a TV. Notas do aparelho:
  [TCL 75QM751G](devices/tcl-75qm751g-qm7.md).
  No Android 14 o receptor pode estar congelado, e não travado: com o launcherx desativado, nada o mantém
  acima do estado em cache, e o congelador de apps em cache o para alguns minutos depois de cada despertar. Uma
  TCL Smart TV Pro (`G08_4K_US`, `UTT2.250416.001 AU16`) mostrava `isFrozen=true` e `curProcState=19` em
  `tools/tv.py "dumpsys activity processes | grep -A3 mediashell"`, e `ActivityManager: freezing <pid>
  com.google.android.apps.mediashell` no `logcat` a cada dois ou três minutos, com a mesma descoberta lenta e
  ausente e, uma vez, os sockets `CLOSE_WAIT` na 8009. Um force-stop só ajuda até o próximo
  congelamento. O que dura é um app sempre em execução vincular o receptor: ali, o app Home vinculando
  `com.google.android.apps.mediashell/.CastReceiverService` (action `com.google.cast.action.BIND`, com
  o pacote no `<queries>` dele) o moveu para `vis` com `(service)` em
  `tools/tv.py "dumpsys activity oom | grep -A1 mediashell"`, e ele não congelou desde então. O launcher deste
  repositório não faz isso hoje. Que o congelamento cause a perda da descoberta é inferido de os dois
  aparecerem juntos, não comprovado: se `isFrozen=true` não estiver lá, o receptor está travado, como acima.
  [As notas da G08 US](examples/tcl-g08-us-google-tv/README.md#quarta-unidade-cast-e-o-freezer).
  Sem mudar o launcher, desligar o congelador funciona pelo shell: em uma Xiaomi TV S Mini LED 65 2025
  (MiTV-MOEU0, `V816.0.26.10.12.1.ULBMIXM`), os celulares perdiam a TV com as mesmas linhas `freezing <pid>` e a
  8009 sem responder, e `tools/tv.py "settings put global cached_apps_freezer disabled"` seguido de uma
  reinicialização deixou o receptor em `isFrozen=false` com 8008 e 8009 abertas, e a transmissão voltou a
  funcionar. É a chave "Suspend execution for cached apps" (Suspender execução de apps em cache) das Opções do
  desenvolvedor, ela vale para todo app em cache, não só o receptor, e
  `device_default` a desfaz ([a lista da MOEU0](../../examples/xiaomi-mitv-moeu0/debloat.txt), quarta unidade).
- **Os celulares param de listar a TV, e o receptor Cast nunca abre 8008/8009, depois de uma atualização beta do
  Google Play Services**, visto em uma Philips 65OLED718/12 (Philips Google TV TA1, `UKN2.241117.001/3000518`) no
  mesmo dia do debloat, então a lista parecia culpada e não era. `com.google.android.apps.mediashell` roda com
  `CastReceiverService` em primeiro plano, mas nada escuta em 8008/8009, a TV não responde a uma consulta mDNS
  por `_googlecast._tcp`, e o log do receptor para em `cast_CastReceiverService: Attempting to connect
  to CastAuth gmscore module...`, seguido de `cast_LocalGrpcAuthService: CastReceiver not initialized yet.` em
  intervalos crescentes. O Google Play Services responde com `ProviderHelper: Unknown dynamite feature
  cast_tv_dynamite`: a build instalada não tem módulo Cast para TV. Ali era a beta 26.50.31, instalada
  sozinha naquela manhã porque a conta Google do dono estava inscrita na beta do Play Services (a Play Store
  mostra o app com o título "Google Play services (Beta)"). Reativar todos os pacotes da lista, desligar o
  assistente de teclas e pôr o DNS privado em automático não mudou nada. Sair da beta em
  https://play.google.com/apps/testing/com.google.android.gms com essa conta, depois Play Store > Google Play
  Services > Desinstalar (só as atualizações; o aparelho voltou para a 25.22.34) e uma reinicialização trouxeram
  8008/8009 e a descoberta de volta, e o Cast continuou de pé com a lista inteira aplicada de novo. Verifique a
  versão antes de culpar uma lista: `tools/tv.py "dumpsys package com.google.android.gms | grep -m1 versionName"`.
  Enquanto investiga, não use `am force-stop` nem `pm clear` no receptor: naquele aparelho os dois o deixaram com
  `stopped=true` em `dumpsys
  package`, um pacote parado não recebe `BOOT_COMPLETED`, e ele não iniciou de novo nem depois de reiniciar, ao
  contrário do caso da TCL acima, em que a TV o iniciava sob demanda. Abrir uma vez a tela de configurações dele,
  `tools/tv.py "am
  start -n com.google.android.apps.mediashell/.settings.CastSettingsActivity"`, limpou o estado parado
  ([as notas da TA1](examples/philips-google-tv-ta1/README.md)).
- **O Video & TV SideView não registra a TV, então o controle pela rede não funciona**, visto em uma
  Sony 2015 do mercado chinês (KD-55X8000C, `SVP-DTV15`, Android TV 7.0, build
  `SVP4KDTV15_CN-user 7.0 NRD91N.S47 5.465`,
  [#4752](https://github.com/Gathin23/cleanyourtv/issues/4752)). Nesse firmware só a 52323 (IRCC)
  aceita conexão: a porta 80 continua fechada antes e depois de um ciclo de energia a frio, e o app não consegue
  registrar a TV nem por descoberta automática nem digitando o endereço. Restaurar pacotes descarta o debloat
  como causa até onde é possível: trazer de volta os quatro pacotes DLNA de que a descoberta de transmissão precisa
  (`com.sony.huey.dlna.module`, `com.sony.huey.dlna.renderersettings`, `com.sonyericsson.dlna`,
  `com.sonyericsson.dlna.dtcpplayer`) e reativar `com.google.android.tv.remote.service` não mudou
  nada, e `com.sony.dtv.webapi` é mantido pela lista desse aparelho. Verifique as duas portas a partir de um
  computador na mesma rede antes de gastar uma restauração com isso: um aparelho que responde na 52323 e não na
  80 não tem controle pela rede a recuperar reativando pacotes.
- **A TV sai do Wi-Fi a cada minuto logo depois da instalação**, visto no Google TV 14 (Xiaomi
  MiTV-MZTU0): a mesma `.RecoveryActivity` do setupwraith tomou a tela Início e o system_server entrou em loop de
  falhas com ela. O script de instalação agora inicia o novo launcher antes de desativar o original, define a
  preferência de home por último (o Android a descarta sempre que o conjunto de apps HOME muda), depois verifica
  para onde a tela Início resolve e reativa o launcher original se não for o novo. Desative o setupwraith como
  acima. Para confirmar que é este bug: `logcat -b crash` mostra `FATAL EXCEPTION IN SYSTEM PROCESS:
  android.display`, e o log principal mostra `setupwraith/.RecoveryActivity` sendo iniciada a cada
  200 ms mais ou menos. Em um Google TV Streamer (`kirkwood`, `UTTK.260317.003`) o mesmo loop veio com uma
  assinatura própria - `IllegalArgumentException: positionChildAt: container=Task=... is not a child of
  container=Task=1 current parent=null` em `WindowContainer.positionChildAt` /
  `Task.moveToBack` / `TransitionController.tryStartCollectFromQueue` - e se repetia mais ou menos a cada
  47 s, com cada ciclo derrubando também o setupwraith e a SystemUI com `DeadSystemException`. Se você
  já está no loop:
  `tools/tv.py 'pm enable --user 0 com.google.android.apps.tv.launcherx'`.
- **`theme.sh` falha com "couldn't create file: Permission denied"**, visto na TCL G07 (Android 11): o
  shell não está no grupo que pode gravar em `Android/data`. O `theme.sh` prepara os arquivos em
  `/data/local/tmp` e os grava pelo `ThemeProvider` do launcher, que os cria como o
  launcher; `cp` é só a alternativa para um launcher instalado antes de esse provider existir: rode
  `launcher/build-and-install.sh` uma vez e envie o tema de novo.
- **O envio de um tema imprime "is on the TV" e nada muda**, visto no Android 14: ali o shell *consegue* gravar
  em `Android/data`, então o `cp` funcionou - mas o arquivo criado pertencia ao shell (`ls -ln` mostra
  `2000 1078` em vez do uid do launcher) e o launcher registrou `W TvHome.Config: ignoring
  .../config.json: open failed: EACCES (Permission denied)`. Sobrescrever um arquivo que o próprio launcher gravou
  mantém o dono, então isso só afetava arquivos que ainda não existiam: parecia certo em um aparelho que já
  tinha recebido um tema e não fazia nada em uma instalação nova ou logo após reinstalar. O `theme.sh` agora
  remove a cópia do shell e grava primeiro pelo `ThemeProvider` (o provider não consegue truncar um arquivo que
  pertence ao shell); em um checkout mais antigo, enviar o tema de novo depois que o
  `launcher/build-and-install.sh` tiver gravado os arquivos uma vez também corrige a propriedade. A pasta
  `wallpapers/` passou pelo mesmo, visto em uma Vestel
  BODRUM (Android 14, `UKNV.260428.001`): o `theme.sh` a criava com `mkdir`, então ela pertencia ao shell
  (`drwxrws--- shell ext_data_rw`) e o provider recebia EACCES ao gravar as imagens nela, enquanto a
  configuração ainda chegava. O `theme.sh` agora deixa essa pasta para o provider. Um aparelho que já tem uma
  criada por um checkout mais antigo precisa que ela seja removida uma vez (está vazia); depois envie o tema de
  novo: `tools/tv.py 'rmdir /sdcard/Android/data/com.gathin.tvhome/files/wallpapers'`.
- **O Google TV volta depois de alguns toques no controle**, visto na XGIMI (MoGo 3 Pro, Google TV 14). Os
  botões de app do controle (YouTube, Netflix, Prime Video), o botão programável, o botão de perfil e o de energia
  enviam teclas F que o sistema entrega a `com.xgimi.xrmservice/.XgimiGlobalKeyBroadcast` como teclas globais
  (`tools/tv.py 'dumpsys window' | grep -A40 mKeyMapping` as lista). Esse receptor roda
  `pm enable com.google.android.apps.tv.launcherx` a cada uma delas, então o launcher original toma a tela Início de
  volta. As teclas listadas em `app_keys` são capturadas pelos serviços de teclas antes do despacho de teclas
  globais, então o receptor da XGIMI nunca as vê: `examples/xgimi-mogo-3-pro` lista os botões de app. O de energia
  (F11) não pode ser assumido, porque o tratamento de suspensão e do menu de energia precisa de permissões de
  sistema. Para esse, rode com `HOME_KEY_SERVICE=1` e defina
  `stock_home_redirect` como `com.google.android.apps.tv.launcherx`: se ele voltar, a tela inicial dele é mandada
  direto de volta para cá, e `tools/disable.sh` com a lista o desativa de novo.
- **Sem teclado na tela** depois de trocar de launcher, visto na Xiaomi: o método de entrada padrão
  apontava para um teclado Baidu que não está instalado. Correção:
  `tools/tv.py 'ime set com.google.android.inputmethod.latin/com.android.inputmethod.latin.LatinIME'`
- **Launchers de terceiros** muitas vezes cobram pelo básico, como um papel de parede personalizado. É por isso
  que este repositório tem o seu próprio.
- **Fuso horário errado, relógio com 30 ou 60 minutos de diferença**, visto na Xiaomi no Irã: a TV escolheu um
  fuso vizinho, e firmwares mais antigos trazem dados de fuso horário de antes de o Irã abandonar o horário de
  verão em 2022 (no Android 10 e mais novos, verifique com
  `tools/tv.py 'cat /apex/com.android.tzdata/etc/tz/tz_version'`). Defina o fuso você mesmo:
  `tools/tv.py 'settings put global auto_time_zone 0; cmd alarm set-timezone Asia/Tehran'`.
  Se o relógio depois adiantar uma hora na primavera, um deslocamento fixo o mantém certo:
  `tools/tv.py 'cmd alarm set-timezone GMT+03:30'`. O mesmo vale para qualquer país cujas regras
  mudaram depois que o firmware foi compilado.
- **O indicador de rede diz "Wi-Fi" em vez do nome da rede** depois de `pm clear com.gathin.tvhome`
  ou de uma reinstalação do zero: limpar os dados do launcher também remove a permissão de localização de que o
  Android 10 precisa para ler o SSID. `pm grant com.gathin.tvhome android.permission.ACCESS_FINE_LOCATION`
  (o script de instalação faz isso).
- **A tela Início é "Select a Home app"** (selecione um app de Home) depois de `tools/restore.sh` seguido de reaplicar
  uma lista: desativar um pacote que também reivindica o HOME (PatchWall na Xiaomi) faz o Android descartar o
  padrão. O script de instalação agora escolhe sozinho o launcher original conhecido entre os candidatos; caso
  contrário, escolha um na TV ou passe `STOCK_LAUNCHER=<package>`.
- **A tela Início funciona depois da instalação, e um toque posterior em Home abre o seletor do Android com FACTORY
  MENU nele**, visto em uma Hisense HiSmartTV A4 (`xiaoyushan-sa`, Android TV 9, `PTMR.190127.037` /
  `02.00.00.01`). O `launcher/build-and-install.sh` desativou `com.google.android.tvlauncher`, definiu o novo
  launcher como Início e leu de volta, e o primeiro toque em Home o abriu. Alguns segundos depois, o logcat disse
  `Result set changed, dropping preferred activity for Intent { act=android.intent.action.MAIN
  cat=[android.intent.category.HOME,android.intent.category.DEFAULT] }`, `dumpsys package preferred` mostrou
  a entrada do novo launcher com `mAlways=false`, e o toque seguinte em Home abriu
  `android/com.android.internal.app.ResolverActivity`. `com.hisense.uifac/.FacRootMenu` reivindica o HOME nesta
  build, e o PackageManager da Hisense o remove de algumas consultas de HOME e não de outras (logcat
  `[wangbin40]Hisense removing factory`), então o conjunto de apps Home com que o Android compara o padrão vive
  mudando, e o Android joga o padrão fora a cada vez. Defini-lo de novo com `cmd package
  set-home-activity` durou até o próximo toque em Home. Não escolha nada nesse seletor: ele oferece o
  menu de fábrica, e as regras de segurança dizem para nunca abrir um. O que funciona nesse aparelho é manter o
  launcher original, que ganha a tela Início pela prioridade e não precisa de padrão:
  `TV_HOST=<tv ip> tools/tv.py 'pm enable --user 0 com.google.android.tvlauncher'`, depois uma build com
  `stock_home_redirect` definido como `com.google.android.tvlauncher` e `home_long_press_home` true em
  `launcher/app/src/main/res/values/config.xml`, instalada com
  `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 TV_HOST=<tv ip> launcher/build-and-install.sh`. Essa execução termina com
  `Home resolves to com.google.android.tvlauncher/.MainActivity, not to the new launcher` e sai antes da etapa
  do assistente, então o `HomeKeyService` precisa ser ligado do jeito que essa etapa faz
  (`enabled_accessibility_services`, depois `accessibility_enabled 1`); `dumpsys accessibility` então o lista
  como vinculado. O botão Início real abre o novo launcher na hora, ele continua sendo a tela Início depois de reiniciar, e
  o botão Input do controle mantém o painel de entradas do launcher original. O preço é o do filtro de teclas: uma
  tecla de Volume mantida avança um passo por toque. Sem `home_long_press_home`, o assistente deixa o Android
  tratar a tela Início e abre o launcher depois, e o Android 9 segura a abertura de apps por 5 segundos após um toque em
  Home, então a home original aparece por esse tempo antes.
- **O `tools/restore.sh` deixa desligados os pacotes que um lote anterior desativou, depois que a TV mudou de
  endereço no meio da limpeza.** O registro de recuperação é um arquivo por lista e endereço
  (`~/.cleanyourtv/recovery-<address>-<list hash>.json`), então uma nova concessão DHCP - uma reinicialização do
  roteador, ou o esquecer e reconectar do Wi-Fi que a própria etapa do setupwraith pede - faz a próxima
  execução do `tools/disable.sh` não encontrar registro e gravar um novo a partir de uma TV que já está
  parcialmente limpa: todos os pacotes que os lotes anteriores desativaram entram nele como "already disabled,
  left alone by undo" (já desativados, deixados como estão ao desfazer), e desfazer no novo endereço os deixa
  desligados. O `tools/disable.sh` agora avisa isso no stderr, cita
  o registro no endereço antigo e os pacotes em que os dois divergem. Rode o `tools/restore.sh` no
  endereço antigo primeiro, ou mova esse registro para o nome do novo endereço quando tiver certeza de que é este
  aparelho e não um segundo, limpo com a mesma lista ([#2139](https://github.com/Gathin23/cleanyourtv/issues/2139)).
- **O Stremio falha em todo stream com `ConnectException: Failed to connect to /127.0.0.1:11470`**,
  e só Force stop (Forçar parada) o traz de volta, até a próxima reinicialização. Isso não é o debloat. É uma
  regressão do Stremio na 1.11 ([stremio-bugs#2866](https://github.com/Stremio/stremio-bugs/issues/2866)):
  `startServer()` só roda quando o ciclo de vida está pelo menos em STARTED, então um processo que o Android
  acordou em segundo plano nunca inicia o servidor local, e abrir o app reaproveita esse processo. Em uma TV,
  quem o acorda é o próprio `BootReceiver` do Stremio atualizando os canais da tela inicial, então acontece a cada
  inicialização. Sair do app e reabrir não ajuda (mesmo pid); qualquer processo novo ajuda, inclusive com
  `am kill`. Impedir que o processo acordado na inicialização permaneça resolve de vez:
  `tools/tv.py 'cmd appops set com.stremio.one RUN_ANY_IN_BACKGROUND ignore; cmd appops write-settings'`.
  O segundo comando não é opcional: os app-ops são gravados em disco com atraso, e em um aparelho Vestel shandao
  a op tinha voltado a `allow` depois da reinicialização seguinte sem ele, o que parece exatamente que o
  contorno não funciona. Um app iniciado em primeiro plano não é afetado, e o efeito colateral, de que
  os canais da tela inicial só se atualizam com o Stremio aberto, não custa nada já que as fileiras de
  recomendações estão desativadas de qualquer forma.
- **Um app que você mantém roda em segundo plano após cada inicialização, ou fica na memória com um serviço em
  primeiro plano**, visto com apps de streaming em uma Noblex NoblexTV (`shinjuku`, Android TV 11,
  `RTO9.230812.001`) e uma Tornado 65UA1400E (Android TV 11, `RTM5.220609.106`), e com o TvSettings em uma
  [TCL G09](examples/tcl-g09-google-tv/README.md) (Google TV 12). No Android 9 e mais novos, o pacote pode
  continuar instalado e ainda assim ser impedido de rodar em segundo plano, a mesma correção do Stremio acima e
  salva com `write-settings` pelo mesmo motivo:
  `tools/tv.py 'cmd appops set <package> RUN_ANY_IN_BACKGROUND ignore; cmd appops write-settings'`. O app
  ainda abre e reproduz na tela. Quando sai da tela, o Android segura os jobs e alarmes dele, tira
  os serviços em primeiro plano e, se o app tem como alvo o Android 8 ou mais novo, recusa a inicialização dos
  serviços em segundo plano. Os canais da tela inicial e os recursos de push então só se atualizam com ele aberto,
  e um app de música perde o serviço em primeiro plano que o mantém tocando quando você sai dele. A op não impede o
  receptor de boot, então o app ainda inicia a cada inicialização e depois cai para cache, e um que abre a própria
  tela na inicialização, como o app waipu no [waipu.tv Stick](devices/waipu-tv-stick.md), continua abrindo.
  O Android aceita a op sem erro, mas ainda roda os jobs e alarmes de um pacote cujo uid seja
  menor que 10000 (`tools/tv.py 'pm list packages -U <package>'`), de um persistente
  (`tools/tv.py 'dumpsys package <package>' | grep PERSISTENT`) e de um na lista de permissões do Doze
  (`tools/tv.py 'dumpsys deviceidle whitelist'`, que só lê a lista quando nada vem depois), então
  verifique isso primeiro. Para desfazer:
  `tools/tv.py 'cmd appops set <package> RUN_ANY_IN_BACKGROUND allow; cmd appops write-settings'`.
  Quando o custo é um serviço em primeiro plano que o app não tem motivo para manter, como na G09
  (`tools/tv.py 'dumpsys activity services <package>'` mostra `isForeground=true` muito depois de o app ter sido
  aberto pela última vez), tire só o primeiro plano:
  `tools/tv.py 'cmd appops set <package> START_FOREGROUND ignore; cmd appops write-settings'`. O Android só
  lê essa op quando o app pede o primeiro plano, então um serviço que já está em primeiro plano continua
  ali até a próxima vez que iniciar: reinicie com `tools/tv.py --reboot`, depois verifique
  `tools/tv.py 'dumpsys activity services <package>'` de novo, que não deve mais mostrar `isForeground=true`.
  Daí em diante o serviço roda como um comum, que o Android pode recuperar. Use `ignore`, nunca `deny`:
  com `deny`, o pedido de primeiro plano do app lança uma `SecurityException`, que derruba um app que
  não a espera. Não mexa nos serviços de controle remoto, teclado, transmissão e entrada. Para desfazer:
  `tools/tv.py 'cmd appops set <package> START_FOREGROUND allow; cmd appops write-settings'`.
  Os buckets de espera de apps (`am set-standby-bucket`) não fazem nada de útil em uma TV: seja qual for o valor
  definido, o Android mantém um app do sistema com uid menor que 10000 em `exempted` e um sem activity `LAUNCHER`
  no estilo de celular em nada menor que `active`, e trata uma TV ligada na tomada como se estivesse carregando
  (`tools/tv.py 'dumpsys alarm' | grep Parole` mostra `App Standby Parole: true` em um Chromecast with Google
  TV 4K, `sabrina`, `UTTC.250917.004`), o que suspende os limites de bucket para alarmes e para todo job fora de
  `restricted`, um bucket que o app deixa na próxima vez que é aberto.
  `tools/tv.py 'am get-standby-bucket <package>'` só lê o bucket (5 é exempted, 10 é active), e
  `tools/tv.py 'am set-standby-bucket <package> active'` devolve um que tenha sido definido.
- **Todos os pacotes de um lote aparecem ativados de novo após a reinicialização que o segue**, visto em uma
  Hisense HiSmartTV A4 (xiaoyushan, Android TV 11, `RTT2.221108.001` / `00.00.01.18`). Parece um firmware
  que redefine a lista a cada inicialização, mas é o momento da reinicialização. O Android grava o estado dos
  pacotes em disco cerca de dez segundos após uma mudança (`WRITE_SETTINGS_DELAY` do AOSP). Um `tools/tv.py reboot`
  enviado logo depois do `tools/disable.sh` veio antes dessa gravação, então a TV iniciou com o estado antigo.
  `dumpsys package <name>` mostrava `enabled=0` (padrão) para todos os pacotes, e `pm list packages -d`
  vinha vazio. O mesmo pacote desativado, com 12 segundos de espera e só então a reinicialização, ficou em
  `enabled=3` (disabled-user), e o mesmo valeu para todos os lotes aplicados assim. Espere 15 segundos após o
  último comando `pm` antes de reiniciar, a mesma espera que as listas testadas já descrevem entre lotes. É o
  equivalente, para o estado dos pacotes, da gravação atrasada dos app-ops acima. Um `sync` antes de reiniciar não
  substitui a espera: em uma A4 com Android TV 9 (`PTMR.190127.037` / `02.00.00.01`), o `sync` e a reinicialização
  que `tools/tv.py --reboot` envia, alguns segundos depois do `tools/disable.sh`, trouxeram de volta os quatro
  pacotes do lote, e o mesmo lote com 25 segundos continuou desativado. Uma TCL G10 (`G10_4K_GB_NF_32BIT`,
  Android 12, `STT2.230203.001`) precisou de ainda mais tempo: uma reinicialização enviada alguns segundos após as
  mudanças do pm perdeu todos os pacotes, e as mesmas mudanças sobreviveram quando se deixaram cerca de 90
  segundos antes de reiniciar
  ([#5062](https://github.com/Gathin23/cleanyourtv/issues/5062)). O `sync` descarrega o que já está a
  caminho do disco, e o Android ainda não gravou o estado dos pacotes.
- **Uma atualização de firmware desfaz a limpeza sem avisar.** A atualização é instalada por cima do sistema
  já limpo, então todos os pacotes da lista voltam a ficar ativados, a tela Início volta para o launcher original e
  aparecem novos apps pré-instalados que nenhuma lista menciona. `tools/venv/bin/python -I tools/check.py <list>`
  relata os dois primeiros casos e sai com 1; `--fix` os desativa de novo e devolve a tela Início ao launcher. Os novos
  pré-instalados ele não tem como conhecer, então depois de uma atualização grande compare uma vez, à mão, a
  saída de `tools/tv.py 'pm list packages'` com a lista. Em uma TV cuja lista desativa o atualizador, isso só
  acontece quando você instala uma atualização de propósito: ative o atualizador, atualize, rode
  `check.py --fix` e desative-o de novo.
- **O PatchWall volta ao ligar a TV semanas depois de ter sido desativado (Xiaomi)**, sem nenhuma atualização
  de firmware no meio: visto em 27 de novembro de 2026 em uma Redmi MiTV-MOOQ3 (Android TV 11,
  `RTM4.220307.164.8237`, [lista](../../examples/redmi-mitv-mooq3/debloat.txt)), quando chegou o PatchWall 4.21.151.
  O atualizador de apps da própria Xiaomi, `com.xiaomi.mitv.updateservice` (uid de sistema, tem
  `INSTALL_PACKAGES`, aparece no log como `PatchWallUpdateService`), consulta
  `in.tv.global.mi.com/atv/appstore/homeupgrade` e `/appstore/upgrade` na inicialização e a cada hora (alarmes
  `ScheduleMgr$Home`, `$Hourly`, `$Device` e `$Guard`), enviando um ID do dispositivo, e instala em silêncio o que
  eles oferecem: PatchWall (`com.mitv.tvhome.atv`), Xiaomi TV+ (`com.mitv.tvhome.mitvplus`), Mi Channels
  (`com.mitv.tvhome.michannel`) e outros. Instalar uma atualização por cima de um app desativado o ativa de novo,
  então o PatchWall retoma a Home. As atualizações da Play Store pulam apps desativados; este atualizador não.
  Para saber se é isso, `tools/tv.py 'dumpsys package com.mitv.tvhome.atv | grep -E
  "lastUpdateTime|installerPackageName"'`: um `lastUpdateTime` posterior ao dia da limpeza, com o atualizador
  como instalador, confirma. As Configurações da TV não mostram um botão Desativar para o PatchWall enquanto ele
  está ativado, então não há correção só pelo controle. Por ADB: desative o PatchWall de novo
  (`tools/tv.py 'pm disable-user --user 0 com.mitv.tvhome.atv'`, ou `check.py --fix` com a lista).
  Desativar também o atualizador resolve de vez, mas também interrompe as atualizações de firmware; ative-o de
  novo para procurar uma, como no item acima.
- **A TV abre a TV ao vivo sozinha toda vez que é ligada**, muitas vezes em uma tela de "please scan channels"
  (procure os canais), com o novo launcher já como Home: visto em uma ERGO DVB92YC (Changhong AI PONT, `redwood`,
  MT5867, Android TV 14, `UKNV.260514.001`). `logcat -b events -d | grep wm_set_resumed_activity` depois de
  reiniciar mostra `com.mediatek.wwtv.tvcenter/.nav.TurnkeyUiMainActivity` em primeiro plano por volta dos 12 s,
  uma `ProtocolActivity` de "hotel" da Homwee por cima, e depois a TV ao vivo de novo por volta dos 25 s. Ela é
  iniciada por `com.mediatek.wwtv.tvcenter/.util.BootBroadcastReceiver` (BOOT_COMPLETED, prioridade 1000); no
  Android 14, o `pm disable` só desse componente é recusado para o shell, e nem o menu da TV ao vivo nem as
  Configurações do Android têm uma opção de entrada ao ligar. Desativar o app de TV ao vivo inteiro custaria as
  entradas HDMI. Defina `power_on_home` (`config.xml` ou um tema) com `HOME_KEY_SERVICE=1`: até a primeira tecla
  pressionada depois da inicialização ou de a tela ligar, o `HomeKeyService` manda essa janela de TV ao vivo de
  volta para a Home. Pergunte antes à pessoa; quem assiste à TV aberta pode querer o contrário, `boot_to_live_tv`.
- **A inicialização a frio mostra em tela cheia um "信号搜索中" em chinês (procurando sinal) antes da tela Início**, e
  depois o novo launcher (ou o JuUI) aparece: visto em uma Hisense 55E5S-PRO (`VIDAA_TV`, MT9655, Android 14
  `UQ1A.240105.004.A1`). Essa imagem **não** é a busca de canais da TV ao vivo. A animação de inicialização do
  fabricante, `/system/bin/bootad`, desenha `bootanim_assets_phy.png` quando `persist.sys.start_source` não é uma
  entrada do tipo Home. Desativar `com.jamdeo.tv.livetv` não faz nada quanto a isso. Leia
  `getprop persist.sys.start_source` e `persist.sys.last_source`; nessa placa, `2304` pulou a tela phy (os ids
  são específicos de cada placa — confirme com uma inicialização a frio). Detalhes:
  [notas da Hisense 55E5S-PRO](devices/hisense-55e5s-pro.md).
- **`persist.vt.use_home_pkg` está definido com o novo launcher, mas toda inicialização a frio ainda abre
  `com.jamdeo.tv.vod` (聚好看) primeiro** (mesma família Hisense / VIDAA). A propriedade só é respeitada na
  resolução da HOME no momento do desbloqueio. O início antecipado da tela Início, em `systemReady`, roda enquanto o
  usuário 0 ainda está bloqueado, então só uma atividade HOME **compatível com inicialização direta
  (direct-boot-aware)** é candidata; o aplicativo do vod é, e a `MainActivity` deste repositório não. Definir a
  propriedade com outro pacote e reiniciar ainda iniciou o vod primeiro em uma 55E5S-PRO. Mantenha o vod ativado
  como reserva e use um ponto de entrada de Home compatível com inicialização direta que não leia o armazenamento
  criptografado por credencial (marcar a própria `MainActivity` como `directBootAware` fez esse aparelho travar
  em loop). [Notas](devices/hisense-55e5s-pro.md).
- **Uma proteção de tela de terceiros nunca aparece**, visto em uma TCL 65C745 (`G05_4K_GB`, Google TV 11,
  `AR2101`): a TV inicia a proteção de tela depois do tempo limite e acorda no mesmo milissegundo, então nada
  aparece. O `logcat` mostra `DreamController: Unable to bind dream service` logo depois de
  `[TclAppBoot] ... calleeComponent = 'com.neilturner.aerialviews/.ui.screensaver.DreamActivity', bootType =
  'bind_service', isAutoStart = 'true', isAllow = 'false', reason = 'callee_does't_have_OP_AUTO_START_permission.'`:
  o firmware não inicia o processo do app da proteção de tela para fazer o vínculo. Permitir a operação só para
  esse app e salvá-la (`tools/tv.py 'appops set <package> APP_AUTO_START allow; appops write-settings'`) resolveu,
  e o vínculo continuou funcionando depois de reiniciar. O Safety Guard (`com.tcl.guard`, desativado pelas listas
  da TCL daqui) não é a causa: ativá-lo de novo não mudou nada. A proteção de tela de relógio do próprio launcher
  não é afetada: a tela Início já está em execução, então vincular `ClockDream` não inicia nada (verificado na mesma TV,
  com o `APP_AUTO_START` do launcher em `ignore`). Para testar sem esperar o tempo limite:
  `tools/tv.py 'am start -n com.android.systemui/.Somnambulator'` e depois
  `tools/tv.py 'dumpsys dreams | grep mCurrentDreamName'`. Os assistentes de teclas esbarram na mesma recusa: veja
  [Assistente de acessibilidade ativado, mas o botão do controle não faz nada](#assistente-de-acessibilidade-ativado-mas-o-botão-do-controle-não-faz-nada).
- **No Android 14 a operação é `ASSOC_START`, e só `AUTO_START` não basta** (TCL Smart TV Pro,
  `G10_4K_GB`, Android 14, `UTT2.250416.001`). `cmd appops set <package> APP_AUTO_START allow` é recusado
  neste firmware com `Unknown operation string`, e a recusa para um provedor de conteúdo é da associação de
  início, não do início: com `AUTO_START` em `allow` e `ASSOC_START` em `ignore`, o firmware não inicia o processo
  do assistente para quem o chama, então a consulta ao provedor lança uma exceção, e um launcher que esconde sua
  fileira quando não consegue ler o provedor não mostra absolutamente nada. A leitura funciona pelo shell
  (`content query --uri content://<authority>/today` imprime uma linha) enquanto a consulta do próprio launcher
  falha, e é isso que faz parecer um bug do app. Permita as duas e salve:

  ```sh
  tools/tv.py 'appops set <package> AUTO_START allow; appops set <package> ASSOC_START allow; appops write-settings'
  ```

  `appops write-settings` importa aqui tanto quanto para `AUTO_START`: as app-ops são gravadas no disco com atraso,
  e uma simples reinicialização descarta uma permissão não salva. Confira com
  `tools/tv.py 'cmd appops get <package> ASSOC_START'`. Verificado nesse aparelho após reinicializações e
  reinstalações.
- **A TV acorda da espera de volta na última entrada HDMI, e `power_on_home` leva cerca de 5 s ou não pega**
  (Philips 65OLED706, Android TV 11): o firmware apenas retoma a janela `org.droidtv.playtv` em que estava, que
  só envia seu evento de janela quando a entrada tem imagem, se é que envia. Defina também `power_on_home_always`:
  a tela Início aparece cerca de um segundo depois de a tela ligar, seja o que for que esteja na frente (uma entrada, a
  TV ao vivo ou um app).
- **BBC iPlayer, ITVX, Channel 4 e 5 sumiram depois do debloat** (Sony KD-65XH9296, Reino Unido, `BRAVIA_VH1`,
  Android 12): `com.youview.poa`, o app Freeview Play por trás do bloco "Live TV & Catch Up", os executa como apps
  web no reprodutor HbbTV da Sony. Eles não são pacotes próprios, então basta esse pacote sair para eles saírem
  junto. `pm enable com.youview.poa` os trouxe de volta. Como cada um é aberto, e como dar a cada um um bloco na
  Home, está na [nota de catch-up da Sony no Reino Unido](devices/sony-youview-uk-catchup.md).
- **Os apps de catch-up do Freeview (iPlayer, ITVx, C4, C5) ficam presos no indicador de carregamento e depois a
  tela fica preta, ou respondem "Oops... Code: FVP-03-023"** (Philips 43PUS7906/12, `PH0M_EA_T32`, Android TV 11,
  `TPM215E_R.101.000.198.158`, UE/Reino Unido). Não é o debloat: a lista os mantém, U incluído. A configuração
  de HbbTV do próprio aparelho, **"Block tracking sites"** (bloquear sites de rastreamento; Live TV >
  Options/Menu > HbbTV), bloqueia os hosts que esses apps carregam, então o carregamento nunca termina e a imagem
  continua preta. Desligar essa configuração corrige todos eles, e ela resiste à espera e a uma reinicialização
  depois de salva - ela existe para bloquear esses hosts, então essa é a contrapartida. O mesmo código depois de
  uma queda de energia é outra falha, um certificado de login do Freeview que o servidor não aceita mais
  (`mdsclient TLSV1_ALERT_DECRYPT_ERROR` no `logcat`), corrigida por
  `tools/tv.py 'pm clear uk.co.freeview.mdsclient'` - nunca `uk.co.freeview.fvpconfigauth`, que é a identidade
  Freeview de fábrica. Se em vez disso o app *sumiu*, é o caso da Sony acima. Medido em uma unidade: o bloco da
  décima unidade de
  [`examples/philips-50pud7406/debloat.txt`](../../examples/philips-50pud7406/debloat.txt) traz a sessão.
- **Canal +/- no controle real avança dois canais**, mostrando antes a faixa do canal seguinte
  (Xiaomi MiTV-MOOQ0, Android TV 11, `RTM4.220307.164.8835`, Espanha). A TV ao vivo sintoniza um canal quando a
  tecla é pressionada. Ao soltar a tecla, ela a entrega à sua camada HbbTV (`key is handled in hbbtv` no
  `logcat`), e cerca de 1,5 s depois o sintonizador muda mais uma vez sozinho (`doNotifyChannelRetuned`). Um
  `input keyevent KEYCODE_CHANNEL_UP` injetado avança só um canal, então teste com o controle real. Nem o
  launcher, nem um assistente de teclas, nem o debloat causaram isso, e uma nova busca completa de canais não
  resolveu. Desligar o HbbTV no menu de configurações da TV ao vivo resolveu. Detalhes na
  [nota da MOOQ0](devices/xiaomi-mitv-mooq0-android11.md#canal---avança-dois-canais-hbbtv-unidade-espanhola-build-8835).

- **O AirPlay nunca aparece em iPhones e Macs, embora esteja instalado e em execução** (TCL Smart TV Pro,
  `G08_4K_US`, Google TV 14, `UTT2.250416.001 AU14`). O aparelho não tinha a chave Apple AirPlay: o `logcat` repete
  `FAIRPLAY_CA: ... Failed to call MTTZ_MFI_CopyCertFromTEE()` a cada poucos segundos e
  `ProxyBootupReceiver: FairplayKey status = false`, e `_airplay._tcp` não é anunciado. Não é o debloat: ativar de
  novo todos os pacotes desativados e reiniciar não mudou nada. Abrir Settings > System > AirPlay and HomeKit
  Settings > Apple AirPlay and HomeKit faz o `com.tcl.airplay2` buscar a chave na TCL e gravá-la no TEE
  (`AirPlay_UpdateCert` no `logcat`; recusas do SELinux em `/dev/tee0` são registradas durante a gravação, mas ela
  dá certo). A TV então passa a anunciar o AirPlay, e a chave permanece após reinicializações, também com
  `com.tcl.ttvs` desativado. Se o AirPlay sumir depois de uma restauração de fábrica, abra essa página de novo.
  Essa página precisa, sim, de `com.tcl.ttvs` enquanto a chave ainda falta, então "não é o debloat" só vale com ele
  ativado: em uma TCL 43P7L (G10, Google TV 12, `STT2.230203.001`/`AS50`) que teve o ttvs desligado antes de
  qualquer chave ter sido baixada, a página respondeu erro 903 e o AirPlay continuou desligado. É o ttvs que busca
  a chave na TCL, pelo seu provedor (`com.tcl.xian.StartandroidService.MyContentProvider`): rode
  `pm enable com.tcl.ttvs`, abra a página uma vez até ela mostrar o AirPlay ligado e depois rode
  `pm disable-user --user 0 com.tcl.ttvs` de novo. A chave então permaneceu em todas as reinicializações com o
  ttvs desativado, e uma restauração de fábrica exige os mesmos passos (`examples/tcl-43p7l/README.md`).
- **O servidor de um app na TV para de responder enquanto a TV dorme** (mesmo aparelho). O Low Power Standby do
  Android 14 corta a rede de todo app que não esteja na lista de permissões enquanto a tela está desligada:
  `dumpsys netpolicy` mostra `blocked=LOW_POWER_STANDBY` para o uid do app, embora o processo esteja vivo e ainda
  escutando. A opção da TCL em Settings > System > Power & Energy > Energy Modes > Increased ("Always connected",
  sempre conectado) não muda isso: `low_power_standby_enabled` continua em 1, e o firmware o devolve a 1 em toda
  inicialização. Os apps não podem ler nem gravar esse valor no Android 12 e posteriores; só o sistema e o shell
  podem (`tools/tv.py 'settings put global
  low_power_standby_enabled 0'`, de novo após cada inicialização). Isso mantém mais partes da TV acordadas na espera.
- **O aparelho deixa de entrar em espera profunda: o Bluetooth fica conectado a noite toda e ele acorda na hora**
  (TCL 55C71K, `G08_4K_GB`, Google TV 14, `UTT2.250416.001 AU02`). `com.mediatek.backgrounddetection` não é um
  pacote de tarefas em segundo plano nesta placa: seu `QhbReceiver` trata `SCREEN_OFF`/`SCREEN_ON` e participa da
  suspensão. Com ele desativado, o `TclPowerManagerServiceEx` da TCL ainda inicia a espera e solta seus wakelocks,
  mas toda tentativa de suspensão é abortada: `dumpsys batterystats` lista
  `Abort: One or more tasks refusing to freeze` e `alarmtimer.0.auto failed to suspend: error -16`, e
  `tools/tv.py "dumpsys alarm | grep -m2 'Runtime uptime'"` imprime o mesmo valor em elapsed e uptime, ou seja,
  nenhum tempo foi passado em suspensão. `pm enable com.mediatek.backgrounddetection` traz a espera profunda de
  volta; aguarde cerca de 40 s antes de reiniciar, pois uma reinicialização imediata perdeu a mudança nesse
  aparelho. `persist.tcl.totalstrtimes` e `persist.tcl.totalboottimes` param de contar depois que os apps da
  própria TCL são desativados, então não servem para verificar isso. Listas que ainda desativam o pacote:
  `grep -l '^com.mediatek.backgrounddetection' examples/*/debloat*.txt`
  ([#4499](https://github.com/Gathin23/cleanyourtv/issues/4499)).
- **A Depuração sem fio mostra "IP address & port: unavailable" (endereço IP e porta indisponíveis) depois de
  reiniciar** (mesmo aparelho; as notas da Q7C em `examples/tcl-q7c-google-tv` também viram isso). Acontece quando
  a Depuração sem fio é ligada antes de o Wi-Fi subir, como na inicialização: o servidor TLS nunca abre a porta e
  `adb mdns services` não lista nenhum `_adb-tls-connect._tcp`. Desligá-la e ligá-la de novo com o Wi-Fi já
  conectado traz o endereço de volta. Desligue a Depuração sem fio de novo quando terminar.
- **Segurar o botão Liga/Desliga deixa de mostrar a caixa Restart / Power off (Reiniciar / Desligar) em um controle
  TCL Bluetooth+IR** (TCL 43P7LS, `G10_4K_GB_NF_32BIT`, Google TV 12, `STT2.230203.001 AS50`). Neste controle, o
  botão Liga/Desliga envia por infravermelho, e não por Bluetooth, então segurá-lo com o controle apontado para
  longe da TV não faz nada, mesmo que o direcional e o volume ainda funcionem por Bluetooth;
  `settings get global power_button_long_press` continua em `1` (`LONG_PRESS_POWER_GLOBAL_ACTIONS`), e nada no
  debloat ou no launcher mudou isso. Aponte o controle direto para o receptor infravermelho da TV e segure o
  Liga/Desliga para trazer de volta a caixa de reinício.
- **`show_stats` mostra Memória e Armazenamento, mas não a % de CPU** (TCL 43P7LS, `G10_4K_GB_NF_32BIT`, Realtek
  `rtd6748`, Google TV 12, `STT2.230203.001 AS50`). No Android 8 e posteriores, o SELinux impede apps sem root de
  ler `/proc/stat`, `/proc/loadavg` e `/proc/uptime` (`neverallow untrusted_app_all`), então o launcher recorre a
  `/sys/devices/system/cpu/cpu*/cpuidle/state*/time`. Kernels que vêm sem `cpuidle` (como o Realtek
  `rtd6748`, em que `scaling_governor` também fica travado em `performance` a 1066 MHz) não expõem nenhum contador
  de carga de CPU legível sem root, então o launcher deixa a % de CPU de fora de propósito, em vez de mostrar um
  marcador morto.

## Assistente de acessibilidade ativado, mas o botão do controle não faz nada

Os opcionais `HomeKeyService` e `InputKeyService` só filtram as teclas do controle depois que o Android se vincula
a eles. A mensagem `enabled` do instalador significa que a configuração foi gravada, não que o serviço está
vinculado. Leia o estado sem mudar nada:

```sh
tools/tv.py 'am get-current-user'
tools/tv.py 'settings --user current get secure enabled_accessibility_services'
tools/tv.py 'settings --user current get secure accessibility_enabled'
tools/tv.py 'dumpsys accessibility'
tools/tv.py 'appops get com.gathin.tvhome'
```

Em um relato de bug, informe o modelo, a versão do Android, o build, o usuário atual e as linhas relevantes dessas
saídas, com os dados pessoais removidos, e não o dump bruto, como pede a nota sobre início automático no fim desta
seção.

| Assistente | Componente na lista de serviços ativados | Tecla que ele filtra |
| --- | --- | --- |
| Botão Início | `com.gathin.tvhome/.HomeKeyService` | `KEYCODE_ALL_APPS` (um `KEYCODE_HOME` comum só com `home_long_press_home`, `config.xml` ou um tema) e `KEYCODE_SETTINGS`, mais as teclas em `settings_key_keycodes` e `app_keys` (`config.xml` ou um tema) e em `settings_key_scancodes` (só `config.xml`) |
| Botão de entrada | `com.gathin.tvhome/.InputKeyService` | `KEYCODE_TV`, `KEYCODE_TV_INPUT`, mais os keycodes em `input_key_keycodes` e `app_keys` (`config.xml` ou um tema) |

Uma parada forçada do launcher (Settings > Apps, um app de limpeza, `am force-stop`) tira os dois assistentes dessa
lista. Com `restore_key_services` ligado (`config.xml` ou um tema) e `WRITE_SECURE_SETTINGS` concedida
(`RESTORE_KEY_SERVICES=1` em toda instalação, `-RestoreKeyServices` no Windows; uma instalação sem isso retira a
concessão), a tela Início devolve à lista os assistentes que estavam em execução na próxima vez que inicia; um assistente
desligado nas Configurações continua desligado. Substituir o APK faz o mesmo: o `pm install -r` que
`launcher/build-and-install.sh` executa tira os assistentes dessa lista, então uma reinstalação sem as opções
`HOME_KEY_SERVICE`/`INPUT_KEY_SERVICE` usadas na primeira instalação volta com as teclas de app remapeadas mortas e
a engrenagem respondendo só na tela Início, onde a própria `MainActivity` a trata - `restore_key_services`, se estiver
ligado e com a permissão concedida, devolve os assistentes no próximo início da tela Início, e as duas gravações abaixo
fazem isso à mão. O instalador só grava de volta os assistentes que suas opções pedem, então atualize com as mesmas
opções. Visto em uma TCL 50P7K (`G09`, Google TV 12, `STT2.230203.001.AS24`) depois de uma reinstalação
([#4574](https://github.com/Gathin23/cleanyourtv/issues/4574)).

- **A tecla Configurações ainda abre o painel na tela Início e não faz nada em nenhum outro lugar.** É a mesma parada
  forçada, não um painel quebrado: a própria Home trata `KEYCODE_SETTINGS` enquanto a `MainActivity` está na
  frente, então a tecla continua funcionando ali sem nenhum assistente vinculado, e só fora da tela Início ela precisa de
  um. O painel então parece meio quebrado — abre sobre a tela Início e nunca sobre um app, a TV ao vivo ou as
  Configurações — e isso leva você a ler `QuickSettingsActivity` em vez da lista de assistentes. Confira a lista
  antes do código: ela mostra `null` depois de uma parada forçada que tirou os dois assistentes, e estas duas
  gravações os devolvem:

  ```sh
  tools/tv.py 'settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService:com.gathin.tvhome/.InputKeyService'
  tools/tv.py 'settings put secure accessibility_enabled 1'
  ```

  Visto em uma TCL Smart TV Pro (`G10_4K_GB`, Android 14, `UTT2.250416.001`), na busca por defeito em um painel que
  nunca teve culpa.
- **A tela Início devolve o assistente à lista depois de uma parada forçada, e ele ainda não fica vinculado.** `dumpsys
  accessibility` mostra então `Bound services:{}`, `accessibility_enabled` volta para `0`, e o assistente aparece em
  `Crashed services`: um assistente encerrado é marcado como travado, e o Android nunca mais vincula um serviço
  travado, diga a lista o que disser. Ele só retira a marca quando vê o assistente sair da lista, e depois de uma
  parada forçada a lista já está vazia, então uma simples remoção não muda nada. Por isso o `ServiceRepair`
  adiciona os assistentes, remove-os e os adiciona de novo, com um segundo de intervalo. Visto em uma Hisense
  SmartTV 4K FFM (`songshan`, Android 11, `RTT2.220118.001`), cuja espera (`com.hisense.STR_SUSPEND`) encerra todos
  os apps de terceiros, exceto o que está na tela (`PowerVtImp: kill 3rd app`): os botões de app do controle pararam
  depois da primeira espera com outro app aberto. À mão, as mesmas três gravações:

  ```sh
  tools/tv.py "settings put secure enabled_accessibility_services com.gathin.tvhome/.InputKeyService; sleep 1; settings put secure enabled_accessibility_services ''; sleep 1; settings put secure enabled_accessibility_services com.gathin.tvhome/.InputKeyService"
  ```

- **Nessa placa da Hisense, o assistente também pode ficar preso em `Binding services` depois de reiniciar.**
  `dumpsys
  accessibility` o mostra ativado, `Bound services:{}` e o assistente em `Binding services`, não em
  `Crashed services`, e as três gravações acima não resolvem. O firmware recusa todo início de processo em segundo
  plano de um app de terceiros, a qualquer momento: só o início de uma atividade passa, e o `logcat` diz
  `BootInterface: intercept 3rd app.processName:com.gathin.tvhome(service)`. Quando o Android vincula o assistente
  antes de a tela Início ter iniciado o processo do launcher, ou depois de a espera tê-lo encerrado
  (`PowerVtImp: kill 3rd app`), o início é recusado e o Android 11 nunca tenta de novo. O firmware só deixa um app
  passar quando ele está ligado em **Device Assistant > App Manager > Self-launched applications** ("Launch
  Management", gerenciamento de inicialização), e essa tela só lista apps que pedem
  `RECEIVE_BOOT_COMPLETED` e cujo manifesto declara um receptor `BOOT_COMPLETED` ativado (um estado definido em
  tempo de execução não conta). Instale com `BOOT_LISTING=1` (`-BootListing` no PowerShell), que compila com o
  receptor do launcher, que não faz nada, já ativado, e depois ligue a tela Início nessa tela; o complemento Sleep Timer
  tem seu próprio receptor e é listado como está. A configuração por trás dessa tela
  (`allowed_self_launch_3rd_packages`, global) não pode ser definida à mão: o firmware a lê uma vez por
  inicialização, e `com.hisense.tv.protector` a regrava a partir da própria lista a cada início. Sem
  `BOOT_LISTING=1`, reinstalar o launcher vincula o assistente de novo até a próxima reinicialização. Visto em uma
  Hisense 55A53FUA (`songshan`, Android 11, `RTT2.220118.001`); o rastreamento completo está em
  [#3304](https://github.com/Gathin23/cleanyourtv/issues/3304).

- **Ativado** significa que o componente está na lista desse usuário, separada por dois-pontos (a classe pode estar
  escrita por extenso, `com.gathin.tvhome/com.gathin.tvhome.HomeKeyService`). Compare o componente inteiro.
- **Vinculado** significa que ele aparece na seção `Bound services` desse usuário no dump (`services` em builds
  mais antigos). Espere alguns segundos depois de ativar e leia de novo. Os rótulos do dump podem estar traduzidos
  ou ser compartilhados com outros serviços; uma linha que contém "Home" não é prova.
- **Funcionando** significa que o botão físico faz a coisa certa de dentro de outro app. Uma tecla injetada por ADB
  prova a navegação, não que o controle envia o código que este assistente filtra. Ela nem chega ao assistente:
  `input keyevent` pula a filtragem de teclas da acessibilidade, então um `KEYCODE_TV` injetado não faz nada mesmo
  quando o botão de entrada real funciona.
- **Qual keycode** um botão morto envia: `dumpsys window policy` lista as "global keys" (teclas globais) que o
  Android encaminha a um único app (no Google TV, várias vão para o launcherx, que está desativado), e o firmware
  da Xiaomi registra cada tecla como `handleAction<keycode>` no `logcat`. O firmware Google TV da TCL registra como
  `TclPhoneWindowManager: handleKeyBeforeQueueing, key = 4099, down = true` (uma TCL 55C728, Google TV 11);
  leia o log logo depois de apertar, pois o buffer principal ali guarda bem menos de um minuto.
  Coloque-o em `input_key_keycodes` (abre Inputs, o menu de entradas) ou
  em `app_keys` (`keycode:package`, ou `hold:keycode:package` para um toque longo), reinstale com
  `INPUT_KEY_SERVICE=1` e aperte o botão real.
  Uma tecla que o `logcat` informa como `KEY_UNKNOWN` ou `KEY_PROGRAM` não pode ser identificada pelo keycode de
  jeito nenhum, porque todo botão não mapeado compartilha esses códigos: use o scancode do Linux obtido com
  `tools/tv.py 'getevent -t'` em `settings_key_scancodes` - o número hexadecimal depois de `0001` na linha da
  tecla, em decimal (`00f0` é 240), já que `-l` imprime o nome da tecla no lugar desse número - e
  instale com `HOME_KEY_SERVICE=1`
  (um controle RC-36 envia assim a engrenagem no scancode 240 e o botão de notificações no 362; veja
  [a nota da FPD CG50-C3](devices/fpd-cg50-c3.md)).
  Mas nem todo aparelho responde a esses dois caminhos ([#853](https://github.com/Gathin23/cleanyourtv/issues/853),
  uma PEAQ "AI PONT DE", `DVB99PQ` / Changhong `changi`, Google TV 14, `UKNV.260504.001`): um uso HID
  de consumer-control imprime um `MSC_SCAN` do evdev que não é necessariamente o `KeyEvent.getScanCode()`
  que o framework informa, então um valor lido com `getevent -lt` pode não corresponder a nada em
  `settings_key_scancodes` (a engrenagem desse aparelho imprimiu `MSC_SCAN 000c009f`, e nem 159 nem 786591, as
  duas formas de escrevê-lo, fizeram nada), e `logcat -v time -s InputReader:D`, o filtro que o `config.xml`
  sugere, não imprimiu ali nenhuma linha de tecla, para botão nenhum, só `Reconfiguring input devices`. O que
  o Android realmente entrega se descobre com um `Log.d` temporário no início do `onKeyEvent` do assistente,
  imprimindo `getKeyCode()`, `getScanCode()` e `getDeviceId()`, recompilado com `HOME_KEY_SERVICE=1` e lido com
  `tools/tv.py "logcat -s TvHomeKeys:D"` enquanto se aperta o botão real: esse aparelho informou
  `action=0 keyCode=83 scanCode=240 deviceId=9`, e `settings_key_keycodes = [83]` abriu na hora as Configurações
  da TV. Portanto, um código do `getevent` que não corresponde a nada não prova que a tecla nunca chegou, e
  consumir a tecla no assistente também a mantém longe do receptor do fabricante,
  `com.homwee.factory/.FactoryKeyReciver`, para o qual `dumpsys window policy` encaminha `KEYCODE_NOTIFICATION`
  quando o launcher original não está mais lá.
  Uma tecla pode imprimir dois números, e o que o framework informa nem sempre é o `MSC_SCAN`: em um
  XGIMI Elfin Plus (`WK03C`, `altai`, MediaTek, Android 11,
  [#3613](https://github.com/Gathin23/cleanyourtv/issues/3613)), a engrenagem do controle imprimiu `MSC_SCAN
  00070041` com `EV_KEY KEY_F8`, e seu layout de teclas (`Vendor_000d_Product_3838.kl`) não pôde ser lido
  pelo shell, então nada ali dizia em qual keycode ela se transforma. `139` em `settings_key_keycodes` não fez nada
  (o relato o tomou por `KEYCODE_F8`, que é `138`; `138` não foi testado); `66`, o número de `KEY_F8` em
  `input-event-codes.h`, em `settings_key_scancodes`, abriu o painel do launcher com `settings_key_panel`. Então
  leia os dois números em um mesmo toque com `getevent -t` e tente o do `EV_KEY` quando o do `MSC_SCAN` não
  corresponder a nada. Essa placa também traz o launcher original de volta minutos depois do `pm disable-user` (o
  item sobre `com.xgimi.xrmservice` acima), e enquanto ele está ligado, a engrenagem e a tela Início abrem o Google TV.
  Para um botão que deve abrir o menu Inputs em vez das Configurações, o scancode vai em `app_keys` com
  `"inputs"` no lugar de um pacote: `"scan:365:inputs"` em uma TCL 65C745 ou 65C735, cujo botão de entrada
  chega como uma tecla que o Android não mapeia ([o cabeçalho dessa lista](../../examples/tcl-65c735/debloat.txt)), e
  `"178:inputs"` na [configuração da VU31](../../examples/sony-bravia-vu31/config.json). `input_key_keycodes`
  guarda keycodes, então não consegue responder a uma tecla que não tem nenhum, e `settings_key_scancodes` abre as
  Configurações.
- **A tecla de entrada abre o seletor de entradas original em vez do painel de entradas configurado** (um tema
  com `source_panel_service` definido, `INPUT_KEY_SERVICE=1`). O assistente envia a tecla ao painel
  por `MainActivity.openSourcePanel()`, e desde que a alternativa de reserva do painel foi incluída
  ([#4884](https://github.com/Gathin23/cleanyourtv/pull/4884)) ele responde à tecla com um
  `com.android.tv.action.VIEW_INPUTS` implícito quando nenhum painel está configurado ou quando o painel não
  iniciou, então o seletor original (ou, com `handle_view_inputs` ligado, o menu Inputs deste launcher) é essa
  reserva, e não a configuração fazendo efeito. O painel não inicia quando nada resolve seu componente e
  `startService()` retorna `null`, ou quando iniciá-lo lança uma exceção que cai no aviso "Not available on
  this TV" (não disponível nesta TV) do launcher, e a reserva roda depois dele; uma atualização de firmware pode
  mudar o componente de lugar, e um tema copiado de outro modelo pode citar um pacote que o aparelho não tem, então
  confira se o componente ainda está na TV antes de culpar o tema:
  ```sh
  tools/tv.py 'dumpsys package com.tcl.settings | grep -i ShowWindowService'
  ```
  e coloque em `source_panel_service` o componente que o dump lista. Um tema que define só
  `source_panel_action` nunca abre seu painel pela tecla de entrada: `needsInputsFallback()` responde
  true para um `source_panel_service` vazio antes de a ação ser tentada.
- **Todos os botões do fabricante morrem de uma vez** e o `logcat` diz `GLOBAL_BUTTON ... process is bad`: o
  receptor de teclas globais trava no launcherx desativado e o Android para de iniciá-lo. Mapeie todos esses
  keycodes nos assistentes, inclusive os de apps desativados. Veja [a nota da MOSR4](devices/xiaomi-mitv-mosr4.md).
- **Um atalho do controle (como um botão "Live" ou TV) abre a Google Play Store ou trava depois do debloat**:
  Quando um app de destino como o Live Channels (`com.google.android.tv`) está desativado, apertar seu botão
  físico faz receptores de broadcast do fabricante (como o `com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver` da Xiaomi)
  abrirem uma intent da loja para instalar o pacote ausente, ou travarem repetidamente.
  Para remapeá-lo de forma limpa, coloque seu scancode de hardware em `app_keys`: `"scan:<scancode>:<package>"` (ex.:
  `"scan:399:org.smarttube.stable"` no Xiaomi Mi Box S, o número hexadecimal depois de `0001` em um toque com
  `getevent -t`, em decimal: `018f` é 399) e recompile com `INPUT_KEY_SERVICE=1`.
  **Use a forma com scancode (`scan:<scancode>`) em vez de um keycode puro (`191`):** keycodes genéricos de botão
  como `KEYCODE_BUTTON_4` (191) podem ser compartilhados com outros botões em alguns controles/layouts de teclas,
  então mapear por keycode pode sequestrar outros botões sem querer.
  As verificações `scan:` são feitas primeiro e miram só aquele botão físico. Veja [a nota do Mi Box S](devices/xiaomi-mi-box-s.md).
- **O botão Configurações abre as Configurações do Android TV, não o menu da própria TV** (Sony BRAVIA VU3,
  Google TV 14, `BRAVIA_VU3`; o relato não registra o build,
  [#2131](https://github.com/Gathin23/cleanyourtv/issues/2131)):
  a faixa de configurações rápidas que esse botão abria (modo de imagem, ajustes de imagem, brilho) é um app da
  própria Sony, e o assistente pega `KEYCODE_SETTINGS` antes que qualquer app seja consultado, então a tecla abre a
  ação padrão de configurações - neste aparelho, `com.android.tv.settings/.MainSettings`, ou o painel do próprio
  launcher com `settings_key_panel`. Com o assistente desligado, a tecla chega e nada abre: o `WindowManager`
  registra `mShortPressOnSettingsBehavior=SHORT_PRESS_SETTINGS_NOTHING`. A faixa continua instalada e abre quando
  é chamada diretamente: `tools/tv.py 'am start -n com.sony.dtv.smartui/.settings.SmartSettingsActivity'`.
  `settings_key_keycodes` e `settings_key_scancodes` não trazem a faixa de volta sozinhos: os dois terminam em
  `Settings.ACTION_SETTINGS`, e `settings_fallback_components` só é lido quando essa ação não resolve para
  nada, o que não acontece neste aparelho. Se o controle informar um scancode para esse botão, uma entrada em
  `app_keys` deve recuperá-la (confirmado com o controle real em uma BRAVIA VU31, scancode 204: veja
  examples/sony-bravia-vu31/config.json), porque uma entrada `scan:` é
  respondida antes do ramo de configurações em
  `HomeKeyService.onKeyEvent`: `"scan:<scancode>:com.sony.dtv.smartui/.settings.SmartSettingsActivity"` no
  `config.xml`, ou no `app_keys` de um tema (descubra o `<scancode>` com `getevent -t` enquanto aperta o botão,
  em decimal, como diz o item sobre `scan:` acima). Uma entrada por keycode, `"176:..."` (`KEYCODE_SETTINGS`),
  também é respondida antes do ramo de configurações, quando tem um destino para o toque: uma entrada
  `hold:176:...` sozinha deixa o toque com as Configurações, e um botão listado em `settings_key_scancodes`
  continua sendo Configurações (lido no código do launcher, ainda não testado em um aparelho).
- **A engrenagem não faz nada depois que o launcher original é desativado** (onn 4K Streaming Box, `YOC`, Google TV
  14, `URO4.260304.011.B1.15051976`, e Hisense SmartTV 4K, `lushan` / `his9603`, Google TV 12,
  `STT2.230929.001.092`). Os botões de app e o microfone podem continuar funcionando enquanto este não funciona: no
  box onn, `com.gretzky.GlobalKey` ainda cuida deles, e a engrenagem era atendida pelo launcherx. Reinstale
  com `HOME_KEY_SERVICE=1`, defina `settings_key_panel` (config.xml ou um tema) e coloque `83` em
  `settings_key_keycodes`. `83` é `KEYCODE_NOTIFICATION`, o código que a tela inicial original do Google TV
  transformava no seu painel de configurações rápidas. A engrenagem então abre o painel do launcher (configurações
  da TV, tela, rede, apps, configurações do launcher) a partir da tela Início ou de outro app, e o assistente continuava
  vinculado depois de reiniciar nos dois aparelhos.
  Onde o `InputKeyService` já está vinculado para os botões de app, a mesma tecla não precisa de um segundo
  assistente: `83:settings` em `app_keys` abre o app Configurações da TV a partir da tela Início e de dentro de outros
  apps, e `settings_key_keycodes` pode ficar como reserva só para a Home. Esse caminho é mais rápido e não exige
  recompilar com `HOME_KEY_SERVICE=1`, mas abre o app Configurações em vez do painel do launcher; verificado em uma
  TCL 55Q7D Pro (`G08_4K_GB`, Google TV 14, `UTT2.250416.001 AU02`), no SmartTube e na Home.
  Aperte o botão real; uma tecla injetada por ADB não chega ao assistente. Segurar o volume pode avançar só
  um passo enquanto o assistente está vinculado, que é a contrapartida de sempre nessas duas placas.
- **A engrenagem abre as Configurações, mas Voltar cai em Display & Sound (Tela e som)** (Skyworth 2K NSTV,
  MediaTek, Google TV 14, `UKNV.260211.001`): a engrenagem envia o keycode 83 e, na maioria das vezes,
  `KEYCODE_SETTINGS` (scan 139). `dumpsys window policy` encaminha `KEYCODE_SETTINGS` para
  `com.mediatek.tv.service/.hotkey.dispatcher.GlobalKeyReceiver`,
  que abre `com.android.tv.settings/.partnercustomizer.DisplayAndSoundActivity` quando a tecla desce, antes
  que o assistente possa pegá-la (o `logcat` mostra `HotKey_SettingsAction`). As Configurações então abrem na mesma
  tarefa, por cima dela. Defina `settings_key_clear_task` (com `settings_key_panel` desligado) e acrescente 139 a
  `settings_key_scancodes`: as Configurações substituem essa página, e Voltar leva à Home. O shell não consegue
  desativar um único receptor, então este é o caminho sem root.
- **Menu abre só Imagem e Som quando o launcher é a tela Início** (Philips 70PUS7906/12, `PH0M_EA_T32`,
  Android TV 11, `TPM215E_R.101.000.198.158`, [#3753](https://github.com/Gathin23/cleanyourtv/issues/3753)):
  com a tela inicial original do Google TV na frente, o botão Menu do controle abre as Configurações completas; com
  o launcher como Início, abre só "App preferences" (preferências do app) com Imagem e Som. `com.mediatek.tv.service`
  pega a tecla (`KEYCODE_MENU`, scancode 139), e seu `SettingsAction.launchSettings` abre as Configurações completas
  (`FLAG=LUNCHER_APP`) só quando a tarefa do topo é `com.google.android.tvlauncher` (ou a demonstração de loja
  `fusion.android.tv.demo`); para qualquer outro pacote ele envia `FLAG=OTHER_APP`, a página de Imagem e Som.
  O nome do pacote está fixo no firmware e a tecla nunca chega ao launcher (com
  `settings_key_keycodes: [82]` o log mostra só o `START ... MainSettings` do firmware, vindo do uid 1000), então
  nenhuma chave de configuração resolve. Use a engrenagem de Configurações na tela Início ou um bloco Configurações para
  abrir as Configurações completas.
- **A lista ainda cita o assistente, mas `accessibility_enabled` é `0`**, então nada está vinculado e o
  botão não faz nada (não é a parada forçada descrita abaixo): em uma TCL C6K Pro (`G08`, Android 14,
  [#1047](https://github.com/Gathin23/cleanyourtv/issues/1047)), uma reinicialização deixou
  `enabled_accessibility_services` citando `com.gathin.tvhome/com.gathin.tvhome.HomeKeyService` enquanto
  `accessibility_enabled` mostrava `0`, `dumpsys accessibility` mostrava `Bound services:{}` e o botão Início
  abria o Google TV. Com `restore_key_services` ligado, a tela Início agora repara esse estado sozinha para um
  assistente que já tinha se conectado antes: quando o valor lido é um `0` confirmado, o `ServiceRepair` tira os
  assistentes da lista, devolve-os e grava `accessibility_enabled 1`
  ([#3404](https://github.com/Gathin23/cleanyourtv/issues/3404), uma Hisense cuja espera deixa exatamente
  isso). Sem essa chave, grave o valor de volta e leia o dump de novo; desligar e ligar o serviço
  em Acessibilidade, que foi o que o dono fez, trouxe o redirecionamento de volta naquela sessão. Se
  essa mudança manual do valor sobreviveu à reinicialização seguinte não foi testado de novo; o acompanhamento com
  inicialização a frio, abaixo, testa o reparo opcional de inicialização, separado, do fork. Em um teste de
  inicialização a frio desse reparo, a TCL tinha redefinido `AUTO_START` para `ignore`; o log da inicialização
  mostrou o firmware bloqueando tanto o vínculo do serviço de acessibilidade quanto o receptor de inicialização.
  Depois de permitir `AUTO_START` para `com.gathin.tvhome` e persistir as configurações de app-ops com
  `appops write-settings`, a inicialização a frio seguinte deixou `accessibility_enabled` em `1`, o HomeKeyService
  vinculado e o CleanYourTV em primeiro plano cerca de oito segundos depois de o Google TV iniciar. O dono
  confirmou essa única execução; ela não estabelece que o launcher original deste repositório inicia junto com a
  TV nem garante todas as reinicializações. O Google TV foi deixado ativado. O que redefiniu qualquer uma das duas
  configurações da primeira vez não foi estabelecido.
  Em uma TCL 65C655 Pro (`G03`, Android 11, [`examples/tcl-55c725`](examples/tcl-55c725/README.md)), cada uma de
  três reinicializações deixou o mesmo estado, e ali gravar só o valor de volta não vinculou nada; limpar
  `enabled_accessibility_services` e gravá-lo de volta, como faz o `build-and-install`, vinculou:

  ```sh
  tools/tv.py 'settings get secure accessibility_enabled'
  tools/tv.py 'settings put secure accessibility_enabled 1'
  tools/tv.py 'dumpsys accessibility'
  ```

Uma parada forçada desliga os assistentes de vez: depois de `am force-stop com.gathin.tvhome` (ou Force stop, Forçar
parada, em Settings > Apps), o Android remove os serviços do launcher da lista de ativados, e eles não voltam
quando o launcher inicia de novo (visto em uma TCL 55C715, Android TV 9). Ative-os de novo do mesmo jeito que fez
da primeira vez e evite forçar a parada do launcher durante os testes.

Ativado mas nunca vinculado aponta para uma restrição do firmware ao início automático de serviços instalados por
sideload (alguns builds da TCL registram recusas `OP_AUTO_START`). Procure no `logcat` a falha de vínculo antes de
mudar configurações, e não regrave a lista de serviços ativados nem conceda app-ops como solução genérica. Em uma
TCL 55S470G (Google TV 12), a linha é `[TclAppBoot] ... calleeComponent = 'com.gathin.tvhome/.HomeKeyService', bootType =
'bind_service', isAllow = 'false', reason = 'callee_does't_have_OP_AUTO_START_permission.'`, e
`appops get com.gathin.tvhome` mostra `APP_AUTO_START: ignore`. Permitir essa única operação só para o launcher
e salvá-la (`appops set com.gathin.tvhome APP_AUTO_START allow; appops write-settings`) fez o serviço se
vincular sozinho depois de reiniciar; desligar e ligar o serviço em Acessibilidade funciona até a próxima
reinicialização. As app-ops são gravadas no disco com atraso: sem `write-settings`, reiniciar logo depois do `set`
descarta a mudança e a recusa volta. Visto em uma TCL C89B (Google TV 14, `G08`, `UTT2.250416.001 AU02`), cujo log
diz `[TclAppBoot]:forbid bind service ComponentInfo{com.gathin.tvhome/com.gathin.tvhome.HomeKeyService}`
e cujo `appops get` chama a operação de `AUTO_START`: use o nome que o `appops get` imprime. Ao relatar, informe o
modelo, o build, o usuário atual e as linhas relevantes com os dados pessoais removidos, não o dump bruto.

Em uma TCL Smart TV Pro (`G05`, Android 11, `AR2101`), a mesma permissão foi definida em
**Safety Guard → Permission Shield → Auto Launch Permission**. Coloque temporariamente **Auto manager** em
**Closed**, defina a entrada do launcher de referência como **Opened** e depois restaure a configuração original
de **Auto manager**. Depois de reiniciar,
`APP_AUTO_START` mostrava `allow` e o HomeKeyService estava vinculado sem nenhum reparo por ADB. Veja a
[verificação da permissão de inicialização na G05](devices/tcl-55c728-g05-4k-gb.md#outra-unidade-g05-permissão-de-inicialização-com-a-tela-início-original-mantida)
para os passos, a verificação e como desfazer; isso não foi testado de novo nas unidades G03 ou G08 acima.

## O app de celular SHIELD TV conecta, mas nenhuma tecla faz nada

Em um NVIDIA SHIELD, o app de celular SHIELD TV encontra o box e conecta, mas o direcional, OK, Voltar e os
botões de energia do app não fazem nada. Reiniciar o servidor do controle os traz de volta até a próxima
reinicialização. Os assistentes de teclas não são a causa: acontece com eles desligados também.

As teclas do app passam por `com.nvidia.shield.remote.server`, que as injeta pelo seu próprio
`virtualinput.InputService`, um `TvRemoteProvider` ao qual o serviço de controle remoto de TV do Android se vincula
na inicialização. Leia o estado sem mudar nada:

```sh
tools/tv.py "logcat -d | grep -E 'Key injection failed|Beyonder_VIS'"
tools/tv.py "dumpsys activity services com.nvidia.shield.remote.server | awk '/\* ServiceRecord/{inb=/virtualinput.InputService/} inb' | grep -c IntentBindRecord"
```

`Key injection failed` com `Beyonder_VIS ... mProvider ... isInitialized=false`, e uma contagem de `0`, é
esta falha: o serviço roda, mas o Android nunca se vinculou a ele. `1` é um serviço vinculado e funcionando.

Causa: `com.google.android.tvrecommendations` desativado. Com ele desativado, o provedor não é vinculado depois da
inicialização. Isolado por bissecção, com uma reinicialização por passo, em um SHIELD de 2017 (`darcy`) e confirmado
em um de 2015/2017 (`foster_e`), ambos no SHIELD Experience com Android 11: toda reinicialização com ele desligado
deixou a contagem em `0`, toda reinicialização com ele ligado deu `1`. Correção:

```sh
tools/tv.py "pm enable com.google.android.tvrecommendations"
```

Espere cerca de 20 segundos antes de reiniciar: o Android grava o estado dos pacotes no disco com atraso, e uma
reinicialização logo depois do `pm enable` pode perder a mudança. `am force-stop com.nvidia.shield.remote.server`
faz o Android vincular o provedor na hora, mas só até a próxima inicialização. As listas do SHIELD em `examples/`
mantêm o `tvrecommendations` ativado por esse motivo.

## Fire TV (Fire OS): o debloat funciona, o launcher não consegue assumir a Home

Por que o Google TV é diferente: no Google TV, um app de terceiros pode assumir a função HOME, então o launcher, o
padrão definido por `set-home-activity` e a desativação do launcher original funcionam. O Fire OS reserva a tela Início
para o launcher da própria Amazon, e as mesmas ferramentas falham ali. Verificado em uma Amazon Fire TV, modelo
AFTDEC012E (codinome ginza), Android 11 (SDK 30), build RS8185.3885N:

- `cmd package query-activities` para HOME: `com.amazon.tv.launcher/.ui.HomeActivity_vNext` com prioridade 950,
  `com.amazon.firehomestarter` com 1. Um launcher de terceiros instalado com `android:priority="1000"` no seu
  filtro HOME ainda fica em 0. O Fire OS ignora a prioridade de um app que não é do sistema.
- `cmd package set-home-activity com.gathin.tvhome/.MainActivity` imprime `Success`, e HOME ainda resolve
  para o launcher da Amazon.
- `pm disable-user --user 0` em `com.amazon.tv.launcher`, no seu componente `HomeActivity_vNext` e nos
  outros pacotes de tela inicial do Fire OS é recusado: `Cannot disable a protected package`.
- Interceptar a tecla Início com um AccessibilityService não funcionou: `onKeyEvent` não recebeu nada para
  teclas injetadas (`input keyevent KEYCODE_HOME`) nem durante uma janela de 40 segundos de toques no controle.

Debloat: `tools/disable.sh examples/amazon-fire-tv-aftdec012e/debloat.txt` desativa pacotes de telemetria, ACR,
compras e tutoriais. Desfaça com `tools/restore.sh examples/amazon-fire-tv-aftdec012e/debloat.txt com.amazon.tv.launcher`.

**No Fire OS 7, o assistente de acessibilidade se vincula e `stock_home_redirect` funciona.** Em um Fire TV Stick de
3ª geração, 2020 (`AFTSSS`, `sheldonp`, Android 9, Fire OS 7, build `PS7718.5828N`), foi relatado que
`settings put secure enabled_accessibility_services com.gathin.tvhome/com.gathin.tvhome.HomeKeyService`
com `accessibility_enabled 1` se vincula (`dumpsys accessibility` lista `HomeKeyService` em `services:`),
e `stock_home_redirect = com.amazon.tv.launcher` então traz este launcher de volta quando a tela Início é pressionada;
`show_inputs_pill = false` e `app_library` com `library_apps` (para apps que não são Leanback, como o Silk,
`com.amazon.cloud9`) funcionaram no mesmo stick. A AFTDEC012E acima não recebeu nada pelo `onKeyEvent` do
assistente, então confira o vínculo no build que você tem em mãos. A lista de debloat da pasta também foi aplicada
ali como está escrita: 51 dos seus 52 pacotes existem nesse build (`com.amazon.perfcollection` não), e 36
foram desativados com `tools/disable.ps1` e continuaram desativados depois de reiniciar
([#5144](https://github.com/Gathin23/cleanyourtv/issues/5144)). Esse é o relato do dono sobre o próprio
stick, não um teste nosso; o cabeçalho da pasta ainda diz que é só debloat, por ter sido escrito no build
`PS7717/5741`.

**Desfazer imprime um rastreamento de pilha `Cannot disable a protected package`.** `tools/restore.sh` ativa todos
os pacotes que o registro de recuperação guarda como ligados, e o registro também guarda o pacote que era dono da
Home, porque devolver a tela Início é justamente a função de desfazer - no Fire OS, é `com.amazon.tv.launcher`. O Fire OS
protege esse pacote nos dois sentidos, então a linha `pm enable com.amazon.tv.launcher` do lote responde
`java.lang.SecurityException: Cannot disable a protected package: com.amazon.tv.launcher` com um rastreamento de
pilha, uma vez por execução. Nada falhou: o pacote já estava ligado, `tv.py --batch` segue em frente e envia todos
os comandos depois dele, e a execução ainda sai com 0. Deixar `com.amazon.tv.launcher` fora da linha de comando do
`restore.sh` não elimina a linha - o registro a coloca de volta. Relatado em um AFTKM (`karat`, Fire OS 8.1.8.5,
build `RS8185/3898`), reaplicando cinco registros de recuperação depois de uma OTA
([#2950](https://github.com/Gathin23/cleanyourtv/issues/2950)).

**A tela Início e o botão da Alexa não fazem nada, todos os outros botões funcionam**, visto em um Fire TV Stick 4K de 1ª
geração (`AFTMM`, `mantis`, Fire OS 6.7.1.1, build `NS6711`). Já acontecia antes de qualquer debloat e resistiu a
uma restauração de fábrica, então verifique isto antes de culpar uma lista. O controle está bom: `getevent -lt`
mostra `KEY_HOMEPAGE` e `KEY_SEARCH` chegando de "Amazon Fire TV Remote", e o `logcat` mostra o Fire OS recebendo-as
(`mic_button_released`, `handleLongPressOnHome`), mas a tela Início não sai do lugar e a Alexa nunca escuta. A causa era
`settings get secure user_setup_complete` respondendo `0` (com `global device_provisioned` em `1` e a conta Amazon
registrada): a configuração inicial tinha ficado inacabada, e o Android retém a tela Início e o assistente até que ela
termine. `settings put secure user_setup_complete 1` trouxe os dois botões de volta; `0` desfaz.
Uma restauração de fábrica limpa esse valor de novo, então depois dela conclua o assistente de configuração até o fim.

## Remapear os botões de app do controle sem um assistente de teclas

Um processo seu pode assumir os botões para os quais os assistentes existem sem vincular um serviço de
acessibilidade, e a repetição automática de teclas, que um assistente custa, permanece: um serviço que filtra teclas
empurra toda tecla por um caminho de filtro que descarta as repetições, enquanto ler o dispositivo de entrada do
controle não mexe na entrada do próprio Android. Ele precisa rodar como o usuário `shell`, porque um app comum não
consegue abrir `/dev/input/event*`, então isso não é algo que o launcher possa vir a incorporar — é um script e um
supervisor na TV. Em um Google TV Streamer (`kirkwood`, Google TV 14, `UTTK.260317.003`), esse foi o único jeito de
ter as duas coisas: `HomeKeyService` sozinho, `InputKeyService` sozinho e os dois juntos interromperam, cada um, a
rampa depois de uns seis passos, e ela voltou no momento em que o serviço foi desvinculado
([#796](https://github.com/Gathin23/cleanyourtv/issues/796)).

O controle do Streamer aparece como `Google TV Remote Keyboard`, e estes são os botões que ele envia:

| Botão | Uso HID | Keycode do Android |
| --- | --- | --- |
| YouTube | `0x000c0077` | `BUTTON_3` (190) |
| Estrela | `0x000c0186` | `MACRO_1` (313) |
| Netflix | `0x000c0078` | `BUTTON_4` |

Encontre o nó pelo nome, não pelo número: `tools/tv.py 'getevent -pl'` lista cada dispositivo de entrada com seu
nome e os códigos de tecla que ele declara, e o `/dev/input/event<N>` em que um controle cai não é estável entre
inicializações, então um observador preso a `event5` para de funcionar na próxima reinicialização e volta a parecer
um botão morto.

Um leitor não consegue consumir a tecla. O `getevent` observa os eventos, e o Android ainda os entrega a quem
responde a eles hoje, então a ação original de um botão remapeado também acontece: mapeie o botão Netflix e a
Netflix abre junto, e depois fica na pilha de atividades de Voltar. Um assistente consome a tecla que mapeia — e é
por isso que o receptor do fabricante no item "Qual keycode" acima nunca a vê —, então os botões que você precisa
suprimir, e não duplicar, ainda precisam de um assistente e da sua contrapartida na repetição.

O que o faz rodar de novo depois de reiniciar é a parte que não sai de graça. O usuário `shell` lê
`/dev/input/eventX` nesta unidade sem root, e um script guardado em `/data/local/tmp/` roda, mas nada ali inicia
sozinho: o Android não dá ao usuário `shell` nem cron nem gancho de init sem root, então o observador some depois de
cada reinicialização e precisa ser iniciado de novo em uma sessão de depuração que você fecha depois. Duas coisas
falham em silêncio quando você faz isso: o script precisa ser desanexado da sessão `adb shell`, ou morre com ela, e
um supervisor não deve iniciar uma segunda cópia. Não resolva a reinicialização deixando o ADB por TCP ligado para
que algo local possa reiniciá-lo — a porta 5555 acessível pela rede local é um shell na TV para qualquer coisa na
rede, e é por isso que o passo final no [README](../../README.pt-BR.md#perguntas-frequentes) o desliga.

## O botão Netflix ainda abre a Netflix, e um assistente de teclas nunca o vê (TCL UnionTV)

**Visto em:** uma TCL UnionTV (`ro.product.model` UnionTV, Android 9, `PPR2.180905.006.A1`, controle `TCL_RC802VEM`)
com o launcher como Início e `InputKeyService` e `HomeKeyService` ambos ativados.

O botão Netflix envia o keycode 4062 (scancode 0, `deviceId=-1`). Com `4062:<package>` em `app_keys`, o
botão ainda abria a Netflix e o app mapeado nunca iniciava. O `logcat` mostra por quê:

- `interceptKeyTq keycode=4062` é registrado, e depois um `ActivityManager START ... com.netflix.ninja/.MainActivity`
  cerca de 60 ms mais tarde, **vindo do uid da própria Netflix**. O firmware envia a tecla ao `NetflixKeyReceiver`
  da Netflix (ação `com.netflix.ninja.intent.action.NETFLIX_KEY`, uma permissão `signature|privileged`), e a Netflix
  se inicia antes que qualquer janela receba a tecla.
- `pm disable com.netflix.ninja/.NetflixKeyReceiver` é recusado para o usuário shell (`Shell cannot change
  component state`). Desativar o app inteiro funciona: `pm disable-user --user 0 com.netflix.ninja` (desfaça com
  `pm enable com.netflix.ninja`). Faça isso só se a pessoa não usa a Netflix.
- Com a Netflix desativada, o botão não faz nada, e o `logcat` mostra `Unhandled key: win=Window{... com.gathin.tvhome/...MainActivity}, keyCode=4062`:
  a tecla chega à janela em foco, mas os dois assistentes de acessibilidade ainda nunca a recebem, então `app_keys`
  não tem efeito. Ao que parece, o firmware injeta essa tecla depois do filtro de entrada em que os assistentes ficam.

Portanto, neste aparelho só a janela em foco pode responder ao botão, e só enquanto a tela Início está na frente. Descubra
primeiro o keycode (`tools/tv.py 'logcat -d -v time | grep interceptKeyTq'` logo depois de apertar o botão),
porque `getevent -lt` não o mostrou nas capturas feitas aqui.

## O botão TV não faz nada e nenhum app chega a ver a tecla (TCL Google TV)

**Visto em:** uma TCL 55Q7D Pro (modelo "Smart TV Pro", `G08_4K_GB`, Google TV 14, firmware
`UTT2.250416.001 AU02`, controle `BT_RC833A_B5`) com `com.google.android.apps.tv.launcherx` desativado e o
launcher daqui como Início, `InputKeyService` vinculado.

Apertar o ícone de TV não fazia absolutamente nada: `topResumedActivity` continuava na tela Início, nenhuma lista de
entradas abria e nenhuma intent `VIEW_INPUTS` era enviada. O `getevent` mostra a tecla como `KEY_UNKNOWN` (o
controle informa o scancode 240 para todas as teclas) com `usageCode 0x000c005b`; o `TclKeyLayoutMap` mapeia isso
para o keycode **4001**. A tecla nunca chega a uma janela, porque o gerenciador de atalhos da própria TCL, dentro do
`system_server`, a pega antes da entrega:

```
I/TclShortCutKeyManager: handle custom key in press down:4001
I/TclShortCutKeyManager: start PackageName:null
W/ContextImpl: Calling a method in the system process without a qualified user:
    android.app.ContextImpl.startForegroundService:1917
    com.android.server.policy.TclShortCutKeyManager.handleKeyBehavior:693
    com.android.server.policy.TclShortCutKeyManager.handleShortCutKeyProto:572
I/TclShortCutKeyManager: not continue dispatch
D/WindowManager: handleKeyBeforeDispatching keyCode=4001 disable
```

`start PackageName:null` é o problema todo: o pacote que o atalho deveria iniciar está vazio neste build, então
nada acontece e nenhum outro componente é avisado. O app de TV não é o culpado —
`am start -n com.tcl.tv/com.tcl.player.TVActivity` mostra a TV ao vivo, e sua entrada é
`com.tcl.channelplus/com.tcl.iptv.service.InputService` (rótulo "Live TV"), que `dumpsys tv_input` lista com uma
sessão pertencente a `com.tcl.tv`. Faça isso primeiro: separa um app de TV ao vivo quebrado de uma tecla que nunca
chega.

**Correção:** com a filtragem de teclas do assistente no padrão — a opção em si, e o que ela custa, estão em
[Um assistente de teclas está vinculado e um botão do controle mantido pressionado parou de repetir](#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir)
— o assistente de acessibilidade ainda recebe a tecla antes que a política a consuma, então mapeie-a em `app_keys`. O
destino precisa ser uma entrada `package/.Activity`, porque a entrada leanback de `com.tcl.tv` não é `TVActivity`:

```json
"app_keys": ["4001:com.tcl.tv/com.tcl.player.TVActivity"]
```

Isso exige o `InputKeyService` (`INPUT_KEY_SERVICE=1`), e o botão então abre a TV ao vivo a partir de qualquer app.
Verificado com o controle real. Um destino `input:com.tcl.channelplus/com.tcl.iptv.service.InputService` também
funciona quando `live_tv_package` está definido, mas a atividade direta é o que foi testado aqui. Descubra o keycode
de um botão como este com `tools/tv.py 'logcat -d -v time | grep TclKeyLayoutMap'` enquanto o aperta — o `getevent`
sozinho mostra todas as teclas do controle da TCL como `KEY_UNKNOWN`.

## A tecla TV não faz nada, e o serviço de EPG da própria TCL responde a ela (TCL Android TV 11)

**Visto em:** uma TCL 40S5400A (`C06`, produto `C06_2K_GB`, Android TV 11, build `AR2101` / `AR21`, software TCL
`V8-T221T05-LF1V361`) com o `com.google.android.tvlauncher` original desativado e o launcher daqui como Início, nenhum
serviço de acessibilidade vinculado, e o controle infravermelho `TCL_RC902V_U1`
([#4282](https://github.com/Gathin23/cleanyourtv/issues/4282)).

A tecla TV não fazia nada na tela Início e a TV ao vivo não abria. É o sintoma do aparelho Google TV acima por uma cadeia
diferente: nesta placa o `getevent` chama a tecla de `KEY_EPG` (todas as teclas do controle daquele aparelho
voltavam como `KEY_UNKNOWN`), o `TclKeyLayoutMap` a mapeia para o keycode **4001**, e o tratador de EPG da TCL
responde a ela e para - ele inicia `com.tcl.tv/.service.GlobalKeyService`, registra
`processKeyCode: keyCode = 4001` e depois:

```
startEpg: topActivityName = com.gathin.tvhome.MainActivity isSpecialScene = false
startEpg: current is not Freeview Play
```

Então a tecla não é descartada por falta de destino: o guia só é iniciado enquanto a TV ao vivo já está na frente, e
na tela Início não há nada para ele abrir. Leia `startEpg` primeiro, com
`tools/tv.py 'logcat -d -v time | grep -i startEpg'` logo depois de apertar - é essa linha que distingue esta placa
da do `TclShortCutKeyManager` acima, que pega a tecla antes que qualquer janela a veja.

**Correção:** nesta unidade, uma regra do Key Mapper no código de tecla 4001, ação "Launch app" (abrir app)
`com.tcl.tv`, com "Don't override default action" (não substituir a ação padrão) deixado ligado, para que o guia
ainda abra dentro da TV ao vivo. `app_keys` não foi testado aqui, porque nenhum assistente de teclas estava
vinculado, então o caminho que a entrada acima documenta não foi testado nesta placa, e não descartado. Se o
launcher original abria a TV ao vivo com esta tecla não pôde ser verificado depois da troca, então um launcher que
trate o keycode 4001 na tela Início é um pedido naquela issue, não uma regressão corrigida aqui.

## A lista de entradas mostra o HDMI 1 vazio como conectado, e um dispositivo no HDMI 2 em lugar nenhum (TCL UnionTV)

**Visto em:** uma TCL UnionTV (`ro.product.model` UnionTV, Android 9, `PPR2.180905.006.A1`), com o launcher como
Home e sua configuração padrão.

O firmware coloca o estado de cada porta HDMI na porta errada: a entrada "HDMI 1" sempre informa conectado, a
entrada "HDMI 2" acompanha o HDMI 1 físico, e um dispositivo no HDMI 2 físico não muda nada. A lista de dispositivos
CEC continua certa (um Steam Deck no HDMI 2 é informado na porta 2). A causa provável é que o firmware numera
`hdmi_port` a partir de 0, enquanto o CEC numera as portas a partir de 1. O shell não consegue corrigir: o
mapeamento fica no serviço de entradas de TV da TCL, em uma partição verificada e assinada.

Correção: `inputs_cec_state_only` true em `config.xml` e recompile, ou `"inputs_cec_state_only": true` no
`config.json` de um tema. As portas HDMI simples então não mostram estado, e só as linhas de dispositivos CEC
mostram o seu ("Steam Deck · HDMI 2", Connected, ou seja, conectado). A contrapartida: um dispositivo sem CEC, como
um notebook, também não mostra estado. A opção e sua captura de tela: [docs/switches.md](switches.md).

## Todos os relógios param depois do botão Liga/Desliga, até reiniciar (TCL UnionTV)

**Visto em:** uma TCL UnionTV (`ro.product.model` UnionTV, Android 9, `PPR2.180905.006.A1`).

Os relógios congelam no minuto em que a TV foi colocada para dormir pela última vez com o botão Liga/Desliga,
enquanto a hora do sistema continua certa. O AlarmManager da TCL pula novos alarmes enquanto `sys.tcl.powerstatus`
está em `suspend` (logcat: `sys.tcl.powerstatus
is suspend, skip setImplLocked`) e, ao acordar, descarta o que envia `ACTION_TIME_TICK`:
`dumpsys alarm | grep mLastTick` mostra o último tique no minuto em que o botão foi apertado. Antes do Android 12, um
`TextClock` só avança com esse tique.

O launcher redesenha os próprios relógios a cada minuto, e quando a tela volta a ligar, no Android 11 e anteriores,
então a tela Início e a proteção de tela de relógio mantêm a hora certa. Os relógios de outros apps continuam congelados.
Tirar a TV da tomada, ou definir a hora uma vez, rearma o tique até a próxima vez que o botão for apertado:
`tools/tv.py "cmd alarm set-time $(( $(date +%s) * 1000 ))"` (a conta é feita no computador: no shell da TV ela
estoura o limite).

## Um assistente de teclas está vinculado e um botão do controle mantido pressionado parou de repetir

Segure o volume para cima ou para baixo e o volume anda um passo por toque em vez de subir em rampa. O controle pode
estar bom, e o debloat também: a rampa volta no momento em que nenhum serviço de acessibilidade que filtra teclas
está vinculado, e `getevent -lt` mostra se a repetição ainda chega do controle enquanto o botão está pressionado. Em
uma TCL 55P71B Pro (`G09`, Google TV 12, `STT2.230203.001.AS23`, #763), foi tudo ou nada - `HomeKeyService`
sozinho, `InputKeyService` sozinho e os dois juntos quebraram a repetição, com `settings put secure
enabled_accessibility_services ''` mais `accessibility_enabled 0` restaurando-a. Os dumps mostram
`capabilities=8` (`CAPABILITY_CAN_FILTER_KEY_EVENTS`), então a plataforma encaminha toda tecla por um caminho de
filtro que descarta as repetições, antes que um app as veja; os assistentes do próprio launcher retornam `false`
para teclas que não mapeiam, então não estão consumindo a tecla de volume. O mesmo foi relatado em uma Xiaomi
MiTV-MOSR4 (`irobot`, Android 11, `RTM5.220609.003.1265`) com os assistentes do próprio launcher, os dois e só o
`InputKeyService` (#944), em que a lista vazia não foi testada porque também desliga os botões para os quais os
assistentes foram instalados. Uma Xiaomi Mi TV 4A (`MiTV-MOOQ1`, `tarzan`, MediaTek, Android TV 10,
`QTG3.200305.006.6148`, #2446) faz o mesmo só com o `InputKeyService`, e ali a lista vazia foi testada: segurar o
Volume + voltou a subir em rampa com `accessibility_enabled 0`, e o assistente gravado de volta o fez andar passo a
passo outra vez. Nesse aparelho, o assistente também é quem responde à tecla de entrada, porque o `GlobalKey` do
firmware inicia `VIEW_INPUTS` com o componente
`com.google.android.tvlauncher/.inputs.InputsPanelActivity` gravado nele, então, sem o launcherx, essa
tecla fica morta; `INPUT_KEY_SERVICE=1` com `handle_view_inputs` traz o botão de volta consumindo a tecla de entrada
e iniciando uma nova intent `VIEW_INPUTS` sem componente, não respondendo à intent explícita do firmware. Um onn 4K
Streaming Box (`YOC`, Google TV 14, `URO4.260304.011.B1.15051976`) faz o mesmo só com o
`HomeKeyService`; ali, `key_filter` false (config.xml ou um tema) trouxe a repetição de volta com o assistente
ainda vinculado, então um assistente mantido para algo que não sejam teclas não precisa custá-la. Uma Hisense 75U75N
(`hengshan`, Google TV 12, `STT2.230310.002`) só com o `HomeKeyService` também faz isso, e seu log mostra para onde
vai a repetição: o filtro entrega as teclas de volume primeiro à política de janelas, a política da Hisense envia o
passo por CEC e consome a tecla, então nenhum assistente a vê e nada se repete (a nota da G09 traz o log). A soundbar
não é a condição: aquela unidade tinha uma, enquanto uma 55U7N com a mesma placa e o mesmo build anda um passo por
toque só com o `HomeKeyService` e sem soundbar no relato (#1326), então o passo por CEC é a explicação de uma unidade
para uma tecla que a política pega, não a causa. A 55U7N também mostra para onde vão os botões de app dessa placa:
com o launcherx desativado, o `GlobalKeyReceiver` da própria Hisense recebe 295, 607 e 606 e nada abre, então só um
assistente responde a eles ([as notas da hengshan](examples/hisense-u75-hengshan/README.md)); a captura dela com
tecla mantida pressionada não foi feita. Uma TCL 55Q77K (`G08_4K_US`, Google TV 14, `UTT2.250416.001 AU16`,
alto-falantes da TV, sem soundbar) também anda um passo por toque só com o `InputKeyService`. Nesse aparelho,
Configurações (83), Netflix (4062), Prime Video (4099) e Apple TV (4160) ainda chegam à janela em foco com o
launcherx desativado, então a tela Início poderia responder a elas sem um assistente, enquanto o YouTube é `BUTTON_3`, uma
tecla global que o Android entrega ao launcherx antes de qualquer janela
([as notas da G08 dos EUA](examples/tcl-g08-us-google-tv/README.md#as-teclas-do-controle-com-o-launcherx-desativado)).
Confira o estado primeiro, não o regrave às cegas:

```sh
tools/tv.py 'settings get secure enabled_accessibility_services'
tools/tv.py 'settings get secure accessibility_enabled'
tools/tv.py 'dumpsys accessibility'
```

Isto é uma contrapartida, não um defeito a corrigir: os botões para os quais os assistentes existem (um botão de
engrenagem que envia `KEYCODE_NOTIFICATION` 83, botões de app que enviam keycodes do fabricante como 4062) eram
atendidos pela tela inicial original, então, em um aparelho cuja lista desativou o launcherx, só um assistente pode
responder a eles. Ou você mantém a repetição e instala sem `INPUT_KEY_SERVICE=1`/`HOME_KEY_SERVICE=1`, ou mantém os
botões e aceita um passo por toque, ou deixa o launcherx ativado e não vincula nada, ou mantém os serviços vinculados
e os impede de filtrar: `"key_filter": false` no `config.json` de um tema — o mesmo booleano em `config.xml` para uma
recompilação — faz com que eles abandonem `FLAG_REQUEST_FILTER_KEY_EVENTS` em tempo de execução, então a rampa volta
e os botões que eles tratavam ficam mortos, a mesma contrapartida sem uma gravação com `settings`. Grave de volta
exatamente a string que a primeira leitura imprimiu; a lista vazia também desvincula o TalkBack. Bissecção, keycodes
e limites: [a nota da G09](devices/tcl-55p71b-g09-key-repeat.md).

Uma pausa mantém os dois ao preço do primeiro passo. Em uma Xiaomi MOEU0 (Google TV 14), a política anda um passo
por toque enquanto um assistente filtra, e nenhum assistente vê as teclas de volume, então `consume_volume_keys` não
consegue repeti-las. Os botões Netflix (289), Prime Video (290) e YouTube (296), Apps e a engrenagem do controle são
teclas globais que nunca chegam a uma janela: `mitv.service` inicia a Netflix e o Prime Video pelo pacote, e seu
tratador da engrenagem está vazio. `"volume_pauses_filter":
true` (o mesmo booleano em `config.xml`) faz toda mudança de volume interromper a filtragem por 4 s. O primeiro toque
anda um passo, um toque ou uma pressão contínua dentro desses 4 s repete normalmente, e os botões voltam a funcionar
quando a pausa termina.

Uma soundbar em HDMI ARC aponta para o outro lado. Em uma Haier H75S5UG (`HaierATVT32DVB`,
Android TV 14, `UKNV.260408.001`), com o volume indo para a soundbar por ARC, `"consume_volume_keys": true` fez um
toque mover a soundbar dois passos, e a tecla mantida pressionada deixou de subir em rampa. Já
`"volume_pauses_filter": true` trouxe a rampa de volta: o primeiro toque depois de uma pausa anda um passo, um toque
ou uma pressão contínua dentro de 4 s repete, e o botão azul da casa, que o assistente mapeia por `app_keys`, não faz
nada durante esses 4 s depois de um toque no volume.
Com uma soundbar em ARC, tente `volume_pauses_filter` primeiro.

Onde é o launcherx que responde aos botões, mantê-lo ativado e redirecionar sua tela inicial mantém os dois. Em uma
Sony BRAVIA VU3 (`BRAVIA_VU3_4K`, Google TV 14, `UKR1.240726.001`), os botões Netflix, YouTube, Prime Video e YouTube
Music são teclas globais (`BUTTON_4`, `BUTTON_14`, `BUTTON_2`, `BUTTON_15`) encaminhadas para
`com.realtek.advancesetting`, que em um Google TV repassa cada abertura ao `GlobalButtonLaunch_Receiver` do launcherx
e a descarta quando o launcherx está desativado. O `InputKeyService` com os scancodes deles em `app_keys` abriu os
quatro, mas custou a rampa, e a tecla de volume nunca chegou ao assistente, então `consume_volume_keys` não conseguiu
repeti-la. O launcherx ativado, `stock_home_redirect` apontando para ele, `key_filter` false e o `HomeKeyService`
vinculado deram os botões, a rampa e a nova tela Início juntos ([as notas da VU3](examples/sony-bravia-vu3/README.md)).

Um [acompanhamento da Sony KD-55X9000H com firmware PA](devices/sony-kd-55x9000h.md#acompanhamento-posterior-das-teclas-do-controle-24-de-outubro-de-2026) no Android 12 reproduziu o mesmo conflito entre filtro e repetição com um fork pessoal. Sua captura simultânea de kernel e callback viu o volume mantido pressionado no hardware, mas nenhuma das direções do volume no assistente. Um experimento separado, com layout salvo, manteve os Apps e o volume nativo sem filtragem de teclas; ele exige o app complementar e a entrada na Biblioteca desse fork, reserva uma categoria de abertura de aplicativos e não foi testado com reinicialização/suspensão/reconexão. Não é uma opção padrão deste repositório.

A mesma configuração funciona em um Google TV Streamer (ali o YouTube é uma tecla global para o launcherx) e em uma
Philips Google TV TA5, com um passo a mais na Philips: veja a próxima entrada.

Uma Xiaomi MiTV-MZTU0 (Google TV 14, #3360) teve o botão YouTube, a tela Início, o botão Configurações e a rampa juntos
sem nenhum assistente de teclas vinculado: o launcherx ativado para o botão YouTube, mas mantido fora do segundo
plano com duas app-ops, o `com.xiaomi.tvqs.overseas.y24` da Xiaomi ativado para o botão Configurações, e a tela
inicial do Google TV mandada de volta por um assistente separado que não filtra teclas
([as notas da MZTU0](devices/xiaomi-tv-a-pro-43.md#os-botões-do-controle-sem-nenhum-assistente-de-teclas-vinculado-28-de-novembro-de-2026)).

## Uma tecla segurada continua depois de solta, a cada poucos minutos, com um assistente de teclas vinculado (TCL)

- **Uma tecla de seta ou de volume segurada às vezes continua depois de solta, e os toques curtos feitos nesse
  intervalo acontecem todos de uma vez alguns segundos depois.** Visto em uma TCL 65C745 (`G05_4K_GB`, Google TV 11,
  `AR2101`, software `AR23`) com o `HomeKeyService` filtrando teclas. Um assistente que filtra teclas faz todas elas
  passarem pelo filtro de entrada do Android, e no Android 11 esse filtro roda na thread principal do
  `system_server`. Quando essa thread está ocupada, todas as teclas esperam. Sem um assistente que filtra, as teclas
  não passam por ali, e uma travada curta não é percebida. No `logcat`, a travada é uma linha `Looper`; depois, as
  teclas enfileiradas durante ela são despachadas juntas:

  ```text
  19:31:44.380 TclPhoneWindowManager: handleKeyBeforeQueueing, key = 19, down = true
  ...          (six more presses queued, none dispatched)
  19:31:46.226 Looper: Slow dispatch took 2015ms main h=android.os.Handler c=android.app.AlarmManager$ListenerWrapper@d724a87
  19:31:48.236 Looper: Slow dispatch took 2011ms main h=android.os.Handler c=android.app.AlarmManager$ListenerWrapper@8f3c285
  19:31:48.242 ActivityManager: forbid bind service ComponentInfo{com.google.android.youtube.tvkids/com.google.android.libraries.youtube.tv.recommendations.RecommendationService}
  19:31:48.242 JobScheduler: Error executing JobStatus{c2ae44b #u0a97/1 com.google.android.youtube.tvkids/...}
  19:31:48.254 Looper: Drained
  19:31:48.254 TclPhoneWindowManager: handleKeyBeforeDispatching, key = 19, down = true, repeatCount = 0
  ```

  A causa nesse aparelho era o YouTube Kids. Seu job periódico `RecommendationService` estava mais de dois dias
  atrasado, então o JobScheduler o executava de novo a cada poucos minutos. O `TclAppBoot` da TCL bloqueia o vínculo
  ("forbid bind service"), o job falha, e cada tentativa segurava a thread principal por cerca de 2 s. Todas as
  travadas em três capturas foram seguidas pela falha desse job, e nenhum outro job falhou. Com
  `com.google.android.youtube.tvkids` desativado (`pm disable-user --user 0`), uma captura não mostrou nenhuma
  travada pelo resto da sessão, onde antes havia uma a cada poucos minutos. Pergunte antes de desativá-lo: o YouTube
  Kids é um app da família, e o Google agora coloca os perfis do YouTube Kids dentro do app normal do YouTube. Para
  encontrar o app em outro aparelho, procure a travada e o job que falha logo depois dela:

  ```sh
  TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'logcat -d | grep -E "Slow dispatch took [0-9]{4}ms main|Error executing JobStatus|forbid bind service"'
  ```

- **No mesmo aparelho, a barra de volume às vezes para enquanto o volume é segurado e depois pula vários níveis.**
  Isso não é atraso de tecla: o volume em si muda na hora, um nível por repetição. O serviço de áudio da TCL
  (`AudioInvoke`, no SystemUI) grava cada novo nível pelo seu middleware (`app_save_volume_for_device`)
  antes de atualizar a barra. Em uma captura, 4 de 724 gravações levaram de 0,45 a 1,56 s, e a barra esperou por
  cada uma. Quem faz isso é o firmware; um launcher ou uma lista não consegue mudar.

## Os botões de apps pararam de funcionar depois que o launcherx foi reativado para o redirecionamento

- **Netflix, YouTube e Prime Video não faziam nada depois que o launcherx foi ativado de novo**, embora
  funcionassem com ele desativado. Visto em uma Philips Google TV TA5 (`PH1M_WW_9972`, Google TV 14,
  `UKN2.241117.001`): com o launcherx ativado, o `org.droidtv.GlobalKey` entrega essas aberturas ao launcherx, e o
  Android as bloqueia como inícios de activity em segundo plano enquanto este launcher está na frente. O `logcat`
  mostra `START u0 ... com.netflix.ninja ... from uid <launcherx> (BAL_BLOCK) result code=102`. Permitir que o
  launcherx se sobreponha a outros apps o isenta disso:
  `appops set com.google.android.apps.tv.launcherx SYSTEM_ALERT_WINDOW allow` trouxe os três de volta, e a permissão
  continua depois de reiniciar. Desfaça com `appops set ... SYSTEM_ALERT_WINDOW default`.
- **Um botão que envia `android.intent.action.ALL_APPS` agora mostra um seletor**, porque o launcherx também
  responde a essa ação. Escolha uma vez o que você quer com "Always" (Sempre).

## A tela Pair do Bluetooth ignora o OK enquanto um assistente de teclas está vinculado

Ao parear um fone ou um controle: Settings > Remotes & Accessories > Pair accessory (Configurações > Controles e
acessórios > Parear acessório) abre a tela Pair/Cancel (Parear/Cancelar)
(`com.android.tv.settings/.accessories.BluetoothPairingDialog`), "Pair" parece selecionado, e OK, Para cima e Para
baixo não fazem nada. Pressione **Direita**, depois OK, e o pareamento acontece; sem nenhuma tecla, o vínculo expira
após cerca de 30 s (`bondStateChangeCallback: Status: 9 ... newState: 0`). Visto em uma Polaroid AI PONT (Changhong
`redwood`, MediaTek mt5867, Android TV 11, `RTMA.250416.071`, #3155) com o `HomeKeyService` vinculado para
`power_on_home`: `getevent -lt` mostra os toques chegando à TV, e com
`settings put secure enabled_accessibility_services ''` mais `accessibility_enabled 0` o OK pareia na hora. Nem o OK
nem o direcional estão mapeados em `config.xml`, então parece ser da mesma família de
[um botão segurado que parou de repetir](#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir)
(#763, #944): um serviço vinculado que filtra teclas (`capabilities=8`) altera a entrega de teclas ou de foco
nesse firmware mesmo para teclas em que o assistente retorna `false`.

Nem todo aparelho apresenta isso: um Xiaomi TV Box S 3rd Gen (MiTV-AFMU0, Amlogic, Google TV 14,
`V816.0.11.0.UZFAABX`, #3155) pareou fones Bluetooth só com o OK na mesma tela Pair, com o `HomeKeyService` vinculado
(`capabilities=8`) e launcherx e setupwraith desativados - o `BluetoothPairingDialog` apareceu às 20:50:53.4
e o vínculo foi de `BOND_BONDING` a pareado às 20:50:56.7, sem nenhum toque em Direita. Isso aponta para o firmware
MediaTek / Android TV 11, e não para um assistente de teclas vinculado por si só.

Contorno: pressione **Direita** primeiro na tela Pair, depois OK. Ou desligue o assistente durante o pareamento e
religue depois (anote antes o que `tools/tv.py 'settings get secure enabled_accessibility_services'` imprime, e
coloque esse valor de volta com `settings put`).

## Todas as teclas do controle morrem a cada poucos dias, e só a de energia continua funcionando (TCL RTD2851)

**Visto em:** uma TCL que se identifica como "Smart TV" / `BeyondTV4` (`R51MT08`, Realtek RTD2851, tipo de cliente
`TCL-NA-RTD51M-S1`, `V8-R51MT08-LF1V049`, Android TV 11, patch de segurança 2023-03-05) - a plataforma da
[lista da 65Q650G](../../examples/tcl-65q650g/debloat.txt) em um build mais antigo, com um controle `BT_RC923A_B1` onde
aquela unidade tinha um `BT_RC813_M1` ([#4712](https://github.com/Gathin23/cleanyourtv/issues/4712)). A pessoa dona
da TV aplicou os grupos 1, 1b, 2 e 3 dessa lista - `com.tcl.guard` entre eles - mais `com.tcl.tv.tclchannel` e
`android.autoinstalls.config.google.gtvpai`, definiu o launcher daqui como Início com o launcherx desativado, vinculou
os dois assistentes de teclas (`INPUT_KEY_SERVICE=1`, `HOME_KEY_SERVICE=1`, `app_keys` para Netflix, YouTube, Prime
Video e Apple TV, `settings_key_scancodes 233`), e passou em todas as verificações e em uma reinicialização.

A partir de quatro dias depois, a cada poucos dias, todas as teclas morriam ao mesmo tempo - no controle Bluetooth e
no controle do app Google Home em um celular - enquanto a de energia continuava funcionando, e desligar a TV da
tomada por 60 segundos trazia o resto de volta até a falha seguinte. Em 30 de novembro, o aparelho entrou no menu de
recuperação e foi restaurado de fábrica.

**Não é o pareamento que se perde**, e é por isso que parear o controle de novo e recolocar as pilhas é a primeira
hora gasta no lugar errado: o controle do celular morreu junto, e o próprio processo Bluetooth do sistema estava
sendo morto. Durante uma falha, `com.android.bluetooth` tinha recebido SIGKILL 16 vezes em intervalos de
aproximadamente 25 segundos (06:56-07:07), com motivo `SIGNALED` e sem descrição; `com.tcl.tcl_bt_rcu_service`, o
serviço do controle BT, tinha sido morto dez minutos antes. O que os matou não foi determinado. O dump que deu
resposta foi `dumpsys activity exit-info`; o dropbox da TV estava vazio e o trace de ANR não pode ser lido como
`shell`, então é isto que se deve executar enquanto um aparelho está em falha:

```sh
tools/tv.py 'dumpsys activity exit-info com.android.bluetooth'
tools/tv.py 'dumpsys activity exit-info com.tcl.tcl_bt_rcu_service'
```

Duas explicações não se encaixam. As mortes são `SIGNALED` sem descrição, não mortes por pouca memória; as primeiras
mortes `LOW_MEMORY` do aparelho só aparecem depois da data do debloat, e os registros de mortes do TGuard param ali -
então nem o `lmkd` nem os registros do próprio limpador as explicam. O `com.tcl.guard` de fato registra receivers
para o estado do adaptador Bluetooth e do vínculo, a conexão/desconexão do controle e a volta da espera, então é o
primeiro processo de que se deve suspeitar; reativá-lo em 27 de novembro não impediu a falha seguinte, e é até aí que
este relato vai.

Restam os assistentes de teclas como a diferença em relação ao aparelho mais próximo que comprovadamente funciona
bem: [#3876](https://github.com/Gathin23/cleanyourtv/issues/3876)
é uma BeyondTV4 G03 com `com.tcl.guard` desativado e nenhum assistente vinculado, e ficou estável. Dois aparelhos,
uma comparação, nenhum teste - leia isso como a primeira coisa a verificar, não como a causa. Um controle BT que morre
a cada poucos dias não é um custo que uma lista deva carregar: se as mesmas linhas de morte aparecerem em outra
unidade, vale abrir uma issue com o build e as duas saídas de `exit-info`.

## Os botões de apps derrubam o próprio serviço de teclas da TV em um aparelho com um segundo usuário (Skyworth/Coocaa)

**Visto em:** uma Coocaa Y74 Pro 65" que se identifica como Skyworth `SWTV-24AE-4K`, produto `SW10_TG`, dispositivo
`eleonas` (MediaTek MT5896), Google TV 14, build `UKN4.250714.140` - a placa e o produto da
[lista da Motorola SWTV-24AE-4K](../../examples/motorola-swtv-24ae-4k/debloat.txt).

Com o launcherx desativado, as teclas de atalho de engrenagem e de entrada do controle derrubavam o serviço de teclas
persistente da Skyworth, `com.smartdevice.global.service` (`/system_ext/app/TvGlobalService/TvGlobalService.apk`,
`flags=[ SYSTEM HAS_CODE PERSISTENT ALLOW_CLEAR_USER_DATA ]`), com uma `NullPointerException` a cada toque.
Alguns toques depois, o `RescueParty` chegou a `RESET_SETTINGS_UNTRUSTED_DEFAULTS`, que desligou os assistentes de
acessibilidade do launcher; os níveis seguintes são uma reinicialização e depois um pedido de restauração de fábrica.
Reativar o launcherx parou isso na hora.

A causa é a verificação de KidMode do `SkwGlobalKeyReceiver`, `x1.a.c()`: quando existe mais de um usuário do Android
(`UserManager.getUsers().size() > 1`), a configuração inicial está concluída e a TV não está no modo offline, ela
obtém um cliente de content provider para o `LiveTvContentProvider` do launcherx e o consulta. Com o launcherx
desativado, esse cliente é nulo, e só `RemoteException` é capturada, então o receiver lança a exceção. O `logcat`
mostra tudo:

```text
E ActivityThread: Failed to find provider info for com.google.android.apps.tv.launcherx.live.data.contentprovider.LiveTvContentProvider
E AndroidRuntime: java.lang.NullPointerException: Attempt to invoke virtual method 'android.database.Cursor android.content.ContentProviderClient.query(...)' on a null object reference
E AndroidRuntime:   at x1.a.c(Unknown Source:150)
E AndroidRuntime:   at com.smartdevice.global.service.receiver.SkwGlobalKeyReceiver$a.c(Unknown Source:231)
W RescueParty: Attempting rescue level RESET_SETTINGS_UNTRUSTED_DEFAULTS
```

É esse segundo usuário que decide: a unidade em que isso aconteceu tinha um perfil do Google TV que sobrou
(`UserInfo{10:new_user}`, sem contas) de uma troca de contas Google durante a configuração inicial, e o relato sugere
que é por isso que a mesma placa em `examples/motorola-swtv-24ae-4k` funcionava bem. Um perfil inativo é bastante
comum - várias listas em `examples/` registram o mesmo `new_user` - então, antes de desativar o launcherx em uma
dessas placas, leia os usuários:

```sh
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm list users'
```

- **Só o usuário 0:** a lista se aplica como está.
- **Um perfil que sobrou e ninguém usa:** `pm remove-user <id>` não mexe no usuário 0 e, sem esse perfil, launcherx
  e setupwraith puderam ser ambos desativados e as teclas de atalho pararam de travar. Os dados desse perfil vão
  embora com ele, então verifique antes quem o adicionou.
- **Um perfil que alguém usa:** mantenha o launcherx e aponte `stock_home_redirect` para
  `com.google.android.apps.tv.launcherx`, o caminho descrito em
  [Um assistente de teclas está vinculado e um botão do controle mantido pressionado parou de repetir](#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir);
  com o launcherx de volta, ele mesmo responde aos botões de apps, e
  [Os botões de apps pararam de funcionar depois que o launcherx foi reativado para o redirecionamento](#os-botões-de-apps-pararam-de-funcionar-depois-que-o-launcherx-foi-reativado-para-o-redirecionamento)
  é a seção para esse caso.

Se já aconteceu, `pm enable --user 0 com.google.android.apps.tv.launcherx` traz as teclas de atalho
de volta, e os assistentes que o `RescueParty` desligou são o caso de
[Assistente de acessibilidade ativado, mas o botão do controle não faz nada](#assistente-de-acessibilidade-ativado-mas-o-botão-do-controle-não-faz-nada).

É o logcat de uma unidade em um build: nenhuma outra placa foi relatada ainda.

## Um aviso a cada vez que a TV liga, e o sistema não deixa bloqueá-lo

- **"Switching to audio system. We recommend using an Ultra High Speed HDMI cable."** (Mudando para o sistema de
  áudio. Recomendamos usar um cabo HDMI Ultra High Speed.) por dois segundos toda vez que a TV liga, com uma soundbar
  no HDMI eARC, seja qual for o cabo. Visto em uma Philips Google TV TA5 (`PH1M_WW_9972`,
  Google TV 14, `UKN2.241117.001`). Ele vem de `org.droidtv.tv.tpvaudiomanager`, cuja importância de notificação
  é fixa (`fixedImportance=true` em `dumpsys notification`), então seu canal não pode ser desligado;
  `appops set <pkg> POST_NOTIFICATION ignore` e o Não perturbe também não o impediram. No Google TV, é o launcherx
  que desenha esses avisos. Tirá-lo de `android.app.role.SYSTEM_TELEVISION_NOTIFICATION_HANDLER`
  (`cmd role remove-role-holder`) escondeu o aviso até a inicialização seguinte, quando a função voltou. Revogar o
  acesso do launcherx às notificações (o listener) se manteve entre reinicializações:

  ```bash
  TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'cmd notification disallow_listener com.google.android.apps.tv.launcherx/com.google.android.apps.tv.launcherx.coreservices.notificationlistener.TvNotificationListenerService'
  ```

  Todas as outras notificações do Google TV na tela vão embora junto. Desfaça com `allow_listener` e o mesmo
  componente. Com o launcherx desativado para usar este launcher, verifique antes se o aviso chega a aparecer.

## A tecla de energia não acorda a TV enquanto o assistente de teclas está vinculado

O botão de energia do controle não faz nada enquanto a TV está em espera, e só o botão do próprio aparelho a acorda.
Visto em uma TCL `tc8000_ay30a2` (Android 11, `RQ3A.210705.001.2024101221`, #1387), em que, segundo o relato, um
serviço de acessibilidade que filtra teclas e continua vinculado com a tela desligada engolia a tecla de energia. O
launcher pode recolher o próprio assistente durante a espera em vez de perdê-lo de vez: com
`HOME_KEY_SERVICE=1` na instalação, quando a tela desliga o `HomeKeyService` se retira da lista de acessibilidade, e
a primeira vez que a tela liga o coloca de volta, então as teclas a que ele responde continuam funcionando sempre que
a tela está ligada. Vem desligado por padrão; três gravações o ligam, e nenhuma delas faz parte de uma instalação
comum:

```sh
tools/tv.py 'pm grant com.gathin.tvhome android.permission.WRITE_SECURE_SETTINGS'
tools/tv.py 'cmd notification allow_listener com.gathin.tvhome/.GuardRevival'
tools/tv.py 'am broadcast -a com.gathin.tvhome.GUARD -n com.gathin.tvhome/.GuardConfig --ez guard_off_in_standby true'
# para desligar de novo:
tools/tv.py 'am broadcast -a com.gathin.tvhome.GUARD -n com.gathin.tvhome/.GuardConfig --ez guard_off_in_standby false'
```

O broadcast imprime `guard_off_in_standby=true` de volta, então dá para ler a resposta sem reiniciar. As
duas primeiras gravações são o que faz a opção sobreviver, então leia o porquê:

- `WRITE_SECURE_SETTINGS` é o que permite ao launcher gravar o assistente de volta na lista quando a tela liga.
  Sem ela, o `GuardKeep` desiste em silêncio e o assistente fica desligado depois da primeira espera, o que parece
  o assistente ter morrido. `RESTORE_KEY_SERVICES=1` na instalação (`-RestoreKeyServices` no Windows)
  já a concede ([a seção sobre forçar a parada](#assistente-de-acessibilidade-ativado-mas-o-botão-do-controle-não-faz-nada)),
  e uma instalação sem isso retira a permissão, inclusive a concedida à mão acima; portanto, com a opção
  ligada, passe esse parâmetro em toda reinstalação.
- `GuardRevival` é o listener que o sistema vincula de novo quando o processo some, e um firmware que mata
  apps de terceiros na espera leva junto a vigilância de quando a tela liga. É esse novo vínculo que a rearma.

Com a opção ligada, o `dumpsys accessibility` não citar `com.gathin.tvhome/.HomeKeyService` durante a
espera é a opção funcionando, não uma falha: acorde a TV e leia de novo. Só esse assistente se recolhe;
o `InputKeyService` continua filtrando, então o botão de entrada ainda funciona.

Um botão de energia que não faz absolutamente nada com a TV **ligada**, e cujo toque longo abre o diálogo de
desligamento, é outra falha: [uma TCL 43BP615 cujo launcher original desligava a TV com um toque](#um-toque-na-tecla-de-energia-não-faz-nada-e-um-toque-longo-abre-o-diálogo-de-desligamento).

## Um toque na tecla de energia não faz nada e um toque longo abre o diálogo de desligamento

Um toque no botão de energia do controle não faz nada, e um toque longo mostra a confirmação de desligamento
do Android em vez de desligar o aparelho, sendo que o launcher original o desligava com um toque.
Verificado em uma TCL 43BP615 (BeyondTV, Android 11, SDK 30, #1608) depois de um
`launcher/build-and-install.sh` comum, sem parâmetros de assistente de teclas, e de novo com o `HomeKeyService`
vinculado por `settings put secure enabled_accessibility_services`: o diálogo apareceu nas duas vezes, então não é o
assistente que muda a tecla. A leitura de quem relatou é que a própria plataforma fica com o `KEYCODE_POWER`, na
política de janelas, antes que ele seja entregue a um aplicativo ou serviço de acessibilidade, e o launcher não
mapeia nenhuma tecla de energia (sua única menção a `KEYCODE_POWER` mantém a tecla fora da passagem do
`power_on_home`) — portanto não há entrada de `app_keys`, chave de tema nem valor de `config.xml` que recupere esse
toque. Nesse aparelho, desligar com um toque era função da tela inicial do próprio firmware e foi embora com ela.

Nada está quebrado: a instalação, o debloat e o assistente de teclas não têm relação com isso, e o diálogo de
desligamento é do Android, então a TV ainda desliga por ele. Quem quiser desligar com um toque de novo consegue isso
recolocando o launcher original — `tools/restore.sh <list> <stock launcher>` — e, ao mesmo tempo, devolve a tela Início
a ele.

## A soundbar no ARC/eARC adormece e a TV não a acorda

Uma soundbar na porta ARC ou eARC da TV pode entrar em espera sozinha depois de um período de silêncio enquanto
a TV continua ligada, e abrir um app ou um vídeo não a traz de volta até alguém acordá-la à mão.
Visto em uma Sony BRAVIA 4K VH2 (KD-55X80J, Google TV 12, `STT2.230505.001.S136`) com uma Moto 160SB na
HDMI 3 (eARC), com as configurações da própria TV já corretas (Speakers: Audio system, Audio system prioritisation
ligado, BRAVIA Sync ligado).

A TV informa o estado pelo ADB. Enquanto a soundbar dorme, os dois valores são `false`:

```sh
tools/tv.py 'dumpsys hdmi_control | grep -E "mSystemAudioActivated|mArcEstablished"'
```

Pedir o System Audio Mode por HDMI-CEC a acorda; é o mesmo pedido que a configuração Speakers → Audio system
da TV envia. A soundbar reconecta cerca de 5 a 8 segundos depois:

```sh
tools/tv.py 'cmd hdmi_control setsam on'
```

Para que isso aconteça sem um computador, um app precisa do shell: no Android 12 um app não consegue enviar CEC
por conta própria, e gravar a configuração de alto-falantes da TV exige as permissões do próprio fabricante. Isto foi
tentado na VH2 e não faz nada a partir de um app: a configuração de áudio do sistema do Android, pequenos ajustes de
volume e o serviço de áudio da Sony. O que funciona é um app que mantém a Depuração de rede ligada e se conecta ao
ADB da própria TV em `127.0.0.1:5555` com sua própria chave, que a TV pede para permitir uma vez, e executa só esse
comando quando um app abre ou uma mídia começa sem nenhuma saída `TYPE_HDMI_ARC`/`TYPE_HDMI_EARC` listada. O
[Sony BRAVIA Launcher](https://github.com/udeshvirk/sony-bravia-launcher), em [`SHOWCASE.md`](SHOWCASE.md),
faz isso (`SoundbarWaker.java`). Há um preço: a Depuração de rede fica ligada e a porta fica aberta
na rede doméstica, que o último passo do PROMPT fecha de propósito; em um aparelho com `ro.adb.secure=0`, uma porta
aberta é um shell para qualquer pessoa na rede, então só considere isso se a TV pedir para permitir cada chave nova.
Na Sony, um app pode, em vez disso, abrir o painel Home Theatre Control (`com.sony.dtv.HomeTheatreControl`) por cerca
de meio segundo, o que também acorda a soundbar e não precisa de ADB, ao custo de o painel piscar na tela.

## A soundbar fica muda depois que um console acorda a TV, e só tirá-la da tomada resolve

O som fica nos alto-falantes da TV quando um console liga a TV, e nada na TV traz a soundbar de volta.
Visto em uma Philips 70PUS8545/12 (TPM191E, `PH9M_EA_5599`, Android TV 12, `STT2.230526.001`) com uma soundbar
Philips TAB5305 na HDMI 3 (ARC) e um Nintendo Switch 2 na HDMI 1; o problema existia desde o começo, antes de
qualquer debloat. `mArcEstablished` e `mSystemAudioActivated` são `false`, como na seção acima, mas aqui a TV não
consegue enviar absolutamente nada na linha CEC. O histórico de mensagens e o log mostram isso, e ambos se perdem ao
reiniciar, então leia-os primeiro:

```sh
tools/tv.py 'dumpsys hdmi_control' | grep -E "mIsCecAvailable|mArcEstablished|\[[SRH]\]" | tail -20
tools/tv.py 'logcat -d' | grep -E "Tx notify NOT coming|EnqueueTx|Failed to send" | tail -5
```

Na captura, o `<Image View On>` do Switch e o `<Set System Audio Mode>` (on) da soundbar chegaram com menos de
200 ms entre um e outro, enquanto a TV acordava. Três segundos depois, todas as mensagens que a TV enviava falhavam
(`CEC_HAL: Tx notify NOT coming, Timeout`, `Failed to send <Report Physical Address> ... with errorCode=2`), após um
minuto a própria fila passou a recusar (`MTCEC_EnqueueTx() fail`, `send_msg Enqeue Fail ret BUSY`), nada mais foi
recebido, a lista de dispositivos CEC ficou vazia e `mIsCecAvailable` mostrava `false`. Desligar e ligar o CEC com
`settings put global hdmi_control_enabled 0` e depois `1` não resolveu, nem desconectar o cabo HDMI do Switch.
Cortar a energia da soundbar na tomada resolveu, na hora: 17 segundos depois a TV estava consultando e conversando
com o Switch de novo, então era a soundbar que prendia a linha. Ligada de volta na tomada, ela se ligou e estabeleceu
o ARC sozinha. O `cmd hdmi_control setsam on` da seção acima não foi tentado; ele precisa sair pela mesma linha.

Então, quando acontecer, tire a soundbar da tomada por uns dez segundos; a TV não precisa ser reiniciada. Para evitar
que as duas mensagens colidam, dá para desligar a opção do Switch 2 de ligar a TV e ligar a TV antes com o controle
dela. Essa forma de evitar vem de uma única captura, e nenhuma correção de firmware para a TAB5305 foi encontrada. Não
verificado: outras soundbars e consoles, e outras placas de TV.

## Ligar um Shield ou um console não liga a TV (TCL)

A TV continua desligada quando um dispositivo no HDMI é ligado, mesmo com o T-Link (HDMI-CEC) ativo e o dispositivo
configurado para ligar a TV. Com a TV já ligada, ela ainda muda para a entrada desse dispositivo. Visto em uma TCL
G08 ("Smart TV Pro", Google TV 14, `UTT2.250416.001`) com um NVIDIA Shield na HDMI 1 e uma Steam Machine na HDMI 2,
antes e depois do debloat. A TV ouve o pedido e o recusa. `<Feature Abort>` aqui é a TV respondendo "recusado", e
`tv_wake_on_one_touch_play` mostra `0`, que é o padrão desse firmware:

```sh
tools/tv.py 'dumpsys hdmi_control' | grep -E "tv_wake_on_one_touch_play|Text View On|Image View On|Feature Abort" | tail -10
#   tv_wake_on_one_touch_play (int): 0 (default: 0) [modifiable]
#   [R] ... message=<Text View On> 40:0D
#   [S] ... message=<Feature Abort> 04:00:0D:04 (ACK)
```

Ativar isso é uma configuração só, e ela sobrevive a uma reinicialização:

```sh
tools/tv.py 'cmd hdmi_control cec_setting set tv_wake_on_one_touch_play 1'
```

Isso grava a configuração do próprio Android, `hdmi_control_auto_wakeup_enabled`. A TCL também mantém uma
configuração global própria com o mesmo nome, `tv_wake_on_one_touch_play`, que continua mostrando `0` depois. O menu
T-Link mostra todas as opções como ligadas, inclusive a de ligar a TV automaticamente, tanto antes quanto depois da
mudança, então o menu não revela essa configuração. Nada relacionado ao CEC foi desativado; o CEC nesse aparelho roda
no `system_server` (`TclHdmiControlService`). Para desfazer, volte para `0`. Três coisas apareceram no mesmo aparelho
depois que a TV pôde ser acordada:

- **A TV desliga, e todos os dispositivos adormecem, no momento em que o Shield é acordado pelo controle dele com a
  TV já ligada.** O controle por infravermelho do controle do Shield envia o código IR de energia da TV sempre que um
  toque de botão acorda o Shield, inclusive o Voltar. A TV já está ligada, então o código a desliga, e a TV envia
  `<Standby>` a todos. O log mostra `powerPress ... Going to sleep due to power_button` meio segundo antes do
  `<Text View On>` do Shield. O `getevent -lt` mostra `KEY_POWER` chegando em `MTK Smart TV IR Receiver`, não no
  controle Bluetooth da TCL. Para corrigir, desligue o controle por IR nas configurações do controle do Shield. O CEC
  liga a TV e muda a entrada sem ele.
- **Um console que acorda sozinho alguns segundos depois de adormecer agora liga a TV de novo a cada vez.** O
  histórico CEC mostra o console enviando `<Standby>` e, de 5 a 30 segundos depois, se anunciando de novo com
  `<Image View On>`, sem nenhuma mensagem da TV no intervalo. Antes da mudança a TV recusava essa mensagem, então
  o ciclo passava despercebido. Na Steam Machine era um bug do SteamOS, corrigido por uma atualização. Não é uma
  configuração da TV.
- **`tv_send_standby_on_sleep 0` não é um jeito de impedir a TV de adormecer os dispositivos.** Nesse firmware, isso
  também faz a TV recusar um `<Standby>` recebido (`<Feature Abort> 08:00:36:00`), então o dispositivo que adormece
  deixa de desligar a TV. Mantenha em `1`.

Com isso em vigor, um dispositivo que liga enquanto outro está na tela assume a entrada, e a própria TV envia
`<Standby>` ao primeiro dispositivo. Não verificado: outras placas TCL, e se o Shield desliga a TV quando
adormece.

## Os fones Bluetooth conectam, mas o som continua na soundbar ou nos alto-falantes (TCL)

Os fones pareiam e conectam, e o som continua saindo pela soundbar ou pelos alto-falantes da TV. Visto em uma TCL
55C805 (G08, `G08_4K_GB`, Google TV 14, `UTT2.250416.001 AU04`) com uma soundbar no eARC. A escolha de Sound output
(Saída de som) da própria TCL decide para onde o som vai, à frente do roteamento do Android, e em **Auto**, o padrão,
ela escolhe o eARC quando uma soundbar responde e os alto-falantes da TV nos demais casos, nunca o Bluetooth. A
escolha é uma configuração global, que o `system_server` aplica na hora:

```sh
tools/tv.py 'settings get global tcl_device_out_type'
#   1 Auto, 4 Bluetooth, 16 eARC: os valores que o menu Sound output da TV grava
```

Escolher Bluetooth nesse menu, ou `tools/tv.py 'settings put global tcl_device_out_type 4'`, manda o som para
os fones. Ele não volta sozinho: com os fones desligados e a saída ainda em
Bluetooth, a TV diz "this type of device is not connected. Please choose another device to output sound" (este tipo
de dispositivo não está conectado; escolha outro dispositivo para a saída de som) até que Auto (`1`) seja escolhido de
novo. Um app pode fazer a troca conforme os fones conectam e desconectam, mas gravar a configuração exige
`WRITE_SECURE_SETTINGS`, que só o ADB pode conceder (`pm grant <package> android.permission.WRITE_SECURE_SETTINGS`).
A espera derruba a conexão Bluetooth dos fones, então com um app desses o som está de volta em Auto quando a TV
liga de novo. Não verificado: em que saída a espera deixa a TV sem um app assim, as outras opções do menu e outras
placas TCL.

## Moonlight: dois controles comandam o jogador 1, ou um botão do DualSense abre o aviso de saída

Com o `HomeKeyService` vinculado (`HOME_KEY_SERVICE=1`) e filtrando teclas, o Moonlight, em streaming a partir do
Sunshine em uma TCL G07 (`G07_4K_GB_NF`, Android 11, `AR17`) com um DualSense (`054c:0ce6`) e um Xbox Wireless
Controller (`045e:0b20`), ambos por Bluetooth, colocava os dois controles no jogador 1, e o botão Cruz do DualSense
abria o aviso de saída do Moonlight em vez de pressionar A. Os dois controles apareciam no `dumpsys input` como
dispositivos separados com sources `0x01000511`, então o pareamento não era o problema.

A metade do DualSense tem um formato conhecido: o Android 11 não traz um layout de teclas para ele, então o
`dumpsys input` mostra `KeyLayoutFile: /system/usr/keylayout/Generic.kl`, e o `getevent -lp` mostra a ordem HID
genérica (`BTN_GAMEPAD`, `BTN_EAST`, `BTN_C`, `BTN_NORTH`, ...). Cruz é `BTN_EAST`, que o `Generic.kl` mapeia para
`BUTTON_B`, e um `BUTTON_B` não tratado vira Voltar. O Moonlight tem um remapeamento de scan code para esse layout
(`isNonStandardDualShock4` no seu `ControllerHandler`), mas ele não teve efeito enquanto o assistente filtrava
teclas, o que condiz com o que `GamepadPassthrough` (#1118) descreve: teclas reinjetadas deixam de ser lidas como do
próprio controle, então o Moonlight não conseguia nem remapeá-las nem distinguir os dois controles.

`gamepad_passthrough` corrigiu as duas coisas: Cruz age como A e o segundo controle entra como jogador 2. Defina em
`config.xml` e recompile, ou use `"gamepad_passthrough": true` no `config.json` de um tema. O preço é o mesmo
da [seção sobre repetição de teclas acima](#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir): os
botões do controle remoto a que o assistente responde (engrenagem, botões de apps) não fazem nada enquanto um
controle de jogo está conectado, e voltam quando ele se desconecta. Para ver o que um controle de jogo informa:

```sh
tools/tv.py 'dumpsys input' | grep -E 'Controller|KeyLayoutFile|Sources'
tools/tv.py 'getevent -lp'
```

## Um app se recusa a reproduzir enquanto o resto da TV está online

Um DNS privado (Private DNS) que bloqueia anúncios é um acréscimo comum, e o resolvedor responder não prova que a
reprodução não foi afetada. Um player também chama domínios de medição e de análise, e um bloqueio ali aparece como
um erro do próprio app enquanto a TV continua online. Em uma Master-G MGA3200 (`ATV R1`, `R1`, SCBC, Realtek,
Android TV 9, `PTT1.201001.001`) com `dns.adguard-dns.com` no modo hostname, o Max (`com.wbd.stream`)
registrou `ERR_CONNECTION_REFUSED` para seus endpoints da Braze e da Conviva e travou, enquanto todos os outros apps
reproduziam e a verificação de conectividade do próprio Android passava (#1060). Bloquear `pixel.spotify.com` tira o
Spotify do ar no Freebox Player POP (`examples/freebox-player-pop`) do mesmo jeito. Então, quando um app falha e os
demais reproduzem, volte o modo antes de depurar o app e tente o mesmo título mais uma vez - na
MGA3200 isso eliminou os erros:

```sh
tools/tv.py 'settings put global private_dns_mode opportunistic'
```

Um bloqueio também pode não afetar a reprodução e derrubar um só recurso. Em um Chromecast com Google TV 4K
(`sabrina`, Google TV 14, `UTTC.250917.004`) com `dns.adguard-dns.com` no modo hostname, o Pluto TV
(`tv.pluto.android`) continuou reproduzindo, mas parou de lembrar onde um episódio sob demanda tinha sido deixado,
desde o dia em que o resolvedor foi definido. O AdGuard DNS responde `0.0.0.0` para `sp.pluto.tv`, enquanto os outros
hosts do app (`boot`, `api`, o catálogo e o stitcher) resolvem. Para verificar um host que um app usa, pergunte ao
resolvedor e a um sem filtro, a partir de um computador:

```sh
nslookup sp.pluto.tv 94.140.14.14   # AdGuard DNS: 0.0.0.0
nslookup sp.pluto.tv 1.1.1.1        # um endereço real
```

Um resolvedor sem filtro no DNS privado (`dns.google`), ou uma regra de permissão para esse host em um perfil
pessoal do AdGuard DNS, permite que o app o alcance de novo.

O outro modo de falha se apresenta de forma diferente: quando a própria TV diz "No internet" (Sem internet), ou o
resolvedor está fora do ar ou inacessível, ou — em um box de streaming sem relógio com bateria, depois de uma queda
de energia (ou com `auto_time` desligado) — o relógio iniciou na data de compilação do firmware
(`Sat Aug 17 2024` em um Xiaomi TV Box S 2nd Gen, `MiTV-AFKR0`, `jaws`, Google TV 11, `RTT0.211222.001.772`), então o
DNS-over-TLS rejeita o certificado do resolvedor como ainda não válido, enquanto o NTP não consegue resolver seu
servidor de hora para corrigir o relógio. Voltar para `opportunistic` e garantir que `auto_time` seja `1` quebra o
impasse (`settings put global auto_time 1` depois do comando acima). O que o resolvedor opcional faz, e o que ele
custa, está em "Can it block ads inside apps too?" (Também dá para bloquear anúncios dentro dos apps?) no README.

Quando relatar como um app se comporta na sua TV, diga até onde ele chegou, porque cada etapa pode falhar por
conta própria: instalou, abriu, funciona com o controle físico, fez login e reproduziu um título com som.
Chegar à tela de login não é reprodução. Cite o código de erro completo do app (o `UI-800-3` da Netflix,
por exemplo) em vez de "não funciona", pois é isso que as páginas de ajuda do próprio app usam na busca (#1008).

## Firmware chinês da Xiaomi: as Configurações congelam ou travam depois do debloat

No firmware da Xiaomi para o mercado chinês, o app de configurações é da própria Xiaomi (`com.xiaomi.mitv.settings`),
e ele lê a configuração de hardware da TV do serviço de sistema `TvService`, que o `mitv.service` registra.
Desative esse pacote e as Configurações quebram enquanto todo o resto da TV continua funcionando: abri-las
congela por 20-30 s e volta para a tela inicial (um ANR, não uma reinicialização), e pressionar Para baixo duas vezes
a partir da primeira página, Network -> Display -> Sound (Rede -> Tela -> Som), derruba o app de vez. Visto em uma
MiTV-ASTP0 (`mulan`, Android 9, SDK 28, Amlogic/droidlogic, 1,5 GB de RAM; o texto da versão diz HyperOS 2, a base
ainda é Android 9) na [issue #1310](https://github.com/Gathin23/cleanyourtv/issues/1310), cujo relato não pôde citar
`ro.build.display.id`: esse firmware fecha o ADB de rede a cada reinicialização.

O log da falha aponta a causa:

```sh
tools/tv.py "logcat -b events -d | grep am_crash"
# java.lang.NumberFormatException, For input string: "NULL"   <- SoundView.init, Integer.valueOf
```

`SoundView.init` interpreta sem nenhuma proteção um valor obtido de `mitv.common.ConfigurationManager` e, sem o
serviço, esse gerenciador tenta dez vezes com meio segundo de intervalo, desiste e devolve o texto literal
`NULL`:

```
ConfigurationManager: getService() 0..9, service = null
ConfigurationManagerDefaultImpl: service null return
```

Portanto, não é nem o app Configurações nem o debloat em geral. `mitv.service` é `/system/app/TvService`,
um app PERSISTENT cujo `TvApplication.onCreate` inicia o `TvServer`, que é quem registra o serviço:

```sh
tools/tv.py "service list | grep -i tvservice"   # TvService: [mitv.internal.ITvService]
```

Mantenha o pacote. Sem ele, toda página de configurações que lê um valor de hardware trava por cerca de 5 s, e a
única página que interpreta a resposta falha. As listas daqui para o mercado chinês já dizem para não mexer nele;
este é o motivo.

O preço não é o mesmo em todo aparelho, e não é um problema só do firmware chinês. Em uma MiTV-MOOQ1
(`tarzan`, Android TV 10, `QTG3.200305.006.5283`, o modelo em `examples/xiaomi-mi-tv-4a`, cuja própria
lista mantém o pacote) com `mitv.service` desativado, o menu de brilho e contraste levava cerca de 30 s
para abrir, e cerca de 40 s depois de desligar e religar a TV na tomada; reativar o pacote e desligar e religar na
tomada de novo trouxe o menu de volta ao normal, e a pessoa dona da TV repetiu os dois sentidos
([issue #3085](https://github.com/Gathin23/cleanyourtv/issues/3085), de um aparelho que tinha aplicado o
segundo conjunto de `examples/xiaomi-mitv-aesp0`). Então, nesse firmware, só o menu de imagem custa 30-40 s
para abrir, contra os ~5 s que esta seção mediu em um aparelho chinês.

**Reativar o pacote, por si só, não traz as Configurações de volta.** O serviço é registrado na inicialização
e o processo PERSISTENT do pacote desativado inicia de qualquer forma, então nada parece diferente depois do
`pm enable` e é fácil concluir que o debloat era inocente - quem relatou perdeu um dia exatamente com
isso. Em vez disso, inicie o serviço à mão:

```sh
tools/tv.py "pm enable mitv.service"
tools/tv.py "am startservice -n mitv.service/.TvServer"
tools/tv.py "service list | grep -i tvservice"      # esperado: TvService: [mitv.internal.ITvService]
```

Uma reinicialização também o registra, e nesse firmware ela também desliga o ADB de rede, enquanto a chave
que o liga de volta fica dentro do app Configurações que está quebrado: tenha o ADB aberto antes de reiniciar, ou
conte com chegar às Configurações à mão. `examples/xiaomi-mitv-aesp0` é a única lista daqui que desativa o
pacote (seu segundo conjunto, em uso diário desde 21 de outubro de 2026); levar essa linha para um aparelho cujo app
de configurações é o da Xiaomi leva as Configurações junto.

## Xiaomi HyperOS 3: a tecla de energia não faz nada, e a música para quando a tela desliga

Duas falhas com uma só causa em um aparelho Xiaomi com HyperOS 3: o toque curto no botão de energia do controle
não é o do framework, e uma tela que desliga força a parada, dois segundos depois, de todos os apps que você
instalou. As duas foram lidas no `services.jar` (baksmali) e no logcat de uma MiTV-MFFU0 (Xiaomi TV S Pro 100,
`finch`, Android 14 / HyperOS 3, `OS3.0.115.0.UFFMATV`, MediaTek mt5877), e relatadas com as linhas do logcat
na [issue #2869](https://github.com/Gathin23/cleanyourtv/issues/2869).

A tecla de energia emite um `KEYCODE_POWER` simples, e a política de toque curto do framework é
`SHORT_PRESS_POWER_GO_XIAOAI_MODE`: `KEYCODE_SLEEP` não tem efeito nela e o `mWakefulness` continua acordado.
Quem desliga a tela é o launcher original (PatchWall, `com.mitv.tvhome`) junto com os dois
pacotes de proteção de tela, `com.xiaomi.mitv.aod.screensaver` e `com.xiaomi.mitv.hyper.screensaver`, que
desenham a tela desligada. Desative o PatchWall - o que a instalação do launcher em
[`examples/xiaomi-mitv-mffu0`](../../examples/xiaomi-mitv-mffu0/debloat.txt) exige - e o botão de energia
deixa de desligar a TV; desative qualquer um dos pacotes de proteção de tela e nada desenha a tela desligada. O mesmo
build também precisa de `aod_current_pattern_id` em 107 (CD de música) ou 108 (fita de música): em 110 (letras), o
receiver registra no log que não há nada a fazer e o painel nunca desliga. `mitv.short.power.action`
(`Settings.System`) escolhe 0 desligar a tela (o padrão, despertar instantâneo), 1 espera (profunda, e corta o
áudio) ou 2 desligamento, então subir para 1 para "consertar" uma tela que não desliga transforma o desligar da tela
em um aparelho que parece desligado.

O desligar da tela também leva junto os apps que você instalou, a menos que o arquivo de regras da nuvem da Xiaomi
diga o contrário:

```sh
tools/tv.py 'logcat -d | grep killAllThirdApp'
# MitvActivityManagerService: PowerManagerService killAllThirdApp forcestop packageName:com.lxmusic.tv
```

`MitvPowerManagerService.gotoSleepStayAliveProcess` roda a partir do broadcast de tela desligada e pede ao
`MitvConfigParser` o bit `0x8000` em `/data/system/mitv_security_center.xml`: um app em primeiro plano que esse
arquivo cita é mantido; com qualquer outro, o launcher é trazido para a frente e uma thread dorme dois
segundos e chama `killAllThirdApp`. O arquivo é enviado por controle da nuvem e não pode ser gravado pelo
shell, e os apps que ele cita são os de fábrica (QQ Music TV entre eles), então um player de terceiros perde
o áudio cerca de dois segundos depois que a tela desliga.

O firmware traz uma chave que desliga esse caminho: com `Settings.Global disable_back_home_whitelist` definido
como `disable`, a rotina de adormecer retorna antes que qualquer parte disso rode.

```sh
tools/tv.py 'settings put global disable_back_home_whitelist disable'
tools/tv.py 'logcat -d | grep gotoSleepStayAliveProcess'   # esperado: ... feature disable
```

É uma chave de configuração de fábrica, então sobrevive a uma reinicialização, e
`settings delete global disable_back_home_whitelist` traz o comportamento de volta. O sistema então também deixa de
forçar o launcher para a frente quando a tela desliga, o que uma tela inicial de terceiros quer de qualquer forma e
um aparelho ainda com a tela inicial original perceberia.

As duas falhas são deste único build: outro firmware da Xiaomi pode tratar o desligar da tela em outro lugar e não
responder a nenhuma das duas soluções, e nenhuma segunda unidade foi relatada.

## As Configurações congelam e depois fecham, em Acessibilidade

O destaque passa por Accessibility > Text-to-speech output (Acessibilidade > Conversão de texto em voz) e as
Configurações param de responder; alguns segundos depois o Android as fecha ("Input dispatching timed out"). As
Configurações da TV mostram uma prévia da linha em foco, e a página dessa linha inicia o mecanismo de fala do Google
(`com.google.android.tts`, "Speech Recognition & Synthesis" na Play Store) para informar o nome da voz atual. Em uma
Hisense 75U75N (`hengshan`, Google TV 12, `STT2.230310.002`, 23 e 24 de outubro de 2026), o mecanismo levou mais de
dez segundos para iniciar, e sair da linha antes de ele responder deixava as Configurações esperando por
ele. O debloat não mexe no mecanismo. O relatório de ANR mostra a espera:

```sh
tools/tv.py 'dumpsys dropbox --print system_app_anr' | grep -m2 TextToSpeech
#   at android.speech.tts.TextToSpeech.shutdown(TextToSpeech.java:914)
#   at com.android.tv.settings.system.TextToSpeechFragment.onDestroy(TextToSpeechFragment.java:218)
```

Limpar os dados do mecanismo resolveu nesse aparelho; o mecanismo baixa a voz de novo na primeira vez que é usado:

```sh
tools/tv.py 'pm clear com.google.android.tts'
```

A Play Store não tinha um mecanismo mais novo ali. Sem essa limpeza, espere na linha até a voz aparecer antes de
seguir adiante.
## As regras de domínio do roteador deixam de valer para a TV depois do DNS privado

O DNS privado (Private DNS) no modo hostname envia todas as consultas por DNS-over-TLS direto ao resolvedor,
passando por fora do DNS do próprio roteador. Um roteador que filtra ou roteia o tráfego por domínio através do seu
resolvedor - podkop e seus forks no OpenWrt, mihomo/Clash no modo fake-IP, uma assinatura de VPN com listas de
domínios, Pi-hole ou AdGuard Home - deixa então de ver as consultas da TV, e suas regras param de valer para a TV sem
nenhum erro. Em uma TCL Smart TV Pro (G05, Android 11, `AR2101`/`AR28`) atrás de um roteador assim, com
`dns.adguard-dns.com` no modo hostname, a TV recebia endereços reais em vez da faixa fake-IP do roteador
(198.18.0.0/15), então o tráfego que o roteador teria enviado pelo túnel saía direto: serviços que só funcionam por
essa rota quebraram ou ficaram lentos, e o próprio resolvedor respondia `127.0.0.1` para `api.themoviedb.org` (#1385).

Para saber, compare o endereço que a TV recebe com a resposta do roteador para o mesmo host:

```sh
tools/tv.py 'ping -c1 -W1 <host>'     # a primeira linha mostra o endereço que a TV resolveu
nslookup <host> <router ip>           # no computador: o que o roteador responde
```

Um fake-IP ou outra resposta criada pelo roteador ao lado de um endereço real na TV significa que o DNS privado
está passando por fora do roteador. Então, ou volte o modo, para que a TV pergunte ao roteador de novo, e bloqueie
anúncios no roteador (a maioria dessas configurações consegue):

```sh
tools/tv.py 'settings put global private_dns_mode opportunistic'
```

ou mantenha o DNS privado e aceite que as regras de domínio do roteador não cobrem mais a TV. Anote qual dos dois
você escolheu, para que o próximo "este serviço está lento na TV" não comece do zero.

## O Wi-Fi ainda aparece conectado depois de uma espera longa, e nada passa até desligá-lo e ligá-lo

Acordado depois de uma noite, o aparelho informa sua rede salva, um endereço e um sinal forte, com o estado do
supplicant em `COMPLETED`, e nenhum pacote passa: uma conexão TCP com a porta 80 do próprio roteador não tem resposta,
então todos os apps falham com "can't connect" (não é possível conectar) e todas as consultas travam. Desligar e ligar
o Wi-Fi nas Configurações da TV o trazia de volta em cerca de seis segundos, todas as vezes, até a próxima espera
longa. Visto em uma TCL G10 (Google TV 12, `STT2.230203.001`, Realtek RTD6748, Wi-Fi no driver `88x2eu`), no primeiro
despertar depois de uma espera longa, em dez manhãs seguidas (#4945); uma sondagem a cada cinco segundos mostrou a
conexão ativa e respondendo durante toda a espera e falhando no mesmo segundo em que a tela ligou.

Esse momento é o que a separa do intervalo sem DNS da próxima seção: aqui o próprio roteador não responde,
então esperar e reiniciar o app não mudam nada. Faça ping no gateway pelo endereço antes de investigar as consultas:

```sh
tools/tv.py 'ip route'                            # default via <router ip> dev wlan0
tools/tv.py 'ping -c1 -W2 <router ip> | tail -2'
```

Um gateway que responde enquanto um nome não responde é a próxima seção, não esta. Desligar e ligar é à mão: nenhum
app deste repositório pode fazer isso, porque `WifiManager.setWifiEnabled` não tem efeito a partir do targetSdk 29 e
o launcher não roda nenhum serviço que pudesse. O modo de espera com rede da TCL, por sua vez, mantém a conexão, ao
custo de mais consumo de energia na espera: ele se sustentou na primeira manhã em que foi testado, online dois
segundos depois do despertar sem desligar e ligar nada, e mais manhãs ainda estavam sendo contadas quando foi
relatado.

```sh
tools/tv.py 'settings put system tcl_sys_network_standby_enabled 1'
```

Nada além de desligar e ligar o Wi-Fi trouxe a conexão de volta naquele teste — ela continuava morta três minutos
depois do despertar, com o endereço e a força do sinal inalterados o tempo todo — então nenhuma dessas duas leituras
serve para identificar a falha.

## Um app diz que não consegue conectar logo depois que a TV sai da espera

Com o DNS privado no modo hostname, toda consulta espera a conexão DNS-over-TLS do resolvedor, e o modo estrito
nunca recorre ao roteador. Depois da espera, essa conexão precisa ser refeita e, até que seja, as consultas de nomes
travam enquanto a TV está online em todo o resto. Um app aberto nesse intervalo pode mostrar sua própria tela "Can't
connect" e ficar nela: em uma Sony BRAVIA VU31 (`BRAVIA_VU31_4K`, Google TV 14, `UKR1.240726.001`, Realtek) com
`dns.adguard-dns.com` no modo hostname, o YouTube (`com.google.android.youtube.tv`) mostrou "Can't connect right now"
(Não é possível conectar agora) e não tentou de novo, enquanto o Wi-Fi estava conectado, os pings por endereço
respondiam e o Play Services registrava timeouts `NETWORK_ERROR`. As consultas voltaram de 40 segundos a cerca de dois
minutos depois de acordar, medido três vezes em uma mesma noite. Reiniciar a TV parece ser a solução só porque fecha o
app travado; o tempo que a TV estava ligada não era a causa.

Para saber, execute isto logo depois de acordar a TV, antes de abrir qualquer coisa:

```sh
tools/tv.py 'ping -c1 -W1 8.8.8.8 | tail -2'             # por endereço: responde na hora
tools/tv.py 'ping -c1 -W2 www.youtube.com | head -1'     # por nome: trava até o resolvedor voltar
tools/tv.py 'settings get global private_dns_mode'       # hostname = estrito
```

Se o endereço responde e o nome trava, é isto. Ou dê um minuto à TV depois de acordar antes de abrir
apps, e feche um app que travou em vez de reiniciar a TV (Settings > Apps > o app > Force stop, ou seja,
Configurações > Apps > o app > Forçar parada, ou `tools/tv.py 'am force-stop <package>'`), ou volte o modo, o que
permite que as consultas usem a alternativa enquanto a conexão segura é estabelecida:

```sh
tools/tv.py 'settings put global private_dns_mode opportunistic'
```

## Um app de VPN na TV faz o DNS privado estrito falhar em todas as consultas

O modo hostname aplica o especificador à rede da VPN tanto quanto ao Wi-Fi e, com um app de VPN conectado na
própria TV, ele pode falhar na validação ali enquanto o Wi-Fi ainda o informa como válido. Visto em um Xiaomi Mi Box S
(`MIBOX4`, oneday, Android TV 9, `PI.3933`) com o app Tailscale conectado para todos os apps: definir
`dns.adguard-dns.com` no modo hostname quebrou todas as consultas de nomes em segundos. `ping youtube.com` e
`ping dns.adguard-dns.com` responderam ambos `unknown host`, `ping 1.1.1.1` ainda funcionava, e o
`dumpsys connectivity` mostrava a rede Wi-Fi `VALIDATED` com `UsePrivateDns: true`, e a rede da VPN com
`DnsAddresses: [100.100.100.100, ...]`, `UsePrivateDns: true` e `lastValidated{false}` (#3130). As
consultas vão para o resolvedor da própria VPN, e o DNS-over-TLS para aquele especificador através dele não validou. O
ADB continuou funcionando o tempo todo, já que é uma conexão IP e não precisa de consulta, então o comando para
desfazer, abaixo, pode ser enviado pela mesma sessão.

Verifique se há uma VPN em execução antes de ligar o DNS privado:

```sh
tools/tv.py 'dumpsys connectivity' | grep 'type: VPN'
```

Uma linha `NetworkAgentInfo` ali significa que há uma ativa: deixe o DNS privado desligado nesse aparelho e filtre
anúncios no roteador ou nas configurações de DNS da própria VPN. Se já estiver ligado, isto traz as consultas de volta
em poucos segundos:

```sh
tools/tv.py 'settings put global private_dns_mode opportunistic'
tools/tv.py 'settings delete global private_dns_specifier'
```

Não verificado nesse relato: outros clientes de VPN e versões do Android, e se um especificador que o resolvedor da
VPN consegue alcançar é validado.

## Depois de uma queda de energia o relógio fica errado e nenhum app conecta, com o DNS privado estrito

Uma TV que não mantém a hora sem energia pode iniciar com uma data antiga, e no modo hostname isso basta para
tirá-la da internet de vez. Visto em uma Philips 70PUS8545/12 (TPM191E, `PH9M_EA_5599`, MediaTek mt5887,
Android TV 12, `STT2.230526.001`) com `dns.adguard-dns.com` no modo hostname: depois de uma queda de energia ela
voltou em 9 de dezembro de 2025, quase um ano atrás. O certificado do resolvedor não é validado com essa data
(`validateDnsTlsServer returned 0` no `logcat`), e o modo hostname não recorre a uma alternativa, então nenhum nome
era resolvido. O serviço de hora da própria TV (`org.droidtv.icp` nesse aparelho) consulta `pool.ntp.org`, um nome,
então nunca conseguia corrigir o relógio, e o `auto_time` do Android vem de fábrica em 0 nesse firmware, então nada
mais o acertava também. Todos os apps falhavam, e nada na tela apontava para o DNS. O ADB continuou funcionando, já
que não precisa de consulta.

As duas configurações a ler primeiro:

```sh
tools/tv.py 'date; settings get global private_dns_mode'
```

Uma data no passado ao lado de `hostname` é esse ciclo. Volte o modo e depois reinicie a TV pelo menu dela, para que
o serviço de hora consiga alcançar seu servidor de novo:

```sh
tools/tv.py 'settings put global private_dns_mode opportunistic'
```

Nesse aparelho, a primeira reinicialização acertou o relógio; a verificação de internet do próprio Android, que tinha
falhado com a data antiga, só passou depois de uma segunda. O modo hostname ficou desligado ali depois disso, já que a
próxima queda de energia recomeçaria o ciclo, e o bloqueio de anúncios no roteador não é afetado pelo relógio da TV.
Não verificado: os serviços de hora de outras marcas, e se uma TV com `auto_time` ligado sai do ciclo sozinha.

## Um app que roda uma VPN local funciona até a próxima inicialização e depois some

Um filtro de DNS, um bloqueador de anúncios ou um cliente de VPN que você mantém, configurado para iniciar com a TV,
funciona depois de ligado, e a cada reinicialização a TV volta sem ele: sem `tun0`, sem processo. Visto com o app
AdGuard (4.6.207, modo de VPN local) em um projetor Anker Nebula D2426 (Android TV 14, `UKNV.260603.001`, 1,7 GB), e o
mecanismo é do Android, não do app. O receiver de inicialização dele rodou, sim: o log da TV mostra
`ActivityManager: Start proc <pid>:<package> ... for broadcast {.../BootUpReceiver}` e, 12 s depois,
`Process <package> (pid <pid>) has died: cch+95 CEM`, enquanto as linhas do próprio app ainda dizem que ele está
carregando. O receiver tinha retornado e passado o carregamento para uma thread, e nenhum serviço em primeiro plano
estava ativo ainda, então para o Android o processo era um processo vazio em cache, e esse firmware mantém
pouquíssimos deles: `tools/tv.py 'dumpsys activity settings' | grep CUR_MAX` imprime `CUR_MAX_CACHED_PROCESSES=8` e
`CUR_MAX_EMPTY_PROCESSES=4`. Os primeiros serviços da inicialização o expulsam antes que ele chegue à VPN. Qualquer
app desse tipo que carregue devagar em uma TV modesta pode passar por isso; o DNS privado (a opção do README) não é
afetado por essa expulsão, já que quem faz o trabalho é o resolvedor do sistema - mas, enquanto o app está ativo, o
especificador também se aplica à rede VPN dele, o que é
[a falha acima](#um-app-de-vpn-na-tv-faz-o-dns-privado-estrito-falhar-em-todas-as-consultas).

O que não ajuda: as isenções de segundo plano (`cmd appops set <package> RUN_ANY_IN_BACKGROUND allow`,
`dumpsys deviceidle whitelist +<package>`, `am set-standby-bucket <package> active`), porque o app
nunca foi restrito, só expulso; e `device_config put activity_manager max_cached_processes 32`,
que deixa `CUR_MAX_CACHED_PROCESSES` nos 8 do fabricante. O que ajuda: fazer o próprio sistema levantar a VPN
na inicialização, declarando o app como a VPN sempre ativa. O app precisa ter tido o diálogo de consentimento de VPN
aceito uma vez antes (e teve, se a proteção dele já foi ligada à mão alguma vez):

```sh
tools/tv.py 'settings put secure always_on_vpn_app <package>; settings put secure always_on_vpn_lockdown 0'
```

Na próxima inicialização, o log mostra `Background started FGS: Allowed [callingPackage: <package>` cerca de 25 s
depois do início do processo, e `tools/tv.py 'ip addr show tun0'` tem um endereço, antes que as chamadas de
inicialização do próprio firmware saiam (cerca de dois minutos depois, aqui). Mantenha `always_on_vpn_lockdown` em 0:
com 1, o Android descarta todos os pacotes até a VPN estar ativa, e uma TV cujo app não inicia fica offline, sem
nenhuma tela que diga o motivo. Para desfazer:
`tools/tv.py 'settings delete secure always_on_vpn_app; settings delete secure always_on_vpn_lockdown'`.

A VPN sempre ativa ainda pode perder o app na inicialização por outro motivo: o app mantém um arquivo aberto no
armazenamento compartilhado enquanto o Android o desmonta. Visto com o personalDNSfilter (1.50.61.5, VPN local, sempre
ativa) em um Xiaomi TV Box S 3rd gen (MiTV-AFMU0, Google TV 14, `V816.0.11.0.UZFAABX`, 1,9 GB). O box monta
`/storage/emulated` na inicialização, depois o desmonta e monta de novo por volta de `BOOT_COMPLETED`, e antes de
desmontar o vold mata todo processo que mantém um arquivo aberto ali: `vold: Found symlink /proc/<pid>/fd/<n> referencing
/storage/emulated/0/Android/data/<package>/...`, depois `Process <package> (pid <pid>) has died`. Aqui o arquivo
era o log de tráfego DNS do app (`.../log/trafficlog/trafficlog_0.log`). Ele foi morto três vezes em 16 s e
não voltou: sem processo, sem `tun0`, e a TV funcionou sem filtro. Com o log de tráfego desligado
(`enableTrafficLog = false` no `dnsfilter.conf` dele), o vold não o matou mais, e a VPN subiu em todas as
reinicializações seguintes. Logo depois de reiniciar, `tools/tv.py 'logcat -d -b all' | grep -E 'Found symlink|has died'`
mostra se foi isso que aconteceu. Um app que mantém um arquivo aberto em `Android/data` enquanto a TV inicializa pode
ser morto do mesmo jeito.

## A tela inicial marca cerca de 40 ms e todo ajuste fica dentro do ruído

**Visto em:** o stick embutido do Wanbo X5 Pro (`4K Google TV Stick`, Skyworth `HP4609-Skyworth`,
Amlogic, Google TV 14, `UKG3.260128.001.C3.3.5_20260723`), 1920×1080 a 60 Hz, com um launcher de
terceiros como Home.

O `dumpsys gfxinfo` informava um quadro no percentil 50 de 42 ms e cerca de 14% de quadros com engasgo (janky), e isso
ficava dentro de um ou dois milissegundos em mudanças que deveriam ter ajudado, cada uma: um build de release com R8,
uma decodificação amostrada para o tamanho do painel, bitmaps de hardware, um brilho pré-renderizado e uma camada de
hardware no plano de fundo. Leia as fases antes de mudar qualquer coisa.

**O app provavelmente está ocioso e é inocente.** Dois números resolvem a questão:

```
$ adb shell dumpsys gfxinfo <pkg> reset; sleep 3; adb shell dumpsys gfxinfo <pkg> | grep "Total frames"
Total frames rendered: 0
```

e em `dumpsys gfxinfo <pkg> framestats`, o intervalo da thread de UI (`DrawStart - PerformTraversalsStart`) era de
0,1 ms. Se o app não desenha nada quando ocioso e sua thread de UI está perto de zero, o tempo restante é do
caminho de renderização e apresentação, e nenhuma mudança em Java chega até ele.

**Os quadros atrasam em intervalos inteiros de vsync.** A 60 Hz, um quadro que perde o prazo não chega em
17 ms, chega em 33 ms. Um p50 por volta de 40 ms significa "normalmente dois ciclos, às vezes três", não "lento em
40 ms". Cortar um terço de qualquer coisa não faz nada; o quadro precisa voltar para baixo de 16,7 ms.

**Verifique se o dispositivo é o teto antes de mexer no app:**

```
$ adb shell dumpsys SurfaceFlinger | grep -E "HWC missed|GPU missed"
HWC missed frame count: 3494
GPU missed frame count: 9
```

`HWC missed` conta os quadros que o compositor de hardware não conseguiu apresentar. Quando ele é muito maior que
`GPU missed`, é o pipeline de exibição que está descartando os quadros, e o trabalho no app é em vão. Confirme antes
que o painel está mesmo a 60 Hz, porque um modo de 24 Hz com um quadro de 42 ms é idêntico a um engasgo:

```
$ adb shell dumpsys display | grep mUserPreferredMode
 mUserPreferredMode={id=-1, width=1920, height=1080, fps=60.000004, ...}
```

**Se `GPU missed` for o número maior,** o custo está nos pixels, não no código. Uma textura de origem menor não
ajuda: o orçamento é de pixels de destino, então uma arte 4K decodificada em 720p ainda grava 1920×1080. Em vez disso,
conte as camadas de tela cheia e procure duas delas empilhadas — um papel de parede mais um véu escurecedor, ou dois
bitmaps em transição cruzada — porque pré-compor as duas em um único bitmap em uma thread de trabalho é a única
mudança desse tipo que melhorou algo aqui.

**A única alavanca que mudou o resultado** foi o backend do Skia:

```
$ adb shell setprop debug.hwui.renderer skiavk
$ adb shell am force-stop <pkg>      # depois pressione Home
```

42 ms → 34 ms de p50 e 13,7% → 10,5% de quadros com engasgo neste stick. É uma **propriedade de depuração**: ela volta
ao padrão a cada reinicialização, então é algo para reaplicar, não para distribuir. Confirme com
`dumpsys gfxinfo <pkg> | grep Pipeline` (`Pipeline=Skia (Vulkan)`); reverta com
`setprop debug.hwui.renderer opengl`.

Três mudanças que não fizeram **nada** aqui, então não valem uma noite de trabalho: decodificar o plano de fundo em
720p, uma camada de hardware em uma view que se invalida a cada quadro (a camada é regravada a cada quadro e custa
mais) e encurtar uma transição cruzada de 1,5 s do plano de fundo para 0,6 s.

## A tela inicial é fluida depois de reiniciar e engasga algumas horas depois, sem nenhuma outra mudança

**Visto em:** Xiaomi MiTV-MOEU0 (MediaTek MT9689, Mali-G52), Google TV 14, firmware
`V816.0.26.3.19.002.ULBMIXM`, uma interface de 1920×1080 em um painel de 3840×2160 a 60 Hz, com este launcher como
Home.

O mesmo build, tema e movimentos do direcional (dock e grade) tiveram medições muito diferentes ao longo do dia:

| Tempo ligada | Percentil 50 do `dumpsys gfxinfo` | Quadros com engasgo |
|---|---|---|
| 3 minutos | 8 ms | 0–0,4% |
| 25 minutos | 36 ms | 18% |
| 1 a 6 horas | 40–48 ms | cerca de 45% |

Uma reinicialização trouxe de volta aos 8 ms todas as vezes. **Compare números só com tempos ligada parecidos**, ou
uma mudança parece melhor ou pior do que é: dois builds medidos com uma hora de diferença podem divergir mais do que a
própria mudança.

Nada do lado do app ou da memória alterou isso, então não vale a pena tentar o seguinte para este sintoma: liberar
memória (três apps ociosos com parada forçada, `MemAvailable` 648 → 877 MB), pausar o áudio que estava tocando,
`setprop debug.hwui.render_dirty_regions true`, um papel de parede RGB_565, outro tema. O `dumpsys thermalservice`
informou status 0, a CPU ficou no seu máximo de 1,39 GHz, e os buffers do SurfaceFlinger ficaram em 23 MB.
A carga média de cerca de 18 nessa placa são threads de drivers da MediaTek dormindo no estado `D` (`ps -A -o
STAT,NAME | grep "^D"`), não CPU: `/proc/stat` mostrava a CPU cerca de 93% ociosa.

**Um quadro isolado continua rápido; só uma animação contínua fica lenta.** No estado lento, um toque de tecla com
`animations` ligado desenhava cerca de 20 quadros de 40 ms, e com `animations` desligado desenhava um quadro de
13–14 ms sem nenhum engasgo. Isso aponta para o clock da GPU ou da memória caindo sob carga contínua, mas o shell não
consegue confirmar: os arquivos de frequência da Mali e da DRAM em `/sys/devices/platform` não podem ser lidos.

**A correção que dura o dia todo** é `animations` desligado, em `config.xml` ou em um tema (`"animations": false`): o
foco se move em um quadro e não sobra nada para engasgar. Com as animações ligadas, `glow_snap` (true) remove
o esmaecer e reacender do brilho, a maior sequência de quadros de tela cheia por toque de tecla nesta TV.

## O sistema para por dois segundos de cada vez, a cada um ou dois minutos, e nada está usando a CPU (Philips, Android TV 11)

**Visto em** uma Philips 65OLED706/12 (`PH1M_EA_9970A`, MediaTek, Android TV 11, `RTT2.211108.001`).

O agendador de tarefas (job scheduler) do firmware põe a thread principal do `system_server` para dormir por dois
segundos toda vez que um dos temporizadores dele dispara. Em `/system/framework/services.jar`, os dois listeners de
alarme de `com.android.server.job.controllers.TimeController` chamam `Thread.sleep(2000)`, a menos que as
configurações globais `network_wol` e `network_wow` sejam ambas 1. Nenhuma das duas estava definida nesta TV. Tudo o
que precisa dessa thread fica esperando, e um debloat não resolve, porque a tarefa adiada de qualquer app pode armar o
temporizador.

Duas verificações somente de leitura mostram o problema:

```sh
tools/tv.py "dumpsys alarm | grep -B1 -E 'job\.(delay|deadline)'"
tools/tv.py "logcat -d | grep 'Slow dispatch took 20'"
```

Com a falha, o tempo depois do `+` é de cerca de dois segundos para cada alarme. Aqui, 389 alarmes `job.delay`
tinham levado 13 min 12 s em cerca de 11 horas. O log traz linhas `Slow dispatch took 200xms main` que citam
`AlarmManager$ListenerWrapper`.

Definir as duas como 1 pula a espera. Funciona na hora, sem reiniciar:

```sh
tools/tv.py 'settings put global network_wol 1'
tools/tv.py 'settings put global network_wow 1'
```

O temporizador seguinte levou 11 ms. As duas configurações sobreviveram a uma reinicialização e, nas 2 h 24 min
depois dela, 23 alarmes `job.delay` levaram 325 ms no total. Nos APKs, JARs e bibliotecas deste firmware, só o
agendador de tarefas lê essas duas configurações globais. O consumo em espera e o despertar pela rede não foram
medidos. Para desfazer:

```sh
tools/tv.py 'settings delete global network_wol'
tools/tv.py 'settings delete global network_wow'
```

Uma Philips 77OLED820/12 com Google TV 14 não tem nenhuma das duas configurações e não apresenta a falha. Lá, 29
alarmes `job.delay` levaram 406 ms.

## O botão Voltar para de responder em sobreposições, ou o controle fica lento, enquanto o serviço de acessibilidade de um launcher de terceiros está vinculado

**Visto em:** uma Philips 55PUS9435/12 (`TPM191E` / `PH9M_EA_5599`, MediaTek MT5887, Android TV 12,
`STT2.230526.001`), com o Projectivy Launcher (`com.spocky.projengmenu`) instalado e o serviço de acessibilidade
dele ativado.

Ativar o serviço de acessibilidade de um launcher de terceiros (que declara `CAPABILITY_CAN_FILTER_KEY_EVENTS`,
`capabilities=8`, em `dumpsys accessibility`) faz todas as teclas do controle passarem pelo filtro de entrada do
Android antes de o gerenciador de janelas entregá-las. Além de perder as repetições do volume segurado
([acima](#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir)), o `KEYCODE_BACK` para de responder de
forma intermitente dentro de sobreposições e diálogos do sistema (`org.droidtv.settings`, `org.droidtv.channels`),
deixando a tela presa em menus, e cada toque no direcional sofre de 100 a 300 ms de atraso de entrada.

Verifique se há um serviço de acessibilidade vinculado e depois desligue só o serviço desse launcher em Settings >
Accessibility (Configurações > Acessibilidade), deixando os outros ligados, para que as teclas não passem pelo filtro
de entrada:

```sh
tools/tv.py 'dumpsys accessibility'
tools/tv.py 'settings get secure enabled_accessibility_services'
```

## Apps de streaming levam 10–20 segundos para abrir a frio (`cmd package compile -m speed`)

**Visto em:** uma Philips 55PUS9435/12 (`TPM191E`, MediaTek MT5887, Android TV 12, `STT2.230526.001`, 2,5 GB de RAM).

Apps de streaming pesados (Netflix, YouTube, SVT Play, TV4 Play) podem levar 10–20 segundos para abrir a frio
e registrar `Choreographer: Skipped ... frames!` no `logcat`, mesmo depois de desativar o bloatware.
O `dumpsys package <package>` mostra `[status=verify]` ou `[status=quicken]`: em SoCs de TV quad-core Cortex-A53/A55,
a compilação JIT do bytecode DEX enquanto o app inicia trava a thread de UI.

Pré-compile os apps de streaming que você mantém para código de máquina AArch64 nativo com o compilador AOT `dex2oat`
do Android:

```sh
tools/tv.py 'cmd package compile -m speed -f com.netflix.ninja'
tools/tv.py 'cmd package compile -m speed -f com.google.android.youtube.tv'
tools/tv.py 'dumpsys package com.netflix.ninja' | grep 'status=speed'
```

Na 55PUS9435/12, o `TotalTime` de início a frio medido com `am start -W -S` caiu de 30 a 50% nos apps de streaming
testados. As atualizações da Play Store devolvem o estado de compilação de um pacote ao perfil padrão, então execute
o comando de novo depois que um app for atualizado. Para desfazer (voltar ao perfil padrão):

```sh
tools/tv.py 'cmd package compile --reset com.netflix.ninja'
```

## `svc power stayon true` acorda a tela física da TV da espera

**Visto em:** uma Philips 55PUS9435/12 (`TPM191E`, MediaTek MT5887, Android TV 12, `STT2.230526.001`).

Executar `svc power stayon true` (ou `settings put global stay_on_while_plugged_in 1`) para impedir que a TV
adormeça durante uma sessão ADB longa (como `cmd package compile -m speed`) liga o painel físico e
o Ambilight se a TV estava em espera, e impede que a tela desligue. Como uma TV ligada na tomada
sempre informa `mPlugType=1` (`BatteryManager.BATTERY_PLUGGED_AC` em `dumpsys power`), o
`PowerManagerService` do AOSP trata `stay_on_while_plugged_in != 0` como uma condição para acordar
(`wakeUpNoUpdateLocked(WAKE_REASON_PLUGGED_IN)`). Mantenha a configuração em `0` (`svc power stayon false`):

```sh
tools/tv.py 'settings put global stay_on_while_plugged_in 0'
```

## A TV inicia com uma tela Início em branco: nenhum launcher responde, e a FallbackHome não desenha nada

**Visto em:** um Next NEK7 (MECOOL/Amlogic, Android TV 9, SDK 28, `V9.20221214.151020`).

Com a tela Início ativa desativada ou sem conseguir iniciar, o Android entrega a tela Início a
`com.android.tv.settings/.system.FallbackHome`. Nesse firmware, essa activity não desenha nada: a tela ficou um
painel escuro liso, o `uiautomator dump` devolveu um `FrameLayout` vazio, sem filhos, e nenhuma tecla fez aparecer
nada. O ADB continuou funcionando, e é ele o caminho de volta.

Pergunte à TV quais apps respondem à tela Início, e verifique se a alternativa original é um launcher de verdade ou um stub:

```sh
tools/tv.py 'cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.HOME'
tools/tv.py 'dumpsys package com.google.android.leanbacklauncher | grep -E "User 0:|enabled="'
```

Um launcher original que fica fora dessa lista ainda pode estar instalado e ativado. No NEK7, o
`LeanbackLauncher.apk` em `/system/priv-app` tem 604 KB e nenhuma activity: `pm enable` responde
`new state: enabled` e `dumpsys package` diz `enabled=1`, e mesmo assim a tela Início nunca vai para ele. Copie o APK e
conte as activities:

```sh
adb pull /system/priv-app/LeanbackLauncher/LeanbackLauncher.apk
$ANDROID_HOME/build-tools/34.0.0/aapt2 dump xmltree --file AndroidManifest.xml LeanbackLauncher.apk | grep -c 'E: activity'
# 0
$ANDROID_HOME/build-tools/34.0.0/aapt dump badging LeanbackLauncher.apk | head -1
# package: name='com.google.android.leanbacklauncher' versionCode='1901105100' ... sem launchable-activity
```

Recuperação, sem precisar reiniciar:

```sh
tools/tv.py 'pm enable --user 0 <launcher package>'
tools/tv.py 'am start -a android.intent.action.MAIN -c android.intent.category.HOME'
```

A FallbackHome se encerra sozinha segundos depois que uma tela Início de verdade é ativada, e a preferência de Home salva
sobrevive a um ciclo de desativar/ativar, então o launcher responde ao próximo toque em Home e volta como padrão
depois de reiniciar. Um launcher que apenas travou não precisa de nada disso: o Android o reinicia sozinho (`kill -9`
deixou um novo pid com a mesma Home em foco segundos depois).

Mantenha uma tela Início funcional ativada. O `tools/disable.sh` já se recusa a desativar quem detém a tela Início enquanto nada
mais puder responder à tela Início, mas a proteção julga pelos apps que respondem à tela Início, então um launcher e um stub que
nunca responde parecem iguais ali: um segundo launcher instalado e ativado, sem ser o padrão, é a rede de segurança
barata (só `pm enable` já traz o verdadeiro de volta).

**Visto de novo em:** uma Philips 32E1S5900 (`EBONY_V560`, Android TV 9), em que nada do repositório desativou o
launcher:
o 当贝市场 (`com.dangbeimarket`), mantido no aparelho para sideload de APKs, desinstalou o launcher pelo seu próprio
gerenciador de apps (`ACTION_DELETE`, uid 10050). A mesma FallbackHome em branco, mas aqui foi preciso reiniciar: todo
`adb install` e `pm install` depois disso travava na etapa de commit até a TV reiniciar, então `pm enable` +
`am start` trouxe a imagem de volta e nada mais instalava. Os cinco passos que funcionaram, e o envio do tema, que
precisa ser repetido porque os dados do APK foram embora com a desinstalação, estão na
[nota do dispositivo](devices/philips-32e1s5900.md).
