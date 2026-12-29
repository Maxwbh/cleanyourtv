> Tradução para o português do Brasil de [docs/workflows/showcase.md](../../workflows/showcase.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Adicionar uma linha à vitrine

**Quando usar:** um projeto feito com base neste repositório que vive em um repositório próprio.

1. Adicione uma linha à seção de `SHOWCASE.md` adequada (telas iniciais, forks, proteções de tela e complementos,
   ferramentas, outras plataformas), e o projeto sob a marca da TV dele em "Find a project by TV brand" - ou em
   "Any Android TV (emulator or generic)" quando ele não cita uma marca única, como fazem os apps de celular. Cada
   marca mantém uma só linha nesse índice: adicione o link à linha que a marca já tem, nunca um segundo item para a
   mesma marca. `tests/test_showcase_brand_index.py` falha em uma marca citada duas vezes - "a brand is listed twice
   in 'Find a project by TV brand', so a project on one of the lines is hard to find" - e mostra os links que só uma
   das duas linhas traz, ou seja, um fork que ninguém que percorre a primeira linha vê. Ele também lê o índice no
   sentido inverso: um link cujo endereço nenhuma linha de tabela traz é relatado, então um projeto renomeado ou
   fixado em outro commit nas tabelas sai da linha, em vez de ficar ali no commit para o qual apontava antes. A linha
   em si é uma linha de tabela, dentro da tabela da seção a que pertence, não uma linha no fim dessa seção nem abaixo
   do índice de marcas: o GitHub exibe uma linha com "|" fora de uma tabela como texto puro, então o projeto fica
   ilegível ali, e `tests/test_showcase_tables.py` falha nela pelo número da linha ("these lines start with '|' but
   are not in a table, so GitHub renders them as text"). A mesma verificação cobra de cada linha as quatro células que
   o cabeçalho nomeia - o link do projeto primeiro, depois o que ele é, a TV ou plataforma, e o link do autor por
   último -, então uma linha colada com três células também para a suíte. Um fork vai no grupo que melhor se encaixa
   entre os quatro grupos `###` de Forks (Looks and restyles, Added features, Made for one TV or brand, Ports to older
   Android), no fim da tabela desse grupo.
2. Aumente a contagem em um em todos os lugares em que ela é informada: `SHOWCASE.md` abre com uma linha
   `N projects so far.`, e a linha "Built something on top?" traz o mesmo número na página principal e nas nove
   traduções dela - `README.md` ("... projects already live") e `README.pt-BR.md` ("que já reúne ... projetos") o
   escrevem por extenso, enquanto `README.de.md`, `README.nl.md`, `README.uk.md`, `README.uz.md`, `README.fr.md`,
   `README.es.md`, `README.el.md` e `README.hu.md` o escrevem em algarismos, o formato que não dá para extrair de uma
   palavra composta em alemão ou húngaro nem de um numeral com classificador em uzbeque.
   `tests/test_showcase_project_count.py` conta as linhas e lê cada página da tabela `COUNT_PAGES` dele com o
   analisador ou o leitor de algarismos de que aquela página precisa, e recusa uma linha que deixe qualquer uma delas
   para trás: as páginas citadas aqui são as que trazem o número hoje, e aquela tabela é a lista que um aumento
   precisa cobrir - uma tradução que passa a informar a contagem entra nela, e este passo com ela.
3. Mantenha cada célula em uma linha: o que é, em que foi feito e testado, e o autor. Um projeto que toma um nome
   emprestado - o produto ou a marca de TV de outra empresa, ou o nome deste repositório - diz que não é oficial na
   célula "what it is": "Unofficial, fan-made tvOS-style fork (not affiliated with Apple)". O leitor precisa conseguir
   distinguir um parecido do app da própria empresa, e uma linha que omite isso recebe esse pedido no pull request
   (#4258, #4314). Um projeto que pede mais do que o launcher deste repositório também diz isso nessa célula, em
   poucas palavras: `no INTERNET permission`, `INTERNET` para as capas, `RECEIVE_BOOT_COMPLETED to start at boot`. É
   isso que o bloco "Before you install anything from this page" do SHOWCASE.md diz aos leitores para procurar; um
   complemento que está no repositório informa isso na coluna Permissions.
4. O projeto é de código aberto, com um link que as pessoas possam ler e compilar, diz em que TV foi testado, não
   coleta nada além do que o README dele diz, e é seu ou está listado com o aval do autor. Um projeto que só rodou em
   um emulador diz isso na célula Built on, em vez de citar uma TV em que não rodou -
   `Android TV 11 emulator (API 30, 1080p); not yet run on a TV`, o formato que linhas daqui já usam -, e uma captura
   de tela tirada em um emulador também diz isso.
5. Ponha uma captura de tela na descrição do PR; ela recebe um link na linha, e esse link precisa abrir: a regra de
   SHOWCASE em `.github/maintainer/MAINTAINER.md` exige da linha um link de captura de tela que abra (#2211). Duas
   formas respondem 404 - uma imagem commitada em uma pasta que o próprio gitignore do projeto mantém fora do
   repositório dele, e que portanto nunca foi enviada com ele, e um link escrito para um branch que depois foi
   renomeado ou sofreu force-push. Commite a captura de tela em algum lugar que o projeto rastreie e aponte o link para
   esse commit, e não para o branch, para que a linha continue funcionando depois que o projeto avançar.

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
