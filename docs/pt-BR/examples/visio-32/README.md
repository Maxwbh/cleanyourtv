> Tradução para o português do Brasil de [examples/visio-32/README.md](../../../../examples/visio-32/README.md). Em caso de divergência, prevalece a página em inglês.

# VISIO 32" (VISIO TV / Iris 2K TV)

- **Marca / Modelo**: VISIO 32" Smart Android TV (`ro.product.brand=VISIO`, `ro.product.model=VISIO TV`)
- **OEM / Placa**: ODM Skyworth (placa `SW1`, dispositivo `shinagawa`, `ro.board.platform=m5621`)
- **SoC**: família MediaTek MT5621 / MT9638 (ARMv7 quad-core, 1 GB de RAM, GPU Mali)
- **Tela**: 720p HD (1280x720 a 60Hz)
- **SO**: Android TV 11 (API 30, build `RTO9.231120.001`)

## Notas

- **Launcher original**: `com.google.android.tvlauncher` (Leanback).
- **TV ao vivo e mídia**: tratados por `com.mediatek.wwtv.mediaplayer` e `com.mediatek.wwtv.tvcenter` da MediaTek. Mantidos ativados para que as entradas HDMI e o sintonizador de TV funcionem normalmente.
- **Ajuste de retroiluminação**: `com.skyworth.backligthadjust` controla a retroiluminação física da tela pelo controle remoto; mantido ativado.
- **ADB**: ative as Opções do desenvolvedor clicando 7 vezes em Número da versão (Build Number) e depois ligue a Depuração USB.
- **Particularidade de captura de tela**: um wrapper de stdout do adbd imprime `Init wrapper sys mutex successful. Pid:xxxx` antes dos bytes PNG brutos ao rodar `adb exec-out screencap -p`. Capture para `/sdcard/screencap.png` e puxe com `adb pull` em vez disso.
