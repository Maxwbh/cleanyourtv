> Tradução para o português do Brasil de [docs/devices/wanbo-x2-pro.md](../../devices/wanbo-x2-pro.md). Em caso de divergência, prevalece a página em inglês.

# Wanbo X2 Pro (`WPA22`): um deadlock no `wtprovision` e duas revisões de painel sob um mesmo nome de modelo

Do relato e do acompanhamento de @666xgod em [#2809](https://github.com/Gathin23/cleanyourtv/issues/2809).
Este é um relato de aparelho: nenhum pacote foi desativado para ele, nenhuma imagem está linkada ou
hospedada aqui, e nada nesta página foi medido pelo repositório. Ele é registrado porque uma imagem de
fábrica aplicada a partir de um pendrive foi a única coisa que trouxe de volta uma unidade travada, e porque
o painel que uma unidade traz decide se uma imagem é a certa para ela.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Wanbo X2 Pro, `WPA22` |
| Placa-mãe | `RG_5H045_I20_3D` |
| SoC | HiSilicon Hi3751V352F (plataforma HiSilicon DTV) |
| Android | 9 |
| Painéis encontrados | 1080p 4.41" / 5.0" com o controlador ST5892B; painel BOE 720p 3.93" / 3.96" com o controlador EK79202 |

## A unidade que parou no `wtprovision`

O projetor de quem relatou travou em um deadlock no `wtprovision` e nunca terminava o boot. Uma imagem de
fábrica gravada em um pendrive resolveu: o projetor ligou, o controle funcionou, o motor de foco automático
rodou e os sensores voltaram. O relato não estabelece por que travou, e esta página não tenta adivinhar; o
que o relato estabelece é que a atualização rodou a partir do pendrive, sem abrir o gabinete e sem UART.

Um projetor que ainda liga não precisa de nada disso. O fluxo de limpeza deste repositório nunca grava
firmware, e o [`tools/restore.sh`](../restore.md) não consegue desfazer um flash: ele restaura pacotes e
configurações, nada abaixo disso.

## Dois painéis, um nome de modelo

Unidades das duas revisões informam o mesmo modelo e a mesma placa-mãe. O que difere é o painel e o
descritor de painel que o firmware é instruído a usar:

| Revisão | Painel | Descritor, conforme relatado |
|---|---|---|
| A | 4.41" / 5.0", 1080p, controlador ST5892B | `QY50015FOG_ST5892B_1080P_FM`, índice de painel 0 |
| B, lotes mais novos | 3.93" / 3.96", painel BOE 720p, controlador EK79202 | `FPC_QY40091FOG_01_EK79202_BOE3.96_720P_M`, índice de painel 102 |

### Como fica uma imagem para o outro painel

O logotipo Wanbo do bootloader é desenhado corretamente, e então a imagem se vai: tremulação forte e
artefatos horizontais, ou uma tela preta com a luz de fundo ligada enquanto o áudio continua tocando. Fora
isso, a unidade está viva e acessível.

A leitura de quem relatou é que o driver de vídeo pede um índice aos parâmetros do painel, a imagem original
o deixa em 0 - o descritor 1080p - e o controlador do painel 720p não consegue travar nesse timing. Essa
pessoa então produziu um build com o índice 102 no lugar e relatou que ele corrigiu as unidades com tela
embaralhada em que o testou. Esse build é dela, não da Wanbo, e o repositório não pode verificar o que há
nele.

## Uma OTA devolve o índice do painel

O servidor de atualização da Wanbo envia a imagem genérica 1080p, então uma atualização aceita pelo próprio
menu Configurações do projetor devolve uma unidade com painel 720p à tremulação ou a uma imagem preta. No
caso de quem relatou, gravar de novo o build 720p pelo pendrive restaurou a exibição.

## O caminho de atualização por USB

A estrutura abaixo é a que quem relatou usou, para uma imagem obtida do suporte da Wanbo ou do vendedor da
unidade. Nem a imagem nem um link para ela pertencem a este repositório.

| Item | Valor |
|---|---|
| Pendrive | FAT32, tabela de partição MBR, 32 GB ou menos, em uma porta USB 2.0 |
| Arquivo de firmware | `newlink_update.bin`, na raiz do pendrive |
| Arquivo gatilho | `nlusbautoupdate.txt`, na raiz, contendo a única palavra `update` |

1. Coloque a imagem no pendrive como `newlink_update.bin`, na raiz.
2. Crie `nlusbautoupdate.txt` na raiz, contendo `update` e nada mais.
3. Desconecte o cabo de energia do projetor.
4. Conecte o pendrive na porta USB do projetor.
5. Reconecte a energia e ligue o projetor. A tela azul de atualização aparece sozinha.
6. Deixe rodar e reiniciar sozinho; de 3 a 5 minutos na execução de quem relatou.

## Que painel uma unidade tem

Nada no relato separa as duas revisões antes de uma imagem ser gravada: o número do modelo, a placa-mãe e o
build são os mesmos nas duas, e não é citada nenhuma tela de configurações que mostre o painel. Pergunte ao
suporte da Wanbo, ou ao vendedor, qual painel o número de série tem, e diga a qual revisão a resposta se
refere ao relatar de volta aqui. Se não for possível obter essa resposta, o sintoma acima é a única
evidência de campo neste relato, e ele só aparece depois que a imagem está na unidade.

## Escopo e limitações

- Uma única pessoa relatou. A própria unidade dela é descrita em um comentário como a variante ST5892B de
  4.5"; o build que ela produziu tem como alvo o índice 102, para o painel de 3.96". Esta página não tenta
  conciliar os dois, e as combinações de fato gravadas não são enumeradas no relato.
- Nada foi medido aqui: nenhuma unidade de quem escreveu esta página, nenhuma lista de pacotes, nenhum caminho
  para o launcher. A resposta do próprio relato a "até onde você chegou" é "Debloat worked, launcher did not",
  sem nomes de pacotes, então não há nada que o [`tools/disable.sh`](../../../tools/disable.sh) possa aplicar a
  este modelo.
- Nenhuma imagem é linkada, espelhada ou recomendada, e nenhum link de download da issue é repetido aqui: o
  repositório não pode verificar o que algum deles contém.
