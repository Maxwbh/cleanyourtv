> Tradução para o português do Brasil de [examples/noblex-dr55x9500/README.md](../../../../examples/noblex-dr55x9500/README.md). Em caso de divergência, prevalece a página em inglês.

# Noblex DR55X9500 (Skyworth SW6H, tela inicial da Google TV)

Um aparelho QLED 4K de 55" para a Argentina fabricado pela Skyworth: `ro.product.model` "Smart TV 4K", produto
`SW6H_Noblex_NF`, dispositivo e placa `SW6H`, MediaTek `m7332`, Android TV 11 (API 30) com a tela inicial da
Google TV (`com.google.android.apps.tv.launcherx`), firmware `RTT2.220103.001`. A placa e o firmware coincidem
com `examples/prismplus-p4ka-sw6h/debloat.txt`, de onde esta lista partiu.

## A lista

A lista de debloat desativa 22 pacotes em cinco lotes, com uma captura de tela do Início depois de cada um; o
launcherx e o setupwraith vêm na troca de Início. Nada foi reativado. Três reinicializações depois,
`pm list packages -d` estava inalterado: diferentemente da unidade PRISM+, este firmware não trouxe o launcherx
de volta na inicialização.

## setupwraith e o Wi-Fi

`dumpsys wifi | grep -o 'cname=[^ ]*'` mostrou que a rede salva pertencia a
`com.google.android.tungsten.setupwraith`. Esquecer e reconectar a rede nas Configurações a passou para
`com.android.tv.settings`, mas duas redes mais antigas salvas durante a primeira configuração ainda pertenciam
ao setupwraith, então o `tools/disable.sh` continuou recusando. Depois que essas também foram esquecidas
(`cmd wifi forget-network <id>`), o setupwraith foi desativado sem nenhuma opção de forçar e a TV continuou no
Wi-Fi. O Chromecast (transmissão de aba e de tela pelo Chrome) continuou funcionando com o setupwraith
desativado.

## Botões do controle

Lidos no controle real com uma linha de log temporária no assistente de teclas do launcher (tela inicial); o
`getevent` informa a maioria deles como `KEY_UNKNOWN` (scancode 240, compartilhado) e o window manager registra
só alguns deles, portanto identifique pelo keycode, não pelo scancode:

| Botão | keyCode | Uso HID | Com o launcherx desativado |
|---|---|---|---|
| Engrenagem (configurações) | 83 | 0x0c009f | sem função |
| Perfil (ícone de pessoa) | 288 | 0x0c0229 | sem função (seletor de perfil do launcherx) |
| Apps (quarto botão da fileira de apps) | 284 | 0x0c01a2 | sem função |
| Input | 178 | 0x0c01bb | funciona (seletor de entrada `com.smartdevice.dailyshortcut`) |
| Netflix | 191 | 0x0c00a9 | funciona |
| Prime Video | 409 | 0x0c00d6 | funciona |
| YouTube | 291 | 0x0c00ab | funciona |

O `config.json` daqui define a engrenagem (`settings_key_keycodes` `[83]`), o que exige `HOME_KEY_SERVICE=1` no
`launcher/build-and-install.sh`. O aparelho testado também remapeou as outras com `app_keys` e
`INPUT_KEY_SERVICE=1`: `284:input:com.mediatek.tvinput/.hdmi.HDMIInputService/HW5` (HDMI 2), `288` e
`191`/`409` para outros apps, e `178:com.gathin.tvhome/.InputsRequestActivity` com `handle_view_inputs` true
para o menu Inputs do launcher, mantendo o seletor do fabricante em
`hold:178:com.smartdevice.dailyshortcut/.ui.MainActivity`. O seletor de perfil fica dentro do launcherx e não
pode ser alcançado com ele desativado: a página de conta nas configurações da TV fica presa em um indicador de
carregamento sem ele.

**O custo:** com qualquer um dos assistentes vinculado, uma tecla de volume mantida pressionada avança um passo
por toque, o compromisso descrito em `docs/devices/tcl-55p71b-g09-key-repeat.md`. O `consume_volume_keys` não
ajuda aqui: o assistente nunca recebeu as teclas de volume. O proprietário preferiu manter os botões.

## HDMI

Quatro entradas HDMI, todas com CEC; apenas a HDMI 1 tem ARC. Ids de entrada: HDMI 1-4 são `HW4`-`HW7` em
`com.mediatek.tvinput/.hdmi.HDMIInputService`. O firmware não informa quais portas são HDMI 2.0 ou 2.1; há
uma única configuração global de EDID (`tv_input_hdmi_edid_version`).

## Energia

`persist.sys.fast_standby` é 1 de fábrica: o botão liga/desliga apenas suspende. O proprietário desligou a
opção de início rápido ("Inicio rápido") nas Configurações para ter um desligamento de verdade. Depois de cada
reinicialização, o aparelho subiu direto neste launcher com os assistentes de teclas vinculados.
