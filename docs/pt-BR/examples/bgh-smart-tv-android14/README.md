> Tradução para o português do Brasil de [examples/bgh-smart-tv-android14/README.md](../../../../examples/bgh-smart-tv-android14/README.md). Em caso de divergência, prevalece a página em inglês.

# BGH Smart TV: Android TV 14, UKNV.260821.001

Este registro é de um único aparelho BGH real. O Android informa o modelo apenas como `BGH Smart TV`; o número do modelo comercial não foi registrado. Não considere que esta lista se aplica a todas as TVs BGH.

| Campo | Valor observado |
|---|---|
| Modelo informado pelo Android | `BGH Smart TV` |
| Android / SDK | 14 / 34 |
| Firmware display ID | `UKNV.260821.001` |
| RAM física informada pelo kernel | Aproximadamente 0,9 GiB |
| Início original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo do fabricante | `com.mediatek.wwtv.tvcenter` |

## Mudanças de pacotes e acompanhamento

Os sete pacotes em `debloat.txt` foram desativados para o usuário 0 em 2026-10-20. Uma verificação ao vivo do estado dos pacotes em 2026-10-25 confirmou que os sete continuavam desativados. O proprietário continuou usando o Início personalizado durante esse período; isto não é um teste de estresse controlado de cinco dias.

O Assistente foi desativado por escolha do proprietário, com perda esperada da busca por voz. Mantenha essa entrada comentada se os controles por voz forem usados. Nenhum pacote listado foi reativado durante o período registrado.

`com.smartdevice.recommendation` já estava desativado antes deste trabalho, por isso foi deliberadamente excluído. Outros pacotes vistos desativados no acompanhamento sem um registro correspondente da mudança inicial também foram excluídos.

O launcher (tela inicial) original foi desativado somente depois que o substituto foi instalado, selecionado como Início e verificado. Play Store, Play Services, teclado, serviços de transmissão e de entrada ficaram fora da lista. A TV ao vivo do fabricante foi mantida ativada. Uma tentativa de desativar um componente atualizador foi recusada pelo Android e não mudou o estado do componente; o componente não está incluído nesta lista. Uma configuração separada de atualização automática, escolhida pelo proprietário, não é reproduzida aqui.

## Comportamento do Início e da inicialização

A navegação normal pelo Início funcionou com um launcher personalizado à parte. Uma inicialização posterior do firmware ainda podia abrir a TV ao vivo do fabricante, apesar de o substituto ser o Início padrão.

Em 2026-10-25, um assistente de acessibilidade opcional nesse launcher personalizado foi testado durante uma reinicialização real: ele registrou um redirecionamento da TV ao vivo do fabricante para o Início e depois ficou inativo. O proprietário confirmou que o Início com relógio apareceu após a reinicialização. O assistente era limitado à janela de inicialização/despertar e parava de intervir na primeira tecla do usuário; ele não consumia teclas nem recuperava o conteúdo das janelas.

Essa observação pode ser útil ao testar o tratamento upstream de iniciar na tela inicial neste firmware. Ela **não** estabelece que o launcher upstream atual ou seu assistente foram instalados ou testados neste aparelho. Nenhuma implementação de assistente, APK, configuração de acessibilidade ou concessão automática de permissão é enviada nesta contribuição.

## Validação e limitações

- O Início, a grade de apps, o YouTube e as Configurações do Android foram abertos durante a configuração inicial. Uma troca de entrada HDMI foi feita; a reprodução protegida não pôde ser confirmada por captura de tela.
- O Início personalizado atualizado voltou depois da reinicialização. Abrir as Configurações pausou as consultas dos widgets e a renderização em segundo plano; depois, a navegação para o Início voltou ao launcher.
- A interface personalizada, os widgets online e as integrações de controle de dispositivos estão fora do launcher upstream e não são distribuídos aqui.
- Nenhum benchmark de antes/depois estabelece uma melhora de velocidade. Reduzir os limites de cache local de artes e a frequência de atualização dos widgets visíveis no launcher personalizado não é evidência de que os apps de streaming ficaram mais rápidos.
- A reprodução pelo sintonizador, todas as portas HDMI, a transmissão, o pareamento Bluetooth e todos os atalhos do controle remoto físico não passaram por testes completos de regressão depois da última atualização. Uma tecla injetada sozinha não é prova de um atalho do controle físico.
- Desative a depuração e revogue as autorizações de depuração quando a manutenção terminar, seguindo o procedimento normal de encerramento do repositório.

Esta contribuição contém apenas fatos sobre modelo/firmware, nomes de pacotes e notas de teste. Ela exclui intencionalmente capturas de tela, backups brutos, nomes pessoais, localizações, detalhes de rede, identificadores de dispositivo e credenciais.
