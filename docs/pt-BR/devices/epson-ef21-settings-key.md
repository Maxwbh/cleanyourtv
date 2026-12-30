> Tradução para o português do Brasil de [docs/devices/epson-ef21-settings-key.md](../../devices/epson-ef21-settings-key.md). Em caso de divergência, prevalece a página em inglês.

# Epson EF-21: a tecla Settings (engrenagem) do controle sem um assistente que filtra teclas, por IR

Um relato de um dono, de 2026-11-19, sobre a unidade em [`examples/epson-ef21/`](../../../examples/epson-ef21/README.md).
Não é uma opção do launcher. Ele aplica a sobreposição de layout de teclado da
[nota sobre a tecla Settings do VH22](sony-bravia-4k-vh22-settings-key.md), com o passo do Android 14 da
[nota do AE2](sony-bravia-4k-ae2-eu-remote-keys.md), a uma placa SDMC e a um controle **IR**, que as notas
anteriores não tinham testado.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Fabricante | `Epson` (placa feita pela SDMC) |
| Product / device | `HB35` / `himalaya`, MediaTek m7332 |
| Android / API | `14` / `34` |
| Build do firmware | `UKNV.260904.001` |
| Controle | `MStar Smart TV IR Receiver`, vendor `3697`, product `0001`, bus `0x0018` (IR), `Classes: KEYBOARD \| DPAD` |
| Arquivos de teclas | `/vendor/usr/keylayout/Vendor_3697_Product_0001.kl`, `/system/usr/keychars/Generic.kcm` |

O launcher é o CleanYourTV compilado da `main` depois da v3.5.0, como Home. O `launcherx` e o `setupwraith`
estão desativados e nenhum serviço de acessibilidade está vinculado.

## O problema

Com o `launcherx` desativado, a tecla de engrenagem não faz nada, na tela inicial e nos apps. Ela chega ao
driver IR como scancode 249 (`0x00f9`):

```text
/dev/input/event1: EV_KEY       00f9                 DOWN
[GLUE][IR]u8KeyCode: 0x00f9 , u8KeyState: 0x0
```

`Vendor_3697_Product_0001.kl` não tem linha `key 249` (nem nenhum outro `.kl` da unidade), então o Android não
a transforma em nenhum keycode. O logcat mostra só as linhas do driver IR acima; nenhum serviço e nenhuma
activity reagem. Não foi rastreado como a configuração original respondia à tecla antes do debloat.

O que não ajudou, ou custou caro demais:

- `settings_key_scancodes` 249 com `HOME_KEY_SERVICE=1` é a correção documentada, mas nesta placa um
  assistente que filtra teclas vinculado descarta as repetições de tecla mantida pressionada (segurar o Volume
  move um passo por toque), como no [BenQ GV32](../../../examples/benq-gv32/README.md), que tem a mesma placa.
- O caminho de redirecionamento do launcherx do BenQ GV32 (launcherx ativado, a tela inicial dele mandada de
  volta para este launcher, o assistente ligado sem filtrar teclas) não trouxe a engrenagem de volta nem
  manteve a rampa aqui: sem keycode não há nada para o launcherx responder. Foi desfeito.

## A sobreposição

A mesma ideia da nota do VH22: um layout do tipo `OVERLAY` muda só as teclas que ele nomeia. O scancode 249
vira `CALENDAR`, o Android inicia `MAIN` + `APP_CALENDAR`, e uma pequena activity responde abrindo
Configurações.

```text
type OVERLAY
map key 249 CALENDAR
```

A linha `map key` funciona embora o `.kl` do vendor não tenha linha para 249. Não há linha de HID usage: o
receptor IR não envia nenhum valor `MSC_SCAN`. Antes de instalar qualquer coisa, nada na unidade reivindicava
a categoria (`cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.APP_CALENDAR`
mostrava `No activities found`), e `android.settings.SETTINGS` resolvia para
`com.android.tv.settings/.MainSettings`.

O app provedor tem os dois componentes que a nota do VH22 lista e nenhuma permissão: um receiver para
`android.hardware.input.action.QUERY_KEYBOARD_LAYOUTS` com metadados `KEYBOARD_LAYOUTS` apontando para o
layout, e uma activity `Theme.NoDisplay` para `MAIN` + `DEFAULT` + `APP_CALENDAR` que inicia
`Settings.ACTION_SETTINGS` e termina. Ele foi compilado direto com o build-tools 34 (`aapt2`, `d8`,
`apksigner`), sem Gradle.

## Selecionando

Como no AE2 (Android 14), a seleção legada só tem efeito com a flag da nova interface de teclado desligada:

```sh
TV_HOST=<tv ip> tools/tv.py 'settings put global settings_new_keyboard_ui false'
```

A flag não estava definida (`null`) antes. Depois, como `shell` através do `app_process`, um pequeno dex chama
`addKeyboardLayoutForInputDevice` e `setCurrentKeyboardLayoutForInputDevice` com o
`InputDeviceIdentifier` do controle (o descriptor vindo de `dumpsys input`, vendor `0x3697`, product `0x0001`)
e o id do layout `<provider package>/<provider package>.<LayoutsReceiver>/<layout name>`.
`getCurrentKeyboardLayoutForInputDevice` retornava `null` antes e o id do layout depois.

O receptor IR é um dispositivo de entrada desde o boot, então a pegadinha do Bluetooth da nota do VH22
(apertar uma tecla primeiro) não se aplica.

## O que o dono verificou

No controle IR físico, com o `launcherx` desativado e nenhum serviço de acessibilidade vinculado:

- A engrenagem abre Configurações a partir da tela inicial e de um app.
- O Volume mantido pressionado continua subindo em rampa.
- Depois de uma espera e um despertar, e depois de reiniciar pelas Configurações, a engrenagem continuou
  abrindo Configurações e o id do layout continuou sendo lido de volta.

Não verificado: uma atualização de firmware.

## O que isto não resolve

- Só o scancode 249 muda. A tecla de configurações do projetor no controle, que abre o menu da própria Epson,
  nunca foi afetada e fica como está.
- Isto reserva a categoria Calendar: um app de calendário instalado depois disputaria a tecla, e o Android
  mostraria um seletor.
- O app provedor e o dex são compilados a partir do código-fonte pelo dono; nada é distribuído aqui.

Desfazer: `removeKeyboardLayoutForInputDevice` com os mesmos argumentos, depois
`TV_HOST=<tv ip> tools/tv.py 'settings delete global settings_new_keyboard_ui'`, depois desinstale o app
provedor.

Este relato omite endereços de rede, números de série, Android IDs, descriptors de dispositivos e dados de conta.
