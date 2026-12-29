> Tradução para o português do Brasil de [docs/devices/philips-55pus6551.md](../../devices/philips-55pus6551.md). Em caso de divergência, prevalece a página em inglês.

# Philips 55PUS6551/12: troca de launcher e limpeza na mesma sessão

Este é o relato de um Philips `55PUS6551/12` europeu, não uma lista de debloat reutilizável. A limpeza,
a troca de launcher (tela inicial), a reinicialização a frio e as verificações do controle remoto foram
concluídas em uma única sessão, portanto os pacotes desativados não foram testados no uso ao longo de vários
dias. Não trate este relato como substituto da lista
[`philips-49pus6561`](../../../examples/philips-49pus6561/debloat.txt), mesmo que a plataforma e o firmware
coincidam: aquela lista mantém de propósito pacotes que este proprietário preferiu desativar.

## Firmware identificado

| Campo | Valor observado |
|---|---|
| Modelo comercial | Philips `55PUS6551/12` |
| Produto / placa | `QM16XE_U` / `QM163E`; `ro.tpvision.product.hwboard` é `2K16EU4_10` |
| SoC | MediaTek MT5890 (`mt5890`), `armeabi-v7a` |
| Android / SDK | Android TV 8.0.0 / 26 |
| Firmware | `QM163E.0.26.70.1`, build do Android `OPR5.170623.014`, incremental `026701` |
| Patch de segurança | 2019-09-01 |
| Início original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo | `org.droidtv.zapster/.playtv.activity.PlayTvActivity` |

É a mesma família de firmware QM163E/QM16XE_U do exemplo existente
[`philips-49pus6561`](../../../examples/philips-49pus6561/debloat.txt). Não é a plataforma TPM171E, mais
recente, usada pelas listas do 55PUS7503 e do 65PUS8102.

## O que foi desativado

Todas as alterações usaram `pm disable-user --user 0`; nada foi desinstalado. O estado final de desativados,
relido após a reinicialização, continha estes dez pacotes:

```
org.droidtv.tv.frameworklogger
org.droidtv.nettvbrowser
org.droidtv.contentexplorer
org.droidtv.nettvrecommender
org.droidtv.nettvapps
org.droidtv.nettv.market
org.droidtv.nettvregistration
com.google.android.feedback
com.google.android.tv.bugreportsender
com.google.android.tvlauncher
```

O launcher original só foi desativado depois que o launcher substituto abriu e foi confirmado como a
atividade de Início em foco. `org.droidtv.usagelogger` foi deixado ativado porque a ferramenta apontou uma
possível dependência de um serviço de entrada de TV. Os serviços de TV e de entradas, os serviços do controle
remoto e de Bluetooth, o teclado, a Play Store, o Play Services, o Chromecast, o Assistente, o atualizador de
firmware e os apps de streaming instalados foram mantidos ativados.

Diferentemente da lista compartilhada do QM163E, esta sessão desativou `org.droidtv.nettvbrowser` e
`org.droidtv.contentexplorer`. O conteúdo HbbTV/botão vermelho e a reprodução de mídia por USB não foram
testados depois disso, motivo pelo qual nenhum dos dois pacotes deve entrar em uma lista reutilizável a partir
deste relato.

## Início e validação

O launcher de referência foi compilado a partir do código-fonte e definido como o Início padrão. O
proprietário escolheu o Início ao ligar. Este firmware da Philips retoma `org.droidtv.zapster` brevemente
após uma inicialização a frio; em seguida, o assistente de Início ativado do launcher trouxe o Início para o
primeiro plano. Uma verificação de reinicialização sem apertar nenhuma tecla observou o launcher como a
atividade em execução depois dessa transição.

A configuração do launcher verificada usou `org.droidtv.zapster` como TV ao vivo e listou HDMI 1 a 4/MHL,
SCART, componente e TV ao vivo em Inputs. O proprietário confirmou no controle remoto físico o Início, o
volume + mantido pressionado, Input, Configurações e os botões dedicados de apps. A captura de tela final do
Início mostrou o launcher renderizado normalmente, sem cortes. As capturas da TV ao vivo saíram
protegidas/vazias, então o estado da atividade foi verificado no lugar.

Após a última reinicialização, `tools/adb-closed.py <tv ip>` informou que a porta TCP 5555 recusou a conexão.
A Depuração USB foi desligada e as autorizações de ADB foram revogadas.

## Limitações

Este relato registra apenas um resultado bem-sucedido na mesma sessão. Ele não estabelece o comportamento de
espera/despertar, a reprodução por HDMI com uma fonte conectada, a reprodução do sintonizador, o conteúdo
HbbTV/botão vermelho, a reprodução de mídia por USB nem a permanência do estado dos pacotes por vários dias.
Mantenha ou reative os pacotes acima se alguma dessas funções for necessária.
