> Tradução para o português do Brasil de [examples/hisense-u7-wutaishan/README.md](../../../../examples/hisense-u7-wutaishan/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense U7 (55U7SG, wutaishan)

Google TV no Android 14, EUA. As listas são `debloat.txt` e `debloat-keep-airplay.txt`. Esta página trata da
conexão, do controle remoto e das configurações do launcher (tela inicial). É novo neste aparelho? Comece pelo
caminho rápido.

## Caminho rápido

A versão curta para uma U7 ou U7SG neste firmware (`wutaishan`; `ro.vt.product.model` 65U75SUA nas duas
unidades 65U7SG), na ordem que funcionou. Quatro unidades estão descritas abaixo; cada passo cita a seção com
os detalhes.

1. **Conecte pela Depuração sem fio.** A porta 5555 está fechada. Pareie com o código, conecte à porta da tela
   principal de Depuração sem fio e aponte as ferramentas para ela ([Conectando](#conectando),
   `tools/native-adb.md`). A porta muda a cada reinício.
2. **Confira se é este firmware.** `tools/venv/bin/python -I tools/tv.py --probe` deve informar `wutaishan` e
   Android 14. As quatro unidades aqui rodavam o build `UKN6.251123.001.049`.
3. **Escolha aonde você quer chegar.**

   | Você quer | Faça | Tela inicial | AirPlay nativo |
   |---|---|---|---|
   | A tela inicial do Google TV, sem a aba da Hisense e os rastreadores | só o passo 4 | Google TV | continua |
   | O launcher, e o AirPlay se a sua unidade o mantiver | passos 4 a 7 | o launcher | continuou em 3 de 4 unidades |

   `debloat.txt` é a lista mais curta da primeira unidade, escrita para o launcher. `debloat-keep-airplay.txt` é
   a mais longa, que deixa o `setupwraith` e a tela inicial do Google TV em paz, e é por ela que se deve começar
   nos dois casos. Ela mantém AirPlay, Cast, Assistente, DLNA, os apps de streaming, atualizações de firmware,
   TV ao vivo e as entradas; o cabeçalho dela diz quais pacotes são esses.
4. **Aplique `debloat-keep-airplay.txt` um lote por vez** (comente os lotes posteriores), reiniciando depois de
   cada um e conferindo AirPlay, Cast, uma entrada HDMI e o controle. Se a aba da Hisense ainda aparecer
   depois, limpe os dados da tela inicial do Google TV (`pm clear com.google.android.apps.tv.launcherx`). Pare
   aqui para a primeira linha da tabela.
5. **Esqueça a rede Wi-Fi e conecte-se a ela de novo** antes que qualquer coisa toque no `setupwraith`: ele era
   o dono da rede salva em todas as unidades que verificaram. `dumpsys wifi | grep -o 'cname=[^ ]*'` precisa
   mostrar `android.uid.system:1000`.
6. **Instale o launcher** e depois desative o `setupwraith`: descomente a última linha de
   `debloat-keep-airplay.txt` e aplique a lista de novo. Sem JDK no computador, `tools/docker-build.sh` compila
   o launcher e `SKIP_BUILD=1 launcher/build-and-install.sh` o instala. Envie o `config.json` com
   `tools/theme.sh examples/hisense-u7-wutaishan`.
7. **Confira o AirPlay a partir de um dispositivo Apple.** Se a sua unidade for a uma em quatro que para de se
   anunciar, volte atrás (`tools/restore.sh` com a linha Undo da lista) ou use um app receptor de AirPlay.
8. **Traga de volta os botões de apps do controle.** Instale com os dois assistentes de teclas ligados e
   adicione `"key_filter": true` e os seus próprios `app_keys` ao `config.json` antes de enviá-lo
   ([Botões do controle na quarta unidade](#botões-do-controle-assistentes-de-teclas-não-o-leitor-de-log)). O volume mantido
   pressionado passa então a avançar um passo por toque; essa é a troca. Para manter a subida contínua, deixe o
   `config.json` como está e pule os assistentes: os botões de apps além do da Netflix continuam mortos.
9. **Desligue a Depuração sem fio** quando terminar e confira a porta com `tools/adb-closed.py`.

O mesmo caminho em comandos, com `TV_HOST` e `TV_ADB_BINARY` exportados:

```bash
adb pair <tv ip>:<pairing port>                # 1, code from "Pair device with pairing code"
adb connect <tv ip>:<port>                     # the port on the main Wireless debugging screen
export TV_ADB_BINARY="$(command -v adb)" TV_HOST=<tv ip>:<port>
tools/venv/bin/python -I tools/tv.py --probe   # 2
tools/disable.sh examples/hisense-u7-wutaishan/debloat-keep-airplay.txt   # 4, once per batch
tools/docker-build.sh                          # 6, or build natively and drop SKIP_BUILD
INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 SKIP_BUILD=1 launcher/build-and-install.sh   # 6 and 8
tools/disable.sh examples/hisense-u7-wutaishan/debloat-keep-airplay.txt   # 6, with the last line uncommented
tools/theme.sh examples/hisense-u7-wutaishan   # 6 and 8
tools/adb-closed.py <tv ip> <port>             # 9, after the toggle is off
```

O que esperar depois:

- Netflix, Entrada e o botão de app personalizado funcionam sem assistente. Os outros botões de apps precisam
  do passo 8.
- A engrenagem só funciona na tela inicial. Dentro de um app, o Android a captura antes que qualquer assistente
  a veja.
- AirPlay e Cast demoram um pouco para subir depois de um reinício.
- Apps que você deixou um minuto atrás começam do zero: o firmware mata apps em segundo plano
  ([Também aprendido nesta unidade](#também-aprendido-nesta-unidade)).
- Settings > Apps > Add more apps (Configurações > Apps > Adicionar mais apps) volta para a tela inicial com a
  tela inicial do Google TV desativada. Use o bloco da Play Store.
- Um envio de tema substitui as configurações do launcher alteradas na TV (colunas, opacidade da dock e
  afins), então mantenha as suas no `config.json`.
- Deixe `com.vt.tv.smartsense*` e `com.vt.tv.aiot*` ativados (Recovery em uma placa relacionada), e o Bluetooth
  ligado (o controle é Bluetooth).

## Conectando

A depuração USB não abre a porta 5555 neste aparelho. Use a Depuração sem fio: pareie uma vez com o código de
Pair device with pairing code (Parear dispositivo com código de pareamento) e depois conecte à porta da tela
principal de Depuração sem fio (`tools/native-adb.md`). Ela se desliga a cada reinício ou queda do Wi-Fi e
volta em uma porta nova.

## Controle remoto (SmartRC, Bluetooth)

- Entrada envia `KEY_F14`. O próprio alternador da Hisense (`com.vt.tv.input`) o trata, sem precisar de
  assistente. `config.json` define `handle_view_inputs` como `false`, para que a TV não pergunte qual app abrir.
- A engrenagem envia o scancode 598 (`0x256`) e nenhum keycode. Para usá-la, coloque 598 em
  `settings_key_scancodes` no `launcher/app/src/main/res/values/config.xml` e instale com `HOME_KEY_SERVICE=1`.
  Um tema não pode definir scancodes.
- O volume para de repetir enquanto um assistente de teclas filtra as teclas, como no hengshan. Eu mantive a
  subida contínua, então `config.json` define `key_filter` como `false`. A engrenagem não faz nada. O botão
  Configurações na tela inicial abre o mesmo painel.
- O microfone é do tipo manter pressionado para falar, como no original.

## Configurações do launcher

`config.json` oculta os blocos que a barra superior já cobre (Live TV, TV Settings) e dois apps da Hisense
(MyMusic e a central de mídia USB). Ele também aponta o menu Inputs para o app de TV ao vivo. Envie-o com
`TV_HOST=<tv ip> tools/theme.sh examples/hisense-u7-wutaishan`.

A proteção de tela do Google (`dreamx`) continua funcionando com o launcherx desativado.

## Segunda unidade: Hisense 65U88QG

Uma Hisense 65U88QG (`SmartTV 4K FFM`, `wutaishan`, Google TV 14, build `UKN6.251123.001.049`) recebeu esta
lista sem alterações via ADB em 2026-11-21: quatro lotes com uma captura de tela entre eles e depois três
reinícios. A lista de desativados ficou idêntica depois de cada reinício. É um relato de uma sessão, ainda sem
vários dias de convivência. Já desativados de fábrica nesta unidade: `com.google.android.partnersetup`,
`com.google.android.feedback`, `com.google.android.syncadapters.calendar` e `net.vidaatv.hisense.android.tv`.

Verificado pelo dono depois: a tela inicial após reinícios, TV ao vivo e HDMI 1 e 2 pelo menu Inputs,
Chromecast a partir de um celular, AirPlay, Gemini, YouTube e Netflix. Ao ligar, o aparelho abre o
`FallbackHome` e depois o launcher.

O que diferiu da U7:

- **O AirPlay continuou funcionando.** Com o `setupwraith` desativado, o aparelho ainda anunciava
  `_airplay._tcp` na LAN, e o dono reproduziu nele a partir de um dispositivo Apple. Na U7 ele parou de se
  anunciar. Mesmo build, então a diferença não é explicada aqui; uma terceira unidade diria o que é usual.
- **A porta 5555 estava aberta** no começo (`service.adb.tcp.port` 5555, não persistente). Depois de um reinício
  ela estava fechada, e o resto da sessão rodou pela Depuração sem fio. Ela voltou em uma nova porta de conexão
  uma vez enquanto a opção continuava ligada, então releia `adb mdns services` quando uma conexão ficar
  offline.
- **O `setupwraith` era o dono da rede Wi-Fi salva** aqui também. Selecioná-la de novo nas Configurações não
  bastou (o `cname` continuava `setupwraith`); foi preciso esquecê-la e conectar de novo com a senha, depois
  do que `cname=android.uid.system:1000`, e desativar o assistente deixou o Wi-Fi ativo.

### Botões do controle

Lidos das linhas `WindowManager: interceptKeyTq` no `logcat` enquanto o dono pressionava cada botão. "Morto" é
com o `launcherx` desativado e sem assistente de teclas:

| Botão | keycode | scancode | Sem assistente |
|---|---|---|---|
| Netflix | 265 | 470 | funciona (`NETFLIX_KEY_START`) |
| YouTube | 190 | 469 | morto |
| Prime Video | 1503 | 468 | morto |
| Disney+ | 1562 | 418 | morto |
| Tubi | 1561 | 419 | morto |
| Engrenagem | 83 | 598 | morto |
| Perfil | 288 | 600 | morto |
| Live TV | 172 | 362 | morto |
| Entrada | 1594 | 184 | funciona (`com.vt.tv.input`) |
| Botão de app personalizado | 1554 | 420 | funciona (o handler da Hisense abre o app atribuído) |

O firmware manda os mortos para o `launcherx` ou o `com.vt.tv.smartsense`. Para trazê-los de volta, coloque uma
entrada `app_keys` por botão no `launcher/app/src/main/res/values/config.xml` e instale com
`INPUT_KEY_SERVICE=1` (o Android descarta o assistente a cada reinstalação, então passe isso sempre). O
mapeamento do dono:

```xml
<string-array name="app_keys" translatable="false">
    <item>190:com.google.android.youtube.tv</item>              <!-- YouTube -->
    <item>1503:com.amazon.amazonvideo.livingroom</item>         <!-- Prime Video -->
    <item>1562:com.disney.disneyplus</item>                     <!-- Disney+ -->
    <item>1561:com.google.android.youtube.tvmusic</item>        <!-- Tubi button, repurposed -->
    <item>83:settings</item>                                    <!-- gear -->
    <item>288:screensaver</item>                                <!-- profile, repurposed -->
    <item>scan:362:input:com.vt.source.external/.hdmi.HdmiTvInputService/HW2</item> <!-- Live TV -> HDMI 1 -->
</string-array>
```

Netflix, Entrada e o botão de app personalizado não precisam de entrada. Teclas injetadas nunca chegam ao
assistente, então teste com o controle real.

Volume: com o assistente vinculado, o volume mantido pressionado avançava um passo por toque (a troca da
[nota sobre repetição de tecla](../../devices/tcl-55p71b-g09-key-repeat.md)). `consume_volume_keys` não
ajudou. `volume_pauses_filter` ajudou em parte: toque uma vez, depois mantenha pressionado dentro de 4 s e ele
sobe continuamente; manter pressionado a frio é um passo só. O dono ficou com isso. Nenhuma soundbar estava
conectada, então o volume por CEC não foi testado.

Não testado: uso por vários dias, CEC e uma soundbar eARC, HDMI 3, AV.

## Terceira unidade: Hisense 65U7SG (65U75SUA)

Uma Hisense 65U7SG (`ro.vt.product.model` 65U75SUA, `SmartTV 4K FFM`, `wutaishan`, Google TV 14, build
`UKN6.251123.001.049`, EUA) passou pelo debloat em 2026-10-28, um dia antes de esta lista entrar, com uma lista
iniciada a partir da do hengshan. O dono a usa diariamente desde então, passando por espera durante a noite,
reinícios pelas Configurações e uma retirada da tomada em 2026-11-26. Nada estava desativado de fábrica nesta
unidade.

O que diferiu da U7 e da 65U88QG:

- **O AirPlay continuou funcionando**, como na 65U88QG. O dono reproduziu nele a partir de um iPhone depois que
  o `setupwraith` foi desativado, e depois de tirar da tomada, quatro semanas mais tarde, o aparelho ainda
  anunciava `_airplay._tcp` (`manufacturer=HVCL`). Duas de três unidades o mantiveram.
- **A tela inicial do Google TV continuou ativada.** O `launcherx` fica atrás do launcher com um tema que define
  `"key_filter": false` e `"stock_home_redirect": "com.google.android.apps.tv.launcherx"`, instalado com
  `HOME_KEY_SERVICE=1`. A engrenagem abre o painel de configurações rápidas do Google TV, e o volume mantido
  pressionado sobe continuamente. `cmd package set-home-activity` imprimiu `Success`, mas a tela inicial
  continuou no launcherx, então a ordem que funcionou foi: instalar com o launcherx desativado (o padrão),
  enviar o tema e depois `pm enable --user 0 com.google.android.apps.tv.launcherx`.
- **Isso custa um passo depois de um reinício de verdade.** O HiPerf da Hisense (`VtInterceptApp` no
  `services.jar`) se recusa a iniciar processos de terceiros para serviços e broadcasts enquanto o launcherx
  está na frente:

  ```
  HiPerf  : [VtInterceptApp] intercept 3rd app.processName: com.gathin.tvhome(service) before boot_completed, topPkgName: com.google.android.apps.tv.launcherx
  ```

  Depois de um reinício ou de um corte de energia, o assistente da tela inicial fica em "Binding services" no
  `dumpsys accessibility`, e a tela inicial continua no Google TV. A lista de permissões do HiPerf
  (`settings put global allowed_self_launch_3rd_packages`) não ajudou, e no Android 14 o shell não consegue
  desativar sozinho a `HomeActivity` do launcherx. Abrir o launcher uma vez pela fileira de apps do Google TV
  funciona, porque o HiPerf não bloqueia activities, e a tela inicial então redireciona até o próximo reinício.
  O botão de energia aqui é espera (o uptime continua contando), e a espera nunca desfez isso, nem 12 horas
  durante a noite. Se o aparelho reinicia com frequência, desative o launcherx, como esta lista faz.
- **Há mais coisas desativadas do que na U7**, sem problemas em quatro semanas: `com.vt.factory`,
  `tv.mopa.ginga` e `tv.mopa.tias` (os três sob "Leave enabled" no `debloat.txt`),
  `com.vt.tv.calmanconnector`, `com.vt.tv.mediacenter`, `com.vt.tv.singlelisten`, Miracast
  (`com.vt.tv.mobiledeviceconnectiontips`), `com.android.printspooler`, `com.android.providers.calendar` e
  `com.android.providers.contacts`. `com.vt.tv.ai_sense` e `com.vt.udpserver` continuaram ligados.
- **O dono também desativou** YouTube Music, Play Games, Instagram, o app oficial do YouTube e o Chromecast
  integrado (`com.google.android.apps.mediashell`). Com o mediashell desativado, o botão Cast do celular não
  encontra mais a TV. AirPlay e clientes do YouTube vinculados com um código de TV ainda funcionam.

Como na 65U88QG, a rede Wi-Fi salva precisou ser esquecida e conectada de novo antes que o `setupwraith`
pudesse sair. Desligue a Depuração sem fio e a Depuração USB quando terminar.

Não testado: CEC, soundbar, armazenamento USB.

## Quarta unidade: Hisense 65U7SG (65U75SUA)

Uma segunda 65U7SG (`ro.vt.product.model` 65U75SUA, `wutaishan`, Google TV 14, build
`UKN6.251123.001.049`, EUA) seguiu o caminho rápido acima em 2026-12-05. É um relato de três dias, ainda sem
uma semana de convivência: a lista, os assistentes de teclas e o mapeamento de botões ainda estavam como
deixados em 2026-12-07.

Depois de um reinício no fim da sessão: todos os 24 pacotes de `debloat-keep-airplay.txt`, mais o
`setupwraith` e o launcherx, continuavam desativados, a tela inicial era o launcher, o Wi-Fi reconectou sozinho
e o AirPlay subiu de novo (`airplay_sys` escutando na TCP 7000).

O que diferiu das outras três:

- **`debloat-keep-airplay.txt` foi aplicada primeiro**, em seus quatro lotes, com a tela inicial do Google TV
  mantida, e a aba da Hisense saiu depois que os dados do launcherx foram limpos. O launcher veio em seguida,
  com `setupwraith` e launcherx desativados.
- **O AirPlay continuou funcionando** com o `setupwraith` desativado, depois que a rede Wi-Fi foi esquecida e
  conectada de novo. Isso faz três unidades de quatro.
- **O botão Live TV registrou o keycode 297 aqui.** O 172 (scancode 362), que a tabela da 65U88QG tem como
  Live TV, é o botão Recent Apps neste controle.
- **O launcher foi compilado no Docker** (`tools/docker-build.sh`): o computador não tinha JDK.

### Botões do controle: assistentes de teclas, não o leitor de log

Com o launcherx desativado, os botões de apps ficam mortos, como na 65U88QG. Há duas formas de trazê-los de
volta, e só uma se sustentou nesta placa.

**O leitor de log foi tentado primeiro.** O Remote buttons, um projeto cujo repositório foi removido do GitHub
desde então, lê as linhas de teclas do gerenciador de janelas e não filtra nenhuma tecla, então o volume
mantido pressionado continua subindo. Duas coisas o impediram aqui:

- No Android 14, toda inicialização do `logcat` dele precisa de um "Allow access to all device logs" (permitir
  acesso a todos os registros do dispositivo), dado uma vez, na TV.
- Algo no firmware o mata, junto com o player de TV ao vivo (`com.vt.tv.tvcenter`) no mesmo segundo, cerca de
  um minuto depois que se sai de uma entrada HDMI. Isso cancela o Allow. Os dois processos registraram
  `WIN DEATH` e "has died", e o `dumpsys activity exit-info` dá o mesmo motivo para os dois:

  ```
  reason=2 (SIGNALED) status=9
  ```

  Nem o ActivityManager nem o lmkd registraram uma linha "Killing", então os logs não dizem quem enviou o
  sinal. Ele atingiu um uid de app e o uid 1000 ao mesmo tempo, então roda como root ou dentro do system
  server. O `vendor.vt.ham@1.0-service` foi o primeiro suspeito; as próprias regras da Hisense para matar apps
  no `services.jar` (em "Também aprendido", abaixo) são o outro, e nenhum está confirmado. A lista de exceções
  do deviceidle não manteve o complemento vivo, e nada menos que root manteria.

Então cada sessão de HDMI terminava com os botões mortos até o dono permitir o log de novo.

**Os assistentes de teclas do launcher foram o que ficou.** O assassino deixa o launcher em paz e nada pede
confirmação. O dono aceitou o custo conhecido: o volume mantido pressionado avança um passo por toque.

- Os dois assistentes precisam estar ligados
  (`INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 launcher/build-and-install.sh`), para que
  `enabled_accessibility_services` liste `com.gathin.tvhome/.HomeKeyService` e
  `com.gathin.tvhome/.InputKeyService`. O `HomeKeyService` sozinho nunca ligou o filtro de teclas do Android
  aqui (o `dumpsys input` mantinha `InputFilterEnabled: false`); adicionar o `InputKeyService` ligou. O motivo
  não é conhecido.
- **Isso se sustentou após um reinício**: os dois assistentes foram vinculados de novo com
  `InputFilterEnabled: true`, e nada pediu confirmação.
- O mapeamento do dono, adicionado ao `config.json`:

  ```json
  "key_filter": true,
  "settings_key_panel": true,
  "settings_key_keycodes": [83],
  "app_keys": [
    "297:input:com.vt.source.external/.hdmi.HdmiTvInputService/HW4",
    "172:com.vt.tv.tvcenter",
    "190:com.google.android.youtube.tv",
    "1503:com.crunchyroll.crunchyroid",
    "1562:com.hulu.livingroomplus",
    "1593:com.wbd.stream",
    "284:home"
  ]
  ```

  297 é o botão Live TV neste controle, enviado para HDMI 3 (`HW4`; `tools/tv.py 'dumpsys tv_input'` lista as
  outras: `HW2` é HDMI 1, e a própria configuração `current_source` do firmware conta um a mais, 3 para HDMI 1
  e 5 para HDMI 3). 172 é o botão Recent Apps, dado aqui ao app de TV ao vivo. 1503 é o botão do Prime Video;
  1562 e 1593 também são botões de apps, os três dados a outros apps. 284 é Apps. Os códigos foram lidos das
  linhas `interceptKeyTi ... action=0`.
- **A engrenagem (83, `KEYCODE_NOTIFICATION`) abre o painel de configurações rápidas apenas na tela inicial.**
  Dentro de um app, o sistema a pega para o próprio painel de notificações antes do filtro de acessibilidade,
  com qualquer um dos assistentes.
- **Não rode o leitor de log e os assistentes juntos**: os dois responderiam ao mesmo toque. Ao passar de um
  para o outro, desligue o serviço de acessibilidade do complemento, aplique `pm disable-user` nele e restaure
  `persist.log.tag.WindowManager` e a lista de exceções do deviceidle.

Leia os seus próprios keycodes com `logcat -s WindowManager:D` enquanto pressiona cada botão. Teclas injetadas
não contam.

### Também aprendido nesta unidade

- **Não há botão PS pelo controle da TV.** O controle da Sony o envia por Bluetooth, e o único CEC Root Menu que
  a TV envia vem da tecla Início, que o Android retém. Use o controle do console, o PS App, o Media Remote da
  Sony ou um controle universal que pareie com o console.
- **Um complemento de ativar/desativar Bluetooth não serve aqui.** O Android 13 e posteriores impedem um app de
  alternar o Bluetooth, e com o Bluetooth desligado o controle some.
- **Um controle que parecia travado era a conexão Bluetooth dele caindo.** Recolocar as pilhas o trouxe de
  volta.
- **Com uma soundbar no ARC** (volume absoluto), a barra de volume do Google TV não mostra número.
- **Settings > Apps > Add more apps (Configurações > Apps > Adicionar mais apps) volta para a tela inicial.**
  Ele envia um link fixado na tela inicial do Google TV (`com.google.android.apps.tv.launcherx`), que está
  desativada, então nada o atende e as Configurações da TV fecham. A própria Play Store fica intacta: abra-a
  pelo bloco dela na tela inicial.
- **Apps em segundo plano são mortos cerca de um minuto depois que você os deixa**, então Netflix, YouTube e
  Spotify geralmente começam do zero. `dumpsys activity exit-info <package>` mostra `SIGNALED`, status 9, para
  todos eles no mesmo segundo. O código da Hisense no `services.jar` (`com.android.server.am.Vt*`) lê as regras
  dele de `/vendor/etc/vt_perf.json`, que é somente leitura: mata apps em cache numa troca de app quando a
  memória está curta e limita os processos em cache a 16. Qual regra dispara aqui não está confirmado, e o
  shell não consegue mudar o arquivo. Para deixar mais folga, o dono desativou a conversão de texto em voz do
  Google (`com.google.android.tts`, cerca de 145 MB); a busca por voz continuou funcionando. Se isso reduziu as
  mortes, ainda não se sabe.
- **A Netflix toca a animação de abertura duas vezes** em uma inicialização a frio. Um toque no bloco é uma
  abertura no log, então é coisa da própria Netflix, não do launcher nem da lista.
- **A TV esconde as aberturas de activity no `logcat`** (`persist.log.tag` é `E`).
  `setprop log.tag.ActivityTaskManager I` as mostra até o próximo reinício; volte o valor para vazio depois.

Não testado: uso por uma semana, TV por antena depois do lote 4, armazenamento USB.
