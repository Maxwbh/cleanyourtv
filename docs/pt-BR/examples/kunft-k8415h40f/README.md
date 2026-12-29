> Tradução para o português do Brasil de [examples/kunft-k8415h40f/README.md](../../../../examples/kunft-k8415h40f/README.md). Em caso de divergência, prevalece a página em inglês.

# KUNFT K8415H40F (Changhong redwood, Android TV 11)

| Campo | Valor observado |
|---|---|
| Modelo / dispositivo / produto no Android | `AI PONT` / `redwood` / `DVB92KT`, fabricante Changhong |
| Android / API | 11 / 30 |
| Firmware | `RTM9.241015.127` |
| Placa | MediaTek `mt5867` |
| RAM | `MemTotal: 934540 kB`, cerca de 1 GB |
| Tela | 1280×720, 213 dpi |
| Home original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo / player HDMI | `com.mediatek.wwtv.tvcenter` |

Um aparelho, testado em 2026-11-02: três lotes com uma captura de tela depois de cada um e três reinícios. Não foi um
período de uso de vários dias.

## Aplicar e desfazer

```sh
TV_HOST=<tv ip> tools/disable.sh examples/kunft-k8415h40f/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/kunft-k8415h40f/debloat.txt com.google.android.tvlauncher
```

## Launcher

`launcher/build-and-install.sh` com `HOME_KEY_SERVICE=1` instalou o launcher de referência, definiu-o como Início
e desativou o `tvlauncher`. `cmd package query-activities` então listou apenas `com.gathin.tvhome` e o
`FallbackHome` do framework, e `mFocusedApp` nomeou o novo launcher. Inputs lista HDMI 1, HDMI 2,
HDMI 3, AV e Live TV. HDMI 1 e Live TV abrem `com.mediatek.wwtv.tvcenter`. Nenhum dispositivo HDMI estava
conectado, então a imagem de uma fonte HDMI não foi verificada.

`config.json` guarda a dock do aparelho de teste e as configurações de inicialização abaixo. Envie-o com
`tools/theme.sh examples/kunft-k8415h40f`, ou defina os mesmos valores em
`launcher/app/src/main/res/values/config.xml` antes de compilar.

## Ligar a TV cai na TV ao vivo, e a troca com o volume ao manter pressionado

Todo boot a frio termina na TV ao vivo: `FallbackHome`, depois o app Home, depois
`com.homwee.factory/com.gdch.hotel.ui.ProtocolActivity`, depois `com.mediatek.wwtv.tvcenter` cerca de 15 s
mais tarde. O firmware deste aparelho faz isso sozinho; ninguém abriu o pacote de fábrica.

Duas configurações foram testadas aqui, cada uma com o assistente vinculado (`HOME_KEY_SERVICE=1`):

| Configurações | Ao ligar | Volume Up mantido pressionado no controle real |
|---|---|---|
| `power_on_home` true, `key_filter` true | Tela inicial (a TV ao vivo é mandada de volta em um segundo) | um passo por toque |
| `power_on_home_always` true, `power_on_home` false, `key_filter` false | Tela inicial (a TV ao vivo é mandada de volta em um segundo, verificado depois de um reinício) | sobe em rampa, como sem assistente |

A primeira linha é a troca descrita em `docs/devices/tcl-55p71b-g09-key-repeat.md`. A segunda linha é a configuração
que `examples/chiq-ai-pont/README.md` usa no CHiQ com Android 11, e ela também funcionou neste aparelho. Não
combine `power_on_home` com `key_filter` false: a nota do CHiQ explica o porquê.

Com `key_filter` false, os botões Início, Input e de apps do controle continuaram funcionando, pressionados pelo proprietário no
controle real. Neste firmware, os próprios serviços da TV atendem esses botões, não o assistente.

## O botão de engrenagem

A engrenagem envia `KEYCODE_SETTINGS` (scancode 92). `com.mediatek.wwtv.tvcenter` o trata e inicia
`com.android.tv.settings/.MainSettingsSecond`, um painel curto de *Device Preferences* só com Picture e
Sound. O menu Settings completo é a pílula Configurações do launcher. Remapear a engrenagem com
`settings_key_keycodes` exigiria `key_filter`, e isso custaria a rampa de volume.

## Memória

Medido cerca de 12 minutos depois de um reinício, logo depois de enviar um tema com `advanced_effects` ligado:
`com.gathin.tvhome` com 55 MB de PSS e `MemAvailable` em 316 MB.
