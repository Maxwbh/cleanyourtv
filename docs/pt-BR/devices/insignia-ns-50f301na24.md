> Tradução para o português do Brasil de [docs/devices/insignia-ns-50f301na24.md](../../devices/insignia-ns-50f301na24.md). Em caso de divergência, prevalece a página em inglês.

# Insignia NS-50F301NA24: inventário e notas de debloat

Esta é uma **nota de aparelho, não uma lista de debloat testada de `examples/`**. Em 2026-10-22, o ADB foi usado
para ler as propriedades do aparelho e os nomes dos pacotes instalados. Em 2026-10-31, o dono aprovou três lotes de
desativação reversíveis. Treze pacotes foram desativados; um pacote protegido foi deixado ativado. Nada foi
desinstalado. Isto não foi um teste de vários dias.

## Identifique o firmware

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Insignia NS-50F301NA24 (informado pelo dono) |
| `ro.product.model` / `ro.product.device` | `AFTDCT31` / `duckie` |
| Fire OS / Android / SDK | Fire OS 7 / Android 9 / 28 |
| Build display do inventário inicial | `PS7715.5585N` |
| `ro.adb.secure` | `1` |

O modelo interno e o build correspondem à [lista do Insignia NS-55F301NA25](../../../examples/insignia-ns55f301na25/debloat.txt),
mas este é um SKU de varejo diferente e não foi testado ao longo do tempo. O inventário completo, somente de
leitura, continha 260 pacotes e é mantido localmente no arquivo ignorado `work/installed-packages.txt`; ele não
está incluído aqui. Em 2026-10-31, a TV informou o build `PS7717.5741N`.

## Proposta conservadora

Todos os pacotes abaixo estavam presentes no inventário. Eles são apenas candidatos para revisão; esta nota não é
uma autorização para desativá-los. As descrições de telemetria e publicidade seguem a lista do Insignia irmão e as
notas do Fire OS 7; as funções neste modelo de varejo não foram verificadas.

Telemetria e medição de publicidade:

- `com.amazon.tv.acr` — reconhecimento automático de conteúdo.
- `com.amazon.client.metrics` e `com.amazon.client.metrics.api` — métricas do cliente.
- `com.amazon.dp.logger` — registro de diagnóstico da Amazon.
- `com.amazon.perfcollection` e `com.amazon.perfc` — coleta de desempenho.
- `com.amazon.tv.fw.metrics` e `com.amazon.wirelessmetrics.service` — métricas de firmware e de rede sem fio.
- `com.amazon.hybridadidservice` — serviço de ID de publicidade.

Promoções e recomendações:

- `com.amazon.media.recommendations` — recomendações da tela inicial original.
- `com.amazon.tv.democontent.provider` — conteúdo de loja/demonstração.
- `com.amazon.sneakpeek` — prévias promovidas.

Somente se o dono não usar o Amazon Shopping:

- `com.amazon.shoptv.client`
- `com.amazon.shoptv.firetv.client`

Não adicione `com.amazon.device.metrics` nem `com.amazon.ftvads.deeplinking` a uma lista proposta: notas do Fire
OS 7 sobre aparelhos relacionados informam que eles são protegidos. `com.amazon.device.logmanager` e
`com.amazon.device.crashmanager` também ficam de fora para preservar os diagnósticos.

## Pacotes a manter ativados

A proposta exclui estes pacotes e funções instalados:

- Amazon Home: `com.amazon.tv.launcher` e `com.amazon.firehomestarter`.
- System UI: `com.android.systemui`.
- TV ao vivo, sintonizador e entradas: `com.amazon.tv.livetv`, `com.amazon.mediatek.livetv`,
  `com.amazon.tv.channelscan`, `com.amazon.franktvinput`, `com.mediatek.tvinput`,
  `com.mediatek.tvinputservice.arbitratorservice` e `com.amazon.tv.settings.v2`.
- Os serviços do controle remoto e do Bluetooth não são candidatos; o teclado do controle `com.amazon.tv.ime`
  continua ativado.
- Aplicativos de streaming, Alexa, transmissão (cast) e atualizações de firmware, incluindo
  `com.amazon.device.software.ota`, `com.amazon.device.software.ota.override` e
  `com.amazon.tv.forcedotaupdater.v2`.

Mantenha o Amazon Home ativado neste Fire TV. Mais tarde, o dono pediu para usar o launcher (tela inicial)
personalizado como Início. `cmd package set-home-activity` retornou
`Success`, mas o Início continuou sendo resolvido para o `com.amazon.tv.launcher/.ui.HomeActivity_vNext` da
Amazon. O Amazon Home foi deixado ativado e definido de volta como o padrão explícito. O launcher personalizado foi
instalado como um aplicativo aberto manualmente; nenhum contorno para tomar o lugar dele foi usado.

## Lotes de desativação aprovados

Os estados originais de ativado/desativado foram registrados localmente antes das mudanças. Cada pacote foi tratado
com `pm disable-user --user 0`; nenhum foi desinstalado.

Lote 1:

- Desativados: `com.amazon.tv.acr`, `com.amazon.client.metrics.api`, `com.amazon.dp.logger`,
  `com.amazon.perfcollection`, `com.amazon.perfc`, `com.amazon.tv.fw.metrics`,
  `com.amazon.wirelessmetrics.service` e `com.amazon.hybridadidservice`.
- Deixado ativado: `com.amazon.client.metrics`; o Fire OS recusou a desativação por ser protegido.

Lote 2:

- Desativados: `com.amazon.sneakpeek`, `com.amazon.tv.democontent.provider`, `com.amazon.shoptv.client`
  e `com.amazon.shoptv.firetv.client`.

Lote 3:

- Desativado: `com.amazon.media.recommendations`.

Depois dos lotes e de uma reinicialização, o dono relatou que o Início, um aplicativo de streaming, o HDMI, a TV ao
vivo e a reinicialização funcionaram. A Alexa não foi testada. Os 13 pacotes desativados ainda apareciam como
desativados em uma verificação posterior por ADB. Este é um relato de uma única sessão, não uma validação de vários
dias.

## Limites da validação

O inventário e os estados dos pacotes foram lidos por ADB. O dono relatou verificações básicas de Início,
streaming, HDMI, TV ao vivo e reinicialização; voz, transmissão (cast), qualidade de imagem por HDMI, recepção do
sintonizador ao longo do tempo e uso por vários dias não foram verificados de forma independente. Mantenha isto
como uma nota de aparelho até que a lista tenha sido usada por vários dias e os resultados sejam confirmados.
