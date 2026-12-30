> Tradução para o português do Brasil de [examples/tdsystems-ch17f40s-redwood/README.md](../../../../examples/tdsystems-ch17f40s-redwood/README.md). Em caso de divergência, prevalece a página em inglês.

# TD Systems CH17F40S (Changhong, redwood, DVB92TD)

- **Modelo:** TD Systems CH17F40S (ID do produto 10215098)
- **Fabricante / Placa:** Changhong / `redwood` (DVB92TD)
- **Sistema operacional:** Android TV 14 (SDK 34), build `UKNV.260514.001`
- **Launcher de fábrica:** `com.google.android.tvlauncher`
- **Sintonizador TDT / Entradas:** `com.mediatek.wwtv.tvcenter` e `com.mediatek.tvinput`

---

## 1. Restaurar a TV ao estado original

Para restaurar todos os pacotes desativados e recolocar o launcher de fábrica como tela inicial:

```powershell
tools\restore.ps1 -TvHost <tv ip> examples\tdsystems-ch17f40s-redwood\debloat.txt -Stock com.google.android.tvlauncher
```

Ou, para restaurar um aplicativo individual por comando:
```powershell
tools\venv\Scripts\python.exe tools\tv.py "pm enable --user 0 <nombre_del_paquete>"
```
Por exemplo, para reativar o limpador da Homwee:
```powershell
tools\venv\Scripts\python.exe tools\tv.py "pm enable --user 0 com.homwee.chtvmanager"
```

---

## 2. Mudar os aplicativos da dock ou a ordem deles

A ordem atual fixada na dock é:
1. **TDT** (`com.mediatek.wwtv.tvcenter`)
2. **Netflix** (`com.netflix.ninja`)
3. **YouTube** (`com.google.android.youtube.tv`)
4. **Google Play Store** (`com.android.vending`)

Para modificar os aplicativos da dock:
1. Edite `launcher\app\src\main\res\values\config.xml` na seção `<string-array name="dock_apps">`.
2. Compile e instale o launcher de novo com:
   ```powershell
   cd launcher
   powershell -ExecutionPolicy Bypass -File .\build-and-install.ps1 -TvHost <tv ip> -StockLauncher none -HomeKeyService
   ```

---

## 3. Mudar o papel de parede (wallpaper)

Aplique algum dos temas incluídos na pasta `themes/` com `tools\theme.ps1` (cada tema traz o próprio papel de parede; para uma foto sua, veja [themes/CREATE_A_THEME.md](../../themes/CREATE_A_THEME.md)):
```powershell
tools\theme.ps1 -TvHost <tv ip> themes\glass
```

---

## 4. Fechamento seguro do ADB ao terminar

Por segurança, depois de concluir a configuração na TV:
1. Na TV, vá em: **Configurações** → **Preferências do dispositivo** → **Opções do desenvolvedor**.
2. Desative a **Depuração USB**.
3. Selecione **Revogar autorizações de depuração USB**.
4. Reinicie a TV.
5. Confira se a porta ADB 5555 ficou fechada:
   ```powershell
   tools\venv\Scripts\python.exe tools\adb-closed.py <tv ip>
   ```
