> Tradução para o português do Brasil de [examples/benq-gp520/README.md](../../../../examples/benq-gp520/README.md). Em caso de divergência, prevalece a página em inglês.

# BenQ GP520 (projetor Android TV 11, launcher Google TV)

Placa fabricada pela SDMC (modelo `BenQGP01`, device `khandala`, MediaTek m7632), firmware RTMA.250416.017. A
camada odm é a do Dangbei DBOX02, então o [docs/devices/dangbei-dbox02.md](../../devices/dangbei-dbox02.md)
é um parente próximo. O `debloat.txt` tem os seis pacotes, o que manter e as peculiaridades. Esta página é o
controle.

## Botões do controle (RCI079, Bluetooth)

O Android chama o controle de "RCI078/079" (Bluetooth `1d5a:c080`), o mesmo nome do
[GV32](../benq-gv32/README.md#botões-do-controle-rci078079-bluetooth). Ele aparece como dois dispositivos de
entrada, "RCI078/079 Keyboard" e "RCI078/079 Consumer Control". Os números `/dev/input/eventN` deles mudaram
depois que o controle se reconectou, então identifique-os pelo nome. O arquivo de layout de teclas
(`/vendor/usr/keylayout/Vendor_1d5a_Product_c080.kl`) não pode ser lido sem root.

Cada botão foi pressionado por vez e associado ao diagrama numerado do controle no manual do usuário do GP520
com `getevent -lt` e `logcat`, com o launcherx desativado. O HID usage é o que o `getevent` imprime como
`MSC_SCAN`; o número depois da tecla Linux é o scancode que o Android informa, que o `app_keys` recebe como
`scan:<n>`. A tecla Android é mostrada quando um handler registrou uma.

| # | Botão | HID usage | Tecla Linux (scancode) | Tecla Android | O que faz sem o launcherx |
|---|---|---|---|---|---|
| 1 | Energia | `0x0C0030` | `KEY_POWER` (116) | | Espera (não reinicia) |
| 2 | Perfis | `0x0C019C` | `KEY_LOGOFF` (433) | | Nada visível; o serviço da SDMC registra no log |
| 3 | Setas | `0x0C0042`–`0x0C0045` | `KEY_UP` (103), `KEY_DOWN` (108), `KEY_LEFT` (105), `KEY_RIGHT` (106) | | D-pad |
| 4 | OK | `0x0C0041` | `KEY_SELECT` (353) | | OK |
| 5 | Voltar | `0x0C0224` | `KEY_BACK` (158) | | Voltar |
| 6 | Aumentar zoom | `0x07006C` | `KEY_F17` (187) | `ZOOM_IN` (168) | Tela de zoom do `com.sdmc.kt` |
| 7 | Diminuir zoom | `0x07006D` | `KEY_F18` (188) | `ZOOM_OUT` (169) | Diminui o zoom |
| 8 | YouTube | `0x0C0007` | `KEY_UNKNOWN` (240) | | O serviço de teclas de atalho da MediaTek abre o YouTube |
| 9 | Prime Video | `0x07003E` | `KEY_F5` (63) | | O serviço de teclas de atalho inicia `com.amazon.amazonvideo.livingroom.AMAZON_BUTTON`; nada aparece com o Prime Video desativado |
| 11 | Fonte | `0x070041` | `KEY_F8` (66) | `TV_INPUT` (178) | Painel de entradas do tvcenter |
| 12 | Painel (engrenagem) | `0x07006E` | `KEY_F19` (189) | | Nada: o serviço de teclas de atalho pede `TOGGLE_NOTIFICATION_HANDLER_PANEL`, ao qual só o launcherx responde |
| 13 | Busca por voz | `0x0C0221` | `KEY_SEARCH` (217) | | `WEB_SEARCH` para o katniss |
| 14 | Home | `0x0C0223` | `KEY_HOMEPAGE` (172) | `HOME` | Home |
| 15 | Fonte HDMI | `0x0C008D` | `KEY_PROGRAM` (362) | `TV` (170) | Volta para a entrada HDMI |
| 16, 17 | Volume mais, menos | `0x0C00E9`, `0x0C00EA` | `KEY_VOLUMEUP` (115), `KEY_VOLUMEDOWN` (114) | | Volume |
| 18 | Ajuste de tela | `0x07006F` | `KEY_F20` (190) | `BUTTON_9` (196) | Foco automático e correção de trapézio |
| 19 | Netflix | `0x0C0008` | `KEY_UNKNOWN` (240) | `STEM_1` (265), registrado pelo NetflixKeyReceiver da MediaTek | Abre o Netflix |
| 20 | Assistente do projetor | `0x070042` | `KEY_F9` (67) | `BUTTON_8` (195) | Toque curto: `com.benq.support_center`, ou a página dele na Play Store quando falta. Toque longo: modo somente áudio |

O número 10 do diagrama é o furo do microfone e o LED, não um botão. YouTube e Netflix chegam os dois como
`KEY_UNKNOWN` (240), então um mapa de scancodes não consegue diferenciá-los; só os HID usages diferem.

O `dumpsys window` lista estas teclas globais: `BUTTON_3`, `BUTTON_6`, `BUTTON_7`, `FOCUS` e `SETTINGS` vão
para `com.mediatek.tv.service`, `BUTTON_4` para o NetflixKeyReceiver dele, `TV` e `TV_INPUT` para o tvcenter, e
`GUIDE` e `NOTIFICATION` para o launcherx.

Os dois botões mortos são os que o GV32 mapeia com `app_keys` por scancode (engrenagem `scan:189`, perfil
`scan:433`), então o `config.json` dele também deve funcionar aqui. Isso não foi testado nesta unidade.

## Quando terminar

Desligue a **Depuração USB** nas Opções do desenvolvedor, revogue as autorizações de depuração ali, reinicie e
confira que o ADB está fechado:

```bash
tools/venv/bin/python tools/adb-closed.py <projector-ip>
```
