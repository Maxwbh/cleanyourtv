> Tradução para o português do Brasil de [examples/philips-50pud7406/README.md](../../../../examples/philips-50pud7406/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips PH0M_EA_T32: notas sobre uma unidade adicional

## Argentina — Philips 43PUD7407/77

**Situação: apenas observações de 2026-10-28–29; sem validação de vários dias nem após reiniciar.**
Android TV 11 / API 30, device PH0M_EA_T32, product PH0M_LT_T32, firmware
TPM215L_R.105.000.097.000, build RTM2.210929.098 / incremental 200321: a mesma build da primeira unidade
chilena em [debloat.txt](../../../../examples/philips-50pud7406/debloat.txt).

Este proprietário usou uma seleção mais restrita, **não a lista inteira ao lado deste arquivo**:
`org.droidtv.tv.frameworklogger`, `org.droidtv.nettv.market` (App Gallery sem uso) e `org.droidtv.gel`
passaram do estado padrão 0 para o estado disabled-user 3 no usuário 0, com APK/dados mantidos. Nenhum pacote
foi reativado para consertar uma regressão.

**O DAC (`org.droidtv.candeebug`) continuou ativado:** o CollectionService tinha vínculos ativos de
`org.droidtv`, `org.droidtv.icp` e `com.android.tv.settings.otapp`. Desativar o GEL reiniciou o processo
compartilhado deles; o DAC voltou com esses clientes. O PSS inteiro dele não deve ser contado como memória
economizada. Recomendações, Backdrop, Cast, voz, OTA e componentes de TV/entrada foram mantidos. As escolhas
adicionais da lista não foram validadas nesta unidade.

As prévias em vídeo da tela Início original passaram de ligadas para desligadas; o áudio continuou ligado. O
proprietário preferiu desligado, mas três rodadas de navegação por ADB em cada condição deram resultados
mistos: p95 mediano por rodada de 31,18 para 27,07 ms, jank agregado de 8,08% para 8,89%. Da mesma forma, as
rodadas com o logger não demonstraram uma melhoria consistente de renderização.

O proprietário confirmou Home/controle remoto, Configurações e YouTube depois das mudanças de pacotes. Uso de
vários dias, reinicialização, boot a frio, HDMI/CEC de verdade, canais, OTA, Cast e voz continuam sem teste.
Não ficou demonstrado que o engasgo no menu do próprio YouTube tenha sido resolvido. Estas notas de sessão não
tornam a lista ao lado um padrão validado para este modelo.
