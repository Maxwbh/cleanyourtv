> Tradução para o português do Brasil de [docs/devices/sdmc-whaletv-smart4ktvplus.md](../../devices/sdmc-whaletv-smart4ktvplus.md). Em caso de divergência, prevalece a página em inglês.

# SDMC SMART4KTVPLUS (WhaleTV, Madagascar)

Android 13 (SDK 33), build `SDMC/WhaleTV/at30ak:13/TQ1A.230205.002/20260610111643:Mp.user/release-keys`, firmware
`WHALEOS-C8W-S2C.A1744.4K.00001136` (`persist.sys.product.version`), placa `t5w`. Cerca de 1,5 GB de RAM
(`MemTotal` 1514672 kB), 4,5 GB de `/data`. O painel é 3840x2160, com uma substituição de fábrica para 1920x1080
a 320 dpi (`wm size` / `wm density`), que é como ele sai da fábrica, não um defeito. `ro.product.brand` e
`ro.product.manufacturer` são ambos `SDMC`; a TV se chama de `whaleTV`.

Este é um relato de uma sessão, não uma lista usada por vários dias. 24 pacotes foram desativados e continuaram
desativados ao longo de quatro reinícios; Home, YouTube, JioSphere e o app de TV ao vivo abriram depois. **A
metade do launcher é impossível neste firmware** (abaixo).

## Conectando

Configurações > Preferências do dispositivo > Sobre > Build sete vezes, depois Opções do desenvolvedor >
Depuração USB. O ADB responde na 5555, `ro.adb.secure=1`, então a TV pede uma vez para confiar no computador.
Feche depois do jeito habitual e confira com `tools/adb-closed.py <tv ip>`; nesta unidade ele respondeu
"connection refused" depois que a depuração foi desligada e as autorizações revogadas.

## O launcher não pode ser instalado

Todos os caminhos terminam no firmware, para qualquer APK não assinado pela Zeasn, com ou sem `category.HOME`:

- `pm install` (e portanto `build-and-install.sh`) responde `Error: user version can't use 'adb install' to install
  package`. Definir `verifier_verify_adb_installs` e `package_verifier_enable` como 0 e desativar
  `com.droidlogic.appinstall` (a solução alternativa relatada para outro aparelho WhaleOS Android 13) não muda
  nada aqui.
- O instalador do Android iniciado a partir do shell (`am start ... com.android.packageinstaller/.InstallStart`
  com um URI `content://` do MediaStore) fecha na hora: `InstallStart: Requesting uid 2000 needs to declare
  permission android.permission.REQUEST_INSTALL_PACKAGES`. O app Fichiers (`com.droidlogic.FileBrower`) responde
  "Non pris en charge" para um `.apk`.
- O instalador da própria WhaleTV aceita o arquivo
  (`am start -a com.zeasn.whale.os.app.action.INSTALL_APK --es com.zeasn.whale.os.app.extra.APK_PATH <path>`) e
  abre uma sessão, mas o PackageManager o rejeita na hora da análise:
  `INSTALL_PARSE_FAILED_INCONSISTENT_CERTIFICATES: ... base.apk has mismatched zeasn certificates`. Um build do
  launcher de referência com os dois filtros `category.HOME` removidos recebe a mesma resposta, então essa é uma
  barreira de assinatura para todos os pacotes, não uma regra só para launchers (compare com `examples/tcl-ak30a5`,
  onde só o HOME é barrado).

`persist.sys.zeasnsignature.enable` lê `false` e a barreira se aplica mesmo assim. Os outros aparelhos WhaleOS
Android 13 aqui (`examples/hotack-smart2kpjt`, firmware datado de 2026-04-27, e `examples/sankey-smart2ktvse`,
mesmo launcher original `com.whaletv.launcher`) aceitaram o launcher, então a barreira parece ter vindo com um
firmware de 2026. Neste firmware, mantenha o Início original e aplique apenas a metade de debloat.

## Home e a loja de apps

- Launcher original: `com.whaletv.launcher`. O `FallbackHome` do Android em `com.android.tv.settings` é o único
  outro candidato a HOME. Não há Google Play: a única loja de apps e o único instalador na tela ficam dentro de
  `com.whaletv.launcher` (`com.whaletv.action.PAGE_APPS` abre a página de apps dele), então ele precisa continuar
  ativado mesmo em um aparelho onde um Home substituto se instalaria.
- App de TV ao vivo: `com.zeasn.livetv` (mantenha; sem canais, ele abre no diálogo de configuração de canais).
- Em todo boot, `com.whaletv.launcher/.module.home.systemid.SystemIdActivity` mostra "Netflix n'est pas disponible
  car l'identifiant système de l'appareil ne correspond pas". Isso também aparece com `com.netflix.ninja` e
  `com.netflix.tokenmanager` ativados e com o portal do dispositivo e o serviço de rastreamento ativados, então
  não é causado pela lista; é um problema de certificação da Netflix nesta unidade.
- Os blocos grandes de Netflix, Prime Video e Disney+ na fileira de baixo da WhaleTV vêm do servidor dela e
  continuam depois que esses apps são desativados; eles não abrem nada.

## Pacotes desativados (uma sessão)

```text
# Zeasn / WhaleTV ads and tracking
com.zeasn.whaletrackservice                    # usage tracking, starts at boot (21 MB RSS)
com.zeasn.deviceportal.asdprovider.certified   # device portal: ad screensaver receivers, starts at boot (16 MB)
com.whaletv.logger                             # USB-disk log service
com.zeasn.hotelmodelservice                    # hotel mode
# Streaming apps the owner does not use
com.netflix.ninja
com.netflix.tokenmanager
com.amazon.amazonvideo.livingroom
com.WhaleTV.whaleos.youtube.tv                 # WhaleTV's YouTube wrapper; com.google.cobalt_youtube stays
com.disney.disneyplus
com.rlaxxtv.tvapp.atv                          # Whale TV+ free channels
com.qello.qelloGTV
org.videolan.vlc
# Phone-style and unused system apps
com.amlogic.dab                                # DAB radio
com.svox.pico                                  # text-to-speech
com.android.dreams.basic
com.android.deskclock
com.android.gallery3d
com.android.music
com.android.musicfx
com.android.camera2
com.android.printspooler
com.droidlogic.imageplayer
com.google.android.webview.beta                # not the WebView provider: `dumpsys webviewupdate` names com.android.webview
org.chromium.webview_shell
```

O `MemAvailable` foi de cerca de 370 MB antes para cerca de 520 MB depois de um reinício com a lista aplicada.

## Mantidos de propósito

- `com.whaletv.launcher` (Home, loja de apps, instalador), `com.zeasn.livetv`, `com.droidlogic.tvinput`,
  `com.droidlogic.dtvkit.inputsource`, `android.cultraview.tv.service`, `com.droidlogic.inputmethod.remote` (o
  único teclado), `com.android.bluetooth`, `com.android.tv.settings`, `com.droidlogic.tv.settings`,
  `com.zeasn.whaleos.settings`, `com.whaletv.whalesystemui` (bloqueio por PIN e seletor de idioma).
- Função não confirmada, deixados ligados: `com.zhixin.smarthw` (um módulo `micro.auth`),
  `com.zeasn.whaleservice`, `com.whaletv.service.pidcontrol`, `com.zeasn.tokenapp` (conta WhaleTV,
  provavelmente necessária para a loja).
- Atualizações de firmware (`com.droidlogic.updater`), Miracast, DIAL (`com.aml.dial`) e a transmissão da WhaleTV
  (`com.zeasn.tv.cast`) foram mantidos por escolha de quem é dono.
- Os pacotes de fábrica `com.cultraview.ctvfactorymenu` e `com.ctv.autotest.helper` não foram abertos nem
  desativados.

## Notas

- Um `pm enable` seguido imediatamente de `reboot` se perdeu neste aparelho: o PackageManager grava o estado
  alguns segundos depois. Espere cerca de 20 segundos (ou rode `sync`) antes de reiniciar ao testar se um pacote
  volta no boot.
- `screencap` funciona no Início e nos apps; o app de TV ao vivo sem sinal também é capturado.
