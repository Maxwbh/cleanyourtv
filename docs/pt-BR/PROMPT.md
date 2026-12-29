> Tradução para o português do Brasil de [PROMPT.md](../../PROMPT.md). Em caso de divergência, prevalece a página em inglês.

# O prompt

Cole isto no Claude Code (ou em outro assistente de programação com acesso ao shell) em um computador que
esteja no mesmo Wi-Fi que a TV. Funciona em aparelhos Android TV / Google TV (Xiaomi, TCL, Hisense, Sony,
OnePlus, Realme, Nvidia Shield e a maioria dos outros). Não funciona em Samsung Tizen, LG webOS nem
Fire TV. Para Samsung, LG, Roku e outras TVs sem Android, use https://cleanyour.tv/not-android:
ele desativa o rastreamento usando o controle remoto. Se você clonou este repositório, diga isso: o assistente
pode reaproveitar `tools/` e `launcher/` em vez de escrevê-los do zero, e só precisa editar
`launcher/.../values/config.xml`.

Antes de começar, na TV: Configurações → Preferências do dispositivo → Sobre → pressione OK em "Build" (Versão)
7 vezes (em alguns aparelhos Sony: Settings → System → About → "Android TV OS build"), volte → Opções do
desenvolvedor (em Sistema nesses aparelhos) → ative a Depuração USB (e a Depuração de rede/ADB, se a sua TV
mostrar essa opção; alguns aparelhos Sony mostram só "ADB debugging", que basta sozinha). Deixe a TV ligada.
Alguns boxes cortam a energia da porta USB enquanto a Depuração USB está ativada, então uma
caixa de som ou um disco USB ligado nela para de funcionar até você desativar a depuração de novo. Um adaptador
USB Ethernet nessa porta pode cair do mesmo jeito; por isso, planeje fazer toda a sessão de uma só vez.

---

Quero fazer o debloat da minha Android TV e trocar o launcher dela por uma tela inicial limpa no estilo Apple TV.
O modelo da minha TV é: <MODEL NAME HERE>. Trabalhe no aparelho real, passo a passo, e confira tudo o que fizer
com capturas de tela tiradas da TV. Pergunte antes de qualquer coisa que dependa das minhas preferências.
Quando estas etapas citarem um arquivo em `tools/`, `docs/` ou `examples/` que não esteja na sua pasta de
trabalho, você está rodando sem este repositório: clone-o primeiro com
`git clone https://github.com/Gathin23/cleanyourtv` e trabalhe a partir dele, para que `tools/disable.sh` e o
restante mantenham as verificações de segurança, em vez de parar ou escrever os seus próprios.

Conexão
- Encontre a TV na minha rede (nome do host, tabela ARP, ou pergunte o IP) e conecte por ADB na porta 5555.
  Se a TV estiver em outra casa, vou informar o endereço Tailscale dela (docs/REMOTE.md): use-o e
  não faça varredura na minha rede local.
- Se o binário `adb` original falhar com "No route to host" no macOS mesmo com a porta aberta, é a privacidade de
  Rede Local do macOS bloqueando o adb. Não depure isso: use o pacote Python `adb-shell` em um venv como
  cliente ADB. Se o envio de arquivos travar em arquivos maiores, transfira-os em blocos base64 pelo shell e
  confira o md5.
- Se os seus próprios comandos não alcançam a TV de jeito nenhum, mas ela responde em um terminal comum (um
  sandbox que bloqueia a rede local), peça que eu execute `tools/venv/bin/python -I tools/relay.py <tv ip>` em um terminal e o deixe
  rodando; depois use `TV_HOST=127.0.0.1 TV_PORT=15555` (`tools/relay.md`).
- Se a porta 5555 continuar fechada, a TV talvez só ofereça Depuração sem fio (comum em Google TV): procure
  `_adb-tls-connect._tcp` com `dns-sd -B` ou `adb mdns services`, peça o código e a porta em
  Opções do desenvolvedor > Depuração sem fio > Parear dispositivo com código de pareamento, depois
  `adb pair`, `adb connect` e `adb tcpip 5555`. O Android desliga a Depuração sem fio sempre que o Wi-Fi cai.
  Alguns firmwares rodam o ADB de rede em outra porta fixa (um projetor usava a 5877): se a 5555 recusar e
  nada anunciar Depuração sem fio, faça uma varredura das portas TCP da própria TV e tente cada porta aberta
  com `TV_PORT`.
- Se a TV não for Android TV / Google TV (nenhuma porta ADB, ou ela se identifica como Tizen,
  webOS, Roku OS, VIDAA ou SmartCast), pare e diga para eu usar https://cleanyour.tv/not-android, que
  desativa o rastreamento usando o controle remoto. Nada deste repositório se aplica a ela.
- Avise quando a pergunta "Allow USB debugging?" (Permitir depuração USB?) for aparecer na TV, para eu aceitar.
- Se `adb install` travar no Android 14, ele está esperando uma confirmação na tela; envie o APK e execute
  `pm install -r` pelo shell.

Faça backup primeiro
- Salve a lista completa de pacotes, a lista de pacotes desativados, a saída de getprop e todas as configurações
  em uma pasta de backup antes de mudar qualquer coisa, e escreva um script de restauração que reative tudo o
  que você desativar.
- Pergunte o que está ligado nas portas USB da TV e pergunte separadamente se a rede da TV chega por um
  adaptador USB Ethernet: "nada conectado" pode ser verdade enquanto a própria rede está nessa porta. Alguns
  aparelhos cortam a energia dela enquanto a Depuração USB está ativada, então me avise e me lembre de desativar
  a depuração quando terminar. Em um aparelho que acessa a rede por USB Ethernet, verifique antes de mudar
  qualquer coisa: `dumpsys usb | grep host_connected` (`host_connected=false` não prova que o adaptador sumiu:
  alguns aparelhos mostram false com ele ainda ativo como `eth0`, então siga a próxima verificação) e
  `dumpsys connectivity | grep -o 'Transports: [A-Z]*'` (`WIFI` em uma TV que eu chamo de cabeada significa que
  o box recorreu ao Wi-Fi, e o ADB está passando pelo Wi-Fi). Termine o trabalho todo de uma só vez, não em
  duas: nesse caso a porta só volta com a Depuração USB desativada, e isso fecha a porta 5555 também. Prefira a
  Depuração sem fio se a TV tiver.
- Quando terminar, feche o ADB de rede em vez de deixá-lo aberto: desative a Depuração sem fio e a
  Depuração de rede/ADB na TV (a que ela tiver), e a Depuração USB também, a menos que eu peça para mantê-la, e
  revogue as autorizações de depuração USB. A Depuração sem fio tem porta própria e pode continuar aberta quando
  a Depuração USB é desativada: anote essa porta em `adb mdns services` (`_adb-tls-connect._tcp`) antes de
  desativá-la e verifique-a com `tools/adb-closed.py <tv ip> <port>` logo em seguida, antes de reiniciar,
  porque ela usa uma porta nova a cada início. Depois reinicie, confira com `tools/adb-closed.py <tv ip>` que a
  porta 5555 recusa a conexão e confirme que a Depuração sem fio continua desativada. Se a 5555 ainda responder
  com a Depuração USB ativada, é essa opção que a mantém aberta nesta TV: desative-a também e verifique de novo.
  Só conta a ferramenta dizer que a porta está fechada, não a aparência das opções nem uma conexão que caiu. Se
  a rede da TV chegava por um adaptador USB Ethernet, desconecte e reconecte o adaptador depois de desativar a
  depuração - a porta volta com ele - e peça que eu confirme que a TV está de novo na Ethernet, não no Wi-Fi.
  Não confie no `nc` no macOS: a privacidade de Rede Local também pode bloqueá-lo, e o "No route to host" dele
  não prova nada; só "Connection refused" prova. A porta 5555 é texto puro e, em firmware com `ro.adb.secure=0`
  (ou sem esse valor, em um build de depuração ou no Android 4.4), qualquer dispositivo da LAN consegue um shell.

Debloat
- Liste os pacotes instalados e separe-os em: telemetria/análise do fabricante, serviços de conteúdo e anúncios
  do fabricante (PatchWall, fileiras de recomendação, provedores de conteúdo), serviços em segundo plano de que
  provavelmente não preciso (duplicatas de compartilhar/transmitir, limpadores), aplicativos pré-instalados e
  aplicativos de streaming.
- Desative as primeiras categorias com `pm disable-user --user 0`; nunca desinstale pacotes do sistema.
- Nunca desative o que a TV precisa para funcionar: o app de TV e os serviços de entrada que reproduzem HDMI e
  o sintonizador, o menu de entrada/fonte, os serviços de controle remoto e de pareamento Bluetooth, o teclado
  na tela, a Google Play Store e o Play Services. Nomes de pacotes do fabricante muitas vezes não dizem o que o
  pacote faz: verifique antes as activities e os serviços com `dumpsys package` e pergunte se ainda não estiver
  claro.
- Nunca desative os pacotes centrais do próprio Android, ou a TV pode não iniciar mais: o controlador de
  permissões, o instalador de pacotes, ext services e ext shared, module metadata (cada um como `com.android.*`
  ou `com.google.android.*`, e ext services e ext shared também como `android.ext.services` e
  `android.ext.shared` sem prefixo), `com.google.android.overlay.modules*`, `com.android.providers.*` (exceto
  calendário, contatos, dicionário do usuário e números bloqueados), `com.android.systemui`,
  `com.android.shell`, `com.android.phone`, `com.android.settings`, `com.android.tv.settings` e `android`, nem o
  middleware de TV (`com.cltv.mal`, `com.mediatek.tis`, `com.mediatek.tv.service`, `com.mediatek.tv.agent`:
  um aparelho Haier reiniciou em loop com `com.cltv.mal` desativado,
  [#1578](https://github.com/Gathin23/cleanyourtv/issues/1578)). Um Mi TV Stick original nunca mais iniciou
  depois que uma lista desativou os seis primeiros
  ([#884](https://github.com/Gathin23/cleanyourtv/issues/884)); `tools/disable.sh` recusa uma lista assim.
- Antes de mexer em apps de streaming, assistente de voz, Chromecast, Miracast ou o serviço de atualização,
  pergunte quais eu uso, com uma lista de opções, e desative apenas o que eu não marcar.
- Execute um comando `pm` por chamada de shell; comandos encadeados podem parar sem avisar depois do primeiro.
- Se `pm disable-user` for recusado para todos os pacotes, pare e me avise: alguns firmwares (Fire OS 5 em um
  Fire TV Box, por exemplo) recusam `pm disable-user` com `SecurityException`, `pm uninstall --user 0`
  com `DELETE_FAILED_INTERNAL_ERROR`, e `pm hide` informa sucesso sem mudar nada. Confira com
  `pm list packages -d` em vez do código de saída, e não gaste a sessão insistindo - não há o que fazer de
  debloat em um aparelho assim; então recorremos às próprias opções de privacidade dele e ao bloqueio por DNS
  (`docs/TROUBLESHOOTING.md`).
- Não abra um pacote cujo nome diga fábrica, produção, AT ou menu fac (`com.cvte.tv.hkcfac`,
  `com.cvte.tv.fac.menu`, `com.at.factory.*`, `mediatek.factorymenu.ui` e semelhantes) para ver o que faz, nem
  só para olhar: em placas Haier/CVTE, abrir um deles muda uma flag do modo de fábrica que mata a tecla Input e
  o CEC e faz a inicialização seguinte desativar o Play services, a Netflix e o Chromecast - que o shell depois
  não consegue reativar. `dumpsys package <name>` diz o que é um pacote sem iniciá-lo, e
  `docs/TROUBLESHOOTING.md` traz a saída caso um deles tenha sido aberto.
- Desative em pequenos lotes e tire uma captura de tela entre eles: um lote pode levar junto algo essencial, e
  você não consegue saber qual.
- Depois do último lote, espere cerca de 15 segundos antes de reiniciar - o Android grava o estado dos pacotes
  no disco uns dez segundos depois de uma mudança (`WRITE_SETTINGS_DELAY`, `docs/TROUBLESHOOTING.md`); então um
  reinício enviado logo após o lote sobe com o estado antigo, e o que voltou parece ser o firmware reativando
  pacotes que ele nunca reativou. `adb shell sync` antes também serve. Depois reinicie uma vez e compare
  `pm list packages -d` com o que você desativou: alguns firmwares reativam pacotes a cada inicialização a
  partir de uma lista própria (o Android 9 da TCL faz isso com a central do usuário). Anote-os no cabeçalho da
  lista em vez de desativá-los de novo após cada inicialização. Se o setupwraith ou o launcher original
  voltaram e a tela inicial está preta, confira `logcat | grep RecoveryActivity` e reative o launcher original
  antes de qualquer outra coisa (`docs/devices/acer-r4g.md`).
- Ofereça o DNS com bloqueio de anúncios como extra opcional: no Android 9 e mais recentes, o DNS privado
  apontando para um resolvedor que bloqueia anúncios (`settings put global private_dns_specifier
  dns.adguard-dns.com`, depois `settings put global private_dns_mode hostname`). Diga que isso não bloqueia os
  anúncios do YouTube, confira depois se um app ainda reproduz e registre o comando para desfazer
  (`private_dns_mode opportunistic`) no README. Antes, pergunte se o meu roteador já filtra ou encaminha
  tráfego por domínio pelo próprio DNS (Pi-hole, AdGuard Home, uma VPN com listas de domínios, um proxy de
  IP falso): o DNS privado passa por fora dele, então essas regras deixam de valer para a TV, e nesse caso o
  bloqueio no roteador é a melhor escolha.

Launcher
- Verifique se a TV aceita APKs antes de compilar qualquer coisa. Alguns aparelhos do mercado chinês
  respondem a todo sideload com `INSTALL_FAILED_VERIFICATION_FAILURE` — `adb install`, `pm install`, um
  instalador aberto à mão e até os APKs do próprio fabricante falham — e outros recusam qualquer pacote que
  declare `android.intent.category.HOME` sem a assinatura do fabricante. Se cair em um desses casos, faça a
  parte do debloat, diga claramente que a parte do launcher é impossível aqui e pare de tentar instalar. O
  cabeçalho correspondente em `examples/` diz qual é o caso da sua TV.
- Verifique também o nível de SDK da TV antes de prometer o launcher: compare `tools/tv.py 'getprop
  ro.build.version.sdk'` com `grep minSdk launcher/app/build.gradle` (26 = Android 8.0). Um aparelho abaixo
  disso responde `INSTALL_FAILED_OLDER_SDK`; baixar o `minSdk` é uma mudança no código que você depois teria de
  manter, e um APK compilado em outro lugar não é algo que este repositório consiga verificar. Nesses aparelhos,
  ofereça a parte do debloat e diga que o launcher não pode ser instalado. Sem launcher para assumir, o original
  fica: `cmd package` não existe antes do Android 7, então `tools/disable.sh` pergunta a tela Início a `dumpsys
  activity` nesses aparelhos e avisa quando nenhum responde - esse aviso significa que nada foi verificado, e um
  aparelho sem recovery não tem como voltar (#795).
- Não instale um launcher de terceiros que cobre por recursos básicos como papéis de parede. Em vez disso,
  compile um pequeno launcher nativo de Android TV (Java, AndroidX RecyclerView, minSdk compatível com a TV,
  build de debug serve), instale-o por ADB, defina-o como Início padrão e desative o launcher original. Se vários
  apps reivindicarem o intent HOME, liste-os com `cmd package query-activities -a android.intent.action.MAIN -c
  android.intent.category.HOME` e defina o padrão com `cmd package set-home-activity`. Os dois comandos podem
  apontar o seu launcher enquanto a tela Início ainda abre outra coisa: em alguns builds do Google TV,
  `set-home-activity` mostra `Success` e não muda nada, e a `.RecoveryActivity` do setupwraith fica com a
  tecla. Confirme com `dumpsys activity activities | grep mFocusedApp` antes de me dizer que a troca funcionou.
- Antes de desativar o launcher original, verifique quais outros apps reivindicam a HOME: no Google TV, o
  assistente de configuração (`com.google.android.tungsten.setupwraith`) assume mesmo depois de desativado o
  launcher original, e o cabeçalho correspondente em `examples/` diz o que fazer. Antes de desativar o
  setupwraith, execute `dumpsys wifi | grep -o 'cname=[^ ]*'`: uma rede Wi-Fi salva na primeira configuração
  pertence a ele, e o Android apaga essa rede no momento em que ele é desativado, o que tira a TV do Wi-Fi e do
  ADB. Se for o caso, peça que eu esqueça a rede e me conecte de novo nas Configurações antes.
- Antes de desativar `com.google.android.apps.tv.launcherx`, execute `pm list users` e `pm path
  com.smartdevice.global.service`. Se esse serviço estiver instalado e houver mais de um usuário, pare: com o
  launcherx desativado, ele trava nos botões de app do controle até o RescueParty redefinir as configurações
  (`docs/TROUBLESHOOTING.md`). Mantenha o launcherx e use `stock_home_redirect`, ou pergunte se o perfil extra
  pode ser removido.
- Em uma placa CVTE (qualquer pacote `com.cvte.*`), deixe o launcher original dela
  (`com.cvte.tv.launcher.*`) ativado, a menos que a pasta `examples/` daquela placa exata o desative: torne o
  seu launcher a tela Início com `set-home-activity`, reinicie uma vez e confirme que a tela Início e o ADB voltam antes de
  qualquer outra coisa. Não ative um assistente de teclas do controle na mesma etapa. Uma JVC LT-43N7115
  (`TP.SK706S.PC822`, Android 11) travou na animação de inicialização sem ADB depois que as duas coisas foram
  feitas antes de um único reinício (#741).
- No Google TV, o launcher original também responde aos botões de app do controle (Netflix, YouTube e afins),
  e aos botões Input e Configurações/painel; então, depois de desativá-lo, peça que eu pressione cada um e
  remapeie os que não fizerem nada com os serviços de teclas do launcher: `input_key_keycodes` e `app_keys` com
  INPUT_KEY_SERVICE=1, `settings_key_keycodes` com HOME_KEY_SERVICE=1 (`config.xml` ou o tema).
  Ativar qualquer um dos assistentes pode custar mais do que os botões que ele mapeia: em um build TCL G09
  (Google TV 12), peça que eu mantenha o volume + pressionado antes e depois, porque um serviço vinculado que
  filtra teclas ali descarta as repetições - um volume em rampa vira um passo por toque, com um assistente ou os
  dois, tudo ou nada. Então diga de qual dos dois estou abrindo mão em vez de ativar em silêncio
  (`docs/devices/tcl-55p71b-g09-key-repeat.md` tem a bissecção e as três saídas). Em outros aparelhos isso não
  foi medido; se manter um botão pressionado parar de repetir depois que um assistente for ativado, é a mesma
  troca, não um controle quebrado.
  Um botão que a TV registra como `KEY_UNKNOWN` ou `KEY_PROGRAM` não pode ser identificado por keycode, já que
  todos os botões sem mapeamento o compartilham: leia o scancode com `getevent -lt` e use
  `settings_key_scancodes`, que só existe no `config.xml` (um tema pode definir keycodes, não scancodes).
- Depois do primeiro reinício com a nova tela Início, verifique o que a TV abre ao ligar
  (`logcat -b events -d | grep wm_set_resumed_activity`). Se o firmware colocar o app de TV ao vivo na tela
  sozinho, pergunte onde quero chegar, Home ou TV ao vivo: Home é `power_on_home` com HOME_KEY_SERVICE=1,
  TV ao vivo é `boot_to_live_tv` (`config.xml` ou o tema). Nunca defina os dois.
- No Android 11 e mais recentes, o launcher precisa declarar `<queries>` para
  `android.intent.category.LEANBACK_LAUNCHER`, ou a visibilidade de pacotes esconde todos os apps sem avisar e
  a grade aparece vazia; use como alvo um SDK recente, pois alguns aparelhos Google TV 14 recusam alvos antigos
  na instalação.
- Se você mesmo escrever o launcher, torne o tema dele explicitamente opaco (`windowIsTranslucent`,
  `windowIsFloating` e `windowSwipeToDismiss` como false): em alguns firmwares, `Theme.DeviceDefault` sai
  translúcido, o app de TV continua rodando por baixo da tela Início e, depois de uma entrada HDMI, a imagem fica na
  tela.
- Pergunte quantos espaços de dock eu quero (4, 5, 6 ou 7), quais apps e em que ordem; mantenha quatro se eu
  não tiver preferência. O launcher de referência já oferece isso: use `columns` e `dock_apps` em
  `launcher/app/src/main/res/values/config.xml` ou no `config.json` de um tema, sem criar um layout novo.
- Design no estilo Apple TV 4K: fundo preto absoluto; uma fileira de dock na parte inferior da tela, dentro de
  uma faixa arredondada um pouco mais clara com os apps que eu escolher; os demais apps em uma grade com o mesmo
  número de colunas abaixo, que rola para cima quando pressiono Baixo; um único destaque translúcido de "vidro"
  que salta de bloco em bloco em vez de bordas por bloco; o bloco em foco aumenta um pouco e mostra o nome
  embaixo; acima do dock, o nome do app do dock em foco em letras grandes e leves, com um brilho ambiente numa
  cor amostrada do banner; botões em forma de pílula foscos no canto superior direito para Entradas, Wi-Fi
  (mostrando o nome da rede) e Configurações; uma saudação, um relógio grande e fino e a data no canto superior
  esquerdo, em uma fonte de licença aberta baixada, como a Outfit. Entradas abre uma lista suspensa compacta de
  vidro sob a pílula, com as portas HDMI, AV e TV ao vivo, alternando pelo TV input framework.
- Torne a navegação pelo direcional determinística: Cima/Baixo movem exatamente uma fileira, Cima no dock vai
  para a barra superior, as pontas da barra superior não caem nos blocos. Lembre o último bloco em foco.
- Mantenha leve: a TV tem cerca de 1 GB de RAM. Sem desfoque, sem vídeo, sem consultas periódicas à rede.

Verificação
- Depois de cada mudança, injete teclas do controle por ADB, tire uma captura de tela da TV e olhe para ela:
  `tools/tv.py --screenshot shots/01-after.png DPAD_RIGHT` pressiona a tecla, captura na TV e baixa o PNG
  (omita as teclas para capturar o que já está na tela). Corrija o que vir antes de continuar.
- TV ao vivo, HDMI e alguns apps de streaming (Netflix) geram capturas vazias (0 bytes); isso é a TV, não um
  debloat quebrado, e `--screenshot` sai com 1 com essa mensagem. Confira
  `dumpsys activity activities | grep -i ResumedActivity` (alguns builds não mostram a linha
  `topResumedActivity`, mas mostram `mResumedActivity`; veja `docs/TROUBLESHOOTING.md`).
- Se as capturas continuarem mostrando um app que você já fechou, byte por byte, `screencap` está devolvendo o
  último quadro: confirme `mCurrentFocus` em `dumpsys window`, force a parada desse app e capture de novo.
- Se a tela parecer ampliada e cortada depois de uma instalação ou de um reinício, verifique as substituições de
  exibição antes de editar a grade do launcher: `wm size` e `wm density` mostram um valor físico ao lado de uma
  substituição, e uma substituição que sobrou de um experimento antigo de resolução, ou uma densidade que volta
  errada em alguns firmwares Sony MediaTek, não é um bug do launcher. Um
  `settings get secure display_density_forced` vazio é um padrão normal, não um dano - leia os três valores
  antes e coloque-os de volta se desfizer (`docs/TROUBLESHOOTING.md`).
- Se um botão do controle depender de um assistente de acessibilidade, verifique se o serviço está ativado e
  vinculado para o usuário atual e peça que eu pressione o botão real; uma tecla injetada não é prova (veja
  `docs/TROUBLESHOOTING.md`).
- Quando terminar, entregue um script de restauração, um script de compilação e instalação e um README que
  explique como reativar qualquer app e como mudar a ordem do dock ou o papel de parede.

---

Espere responder três ou quatro perguntas de múltipla escolha (quais apps você usa, o tamanho do dock e a ordem
dos apps, se mantém o assistente de voz, o Chromecast e as atualizações de firmware). Tudo é reversível.
