> Tradução para o português do Brasil de [examples/toshiba-55m550lp/README.md](../../../../examples/toshiba-55m550lp/README.md). Em caso de divergência, prevalece a página em inglês.

# Toshiba 55M550LP (Android 11)

Este Toshiba é fabricado pela Hisense: por dentro é a mesma placa e o mesmo firmware do Hisense SmartTV 4K FFM
(`examples/hisense-smarttv-4k-ffm-android11/debloat.txt`), então as notas de lá também valem aqui. Não é um dos
aparelhos Toshiba fabricados pela Vestel, e as listas deles não servem para este. Confira com `tools/tv.py --probe`: este aparelho imprime
`ro.product.device = songshan` e `ro.product.manufacturer = Hisense`.

## O que esperar

- **ADB**: só a Depuração USB já abre a porta 5555 neste aparelho; não há Depuração sem fio para parear.
- **Assistente de configuração**: a troca de launcher precisa que o assistente de configuração do Google TV (setupwraith) seja desativado, ou ele retoma o
  Home. Ele era dono de uma rede Wi-Fi salva aqui que a TV não estava usando, então `tools/disable.sh` parou até ser
  rodado com `FORCE_SETUPWRAITH=1`; aquela rede salva foi esquecida e a TV continuou online. Confira primeiro qual
  rede é a sua, como diz o cabeçalho da lista.
- **Botões do controle**: depois que a tela inicial do Google TV é desativada, Home e Input continuam funcionando, mas os botões de
  engrenagem e do YouTube não fazem nada. Estas linhas em `launcher/app/src/main/res/values/config.xml`, instaladas com
  `INPUT_KEY_SERVICE=1`, os trazem de volta:

  ```xml
  <string-array name="app_keys" translatable="false">
      <item>83:com.android.tv.settings</item>
      <item>293:com.google.android.youtube.tv</item>
  </string-array>
  ```

- **A troca**: com esse assistente de teclas ligado, manter Volume Up pressionado avança um passo por toque em vez de subir em rampa. É
  um ou outro neste firmware (`docs/devices/tcl-55p71b-g09-key-repeat.md` explica o porquê). Deixe o assistente
  desligado para manter a rampa e abra o YouTube e Configurações pela tela inicial.
- **Reiniciar**: manter Power pressionado no controle só oferece Shut down; reinicie pelas Configurações.

## Desfazer

```sh
TV_HOST=<tv ip> tools/restore.sh examples/toshiba-55m550lp/debloat.txt com.google.android.apps.tv.launcherx
```
