> Tradução para o português do Brasil de [examples/tcl-85qm7k-google-tv/README.md](../../../../examples/tcl-85qm7k-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 85QM7K / 75QM7K (G08_4K_US, Android 12)

Notas de dois aparelhos, um 85QM7K e um [75QM7K](#uma-segunda-unidade-75qm7k-no-as101), além do que `debloat.txt` diz.

## O serviço de controle pelo celular e as teclas da TCL

O serviço de controle remoto do Google TV (`com.google.android.tv.remote.service`, portas 6466 e 6467) digita
seus pressionamentos em um dispositivo de entrada virtual, `virtual-remote`, cujo layout de teclas
(`/product/usr/keylayout/virtual-remote.kl`) não tem `MENU`, `INFO`, `GUIDE`, `CHANNEL_UP` nem `SETTINGS`. Um
controle pelo celular que envie essas teclas não obtém nada: `getevent -l` mostra `KEY_MENU`, `KEY_INFO` e
`KEY_EPG` chegando, e o gerenciador de janelas as registra como `KEYCODE_UNKNOWN`. `KEYCODE_TV_INPUT` nem chega
ao aparelho. O direcional, OK, Voltar, Início, volume, mudo, números, teclas de mídia e energia funcionam.

O controle da própria TV também não envia essas teclas aos apps. O gerenciador de janelas da TCL as captura e
abre um painel por conta própria, então um app (um launcher (tela inicial), um complemento de controle pelo
celular) pode abrir os mesmos painéis:

| Tecla do controle | O que o sistema faz | Como abrir a partir de um app |
|---|---|---|
| ☰ (scancode 139, keycode 4514) | Painel de configurações rápidas da TCL | `startService` em `com.android.tv.settings/com.tcl.settings.ShowWindowService`, ação `com.tcl.settings.SHOW_WINDOW`, extra string `Type` = `quicksettings` |
| Input (`KEYCODE_TV_INPUT`) | O painel rápido, aberto na lista de entradas | `startService` em `com.tcl.suspension/.DismissService`, ação `com.tcl.quickpanel.show.window`, extra booleano `openInput` = `true` |

Os dois serviços são exportados sem permissão. Via ADB:
`am startservice -a com.tcl.quickpanel.show.window --ez openInput true -n com.tcl.suspension/.DismissService`.
Um app direcionado ao Android 11 ou posterior precisa de entradas `<package>` para `com.android.tv.settings` e
`com.tcl.suspension` nas `<queries>` do seu manifest, ou a chamada não encontra nada.

O guia que `com.tcl.tv.action.EPG_FVP` abre é o do Freeview Play do Reino Unido e não mostrou nenhum canal neste
aparelho dos EUA. O guia dos EUA só é alcançado pelo tratamento de teclas do próprio app de TV ao vivo.

## Configurações de imagem e som

O modo de imagem, a luz de fundo e o contraste não estão em nenhuma tabela de configurações: ficam atrás de
serviços de sistema privados da TCL (`tcl_tv_display`, `tcl_mode_manager`).
`settings put system tcl_sys_audio_sound_mode` e `settings put system screen_brightness` foram aceitos e não
mudaram nada na TV nem nas Configurações dela, então nenhum dos dois pode ser alterado por um app. Volume e
mudo podem (`AudioManager`, fluxo de música de 0 a 100).

## Uma segunda unidade: 75QM7K no AS101

Um 75QM7K em um build posterior do mesmo firmware dos EUA (`STT2.230203.001 AS101`, contra o `AS83` acima;
firmware TCL `V8-0012T02-LF1V235.00170`), com o launcherx e o setupwraith desativados e o launcher de referência
como Início. Os botões de apps do controle Bluetooth enviam keycodes da TCL, que o gerenciador de janelas
registra como `handleKeyBeforeQueueing ... keyCode=<n>` no `logcat`:

| Botão | Keycode | Sem assistente de teclas |
|---|---|---|
| Netflix | 4062 | não faz nada; uma entrada `app_keys` responde a ele no Início |
| Prime Video | 4099 | não faz nada; uma entrada `app_keys` responde a ele no Início |
| TCL TV | 4184 (scancode 345) | não faz nada; uma entrada `app_keys` responde a ele no Início |
| Engrenagem | 83 | não faz nada; `settings_key_keycodes` `83` abre as Configurações a partir do Início |
| YouTube | 190 (`KEYCODE_BUTTON_3`) | não faz nada: no G08 é uma tecla global que o Android entrega ao launcherx, então nenhuma janela a vê ([as notas do G08 US](../tcl-g08-us-google-tv/README.md)); além disso, o Início só responde a keycodes a partir de 1000 |
| Apple TV, Disney+ | não lido | o firmware responde a eles sozinho e oferece instalar o app |
| Input | | o painel rápido da TCL, como acima |

O proprietário definiu estes em `launcher/app/src/main/res/values/config.xml` antes de compilar, sem assistente
de teclas: `app_keys` `4062:com.plexapp.android`, `4099:com.stremio.one` e `4184:org.smarttube.stable`, e
`settings_key_keycodes` `83`. Os quatro funcionaram a partir do Início, e manter Volume + pressionado ainda subia
em rampa. O botão do YouTube precisaria de `INPUT_KEY_SERVICE=1`, o que fez o volume mantido pressionado mover
um passo por pressionamento em outro aparelho G08 com Android 12
([a nota sobre repetição de tecla](../../devices/tcl-55p71b-g09-key-repeat.md#uma-tcl-g08-com-android-12-e-consume_volume_keys));
isso não foi medido neste, e o proprietário deixou o botão sem mapeamento.

`com.tcl.ttvs`, mantido ativado por causa das atualizações de firmware, registra cada pressionamento de tecla do
controle: `TTVS_LOG:
KeyDownBehaviorReceiver-BI_Se keyDown：keyString=4184 keyCode=4184 type=IR` para o botão TCL TV, que ele
rotula como IR embora o controle esteja pareado por Bluetooth. O microfone
abriu o Google Assistente com o launcherx desativado, sem nenhuma mudança no acesso ao microfone.
