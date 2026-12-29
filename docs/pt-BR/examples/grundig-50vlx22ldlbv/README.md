> Tradução para o português do Brasil de [examples/grundig-50vlx22ldlbv/README.md](../../../../examples/grundig-50vlx22ldlbv/README.md). Em caso de divergência, prevalece a página em inglês.

# Grundig 50VLX22LDLBV (Arçelik, `sinchon`)

| | |
|---|---|
| Modelo | Grundig 50VLX22LDLBV 50", informa-se como "Grundig Android TV"; board `CO3Plus`, device `sinchon`, fabricante ARCELIK, Holanda |
| SO | Android TV 11 (API 30), build `RTO1.240312.001`, MediaTek (`m7322`) |
| RAM | 1,4 GB. `MemAvailable` foi de 438 MB (de fábrica) para 582 MB depois da lista, do launcher e de um reinício |
| Tela | interface em 1920×1080, densidade 320, `display_density_forced` vazio |
| ADB | A Depuração USB sozinha abre a porta 5555, sem pareamento. `ro.adb.secure=1` |
| Home | `com.google.android.tvlauncher` (Android TV clássico). Só `com.android.tv.settings/.system.FallbackHome` também reivindica HOME |

A mesma plataforma da [`beko-b43b880b`](../../../../examples/beko-b43b880b/), em um build mais antigo (`RTO1.240312.001` contra
`RTO1.250922.001`). Este build vem sem o ACR da Anoki, os canais FAST e o app de canal de marca da Beko.

## O que funcionou

- **`pm disable-user` funciona** para todos os pacotes em [`debloat.txt`](../../../../examples/grundig-50vlx22ldlbv/debloat.txt). Depois de um reinício,
  `pm list packages -d` é idêntico, então este firmware não reativa nada no boot.
- **O launcher é instalado** por `pm install` sem aviso do verificador. O `launcher/build-and-install.sh` detecta
  `com.google.android.tvlauncher` sozinho. `dumpsys activity activities | grep mFocusedApp` mostra a nova tela Início
  na frente, também depois de um reinício.
- **A pílula de Entradas** lista HDMI 1–3 e TV ao vivo.
- **Teclas do controle:** Home, Input, Settings e as teclas de app funcionam todas com o launcher original
  desativado, sem `HOME_KEY_SERVICE` nem `INPUT_KEY_SERVICE`. As teclas reais foram apertadas no controle, não
  injetadas.
- **Proteção de tela:** defina-a como `com.gathin.tvhome/.ClockDream` antes de desativar
  `com.google.android.backdrop`.
- **Os temas** são enviados com `tools/theme.sh`; `nature-calm` com `tile_menu` e `app_library` foi verificado no
  aparelho.

## Mantenha

- `com.google.android.tungsten.setupwraith` não reivindica HOME neste build, mas `dumpsys wifi` mostra que ele é
  dono da rede Wi-Fi salva: desativá-lo tiraria a TV do Wi-Fi e do ADB.
- Os pacotes de controle, retroiluminação e TV da Arçelik e os pacotes de fábrica, como listados no cabeçalho de
  [`debloat.txt`](../../../../examples/grundig-50vlx22ldlbv/debloat.txt). Os pacotes de fábrica nunca foram abertos.

## Notas

- **O `HOME_KEY_SERVICE` custa a repetição de teclas.** Com o assistente vinculado, segurar o Volume + no
  controle real dava um passo por toque em vez de uma rampa; com ele desligado de novo, a rampa voltou. A mesma
  troca de [`docs/devices/tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md).
  Nenhuma tecla deste aparelho precisa do assistente.
- **O `power_on_home` não redirecionou a TV ao vivo aqui.** O aparelho liga direto na TV ao vivo
  (`com.mediatek.wwtv.tvcenter/.nav.TurnkeyUiMainActivity`), cerca de 4 s depois que a tela Início aparece. Com
  `power_on_home` e `HOME_KEY_SERVICE=1` ele ainda caiu na TV ao vivo; a causa não foi encontrada, e o
  dono manteve o comportamento do firmware. A tela Início está a um toque.
- **A tecla de energia faz um reinício completo**, não uma espera: o tempo ligado recomeça do zero depois de
  desligar e ligar.
- Testado em um aparelho.
