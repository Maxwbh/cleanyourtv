> Tradução para o português do Brasil de [examples/grundig-50gfu7850b/README.md](../../../../examples/grundig-50gfu7850b/README.md). Em caso de divergência, prevalece a página em inglês.

# Grundig 50 GFU 7850 B 50" 4K Android TV (Arçelik, `sinchon`)

| | |
|---|---|
| Modelo | Grundig 50 GFU 7850 B 50" Ultra HD (4K) Android TV, produto `CO3Plus`, dispositivo `sinchon`, fabricante ARCELIK, Turquia |
| SO | Android TV 11 (API 30), build `RTO1.251027.001`, SoC MediaTek M7322 |
| RAM | 1.38 GB. `MemAvailable` passou de ~280 MB (original) para ~499 MB depois da lista, do CleanYourTV e de um reinício a frio (+360 MB de RAM residente recuperados) |
| Tela | Painel 4K, interface renderizada nativamente em 1920×1080 @ 60 Hz, densidade 320 dpi |
| ADB | A Depuração USB abre a porta 5555 por Wi-Fi e Ethernet. `ro.adb.secure=1` |
| Home | `com.google.android.tvlauncher` (leanback clássico do Android TV, não o launcherx do Google TV). Apenas `com.android.tv.settings/.system.FallbackHome` também reivindica HOME |

## O que funcionou

- **`pm disable-user` funciona** sem problemas para todos os pacotes em [`debloat.txt`](../../../../examples/grundig-50gfu7850b/debloat.txt). Após reinícios a frio, `pm list packages -d` continua idêntico.
- **O launcher é instalado** e assume a tela Início (`mFocusedApp`) de forma confiável em reinícios a frio. O CleanYourTV roda com ~38.3 MB de PSS (contra ~140–160 MB do conjunto do launcher original e ~140 MB do Google Backdrop com o processo de sandbox do Chromium).
- **Botões do controle:** Home, Input, Settings e as teclas de apps funcionam direto, sem nenhum serviço auxiliar extra.
- **TV ao vivo:** vai para `com.mediatek.wwtv.tvcenter/.nav.TurnkeyUiMainActivity` direto pelo menu Inputs do CleanYourTV.
- **Proteção de tela:** `com.google.android.backdrop` substituído por `com.gathin.tvhome/.ClockDream`.
- **Nomes nativos de dispositivos HDMI-CEC:**
  Neste firmware, o Settings do Android TV pré-atribui rótulos genéricos ("Game console", "Blu-ray") às portas em `tv_input_custom_labels`, o que sobrepõe os nomes transmitidos pelo CEC. Limpar essa configuração com:
  ```bash
  adb shell settings put secure tv_input_custom_labels '""'
  ```
  permite que o menu suspenso **Inputs** nativo do CleanYourTV mostre direto os nomes dos dispositivos HDMI-CEC conectados (por exemplo `PlayStation 5 · HDMI 2`, `BD HTS · HDMI 3`), sem precisar de um app complemento separado.

## Manter

- `fusion.android.tv.demo`: trata `android.intent.action.TV_INPUT_BUTTON` (a tecla Input do controle).
- `com.arcelik.tv.arcelikbacklight`: daemon persistente de controle da luz de fundo (preserva as configurações de imagem e brilho).
- `com.mediatek.tv.service`, `com.mediatek.tvinput`, `com.mediatek.wwtv.tvcenter`: framework central do sintonizador e do HDMI.
- `com.google.android.tungsten.setupwraith`: gerencia as credenciais de Wi-Fi e o estado da rede.
- `com.arcelik.ChannelEditor`: ferramenta de gerenciamento de canais de TV.
- Pacotes de fábrica, nunca abertos: `arcelik.factorymenu.hatone`, `com.mediatek.tv.factory`, `mediatek.factorymenu.ui`.

## Testado em

Grundig 50 GFU 7850 B (50", 4K, 2021/2022). Debloat aplicado, verificado em vários boots a frio e testado com dispositivos CEC conectados (PlayStation 5, sistema de home theater LG) e apps de streaming (Stremio, Netflix, YouTube TV, Spotify).
