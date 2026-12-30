> Tradução para o português do Brasil de [docs/devices/toshiba-shandao-android11.md](../../devices/toshiba-shandao-android11.md). Em caso de divergência, prevalece a página em inglês.

# Toshiba Android TV 11 (Vestel `shandao`): o relatório por trás da sua lista

Uma leitura relatada por um proprietário em 2026-10-25 (#1829), feita com o app de celular (0.3.4) antes de
qualquer alteração, e a lista que o mesmo proprietário enviou para aquele aparelho entrou em 2026-11-07
([#3382](https://github.com/Gathin23/cleanyourtv/pull/3382)): esta página é a leitura, e o que
aplicar é [`examples/toshiba-shandao-atv11/`](../../../examples/toshiba-shandao-atv11/debloat.txt) -
mesma unidade, mesmo firmware. O Android o identifica como marca `Toshiba`, fabricante `My`, dispositivo
`shandao`, Android 11 / SDK 30, firmware
`Toshiba/EMIR_Toshiba/shandao:11/RTM6.230109.207/10391326:user/release-keys`, com 138 pacotes de sistema
e o Início original em `com.google.android.tvlauncher` (Android TV Leanback). Nem o relatório nem a
lista informam o modelo comercial: a string do modelo diz apenas `Android TV`.

É a terceira unidade da família Vestel `shandao` no repositório.
[examples/cecotec-shandao](../../../examples/cecotec-shandao/README.md) é a mesma placa `shandao` no Android
TV 14 (MediaTek), e sua segunda unidade já é uma Toshiba (65QA7D63DG, Noruega, `UKNV.260528.001`,
onde o `com.google.android.tvrecommendations` volta ativado a cada inicialização); este aparelho tem o
firmware mais antigo do Android TV 11, com Freeview. A lista própria deste aparelho é
[examples/toshiba-shandao-atv11](../../../examples/toshiba-shandao-atv11/), cujos três apps do Google são
tudo o que ela desativa; a placa mais próxima com uma lista testada, que não é esta, é
[examples/toshiba-cosmos-android-tv](../../../examples/toshiba-cosmos-android-tv/) (Vestel Cosmos170
`yeoksam`, Android TV 11, Espanha): seus grupos cobrem a telemetria da Vestel e a demonstração de loja citadas
abaixo. Não aplique uma lista só porque a marca ou o nome da placa coincidem.

## O que a leitura mostrou

| Pacote | Estado | O que é |
|---|---|---|
| `com.vestel.smartlogger` | padrão | análise de dados da Vestel |
| `com.vestel.vestelreporter` | padrão | envio de telemetria da Vestel |
| `com.vestel.smartcenter` | padrão | o app que a nota da Cecotec observou: sem interface, `GET_TASKS` + `INTERNET` |
| `com.mediatek.tv.freeviewplay` | padrão | orquestração do Freeview Play |
| `com.google.android.tvrecommendations` | padrão | fileiras de recomendação do launcher (tela inicial) original |
| `com.google.android.feedback` | padrão | relatórios de falhas / feedback |
| `com.amazon.amazonvideo.livingroom` | padrão | Prime Video |
| `fusion.android.tv.demo` | padrão | loop de demonstração de loja |
| `uk.co.freeview.*` (14 pacotes) | desativados | serviços de catch-up e de apoio do Reino Unido |

O relatório traz apenas nomes de pacotes e estados; as descrições vêm das notas da Cecotec e da Cosmos
para os mesmos pacotes. Todo pacote `uk.co.freeview.*` vem desativado de fábrica neste firmware
Freeview (mercado do Reino Unido), o mesmo comportamento que as duas pastas registram. Uma lista não pode
incluí-los: o `disable.sh` não teria nada a fazer, e o `tools/restore.sh` os reativaria.

O app de celular não encontrou nenhum perfil correspondente, e a troca de Início foi bloqueada no assistente de
configuração do Wi-Fi (`WIZARD_WIFI`): o assistente é dono do Wi-Fi salvo, a mesma situação descrita em
[a nota do XGIMI](xgimi-xr13a.md), e o app deixa o assistente ativado. Nenhum launcher foi
instalado e nenhum pacote foi alterado durante a leitura.

## A partir daqui

Os candidatos que o relatório cita - a telemetria da Vestel, `com.google.android.tvrecommendations`,
a demonstração de loja - são os grupos que a lista da Cosmos já desativa, e os apps de catch-up do Freeview
não precisam de nada, pois já estão desligados. A lista que este aparelho traz agora não os inclui:
[examples/toshiba-shandao-atv11](../../../examples/toshiba-shandao-atv11/debloat.txt) desativa
`com.google.android.play.games`, `com.google.android.videos` e
`com.google.android.youtube.tvmusic`, deixa a Netflix comentada e não toca em nenhum pacote da Vestel nem da
MediaTek; portanto, um proprietário que queira também a telemetria e a demonstração de loja desligadas
adiciona essas linhas à mão, usando a lista da Cosmos como ponto de partida testado. A pasta é provisória até
que esse proprietário relate uma reinicialização, como pede [docs/workflows/tv-list.md](../workflows/tv-list.md).
