> Tradução para o português do Brasil de [examples/vivensis-vx-smart/README.md](../../../../examples/vivensis-vx-smart/README.md). Em caso de divergência, prevalece a página em inglês.

# Vivensis VX Smart (`HYR2B-Vivensis`)

- **Fabricante:** SkyworthDigital (`HYR2B-Vivensis`, placa Realtek)
- **SO:** Android TV 12 (SDK 31), build `STTB.220726.001.C2.2.4_20250613 release-keys`
- **Home original e TV ao vivo via satélite:** `com.vivensis.launcher` (`com.skyworthdigital.launcher.LauncherActivity` para a tela Início, `com.skyworthdigital.tv.TvActivity` para os canais de TV via satélite)
- **Busca de canais / configuração DTV:** `com.vivensis.dtvsetup`

## Notas críticas para o Vivensis VX Smart

1. **Nunca desative `com.vivensis.launcher` nem `com.vivensis.dtvsetup`:**
   O `com.vivensis.launcher` contém tanto o launcher original (`LauncherActivity`) quanto o player de TV via satélite (`TvActivity`), além do receiver de inicialização do sintonizador no `BOOT_COMPLETED` (`TunerInputController$IntentReceiver`). Deixe-o ativado e passe `STOCK_LAUNCHER=none` para `launcher/build-and-install.sh`.

2. **Manter a tela Início entre reinícios (`stock_home_redirect` + `HOME_KEY_SERVICE=1`):**
   No reinício, o firmware restaura `com.vivensis.launcher/com.skyworthdigital.launcher.LauncherActivity` como a activity Home padrão. Definir `"stock_home_redirect": "com.vivensis.launcher"`, `"home_long_press_home": true` e `"restore_key_services": true` em `examples/vivensis-vx-smart/config.json` (ou em `launcher/app/src/main/res/values/config.xml`) com `HOME_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1` redireciona a `LauncherActivity` e a tecla Início do controle direto para `com.gathin.tvhome`, deixando a `TvActivity` (TV ao vivo) intocada.

3. **Armazenamento USB adotado (`/mnt/expand/`) faz a tela Início cair no boot:**
   Se o box tiver um pendrive USB formatado como armazenamento interno/adotado, o Android instala novos APKs em `/mnt/expand/<uuid>/` por padrão. Como o pendrive é montado cerca de 13 segundos depois que o `PackageManagerService` e o `AccessibilityManagerService` iniciam no boot, o Android registra `Removing dangling preferred activity: ComponentInfo{com.gathin.tvhome/com.gathin.tvhome.MainActivity}` e desvincula o `HomeKeyService` a cada reinício.
   - Mova o `com.gathin.tvhome` para o armazenamento flash interno (`/data/app`) depois de instalar:
     ```bash
     TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm move-package com.gathin.tvhome internal'
     ```

## Aplicar e desfazer

`debloat.txt` é a lista: 11 pacotes (Globoplay e YouTube Music, desligados neste aparelho, estão comentados).

```bash
# 1. Apply the debloat list
TV_HOST=<tv ip> tools/disable.sh examples/vivensis-vx-smart/debloat.txt

# 2. Build and install the launcher (keeping com.vivensis.launcher enabled)
TV_HOST=<tv ip> STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1 launcher/build-and-install.sh

# 3. Push the Vivensis config (6 columns, dock, stock_home_redirect)
TV_HOST=<tv ip> tools/theme.sh examples/vivensis-vx-smart

# 4. Undo debloat
TV_HOST=<tv ip> tools/restore.sh examples/vivensis-vx-smart/debloat.txt
```
