> Tradução para o português do Brasil de [examples/xiaomi-mitv4i-magnolia/README.md](../../../../examples/xiaomi-mitv4i-magnolia/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV4I (magnolia, Amlogic)

Notas do aparelho: [docs/devices/xiaomi-mitv4i-magnolia.md](../../devices/xiaomi-mitv4i-magnolia.md)

Lista de debloat e configuração de launcher (tela inicial) verificadas para o **Xiaomi MiTV4I** (codinome
`magnolia`, SoC Amlogic, 1 GB de RAM, Android TV 9, build de firmware `PI.3698 release-keys`).

---

## Especificações do aparelho

- **Modelo:** `MiTV4I`
- **Product / Codinome:** `magnolia`
- **SoC:** Amlogic (armeabi-v7a)
- **RAM:** ~1 GB (927 MB físicos)
- **SO:** Android TV 9 (API nível 28)
- **Build Fingerprint:** `Xiaomi/magnolia/magnolia:9/PI/3698:user/release-keys`
- **Launcher original:** `com.google.android.tvlauncher`

---

## O que foi verificado

### 1. Debloat
Todos os pacotes são desativados via `pm disable-user --user 0` (nada é desinstalado, totalmente reversível):
- **Telemetria da Xiaomi e do Google:** `com.miui.tv.analytics`, `com.xiaomi.statistic`, `com.google.android.feedback`
- **PatchWall e promoções:** `com.mitv.tvhome.atv`, `com.mitv.tvhome.mitvplus`, `com.xm.webcontent`, `co.sensara.tv.mitv`, `co.sensara.tv.mitv.res`, `android.autoinstalls.config.xiaomi.amelie`, `android.autoinstalls.config.xioami.dangal`
- **Recomendações:** `com.google.android.tvrecommendations`, `com.google.android.leanbacklauncher.recommendations`
- **Limpadores e serviços em segundo plano:** `com.xiaomi.mitv.tvmanager`, `com.mitv.tvlock`, `com.xiaomo.tv.milegal`, `com.xiaomi.android.tvsetup.partnercustomizer`, `com.google.android.tv.bugreportsender`
- **Aplicativos pré-instalados:** `com.google.android.play.games`, `com.google.android.videos`, `com.xiaomi.mimusic2`, `com.mitv.gallery`, `com.mitv.videoplayer`

### 2. Pacotes de sistema e essenciais preservados
- **Entradas de hardware e TV ao vivo:** `com.droidlogic.droidlivetv` (aplicativo de TV ao vivo) e `com.droidlogic.tvinput` (HDMI 1, HDMI 2, HDMI 3, AV). Nunca desative estes.
- **Configurações de áudio e som:** `com.droidlogic.tv.soundeffectsettings`, `com.xiaomi.android.TV.audio`, `mitv.service`.
- **Núcleo do Google:** Google Play Store, Play Services, teclado Gboard e Chromecast integrado (`com.google.android.apps.mediashell`).
- **Atualizações de firmware:** `com.xiaomi.mitv.updateservice` está comentado no `debloat.txt` para que as atualizações funcionem; descomente se preferir congelar as atualizações.
- **Controle pelo celular:** `com.mitv.milinkservice` está comentado no `debloat.txt`; listas compartilhadas o mantêm ligado (neste aparelho ele estava desligado).

### 3. Troca do launcher
- Launcher de referência (`com.gathin.tvhome`) compilado com a plataforma 34 e minSdk 26.
- Definido como activity de Início padrão com `cmd package set-home-activity com.gathin.tvhome/.MainActivity`.
- O `com.google.android.tvlauncher` original foi desativado somente depois de confirmar o foco do Início.
- Comportamento do controle remoto:
  - Navegação com D-pad, Voltar, Volume e Power funcionam nativamente.
  - O botão PatchWall do controle leva ao Início por padrão.

---

## Impacto na memória

Medido em hardware real antes e depois do debloat + troca do launcher:

| Métrica | Original | Debloat + CleanYourTV | Mudança |
|---|---|---|---|
| **RAM disponível** | ~336 MB | **~426 MB** | **+90 MB (+27%)** |
| **Swap / ZRAM usado** | ~143 MB / 256 MB (56%) | **~40 MB / 256 MB (15%)** | **-72% de pressão de swap** |
| **Memória comprometida** | ~24 GB virtual | **~16 GB virtual** | **-33% de carga em segundo plano** |

---

## Como aplicar e restaurar

### Aplicar o debloat
```bash
TV_HOST=<tv ip> tools/disable.sh examples/xiaomi-mitv4i-magnolia/debloat.txt
```
Ou no Windows PowerShell:
```powershell
tools\disable.ps1 -TvHost <tv ip> examples\xiaomi-mitv4i-magnolia\debloat.txt
```

### Restaurar tudo
```bash
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-mitv4i-magnolia/debloat.txt
```
Ou no Windows PowerShell:
```powershell
tools\restore.ps1 -TvHost <tv ip> examples\xiaomi-mitv4i-magnolia\debloat.txt
```

### Reativar um pacote individual
```bash
TV_HOST=<tv ip> tools/tv.py "pm enable --user 0 <package_name>"
```
