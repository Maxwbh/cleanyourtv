> Tradução para o português do Brasil de [examples/hisense-amlogict963-android9/README.md](../../../../examples/hisense-amlogict963-android9/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense VIDAA_TV / AMLOGICT963 (China, Android 9)

Esta é uma lista de debloat conservadora para um aparelho do mercado chinês. Não foi possível estabelecer o
modelo comercial dele pelo software da TV. Confira o dispositivo e a build antes de aplicá-la; a
[nota sobre a troca da tela Início](../../devices/hisense-amlogict963-android9.md) existente traz o
fingerprint da build observada e explica por que as listas MT9653 não são intercambiáveis com esta.

| Campo | Valor observado |
|---|---|
| Modelo / dispositivo Android | `VIDAA_TV` / `AMLOGICT963` |
| Android / build | 9 (API 28) / `PPR1.180610.011.07.02.70.02` |
| Software da TV | `V0011.00.01L.P0926` |
| Home original / TV ao vivo | `com.jamdeo.tv.vod` / `com.jamdeo.tv.livetv` |

Os cinco pacotes em `debloat.txt` foram desativados para o usuário 0, não desinstalados.
O serviço de anúncios foi desativado antes do lote de 2026-10-27; os outros quatro foram aplicados com
`tools/disable.sh` em dois pequenos lotes naquele dia. O proprietário conferiu a imagem de TV ao vivo/HDMI,
o controle físico, a voz, a transmissão (casting), o Bluetooth e a página de atualização do sistema. Depois
de duas reinicializações, o ADB e a tela Início escolhida voltaram, e os pacotes continuaram desativados. Em
2026-11-03, o proprietário não relatou problemas depois de uma semana de uso comum; uma verificação somente
leitura encontrou de novo os mesmos pacotes desativados.

O launcher original e os serviços de TV/entrada continuam ativados. Os pacotes de voz, transmissão,
Bluetooth e atualização de firmware também continuam ativados. `com.android.bluetooth` já estava desativado
nesta unidade antes do teste e está deliberadamente ausente desta lista; o proprietário relatou que os
periféricos Bluetooth continuavam funcionando. Não copie esse estado desativado preexistente para outro
aparelho.

```bash
TV_HOST=<tv ip> tools/disable.sh examples/hisense-amlogict963-android9/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/hisense-amlogict963-android9/debloat.txt com.jamdeo.tv.vod
```
