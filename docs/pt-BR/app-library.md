> Tradução para o português do Brasil de [docs/app-library.md](../app-library.md). Em caso de divergência, prevalece a página em inglês.

# Biblioteca de aplicativos

## Modo de seleção opcional

Defina `"app_library_selection": true` junto com `"app_library": true` em um tema,
ou ative os dois booleanos em `config.xml`, para usar a biblioteca como seletor do que aparece na tela
inicial. Ele vem desativado por padrão, e o comportamento padrão descrito abaixo não muda.

No modo de seleção, OK liga e desliga a marca de seleção verde. Os aplicativos marcados vêm primeiro; os dois
grupos ficam em ordem alfabética pelo nome exibido, segundo o idioma da TV. Depois de ocultar um
aplicativo, o foco continua por perto, no próximo aplicativo (ou no anterior, se for o último), em vez
de acompanhar o aplicativo oculto até o segundo grupo. Ao adicionar um aplicativo, o foco vai para ele
no grupo dos marcados. As ações de manter OK pressionado não existem nesse modo; ele controla apenas os
atalhos da tela inicial e nunca desinstala aplicativos.

## Opcional: OK abre qualquer aplicativo

Defina `"library_ok_opens": true` junto com `"app_library": true` quando a biblioteca for o lugar onde você
abre os aplicativos que um tema mantém fora da tela inicial com `hidden_apps`. OK passa então a abrir qualquer
aplicativo, não só os que estão na tela inicial. Mantenha OK pressionado para Adicionar à tela inicial ou Remover
da tela inicial, como antes. Os cartões que não estão na tela inicial perdem a linha "Adicionar à tela inicial"
(um aplicativo novo mantém o ponto verde), e a dica passa a ser "Pressione para abrir" para todos. Vem
desativado por padrão e, com `app_library_selection` também ativado, o modo de seleção prevalece.

## Comportamento padrão

Defina `"app_library": true` no `config.json` de um tema ou ative o booleano `app_library`
em `config.xml`. Vem desativado por padrão. Um pequeno botão de vidro em forma de pílula aparece depois da
última fileira de aplicativos da tela inicial.

A biblioteca horizontal lista os aplicativos instalados que têm uma activity de abertura de TV ou uma activity
comum do Android, dando preferência à de TV quando existem as duas. Serviços e aplicativos sem activity de
abertura ficam de fora. Aplicativos Android comuns ainda podem exigir toque ou mouse.

Os aplicativos que não estão na tela inicial vêm primeiro. Os instalados pela primeira vez nos últimos sete
dias abrem esse grupo, do mais novo para o mais antigo, com um ponto verde; os demais ausentes ficam em ordem
alfabética. Em seguida vêm, em ordem alfabética, os que já estão na tela inicial, com uma marca de seleção e um
tom sutil. Atualizar um aplicativo existente não o marca como novo.

- Pressione OK em um aplicativo ausente para adicioná-lo à tela inicial. O foco avança para o próximo ausente,
  sem acompanhar o novo atalho pelo catálogo.
- Pressione OK em um aplicativo marcado para abri-lo.
- Mantenha OK pressionado para Abrir, Adicionar à tela inicial ou Remover da tela inicial e Informações do app.
  O menu usa os mesmos recursos da lista suspensa de Entradas e fica sobre o cartão selecionado.
- Voltar fecha primeiro o menu e depois a biblioteca. Baixo na última fileira da tela inicial ou
  Direita no último aplicativo chega ao botão da biblioteca; Cima volta para a última fileira.
  Em hebraico a direção horizontal é espelhada, então é Esquerda no último aplicativo que chega a ele.

Com `"library_button": true`, a biblioteca também ganha um botão redondo na barra superior. Adicione
`"show_library_pill": false` para remover a pílula depois da última fileira; o botão passa a ser a entrada, e
Baixo na última fileira e Direita no último aplicativo (Esquerda em hebraico) ficam onde estão.

Com `tile_menu` ativado, manter OK pressionado em um bloco da tela inicial também oferece Remover da tela
inicial, ao lado de Adicionar ao dock (com `dock_row`), Mover e Informações do app.
A tecla Menu do controle abre esse mesmo menu no bloco em foco. Com `tile_menu` desativado,
Menu mantém o comportamento normal. Os mapeamentos da tecla de configurações têm prioridade; Menu não é alterado
nos botões do cabeçalho, enquanto outro pop-up está aberto e durante a reordenação.
Todo aplicativo marcado pode ser removido da tela inicial, inclusive os aplicativos padrão do tema.
Ele continua instalado e permanece na biblioteca, de onde um toque o traz de volta.
Não há seção de aplicativos ocultos nem ação de desinstalar.

As escolhas ficam nos arquivos privados do launcher `library_apps.txt` e
`library_home_removed.txt`, com no máximo 128 entradas em cada um. Cada arquivo é gravado
de forma atômica. Um arquivo ilegível fica como está se uma edição falhar. As escolhas
sobrevivem a reinicializações e a atualizações de aplicativos; pacotes ausentes ou desativados são omitidos até
voltarem. O que você remove explicitamente da tela inicial prevalece sobre os padrões do tema até ser adicionado
de novo. A configuração do tema, a ordem do dock, as decisões sobre cartões de módulo e o restante da ordem salva
dos blocos não são alterados. Desativar o botão da biblioteca mantém as escolhas já feitas para a tela inicial.

A biblioteca usa o receptor de pacotes existente para se atualizar quando os aplicativos mudam.
Os nomes e a presença na tela inicial ficam em cache a cada atualização; os ícones só são carregados para
os cartões vinculados. O destaque segue a configuração de animação do launcher, inclusive com movimento
instantâneo quando as animações estão desativadas. Não há consulta periódica, rede, captura do fundo, novo serviço,
permissão nem dependência. A consulta adicional no manifesto cobre activities
LAUNCHER comuns no Android 11 e em versões mais recentes.
