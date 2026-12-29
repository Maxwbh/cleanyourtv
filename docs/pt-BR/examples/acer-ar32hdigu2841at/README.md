> Tradução para o português do Brasil de [examples/acer-ar32hdigu2841at/README.md](../../../../examples/acer-ar32hdigu2841at/README.md). Em caso de divergência, prevalece a página em inglês.

# Acer AR32HDIGU2841AT 32" HD (Google TV 14)

Testado em um Google TV Acer AR32HDIGU2841AT 32" HD (`ro.product.model=R3G`, `ro.product.device=R3_GTV`, fabricante MOKA) com a placa Realtek RTD2841A (`rtd2841a`), 1,5 GB de RAM, rodando Google TV 14 no build `UKR1.260612` (incremental `2624`).

## O que há nesta pasta

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 24 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Configuração da dock com 5 apps de streaming, dock de vidro fosco e brilho |
| `tv.json` | Entrada para o índice de modelos de TV suportados do CleanYourTV |

## Como aplicar

```sh
TV_HOST=<tv ip> tools/disable.sh examples/acer-ar32hdigu2841at/debloat.txt
```
No Windows:
```powershell
tools\disable.ps1 -TvHost <tv ip> examples\acer-ar32hdigu2841at\debloat.txt
```

## Como restaurar

```sh
TV_HOST=<tv ip> tools/restore.sh examples/acer-ar32hdigu2841at/debloat.txt com.google.android.apps.tv.launcherx
```
No Windows:
```powershell
tools\restore.ps1 -TvHost <tv ip> examples\acer-ar32hdigu2841at\debloat.txt -Stock com.google.android.apps.tv.launcherx
```

## Notas críticas para esta TV

1. **Mantenha `launcherx` e `setupwraith` ativados:**
   - `com.google.android.tungsten.setupwraith` é dono das credenciais de Wi-Fi salvas. Desativá-lo derruba o Wi-Fi e o ADB.
   - Neste firmware MOKA, desativar `com.google.android.apps.tv.launcherx` faz a `setupwraith.RecoveryActivity` entrar em loop no boot, bloqueando a interface (veja `docs/devices/acer-r4g.md`).
   - O launcher é definido como padrão e assume o botão Início com segurança por meio do `HomeKeyService` com `stock_home_redirect=com.google.android.apps.tv.launcherx`.

2. **Estado dos pacotes no boot a frio:**
   - O `FallbackHome` da Realtek / MOKA executa o `SetPmodServiceJob` no boot a frio, que reativa 21 pacotes, a menos que a flag de fábrica `P_MODE` esteja definida.
   - 7 pacotes continuam desativados permanentemente entre boots a frio: `com.apps.usbmediaplayer`, `com.apps.mk.wd`, `android.autoinstalls.config.scbc.device`, `com.android.tv.feedbackconsent`, `com.realtek.leanbacklauncher.partnercustomizer`, `com.mxtech.videoplayer.television` e `com.apps.wifihotspot`.
