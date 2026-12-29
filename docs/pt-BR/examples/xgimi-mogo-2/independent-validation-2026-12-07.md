> Tradução para o português do Brasil de [examples/xgimi-mogo-2/independent-validation-2026-12-07.md](../../../../examples/xgimi-mogo-2/independent-validation-2026-12-07.md). Em caso de divergência, prevalece a página em inglês.

# Validação independente do XGIMI MoGo 2 Pro

Data: 2026-12-07

## Aparelho

- XGIMI MoGo 2 Pro (modelo MoGo, device xgimiapollo)
- Android TV 11
- Build do firmware: RTT0.211222.001.2.13.192 release-keys
- Modo de exibição nativo: 1920 × 1080 a 60 Hz

Este é um teste independente de um segundo aparelho da mesma família de modelos. Ele complementa o teste curto da segunda unidade documentado no pull request principal.

## Estado de pacotes adicional

Os seguintes pacotes foram desativados para o usuário 0 e verificados no inventário de pacotes desativados após reiniciar:

- `com.xgimi.burnin`
- `com.xgimi.minitvfactory`
- `com.xgimi.atvwifiverify`
- `com.google.android.partnersetup`
- `com.google.android.onetimeinitializer`
- `com.android.printspooler`
- `com.google.android.syncadapters.calendar`
- `com.google.android.marvin.talkback`
- `com.xgimi.upgrade`
- `com.google.android.katniss`

Os oito primeiros se sobrepõem aos grupos de fábrica/configuração/serviços ociosos adicionados pelo PR principal. O atualizador de firmware e o Assistente também foram desativados neste aparelho. São desativações de pacotes reversíveis no nível do usuário, não desinstalações.

## Assistente e reconhecimento de fala

Antes da desativação, `com.google.android.katniss` registrava os componentes `VoiceInteractionService`, `RecognitionService` e de hotword do Assistente da TV.

Depois de desativar o pacote para o usuário 0 e revogar a permissão `RECORD_AUDIO` dele, consultar o Android por `android.speech.RecognitionService` retornou:

```
No services found
```

Isso confirma que o Katniss já não registra um serviço de reconhecimento de fala do Android neste aparelho. Consequentemente, a função de microfone do controle/busca por voz fica indisponível.

O Google Text-to-Speech (`com.google.android.tts`) continua instalado.

## Componentes do sistema preservados

Os seguintes pacotes foram verificados como ativados:

- Chromecast Built-in: `com.google.android.apps.mediashell`
- Google TV Smart Connect: `com.google.android.apps.nbu.smartconnect.tv`
- Serviço de hardware da XGIMI: `com.xgimi.xgimiservice`
- Serviço ToF da XGIMI: `com.xgimi.tof`
- Serviço de teclas da XGIMI: `com.xgimi.misckey`

## Retrato da memória após reiniciar

Capturado 665 segundos depois de reiniciar:

| Métrica | Valor |
|---|---:|
| RAM total | 1,959,872 kB |
| MemAvailable | 743,400 kB (~726 MiB) |
| MemFree | 89,080 kB |
| Cached | 785,192 kB |
| Swap total | 262,140 kB |
| Swap livre | 257,904 kB |

`MemAvailable` é a estimativa útil da memória disponível para os aplicativos; `MemFree` sozinho exclui o cache recuperável.

## Ressalva sobre o tempo de boot

Desativar o Katniss remove os componentes de Assistente, hotword e reconhecimento de fala dele da configuração ativa de pacotes. Isso pode reduzir o trabalho em segundo plano durante a inicialização. No entanto, não há uma medição comparável de duração do boot antes/depois, e `dumpsys bootstat` não é exposto neste firmware. Portanto, um boot mais rápido não é declarado como um resultado medido.

## Escopo do teste

Os estados dos pacotes, a activity HOME padrão, a conectividade ADB, os estados preservados dos pacotes e a ausência de serviços de reconhecimento de fala registrados foram verificados após reiniciar. Este retrato foi tirado cerca de 11 minutos depois de reiniciar; ainda não é um teste de confiabilidade de vários dias. Reprodução real de mídia, foco automático e imagem/som ao vivo pelo HDMI não foram medidos de forma independente nesta rodada de testes.
