> Tradução para o português do Brasil de [docs/devices/jmgo-g9s.md](../../devices/jmgo-g9s.md). Em caso de divergência, prevalece a página em inglês.

# Projetor JMGO G9S (China, `m7642_JmGO_H7A0`, MediaTek m7642)

Android TV 9 (SDK 28), firmware `1.1.52` (`PPR2.180905.006.A1`, userdebug/dev-keys), build de pouca RAM
(`ro.config.low_ram=true`), 32 bits `armeabi-v7a`, 1920x1080 a 320 dpi, 80 pacotes instalados.
`ro.product.model` é o genérico `JmGO`; a string de placa e device é `m7642_JmGO_H7A0`.

Este é um relato de uma única sessão, não uma lista de vários dias. Oito pacotes foram desativados,
`tools/check.py` não informou nenhum desvio e a tela Início foi resolvida para `com.gathin.tvhome/.MainActivity`
antes da reinicialização final com o ADB desligado. A reinicialização em si e alguns dias de uso ainda não
foram observados, por isso o pacote de demonstração fica comentado abaixo até que a tecla Input do controle
seja conferida com ele desativado.

## Home e entradas

- Launcher (tela inicial) original: `com.jmgo.launcher/.home.desktop.activity.JGHomeActivity`.
- HOME também é resolvida para `com.jmgo.tv/.MainActivity` (o app de entradas HDMI/AV) e para
  `com.jmgo.fallbackhome/com.jmgo.settings.FallbackHome` (o marcador de posição do firmware). Como o
  `com.jmgo.tv` responde a HOME, a proteção da tela Início o contaria como reserva utilizável. **Não** coloque
  `com.jmgo.launcher` em uma lista de debloat: instale primeiro o substituto, confirme que ele é o dono da
  Home e só então desative o launcher original
  (`launcher/build-and-install.ps1 -StockLauncher com.jmgo.launcher`).
- Sem antena nem sintonizador. O `com.jmgo.tv` só abre fontes HDMI/AV; não há app de sintonizador de TV ao
  vivo para o `live_tv_package` apontar.
- Passe `com.jmgo.launcher` para `tools/restore.sh` / `restore.ps1 -Stock` ao desfazer.

## Pacotes desativados (uma sessão)

```text
# Retail demo, but it registers TV_INPUT_BUTTON receivers on this firmware; keep it commented
# until the remote's Input key is tested with it off.
# fusion.android.tv.demo

# MStar media test program, not a user app
com.mstar.android.media.tests

# Google partner-row customizer; no Google launcher on this set, inert
com.google.android.leanbacklauncher.partnercustomizer

# JMGO music backends and local media player (USB/local playback stops with the player off)
com.jmgo.music
com.jmgo.os.music
com.jmgo.player

# JMGO browser and image viewer
com.jmgo.browser
com.jmgo.imagebrowser4k
```

## Mantidos de propósito

- Transmissão: `com.jmgo.holacast.x` (HappyCast/AirPlay) e `com.jmgo.hilink`.
- Voz: `com.bajintech.assistant` e `com.jmgo.ai.voice`.
- Controle pelo celular: `com.softwinner.tvremoteserver`.
- Lojas de apps: `com.jmgo.appshop` e `com.dangbeimarket`.
- Conteúdo: `com.ktcp.video` (Tencent), `com.xiaodianshi.tv.yst` (Bilibili TV), `com.tencent.karaoketv`.
- Ótica e controle: `com.jmgo.hippo` (tratamento de teclas, brilho), `com.jmgo.autokeystone`,
  `com.jmgo.tofautofocus`, `com.jmgo.autocolortemp`, `com.jmgo.a2dpsinkservice` (modo de caixa de som
  Bluetooth), `com.jmgo.remotecontrolota`.
- Atualizações de firmware: `com.jmgo.update`.
- Todos os pacotes `com.mediatek.*` (entradas de TV, o árbitro de entradas, o despachante de teclas de
  atalho) e todos os pacotes de sistema `com.android.*`.

## ADB

- `ro.adb.secure=0`: o ADB de rede na 5555 aceita qualquer host da rede local sem o aviso Allow (Permitir).
- `adb_enabled=0` sozinho não fechou a porta: `service.adb.tcp.port` e `persist.adb.tcp.port`
  continuavam 5555. Ambos foram definidos como `-1`, a TV foi reiniciada e `tools/adb-closed.py <tv ip>` informou a porta
  fechada.
- Revogar a chave de depuração armazenada exige a própria tela de opções do desenvolvedor da TV; não dá para
  fazer pelo shell nesta build.
