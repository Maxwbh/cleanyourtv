> Tradução para o português do Brasil de [examples/tcl-g08-au-android12/README.md](../../../../examples/tcl-g08-au-android12/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL Smart TV Pro (G08, Android 12), firmware australiano

TV TCL `G08`, modelo "Smart TV Pro", produto `G08_4K_GB`, firmware `STT2.221228.001 AS34`, Android 12 com a
tela inicial do Google TV (`launcherx`) no modo Basic TV, userspace de 32 bits, cerca de 2,4 GB de RAM. Mesmo
fingerprint de [`tcl-g08-eu-android12`](../../../../examples/tcl-g08-eu-android12/), mas a TV australiana vem com mais coisas por
cima: Stan, AirPlay, TCL Channel, canais gratuitos TCL Live, um adesivo de loja, um portal de hotel e o TCL
Guard. Não tem Google Cast nem assistente de voz.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 27 pacotes a desativar, agrupados e comentados (28 foram desativados na TV testada; `com.mediatek.backgrounddetection` agora fica ligado, #4499) |
| `config.json` | Dock, apps ocultos, sem linha de TV ao vivo, botões do controle; envie com `tools/theme.sh` |

**Quanto teste há por trás:** uma TV, 22 de outubro de 2026. A lista foi aplicada com `tools/disable.sh` em
cinco lotes com uma captura de tela depois de cada um, o launcher com
`launcher/build-and-install.ps1 -HomeKeyService`. Todos os 28 pacotes continuaram desativados após um reinício.
Conferidos depois: o painel da tecla Input do controle, HDMI 1 e HDMI 2 pelo menu Entradas do launcher,
reprodução no SmartTube e no Plex (com o DNS privado no AdGuard) e os botões do controle abaixo, com o controle
real. Não verificados: TV ao vivo (sem antena), sessões de AirPlay e Miracast.

```sh
TV_HOST=<tv ip> tools/disable.sh examples/tcl-g08-au-android12/debloat.txt
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/tcl-g08-au-android12
```

No Windows, o passo do launcher é `launcher\build-and-install.ps1 -HomeKeyService`, que foi como esta TV foi
instalada.

`launcher/build-and-install.sh` para na primeira tentativa se o assistente de configuração ainda reivindicar a
Home (`setupwraith/.RecoveryActivity`): a lista o desativa, então aplique a lista primeiro. Antes disso,
confira que a rede Wi-Fi salva não pertence ao assistente (`tools/tv.py "dumpsys wifi" | grep cname=`); o
`disable.sh` o pula se pertencer.

## Botões do controle

Com o `launcherx` desligado, só Home e Input continuam funcionando sozinhos. O `config.json` mapeia os demais de
volta através do `HomeKeyService` (`app_keys` funciona com qualquer um dos assistentes, então um basta):

| Botão | Keycode | Scancode | Mapeado para |
|---|---|---|---|
| Input | `KEYCODE_TV_INPUT` | 417 | não precisa de nada: a TCL desenha o QuickPanel sozinha (leva cerca de um segundo) |
| Configurações (engrenagem) | `KEYCODE_NOTIFICATION` 83 | 233 | `settings_key_keycodes`, Configurações do Android |
| TV | 4001 (a TCL depois envia `KEYCODE_GUIDE`) | 365 | HDMI 1, veja TV ao vivo abaixo |
| Netflix | 4062 | 242 | Plex |
| YouTube | 4065 | 245 | SmartTube |
| Prime Video | 4099 | 752 | livre |
| Stan | 4136 | 654 | livre |
| TCL Channel | 4020 | 456 | livre (a TCL inicia `com.tcl.waterfall.overseas`, que a lista desativa) |
| Disney+ | 4141 | 762 | o gerenciador de atalhos da TCL abre sozinho a página da Play Store quando o app não está instalado |

Encontrados com `logcat` enquanto cada botão era apertado (`handleKeyBeforeQueueing` de `WindowManager`).

**Repetição de volume:** como no [G09](../../devices/tcl-55p71b-g09-key-repeat.md), um assistente de
filtragem de teclas vinculado faz o botão de volume mantido pressionado andar um passo por toque neste build
G08 também: subida progressiva antes do `HomeKeyService`, um passo por toque só com ele. O proprietário manteve
os botões. Deixe `HOME_KEY_SERVICE=1` de fora (ou defina `"key_filter": false`) para manter a subida
progressiva e perder os botões.

## TV ao vivo sem antena

A entrada do sintonizador (`com.tcl.tvinput/.TunerInputService/HW2`, "TV" no painel da TCL) mistura canais de
antena com os canais gratuitos de internet TCL Live de `com.tcl.channelplus`. Sem antena sintonizada, todos os
173 canais da TV testada eram do TCL Live (`EN_TCL_IP`). O `com.tcl.tv` sintoniza "TV" no canal de que se
lembra (aqui o 503, um canal IP). Com o `channelplus` desativado, essa sintonia falha, e a TV volta para a
última entrada HDMI. Assim, o botão TV, o item "TV" da própria TCL e uma linha de TV ao vivo no launcher caem
todos no HDMI 1, e por isso o `config.json` remove a linha de TV ao vivo (`"live_tv_package": ""`) e aponta o
botão TV para o HDMI 1.

O `channelplus` continua desligado porque é sustentado por anúncios e pede
`com.google.android.gms.permission.AD_ID`, `ACCESS_WATCHED_PROGRAMS`/`ACCESS_ALL_EPG_DATA`, a análise de BI da
TCL (`com.tcl.bi.permission.access`) e o número do aparelho TCL (`READ_DNUM`), e inicia um `BootService` a cada
boot.

Com antena: sintonize os canais em Configurações, defina `"live_tv_package": "com.tcl.tv"` e o botão TV como
`"4001:input:com.tcl.tvinput/.TunerInputService/HW2"`, e sintonize um canal de antena uma vez para que ele se
torne o canal lembrado. Duas notas para esse caso: os alvos `input:` do launcher enviam um URI passthrough, que
o `com.tcl.tv` de fato aceita para o sintonizador (`UriTuneInputIntent`); o painel da própria TCL envia
`com.tcl.tv/.TVActivity` com o extra de string `inputId`.

## Notas sobre esta TV

- A TV estava no modo Basic TV do Google TV sem conta Google (`dumpsys account`: 0), e por isso Netflix,
  YouTube e Stan estavam desativados antes de a lista ser executada. Faça login em Settings → Accounts
  (Configurações → Contas) para usar a Play Store.
- Depois do primeiro reinício, o `com.tcl.useragreement` da TCL mostrou uma tela de atualização de termos sobre
  a nova tela inicial; cancelada uma vez, não voltou.
- Com o `launcherx` desligado, `com.tcl.partnercustomizer/.tkey.TKeyFree` aparece na grade de apps como "TCL
  Channel". Ele está oculto no `config.json`; o pacote em si não foi tocado.
- O SmartTube precisa do APK `armeabi-v7a` (`ro.product.cpu.abilist` é `armeabi-v7a,armeabi`).
