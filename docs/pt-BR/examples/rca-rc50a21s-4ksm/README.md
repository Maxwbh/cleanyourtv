> Tradução para o português do Brasil de [examples/rca-rc50a21s-4ksm/README.md](../../../../examples/rca-rc50a21s-4ksm/README.md). Em caso de divergência, prevalece a página em inglês.

# RCA RC50A21S-4KSM (Android TV 9, firmware Toptech/Zeasn, Realtek RTD2851P)

Aparelho RCA vendido com uma tela inicial da Zeasn (logotipo RCA grande, blocos da Netflix/Claro video/Prime Video, dock de ícones redondos),
modelo `RC50A21S-4KSM`. Firmware `RTK2851P eng.tianju.20210703.181325`, um build `userdebug` em um
Realtek RTD2851P (`rtd285o`, placa `mac6p`), cerca de 1,5 GB de RAM. As propriedades de modelo do Android são genéricas
(`SmartTV`), então confira pelo id do build. As duas partes funcionam: a lista de debloat e o launcher (tela inicial) de referência como Home.
Aplicado em 21 de outubro de 2026 em um aparelho e usado por dois dias desde então, ao longo de várias reinicializações e ciclos de desligar/ligar.
Ainda não é um teste prolongado.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 6 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Pílula de Entradas ligada ao painel de fontes da própria RCA, mais um dock provisório; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP da TV em `TV_HOST`.

## Ligar o ADB

Settings (Configurações) → Device Preferences → About → pressione OK sete vezes em Build → voltar → Developer options → USB debugging.
Só a Depuração USB já abre o ADB pela rede na porta 5555.

Este firmware é `userdebug` e `ro.adb.secure` está vazio: **nenhum aviso "Allow USB debugging?" aparece, e qualquer
dispositivo na rede ganha um shell enquanto a depuração está ligada.** Desligue-a quando terminar. No aparelho de teste,
`settings put global adb_enabled 0` fechou a porta, e ela continuou fechada após uma reinicialização
(`tools/adb-closed.py <tv ip>` responde "refused").

A TV recebia um novo endereço DHCP após a maioria das reinicializações, e alternava entre Wi-Fi e Ethernet quando um cabo era
conectado, então leia o IP de novo (Configurações → Rede) antes de reconectar.

## Instalar

```bash
TV_HOST=<tv ip> tools/disable.sh examples/rca-rc50a21s-4ksm/debloat.txt
TV_HOST=<tv ip> STOCK_LAUNCHER=com.zeasn.rca.toptech launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/rca-rc50a21s-4ksm
```

O `disable.sh` pula o launcher original enquanto ele ainda é o dono da tela Início; execute-o mais uma vez depois que o launcher estiver instalado.
Edite `dock_apps` em `config.json` antes de enviá-lo.

## Entradas: use o painel da própria RCA

O `TvInputManager` lista HDMI 1-3, AV, VGA e YPbPr, mas nada neste firmware responde a `ACTION_VIEW` em uma
URI de canal de passthrough como um app de TV ao vivo faria, então as fileiras de HDMI do launcher não trocam a entrada. Pior: qualquer
app instalado que reivindique `vnd.android.cursor.item/channel` captura esse intent no lugar: no aparelho de teste, o
**ES File Explorer** (`com.estrongs.android.pop`, a activity "transfer station" dele) abria toda vez que a HDMI 1 era
escolhida (#805).

O painel de fontes da própria RCA funciona: `com.toptech.tvmenu/.input.InputActivity` (ação
`com.toptech.tv.action.INPUT_ACTIVITY`) lista TV, AV, YPbPr, VGA, HDMI1 (ARC), HDMI2 e HDMI3 e troca
corretamente. `config.json` aponta `source_panel_service` para ele e esvazia `live_tv_package`, então a pílula de Entradas
abre esse painel direto. Esta é a parte em que o aparelho de teste rodou durante os dois dias.

## O botão Input (Fuente/Source) do controle: opcional, não testado com as opções incorporadas

O layout de teclas do controle (`/system/usr/keylayout/venus_IR_input.kl`) mapeia o scancode 768 para `KEYCODE_TV_INPUT`.
`dumpsys window policy` o encaminha como tecla global para `com.toptech.tvmenu/.receiver.GlobalKeyReceiver`, que não faz
nada quando o launcher da Zeasn não é a Home. A pílula de Entradas funciona sem nada do que vem abaixo.

Para recuperar o botão, o `InputKeyService` precisa capturar a tecla, e três coisas neste firmware atrapalham:

1. **Nada responde a `com.android.tv.action.VIEW_INPUTS`**, que é o que o serviço inicia, então a tecla é
   engolida. `"handle_view_inputs": true` em `config.json` (#730) faz o launcher responder com o menu
   de Entradas dele, que, com o `config.json` desta pasta, deve abrir o painel da RCA.
2. **O firmware esvazia `enabled_accessibility_services` e define `accessibility_enabled` como 0 a cada boot**,
   e as Configurações não têm tela de Acessibilidade para ligar o serviço de volta. `"restore_key_services": true` com
   `RESTORE_KEY_SERVICES=1` na instalação (#670) o coloca de volta quando a tela inicial abre, desde que o firmware esvazie a
   lista antes de o serviço ser vinculado (veja a nota do autor na #670).
3. **A repetição de teclas para enquanto o serviço filtra teclas**: um botão de volume mantido pressionado muda um passo por pressionamento (com o serviço
   desligado, muda continuamente; #763). `"key_filter": false` (#770) traz a repetição de volta, mas então o serviço deixa
   de capturar a tecla Input, então neste aparelho é uma coisa ou outra. Os botões de volume do controle não são
   `KEYCODE_VOLUME_*`: chegam como `KEYCODE_BUTTON_7` (aumentar, scancode 766) e `KEYCODE_BUTTON_6` (diminuir, 765),
   teclas globais que o `com.realtek.tv.settings` transforma em passos de volume.

O aparelho de teste conseguiu o botão funcionando com mudanças locais no launcher que faziam o mesmo que 1 e 2 por outros meios, mais
uma repetição de volume dentro do serviço para 3. As opções incorporadas `handle_view_inputs` e `restore_key_services` **não** foram
executadas neste aparelho, então trate esta seção como um ponto de partida. Instale com o serviço ligado:

```bash
TV_HOST=<tv ip> INPUT_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1 STOCK_LAUNCHER=com.zeasn.rca.toptech launcher/build-and-install.sh
```

## Outras peculiaridades do firmware

- **O ES File Explorer perde os dados a cada pressionamento de Início.** O código de serviços do sistema neste build
  (`/system/framework/oat/arm/services.vdex`) contém a string `com.estrongs.android.pop`, e o log mostra
  `ActivityManager: Force stopping com.estrongs.android.pop ...: clear data` entre as linhas
  `HOME44444444` / `HOME5555555555` do próprio firmware. Nada nesta pasta causa isso.
- As Configurações não têm tela de Acessibilidade.

## Desfazer tudo

```bash
TV_HOST=<tv ip> tools/restore.sh examples/rca-rc50a21s-4ksm/debloat.txt com.zeasn.rca.toptech
```
