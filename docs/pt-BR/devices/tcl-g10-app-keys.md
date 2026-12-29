> Tradução para o português do Brasil de [docs/devices/tcl-g10-app-keys.md](../../devices/tcl-g10-app-keys.md). Em caso de divergência, prevalece a página em inglês.

# TCL C6KS, G10 (Google TV 12): os botões de apps passam pelo launcherx, e um leitor de log os traz de volta mantendo a rampa de volume

Uma unidade, uma sessão em 2026-11-01: TCL C6KS ("Smart TV Pro"), device `G10`, product `G10_4K_GB`, Android 12
(SDK 31), build `STT2.230203.001` (AS14), software `V8-R75PT01-LF1V500`, controle Bluetooth `BT_RC813A_B8`,
com debloat feito com [`examples/tcl-g10-google-tv`](../../../examples/tcl-g10-google-tv/debloat.txt).

## O sintoma

Com o launcherx desativado, os botões Netflix, YouTube, Prime Video e TCL Channel do controle e a engrenagem
não fazem nada, nem no Início nem dentro dos apps. Input, ☰ e Início continuam funcionando. Os assistentes de teclas
do launcher trazem os botões de volta, mas com qualquer assistente que filtre teclas vinculado, uma tecla de
volume mantida pressionada anda um passo por toque, a mesma troca medida em um G09 em
[`tcl-55p71b-g09-key-repeat.md`](tcl-55p71b-g09-key-repeat.md). Quem é dono confirmou isso no controle real aqui
também, só com o `HomeKeyService`.

## Os botões

Lidos do `logcat` (`WindowManager: handleKeyBeforeQueueing ... ACTION_DOWN`) enquanto quem é dono apertava cada
botão no controle real:

| Botão | keyCode | scanCode | Com o launcherx desativado |
|---|---|---|---|
| Netflix | 4062 | 242 | não funciona |
| YouTube | 4065 | 245 | não funciona |
| Prime Video | 4099 | 752 | não funciona |
| TCL Channel | 4020 | 227 | não funciona |
| WeTV | 4142 | 747 | funciona (abre o WeTV) |
| Vidio | 4157 | 743 | não funciona (o Vidio estava desativado) |
| ☰ | 4514 | 139 | funciona |
| Engrenagem | `KEYCODE_NOTIFICATION` (83) | 233 | não funciona |

O botão ☰ aqui é 4514, o código que um controle de 55Q6CS na lista G10 envia para Input, então confira o rótulo
do botão antes de mapear um código pela tabela de outra unidade.

## Para onde vão os toques

Injetado com `input keyevent 4065` sobre as Configurações, launcherx desativado:

```text
I TclPhoneWindowManagerEx: mTclShortCutKeyManager.handleShortCutKey
D WindowManager: handleKeyBeforeDispatching keyCode=4065 disable
```

e nada abre. O único outro rastro é um broadcast para o pacote de análise de dados da TCL, que dispara a cada
tecla (`dumpsys activity broadcasts history`):

```text
Intent { act=tcl.sys.intent.action.USERSTATE_KEYDOWN flg=0x11000010 pkg=com.tcl.ttvs (has extras) }
  extras: Bundle[{keycode=4020, type=IR}]
```

Ele é endereçado a `com.tcl.ttvs`, então nenhum outro app pode recebê-lo.

Com o launcherx ativado de novo, o mesmo 4065 injetado sobre as Configurações abre o YouTube, iniciado a partir
do uid do launcherx. Reativar `com.tcl.partnercustomizer` com o launcherx ainda desativado não abriu. As strings
em `/system/framework/tcl-service.jar` (legível por todos; o `TclShortCutKeyManager` fica ali) citam
`com.google.global_button.ACTION_LAUNCH_APP`,
`com.google.android.apps.tv.launcherx.globalbutton.GlobalButtonLaunch_Receiver` e o
`DeviceModeContentProvider` do launcherx. Isso sugere que a TCL entrega os botões de apps ao receptor de botões
globais do launcherx. Isso foi lido das strings, não de código descompilado. `dumpsys window policy` lista
apenas `KEYCODE_GUIDE`, `KEYCODE_PROFILE_SWITCH` e `KEYCODE_TCL_USB_MENU` como teclas globais do launcherx,
então estes botões não são teclas globais comuns.

## O que não funcionou

- **Manter o launcherx para os botões e tornar o novo launcher o Home.** Os botões funcionam e o volume mantido
  faz a rampa (`key_filter` false, `stock_home_redirect` definido como launcherx), mas um launcherx ativado toma
  o Início, não importa o que `set-home-activity` diga, e o redirecionamento mostra a tela inicial do Google TV por
  um instante a cada toque em Home. Quem é dono rejeitou isso.
- **Desativar só a tela Home do launcherx.** `pm disable-user` e `pm disable` no componente são recusados:
  `SecurityException: Shell cannot change component state for com.google.android.apps.tv.launcherx/...HomeActivity`.
- **Um serviço em primeiro plano que inicia no boot.** Com `APP_AUTO_START` permitido e gravado, o TclAppBoot
  ainda o recusa:
  `[TclAppBoot]:forbid startForeground for ServiceRecord{... KeyService}` com `reason = 'default_borbid'`.
  O registro do serviço sobrevive, mas não como serviço em primeiro plano.

## O que funcionou: um serviço sem filtragem que lê o log de teclas

O `WindowManager` registra em nível debug cada tecla pressionada neste build, real ou injetada, com o launcherx
desativado:

```text
D WindowManager: handleKeyBeforeQueueing event=KeyEvent { action=ACTION_DOWN, keyCode=4065, scanCode=245, ... repeatCount=0, ... }
```

Um pequeno app instalado por sideload lê esse log e abre o app mapeado. Nada é filtrado, então o volume mantido
faz a rampa. Quem é dono conferiu todos os botões e o volume mantido no controle real, e isso sobreviveu a um
reinício. O app não está neste repositório. As partes que importam, para quem for construir um:

- **Um serviço de acessibilidade que não pede filtragem de teclas.** Sem `flagRequestFilterKeyEvents`; `dumpsys
  accessibility` o mostra vinculado com `capabilities=0`. O sistema o vincula de novo após o boot, o que o
  TclAppBoot permitiu onde o serviço em primeiro plano foi recusado. Ele não precisa de eventos de janela
  (somente `typeAnnouncement`).
- **`READ_LOGS`**, concedida por ADB: `pm grant <package> android.permission.READ_LOGS`. Sem ela, o `logcat`
  mostra a um app apenas as próprias linhas. O Android 12 não pediu consentimento aqui.
- **O leitor:** `logcat -v brief -T 1 -s WindowManager:D`, casando com
  `handleKeyBeforeQueueing.*action=ACTION_DOWN, keyCode=([A-Z_0-9]+),.*repeatCount=0,`. Teclas do fabricante
  aparecem como números e as conhecidas como nomes (`KEYCODE_NOTIFICATION` para a engrenagem). `-T 1` começa na
  linha mais recente, então um leitor reiniciado não repete toques antigos.
- **Abrir apps em segundo plano:** `appops set <package> SYSTEM_ALERT_WINDOW allow`, como o
  [`addons/wake-app`](../../../addons/wake-app/build-and-install.sh) faz.
- **`APP_AUTO_START`** permitido e salvo com `appops write-settings`, como para os assistentes do launcher.
- **Ative o serviço alguns segundos depois do `pm install -r`.** Gravado logo após a instalação,
  `enabled_accessibility_services` voltou vazio: o Android descartou o serviço que ainda não estava registrado.

Como nada é consumido, um botão mapeado continua fazendo também o trabalho dele. Isso não custa nada para os
botões que não funcionam, acima. Mapear um que funciona (☰, Input) faria as duas coisas.

A mesma ideia, ler as linhas de teclas do gerenciador de janelas com `READ_LOGS`, foi anotada para um aparelho
BeyondTV em [`tcl-beyondtv-rt2851.md`](tcl-beyondtv-rt2851.md). Esta é a primeira unidade onde ela foi
construída e usada. Uma versão pronta para firmware Hisense, que registra
`interceptKeyTi keyCode=N down=true repeatCount=0` em vez de `handleKeyBeforeQueueing`, é o Remote buttons
(testado em um Hisense 65Q6N, Google TV 12), um projeto cujo repositório foi removido do GitHub desde então. Ele
ainda não interpreta as linhas da TCL.

## Limitações

Uma unidade, um controle, um dia. A abertura acrescenta um pequeno atraso, não medido, mas não percebido por
quem é dono. As linhas de teclas são saída de depuração do gerenciador de janelas da TCL, então uma atualização
de firmware pode removê-las. Se os botões pararem depois de uma atualização, procure primeiro por
`handleKeyBeforeQueueing` em `logcat -s WindowManager:D`.
