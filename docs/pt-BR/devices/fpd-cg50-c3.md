> Tradução para o português do Brasil de [docs/devices/fpd-cg50-c3.md](../../devices/fpd-cg50-c3.md). Em caso de divergência, prevalece a página em inglês.

# FPD CG50-C3: uma lista de um dia, e um controle com dois botões que o Android nunca mapeia

O `FPD CG50-C3` é uma TV de 50 polegadas vendida no Canadá. A marca não é quem fabrica: `ro.product.model`
é `EcoTV Pro A`, device `hongkong`, product `FPD_4KHA0`, em um SoC MediaTek. O dono executou o
[`PROMPT.md`](../PROMPT.md) com o Claude Code no Windows 11 (os scripts PowerShell e o `tools/tv.py`)
e relata que o debloat, a instalação do launcher, a passagem do HOME, o remapeamento do controle e o DNS
privado do AdGuard funcionaram, com o ADB fechado no final.

Ele também diz quando: a lista foi aplicada no dia em que ele escreveu o #475. Portanto, **esta não é uma
lista de `examples/`**. O [`CONTRIBUTING.md`](../CONTRIBUTING.md) pede alguns dias de convivência com uma
lista antes de ela ir para lá, e nada aqui passou por testes prolongados de reinicialização nem foi repetido
em uma segunda unidade. O bloco de pacotes abaixo é dele, citado como foi publicado; as seções depois dele
são as partes que valem para outro aparelho, e é por isso que o arquivo existe.

## Identifique o firmware, não a marca

Um nome comercial em uma placa KTC não diz quase nada sobre o software, então registre o que o `getprop`
responde:

| Campo | Valor observado |
|---|---|
| Modelo comercial | `FPD CG50-C3`, 50 polegadas |
| Mercado | Canadá |
| `ro.product.model` | `EcoTV Pro A` (KTC) |
| `ro.product.device` | `hongkong` |
| `ro.product.name` (product) | `FPD_4KHA0` |
| SoC | MediaTek |
| Android / SDK | 11 / 30, Google TV |
| `ro.build.display.id` / firmware | `RTM9.241015.016` |
| RAM utilizável | 1.8 GB |
| UI | 1080p |
| `ro.adb.secure` | `1` |

## Como chegar ao ADB

Só a Depuração USB já abriu o ADB de rede na porta 5555; `ro.adb.secure=1` significa que a primeira conexão
mostra o aviso de chave RSA na TV, que o dono aceitou. No fim da sessão, a porta 5555 foi recusada depois de
uma reinicialização, ou seja, a chave de depuração não sobreviveu a ela.

## A lista como foi aplicada

Transcrita do #475. Um dia de uso, uma reinicialização, sem teste prolongado: leia como um ponto de partida e
comente o que você precisa.

```text
# Ads, auto-installs, telemetry
com.mediatek.android.leanbacklauncher.partnercustomizer   # partner rows injected into the stock home
android.autoinstalls.config.google.gtvpai                 # Play auto-installs
com.google.android.feedback                               # feedback reports to Google
com.google.android.apps.tv.dreamx                         # Ambient screensaver with recommendations

# Manufacturer preloads
fusion.android.tv.demo                                    # retail store demo loop
com.mstar.android.tv.disclaimercustomization              # first-run disclaimer screen
com.electronic.manual                                     # e-manual
com.mediatek.androidbox                                   # Miracast / screen sharing (WFDSinkTest); keep if you mirror

# Preloaded apps, off by choice
com.google.android.videos                                 # Google TV movies & shows store
com.google.android.play.games                             # Google Play Games
com.google.android.youtube.tvmusic                        # YouTube Music

# Home handover: re-enable setupwraith before a factory reset (restore does it)
com.google.android.tungsten.setupwraith                   # first-run wizard, takes Home otherwise
com.google.android.apps.tv.launcherx                      # stock Google TV home (sponsored rows); replaced by launcher/
```

A tela Início original é `com.google.android.apps.tv.launcherx`, o app de TV ao vivo é
`com.mediatek.wwtv.tvcenter`, e o `live_tv_package` padrão do launcher já bate com ele. A lista de fontes
mostra HDMI 1-3, Composite e Live TV, então a parte de entradas não precisa de `input_action`.

## O setupwraith era dono de uma rede salva, mas não da que estava em uso

`com.google.android.tungsten.setupwraith` reivindica o HOME aqui por meio de `.RecoveryActivity` com
prioridade 1, a situação comum no Google TV, e a passagem precisou da desativação usual no nível do pacote.

A pergunta sobre o Wi-Fi teve uma resposta diferente da maioria dos aparelhos. Esta unidade tem várias redes
salvas e o setupwraith criou uma delas, mas não a rede em que a TV estava. Por isso, desativá-lo não tirou a
TV do ar, e `FORCE_SETUPWRAITH=1` era seguro. A verificação são dois comandos em vez de um, porque o primeiro
só informa quem criou as redes:

```sh
tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"
tools/tv.py "cmd wifi status"
```

Se a rede em `cmd wifi status` for aquela cujo `cname=` é o setupwraith, esqueça-a e conecte-se de novo antes
da instalação, em vez de forçar. Se entre os criadores estiver o setupwraith, mas o SSID ativo for outro,
forçar não custa nada hoje, e custa a rede não usada amanhã, o que não é problema.

O `logcat -b crash` continuou limpo depois da passagem: nenhum `FATAL EXCEPTION IN SYSTEM PROCESS` e nenhum
loop de reinício de `setupwraith/.RecoveryActivity`. Vale a pena conferir em vez de supor, já que essa mesma
desativação é o que inicia o loop em alguns builds do Google TV 14.

## O controle RC-36: dois botões que o Android nunca mapeia

O controle é um RC-36 via Bluetooth (vendor `0x0b7a`, product `0x0001`). O `dumpsys window policy` mostra o
firmware encaminhando as teclas dele para apps que sobrevivem ao debloat: `KEYCODE_SETTINGS` e os botões de
apps (Netflix e companhia) vão para `com.mediatek.tv.service`, `KEYCODE_TV_INPUT` vai para
`com.mediatek.wwtv.tvcenter`. Então Input e os botões de apps continuam funcionando depois que o launcherx
some, o que não é verdade em todo aparelho Google TV.

Dois botões morreram junto com o launcherx, e nenhum dos dois pode ser corrigido pelo keycode:

| Botão | Scancode | Keycode que o Android informa |
|---|---|---|
| engrenagem (Configurações) | 240 | `KEY_UNKNOWN` (HID usage `0x0c009f`) |
| notificações (guia de programação) | 362 | `KEY_PROGRAM` |

`KEY_UNKNOWN` não é um código que dê para listar (todo botão não mapeado o compartilha), então a
correspondência precisa ser pelo scancode do Linux:

```sh
INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 ./launcher/build-and-install.sh
# config.xml (or the theme's config.json copy of it):
#   settings_key_scancodes  240, 362
#   settings_key_panel      true      # gear opens the small panel instead of the full Settings app
```

`settings_key_scancodes` é lido pelo `HomeKeyService`, por isso o `HOME_KEY_SERVICE=1`, e só a partir do
`config.xml`: o tema pode definir `settings_key_keycodes`, mas não scancodes. Leia o scancode com
`tools/tv.py 'getevent -t'` enquanto pressiona o botão de verdade: um `input keyevent` injetado nunca chega a
um serviço de acessibilidade, então não serve para testar isso. Use `-t` em vez de `-lt` porque o `-l` imprime
o nome da tecla no lugar do número, e a entrada recebe em decimal o hexadecimal que aquela linha imprime:
`00f0` é 240.

O `HomeKeyService` se vinculou sozinho aqui, sem nenhuma negação de `OP_AUTO_START` no `logcat`, então o
bloqueio de inicialização automática ao estilo TCL não se aplica a este firmware.

## O que foi mantido, e por quê

- `com.ktc.tv.factory` e `ktc.factorymenu.ui`: os dois têm `HotKeyReceiver` / `FactoryKeyReceiver`
  registrados para teclas globais do controle. Parecem bloat e são acessíveis, mas desativá-los leva junto
  botões do controle.
- `com.mediatek.autopair`: pareia o controle de novo. Sem ele, não há como voltar para a TV sem um teclado
  USB.
- `com.mediatek.wwtv.*` e os pacotes de entrada de TV: TV ao vivo e o seletor de entradas.
- `com.ktc.serialport`: um console serial de fábrica cuja finalidade o dono não conseguiu determinar. Mantido
  porque nada se sabia sobre o que para de funcionar sem ele.
- Assistente, Chromecast, Netflix: mantidos por escolha.

A proteção de tela ativa era `com.google.android.apps.tv.dreamx`, então a lista a desativa e o launcher
fornece `com.gathin.tvhome/.ClockDream` no lugar. Nenhum pacote de OTA do fabricante foi encontrado no
aparelho, então nada na lista trata de atualizações de firmware.

O DNS privado do AdGuard foi configurado junto com o debloat, e o YouTube ainda carrega e toca; os anúncios
dele continuam, o que é esperado: o bloqueio por DNS não alcança requisições de anúncio de mesma origem.

## Limitações

- Uma sessão, um aparelho, uma reinicialização. Sem teste de vários dias, sem segunda unidade, sem capturas
  de tela.
- A lista é do dono; as anotações dos pacotes são dele. Só a ordem e as seções ao redor são deste arquivo.
- Nada aqui diz que o mesmo firmware existe em outros tamanhos FPD: confira primeiro o `ro.product.device` e o
  build.
- Promova isto para `examples/fpd-cg50-c3/` quando alguém tiver convivido com ela por alguns dias e puder
  dizer o que voltou depois da próxima atualização de firmware.
