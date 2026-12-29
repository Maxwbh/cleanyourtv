> Tradução para o português do Brasil de [docs/devices/tcl-32s5k-g13.md](../../devices/tcl-32s5k-g13.md). Em caso de divergência, prevalece a página em inglês.

# TCL 32S5K (G13, Google TV 14): notas sobre a tecla liga/desliga, o reinício e a tecla Settings

Este TCL 32S5K não é a unidade de [`examples/tcl-32s5k/`](../../../examples/tcl-32s5k/): aquele é uma placa C06 com
Android TV 11, este informa o dispositivo `G13`, Google TV 14 (SDK 34), build `UKN2.241110.001`. Tem 954 MB de RAM
(`ro.config.low_ram=true`), uma CPU ARMv7 de 4 núcleos, desenha a interface em 1280x720, e o controle remoto é o
`MStar Smart TV IR Receiver` (vendor `0x3697`). Estas são notas do aparelho de um proprietário, não uma lista de debloat testada.

## Tecla liga/desliga e reinício

- **Toque:** `dumpsys window policy` informa `mShortPressOnPowerBehavior=SHORT_PRESS_POWER_GO_TO_SLEEP`. Um toque coloca
  o aparelho em espera com a tela apagada.
- **Manter pressionado:** `power_button_long_press` não estava definido neste aparelho. O proprietário o definiu como 3 para que manter pressionado desligue a TV
  sem nenhuma caixa de diálogo (`LONG_PRESS_POWER_SHUT_OFF_NO_CONFIRM`), em vez do menu de energia do Android, que tem o
  layout de celular e é difícil de usar com o D-pad:

  ```bash
  tools/venv/bin/python tools/tv.py "settings put global power_button_long_press 3"
  ```

  Para desfazer: `tools/venv/bin/python tools/tv.py "settings delete global power_button_long_press"`.
- **Reinício pelo shell:** `tools/tv.py --reboot` volta ligado, na tela inicial, sem nenhuma tecla pressionada, e está de volta
  cerca de 40 segundos depois do pedido (`sys.boot.reason` `reboot,shell`).
- **Reinício pelo menu de energia do Android:** o aparelho fica escuro e some da rede (sem rota para o endereço dele), e
  só dá boot quando a tecla liga/desliga do controle é pressionada (`sys.boot.reason` `reboot,userrequested`). Para o proprietário, ele
  se comporta como um desligamento.
- **O assistente de teclas do próprio launcher:** a tecla liga/desliga nunca chega a um serviço de acessibilidade. A política do sistema a trata
  primeiro (`interceptKeyBeforeQueueing`), então um toque não consegue abrir o menu do launcher no lugar.

## Tecla Settings e som

- **Tecla Settings:** a tecla Settings do controle abre o painel de configurações rápidas do launcher somente com o assistente
  de tecla Início instalado (`HOME_KEY_SERVICE=1 launcher/build-and-install.sh`). Depois de uma reinstalação sem ele, a tecla
  deixa de abrir o painel.
- **`am force-stop com.gathin.tvhome`:** também desliga o assistente, até a próxima instalação com a flag.
- **Configurações de som:** `ACTION_SOUND_SETTINGS` tem dois handlers neste firmware:
  `com.android.tv.settings.device.sound.SoundActivity`, um painel lateral sobre o app em primeiro plano, e
  `DisplaySoundActivity`, a página em tela cheia.
- **Configurações de imagem:** `ACTION_DISPLAY_SETTINGS` tem um handler,
  `com.android.tv.settings/.partnercustomizer.picture.PictureActivity`, o painel lateral de imagem.

## Memória

Com o assistente de tecla Início ligado, o processo do launcher fica em primeiro plano. Enquanto outro app está na frente,
`dumpsys activity processes com.gathin.tvhome` informou `trimMemoryLevel=10` (`TRIM_MEMORY_RUNNING_LOW`), e o
Android recusou `am send-trim-memory ... BACKGROUND` para o processo. Neste aparelho de 1 GB, um app em tela cheia costuma
rodar abaixo desse nível.
