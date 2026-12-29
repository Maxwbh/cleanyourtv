> Tradução para o português do Brasil de [examples/xiaomi-mitv-moor0/README.md](../../../../examples/xiaomi-mitv-moor0/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MOOR0 (`venom`, Google TV / Android 11)

Testado em uma **Xiaomi MiTV-MOOR0** (`ro.product.device = venom`, MediaTek, 1.8 GB de RAM, 1920x1080 @ 320 dpi), Android 11 (SDK 30), firmware `RTM5.220609.003.1246`.

## Aplicar e desfazer

A partir da raiz do repositório:

```sh
# 1. Disable bloatware (including setupwraith once Wi-Fi ownership is verified)
TV_HOST=<tv ip> tools/disable.sh examples/xiaomi-mitv-moor0/debloat.txt

# 2. Build and install the launcher, and disable launcherx
TV_HOST=<tv ip> launcher/build-and-install.sh

# 3. Apply the 5-column dock and Live TV configuration
TV_HOST=<tv ip> tools/theme.sh examples/xiaomi-mitv-moor0
```

No Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File tools\disable.ps1 -TvHost <tv ip> examples\xiaomi-mitv-moor0\debloat.txt
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost <tv ip>
powershell -ExecutionPolicy Bypass -File tools\theme.ps1 -TvHost <tv ip> examples\xiaomi-mitv-moor0
```

Para restaurar tudo ao estado original:

```sh
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-mitv-moor0/debloat.txt com.google.android.apps.tv.launcherx
```

Para reativar um único app a qualquer momento:

```sh
TV_HOST=<tv ip> tools/tv.py 'pm enable --user 0 <package>'
```

## Notas sobre este firmware

- **Candidatos a HOME:** quatro atividades reivindicam `android.intent.category.HOME` de fábrica:
  1. `com.google.android.apps.tv.launcherx/.home.HomeActivity` (`priority=2`)
  2. `com.google.android.tungsten.setupwraith/.RecoveryActivity` (`priority=1`)
  3. `com.duokan.factorytest/.FactoryLauncher` (`priority=0`)
  4. `com.android.tv.settings/.system.FallbackHome` (`priority=-1000`)

  Tanto `com.duokan.factorytest` quanto `com.google.android.tungsten.setupwraith` estão incluídos em [`debloat.txt`](../../../../examples/xiaomi-mitv-moor0/debloat.txt) para que `com.gathin.tvhome/.MainActivity` assuma a tela Início sem conflitos. Nesta unidade, todas as redes Wi-Fi salvas pertenciam a `cname=android.uid.system:1000` (`dumpsys wifi | grep -o 'cname=[^ ]*'`); o `tools/disable.sh` verifica isso automaticamente antes de desativar o `setupwraith`.
- **Entradas e TV ao vivo:** `com.mitv.livetv` é o dono de `.input.SelectInputActivity` e `.tv.MainActivity`. O [`config.json`](../../../../examples/xiaomi-mitv-moor0/config.json) define `"live_tv_package": "com.mitv.livetv"` e oculta o bloco duplicado da grade (`"hidden_apps": ["com.mitv.livetv"]`). A pílula **Inputs** do launcher lista HDMI 1–3 (com rótulos CEC/personalizados e estado de conexão), AV e TV ao vivo por meio de `com.mediatek.tvinput` e `com.mediatek.tv.service`.
- **Dock e papel de parede:** edite o [`config.json`](../../../../examples/xiaomi-mitv-moor0/config.json) (`columns` e `dock_apps`), ou coloque um `wallpaper.jpg` nesta pasta e rode de novo `tools/theme.sh examples/xiaomi-mitv-moor0` (ou mantenha OK pressionado na pílula Configurações na TV para reordenar blocos ou escolher um papel de parede no próprio aparelho).
- **Botões do controle:** como em [`xiaomi-mitv-moor2`](../../../../examples/xiaomi-mitv-moor2/debloat.txt), depois que o `launcherx` é desativado, se os botões físicos Settings (`KEYCODE_SETTINGS`, 176), Input (`KEYCODE_TV_INPUT`, 178) ou YouTube (`KEYCODE_BUTTON_3`, 190) do controle pararem de responder, passe `HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1` (PowerShell: `-HomeKeyService -InputKeyService`) para `launcher/build-and-install.sh`. Note que vincular um serviço de acessibilidade com filtragem de teclas nesta plataforma MediaTek Google TV 11 faz um botão Volume mantido pressionado dar um passo por pressionamento em vez de subir continuamente.
