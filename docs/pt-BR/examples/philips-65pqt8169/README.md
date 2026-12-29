> Tradução para o português do Brasil de [examples/philips-65pqt8169/README.md](../../../../examples/philips-65pqt8169/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips 65PQT8169/56: o launcher e o controle

O [`debloat.txt`](../../../../examples/philips-65pqt8169/debloat.txt) só desativa, e o cabeçalho dele tem o aviso de Wi-Fi para o assistente de
configuração. A metade do launcher, como foi executada neste aparelho:

1. Aplique a lista primeiro, incluindo o assistente de configuração, para que a `.RecoveryActivity` dele não possa
   assumir a Home.
2. Mapeie o botão da engrenagem do controle: adicione o scancode dele a `settings_key_scancodes` em
   `launcher/app/src/main/res/values/config.xml` (um tema não pode carregar scancodes):

   ```xml
   <integer-array name="settings_key_scancodes">
       <item>397</item>
   </integer-array>
   ```

3. Compile e instale com o assistente que o lê:
   `HOME_KEY_SERVICE=1 TV_HOST=<tv ip> launcher/build-and-install.sh`. A transferência se manteve na primeira
   execução: o launcherx foi desativado, e `dumpsys activity activities | grep mFocusedApp` apontou o novo
   launcher.
4. Mantenha o volume segurado subindo com o assistente vinculado: envie um tema cujo `config.json` tenha
   `"volume_pauses_filter": true` com `TV_HOST=<tv ip> tools/theme.sh <theme folder>` (ou defina o mesmo booleano
   em `config.xml` antes do passo 3). Veja a tabela abaixo.

## O controle

Um controle infravermelho (`MStar Smart TV IR Receiver`), testado apertando os botões reais com o launcherx
desativado:

| Botão | Resultado |
|---|---|
| Netflix, YouTube, Prime Video | Abrem os apps sem assistente: o despachante de teclas de atalho da MediaTek em com.mediatek.tv.service responde a eles |
| Input, Home, Voltar | Funcionam sem assistente |
| Engrenagem | Não faz nada sem o assistente. A action de configurações do despachante pede `android.app.action.TOGGLE_NOTIFICATION_HANDLER_PANEL`, que só o launcherx respondia (`TvNotificationPanel: Could not resolve activityInfo`). `getevent -lt` mostra `KEY_CALENDAR`, scancode 397 (`MSC_SCAN` 0xbf). Com o passo 2 e o HomeKeyService vinculado, ela abre as Configurações |
| Segurar Volume +/- | Sobe sem assistente. Com o HomeKeyService vinculado (`capabilities=8`) anda um passo por toque, a contrapartida descrita nas [notas do TCL G09](../../devices/tcl-55p71b-g09-key-repeat.md). Com o passo 4 volta a subir e a engrenagem ainda abre as Configurações |

O controle envia um simples pressionar e soltar (`getevent -lt`: `KEY_VOLUMEUP` DOWN, depois UP 3,6 s mais tarde),
então a repetição se perde do lado do Android. `consume_volume_keys` true não a trouxe de volta: o assistente
nunca vê as teclas de volume neste firmware. Com ele ligado, o `dumpsys audio` ainda registrava cada
`adjustSuggestedStreamVolume` vindo de `android/WindowManager` e nenhum do launcher, um no pressionar e um no
soltar, com o som saindo por HDMI ARC. `volume_pauses_filter` true (launcher 3.5) a trouxe de volta, no controle
real: segurar a partir do repouso subia, um toque seguido de segurar dentro de 2 s subia, e a engrenagem abria as
Configurações 5 s depois do último toque de volume. A engrenagem não faz nada enquanto a pausa de 4 s está
rodando.

Sem o passo 4, desligar o assistente em Settings > Accessibility, ou rodar
`settings delete secure enabled_accessibility_services` por ADB, também traz a subida de volta. A engrenagem então
não faz nada, e a pílula Configurações na tela inicial ainda abre as Configurações.

## Desfazer

`TV_HOST=<tv ip> tools/restore.sh examples/philips-65pqt8169/debloat.txt com.google.android.apps.tv.launcherx`
traz de volta todos os pacotes listados e a tela inicial original. A proteção de tela e o assistente foram
configurados à mão, fora da lista: o cabeçalho da lista tem a configuração de proteção de tela a restaurar.
