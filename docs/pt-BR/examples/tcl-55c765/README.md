> Tradução para o português do Brasil de [examples/tcl-55c765/README.md](../../../../examples/tcl-55c765/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55C765X1 (Google TV, Android 14)

TCL 55C765X1, device `G08`, modelo "Smart TV Pro", produto `G08_4K_GB`, firmware `UTT2.250416.001 AU02`,
MediaTek `tcl9618`, cerca de 2.4 GB de RAM. A mesma placa e build de firmware de examples/tcl-55c745 e
examples/tcl-q7c-google-tv; a lista aqui é mais conservadora, para uma casa que mantém os apps principais
(YouTube, Netflix, AirPlay, Chromecast, Miracast, Play Games). Configurada com Ethernet. As duas metades
funcionam neste aparelho: a lista de debloat e o launcher (tela inicial) Clean Your TV como Home.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 25 pacotes de apps desativados, agrupados e comentados (mais o launcher original e o assistente de configuração), com os opcionais comentados |
| `config.json` | Dock padrão (Netflix, YouTube, YouTube Music), blocos ocultos, o app de TV ao vivo, a tecla da engrenagem e os botões YouTube e Netflix; envie-o com `tools/theme.sh` |

**Quanto teste há por trás:** um aparelho, 29 de novembro de 2026, uma tarde de uso. Aplicada com
`tools/disable.sh` em seis lotes, com uma captura de tela e uma verificação da tela inicial depois de cada um, e
então reiniciada duas vezes: uma depois do debloat e outra depois do launcher. Nas duas vezes todos os pacotes
continuaram desativados e a tela inicial voltou (na segunda vez em `com.gathin.tvhome`, com os dois assistentes
de teclas vinculados). HDMI 1, TV ao vivo, o QuickPanel da tecla Source, o menu Inputs do launcher, AirPlay,
YouTube, Netflix, volume, um controle de videogame e todos os botões do controle abaixo foram verificados com o
controle real. Não são semanas de uso.

## Abrindo o ADB com Ethernet

A Depuração sem fio não pode ser ligada enquanto o aparelho está com Ethernet: o Android só a oferece no Wi-Fi.
Ela não é necessária. Developer options > USB debugging (Opções do desenvolvedor > Depuração USB) sozinha abre a
porta 5555 neste aparelho, acessível pelo endereço da Ethernet. Feche da mesma forma quando terminar: desligue a
depuração USB, revogue as autorizações, reinicie, e `tools/adb-closed.py <tv ip>` precisa informar a 5555
fechada.

## Instalar

```bash
TV_HOST=<tv-ip> tools/disable.sh examples/tcl-55c765/debloat.txt
HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1 TV_HOST=<tv-ip> launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/tcl-55c765
```

O `disable.sh` pula o launcherx na primeira execução (a proteção da tela inicial); o `build-and-install.sh`
inicia o novo launcher, confirma-o como Início e só então desativa o launcherx. Neste aparelho o Wi-Fi salvo
pertencia a `android.uid.system`, então o `disable.sh` deixou o setupwraith sair sem `FORCE_SETUPWRAITH`. Rode
primeiro `tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"` no seu próprio aparelho: se a rede pertencer ao
setupwraith, esqueça-a e conecte-se de novo pelas Configurações antes de desativar o assistente.

`HOME_KEY_SERVICE=1` faz o botão da engrenagem abrir as Configurações (`settings_key_keycodes` 83) e
`INPUT_KEY_SERVICE=1` trata os botões de apps (`app_keys`). O `build-and-install.sh` precisa do JDK 17 e de um
Android SDK com platform 34 e build-tools 34.0.0.

## Desfazer tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/tcl-55c765/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv-ip> tools/theme.sh --reset
```

## Opcional, e no que não mexer

- **Podem sair se você não os usa**, testados desativados neste aparelho ao longo de dois reinícios:
  `com.tcl.t_solo` (Bluetooth "listen alone") e `com.tcl.ui_mediaCenter` (o "Media Player" roxo no painel
  Source, para USB e DLNA). Eles estão comentados em `debloat.txt`; descomente-os antes de aplicar a lista. Os
  quatro apps de streaming ali (vitrine do Google TV, Prime Video, Rakuten TV, YouTube TV) são o mesmo caso:
  desativados neste aparelho, escolha sua no seu.
- **Não desative o `com.tcl.tv`**, mesmo sem assinatura de TV. Ele é o único que atende os intents de HDMI e de
  canais (`com.tcl.player.TVActivity`), então o menu Inputs e as fileiras de HDMI param de funcionar sem ele.
  Em vez disso, oculte o bloco dele: adicione-o a `hidden_apps` no seu `config.json`.
- **Mantenha `com.mediatek.backgrounddetection`** (a espera profunda é abortada sem ele, #4499) e
  `com.tcl.suspension`, `com.tcl.interactive` e `com.tcl.ttvs` (o QuickPanel da tecla Source), como em
  examples/tcl-55c745.

## Botões do controle

Todos os botões deste controle chegam como o scancode 240 e são diferenciados pelo keycode, então `app_keys`
usa o keycode. Lidos do `logcat` (`InputReader`) com o controle real:

| Botão | keyCode | Com os apps originais desativados |
|---|---|---|
| Engrenagem | 83 | Abre as Configurações do launcher com `settings_key_keycodes` [83] |
| YouTube | 190 | YouTube, com `app_keys` `190:` |
| Netflix | 4062 | Netflix, com `app_keys` `4062:` |
| Ícone de TV | 4001 | Nada |
| Prime Video | 4099 | Nada (Prime Video desativado) |
| TCL Channel | 4020 | Nada (abria `com.tcl.waterfall.overseas`) |
| TCL Home | 4137 | Nada (abria `com.tcl.dashboard`) |
| Web | 4159 | Abre `com.tcl.partnercustomizer`, que leva você à Play Store para instalar um navegador |
| LIST | 174 | Nada |
| Info | 165 | Nada |

Qualquer um deles pode abrir um app à sua escolha com uma entrada `"<keyCode>:<package>"` em `app_keys`, e o
botão Web pode ser desligado com `"4159:ignore"`; os dois foram testados neste aparelho.

## Página de contas

Com o launcherx desativado, Settings > Accounts & profiles (Configurações > Contas e perfis) aparece vazia
(docs/TROUBLESHOOTING.md). A página de Configurações original de contas continua funcionando (listar, adicionar,
remover) quando é aberta diretamente. Duas formas de chegar a ela, ambas testadas aqui:

- Um toque longo no botão da engrenagem: adicione `"hold:83:action:android.settings.USER_SETTINGS"` a
  `app_keys`.
- Um bloco: adicione `"com.android.tv.settings=android.settings.USER_SETTINGS"` a `launch_actions` e uma entrada
  em `app_labels` como `"com.android.tv.settings=Accounts"`.

A troca de perfis do Google TV não funciona sem o launcherx.

## Limitação conhecida: Google Assistente

Com o launcherx desativado, o Assistente ouve o pedido e então responde a todos ("play a song", "open an app",
"what's the weather") com "Google Assistant is having trouble processing your request". O `logcat` mostra cada
pedido falhando em cerca de 100 ms:

```text
katniss_interactor_AppClientOpHandler: Executing ClientOp: provider.OPEN
action_queue.cc:447 Failed to execute provider.OPEN with status: UNKNOWN_ERROR
```

e o `katniss_search_PackageCache` informa o launcherx como `enabled=false`. Esta é a entrada "Voice search ...
having trouble processing your request" em docs/TROUBLESHOOTING.md; neste aparelho, abrir apps por voz também
falha. A única solução é manter o launcherx ativado, e com ele a tela inicial do Google TV. Este aparelho ficou
sem controle por voz.
