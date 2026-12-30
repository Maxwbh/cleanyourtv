> Tradução para o português do Brasil de [examples/tcl-43c645/README.md](../../../../examples/tcl-43c645/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL G03 / BeyondTV4 (Google TV 11): 43C645, 55C645, 50C635, 60C635

Uma lista para o firmware G03 / BeyondTV4 `V8-R51MT05-LF1V652` (`AR11`) da TCL, a mesma build de
`docs/devices/tcl-75c63b.md`. Todas as unidades informam `ro.product.model` `Smart TV Pro`.

## Modelos testados

| Modelo | Testado em | SoC / RAM | Rede | Grupos aplicados |
|---|---|---|---|---|
| TCL 43C645 | 2026-10-19 | Realtek RTD2851 / R51MT05 | Ethernet | 1, 1b, 2, 3 |
| TCL 55C645 (`G03_4K_GB`) | 2026-10-29 | Realtek `rtd288o` / RTD2851M | Ethernet | 1, 2 exceto `com.tcl.android.webview` e `com.tcl.keyhelp`, 4, 5, 1b depois da primeira transferência, mais o launcherx via `build-and-install.sh` |
| TCL 50C635 (`G03_4K_GB`, Espanha) | 2026-10-24 | Realtek `rtd288o`, 2 GB | Ethernet | 1, 1b, 2 exceto `com.tcl.android.webview` e `com.tcl.keyhelp`, 4, mais o launcherx via `build-and-install.sh` |
| TCL 60C635 (`G03_4K_GB`, Espanha) | 2026-10-20 | Realtek `rtd288o`, 2 GB | Wi-Fi | 1, 1b, 2 exceto `com.tcl.android.webview` e `com.tcl.keyhelp`, 4, 5, mais o launcherx via `build-and-install.sh` |
| TCL 43C645, segunda unidade (`G03_4K_GB`, Itália) | 2026-11-13 | Realtek `rtd288o` / RTD2851M, 2 GB | Wi-Fi | 1 exceto `com.tcl.partnercustomizer`, 1b, 2 exceto `com.tcl.useragreement`, `com.tcl.android.webview` e `com.tcl.keyhelp`, `com.tcl.miracast` do 3, 4 exceto `com.tcl.ttvs`, `com.tcl.hearaid`, smartconnect, TalkBack, `com.tcl.gallery`, `com.tcl.browser` e `com.tcl.ui_mediaCenter`, 5, mais o launcherx via `build-and-install.sh` e o dreamx |

A primeira 43C645 rodou os grupos 1-3 e a segunda quase todo o 4 e o 5 inteiro (tabela acima). O atualizador de
firmware, o webview e o keyhelp do grupo 3 foram executados somente na primeira 43C645, não em uma 60C635 ou
55C645. Se você experimentá-los, conte como foi em uma issue.

Detalhes da 60C635: Android 11 / SDK 30, patch de segurança 2024-12-05, controle `TCL_RC902V_U1` (Bluetooth,
`Generic.kl`), `ro.adb.secure` 1 (o aviso "Allow USB debugging?" aparece). A porta 5555 estava aberta só com a
**depuração USB** ligada; este firmware não tem uma chave separada de depuração de rede.

## O que há aqui

| Arquivo | O que faz |
|---|---|
| `debloat.txt` | Grupos 1-3 (telemetria, promoções e extras das duas TVs, setupwraith), 4 (mais telemetria, conteúdo e pré-instalados sem uso da TCL) e 5 (assistente de voz, por escolha) |
| `config.json` | Sobreposição do launcher para estas TVs: dock, app de TV ao vivo, botões do controle |

Esta pasta costumava trazer os próprios `build-and-install.sh` e `restore.sh`. Eles pulavam a proteção de Wi-Fi
das ferramentas compartilhadas e o registro a partir do qual o desfazer funciona (#1717), então use os
compartilhados:

```sh
TV_HOST=<tv ip> tools/disable.sh examples/tcl-43c645/debloat.txt          # or one group at a time
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/tcl-43c645                        # dock, Live TV app, remote buttons
TV_HOST=<tv ip> tools/restore.sh examples/tcl-43c645/debloat.txt com.google.android.apps.tv.launcherx   # undo
```

No WSL2 o daemon do adb travava ao fazer fork; `adb -P 15037 nodaemon server` em outro terminal, com
`ANDROID_ADB_SERVER_PORT=15037` exportado no shell que roda os comandos `adb shell` abaixo, funcionou.
O adb lê a porta do servidor dele de `ANDROID_ADB_SERVER_PORT`, então é essa a variável a definir (`-P` indica
uma porta só para aquela chamada, e `ADB_PORT` não é uma que o adb leia). As ferramentas compartilhadas daqui não
passam por esse daemon: o `tools/tv.py` abre a própria conexão com a TV, e uma que responde em outra porta é
indicada em `TV_HOST=<tv ip>:<port>` (uma conexão adb pareada, em vez disso, é `TV_ADB_BINARY`,
`tools/native-adb.md`).

## Reative um app

Tudo é desativado, nada é desinstalado:

```sh
adb shell pm enable <package>          # e.g. com.tcl.ui_mediaCenter for USB drives
```

## Mude a ordem do dock ou o papel de parede

Edite `dock_apps` em `config.json` (quatro nomes de pacote, da esquerda para a direita) e rode
`tools/theme.sh examples/tcl-43c645` de novo.
Nomes de pacotes: `adb shell pm list packages -3`.

Para um papel de parede, copie o `config.json` desta pasta para uma pasta de tema, adicione `"wallpaper": true` e um
`wallpaper.jpg` escuro de 1920×1080, e envie com `tools/theme.sh <folder>` (veja `themes/README.md`).

## Botões do controle

Mapeados na 60C635; a 43C645 roda o mesmo firmware, mas o controle dela não foi conferido com esta tabela. Com o
launcherx desativado, o `TclPhoneWindowManager` ainda transforma os botões de apps em broadcasts que só o
launcherx atendia, então eles não faziam nada. Keycodes do Android neste firmware (lidos com
`KeyEvent.keyCodeFromString` por `app_process`, não adivinhados):

| Botão | Nome do keycode | Número | Agora faz |
|---|---|---|---|
| Netflix | `KEYCODE_TCL_NETFLIX` | 4062 | abre a Netflix (`app_keys`) |
| YouTube | `KEYCODE_TCL_YOUTUBE` | 4065 | abre o YouTube (`app_keys`) |
| Prime Video | `KEYCODE_TCL_PRIMEVIDEO` | 4099 | abre o Prime Video (`app_keys`) |
| TCL | `KEYCODE_TCL_QUICK_MENU` | 4020 | abre as Configurações (`settings_key_keycodes`) |
| Settings (engrenagem) | `KEYCODE_TCL_SET` | 4077 | abre as Configurações (`settings_key_keycodes`); a TCL registra como "tcl set short press" |
| Guard | `KEYCODE_TCL_GUARD` | 4140 | nada (abria o TGuard, desativado) |
| Media | `KEYCODE_TCL_USB_MEDIA` | 4057 | nada (abria o player USB, desativado) |

Input, Home, D-pad, volume e as teclas de canal funcionam sem ajuda. Os scancodes Linux por trás deles, de
`getevent -lt`: TCL 227, engrenagem 233, Netflix 242, YouTube 245, Guard 748, Media 236, Prime 752; o
`Generic.kl` os mapeia para os nomes acima. Não adivinhe pelo rótulo do botão: o botão TCL é `TCL_QUICK_MENU`,
não `TCL_DASHBOARD` (4137). Tudo o que está acima foi conferido com o controle real. Teclas injetadas nunca chegam
aos serviços de acessibilidade, então `input keyevent` não é um teste.

55C645: com o launcherx desligado e **nenhum** dos dois assistentes de teclas ativado (`build-and-install.sh`
executado sem `INPUT_KEY_SERVICE` nem `HOME_KEY_SERVICE`), o dono apertou cada botão no controle real: Home,
Input, YouTube, Prime Video, TCL e a engrenagem fizeram todos o que deviam, e segurar Volume + ainda subia.
Então tente esse aparelho sem os assistentes primeiro e ative-os só para um botão que não faça nada. A Netflix
não foi conferida (desativada nessa TV).

Segunda 43C645 (Itália): o controle dela é infravermelho, lido como `mtkinp` com `/system/usr/keylayout/mtkinp.kl`
(nenhum controle Bluetooth em `dumpsys input`). Scancodes de `getevent -lt`: Netflix 758 (impresso como `02f6`),
YouTube 569 (`KEY_YOUTUBE`), Prime Video 752 (`KEY_PRIMEVIDEO`); o `mtkinp.kl` os mapeia para `TCL_NETFLIX`,
`TCL_YOUTUBE` e `TCL_PRIMEVIDEO`. A engrenagem mostra `KEY_SET`, Input `KEY_TV_INPUT`. Com o launcherx desligado,
os três botões de apps e a engrenagem não faziam nada. `HOME_KEY_SERVICE=1` com `"scan:758:com.netflix.ninja"`,
`"scan:569:com.google.android.youtube.tv"` e `"scan:752:com.amazon.amazonvideo.livingroom"` em `app_keys`,
4077 em `settings_key_keycodes` e `"settings_key_panel": true` trouxe os quatro de volta no controle real, também
depois de inicializações a frio ao longo de dois dias; as entradas de keycode desta pasta não foram tentadas lá.
Input e Início funcionavam sem ajuda. `"consume_volume_keys": true` foi definido desde o começo, como nas listas
TCL G03 (#1100), e não foi tentado sem ele: um toque anda um passo e um botão segurado continua subindo.

## Peculiaridades neste firmware (60C635)

- **Serviços de acessibilidade após uma reinstalação**: o Android os desvincula na reinstalação e só os vincula de
  novo quando `enabled_accessibility_services` muda. Gravar o mesmo valor de volta os deixa ativados, mas
  desvinculados, e os botões do controle mortos, por isso o antigo script por pasta limpava a lista antes (as
  ferramentas compartilhadas verificam se os assistentes estão vinculados, #1237). Não dê `am force-stop` no
  launcher: os serviços vão parar em "Crashed services" até a próxima reinstalação.
- O `TclAppBoot` se recusa a vincular serviços de pacotes sem o `OP_AUTO_START` da TCL enquanto o processo deles
  não está rodando (`callee_does't_have_OP_AUTO_START_permission` no logcat). Depois de uma reinicialização a
  frio, os serviços do launcher ainda assim se vincularam, porque o launcher é a tela Início e o processo dele inicia
  primeiro.
- **A localização é desligada a cada inicialização** (`location_mode` volta a 0), então a pílula de rede mostra
  "Wi-Fi" em vez do nome da rede, mesmo com `ACCESS_FINE_LOCATION` concedida.
- Existe um segundo usuário, não em execução (`10: new_user`); a lista só mexe no usuário 0.
- As capturas de tela de TV ao vivo e HDMI têm 0 bytes; as fileiras HDMI abrem `com.tcl.tv/.TVActivity`.
- As redes Wi-Fi salvas pertenciam a `android.uid.system` / `com.android.tv.settings`, então desativar o
  setupwraith manteve a TV no Wi-Fi.

## Segunda 43C645 (Itália)

- **setupwraith e Wi-Fi**: ele era dono de uma rede salva que não estava em uso, enquanto a rede em uso pertencia
  a `android.uid.system`. O `tools/disable.sh` ainda o pulou; `FORCE_SETUPWRAITH=1` o desativou, o Wi-Fi e o ADB
  continuaram no ar, e só a rede sem uso foi excluída.
- **Permissão de entrada de TV**: `com.tcl.gallery`, `com.tcl.ui_mediaCenter` e `com.tcl.t_solo` têm
  `TV_INPUT_HARDWARE` (concedida) nesta unidade, então ficaram ligados. O HDMI não foi tentado com eles
  desligados.
- **Voz**: em repouso, a thread `AudioInputProcessor` do `com.google.android.katniss:interactor` (a palavra de
  ativação) usava 29-45% de um dos quatro núcleos, também alguns minutos depois de reiniciar. O grupo 5 parou
  isso.
- **Memória**: a RAM usada na tela Início original era de 1.402 MB com 599 MB de swap após 56 dias sem reiniciar; só
  reiniciar a trouxe para 1.078 MB e 235 MB, e a lista, o launcherx e o dreamx desligados e o novo launcher
  para 870 MB e 30 MB (uma leitura cada, alguns minutos após a inicialização, com a Play Store ocupada na
  última). O launcher usava 39 MB contra os 114 MB do launcherx.
- **Início rápido da TV desligado** (Settings > System > Power & energy; "Avvio rapido TV" em um menu italiano):
  o botão de energia então desliga o aparelho. Todos os pacotes continuaram desativados após inicializações a
  frio, e a tela Início apareceu na tela cerca de 38 s depois de ligar (uma medição).
- O início a frio do `tools/bench.py` deixava o `HomeKeyService` listado, mas desvinculado, nesta unidade até a
  #3851.

## Verificado

43C645 (grupos 1-3, Ethernet): depois de cada grupo, a Ethernet continuou no ar; Home e o D-pad, o menu Sources
do launcher (HDMI via TvInputManager), Netflix e Início a partir da Netflix funcionaram todos, também após
reiniciar. O DNS privado (AdGuard) continuou funcionando. O `tools/b64push.py` falhou na checagem de md5 lá;
`adb push` puro + `pm install -r` funcionou.

60C635: depois de cada lote: Home, a tecla Input (Quick panel, `com.tcl.suspension`), TV ao vivo (`com.tcl.tv`) e
reprodução do YouTube. Depois da transferência: D-pad (uma fileira por toque, Cima do dock para a barra superior,
as pontas da barra superior não saem do lugar), lista suspensa Inputs (HDMI 1, HDMI 2, AV, Live TV), Home no
controle real, uma reinicialização a frio.

55C645 (Ethernet, Android 11, `V8-R51MT05-LF1V652`, patch de segurança 2024-12-05): quatro lotes com uma captura
de tela após cada um; a Ethernet continuou no ar, Home, o D-pad e a tecla Input (Quick panel) continuaram
funcionando. A primeira execução do `build-and-install.sh` encontrou a tela Início na `.RecoveryActivity` do setupwraith
e devolveu o launcherx, como o cabeçalho diz que fará; com o grupo 1b aplicado, a segunda execução transferiu a
Home. Depois da transferência: D-pad (uma fileira por toque, Cima do dock para a barra superior, as pontas da
barra superior não saem do lugar), lista suspensa Inputs (HDMI 1-3, AV, Live TV), os botões do controle acima.
Depois de reiniciar, todos os 35 pacotes continuavam desativados e a TV iniciou na nova tela Início, não na TV ao vivo.
O Wi-Fi salvo pertencia a `android.uid.system` aqui também. A porta 5555 recusou conexões depois que a depuração
USB foi desligada e a TV reiniciou.

43C645, segunda unidade (Wi-Fi, Itália, Android 11, `V8-R51MT05-LF1V652`, patch de segurança 2024-12-05): cinco
lotes com uma captura de tela após cada um; Wi-Fi, Home, Settings e a lista de entradas da TV se mantiveram, sem
nenhuma falha no log. Depois de reiniciar, todos os pacotes continuavam desativados. Depois da transferência:
Home e Input no controle real, a lista suspensa Inputs (HDMI 1-3, AV), os botões do controle acima, YouTube em 4K
HDR, Netflix, áudio, um aparelho HDMI, Bluetooth e a Play Store. Dois dias de uso sem nada reativado. A porta
5555 recusou conexões depois que a depuração USB foi desligada e a TV reiniciou.

Não testado: casting, Miracast, atualização de firmware, mais de dois dias de uso.

## Quando terminar

O ADB pela rede na porta 5555 é em texto puro. Na TV: Developer options → depuração USB desligada, e
"Revoke USB debugging authorisations"; reinicie e depois verifique se
`tools/venv/bin/python -I tools/adb-closed.py <tv ip>` diz que a porta está fechada. Só uma recusa conta: um
timeout ou "No route to host" não prova nada.
