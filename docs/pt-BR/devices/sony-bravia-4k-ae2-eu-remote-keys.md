> Tradução para o português do Brasil de [docs/devices/sony-bravia-4k-ae2-eu-remote-keys.md](../../devices/sony-bravia-4k-ae2-eu-remote-keys.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA 4K AE2 (UE, Android 14): os botões Configurações e de apps sem o launcherx, e um volume mantido pressionado que continua subindo

Um relato de dono, de 2026-10-28, com a leitura de cada botão do controle físico. Não é uma lista de debloat
nem uma opção do launcher (tela inicial). Ele amplia a nota de Android 12 da VH22
([sony-bravia-4k-vh22-settings-key.md](sony-bravia-4k-vh22-settings-key.md), [#1680](https://github.com/Gathin23/cleanyourtv/issues/1680))
de duas formas: cobre os cinco botões de apps do controle, além de Configurações, e registra o que muda no
**Android 14**, onde o passo de seleção daquela nota silenciosamente não faz nada.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Fabricante | `Sony` |
| Modelo Android | `BRAVIA 4K AE2` (vendida como BRAVIA 8) |
| Device | `BRAVIA_AE2` (firmware UE) |
| Android / API | `14` / `34` |
| Build do firmware | `BRAVIA_AE2_EU-user 14 UKN4.250422.001 603100 release-keys` |
| Controle remoto | `SONY TV VRC 001`, vendor `054c`, product `0x0eae` (Bluetooth), `KeyboardType: 1` no `dumpsys input` |

O launcher é o CleanYourTV v3.1 como Home. `launcherx` e `setupwraith` estão desativados, nenhum serviço de
acessibilidade está vinculado, e o `setupwraith` não era dono da rede Wi-Fi salva (`cname=android.uid.system`).

## O problema

Com o `launcherx` desativado, o botão Configurações do controle e os botões Netflix, YouTube, Prime Video,
Disney+ e Crunchyroll não fazem nada. Um assistente de teclas (`HomeKeyService` ou `InputKeyService`) os traz
de volta, mas, como na VH22 e nos aparelhos da
[seção sobre repetição de tecla](../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir),
manter Volume pressionado passa a avançar um passo por toque. Manter o `launcherx` ativado com
`stock_home_redirect` também funciona ([as notas da VU3](../../../examples/sony-bravia-vu3/README.md)), mas
deixa o launcher original rodando.

Por que eles morrem, a partir da descompilação do `SonySystemService.apk` (puxado da TV, lido com a
ferramenta REA):

- Os cinco botões de apps chegam como teclas globais `KEYCODE_VIDEO_APP_*` / `KEYCODE_BUTTON_8` e vão para
  `com.sony.dtv.sonysystemservice.remotekey.GlobalKeyReceiver` (o `dumpsys window policy` lista o
  mapeamento). O `GlobalKey.handleGlobalKey` então monta a abertura e, em um build Google TV (`hasAmati()`),
  a envia apenas como broadcast para o `com.google.android.apps.tv.launcherx`
  (`GlobalButtonLaunch_Receiver`). Com o `launcherx` desativado, nada o recebe e nada é registrado como
  falha.
- O botão Configurações nem é uma tecla normal: o Android inicia
  `android.app.action.TOGGLE_NOTIFICATION_HANDLER_PANEL` para `launcherx/.dashboard.DashboardHandler`.

## Códigos dos botões neste controle

Lidos do `logcat` (`DefaultMenuUiController: requestClose ... scanCode=`) e do
`getevent -lt /dev/input/event6` enquanto cada botão era pressionado:

| Botão | Scancode | HID usage |
|---|---|---|
| Configurações | 646 | `0x000c0586` |
| Netflix | 583 | `0x000c0547` |
| YouTube | 485 | |
| Prime Video | 490 | |
| Disney+ | 491 | |
| Crunchyroll | 507 | |

Descarregue o `getevent` linha a linha ao gravá-lo em um arquivo
(`... | while read l; do echo "$l" >> file; done`): um `> file` simples ficava vazio quando o `timeout` o
encerrava.

## O overlay

Mesma ideia da nota da VH22: o Android permite que um app forneça layouts de teclado extras, e um layout do
tipo `OVERLAY` muda apenas as teclas que ele nomeia. Seis teclas de apps do Android não usadas levam os seis
botões:

```text
type OVERLAY
map key 646 CALENDAR
map key usage 0x000c0586 CALENDAR
map key 583 CALCULATOR
map key usage 0x000c0547 CALCULATOR
map key 485 CONTACTS
map key 490 ENVELOPE
map key 491 MUSIC
map key 507 EXPLORER
```

O Android transforma essas teclas em `ACTION_MAIN` com a `CATEGORY_APP_CALENDAR`, `APP_CALCULATOR`,
`APP_CONTACTS`, `APP_EMAIL`, `APP_MUSIC` e `APP_BROWSER` correspondente. Verifique primeiro que nada na TV as
reivindica (`cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.APP_CALENDAR`):
aqui todas as seis estavam livres, e `APP_GALLERY` não. O app provedor não precisa de permissões:

- um receiver para `android.hardware.input.action.QUERY_KEYBOARD_LAYOUTS` com o metadata `KEYBOARD_LAYOUTS`
  apontando para um arquivo XML que lista o layout acima;
- uma activity `Theme.NoDisplay` com seis entradas `activity-alias`, cada uma com `MAIN` + `DEFAULT` + uma
  das categorias. Ela lê a categoria de `getIntent().getSelector()` e então abre `Settings.ACTION_SETTINGS` ou
  o intent de abertura do app (`getLeanbackLaunchIntentForPackage`). No Android 11 e mais novos, precisa de
  uma entrada `<queries>` para cada pacote de destino.

Pressionar um botão registra `START u0 {... cmp=<provider>/.KeyCalculator sel=... APP_CALCULATOR}` seguido do
`START` do próprio app, e nenhuma linha `GlobalKey.handleGlobalKey` do serviço da Sony.

## O que muda no Android 14

A nota da VH22 seleciona o layout com `addKeyboardLayoutForInputDevice` e
`setCurrentKeyboardLayoutForInputDevice` por meio do `app_process`. Neste build Android 14, as duas chamadas
retornam sem erro, o layout é listado por `getKeyboardLayouts()` e nada acontece:
`getCurrentKeyboardLayoutForInputDevice` lê de volta `null`, `getEnabledKeyboardLayoutsForInputDevice` é `[]`
e o `dumpsys input` mostra `KeyboardLayoutInfo: <not set>`.

`com.android.server.input.KeyboardLayoutManager` (descompilado de `/system/framework/services.jar`) explica
isso:

- `setCurrentKeyboardLayoutForInputDevice` registra "API not supported" e retorna enquanto
  `FeatureFlagUtils.isEnabled(context, "settings_new_keyboard_ui")` é true, que é o padrão.
- O novo `setKeyboardLayoutForInputDevice` (por método de entrada e subtipo) até armazena um valor, mas
  `getKeyboardLayoutForInputDeviceInternal` retorna `null` para um dispositivo que não é `isFullKeyboard()`.
  O controle informa `KeyboardType: 1` (não alfabético), então nenhum overlay é aplicado a ele.
- `getKeyboardLayoutOverlay` com a flag desligada vai direto para o legado
  `getCurrentKeyboardLayoutForInputDevice`, sem verificação de tipo de teclado. É por isso que a receita do
  Android 12 funciona ali.

Então a ordem que funcionou neste aparelho foi:

```sh
tools/tv.py 'settings put global settings_new_keyboard_ui false'
# then the VH22 note's two calls: addKeyboardLayoutForInputDevice, then setCurrentKeyboardLayoutForInputDevice,
# with InputDeviceIdentifier(descriptor, 0x054c, 0x0eae) and the layout id
# <provider package>/<provider package>.<LayoutsReceiver>/<layout name>
```

Leia de volta com `getCurrentKeyboardLayoutForInputDevice` pelo mesmo auxiliar `app_process`: agora ele deve
imprimir o id do layout em vez de `null`.

`settings_new_keyboard_ui` é uma substituição global de feature flag; a flag não estava definida
(`settings get global ...` imprimia `null`) antes. Desfazer: `settings delete global settings_new_keyboard_ui`
e depois a remoção do layout abaixo. Ela muda como o Android trata layouts de teclado físico para todos os
dispositivos, o que, em uma TV cujo único dispositivo parecido com teclado é o controle remoto, não faz
diferença visível.

O descriptor passado para `InputDeviceIdentifier` vem do `dumpsys input` (`Descriptor:` do controle). É um
identificador do aparelho, por isso não é impresso aqui.

## O que o dono verificou

No controle físico, com o `launcherx` desativado e nenhum serviço de acessibilidade vinculado:

- Configurações abriu a partir da tela inicial. Netflix, YouTube, Prime Video, Disney+ e Crunchyroll abriram
  cada um o seu app.
- Início funcionou, e Volume mantido pressionado continuou subindo.
- Com o `launcherx` ainda ativado, os mesmos toques seguiam este caminho, não o da Sony.

Depois de reiniciar a TV, os mesmos seis botões continuaram funcionando, então o layout e a substituição da
flag sobrevivem a um reinício.

Não verificado: espera/despertar, um controle pareado novamente ou uma atualização de firmware.

## O que isso não resolve

- Só mudam as teclas nomeadas no overlay. O botão de entrada (scancode 563 na VH22) foi deixado como estava e
  ainda abre o overlay da própria Sony; a pílula Inputs do launcher cobre as entradas.
- Ele reserva seis categorias de apps do Android: um app real de calendário, calculadora, contatos, e-mail,
  música ou navegador competiria pelas teclas, e o Android mostraria um seletor.
- O layout é selecionado por dispositivo de entrada. Um controle novo ou pareado novamente precisa da seleção
  de novo, depois de um toque em uma tecla dele, porque o controle Bluetooth não é um dispositivo de entrada
  antes disso.
- O app provedor e o auxiliar `app_process` são compilados a partir do código-fonte pelo dono; nada é
  distribuído aqui.

Desfazer: `removeKeyboardLayoutForInputDevice` com os mesmos argumentos, desinstale o app provedor e apague a
substituição de flag acima.

Este relato omite endereços de rede, números de série, IDs Android, descriptors de dispositivo e detalhes de
conta.
