> Tradução para o português do Brasil de [examples/grundig-kunyang/README.md](../../../../examples/grundig-kunyang/README.md). Em caso de divergência, prevalece a página em inglês.

# Grundig Android UHD TV (Arçelik, `kunyang`)

| | |
|---|---|
| Modelo | Grundig Android UHD TV, produto `GxGrNM`, device `kunyang`, fabricante ARCELIK, Turquia |
| SO | Android TV 14 (API 34), build `UKNV.260115.001`, MediaTek |
| RAM | 1,8 GB. `MemAvailable` passou de 531 MB (fábrica) para 821 MB depois da lista, do launcher e de um reinício |
| Tela | painel 4K, interface em 1920×1080 (`Override size` de fábrica), densidade 320, `display_density_forced` vazio |
| ADB | a depuração USB sozinha abre a porta 5555, sem pareamento. `ro.adb.secure=1` |
| Home | `com.google.android.tvlauncher` (Android TV clássico, não launcherx). Só `com.android.tv.settings/.system.FallbackHome` e apps instalados pelo usuário também reivindicam HOME |

## O que funcionou

- **`pm disable-user` funciona** para todos os pacotes de [`debloat.txt`](../../../../examples/grundig-kunyang/debloat.txt). Depois de um reinício,
  `pm list packages -d` é idêntico, então este firmware não reativa nada no boot.
- **O launcher instala** via `pm install` sem aviso do verificador. `launcher/build-and-install.sh` detecta
  `com.google.android.tvlauncher` sozinho. `dumpsys activity activities | grep mFocusedApp` mostra a nova tela Início
  na frente, também depois de um reinício.
- **A pílula Entradas** lista HDMI 1–3 e TV ao vivo. A TV ao vivo abre
  `com.mediatek.wwtv.tvcenter/.nav.TurnkeyUiMainActivity`. O painel de entradas original é
  `com.mediatek.wwtv.tvcenter/.nav.inputpanel.InputsPanelActivity`.
- **Botões do controle:** Home, Input, Settings e os botões de apps funcionam com o launcher original
  desativado, sem `HOME_KEY_SERVICE` nem `INPUT_KEY_SERVICE`. Os botões reais foram apertados no controle, não
  injetados.
- **Proteção de tela:** defina-a como `com.gathin.tvhome/.ClockDream` antes de desativar
  `com.google.android.backdrop`. O Backdrop ocupava cerca de 160 MB residentes.
- **O DNS privado** funciona nesta TV.

## Mantenha

Cada um destes foi conferido com `dumpsys package` sem ser iniciado:

- `fusion.android.tv.demo` responde a `android.intent.action.TV_INPUT_BUTTON`, a tecla Input do controle. É o
  mesmo pacote que as TVs fabricadas pela Vestel (`jvc-android-tv-menlo/`) mantêm.
- `com.arcelik.smartremoteservice` recebe `GLOBAL_BUTTON` e roda o servidor do controle.
- `com.mediatek.autopair` (persistente) cuida do pareamento do controle Bluetooth.
- `com.arcelik.tv.arcelikbacklight` (persistente) é o serviço de luz de fundo.
- `com.mediatek.android.leanbacklauncher.partnercustomizer` fica, seguindo `cecotec-shandao/`.
- Os pacotes de fábrica nunca são abertos: `arcelik.factory.factorystart`, `com.mediatek.tv.factory`,
  `mediatek.factorymenu.ui`, `com.arcelik.tv.rctest`.

`com.google.android.tungsten.setupwraith` não reivindica HOME neste build, então continua ativado. Ele era
dono de uma das duas redes Wi-Fi salvas. A rede em uso pertencia a `android.uid.system`.

## Notas

- `com.arcelik.arserviceapp` fica em `/system_ext/priv-app/HotelService`: é o modo hotel/B2B.
- `com.grundig.tv.channel` carrega `com.hoppr.tiles` (blocos FAST/de anúncios da Hoppr) e as fileiras de
  programas da tela inicial.
- `adb exec-out screencap` imprime `Init wrapper sys mutex successful` primeiro. `tools/tv.py --screenshot`
  trata isso.
- No primeiro boot após o reinício, a TV subiu na TV ao vivo (a fonte de ligar dela), e Início abriu o novo
  launcher.
- Testada em uma TV. A lista foi aplicada e conferida no mesmo dia, incluindo um reinício.
