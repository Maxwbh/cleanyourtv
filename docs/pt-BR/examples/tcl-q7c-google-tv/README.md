> Tradução para o português do Brasil de [examples/tcl-q7c-google-tv/README.md](../../../../examples/tcl-q7c-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL Q7C (G08, Google TV, Android 14), firmware europeu

TCL Q7C QD-Mini LED, dispositivo `G08`, modelo "Smart TV Pro", produto `G08_4K_GB`, firmware `UTT2.250416.001 AU02`,
MediaTek `tcl9618`, cerca de 2.4 GB de RAM. O mesmo build de firmware da lista 85RM7L e a mesma placa G08 das listas
C755, QM6K e 75T7 (EUA). Configurada por Ethernet na Áustria. As duas metades funcionam neste aparelho: a lista de
debloat e o launcher Clean Your TV como Home.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 37 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Dock, blocos da TCL ocultos, app de TV ao vivo, os botões Settings e YouTube; envie com `tools/theme.sh` |
| `65q7d-pro-home.png` | Home na segunda unidade, uma TCL 65Q7D Pro (veja [Segunda unidade](#segunda-unidade-65q7d-pro-grécia-wi-fi)) |

**Quanto teste há por trás:** um aparelho, a partir de 21 de outubro de 2026. Os primeiros 35 pacotes foram
desativados em cinco lotes e sobreviveram a um reinício. O launcherx e o setupwraith foram desativados depois,
para o novo launcher. YouTube, TV ao vivo, a lista de HDMI no menu Inputs, os botões Input, Settings e YouTube e a
navegação por D-pad foram verificados na TV.

Todos os comandos rodam a partir da raiz do repositório, com o IP da TV em `TV_HOST`. A Depuração USB precisa estar
ligada enquanto você os executa. Neste aparelho, ligá-la abre a porta 5555 sozinha. A Depuração sem fio não pode ser
ligada por Ethernet e não é necessária.

## Instalar

A ordem importa: o setupwraith sai enquanto a tela inicial do Google TV ainda detém a tela Início, depois o
`build-and-install.sh` inicia o novo launcher e só então desativa o launcherx. O `disable.sh` pula o launcherx na
primeira execução (a proteção da tela Início dele), que é o que você quer aqui, desde que nenhum outro launcher esteja
instalado: a proteção só segura o launcherx quando nada mais poderia responder à tela Início, então com o Projectivy ou
outro launcher na TV ela desativa o launcherx na mesma execução, e esse launcher assume a tela Início até o
`build-and-install.sh` (com `STOCK_LAUNCHER=none`, já que ele não conhece esse launcher) tornar o novo launcher a
Home. Visto em uma unidade G08 EU, [tcl-g08-eu-android12](../tcl-g08-eu-android12/README.md).

```bash
FORCE_SETUPWRAITH=1 TV_HOST=<tv-ip> tools/disable.sh examples/tcl-q7c-google-tv/debloat.txt
INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 TV_HOST=<tv-ip> launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/tcl-q7c-google-tv
```

`FORCE_SETUPWRAITH=1` é só para um aparelho em Ethernet sem nenhum Wi-Fi salvo: ali o `dumpsys wifi` não mostra
nenhum dono de rede, e o `disable.sh` então joga pelo seguro e pula o setupwraith. No Wi-Fi, execute
`tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"` primeiro. Se a rede pertencer ao setupwraith, esqueça-a e
entre nela de novo em Settings antes de desativar o assistente.

O `build-and-install.sh` precisa do JDK 17 para o Gradle 8.9. Em um Mac em que `java_home -v 17` responde com um JDK
mais novo, passe `JAVA_HOME` explicitamente.

## Desfazer tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/tcl-q7c-google-tv/debloat.txt com.google.android.apps.tv.launcherx
```

## Por que a tecla Início aceita `pm disable-user` e nada mais

Confirmado de novo na unidade zh-TW desta placa. Quatro outros caminhos foram tentados em um aparelho real e não
funcionam neste firmware:

| Caminho | Resultado |
|---|---|
| `cmd package set-home-activity --user 0 <component>` | Imprime `Success`, mas nada muda: o `resolve-activity` ainda retorna o launcher antigo e nenhuma atividade preferida é registrada. Um no-op neste build. |
| `android:priority` no `<intent-filter>` de HOME | Ignorado para apps de terceiros. O APK instalado foi puxado de volta e verificado com `priority="2"`, depois `"1000"`; o gerenciador de pacotes continuou informando `priority=0` e resolvendo para o `setupwraith`. |
| `cmd role add-role-holder android.app.role.HOME <pkg>` | Tem sucesso — `dumpsys role` mostra `holders=<pkg>` — mas a resolução da HOME o ignora. |
| `pm disable-user <setupwraith>/<...>.RecoveryActivity` | Recusado: `SecurityException: Shell cannot change component state for ...` |

O último é o motivo de o pacote `setupwraith` inteiro precisar sair, e de a verificação acima sobre o dono do
Wi-Fi importar.

## Botões do controle

Todos os botões deste controle chegam como scancode 240 (`KEY_UNKNOWN`). O `TclKeyLayoutMap` da TCL os distingue
pelo usage HID e os transforma em keycodes, então mapeie-os por keycode (entradas por scancode colidiriam todas).
Encontrados com `logcat -v time` enquanto os botões reais eram pressionados: procure `InputReader ... TIDD: keyCode=`.

| Botão | Keycode | Sem a tela inicial do Google TV | Aqui |
|---|---|---|---|
| Home | 3 | funciona | |
| Input | 178 (`KEYCODE_TV_INPUT`) | funciona: a TCL desenha o próprio painel de fontes (`com.tcl.suspension`) | |
| Settings (engrenagem) | 83 (`KEYCODE_NOTIFICATION`) | não faz nada (era o painel do launcherx) | `settings_key_keycodes: [83]`, `HOME_KEY_SERVICE=1` |
| YouTube | 190 (`KEYCODE_BUTTON_3`) | não faz nada | `app_keys: 190:com.google.android.youtube.tv`, `INPUT_KEY_SERVICE=1` |
| Netflix | 4062 | não faz nada | deixado sem mapeamento (a Netflix está desligada) |
| Prime Video | 4099 | não faz nada | deixado sem mapeamento |
| TCL Channel | 4020 | não faz nada | deixado sem mapeamento |
| (botão de app) | 4057 | não faz nada | deixado sem mapeamento |
| (botão de app) | 4141 | não faz nada | deixado sem mapeamento |
| Mic | 84 (`KEYCODE_SEARCH`) | com o katniss desligado, abre a pesquisa da Play Store | |

Um controle infravermelho neste mesmo build envia um scancode próprio para cada botão, inclusive os botões
coloridos: veja [Décima segunda unidade](#décima-segunda-unidade-55q6c-controle-infravermelho).

O botão YouTube envia 190 aqui. A lista G09 mapeia 4065 para o botão YouTube dela, então confira o seu. Passe de
novo os dois flags `*_KEY_SERVICE=1` em toda reinstalação: uma reinstalação remove os serviços da lista de
acessibilidade.

## Notas sobre este aparelho

- **Confira que o ADB está realmente fechado quando terminar.** Aqui a chave de Depuração USB nas Developer options
  não pegou: `settings get global adb_enabled` ainda dizia `1`, e a porta 5555 continuava aberta após um reinício.
  `tools/tv.py 'settings put global adb_enabled 0'` a fechou. A conexão cai no meio do comando, então uma saída
  diferente de zero é esperada. Depois revogue as autorizações na TV, reinicie e verifique com
  `tools/adb-closed.py <tv-ip>` ("Connection refused").
- A interface roda com uma substituição de resolução 1920×1080 no painel 3840×2160, a 60 Hz: o único modo de tela
  que o Android oferece. Essa é a configuração original, não algo que o launcher mudou.
- O menu Inputs lista os nomes dos dispositivos HDMI-CEC (aqui "Soundbar · HDMI 1", "PC · HDMI 2") vindos do
  framework de entradas da TV, mais a TV ao vivo (`com.tcl.tv`).
- Capturas de tela da TV ao vivo e do HDMI saem vazias (0 bytes). `dumpsys activity activities | grep topResumedActivity`
  mostra `com.tcl.tv/com.tcl.player.TVActivity`.
- O modo ambiente (`dreamx`) foi deixado ativado. Não foi verificado se a proteção de tela dele ainda funciona com o
  launcherx desligado.

## Segunda unidade: 65Q7D Pro (Grécia, Wi-Fi)

A sessão de um dono em 2026-10-22, seguindo o [`PROMPT.md`](../../PROMPT.md) no Windows 11 com as ferramentas do
repositório (upstream `4c55533`, launcher 2.6). O firmware é o mesmo build da Q7C acima (`G08_4K_GB`, `AU02`),
então o `debloat.txt` daqui é a lista a executar; esta seção registra as diferenças e o que foi diferente nesta
unidade. Os pacotes foram aplicados em cinco lotes com `tools/disable.sh` e verificados após um reinício. O aparelho
foi verificado de novo em 2026-12-27, depois de dois meses com a lista: veja [Dois meses depois](#dois-meses-depois).
Nada foi adicionado a `debloat.txt` além das linhas de cabeçalho que nomeiam esta unidade.

![Launcher de referência na TCL 65Q7D Pro, dock de cinco blocos, papel de parede em rotação (nome da saudação e nome do Wi-Fi desfocados)](../../../../examples/tcl-q7c-google-tv/65q7d-pro-home.png)

### Identifique o firmware

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `65Q7D Pro` (Q7D Pro SQD-Mini LED, 2026), informado pelo dono; não exposto por `ro.product.model` |
| `ro.product.manufacturer` / `ro.product.brand` | `TCL` / `TCL` |
| `ro.product.model` | `Smart TV Pro` |
| `ro.product.name` / `ro.product.device` | `G08_4K_GB` / `G08` |
| Android / SDK | `14` / `34`, Google TV |
| `ro.build.display.id` | `tcl9618-user 14 UTT2.250416.001 AU02 release-keys` |
| `ro.build.fingerprint` | `TCL/G08_4K_GB/G08:14/UTT2.250416.001/AU02:user/release-keys` |
| `ro.software.version_id` | `V8-T653T01-LF1V641` |
| Patch de segurança | `2025-12-05` |
| `ro.hardware` / `ro.board.platform` | `mt5896` / `merak` |
| `ro.adb.secure` | `1` |

`G08_4K_GB` + `AU02` é o par em que as listas Q7C, 85RM7L e 55C745 foram aplicadas. O launcher original é
`com.google.android.apps.tv.launcherx` e o player de TV ao vivo é `com.tcl.tv`
(`com.tcl.player.TVActivity`), como na Q7C.

### Conexão: só Depuração sem fio, e a porta dela muda

As notas da Q7C acima dizem que a Depuração USB abre a porta 5555 sozinha. **Não nesta unidade.** Com a Depuração
USB ligada, a 5555 continuou respondendo `Connection refused` (a TV estava acessível no mesmo IP). O que funcionou
foi Developer options > Wireless debugging, com o `adb` das platform-tools do Google:

```sh
adb mdns services                       # lists _adb-tls-pairing._tcp while the pairing dialog is open
adb pair <tv ip>:<pairing port> <six-digit code>
adb connect <tv ip>:<connect port>
adb -s <tv ip>:<connect port> tcpip 5555   # now tools/tv.py and the scripts work on 5555
```

- Na primeira vez, `adb mdns services` listava tanto `_adb-tls-pairing._tcp` quanto `_adb-tls-connect._tcp`. Depois
  de um reinício, só o serviço de pareamento era anunciado, e a porta de conexão precisava ser lida na tela de
  Wireless debugging da TV.
- Depois do reinício, essa tela dizia "IP address and port: unavailable" enquanto o pareamento ainda funcionava.
  Desligar e religar a Depuração sem fio trouxe o endereço de volta.
- `adb tcpip 5555` reinicia o adbd, então a porta de conexão mostrada na TV muda depois. Tanto a porta nova quanto a
  5555 funcionaram.
- Esquecer e entrar de novo na rede Wi-Fi (necessário para o setupwraith, próxima seção) desligou a Depuração sem
  fio, e um reinício fechou a 5555. A cada vez foi preciso um novo código de pareamento. Planeje três ou quatro
  pareamentos em uma sessão.
- No Windows, clone o repositório em um caminho curto. Em uma pasta muito aninhada, o `git clone` deixou arquivos
  sem checkout e o `pip install -r tools/requirements.txt` falhou em um caminho de arquivo do `cryptography` com
  mais de 260 caracteres.

### O setupwraith era o dono da rede Wi-Fi em uso

`tools/tv.py "dumpsys wifi" | grep -o 'cname=[^ ]*'` mostrou a rede salva à qual a TV estava conectada com
`cname=com.google.android.tungsten.setupwraith` (uma segunda rede salva, mais antiga, pertencia a
`android.uid.system:1000`). O dono esqueceu a rede em Settings e entrou nela de novo. Depois disso, o criador dela
era `com.android.tv.settings`, e não `android.uid.system` como na
[QM751G](../../devices/tcl-75qm751g-qm7.md). O setupwraith então não era dono de nenhuma rede, e o
`tools/disable.sh` o desativou sem `FORCE_SETUPWRAITH`. O Wi-Fi continuou ativo, e a TV manteve o mesmo IP.

Ordem usada, como no README da Q7C: setupwraith primeiro, enquanto o launcherx ainda detinha a tela Início, depois
`STOCK_LAUNCHER=com.google.android.apps.tv.launcherx INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1
launcher/build-and-install.sh`, que iniciou o novo launcher, desativou o launcherx e informou
`Home now resolves to com.gathin.tvhome/.MainActivity`. O `mFocusedApp` confirmou.

### A lista como aplicada

29 pacotes em cinco lotes, com uma captura de tela após cada um. Home, TV ao vivo (`topResumedActivity` =
`com.tcl.tv/com.tcl.player.TVActivity`) e YouTube foram verificados entre os lotes. O launcherx foi desativado pelo
`build-and-install.sh`, não pela lista.

```text
# TCL promo, push messages, content rows and store demo
com.tcl.messagebox
com.tcl.esticker
com.tcl.exhibit
com.tcl.tv.tclhome_passive
com.tcl.waterfall.overseas
com.tcl.channelplus
com.tcl.usercenter
com.tcl.guard

# Telemetry, diagnostics and Android 14 ad / privacy services
com.tcl.logkit
com.google.android.feedback
com.android.tv.feedbackconsent
com.android.adservices.api
com.android.ondevicepersonalization.services
com.android.federatedcompute.services

# Extras nobody asked for
com.tcl.ocean.instructions
com.tcl.repairguide
com.android.printspooler
com.google.android.syncadapters.calendar
com.google.android.onetimeinitializer
com.google.android.play.games

# Off by the owner's choice
com.google.android.katniss              # Assistant; the mic button then opens the Play Store search
com.google.android.apps.mediashell      # Chromecast receiver
com.tcl.miracast
com.tcl.magiconnectfree
com.tcl.smartalexa
com.google.android.youtube.tvmusic      # was already disabled before the session
com.tcl.ui_mediaCenter
com.tcl.hearaid
com.tcl.t_solo

# Second Home claimant, after re-joining the Wi-Fi network in Settings
com.google.android.tungsten.setupwraith
```

Comparado com a lista da Q7C:

| Entrada da Q7C | Aqui |
|---|---|
| `com.tcl.airplay2`, `com.mediatek.AirplayAPK`, `com.mediatek.airplaydaemon` | Mantidos: o dono usa AirPlay |
| `com.tcl.UpdatePeripheral` | Mantido: há um soundbar e um subwoofer TCL conectados, e isto atualiza o firmware deles |
| `com.netflix.ninja`, `com.amazon.amazonvideo.livingroom` | Já desativados pelo dono antes da sessão; deixados como estavam |
| `com.netflix.tokenmanager` | Deixado ativado (instalado) |
| `com.google.android.videos` | Não instalado nesta pré-instalação |
| (fora da lista da Q7C) `com.google.android.apps.mediashell` | Desligado por escolha. A Q7C mantém o Chromecast |

Tudo o que o cabeçalho da Q7C deixa intocado também foi deixado intocado aqui, incluindo `com.tcl.ttvs`,
`com.tcl.eva`, `com.tcl.tv`, `com.tcl.tvinput`, `com.tcl.suspension` e o atualizador de firmware.
`com.tcl.factory.view` está instalado e não foi aberto.

### Botões do controle, e a repetição de volume que custam

Os assistentes foram instalados com `INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1`, com os keycodes da Q7C
(`settings_key_keycodes` `[83]`, `app_keys` `190:com.google.android.youtube.tv`). O dono pressionou os botões reais:
**Home, Input, a engrenagem e o botão YouTube funcionaram todos.**

**Manter Volume + pressionado no controle da TCL movia o volume um passo por pressionamento**, com os dois
assistentes vinculados. Este é o sintoma de
[a nota G09 sobre repetição de teclas](../../devices/tcl-55p71b-g09-key-repeat.md), agora visto em um build G08
Google TV 14. Só o estado "os dois assistentes ligados" foi tentado. O dono manteve os assistentes, porque o controle
do próprio soundbar ainda sobe o volume continuamente. Com o launcher 3.8 e `volume_pauses_filter`, a troca
desaparece nesta unidade: veja [Dois meses depois](#dois-meses-depois).

### Config do launcher usada

Enviada com `tools/theme.sh` (`greeting_name` omitido aqui):

```json
{
  "columns": 5,
  "rows_below_dock": 0,
  "dock_apps": ["com.tcl.tv", "com.apple.atve.androidtv.appletv", "org.xbmc.kodi", "com.wbd.stream",
                "com.google.android.youtube.tv", "tunein.player", "com.windscribe.vpn"],
  "hidden_apps": ["com.tcl.dashboard", "com.tcl.partnercustomizer", "com.tcl.suspension", "com.tcl.gallery"],
  "live_tv_package": "com.tcl.tv",
  "app_labels": ["com.tcl.tv=Live TV", "com.wbd.stream=HBO Max"],
  "settings_key_keycodes": [83],
  "app_keys": ["190:com.google.android.youtube.tv"],
  "cinematic_home": false,
  "wallpaper": true,
  "wallpaper_rotation_minutes": 60
}
```

- Com sete apps na dock e `columns` 7, os blocos ficavam pequenos. `columns` 5 os deixou maiores. Os dois apps extras
  da dock então encabeçam a fileira da grade abaixo da dock, que `rows_below_dock` 0 mantém quase toda fora da tela
  até pressionar Baixo.
- `cinematic_home` foi tentado primeiro. Com um papel de parede, ele cobre quase toda a imagem com a cor do app em
  foco. Desligado, o papel de parede aparece e o brilho ambiente ainda o tinge com a cor do app em foco.
- A coleção `wallpapers/` eram seis JPEGs 1920×1080 desenhados localmente, de 55 a 250 KB cada. A
  coleção carregou e mostrou uma imagem. A troca de hora em hora não foi observada.

### Reinício e fechamento do ADB

Após um reinício, `pm list packages -d` retornou os mesmos 33 pacotes de antes: os 29 acima, o launcherx e
os três desativados antes da sessão. Nada voltou. A HOME ainda resolvia para `com.gathin.tvhome/.MainActivity`,
e `enabled_accessibility_services` ainda listava `InputKeyService` e `HomeKeyService`.

Para fechar: `tools/tv.py 'settings put global adb_wifi_enabled 0'` e depois `'settings put global adb_enabled 0'`.
A conexão caiu durante essas duas gravações, e `tools/adb-closed.py <tv ip>` então informou 5555 fechada. O dono
revogou as autorizações de depuração USB, removeu o computador pareado, desligou a Depuração sem fio e a Depuração
USB e reiniciou. Depois disso:

- `tools/adb-closed.py` informou `Connection refused`, e `adb mdns services` não listou nenhum serviço ADB.
- Uma varredura TCP completa da TV achou 6465, 6466, 6467, 6553, 7000 (AirPlay, mantido), 16794 e 45011 abertas.
  16794 e 45011 aceitam uma conexão TCP, mas `adb connect` nelas ficou `offline`, então não são ADB. As duas já
  estavam abertas enquanto a depuração estava ligada.

### Dois meses depois

Verificado em 2026-12-27, com o mesmo firmware (`UTT2.250416.001 AU02`) e o mesmo patch de segurança.

**O que voltou.** Dos 33 pacotes desativados em outubro, 29 continuavam desativados. Três tinham sido atualizados pelo
`com.tcl.ttvs` (`installerPackageName=com.tcl.ttvs` em `dumpsys package`) e estavam ativados de novo, como o
`com.tcl.channelplus` na unidade [mais abaixo](#uma-atualização-de-app-reativou-o-comtclchannelplus):

| Pacote | Atualizado em | Versão |
|---|---|---|
| `com.tcl.channelplus` | 2026-10-28 | `3.10.00_9178bda_260922` |
| `com.tcl.messagebox` | 2026-11-30 | `4.14.03` |
| `com.tcl.waterfall.overseas` | 2026-12-01 | `7.5.2.13.11232.cd1c54e` |

O quarto, `com.tcl.ui_mediaCenter`, o dono tinha reativado para reproduzir mídia, e ele continua ativado. Os três
foram desativados de novo com `pm disable-user --user 0`. O `com.tcl.ttvs` foi deixado como estava, então espere que
eles voltem depois de uma próxima atualização: compare `pm list packages -d` com a sua lista de vez em quando.

**Volume e botões juntos.** O launcher passou da 2.7 para a 3.8 (upstream `eb7624ec`, mais uma opção local de F1,
sem relação), instalado por cima do antigo, e o tema ganhou `"volume_pauses_filter": true`. Os dois assistentes
continuaram ligados. Ao pedir que tocasse em Volume + uma vez e depois o segurasse no controle da TCL, o dono relatou
que o volume sobe continuamente, e que os botões Input, YouTube e engrenagem continuam todos funcionando.

**Quick Panel.** A biblioteca de apps lista o `com.tcl.suspension` como "Quick Panel". É o pacote que o cabeçalho
mantém por causa do menu de entradas, então não o desative por causa do nome.

### Limites do teste

- Um aparelho, um firmware. Outubro teve uma sessão e um reinício; dezembro, mais uma sessão, sem reinício.
- Entradas HDMI, o sintonizador, a busca de canais, o AirPlay, os botões Netflix/Prime/de app e o botão do microfone
  não foram testados depois da lista. A TV ao vivo e o YouTube foram abertos, não assistidos por muito tempo.
- Espera/despertar, um boot a frio da tomada e uma atualização de firmware não foram testados.
- A repetição de volume foi medida somente com os dois assistentes vinculados. Sem bissecção, e sem execução com
  `key_filter` false. Com
  `volume_pauses_filter`, um toque longo sem um toque curto antes não foi medido separadamente.

## Terceira unidade: 55Q6C (Vietnã, Wi-Fi)

A sessão de um dono em 2026-10-23, seguindo o [`PROMPT.md`](../../PROMPT.md) no macOS com o Claude Code.
`tools/tv.py --probe` informou `Smart TV Pro`, dispositivo `G08`, Android 14 (SDK 34),
`tcl9618-user 14 UTT2.250416.001 AU02 release-keys` e `ro.adb.secure = 1`: o mesmo par desta pasta.

### Conexão

- Só Depuração sem fio, como na 65Q7D. A privacidade de Rede Local do macOS bloqueou toda conexão do próprio shell
  do agente ("No route to host", até para o roteador). O pareamento (`adb pair`) e o primeiro `adb connect` foram
  feitos em um terminal comum; isso iniciou o servidor adb ali, depois do que o `adb` do agente alcançou a TV por
  ele. `adb tcpip 5555` e depois `adb forward tcp:15555 tcp:5555` com `TV_HOST=127.0.0.1 TV_PORT=15555` deram a
  `tools/` uma conexão, sem `tools/relay.py`. O forward caiu uma vez e precisou ser definido de novo.
- A porta 5555 continuou aberta nos dois reinícios desta sessão, até a depuração ser desligada.

### A lista como aplicada

24 pacotes em quatro lotes, com uma captura de tela após cada um: esta lista menos o que o dono quis manter (voz do
Google `katniss`, os três pacotes do AirPlay, `miracast`, Netflix e o gerenciador de tokens dela, `ui_mediaCenter`
para um pen drive, `t_solo`, `hearaid` e `UpdatePeripheral` para caixas de som TCL), mais
`com.google.android.youtube.tvmusic`. `com.tcl.magiconnectfree` já estava desativado quando a sessão começou. Após
dois reinícios, `pm list packages -d` ainda listava todos os 25, nenhum voltou.

### Home sem desativar o setupwraith

O Wi-Fi salvo pertencia ao setupwraith (`cname=com.google.android.tungsten.setupwraith`), e o dono usa o
Chromecast, cujas credenciais vêm do setupwraith (`docs/TROUBLESHOOTING.md`). A primeira execução de
`launcher/build-and-install.sh` reverteu como projetado: a tela Início resolvia para `setupwraith/.RecoveryActivity`.

Em vez de desativar o setupwraith, ele e o launcherx continuaram ativados e o launcher assumiu a tela Início por meio de
`stock_home_redirect`:

- `config.xml`: `stock_home_redirect` `com.google.android.apps.tv.launcherx`, `settings_key_keycodes` `[83]`,
  `app_keys` `190:com.google.android.youtube.tv` e `4062:com.netflix.ninja`, `live_tv_package` `com.tcl.tv`.
- `STOCK_LAUNCHER=none launcher/build-and-install.sh` o instala e deixa o launcherx em paz. A verificação da tela Início
  dele então informa o launcherx, o que é esperado aqui; o `HomeKeyService` foi ativado depois do mesmo jeito que o
  script faz.
- Home de dentro do YouTube caiu em `com.gathin.tvhome/.MainActivity` (`mFocusedApp`), e após um reinício a TV
  iniciou direto nele. O launcherx pisca por um instante antes do redirecionamento.
- O dono pressionou Home, Settings, YouTube, Netflix e Input no controle real: todos funcionaram. Manter o volume
  para cima continuou subindo com o `HomeKeyService` vinculado e `key_filter` true, então a perda de repetição do
  G09 não apareceu neste aparelho.

### TclAppBoot após um reinício

Após o primeiro reinício, o `HomeKeyService` estava ativado, mas não vinculado, `accessibility_enabled` marcava `0`,
e o logcat tinha
`[TclAppBoot]:forbid bind service ComponentInfo{com.gathin.tvhome/com.gathin.tvhome.HomeKeyService}`.
`appops get com.gathin.tvhome` mostrou `AUTO_START: ignore`: o `cmd appops set ... AUTO_START
allow` do script de instalação não tinha chegado ao disco. `appops set com.gathin.tvhome AUTO_START allow; appops write-settings`, seguido
de limpar e reescrever a lista de ativados, vinculou o assistente, e ele se vinculou sozinho após o reinício
seguinte. O complemento Sleep Timer precisou do mesmo op (`AUTO_START` aqui, não `APP_AUTO_START`).

### AirPlay e Cast nesta rede

O AirPlay (Settings > System > AirPlay and HomeKit Settings) estava ligado e escutando na porta 7000, mas um iPhone
não encontrou nem AirPlay nem Cast enquanto a TV e o celular estavam na rede de 5 GHz do roteador (um VNPT iGate
GW020-H, cujas páginas não oferecem configuração de isolamento nem de multicast). Com os dois na rede de 2.4 GHz
dele, a TV apareceu no Espelhamento de Tela. Isso é o roteador, não o debloat: nada relacionado a AirPlay foi
desativado.

### Limites do teste

- Um aparelho, uma sessão, dois reinícios. Nada aqui foi usado no dia a dia por vários dias.
- Entradas HDMI e o sintonizador não foram usados depois da lista; a TV ao vivo abriu.
- O DNS privado (`dns.adguard-dns.com`) validou e o FPT Play carregou; sem teste de reprodução longa.

## Quarta unidade: 65T8C (Wi-Fi)

A sessão de um dono em 2026-10-23, seguindo o [`PROMPT.md`](../../PROMPT.md) no Linux com o `adb` das
platform-tools do Google e o launcher 2.6. Mesmo build da Q7C (`G08_4K_GB`, `UTT2.250416.001 AU02`,
`ro.software.version_id` `V8-T653T01-LF1V643`, patch de segurança `2025-12-05`), então o `debloat.txt` daqui é a
lista a executar. Os pacotes foram desativados à mão, uma chamada `pm disable-user` cada, em sete lotes com uma
captura de tela após cada um; os primeiros 34 foram verificados após um reinício. Depois o dono usou a TV por alguns
dias sem nada quebrado nem reativado. Nada foi adicionado a `debloat.txt` além de uma linha de cabeçalho nomeando
esta unidade; as diferenças estão abaixo.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `65T8C`, informado pelo dono; não exposto por `ro.product.model` (`Smart TV Pro`) |
| `ro.hardware` / `ro.board.platform` | `mt5896` / `merak` |
| Apps no aparelho | Apps do Oriente Médio: OSN+, TOD, Shahid, Disney+ (`com.disneyplus.mea`), iQIYI |

### O que diferiu da lista da Q7C

- **Mantidos por escolha:** AirPlay, Chromecast (mediashell), Prime Video e a game bar. A lista da Q7C desativa
  AirPlay e Prime Video.
- **Também desativados, além da lista da Q7C:** `com.tcl.interactive`, `com.tcl.partnercustomizer`, `com.tcl.gallery`,
  Shahid, Disney+ MEA, iQIYI, YouTube Music e o teclado TCL `com.tcl.inputmethod.international`. O teclado TCL é o
  IME padrão neste aparelho: faça primeiro `ime enable` e
  `ime set com.google.android.inputmethod.latin/com.android.inputmethod.latin.LatinIME`, ou nada consegue digitar. Desativar `com.tcl.interactive` não quebrou o botão Input aqui, ao contrário do aviso da lista G08 do
  Android 12.
- **Mantido:** `com.tcl.ttvs`, que carrega as telas de atualização do sistema neste build.

### Notas sobre esta unidade

- **Só Depuração sem fio**, como a 65Q7D Pro: a porta 5555 ficava fechada com a Depuração USB ligada. Após um
  reinício, a Depuração sem fio mostrou o endereço IP e porta como "unavailable"; o pareamento ainda funcionava, mas
  toda conexão respondia `offline`. Ligar e desligar não ajudou; desconectar a TV da tomada ajudou, e ela voltou em
  uma porta nova.
- **O Wi-Fi salvo pertencia a `android.uid.system`**, não ao setupwraith, então o assistente pôde ser desativado sem
  perder o Wi-Fi. Com o launcherx desligado e o setupwraith ligado, `query-activities` listava o `RecoveryActivity`
  do setupwraith acima do novo launcher; `set-home-activity` mais a desativação de ambos fez do novo launcher o
  `mFocusedApp`.
- **Fechamento do ADB:** com a Depuração sem fio desligada, mas a Depuração USB ainda ligada, a porta 5555 estava
  aberta após um reinício e anunciava `_adb._tcp`. Desligar a Depuração USB e reiniciar a fechou
  (`tools/adb-closed.py`).
- **Verificado com o controle real:** Home, os botões de apps, Input, Settings e o volume mantido funcionaram todos
  com o novo launcher e nenhum assistente de teclas ativado.

## Unidade G08 AU02 adicional: atalhos nativos e repetição de volume mantido

Uma `Smart TV Pro`, dispositivo `G08`, produto `G08_4K_GB`, Android TV 14 (SDK 34), build
`tcl9618-user 14 UTT2.250416.001 AU02 release-keys`. O modelo de varejo não foi confirmado. O dono testou o
launcher 2.7 a partir do macOS em 2026-10-23; a [issue #1292](https://github.com/Gathin23/cleanyourtv/issues/1292)
registra o resultado.

Com `com.google.android.apps.tv.launcherx` desativado, os botões Netflix (`4062`), Prime Video (`4099`)
e YouTube (`190`) do controle real deixaram de abrir os apps deles. Os botões Disney+ e Globoplay ainda funcionavam.
Ativar o `HomeKeyService` com filtragem de teclas restaurou os atalhos que falhavam, mas manter o volume pressionado
passou a movê-lo um passo por pressionamento, como na
[nota G09 sobre repetição de teclas](../../devices/tcl-55p71b-g09-key-repeat.md).

### Alternativa que funciona: o Google TV trata os botões de apps

Manter o launcherx ativado e redirecionar as janelas de Home dele permitiu ao dono conservar esses atalhos e a
repetição do volume mantido ao mesmo tempo. As duas configurações deste modo foram:

```json
{
  "key_filter": false,
  "stock_home_redirect": "com.google.android.apps.tv.launcherx"
}
```

- Deixe `com.google.android.apps.tv.launcherx` ativado, ao contrário da instalação padrão acima. O receiver nativo
  do Google TV trata os botões de apps; `app_keys` em um assistente com filtragem de teclas não é o que os restaura
  aqui.
- Ative só `com.gathin.tvhome/.HomeKeyService`, com o `InputKeyService` desligado. O assistente de Home observa
  mudanças de janela sem filtrar teclas. O Android ainda resolve o Google TV como Início; o assistente abre o Clean
  Your TV.
- Permita `AUTO_START` para `com.gathin.tvhome` e persista com `appops write-settings`, como em
  [TclAppBoot após um reinício](#tclappboot-após-um-reinício).
- Nesta unidade o setupwraith continuou desativado depois que o dono esqueceu e entrou de novo no Wi-Fi em Settings.
  A rede salva passou a pertencer a `com.android.tv.settings`; isso difere da terceira unidade, que manteve o
  assistente.

### Verificação e limites

O dono pressionou Home, Netflix, Prime Video e YouTube no controle físico: Home voltou ao Clean Your TV,
os três apps abriram, e o volume mantido mudou continuamente.

Após um reinício, antes de injetar teclas de navegação, o app em foco era `com.gathin.tvhome/.MainActivity`.
`dumpsys accessibility` mostrava apenas o `HomeKeyService` vinculado, com `TYPE_WINDOW_STATE_CHANGED`, e nenhum
`KeyboardInterceptor`. O assistente também continuou vinculado após um envio posterior com `tools/theme.sh`.

Manter o Google TV ativado conserva o processo dele e pode mostrar brevemente a tela Início original durante a
inicialização antes do redirecionamento. Esta é uma alternativa de compatibilidade a desativar o launcherx. Depois o
dono escolheu a tela Início direta com o launcherx desativado, aceitando a perda dos atalhos.

Uma unidade, um firmware e uma sessão de configuração, incluindo um reinício verificado da configuração de
redirecionamento. Isso não estabelece estabilidade de longo prazo nem valida a lista de debloat completa da pasta.
Nenhum pacote foi adicionado a `debloat.txt` por causa deste relato.
## Quinta unidade: G08 EU/UK, OTA a partir do Android 12
TCL Smart TV Pro, produto `G08_4K_GB`, firmware `UTT2.250416.001 AU02`, unidade EU/UK em Ethernet com um launcher
personalizado (launcherx e setupwraith desligados). Este aparelho é a origem dos grupos marcados como "fifth unit"
em `debloat.txt`; ele recebeu OTA do Android 12 (a lista Android 12 deste mesmo aparelho, PR #657) para o Android 14
em 21 de outubro de 2026, e as entradas de debloat do Android 12 dele foram auditadas em relação à OTA.
- **Sobrevivência à OTA:** nenhum pacote desativado voltou com a atualização. A OTA instalou de novo o
  `com.tcl.channelplus` (na lista) — rode `tools/disable.sh` de novo após toda atualização; ele vai pegar os pacotes
  novos da lista.
- `com.iplayer.android.webview`, do firmware Android 12, sumiu deste build.
- **Tecla Source / QuickPanel:** a tecla Source do controle é o keycode 178 (`KEYCODE_TV_INPUT`). Sem o launcherx,
  o `com.tcl.suspension` desenha o próprio QuickPanel de fontes (`input keyevent 178` → `QuickPanelDialog` no logcat,
  confirmado com o controle real). O conjunto NÃO DESATIVE para isso: `com.tcl.autopair`, `com.tcl.suspension`,
  `com.tcl.interactive`, `com.tcl.ttvs` — desativá-los mostra a conhecida tempestade de NPE de ~10 Hz no logcat.
- **`com.tcl.ttvs` não é só analytics:** em uma unidade G08 AU04 relacionada, `dumpsys package com.tcl.ttvs` lista
  componentes de atualização de firmware (`versionUpdateApp` `SystemUpdateActivity`, `NetworkUpdateActivity`,
  `SystemUpdateReceiver`, pacote `10.60.15_422bf21_260617_overseaTV`) — verifique o pacote antes de tratá-lo
  como telemetria. (Relato da unidade do PR #1085; deixado ativado lá.)
- **Mantidos ativados:** o teclado TCL `com.tcl.inputmethod.international` e o `com.tcl.browser` — o navegador é o
  que a tecla Web do controle abre neste firmware. Verificado no aparelho: boot, reprodução de TV ao vivo/HDMI, o
  painel da tecla Source, apps de streaming pré-instalados e a pilha do Google.
- **Nunca liste** `com.google.android.modulemetadata` nem os overlays `com.google.android.overlay.modules.*`
  (permissioncontroller, modulemetadata-forframework): o `tools/disable.sh` recusa uma lista que os nomeie
  (classe de brick, #884). A lista Android 12 EU os nomeava antes de existir a barreira da ferramenta; aqui eles
  estão excluídos.

## Sexta unidade: 55C69K (Europa, Wi-Fi)

A sessão de um dono em 2026-10-26, seguindo o [`PROMPT.md`](../../PROMPT.md) no Windows 11 com o Claude Code e as
ferramentas PowerShell do repositório (`tools/disable.ps1`, `launcher/build-and-install.ps1`; sem o `adb` das
platform-tools). Mesmo par desta pasta, então o `debloat.txt` daqui é a lista a executar; esta seção registra as
diferenças.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `55C69K`, informado pelo dono; não exposto por `ro.product.model` (`Smart TV Pro`) |
| `ro.product.name` / `ro.product.device` | `G08_4K_GB` / `G08` |
| Android / SDK | `14` / `34`, Google TV |
| `ro.build.fingerprint` | `TCL/G08_4K_GB/G08:14/UTT2.250416.001/AU02:user/release-keys` |
| `ro.software.version_id` | `V8-T653T01-LF1V643` |
| Patch de segurança | `2025-12-05` |
| `ro.hardware` / `ro.board.platform` | `mt5896` / `merak` |
| `ro.boot.client_type` | `TCL-EU-MT9653-S1` |
| `ro.adb.secure` | `1` |

### Conexão e fechamento

- **A porta 5555 abriu direto** com a Depuração USB e a Depuração de rede ligadas, ao contrário da 65Q7D Pro e da
  65T8C, que só têm Depuração sem fio. Voltou sozinha após os dois reinícios feitos com a depuração ligada.
- **O fechamento funcionou pelas chaves:** Depuração de rede e Depuração USB desligadas, autorizações revogadas,
  reinício; `tools/adb-closed.py` então respondeu `Connection refused`. O problema de `adb_enabled` das notas da Q7C
  não apareceu.
- **Windows, antivírus com inspeção de HTTPS (Avast):** o `sdkmanager` e o Gradle falharam com `PKIX path building
  failed`, porque o verificador reassina o TLS com uma raiz em que o Windows confia e o Java não. Passar
  `-Djavax.net.ssl.trustStoreType=Windows-ROOT` em `SDKMANAGER_OPTS` e `GRADLE_OPTS` resolveu os dois. A mesma opção
  em `JAVA_TOOL_OPTIONS` faz o `launcher/build-and-install.ps1` parar: o Java imprime um aviso no stderr, que o
  `$ErrorActionPreference = 'Stop'` do script trata como falha.
- **O Windows PowerShell 5.1** remove as aspas duplas internas de um argumento `tools/tv.py "... grep -E '...'"`;
  passar os comandos por pipe para `tools/tv.py --batch` os mantém intactos.

### setupwraith e o Wi-Fi salvo

A rede em uso pertencia a `android.uid.system`. Uma rede salva mais antiga, fora de alcance e sem uso, pertencia
a `com.google.android.tungsten.setupwraith`. Com a concordância do dono, ela foi removida com
`tools/tv.py 'cmd wifi forget-network <id>'` (ids de `cmd wifi list-networks`), como fez a terceira unidade G08 dos
EUA; `tools/disable.ps1` então desativou o assistente sem `FORCE_SETUPWRAITH`, e o Wi-Fi e o ADB continuaram
ativos.

### A lista como aplicada

41 pacotes em cinco lotes com `tools/disable.ps1` e uma captura de tela após cada um, depois o setupwraith e então o
launcherx por meio de `launcher/build-and-install.ps1`: 43 ao todo.
Após três reinícios, `pm list packages -d` ainda listava todos os 43; o firmware não reativou nada. Comparado com a
lista desta pasta:

| Entrada ou grupo da Q7C | Aqui |
|---|---|
| `com.tcl.tv.tclhome_passive`, `com.google.android.onetimeinitializer`, `com.tcl.UpdatePeripheral` | Mantidos (não tentado) |
| `com.google.android.katniss` | Mantido: o dono usa o Google Assistant |
| (mantido na Q7C) `com.tcl.dashboard` | Desativado; nenhum problema notado em um dia com o novo launcher como Início |
| (mantidos na Q7C) `com.google.android.apps.mediashell`, `com.tcl.gamebar` | Desativados por escolha |
| ("not touched" na Q7C) `com.tcl.eva`, `com.tcl.gallery` | Desativados; `eva` como a camada de voz da TCL (as listas G08 EU e AU também o desativam; a pesquisa por voz não foi testada depois), `gallery` por escolha (nada no USB) |
| (grupos da quinta unidade) `com.tcl.android.webview`, `com.mediatek.support.webview`, `com.mediatek.network`, `com.mediatek.backgrounddetection` | Desativados aqui também; antes, `dumpsys webviewupdate` nomeava `com.google.android.webview` como o provedor ativo |
| (fora da lista) `com.google.android.youtube.tvmusic` | Desativado por escolha |

Deixados em paz, como na Q7C: `com.tcl.tv`, `com.tcl.tvinput`, `com.tcl.suspension`, `com.tcl.interactive`,
`com.tcl.ttvs`, `com.tcl.autopair`, o teclado TCL, `com.tvos`, `com.tpa.kb` e o atualizador de firmware.
`com.tcl.factory.view` não foi aberto.

### Botões do controle sem assistente de teclas

Nenhum assistente de teclas foi instalado. No controle real, Home, Input (o painel de fontes da TCL) e YouTube
funcionaram com o launcherx desligado; a engrenagem não fez nada. O keycode 83 da engrenagem chega à janela em foco
aqui (`logcat`:
`InputDispatcher: TIDD: publishKeyEvent(... com.gathin.tvhome/...MainActivity ..., keyCode=83)`), então
`settings_key_keycodes` `[83]` em `config.xml` responde a ela enquanto a tela Início está na frente **sem o
`HomeKeyService`**, e o dono confirmou que abre Settings. Dentro de um app, o botão ainda vai para esse app. Sem
nenhum assistente vinculado, um Volume + mantido move um passo e depois repete devagar (`repeatCount=1` após cerca
de 400 ms no `logcat`): esse é o próprio tratamento de volume deste firmware, não a contrapartida do assistente
descrita na nota G09.

### Outras verificações

- Ao ligar, cai no novo launcher (`wm_set_resumed_activity`: `FallbackHome`, depois `com.gathin.tvhome`); o
  firmware não abre a TV ao vivo sozinho, então não é preciso nem `power_on_home` nem `boot_to_live_tv`.
- O menu Inputs listou HDMI 1 a 4 e TV ao vivo; a HDMI 1 abriu `com.tcl.tv/com.tcl.player.TVActivity`.
- O DNS privado (`dns.adguard-dns.com`) validou, e o YouTube carregou o feed através dele.

### Limites do teste

- Um aparelho, um dia, três reinícios. Nada aqui foi usado no dia a dia por vários dias, então o `debloat.txt` só
  ganha uma linha de cabeçalho nomeando esta unidade.
- Nada estava conectado às entradas HDMI; o sintonizador, a busca de canais e a reprodução da TV ao vivo não foram
  testados.
- Transmissão e espelhamento foram desligados por escolha, então não foram testados depois da lista.

## Sétima unidade: 65Q7C (Wi-Fi)

Aplicada em 2026-10-24. Mesmo build da Q7C acima: `ro.product.model` `Smart TV Pro`, Android 14 (SDK 34), `tcl9618-user 14 UTT2.250416.001 AU02 release-keys`. 21 pacotes foram desativados à mão com `adb shell pm disable-user --user 0`

O launcher Clean Your TV não foi instalado, então o launcherx e o setupwraith estão intocados

### Notas sobre esta unidade

- **`com.tpa.kb` não é um teclado**. É um app de sistema pré-instalado (`/product/app/Tpakb`) e está ausente de `ime list -a`. O propósito exato não está confirmado - não o confunda com os métodos de entrada reais listados abaixo

```sh
λ adb -s $S shell ime list -a -s
com.google.android.inputmethod.latin/com.android.inputmethod.latin.LatinIME
com.google.android.tts/com.google.android.apps.speech.tts.googletts.settings.asr.voiceime.VoiceInputMethodService
com.google.android.tv.remote.service/.ImeBridgeService
com.tcl.inputmethod.international/.T_IME
com.tcl.ttvs/.tcast.core.stringinput.SoftKeyboard
```

> O método de entrada principal e padrão é o `T-IME`; o Gboard não podia ser selecionado/aparecia acinzentado nas configurações de teclado

- **ZDF**: o app ZDF Mediathek está desativado e o ZDF HD ao vivo ainda funciona após um reinício
- **ARTE:** o app abre, mas precisa de uma conta para reproduzir - está desativado
- **Chromecast**: `com.google.android.apps.mediashell` está desativado e a transmissão de um celular Android usando o YouTube padrão ainda funciona
- **Conexão**: Depuração sem fio com `adb pair` e `adb connect`. O `tools/tv.py` falhou com um erro `STLS` do `adb_shell`. `adb tcpip 5555` não foi tentado; em vez disso, a CLI `adb` foi usada direto

### Limites do teste

- aplicado em 2026-10-24, vários reinícios e uso posterior
- entradas hdmi, airplay e o sintonizador não foram testados
- os seguintes apps pré-instalados e botões do controle continuaram a funcionar sem problemas depois de aplicar a lista:
  - reconhecimento de voz
  - painel rápido
  - t-solo
  - netflix
  - prime video (só abriu, sem conta)
  - youtube
  - integração de mídia local (galeria, vídeos)
  - tcl channel
  - disney plus (só abriu, sem conta)

> os apps prime video e disney plus abriram bem, não afirmo que a reprodução funcione

## Oitava unidade: 65Q7CX1 (Itália, Wi-Fi)

Mesmo build: `G08_4K_GB`, Android 14, `UTT2.250416.001 AU02`. Configurada em 28-29 de outubro de 2026. O launcher
primeiro rodou com `stock_home_redirect`; depois o launcherx e o setupwraith foram desativados para que o Google TV
não piscasse mais ao ligar.

- **O Chromecast funciona com o setupwraith e o launcherx desativados**, inclusive após um reinício: o logcat tem
  `Cast.Auth.OK=1` e 6/6 `CastV2.Authenticate.Challenge.In`/`Response.Out`, sem `No private key`. O receptor de Cast
  assina com `jni_client_auth_creds_mediadrm`, então neste build a chave dele não vem do setupwraith (ao contrário
  do hardware Chromecast da própria Google). A rede Wi-Fi pertencia ao setupwraith: ela foi esquecida e conectada de
  novo primeiro.
- **Home mantida** abria o painel de notificações do Google TV, que é do launcherx
  (`.dashboard.DashboardHandler` responde a `TOGGLE_NOTIFICATION_HANDLER_PANEL`). Com o launcherx desativado nada o
  abre, e Settings não tem tela de notificações. `app_keys` `3:home` e `hold:3:com.gathin.tvhome/.QuickSettingsActivity`
  colocam o painel rápido do launcher ali.
- **TCL Channel** (4020) → `4020:com.tcl.tv` abre a TV ao vivo. Settings (engrenagem) precisa de
  `settings_key_keycodes` `[83]`.
- **Não investigado:** não há tela de recentes (`KEYCODE_APP_SWITCH` não faz nada), e o microfone responde "Google
  Assistant is having trouble processing your request", já com o launcherx ativado.

## Nona unidade: 98Q6C (Polônia, Ethernet, AU04)

A sessão de um dono em 2026-10-24, seguindo o [`PROMPT.md`](../../PROMPT.md) no Linux com as ferramentas e o launcher
do repositório. A primeira unidade desta pasta configurada no build **AU04**, um passo mais novo que o AU02 acima.
Nada foi adicionado a `debloat.txt` além de linhas de cabeçalho nomeando esta unidade; as diferenças estão abaixo.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `98Q6C`, informado pelo dono; não exposto por `ro.product.model` (`Smart TV Pro`) |
| `ro.product.name` / `ro.product.device` | `G08_4K_GB` / `G08` |
| Android / SDK | `14` / `34`, Google TV |
| `ro.build.display.id` | `tcl9618-user 14 UTT2.250416.001 AU04 release-keys` |
| `ro.software.version_id` | `V8-T653T01-LF1V655` |
| Patch de segurança | `2026-06-05` |
| `ro.adb.secure` | `1` |
| RAM | cerca de 2.4 GB; interface com substituição 1920×1080 no painel 3840×2160, como na Q7C |

### Conexão

Na Ethernet integrada, com a Depuração USB ligada, a porta 5555 respondeu `Connection refused` no começo e abriu
alguns minutos depois sem que nada mais mudasse na TV. A Depuração sem fio não foi necessária (ela é só Wi-Fi).
`dumpsys wifi` não listou nenhuma rede salva, então não havia dono de Wi-Fi em jogo.

### A lista como aplicada

31 pacotes desta lista em quatro lotes com `tools/disable.sh`, uma captura de tela após cada um, mais dois:

| Mudança em relação a esta lista | Por quê |
|---|---|
| `com.netflix.ninja`, `com.netflix.tokenmanager`, `com.amazon.amazonvideo.livingroom` mantidos | O dono os usa |
| `com.google.android.apps.tv.launcherx`, `com.google.android.tungsten.setupwraith` mantidos | O Chromecast é usado, e as credenciais dele vêm do setupwraith (`docs/TROUBLESHOOTING.md`) |
| `com.google.android.onetimeinitializer` | Não instalado nesta pré-instalação |
| `com.tcl.browser` também desativado | Portal de web e vídeo da TCL (`portal.home.activity.HomePageActivity`), sem uso |
| `com.google.android.youtube.tvmusic` também desativado | Sem uso |

`com.tcl.smartlink.core` (versão `2.0.4f88555`) está instalado aqui e foi deixado em paz: os componentes são um
`com.tcl.custominstall.CustomInstallService` e um `BootCompletedReceiver`, que se leem como um instalador em tempo
de boot para apps parceiros da TCL. Outras listas o tratam assim: a `tcl-qm6k-google-tv`, nesta mesma placa G08,
desativa-o com a nota "bundles a silent app installer", e `tcl-g09-google-tv`, `tcl-55s470g`,
`tcl-65c8l-google-tv`, `tcl-65qm8l-google-tv` e `tcl-g10-google-tv` também o desativam. Aqui ele ficou ligado, então
adicione a linha a esta lista se quiser que ele saia. A TV ao vivo (`com.tcl.tv/com.tcl.player.TVActivity`) foi
verificada após os lotes. Após dois reinícios, `pm list packages -d` ainda listava todos os 33, e nenhum voltou.

### Home com launcherx e setupwraith ativados

Como na 55Q6C: `stock_home_redirect` `com.google.android.apps.tv.launcherx` e depois
`STOCK_LAUNCHER=none launcher/build-and-install.sh`. A verificação da tela Início dele informa o launcherx e para antes dos
assistentes, o que é esperado aqui, então o `HomeKeyService` foi ativado depois do jeito que o `enable_service` do
script faz (`AUTO_START` permitido primeiro). Home de dentro do YouTube e a primeira tela após um reinício foram
`com.gathin.tvhome/.MainActivity` (`mFocusedApp`). Ao contrário da 55Q6C, o `HomeKeyService` estava vinculado após o
primeiro reinício com `AUTO_START: allow` já no disco, e nenhuma recusa do `TclAppBoot` foi registrada.

### Botões do controle e a rampa de volume

Com o `HomeKeyService` vinculado e `key_filter` ligado, o dono pressionou os botões reais: Home, Input, a
engrenagem, YouTube, Netflix e Prime Video funcionaram todos, mas **manter Volume + movia um passo por
pressionamento**, a contrapartida G09 (`docs/devices/tcl-55p71b-g09-key-repeat.md`). A 55Q6C no AU02 manteve a rampa
no mesmo estado, então isso difere por unidade ou por build.

Como o launcherx continua ativado aqui, ele mesmo responde aos botões de apps e à engrenagem; o Prime Video
funcionou sem nenhuma entrada em `app_keys`. `"key_filter": false` (enviado com `tools/theme.sh`) trouxe de volta a
rampa de volume, e o dono pressionou todos os botões de novo de dentro de um app: todos ainda funcionaram, e Início
continuou indo para o novo launcher. Em um aparelho que mantém o launcherx, `key_filter` false não custa nada.

### Proteção de tela

O modo ambiente (`com.google.android.apps.tv.dreamx`, `.service.Backdrop`, com o Google Fotos) ainda inicia quando a
TV fica ociosa: com `screen_off_timeout` em 60000, ele aparece sobre o novo launcher após um minuto. A tela inicial
do Google TV o iniciava com Voltar na tela inicial; o novo launcher não consegue.
`com.android.systemui/.Somnambulator` inicia e termina na hora sem um dream aqui (`mCurrentDream=null`), e
`cmd dreams start-dreaming` responde `Must be root`.

O 60000 se manteve após um reinício e após um boot a frio da tomada, ambos verificados com `mWakefulness=Dreaming`
cerca de três minutos depois. Na primeira semana, ele foi encontrado de volta em `600000` uma vez, no mesmo
firmware (AU04, sem atualização do sistema). Não confirmado: o próprio `com.google.android.apps.tv.dreamx` se
atualizou em 2026-10-27, nessa janela, e pode ter recolocado o padrão dele. Escolher um tempo nas configurações de
proteção de tela ou de energia grava o mesmo valor, e esses menus não oferecem nada abaixo de alguns minutos.
Defina de novo com `tools/tv.py 'settings put system screen_off_timeout 60000'`.

### Uma atualização de app reativou o `com.tcl.channelplus`

Oito dias depois, `com.tcl.channelplus` estava ativado de novo. `dumpsys package` mostrou uma atualização em
2026-10-28 (`versionName=3.10.00_9178bda_260922` sobre a de `/product/app/TCL_Live`) com
`installerPackageName=com.tcl.ttvs`, e o estado do usuário de volta a `enabled=0` (o padrão). `com.tcl.ttvs` continua
ativado nesta lista, então as atualizações de apps da TCL ainda chegam; verifique `pm list packages -d` após alguns
dias e desative de novo o que tiver voltado. Nada mais da lista voltou.

### Fechamento do ADB

`tools/tv.py 'settings put global adb_enabled 0'` fechou a 5555 na hora. O dono então revogou as autorizações
e reiniciou a TV, e `tools/adb-closed.py` informou `Connection refused` sem nenhum serviço ADB anunciado por mDNS.

### Outras verificações

O SmartTube (`org.smarttube.stable`, o build `armeabi-v7a`: este userland é só de 32 bits) foi instalado por
sideload com `tools/b64push.py` e funciona; `tools/tv.py --push` travava no APK aqui.

### Limites do teste

- Um aparelho, usado no dia a dia por oito dias (24 de outubro a 1º de novembro de 2026), quatro reinícios e um boot
  a frio da tomada. O único pacote que voltou foi o `com.tcl.channelplus`, pela atualização acima; ele foi
  desativado de novo.
- Verificado pelo dono: Chromecast a partir de um celular, um PS5 em HDMI pelo menu Inputs, espera e despertar e
  todos os botões do controle acima. A TV ao vivo abriu; sem reprodução longa.
## Décima unidade: 55T8C (Wi-Fi)
A sessão de um dono em 2026-10-26 no Windows, seguindo o [`PROMPT.md`](../../PROMPT.md) com `tools/tv.py` e as
versões PowerShell, depois uma semana de uso até 2026-11-01. Mesmo build da Q7C, então a lista daqui é a que se
executa, com as diferenças abaixo. Os pacotes foram desativados à mão, uma chamada `pm disable-user --user 0` cada,
em seis lotes com uma captura de tela após cada um. Nada foi adicionado à lista além de uma linha de cabeçalho
nomeando esta unidade.
| Modelo de varejo | `55T8C`, informado pelo dono; não exposto por `ro.product.model` (`Smart TV Pro`) |
| `ro.product.device` / `ro.product.name` | `G08` / `G08_4K_GB` |
| `ro.hardware` / `ro.board.platform` | `mt5896` / `merak` |
| Firmware | `tcl9618-user 14 UTT2.250416.001 AU02 release-keys`, `ro.software.version_id` `V8-T653T01-LF1V643`, patch de segurança `2025-12-05` |
| RAM / tela | Cerca de 2.4 GB; painel 3840x2160 com interface 1920x1080 em densidade 320 |
### O que diferiu da lista da Q7C
- **Mantidos por escolha:** Netflix (`com.netflix.ninja`, `com.netflix.tokenmanager`) e Prime Video
  (`com.amazon.amazonvideo.livingroom`). Comente essas três linhas para igualar este aparelho.
- **Também desativados, além da lista da Q7C:** Chromecast (`com.google.android.apps.mediashell`) e YouTube Music
  (`com.google.android.youtube.tvmusic`), por escolha do dono. Os dois estão nos grupos comentados mais abaixo.
- **Mantidos, como na lista da Q7C:** `com.tcl.tv`, `com.tcl.tvinput`, `com.tcl.suspension` (o painel Inputs),
  `com.tcl.autopair`, `com.google.android.tv.remote.service` e o teclado TCL.
### setupwraith e o Wi-Fi salvo
A rede pela qual a TV estava conectada pertencia a `android.uid.system`, mas uma segunda rede salva (a banda de
5 GHz) pertencia ao setupwraith. O dono concordou em perder esse perfil salvo, e o setupwraith foi desativado assim
que o novo launcher virou Home. Verifique `dumpsys wifi | grep -o 'cname=[^ ]*'` para todas as redes salvas, não só
a que está em uso.
### Launcher e verificações
- Launcher com uma fileira de dock de quatro colunas (Stremio, um cliente de YouTube de terceiros, Netflix, Prime
  Video), `live_tv_package` `com.tcl.tv`, e `com.tcl.dashboard`, `com.tcl.partnercustomizer`, `com.tcl.suspension` e
  `com.tcl.gallery` ocultos dos blocos. O tema `scenes` foi enviado depois com `tools/theme.ps1`.
- A pílula de Entradas lista HDMI 1 a 4 e TV ao vivo.
- **Reinício:** o `FallbackHome` apareceu por cerca de nove segundos, depois `com.gathin.tvhome/.MainActivity`
  assumiu a Home. Todos os pacotes desativados continuaram desativados; o SO não reativou nenhum.
- Um aparelho, uma semana de uso. Transmissão, AirPlay, Miracast e voz foram desligados por escolha, então não foram
  testados depois da lista.

## Décima primeira unidade: 85QM8B (Itália, Wi-Fi)

A sessão de um dono a partir de 2026-10-29 no mesmo build (AU02), então a lista acima é a que foi executada, com as
diferenças abaixo. Os pacotes foram desativados à mão, uma chamada `pm disable-user --user 0` cada, em sete lotes
com uma captura de tela após cada um: 45 deles mais o launcherx, que o `build-and-install.sh` fez depois. Um reinício
não trouxe nenhum de volta. O aparelho não tem antena e é usado quase só na HDMI 1, com uma Apple TV.

| Modelo de varejo | `85QM8B`, informado pelo dono; o firmware chama o modelo de "Smart TV Pro" |
| `ro.product.device` / `ro.product.name` | `G08` / `G08_4K_GB` |
| SoC | MediaTek `tcl9618` |
| Firmware | `UTT2.250416.001 AU02`, `ro.software.version_id` `V8-T653T01-LF1V643`, patch de segurança `2025-12-05` |
| Conexão | Wi-Fi; só a Depuração USB abriu a 5555, Depuração sem fio não necessária |

### O que diferiu desta lista

- **35 dos 46 são linhas daqui**, entre elas o launcherx e o setupwraith.
- **Três estão comentados aqui** e aquele dono os desligou: `com.tcl.browser`, Chromecast
  (`com.google.android.apps.mediashell`) e YouTube Music (`com.google.android.youtube.tvmusic`). Descomente-os para
  igualar aquele aparelho; verifique primeiro a tecla Web, já que o navegador é o alvo dela neste firmware.
- **Oito eram apps instalados naquele aparelho**, desligados por escolha: Apple TV, CBS, Discovery+, Disney+,
  Infinity TV, RaiNet, TIMvision e Rakuten TV. São o bloco comentado no fim de `debloat.txt`.
- **Duas linhas ativas não estavam na lista de desativados daquele aparelho:** Prime Video (citado entre os apps
  mantidos) e o Assistant, `com.google.android.katniss`, que o relato não menciona. Comente essas duas linhas para
  igualar.
- **Mantidos, como aqui:** Plex, YouTube, a Play Store, `com.tcl.tv`, `com.tcl.tvinput` e o teclado TCL.

### Um bloco na dock que abre a HDMI 1

O primeiro bloco da dock é `com.tcl.tv` com `launch_actions` `com.tcl.tv=input:com.tcl.tvinput/.TvPassThroughService/HW15`
e `app_labels` "Apple TV" sobre o banner do app Apple TV, então um toque em OK vai direto para a HDMI 1; o dono
confirmou que abre a HDMI 1. O id da entrada vem de `dumpsys tv_input` e difere por aparelho, então leia-o lá em vez
de copiar este. Cinco colunas, e a tecla de engrenagem precisou da ajuda do launcher:

### A tecla de engrenagem sobre o HDMI

O keycode 83 ainda chegava à `TVActivity` do `com.tcl.tv`, que o ignora, então depois que o launcherx foi desligado
o botão não fazia nada com o HDMI na frente. `HOME_KEY_SERVICE=1` com `settings_key_panel` resolveu. Manter Volume+
ainda repete normalmente neste aparelho: o custo de um passo da 65Q7D Pro não apareceu aqui, e `key_filter` não foi
necessário.

### Capturas de tela do HDMI saem pretas

O relato acrescenta o que as notas desta lista só dizem sobre capturas vazias: o `screenrecord` e as capturas da
entrada HDMI voltam pretos, então um capturador de ambilight na TV (Hyperion) não consegue ver o que a TV está
mostrando no HDMI.

### Limites do teste

- Um aparelho, uma sessão em 2026-10-29: um reinício não trouxe de volta nenhum dos 46, mas este é um registro do
  primeiro dia, não um teste prolongado, e nenhum ciclo de OTA foi executado.
- Não registrada: a verificação `dumpsys wifi | grep -o 'cname=[^ ]*'` que o cabeçalho pede antes de o setupwraith
  sair. A sessão rodou por Wi-Fi e não registra nenhum problema de rede após o reinício.
- Verificado pelo dono: HDMI 1 pelo bloco da dock, a tecla de engrenagem, um Volume+ mantido e o reinício.
  Transmissão, AirPlay, voz e o sintonizador estavam desligados ou ausentes, então não foram testados.
- Relatado por @bozzomasterflash na [#2613](https://github.com/Gathin23/cleanyourtv/issues/2613).

## Décima segunda unidade: 55Q6C, controle infravermelho

A 55Q6C de um dono (modelo de varejo informado pelo dono) no mesmo par da Q7C acima: `G08_4K_GB`,
`UTT2.250416.001 AU02`, `ro.software.version_id` `V8-T653T01-LF1V643`, Android 14. Lido em 2026-12-07, com o
launcherx e o setupwraith ativados. Esta seção é só sobre o controle, e nada foi adicionado a `debloat.txt`.

### Scancodes

A TV lê este controle como `MTK Smart TV IR Receiver`. Cada botão tem **o próprio scancode**, e não o 240
compartilhado da tabela acima, então entradas `scan:` em `app_keys` funcionam. Os scancodes vêm de `getevent -lt`
pelo ADB e os keycodes do `logcat`, enquanto o dono pressionava os botões reais.

| Botão | Scancode | Impresso por `getevent -lt` | Keycode |
|---|---|---|---|
| Netflix | 566 | `0236` | 4062 |
| Prime Video | 752 | `02f0` | 4099 |
| YouTube | 569 | `0239` | não capturado no log |
| Central de mídia (`com.tcl.ui_mediaCenter`) | 485 | `KEY_FN_RIGHT_SHIFT` | 4057 |
| TCL Channel (`com.tcl.waterfall.overseas`) | 456 | `01c8` | 4020 |
| Guide | 365 | `KEY_EPG` | 4001 |
| Info | 195 | `00c3` | 165 (`KEYCODE_INFO`) |
| Vermelho | 398 | `KEY_RED` | 183 |
| Verde | 399 | `KEY_GREEN` | 184 |
| Amarelo | 400 | `KEY_YELLOW` | 185 |
| Azul | 401 | `KEY_BLUE` | 186 |
| Provavelmente o teclado numérico (123) | 563 | `0233` | 4056 |
| Home | 102 | `KEY_HOME` | 3 |

O último palpite vem só do keycode: 4056 é o teclado numérico na [55C725](../tcl-55c725/README.md) e o botão 123 na
[tcl-g08-us-google-tv](../tcl-g08-us-google-tv/README.md). Netflix é 566 aqui e 758 nos controles infravermelhos da 55C725 e
da segunda [43C645](../tcl-43c645/README.md), então leia o seu antes de copiar uma entrada.

### Um botão colorido que abre a HDMI 1

```json
{
  "key_filter": true,
  "app_keys": ["scan:398:input:com.tcl.tvinput/.TvPassThroughService/HW15"]
}
```

Com o `HomeKeyService` ativado, o botão vermelho alternou para a HDMI 1 no controle real. `HW15` é `hdmi_port=1` em
`dumpsys tv_input` neste aparelho; leia o id no seu. `scan:566:ignore` fez o botão Netflix não fazer nada.

Um botão mapeado perde a função usual também dentro dos apps (teletexto, os atalhos coloridos de um player).

### Limites do teste

- Um aparelho, um controle, uma sessão, sem verificação destas entradas com reinício. Só o vermelho e a Netflix foram
  remapeados; os outros scancodes foram lidos, não mapeados.
- As duas entradas foram testadas em um build pessoal do launcher que as grava a partir da página de configurações
  dele. O tratamento de `app_keys` era o deste repositório em 7 de dezembro (`65397b9b`).
- O volume mantido não foi verificado com `key_filter` ligado. Outras unidades daqui diferem nisso, então teste a sua
  (`docs/devices/tcl-55p71b-g09-key-repeat.md`).
