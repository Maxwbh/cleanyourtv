> Tradução para o português do Brasil de [docs/workflows/tv-list.md](../../workflows/tv-list.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Adicionar ou atualizar a lista de uma TV

**Quando usar:** você testou a lista de debloat de uma TV por alguns dias e quer compartilhá-la, ou tem uma segunda unidade ou uma correção para uma lista que já existe.

1. Confira `examples/README.md` primeiro. O mesmo código de produto e firmware de uma pasta existente geralmente é uma
   segunda unidade ou uma versão com outra marca: adicione as suas notas àquela pasta, em vez de criar uma nova. Quando o
   nome do modelo não resolve a questão, compare os conjuntos de pacotes, e não os nomes: salve os da sua TV uma vez
   (`tools/venv/bin/python -I tools/tv.py 'pm list packages' > work/packages.txt`, que o `.gitignore` mantém
   fora de um clone) e rode `tools/venv/bin/python -I tools/match.py work/packages.txt`. Ele mostra, para cada
   pacote, quantas listas de `examples/` o desativam, quantas o mantêm comentado e a nota que mais costumam dar a ele,
   então a pasta cuja lista já traz a maior parte do seu conjunto é a que serve de ponto de partida, e os pacotes que
   nenhuma lista cita são aqueles que só o seu próprio teste pode decidir.
2. Crie `examples/<brand>-<model>/debloat.txt`, em minúsculas e com hifens. Copie o formato de
   `examples/xiaomi-mi-tv-4a/debloat.txt`:
   - A primeira linha é um comentário com o modelo exato, a versão do Android e a build do firmware
     (`tools/tv.py --probe` os mostra).
   - Depois, as linhas Apply e Undo, o pacote do launcher original e o de TV ao vivo, se forem diferentes, e o que foi
     mantido e por quê. Onde o cabeçalho diz como abrir o ADB (`Developer options`, `Network debugging`,
     `adb tcpip 5555`), diga também como fechá-lo de novo: desligue essa mesma opção quando terminar, e
     `tools/adb-closed.py <tv ip>` é o que informa que a porta está fechada. "No leaving ADB open", em
     `docs/DOS-AND-DONTS.md`, é a regra, e em alguns firmwares a porta continua escutando entre reinicializações até a
     opção ser desligada (o cabeçalho de `tcl-55q9k` diz isso sobre o próprio aparelho).
     `tests/test_list_gives_commands.py` recusa um cabeçalho que não cita nenhum dos cinco scripts nem um
     README: uma pasta cujo firmware precisa de um lote próprio dá os comandos no `README.md` dela, o que conta.
   - Um pacote por linha, agrupado sob um comentário que dá nome ao grupo, com um comentário no fim da linha para tudo
     que não for óbvio. Sem duplicatas, nada além de nomes de pacotes fora dos comentários.
   - Uma pasta pode trazer uma segunda lista ao lado de `debloat.txt` - `debloat-keep-cast.txt` para a unidade que
     mantém a transmissão, `debloat-65u7esg.txt` para outra unidade -, com o nome da unidade a que se destina ou do que
     ela mantém. O dono a aplica com `tools/disable.sh` como a primeira, então cada `debloat*.txt` é lido do mesmo jeito:
     a própria primeira linha, os próprios Apply e Undo, e a regra acima (um dos cinco scripts, ou o `README.md` da
     pasta), que `tests/test_list_gives_commands.py` cobra de cada lista, e não só de `debloat.txt`.
3. Liste apenas pacotes que você realmente desativou e com os quais conviveu por alguns dias. Anote tudo o que você
   reativou. Marque as entradas não testadas como comentários.
   - Reinicie a TV uma vez com a lista aplicada e escreva no cabeçalho o que se manteve: os pacotes ainda desativados, a
     tela inicial ainda funcionando (no launcher que você instalou, se instalou um) e o Wi-Fi de volta sozinho. É a
     verificação que `CONTRIBUTING.md` pede, e a maioria dos cabeçalhos a traz
     (`examples/amazon-fire-tv-stick-4k-max-2021/debloat.txt`: "Rebooted twice after applying: everything below
     stayed disabled"); um PR de lista sem ela recebe o pedido da reinicialização antes do merge.
   - Um pacote que o próximo dono pode querer entra comentado, não em uma linha ativa. Os apps de streaming da própria
     pessoa, o atualizador de firmware e o serviço de controle remoto pelo celular
     (`com.google.android.tv.remote.service`) são escolhas que cada dono faz por si, então quem viu que não usa um
     deles no seu aparelho mantém a linha na lista, sob uma nota que diz isso
     (`# This set has these off; uncomment the ones you don't use`), em vez de mandar `pm disable-user` nele: uma linha
     ativa tira esse app de uma TV cujo dono o queria, e a linha é comentada no merge de qualquer forma. O middleware de
     TV que o `PROMPT.md` mantém ligado é escrito do mesmo jeito, na lista e nunca enviado.
4. Adicione `examples/<folder>/tv.json` ao lado da lista, como `examples/xiaomi-mi-tv-4a/tv.json`:
   ```json
   {
     "tv": "Xiaomi Mi TV 4A (MiTV-MOOQ1)",
     "os": "Android TV 10",
     "brand": "Xiaomi",
     "notes": "PatchWall, Mi analytics, SmartShare, MiLink"
   }
   ```
   `tv` e `os` preenchem a linha da pasta nas tabelas de TVs, `brand`, a grade de marcas do README (com a grafia usada
   lá), e `notes`, a célula Notes em `examples/README.md`: uma linha de Markdown, links relativos a `examples/`, `\|`
   para uma barra vertical. Três coisas nele são conferidas. Um pacote citado entre crases com `kept`, `disabled` ou
   `refused` logo depois é uma afirmação sobre o que a lista faz, e
   `tests/test_example_readme_package_fates.py` a confere com as listas que a pasta traz - `kept` e `refused`
   precisam estar fora de linha ativa em todas elas, `disabled`, em uma linha ativa de qualquer uma (o launcher original
   do qual `launcher/build-and-install.sh` toma a função Home é a exceção) -, então um pacote deixado comentado não é
   `disabled`, diga o comentário o que disser, um pacote que alguma lista ainda envia não é `kept`, e um pacote que uma
   segunda lista desliga pode ser informado como `disabled`. A outra é uma contagem de pacotes ("19 packages"), que o
   mesmo teste compara com o número de pacotes que `debloat.txt` envia, então uma linha comentada em `debloat.txt` muda
   junto o número na linha da tabela - uma linha que também conta uma segunda lista diz a qual lista se refere. A
   terceira é o nome de cada lista da pasta: uma pasta que traz um `debloat-*.txt` ao lado de `debloat.txt` (passo 2)
   cita esse arquivo em `notes`, porque a linha é o único lugar em que um leitor que percorre as tabelas fica sabendo que
   a lista existe, e uma linha que cita uma lista que a pasta não traz é recusada do mesmo jeito -
   `tests/test_second_lists_named_in_row.py` cobra os dois sentidos. Qualquer outra redação depois do nome não afirma
   nada, e é assim que `notes` continua sendo prosa livre. `readme_os` é a única chave opcional: é a célula de SO da
   tabela de duas colunas em `README.nl.md`,
   para um aparelho cuja linha lá deva ser mais curta que a linha do mesmo aparelho em `examples/README.md` - esta última
   tabela tem espaço para `Google TV launcher on Android TV 11`, a curta, para `Google TV 11`.
   `tests/test_examples.py` confere o arquivo.
5. Não mude nada fora da pasta. As tabelas em `examples/README.md` e `README.nl.md`, a grade de marcas em
   `README.md`, `README.nl.md`, `README.de.md`, `README.uk.md`, `README.tr.md` e `README.hu.md`, e as
   contagens (o número de `TV models` no texto alternativo do cartão) são geradas a partir de todos os `tv.json` por
   `tools/gen_tables.py`, que um mantenedor roda depois do merge; a CI só as compara no `main`.
   Uma cópia dessas contagens fica fora dos blocos gerados: a frase da história que acompanha o cartão nas mesmas
   seis páginas principais ("The lists now cover 387 TV models from 103 brands") é prosa, então uma regeneração muda a
   imagem e deixa a frase onde estava - a rodada que levou a árvore a 387 modelos saiu com 380 na história, duas telas
   abaixo do cartão. `tests/test_press_counts.py` lê o par na frase e o confere com o texto alternativo ao lado
   (`README.de.md states (TV models, brands) (380, 101) in its story sentence and its
   card states (387, 103)`), então eles mudam no mesmo commit. A frase não está só nas páginas que mostram
   o cartão: `README.pt-BR.md`, `README.he.md`, `README.uz.md`, `README.fr.md`, `README.es.md` e
   `README.el.md` trazem o parágrafo da história sem ele, então `tools/gen_tables.py` não escreve nada lá e a mesma
   verificação confere o par delas com o texto alternativo do `README.md`, com as mesmas palavras usadas para o par de
   uma página com cartão - uma regeneração que aumenta as páginas acima e para por aí deixa essas páginas vermelhas. Uma
   tradução que copia o parágrafo da história se junta a elas no dia em que chega.
   A grade de marcas em si é mantida à mão em uma página:
   `README.he.md` não traz nem o cartão nem os marcadores `tv-brands`, então `tools/gen_tables.py` não consegue
   escrevê-la, e `tests/test_readme_he_brand_block.py` compara a grade, a linha de duas listas, os nomes com uma só lista
   e os números de `<summary>` dela com a cópia do README.md - uma regeneração leva a página em hebraico junto, enquanto
   um PR de lista, que mexe só na própria pasta, deixa as duas páginas onde estavam e continua verde.
6. Um `README.md` para notas específicas da TV e um `config.json` com o dock são bem-vindos na pasta. Uma imagem também,
   desde que uma página a mostre: uma captura de tela deixada ao lado da lista sem que nenhuma página a referencie é uma
   que o leitor nunca vê, e `tests/test_example_pictures_linked.py` aponta cada uma delas
   (`examples/<folder>/home.jpg`), então ela precisa ser mostrada por uma imagem no `README.md` da própria pasta ou por
   uma nota de `docs/devices/` que a exiba - do contrário, o lugar das capturas de tela é o pull request, não a árvore. O
   sufixo também precisa ser verdadeiro: `tests/test_image_files.py` lê os primeiros bytes de cada arquivo com nome de
   imagem, então um PNG salvo como texto base64 é recusado pelo nome, em vez de mostrar uma imagem quebrada no GitHub
   (dois tinham entrado assim). A pasta `wallpapers/` de uma subpasta de tema é a exceção à primeira verificação, porque
   o launcher escolhe uma imagem daquela pasta e nenhuma página a cita.
   As notas são prosa livre; três coisas em um README são conferidas, duas delas com a lista ao lado.
   Um tema inteiro pode ficar em uma subpasta theme/ ao lado da lista, em vez de um `config.json` na raiz da
   pasta: seis pastas fazem isso (`motorola-mt4310`, `nokia-streaming-box-8000`, `philips-google-tv-ta7`,
   `tivo-stream-4k`, `xiaomi-mi-box-s`, `xiaomi-mitv-afmu0`), com um papel de parede e uma coleção wallpapers/
   incluídos, e é no `README.md` da própria pasta que o dono é orientado a editá-lo e enviá-lo com
   `TV_HOST=<tv ip> tools/theme.sh examples/philips-google-tv-ta7/theme`. As duas verificações que leem um `config.json`
   distribuído (`tests/test_shipped_config_keys_are_read.py` e `tests/test_shipped_config_values.py`) percorrem
   `examples/` em qualquer profundidade, então uma chave ou um valor nessa subpasta é avaliado onde está, em vez de
   pulado. `tools/theme.sh` recebe a pasta que contém o `config.json` que você está enviando, que, para
   um tema, é a subpasta. `examples/xiaomi-mitv-afmu0` é a única das seis que também mantém um
   `config.json` na raiz da própria pasta, de uma segunda unidade da mesma placa: a subpasta é o
   tema que o `README.md` dela manda o dono enviar, e o arquivo da raiz é o dock e o mapa de botões daquela outra unidade.
   Uma contagem de pacotes ("The 38 packages that were disabled", "the debloat list disables 71 packages", "The
   list disables **N packages**", "The list contains N packages", "`debloat.txt` is the list: N
   packages") é comparada com o que `tools/disable.sh` enviaria para a lista, então uma linha adicionada ou
   comentada depois muda junto o número no README: `tests/test_example_list_count.py` responde
   `examples/<folder>/README.md says 12 packages in the debloat.txt row and its debloat.txt carries 8`. Uma
   frase que diz apenas "The list disables 10 packages" é lida enquanto `debloat.txt` é a única lista da
   pasta, e não nas pastas que também trazem um `debloat-keep-cast.txt` ou outra lista ao lado,
   onde essas palavras poderiam se referir a esse arquivo. O que o cabeçalho da própria segunda lista diz sobre o par é
   lido no lugar disso: "eight more packages are off here than there" é contado com o que essa lista envia e
   `debloat.txt` não, em algarismos ou por extenso, por `tests/test_list_header_counts.py`. Uma frase que a página quebra
   em duas linhas ainda é lida como uma frase só, então uma quebra não consegue esconder o número. O comando de desfazer
   é a outra: o comando de restauração que um README mostra passa o mesmo launcher original que a linha Undo da própria
   lista, ou nenhum quando a lista não passa nenhum, porque é nesses dois lugares que o dono procura o caminho de volta, e
   a cópia que passa um pacote diferente deixa a tela inicial original desativada. `tests/test_folder_undo_agrees.py`
   aponta cada diferença (o README do Skyworth 7S60_A5 passava a tela inicial da Coocaa enquanto a lista dele não passava
   nada). A terceira é um caminho a partir da raiz do repositório escrito entre crases, que é o que o leitor copia para um
   terminal: o arquivo `launcher/build-and-install.sh` com o sufixo, nunca só o nome, e
   `tests/test_example_readme_paths.py` lê o README de cada pasta e aponta cada caminho que esta árvore não tem
   (um equivalente do Windows escrito com barras invertidas, um marcador como `examples/<your tv>/debloat.txt` e as
   pastas que o `.gitignore` lista não são lidos como caminhos). Esse
   `config.json` aceita apenas as chaves que a tabela Keys de `themes/README.md` diz que um tema pode definir: as linhas
   que ela marca como só do `config.xml` - as telas de configurações do fabricante, os blocos de ícones - nunca são lidas
   de um arquivo enviado, então o `theme.sh` as descarta sem dizer nada e o launcher mantém o próprio valor. Um aparelho
   que precisa de uma delas quer essa linha no `README.md` da pasta, para o dono definir em
   `launcher/app/src/main/res/values/config.xml` antes de compilar. `tests/test_shipped_config_keys_are_read.py` confere
   cada `config.json` distribuído com a tabela. Não adicione scripts de instalação ou restauração, configuração de DNS
   privado ou AdGuard, nem passos com `pm uninstall`: a pasta só desativa, e `tools/disable.sh` e `tools/restore.sh`
   fazem o resto. `tests/test_list_folders_ship_lists_only.py` cobra isso de cada pasta em `examples/`, então um script
   na pasta é uma suíte vermelha, e não uma segunda resposta ao desfazer que toda lista já tem.

Um modelo com notas, mas sem uma lista de vários dias, vai em `docs/devices/<brand-model>.md`, com uma linha na lista de
notas no fim de `examples/README.md`. Uma pasta em `examples/` precisa ter pacotes nela.

## Atualizar uma lista existente

Mantenha o cabeçalho correto: acrescente o modelo, o firmware e a região da segunda unidade, em vez de substituir os da
primeira. Explique em um comentário cada pacote adicionado ou reativado. Se o README da pasta diz quantos pacotes a lista
contém, esse número muda junto com a lista, na mesma edição (passo 6). Uma lista que desativa o atualizador de firmware
diz o motivo no cabeçalho; mantê-lo ativado é o preferível. `pm hide` ou `pm block` precisa do comando de desfazer
correspondente no cabeçalho. Edições na lista de outra pessoa são questão de julgamento, então diga no PR em que TV você
testou e por quanto tempo. Se a linha deve dizer algo novo, mude o `tv.json` da pasta, não as tabelas.

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
