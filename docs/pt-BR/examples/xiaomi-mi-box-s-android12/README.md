> Tradução para o português do Brasil de [examples/xiaomi-mi-box-s-android12/README.md](../../../../examples/xiaomi-mi-box-s-android12/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi Box S (MIBOX4), Android TV 12

O mesmo box de [`xiaomi-mi-box-s`](../../../../examples/xiaomi-mi-box-s/) depois da atualização Android 12 da Xiaomi: build
`Xiaomi/oneday/oneday:12/STTC.230106.001/4560:user/release-keys`, patch de segurança 2023-09-05, SDK 31, 2 GB de RAM,
1920x1080. Em uso diário pela família desde 2026-10-22, com um launcher personalizado como Início e os pacotes de
[`debloat.txt`](../../../../examples/xiaomi-mi-box-s-android12/debloat.txt) desativados.

## O controle

O controle Bluetooth que vem junto, como o Android 12 o vê (`dumpsys input`):

| | |
|---|---|
| Nome | `Xiaomi RC` |
| Barramento | Bluetooth HID (`bus=0x0005`) |
| Fabricante / produto | `0x2717` / `0x32b9` |
| Layout de teclas | `/vendor/usr/keylayout/Vendor_2717_Product_32b9.kl` (com um `.idc` correspondente) |
| Classes | teclado, D-pad, cursor, microfone |

O pareamento é mantido por `com.google.android.tv.remote.service` (ele procura o nome `Xiaomi RC`), então deixe esse
pacote ativado. O HDMI-CEC do controle da própria TV chega como um dispositivo separado (`cec_input`).

Os botões, segundo o `.kl` neste build:

| Botão | Scancode | Tecla Android | Notas |
|---|---|---|---|
| Power | 116 | `POWER` | |
| D-pad, OK | 103/108/105/106, 28 e 353 | `DPAD_*`, `DPAD_CENTER` | |
| Voltar | 158 (também 173, 174) | `BACK` | |
| Home | 172 (também 102) | `HOME` | |
| ☰ (menu) | 127, 139 | `MENU` | Verificado com o controle real: chega ao app na frente, então um launcher pode usá-la. |
| Apps | 580 (também 216) | `ALL_APPS` | Como no Android 9: o Android entrega a `com.android.tv.settings`, que a ignora. Em uma segunda unidade o log mostra `START u0 {act=android.intent.action.ALL_APPS pkg=com.android.tv.settings}` a cada pressionamento, e nem uma atividade nem um receiver do build responde a essa ação. |
| Mic | 582 (também 144) | `ASSIST` | Verificado com o controle real: vai para quem detiver a função Assistant (Google Assistant por padrão), por meio do serviço do controle, não para o app na frente. Um launcher que detenha a função a recebe. |
| Volume +/− | 115, 114 | `VOLUME_UP`, `VOLUME_DOWN` | O SystemUI da Xiaomi desenha a própria pílula de volume à direita; ela não pode ser ocultada sem root. |
| Netflix | 393, 240, 416 | `BUTTON_6` | Mudou em relação ao Android 9, onde 393 era `NETFLIX`. Verificado com o controle real em uma segunda unidade: `getevent` mostra `KEY_VIDEO` (393), e o `GlobalKeyReceiver` de `com.xiaomi.android.tvsetup.partnercustomizer` (uma tecla global em `dumpsys window policy`) inicia a Netflix com `com.netflix.action.NETFLIX_KEY_START`. |
| Prime Video | veja a nota | `BUTTON_7` (194) | Verificado com o controle real em uma segunda unidade: `getevent` mostra `KEY_YELLOW` (398, usage `0x000c006c`), mas o framework informa o scan code 400 para ela. O mesmo receiver envia `com.amazon.amazonvideo.livingroom.AMAZON_BUTTON` ao Prime Video, então com o Prime Video desativado o botão não faz nada. Em `app_keys` é `scan:400`; `scan:398` nunca casa. |

Para ver um pressionamento você mesmo: `TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'getevent -lt'` e depois
pressione o botão. O `getevent` imprime o código do kernel, que nem sempre é o scan code que o Android informa (Prime
Video acima); o gerenciador de janelas registra o key code do Android de cada pressionamento em nível de debug neste
build: `tools/tv.py 'logcat -v time -s WindowManager:D'` imprime `interceptKeyTi keyCode=194 down=true repeatCount=0`.

## Botões do controle com um assistente de teclas: a rampa de volume

Uma segunda unidade com o mesmo build, com este launcher como Início e `com.google.android.tvlauncher` desativado
(2026-11-05), mediu neste box a contrapartida descrita em
[`tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md):

- Com o `HomeKeyService` vinculado e `app_keys` definido como `scan:400:com.google.android.youtube.tv` e
  `scan:580:library`, o Prime Video abriu o YouTube e Apps abriu a App library, a partir da tela Início e de dentro da
  Netflix. Um Volume Up mantido pressionado passou então a mover um passo por pressionamento: um
  `adjustStreamVolume` no log em um pressionamento de 4.6 s.
- `"consume_volume_keys": true` não trouxe a rampa de volta. O log ainda mostrava o `interceptKeyTq keycode=24` do
  gerenciador de janelas e o `AudioService` mudando o volume uma vez por pressionamento, e nenhum ajuste vindo da
  repetição do próprio launcher, então o assistente não parecia receber as teclas de volume: o resultado G08 naquela
  nota.
- Sem nenhum serviço vinculado (`enabled_accessibility_services` vazio, `accessibility_enabled 0`), uma tecla
  mantida voltou a repetir (55 eventos de tecla repetidos em uma captura), e o dono confirmou a rampa no controle
  real.
- As duas coisas ao mesmo tempo funcionaram com um leitor de log como o de
  [`tcl-g10-app-keys.md`](../../devices/tcl-g10-app-keys.md): um serviço de acessibilidade que não pede
  filtragem de teclas (vinculado com `capabilities=0`), `READ_LOGS` concedido pelo ADB e o app op
  `SYSTEM_ALERT_WINDOW` permitido, lendo `logcat -s WindowManager:D` em busca de
  `interceptKeyTi keyCode=194 down=true repeatCount=0` (e 284 para Apps). Ele abriu o YouTube de dentro de outros
  apps, a rampa de volume permaneceu, e voltou sozinho após reiniciar. Esse app não está neste repositório.
  Como nada é consumido, o receiver da Xiaomi ainda envia o intent dele ao Prime Video desativado, o que não
  inicia nada.

## O que difere da lista do Android 9

- O Android 12 não tem a proteção de tela Backdrop; a da Xiaomi é `com.mitv.dream`. Defina `screensaver_components`
  com outro dream (o relógio do launcher, ou `com.android.dreams.basic/.Colors`) antes de desativá-la.
  Uma segunda unidade com o mesmo build tinha sim o `com.google.android.backdrop` instalado, e
  `screensaver_components` já apontava para `com.google.android.backdrop/.Backdrop`: leia a configuração primeiro,
  pois então o `com.mitv.dream` pode sair sem mexer nela.
- O atualizador de firmware (`com.xiaomi.mitv.updateservice`) e o auxiliar de download dele estão comentados na lista,
  como o upstream prefere. Esta unidade tem os dois desativados por escolha da família.
- O analytics da Mi e o uploader de estatísticas da Xiaomi foram removidos para o usuário 0 nesta unidade antes de a
  lista existir; a lista os desativa em vez disso, o que o `tools/restore.sh` consegue desfazer.
