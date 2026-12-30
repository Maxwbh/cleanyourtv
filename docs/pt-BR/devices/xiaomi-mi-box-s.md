> Tradução para o português do Brasil de [docs/devices/xiaomi-mi-box-s.md](../../devices/xiaomi-mi-box-s.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi Box S (MIBOX4), segunda unidade

Uma segunda Mi Box S, feita com o `PROMPT.md` e o `examples/xiaomi-mi-box-s/debloat.txt` em 2026-10-21.
Mesmo build da primeira unidade: `Xiaomi/oneday/oneday:9/PI/3933:user/release-keys`, patch de segurança
2021-07-05, SDK 28, 2 GB de RAM, 1920x1080, `ro.adb.secure=1`. Feita com `tools/tv.py` (sem o binário adb)
e os scripts `.ps1`.

## O que bateu com a lista

Todos os pacotes da lista estavam nesta unidade e puderam ser desativados com `pm disable-user --user 0`.
Foram desativados em três lotes com capturas de tela entre eles (telemetria; PatchWall, fileiras e
atualizador; transmissão e pré-instalados), depois o launcher, depois o Backdrop, depois que
`screensaver_components` foi definido como `ClockDream`. Nada quebrou entre os lotes.

- Home: `com.google.android.tvlauncher` antes, como na primeira unidade. O único outro reivindicante do HOME
  era `com.android.tv.settings/.system.FallbackHome`; o setupwraith não reivindicava.
- O `launcher/build-and-install.ps1` funcionou de primeira: `set-home-activity` com o componente, o launcher
  original desativado, `mResumedActivity` em `com.gathin.tvhome/.MainActivity`.
- Depois de uma reinicialização, os mesmos 25 pacotes continuavam desativados: nada é reativado na
  inicialização. A tela Início e o Wi-Fi voltaram sozinhos. O `MemAvailable` era 1.08 GB antes (box ligada há algum
  tempo) e 1.23 GB logo depois da reinicialização.
- A pílula do Wi-Fi diz apenas "Wifi": a Localização está desligada, como o cabeçalho da lista diz.
- Só a Depuração USB já abriu a porta 5555 (`service.adb.tcp.port=5555`, `sys.usb.config=adb`).

## Onde esta unidade foi diferente

- **Nada estava desativado antes de começarmos** (`pm list packages -d` estava vazio). Os cinco apps que a
  lista mantém comentados como "já desativados nesta unidade" (Prime Video, YouTube Music, Play Movies, Play
  Games, Camera) estavam todos ativos aqui; foram desativados por escolha.
- O **Google Play Music** (`com.google.android.music`) estava instalado e ativo. O serviço fechou em 2020;
  desativado sem efeitos colaterais.
- **O Wi-Fi salvo não pertencia ao setupwraith**: `dumpsys wifi | grep -o 'cname=[^ ]*'` mostrava apenas
  `android.uid.system:1000` e `com.google.uid.shared:10011`. O setupwraith não era necessário para a tomada da
  Home neste build de Android TV 9 e foi deixado como estava.
- **O botão Apps do controle pode ficar útil.** Ele envia o scancode 580 (`KEY_APPSELECT`), que o
  `Vendor_2717_Product_32b9.kl` mapeia para `ALL_APPS`. O Android envia isso para `com.android.tv.settings`,
  que não faz nada com ele (a primeira unidade viu o mesmo, também no launcher original). O `HomeKeyService` do
  launcher captura `KEYCODE_ALL_APPS`, então ativá-lo (`-HomeKeyService` no
  `launcher/build-and-install.ps1`) transforma o botão Apps em um segundo botão Home. Verificado com o
  controle de verdade de dentro do VLC: o toque iniciou `com.gathin.tvhome/.MainActivity`.
- **O botão Live do controle abre o Google Play se não for substituído.** Em controles com um botão "Live"
  dedicado (revisões do controle MDZ-22-AB), ele envia o scancode 399 (mapeado para `BUTTON_4` no
  `Vendor_2717_Product_32b9.kl`). Depois que o `com.google.android.tv` (Live Channels) é desativado,
  pressioná-lo faz o `com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver` disparar uma busca na
  Play Store pelo pacote ausente ("Item not found").
  Mapeie-o com `app_keys`: `"scan:399:<package>"` (por exemplo, `"scan:399:org.smarttube.stable"`) e instale
  com `INPUT_KEY_SERVICE=1` (`-InputKeyService` no Windows) para que o `InputKeyService` consuma o scancode
  antes que o `partnercustomizer` o veja. **Não o mapeie como keycode 191 (`KEYCODE_BUTTON_4`):** esse keycode
  pode ser compartilhado com outros botões em alguns controles/layouts de teclas. A forma por scancode
  `scan:399` mira especificamente o botão Live físico.
- Os outros botões, verificados com o controle de verdade e `getevent -lt`: Home (`KEY_HOMEPAGE`), Voltar,
  voz (`KEY_VOICECOMMAND`, Assistente mantido) e Netflix (`KEY_VIDEO`, o scancode 393 é `NETFLIX` no mesmo
  `.kl`) funcionam com o launcher original desativado.

Um `live_tv_package` vazio (sem sintonizador) pode ser enviado como um `config.json` de tema com o
`tools/theme.ps1`, assim o `config.xml` continua com os padrões.

## Quarta unidade (2026-10-24)

Uma quarta Mi Box S, feita no Windows com o Claude e uma versão em linguagem simples do `PROMPT.md`, sem
terminal para o dono. Mesmo build das três primeiras: `Xiaomi/oneday/oneday:9/PI/3933:user/release-keys`, SDK
28, 2 GB de RAM, 1920x1080 a 320 dpi, 5 GB em `/data`. O launcher é o 2.6.0 (`0bb7f7ed`); nada em `launcher/`
foi mudado. O tema é [`examples/xiaomi-mi-box-s/theme/`](../../../examples/xiaomi-mi-box-s/theme/README.md).

O resultado, fotografado da própria TV. O LumiFlow alterna as fotos do próprio dono, embaralhadas, uma por
minuto:

| ![LumiFlow com céu nublado: dock de vidro, linha de estatísticas sob o relógio](../../devices/xiaomi-mi-box-s-lumiflow.jpg) | ![LumiFlow com a foto de um mosteiro](../../devices/xiaomi-mi-box-s-lumiflow-monastery.jpg) | ![LumiFlow com um motociclista em uma estrada à beira do lago](../../devices/xiaomi-mi-box-s-lumiflow-rider.jpg) |
|---|---|---|
| *LumiFlow: dock de vidro, linha de estatísticas, uma foto escurecida* | *A próxima foto da rotação* | *E a seguinte (o nome da saudação difere: capturada antes de ser renomeado)* |

| ![A mesma Home sem papel de parede](../../devices/xiaomi-mi-box-s-plain-home.jpg) | ![A proteção de tela Relógio do launcher](../../devices/xiaomi-mi-box-s-clock-screensaver.jpg) |
|---|---|
| *A mesma Home sem papel de parede* | *Proteção de tela Relógio (hora e data, sem imagens)* |

O nome da rede Wi-Fi está borrado nas capturas de tela. As fotos são do próprio dono e não fazem parte do tema.

O que foi diferente das outras unidades:

- **Já pela metade.** 15 pacotes estavam desativados antes de começarmos: todo o grupo do PatchWall,
  analytics, Alphonso, instalação automática e serviço de atualização, além de Live Channels, TalkBack, o spooler
  de impressão e o Play Games. Adicionamos YouTube Music, Play Movies & TV e Camera (`com.android.camera2`). O
  Prime Video ficou, porque o dono o usa.
- **Transmissão e voz mantidas.** `com.google.android.apps.mediashell`, `com.google.android.katniss`,
  `com.google.android.speech.pumpkin`, `com.google.android.tv.remote.service`, `com.mitv.milinkservice` e
  `com.mitv.videoplayer` continuam ativos. Depois de uma reinicialização, o `mediashell` estava instalado e
  ativo, e o `logcat` não tinha nenhum "No private key"; o dono confirmou a transmissão de um celular.
- **setupwraith não necessário.** `dumpsys wifi | grep -o 'cname=[^ ]*'` mostrava apenas
  `android.uid.system:1000` e `com.google.uid.shared:10004`, então o assistente de configuração continuou
  ativo, como na segunda unidade.
- **Botão Apps.** Transformado em um segundo botão Início sem a opção do script: com
  `enabled_accessibility_services` não definido (`null`), `settings put secure enabled_accessibility_services
  com.gathin.tvhome/.HomeKeyService` e `settings put secure accessibility_enabled 1` (o dono confirmou que o
  botão abre a tela Início). O `theme.ps1` mantém o serviço ao reiniciar a Home. A linha de appop `AUTO_START` no
  `build-and-install.ps1` imprime `Unknown operation string` aqui; inofensivo.
- **Proteção de tela.** `screensaver_components` era `com.google.android.backdrop/...Backdrop`. Trocado primeiro
  para `com.gathin.tvhome/.ClockDream`, depois o Backdrop foi desativado. `service call dreams 1` é recusado
  para o shell (`WRITE_DREAM_STATE`); `am start -n com.android.systemui/.Somnambulator` inicia a proteção de
  tela escolhida no lugar, e o `dumpsys dreams` mostrou `mCurrentDreamName=...ClockDream`.
- O **DNS privado** não estava definido (`null`/`null`). `private_dns_specifier dns.adguard-dns.com` e
  `private_dns_mode hostname` funcionaram: os sites carregaram, e `doubleclick.net` respondeu a partir do host
  local (cerca de 0.2 ms), ou seja, bloqueado. Para desfazer, apague as duas chaves em vez de gravar um padrão.
- **Atualizações automáticas da Play Store** foram desligadas em Play Store, foto do perfil, Settings,
  "Auto-update apps", "Don't auto-update apps". `uiautomator dump` retorna `null root node` na Play Store, então
  os passos foram toques de teclas com uma captura de tela depois de cada um. Havia quatro atualizações
  esperando; Xstream Play e Prime Video foram atualizados à mão. "TV Setup" e "Android TV Remote Service" foram
  deixados como estavam de propósito: são partes do sistema que mexem com a tela Início e o pareamento.
- **Armazenamento.** `/data` estava 68% cheio (1.6 GB livres) com 656 MB de caches de apps, a maior parte
  Hotstar, Zee5 e Xstream. `pm trim-caches 4G` o levou a 2.3 GB livres (53% usado) sem perder nenhum login.
- **Depuração USB desligada.** `settings put global adb_enabled 0` fechou a porta 5555 na hora (conferido pelo
  PC); a 8008 continua aberta porque a transmissão a usa. Ligue a depuração de novo para mudar qualquer coisa.

Números (a box do "antes" estava ligada havia 26 minutos, a do "depois", 3 minutos após uma reinicialização,
então parte do ganho é da reinicialização): `MemAvailable` 908 MB, depois 1,028 MB; memória em uso 1,079 MB,
depois 959 MB; swap 14 MB, depois 12 MB. A tela Início original ocupava 74 MB, a nova, 22 MB; o Backdrop ocupava cerca
de 63 MB quando rodava.

Duas coisas que vale saber:

- A rotação de papel de parede é em minutos inteiros (`integer(..., 0, 1440)` em `Config.java`), então `0.25`
  vira `0` e a rotação para. Um minuto é o mais rápido que o launcher 2.6.0 consegue fazer.
- A proteção de tela Relógio do launcher mostra apenas hora e data, nunca imagens.

## Quinta unidade (2026-10-25)

Uma quinta Mi Box S, feita no Windows com o `tools/tv.py` e os scripts `.ps1`. Mesmo build:
`Xiaomi/oneday/oneday:9/PI/3933:user/release-keys`, SDK 28, `ro.adb.secure=1`, no Wi-Fi. Nada em `launcher/`
foi mudado além do dock e de `columns` no `config.xml`.

- **O botão Apps custa a rampa de volume.** Com `com.gathin.tvhome/.HomeKeyService` vinculado (`dumpsys
  accessibility` lista `Service[label=Home button, ..., capabilities=8]`), o botão Apps abria a tela Início, mas
  manter Volume up pressionado movia um passo por toque. Com `enabled_accessibility_services` definido como `''`
  e `accessibility_enabled 0`, o mesmo botão mantido voltou a subir em rampa. Os dois casos verificados pelo
  dono no controle de verdade. É a troca descrita na
  [nota sobre repetição de teclas](tcl-55p71b-g09-key-repeat.md), aqui no Android TV 9. A segunda unidade
  ativou o assistente para o botão Apps e não verificou uma tecla de volume mantida. Este dono manteve a rampa,
  então o botão Apps não faz nada, como no launcher original.
- **O Projectivy Launcher era a tela Início**, segurando a tecla Início pelo próprio serviço de acessibilidade
  (`ProjectivyAccessibilityService`, também um filtro de teclas). O `resolve-activity` ainda apontava para
  `com.google.android.tvlauncher`, então o `build-and-install.ps1` tratou esse como o launcher original. O
  Projectivy foi desativado depois, em um lote posterior, quando o `mResumedActivity` mostrou o launcher novo
  depois da Home.
- **Duas configurações de instalação automática do Play:** além do `android.autoinstalls.config.xioami.mibox3`
  da lista em `/system/app`, uma atualização em `/data/app` tinha instalado
  `android.autoinstalls.config.xiaomi.mibox3`, escrito corretamente. Os dois foram desativados sem efeitos
  colaterais.
- **Live Channels mantido pelo script:** a verificação de handlers no script de desativação pulou o Live
  Channels (`com.google.android.tv`) porque ele responde a VIEW em um item de canal. Foi deixado como estava,
  então continua ativo.
- O Wi-Fi salvo pertencia a `android.uid.system`, não ao setupwraith, como na segunda e na quarta unidades.
  Depois de uma reinicialização, os 20 pacotes desativados continuaram desativados, e cinco minutos depois nem o
  PatchWall nem o atualizador estavam ativos.

## Compilando no Windows sem o Android Studio

O `launcher/build-and-install.ps1` procura um JDK apenas em `JAVA_HOME` ou no `jbr` do Android Studio. Um zip
do Temurin JDK 17 mais as ferramentas de linha de comando do Android (`sdkmanager "platforms;android-34"
"build-tools;34.0.0"`, SDK em `%LOCALAPPDATA%\Android\Sdk`) funcionaram com `JAVA_HOME` apontando para o JDK.

Na quarta unidade, o script encontrou o `jbr` do Android Studio, mas o Gradle wrapper falhou com
`Downloading ... gradle-8.9-bin.zip failed: timeout (10000ms)` em uma conexão lenta (duas vezes, também a
120 s). `curl -L -C - --retry 20 --retry-all-errors` baixou o zip em cerca de 8 minutos; o SHA-256 dele bateu
com o `distributionSha256Sum` em `launcher/gradle/wrapper/gradle-wrapper.properties`. Apontar o
`distributionUrl` para o arquivo local (`file:///C:/.../gradle-8.9-bin.zip`) só naquele build permitiu que
terminasse, e o arquivo de propriedades foi restaurado depois com `git checkout`. O `tools/venv` também é
necessário antes de rodar o script (`python -m venv tools\venv` e depois
`tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt`).

Convivência: um dia até agora na quarta unidade; ainda falta deixar uns dias de uso, como o CONTRIBUTING.md
pede.
