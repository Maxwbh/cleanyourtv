> Tradução para o português do Brasil de [examples/wanbo-x5-pro/README.md](../../../../examples/wanbo-x5-pro/README.md). Em caso de divergência, prevalece a página em inglês.

# Projetor Wanbo X5 Pro (plataforma Skyworth HP4609, Amlogic, Google TV 14)

Notas sobre o stick Google TV embutido no Wanbo X5 Pro. O stick é um design de referência **Skyworth HP4609**
(`HP4609-Skyworth`), também vendido sozinho como "4K Google TV Stick", então um aparelho de outra marca
com o mesmo `ro.product.name` muito provavelmente traz o mesmo conjunto de pacotes.

Tudo abaixo foi lido do aparelho no Android 14 / `UKG3.260128.001.C3.3.5_20260723`.

## Informações do aparelho

| Campo | Valor |
|---|---|
| Modelo | `4K Google TV Stick` (o stick embutido do Wanbo X5 Pro) |
| Marca / fabricante | `Skyworth` / `SkyworthDigital` |
| Product / device | `HP4609-Skyworth` / `YYT` |
| Placa / plataforma | `HP46BY4` / `HP46B` (Amlogic) |
| SoC | Amlogic, GPU Mali (`ro.hardware.egl=mali`, `ro.hardware.vulkan=amlogic`) |
| Android / SDK | `14` / `34` |
| Build | `UKG3.260128.001` / `C3.3.5_20260723`, `user/release-keys` |
| **Primeiro nível de API** | **`30`**: o stick saiu com o Android 11 e foi atualizado para o 14 |
| ABI do espaço de usuário | somente `armeabi-v7a` (`ro.product.cpu.abilist64` está vazio) |
| RAM | ~1.9 GB, 320 dpi, 1920×1080 |
| OTA | Partições A/B (`ro.product.ab_ota_partitions` lista `boot`, `system`, `vendor`, `vbmeta`, …) |

O primeiro nível de API 30 é o motivo de notas escritas antes da atualização para o 14 descreverem este
aparelho como Android TV 11. O id do build não muda entre as duas unidades testadas (Austrália, México).

## Não há entradas HDMI nem sintonizador na camada do Android

O projetor tem portas HDMI; o **stick não as vê**. Elas são tratadas pelo MCU do próprio projetor, então
nada no Android as expõe:

```
$ adb shell dumpsys tv_input
  mHdmiDeviceList:
  mHdmiInputIdMap: id -> inputId
```

Os dois estão vazios, e não há `TvInputService` para um sintonizador. Consequências para o launcher:

- A **pílula Entradas não tem nada a listar** e pode ser ocultada com `show_inputs_pill: false`.
- Não há `live_tv_package` a definir, nem `boot_to_live_tv`.
- Um cartão no estilo "Sources" que leia o `TvInputManager` aparecerá vazio neste aparelho.

A troca para uma fonte HDMI é feita com o controle do próprio projetor, fora do Android.

## Controles do projetor expostos como configurações globais

O firmware da Skyworth expõe o hardware do projetor por meio de `settings global`:

| Chave | Valor visto | Observações |
|---|---|---|
| `sdt_projector_show_vol` | `1` | Confirmado: faz aparecer o **OSD de volume do próprio projetor** no lugar do do Android |
| `sdt_set_volume` | `-1` | Encaminhado ao MCU com `show_vol` |
| `sdt_volume_muted` | `-1` | O mesmo |
| `sdt_projector_screensaver` | `0` | Valor encontrado no aparelho; não testado com outros valores |
| `sdt_projector_dis_lan` | `1` | Valor encontrado no aparelho; não testado com outros valores |
| `sdt_projector_flag` | `1` | Valor encontrado no aparelho; não testado com outros valores |
| `sdt_projector_set_timeout` | `1` | Valor encontrado no aparelho; não testado com outros valores |
| `sdt_set_sleep_timeout` | `1` | Valor encontrado no aparelho; não testado com outros valores |

Só está confirmado que `show_vol` muda o que aparece na tela. Os demais foram registrados porque não estão
documentados em nenhum outro lugar e são o primeiro lugar a olhar quando um projetor se comporta de forma
estranha depois de uma redefinição.

## O volume passa pelo projetor, não pelo HDMI-CEC

```
$ adb shell dumpsys hdmi_control
  mCecLocalDevices: 4
  mHdmiCecVolumeControlEnabled: 0
  mOneTouchPlayEnabled: true
  mAutoDeviceOffEnabled: true
```

O controle de volume por CEC está **desligado** neste firmware, o que é consistente com os globais de volume
`sdt_*` acima: o volume é desenhado pelo OSD do próprio projetor, não pelo Android. O `logcat` mostra o
projetor no barramento CEC como um dispositivo chamado `Wanbo` no endereço físico `0x2000`.

## Proteção de tela

O Ambient Mode (`com.google.android.apps.tv.dreamx`) é desativado fora da lista (veja a seção sobre desfazer) e substituído por um dream instalado por sideload:

```
$ adb shell settings get secure screensaver_components
  <your.package>/<your.package>.ClockDream
```

Duas coisas que vale saber neste firmware:

- `screensaver_timeout` é `null`, então o tempo de inatividade é o padrão do framework.
- Se o dream substituto for desinstalado, `screensaver_components` continua apontando para ele e a tela
  simplesmente nunca apaga. Aponte-o então para `com.google.android.apps.tv.dreamx/.DreamActivity` (depois de
  reativar o pacote).

## Atualizações de firmware

`com.sdt.ota` (2.6.0, com um `BootReceiver`) e `com.sdt.upgrade` são os atualizadores da Skyworth. A lista
deixa os dois **ativos** de propósito. Como as partições são A/B, uma atualização é instalada no slot inativo;
se ela não inicializar, o aparelho volta ao anterior na inicialização seguinte. O que uma atualização de fato
desfaz é o debloat: execute `tools/check.py` depois de uma.

## Desvio do debloat

Atualizações da Play Store reativam pacotes que a lista tinha desativado. Visto neste aparelho em 2026-10-29:
`com.google.android.katniss` (Google Assistente, atualizado naquela manhã) e
`com.google.android.marvin.talkback` voltaram ligados, o que o `check.py` informou como `drift: 2 of 29` e o
`--fix` restaurou. Espere que o `katniss` se desvie de novo com atualizações do Assistente; uma execução
periódica do `check.py` é a proteção barata.

## Teclas do controle

Os keycodes dos quatro botões de apps e da engrenagem Settings estão no cabeçalho de `debloat.txt`. Foram
capturados na segunda unidade depois que o `launcherx` foi desativado, que é quando o firmware passa a enviar
keycodes brutos em vez de encaminhar para o launcher original.

Os botões físicos de foco automático e correção de trapézio do projetor passam por
`com.sdt.projector.observer` e funcionam com qualquer launcher. A lista mantém esse pacote exatamente por esse
motivo.

## Desempenho neste aparelho

Medido com `dumpsys gfxinfo` na tela Início, oito toques no D-pad, duas vezes por build.

- **Ocioso não custa nada:** três segundos sem entrada renderizam **0 quadros**.
- A thread de UI mede **0.1 ms** por quadro. O código do próprio launcher não é o gargalo.
- Os quadros chegam em torno de **42 ms**, cerca de 2.5 intervalos de vsync a 60 Hz; a tela está confirmada em
  60.00 Hz, então não é um modo de 24 Hz sendo confundido com engasgo.
- **O teto é o pipeline de exibição, não a GPU:**

```
$ adb shell dumpsys SurfaceFlinger | grep -E "HWC missed|GPU missed"
HWC missed frame count: 3494
GPU missed frame count: 9
```

  `HWC missed` conta quadros que o compositor de hardware não conseguiu apresentar. Quando ele supera muito o
  `GPU missed`, a otimização do lado do app está esgotada; o `docs/TROUBLESHOOTING.md` tem a entrada sobre o
  que isso significa para ajustes.

A única mudança que moveu o número neste aparelho foi o backend Skia:

```
$ adb shell setprop debug.hwui.renderer skiavk   # p50 42 ms -> 34 ms, jank 13.7% -> 10.5%
```

É uma propriedade de depuração e é zerada na reinicialização.

## Desfazer

`TV_HOST=<tv ip> tools/restore.sh examples/wanbo-x5-pro/debloat.txt com.google.android.apps.tv.launcherx`
reativa a lista e o launcher original. Dois pacotes são desativados fora da lista e **não** estão nela:
`com.google.android.apps.tv.dreamx` (Ambient Mode) e `com.google.android.tv.axel` (desativado de fábrica).
Reative-os à mão se quiser tê-los de volta.
