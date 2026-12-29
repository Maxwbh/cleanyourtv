> Tradução para o português do Brasil de [docs/devices/sony-bravia-4k-vh2-remote-keys.md](../../devices/sony-bravia-4k-vh2-remote-keys.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA 4K VH2 (XR-55X90JK, América Latina): botões Apps, Ajuda e Áudio depois do debloat

Este é um relato de proprietário de 2026-10-31 sobre a sétima unidade em
[`examples/sony-bravia-4k-vh2/`](../../../examples/sony-bravia-4k-vh2/debloat.txt). Não é uma opção do launcher
deste projeto. Ele registra o que os botões Apps e Áudio do controle fazem depois que o launcherx é
desativado, e o overlay de layout de teclado que devolveu uma função ao Apps sem um assistente que filtre
teclas. Um acompanhamento de 2026-11-06 acrescenta o botão Ajuda, que o mesmo overlay trouxe de volta.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Fabricante | `Sony` |
| Modelo Android | `BRAVIA 4K VH2` |
| Produto | `BRAVIA_VH2_SA` (firmware da América Latina), modelo comercial XR-55X90JK |
| Android / API | `12` / `31` |
| Fingerprint | `Sony/BRAVIA_VH2_SA/BRAVIA_VH2:12/STT2.230505.001.S136/682241:user/release-keys` (Ajuda: `S158/682461`, após uma atualização de firmware) |
| Controle | `SONY TV VRC 001`, vendor `054c`, product `0x0d8d` (Bluetooth) |
| Home | o launcher do próprio proprietário (não o deste repositório); launcherx e setupwraith desativados |

## Botão Apps: ALL_APPS não vai a lugar nenhum

A tecla Apps chega como `KEY_APPSELECT`, scan code 580, HID usage `0x000c0544`, e o layout de teclas do
controle a mapeia para `ALL_APPS`. O Android envia isso apenas para a tela Início da imagem de sistema, que com o
launcherx desativado é `com.android.tv.settings`, e nada responde. Logcat a cada toque:

```text
START u0 {act=android.intent.action.ALL_APPS pkg=com.android.tv.settings} from uid 1000
```

A mesma regressão é descrita para o [KD-65A8F](sony-kd-65a8f-tw.md). Aqui ela foi corrigida com o overlay da
[nota sobre a tecla Settings do VH22](sony-bravia-4k-vh22-settings-key.md), aplicado à tecla Apps:

```text
type OVERLAY
map key 580 CALCULATOR
```

O launcher do proprietário fornece o layout (um receiver `QUERY_KEYBOARD_LAYOUTS`) e responde a
`MAIN` + `APP_CALCULATOR` com um activity alias que abre a lista de apps dele. O layout foi selecionado para o
controle como `shell` por meio de `app_process`, com `InputManager.setCurrentKeyboardLayoutForInputDevice`.
`cmd package resolve-activity ... -c android.intent.category.APP_CALCULATOR` não encontrou nenhum
manipulador antes e apenas esse alias depois. No controle físico, o proprietário confirmou:

- Apps abre a lista a partir da tela Início e do YouTube; pressioná-lo de novo no launcher a fecha.
- O volume mantido pressionado ainda sobe progressivamente (nenhum serviço de acessibilidade está envolvido).
- Após um reinício, `getCurrentKeyboardLayoutForInputDevice` ainda indicava o layout e o Apps continuava
  funcionando.

**Armadilha:** a forma por HID usage é `map key usage 0x000c0544 CALCULATOR`. Uma primeira tentativa escrita
como `map usage 0x0c0544 CALCULATOR` (sem `key`) fez o Android descartar o overlay inteiro, então o Apps
continuou enviando `ALL_APPS`, e o único rastro é uma linha no logcat no momento em que o layout é
selecionado:

```text
E KeyCharacterMap: <package>/<package>.<Receiver>/<layout>:8: Expected keyword after 'map', got 'usage'.
```

`dumpsys input` continua citando o `.kcm` do fabricante de qualquer forma, então ele não permite saber se um
overlay está ativo. Só a linha por scan code bastou neste controle.

## Botão Ajuda: uma tecla global da Sony para um app desativado

A tecla Ajuda chega como `KEY_HELP`, scan code 138, HID usage `0x000c0095`, e o Android a transforma em
`KEYCODE_HELP` (259). Ela nunca chega a um app: a tabela de teclas globais da Sony
(`dumpsys window policy`) a entrega ao app de suporte,

```text
KEYCODE_HELP=com.sony.dtv.customersupport/com.sony.dtv.customersupport.CustomerSupportReceiver,dispatchWhenNonInteractive=false
```

e a lista VH2 desativa `com.sony.dtv.customersupport` (junto com `smarthelp` e `helpguidecontents`), então
cada toque é engolido e nada abre. Logcat a cada toque:

```text
D GlobalKeyManager: handleGlobalKey keyCode=259 actionO:com.android.server.policy.GlobalKeyManager$GlobalKeyAction@...
D GlobalKeyManager: package=com.sony.dtv.customersupport action=0
```

Mais uma linha no mesmo overlay dá a ela uma função:

```text
type OVERLAY
map key 580 CALCULATOR
map key 138 CALENDAR
```

`KEYCODE_CALENDAR` (208) não está na tabela da Sony neste build, então o `GlobalKeyManager` registra
`handleGlobalKey keyCode=208 actionO:null` e a deixa passar, e o Android inicia `MAIN` + `APP_CALENDAR`.
Nada respondia a essa categoria antes (`cmd package query-activities -a android.intent.action.MAIN -c
android.intent.category.APP_CALENDAR`; `APP_CONTACTS` também estava livre). O app de ajuda do próprio
proprietário responde a ela. Com `getevent` e logcat rodando, e confirmado pelo proprietário no controle
físico:

- Ajuda o abre a partir da tela Início, do YouTube e sobre a TV ao vivo (`com.sony.dtv.tvx`); Voltar retorna ao
  sintonizador, sem nenhuma falha.
- Apps ainda abre a lista de apps, e o volume mantido pressionado ainda sobe progressivamente (nenhum serviço
  de acessibilidade, `InputFilterEnabled: false`).
- Após um reinício, Ajuda, Apps e a subida de volume se comportaram da mesma forma.

A [nota sobre a tecla Settings do VH22](sony-bravia-4k-vh22-settings-key.md) mapeia a tecla de engrenagem
para `CALENDAR`. Uma TV que queira as duas teclas precisa de outra categoria livre para uma delas, como
`CONTACTS`. Não se tentou reativar o `customersupport` para recuperar a tela de Ajuda da própria Sony.

## Botão Áudio: o app do sintonizador trava

`KEYCODE_MEDIA_AUDIO_TRACK` (222) não faz nada na tela inicial nem nos apps testados. Ao assistir TV, ele
fecha o app de sintonizador da Sony (`com.sony.dtv.tvx`, versão `14.1.12-S`), o que dá a impressão de que o
botão foi para a Home. O TVX recebe a tecla, pede à entrada de TV as faixas de áudio (uma faixa aqui) e então
trava enquanto monta a caixa de diálogo de faixas:

```text
FATAL EXCEPTION: main
Process: com.sony.dtv.tvx
java.lang.NullPointerException: Attempt to invoke virtual method 'void android.view.View.setVisibility(int)' on a null object reference
    at com.sony.dtv.tvx.tvplayer.common.dialog.DialogListAdapter.getView(DialogListAdapter.java:147)
```

`com.sony.dtv.tvx` tem um overlay, `com.sony.dtv.tvx.overlay.sortui`, e ele está ativado. Reativar os dois
pacotes desativados cujo `dumpsys` menciona o TVX e que mudam o comportamento da TV, `b2b.hotelmode` e
`b2b.rs232csupport`, não impediu o travamento. O restante da lista não foi restaurado para testar isso, então
isto não prova que uma TV de fábrica trave da mesma forma. Nenhuma solução alternativa foi tentada.

## O que não é coberto

- Espera/despertar e um controle pareado de novo ou um segundo controle não foram testados com o overlay. A
  seleção sobreviveu a uma atualização de firmware (S136 para S158): o Apps continuou funcionando depois.
- O layout é selecionado apenas para o controle Bluetooth. Pelo receptor IR da TV (`mtkinp_ir_events`), Apps e
  Ajuda não foram testados.
- As categorias Calculator e Calendar ficam reservadas: um app de calculadora ou de calendário disputaria as
  teclas.
- Nada é distribuído aqui: o provider e a etapa de seleção ficam no launcher do próprio proprietário.

Este relato omite endereços de rede, números de série, IDs do Android, endereços MAC e dados de conta.
