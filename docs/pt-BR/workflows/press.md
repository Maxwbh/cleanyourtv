> Tradução para o português do Brasil de [docs/workflows/press.md](../../workflows/press.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Adicionar uma entrada de imprensa

**Quando usar:** um artigo, ou um vídeo do YouTube, sobre este projeto.

1. Adicione uma linha `| Outlet | [Headline](<url>) | Date |` à seção do país correto em `docs/PRESS.md`, no idioma
   do próprio título. O link precisa abrir e mostrar o artigo: nada de cópias republicadas, nada de listagens geradas
   automaticamente, nada que não possa ser conferido. Uma linha por artigo: um veículo muitas vezes publica seu
   próprio link curto para um artigo que já está na lista (`?p=<id>` em sites WordPress, `?cod=<id>`,
   `/article<id>.html`), e uma segunda linha para esse endereço conta um artigo duas vezes - um link curto
   redireciona para o permalink, então ponha o permalink na linha que já está lá. Para saber onde um link chega basta
   um comando: `curl -sIL -o /dev/null -w '%{url_effective}\n' <url>` mostra o endereço em que ele termina, então uma
   linha cuja saída não é a URL que está nela é um segundo endereço para um artigo que a página já tem. O mesmo
   veículo dar novo título a uma matéria é a outra forma, e nenhum redirecionamento a denuncia: são o veículo e o
   título que mostram que as duas linhas são o mesmo artigo.
2. Atualize as contagens em todos os lugares que `tests/test_press_counts.py` confere: a linha de introdução de
   `docs/PRESS.md`, a linha de índice dele, o texto alternativo do cartão em cada `README*.md` que mostra
   `docs/card.jpg` - hoje o `README.md` ("and N more: N articles from N countries"), o holandês `README.nl.md`
   ("nog N media: N artikelen uit N landen") e o alemão `README.de.md` ("und N weitere: N Artikel aus N Ländern"), o
   ucraniano `README.uk.md` ("та ще N видань: N статей із N країн"), o turco `README.tr.md`
   ("ve N yayın daha: N ülkeden N makale", a contagem de países antes do total de artigos) e o húngaro
   `README.hu.md` ("és további N helyen: N cikk N országból") - e `MORE` em
   `tools/readme_featured.py`. Todas as páginas mostram a mesma imagem, então uma tradução que a copia informa os
   mesmos números com as próprias palavras: as páginas citadas aqui são as que a trazem hoje, não a regra.
   O fim da seção de história de cada página repete os três números mais uma vez, em prosa ("The coverage:
   `<articles>` articles from `<countries>` countries and `<videos>` videos on YouTube and Bilibili, all in
   `docs/PRESS.md`"), e o mesmo teste também lê essa frase: a página informa a contagem duas vezes, uma no
   texto alternativo do cartão e outra nessa frase, então um leitor que vê um número na imagem e outro na seção de
   história está olhando para uma página atualizada pela metade. Deixe as contagens fora da frase e o teste diz que o
   parágrafo não as traz mais. Essa frase também data os números, em um parêntese logo depois do link da imprensa
   ("(numbers as of 31 October 2026)", "(Stand: 31. Oktober 2026)", "(stand 31 oktober 2026)",
   "(станом на 31 жовтня 2026 року)", "(a számok 2026. december 6-i állapot szerint)",
   "(rakamlar 31 Ekim 2026 itibarıyla)", "(dados de 31 de outubro de 2026)", "(chiffres au 9 novembre 2026)",
   "(datos del 9 de noviembre de 2026)", o hebraico "(המספרים נכון ל־14 בנובמבר 2026)", em que o mês leva o prefixo ב
   que uma data em hebraico põe na frente dele), então o dia muda junto com a varredura: ele não pode ser anterior à
   linha de artigo mais recente em `docs/PRESS.md`, a regra que o passo 3 já aplica a "views as of", porque uma
   contagem lida no dia 30 não pode conter um artigo publicado no dia 31.
   `tests/test_press_as_of_date.py` lê esse parêntese nas palavras de cada página, em toda página cujo parágrafo de
   história traz o link, então uma tradução que copia a frase é lida no dia em que chega; uma página que não escreve
   nenhum não é avaliada. Esse parágrafo também é lido nas páginas principais que o têm sem o cartão:
   `README.pt-BR.md`, o hebraico `README.he.md`, o uzbeque `README.uz.md`, o francês `README.fr.md`, o espanhol
   `README.es.md` e o grego `README.el.md` não mostram `docs/card.jpg`, então os números deles são conferidos com o
   texto alternativo do `README.md` e com `docs/PRESS.md` por conta própria, e a oração sobre a cobertura precisa
   abrir com dois-pontos como nas outras ("A repercussão: 412 artigos ...", "סיקור בתקשורת: 412 כתבות ...",
   "Matbuotdagi aks: 412 maqola ...", "La couverture médiatique : 534 articles ..."), já que é nesses dois-pontos que
   o leitor do teste separa os três números.
   A página uzbeque também os data ("(raqamlar 2026-yil 31-oktabr holatiga)"), com o ano antes do dia e o mês no
   próprio idioma, e a verificação de data lê esse formato como os outros onze. Uma página conta como uma delas pelo
   parágrafo, então uma tradução que copia a história sem a imagem é lida sem que o teste seja editado - as páginas
   em francês e espanhol, que chegaram por último, precisaram dos nomes dos meses na tabela da verificação e dos
   próprios nomes nos pontos fixados ao lado dela.
   Redesenhar `docs/featured.png` e `docs/card.jpg` exige o Pillow, que os requisitos de desempenho instalam:
   `tools/venv/bin/pip install -r tools/requirements-perf.txt`, depois
   `tools/venv/bin/python -I tools/readme_featured.py Fredoka.ttf docs/featured.png` e
   `tools/venv/bin/python -I tools/readme_card.py Fredoka.ttf docs/card.jpg`. Fredoka é a fonte TTF variável do Google
   Fonts, e o arquivo dela não está no repositório, então esse primeiro argumento é o caminho da cópia que você
   baixou; cada script avisa quando o caminho está errado. Se você não puder redesenhá-los, diga isso no PR.
3. Um vídeo vai na seção `## Videos`, no fim da mesma página, não em uma seção de país:
   `| Channel | [Title](<url>) | Date | Views |`, no formato de data da tabela (`27&nbsp;Oct`), os mais recentes
   primeiro. Dois números acima dessa tabela são lidos das linhas por `tests/test_press_counts.py` e mudam com ela:
   a contagem `[N videos]` no fim da linha de introdução (o link dela aponta para a própria seção) e o dia em
   `views as of <date>` - não anterior à data da linha mais recente, então um vídeo publicado depois da última
   leitura deixa a linha desatualizada ("the views are 'as of 27 Oct' and the newest video is dated 28 Oct"). Uma
   linha adicionada sem mudar a contagem falha como "the intro says 229 videos and the Videos section holds 230 rows".

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
