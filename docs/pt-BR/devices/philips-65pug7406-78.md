> Tradução para o português do Brasil de [docs/devices/philips-65pug7406-78.md](../../devices/philips-65pug7406-78.md). Em caso de divergência, prevalece a página em inglês.

# Philips 65PUG7406/78: notas iniciais de compatibilidade do launcher

Verificado na TV real do dono em uma única sessão ADB. Isto **não é uma lista de debloat testada**: as mudanças de pacotes foram específicas do dono, e nenhum teste de estabilidade de vários dias nem de regressão de inicialização a frio foi concluído. Não copie as mudanças abaixo como uma lista segura de pacotes.

## Identifique o firmware exato

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Philips `65PUG7406/78` |
| Android / SDK | Android TV 11 / 30 |
| Versão de software | `TPM215L_R.105.000.097.000` |
| Data da build do software | 2024-11-25 |
| Patch de segurança do Android | 2024-11-01 |
| Modelo na tela Sobre | `2020/2021 UHD Android TV` |
| `ro.product.device` | `PH0M_EA_T32` |
| `ro.product.name` | `PH0M_LT_T32` |

O modelo genérico da tela Sobre não é o modelo de varejo. Confira os identificadores de firmware antes de aplicar qualquer lista futura a outro aparelho Philips.

## Transferência do HOME observada nesta unidade

A activity HOME original era `com.google.android.tvlauncher/.MainActivity`. Neste firmware, `cmd package set-home-activity` informava sucesso enquanto o launcher original ainda estava ativado, mas o HOME continuava resolvendo para o launcher original. Depois que o launcher substituto foi instalado e o launcher original foi desativado para o usuário 0, o HOME passou a resolver para `com.gathin.tvhome/.MainActivity` e o launcher foi verificado em execução.

Isto registra uma transferência bem-sucedida nesta unidade; não estabelece que toda TV Philips com Android 11 precise da mesma sequência. O teste do launcher usou o checkout de código-fonte `022c57da7c4f07466141229cb5625f6ae4fd7ba0`, portanto não é validação da branch main upstream atual.

## Mudanças de apps escolhidas pelo dono

Mais tarde, o dono desativou a TV ao vivo (`com.mediatek.wwtv.tvcenter`) e o Assistente / busca por voz (`com.google.android.katniss`). Foram preferências individuais, não um padrão recomendado. O efeito sobre canais de antena, controles de voz, troca de HDMI e atalhos do controle não foi totalmente testado.

Outros pacotes do fabricante e de recomendações foram alterados durante a mesma configuração, incluindo pacotes removidos para o usuário 0. A política de contribuição deste repositório usa listas reversíveis com `pm disable-user` e pede vários dias de uso antes de chamar uma lista de testada; por isso essas remoções específicas do dono propositalmente não foram transformadas em uma lista de debloat aqui.

## Limites da validação

- Confirmados o modelo da TV e os identificadores de software nas Configurações do Android.
- Confirmada a activity HOME original, instalado o launcher substituto e verificada a activity dele após a transferência.
- Nenhum teste de inicialização a frio, estabilidade de vários dias, busca de antena, reprodução de canais, troca de HDMI, casting ou controle físico completo foi feito após as mudanças de pacotes.
- O ADB foi usado para a configuração. Desligue a depuração e revogue as autorizações de depuração quando a manutenção terminar.
