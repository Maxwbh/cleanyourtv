> Tradução para o português do Brasil de [docs/devices/wanbo-t6r-max.md](../../devices/wanbo-t6r-max.md). Em caso de divergência, prevalece a página em inglês.

# Projetor Wanbo T6R Max (MediaTek MT5862)

Android 9 (SDK 28), firmware `mt5862_bga_1g_tr-userdebug 9 PPR2.180905.006.A1 TVOS-04.16.031.01.12`
(userdebug/dev-keys), cerca de 820 MB de RAM, 1920x1080 a 320 dpi. `ro.product.model` e `ro.product.device`
são os dois `T6R`, `ro.product.manufacturer` é `MediaTek`; nada no `getprop` diz Wanbo.

Este é um relato de uma sessão, não uma lista de vários dias. Nove pacotes foram desativados, o launcher
assumiu a tela Início, e os dois se mantiveram depois de um reinício.

## O ADB de rede não está na porta 5555

Com a Depuração USB e a depuração de rede ligadas, a porta 5555 recusa a conexão. Este firmware inicia o
`adbd` na **porta 5877** (`service.adb.tcp.port=5877`), e nada na TV diz isso. Uma varredura das portas TCP do
projetor encontrou quatro abertas (1790, 5877, 7100, 8121); só a 5877 respondeu ao handshake do ADB, as
outras estouraram o tempo.

```bash
TV_HOST=<tv ip> TV_PORT=5877 tools/tv.py --probe
```

`TV_PORT` funciona para todas as ferramentas daqui (`disable.sh`, `restore.sh`, `theme.sh`,
`launcher/build-and-install.sh`), já que todas passam por `tools/tv.py`. Depois de conectado,
`getprop service.adb.tcp.port` confirma a porta.

`ro.adb.secure=0`: não há aviso "Allow USB debugging?", e qualquer pessoa na LAN que encontre a porta obtém um
shell. Feche do jeito normal e verifique a porta certa: `tools/adb-closed.py <tv ip> 5877`.

## Home

- Launcher original: `com.zeasn.whale.saas` (Zeasn Whale, um carrossel de banners e fileiras patrocinadas). O
  único outro pacote que reivindica a HOME é `com.android.tv.settings`.
- `launcher/build-and-install.sh` não conhece este launcher, então instale com `STOCK_LAUNCHER=none`, confirme
  que `com.gathin.tvhome` fica em primeiro plano depois de Home e depois desative `com.zeasn.whale.saas` com
  `tools/disable.sh`; a tela Início e o ADB voltaram depois de um reinício. Passe `com.zeasn.whale.saas` para
  `tools/restore.sh` ao desfazer.
- O app de TV Kinopoisk pré-instalado é `ru.kinopoisk.zeasn.tv`. O app de celular `ru.kinopoisk` de uma loja de
  apps não tem entrada leanback, então não aparece como bloco nem em `dock_apps`.

## Pacotes desativados (uma sessão)

```text
# Zeasn device portal: starts at boot with a background service
com.zeasn.deviceportal.asdprovider.toptechMtk6681_1
# Stock launcher, after the new one was confirmed as Home
com.zeasn.whale.saas
# Retail demo. On the JMGO G9S (MediaTek m7642) it registers TV_INPUT_BUTTON receivers; the remote's Input
# key was not checked with it off here
fusion.android.tv.demo
# MStar media test program and the factory test app (disabled, never opened)
com.mstar.android.media.tests
com.zoc.factorytest
# Web-URL screensaver, Google partner-row customizer (no Google launcher here), stock browser, sound recorder
com.android.dreams.web
com.google.android.leanbacklauncher.partnercustomizer
com.android.browser
com.android.soundrecorder
```

## Mantidos de propósito

- Atualizações de firmware: `com.zoc.ota` (SDK de OTA da Baidu).
- Transmissão: `com.ecloud.eairplay`, `com.ecloud.emedia` (DLNA), `com.ecloud.eshare.server`.
- Apps pré-instalados que o dono usa: `ru.rt.video.app.tv` (Wink), `ru.kinopoisk.zeasn.tv`,
  `zeasn.open.technical.tv.store`, `com.jrm.localmm` (player de mídia USB).
- Entrada e controle: `com.mediatek.wwtv.tvcenter`, `com.mediatek.tvinput`, `com.mediatek.hotkey.dispatcher`,
  `com.zoc.btmisc` (serviço de teclas do controle Bluetooth).

## Nome do Wi-Fi no launcher

A localização está desligada neste firmware, e o Android 9 só dá o nome da rede Wi-Fi a um app enquanto ela
está ligada, então a pílula de rede diz "Wi-Fi". `settings put secure location_mode 3` traz o nome de volta
(não há provedor de localização por rede no aparelho, então nada é localizado); `location_mode 0` desfaz.
