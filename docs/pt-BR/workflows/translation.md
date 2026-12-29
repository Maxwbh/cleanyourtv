> Tradução para o português do Brasil de [docs/workflows/translation.md](../../workflows/translation.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Adicionar ou corrigir uma tradução do launcher

**Quando usar:** um idioma novo do launcher, ou textos que faltam nos existentes.

1. Crie `launcher/app/src/main/res/values-<qualifier>/strings.xml` e traduza todos os textos de
   `launcher/app/src/main/res/values/strings.xml`, pulando os marcados com `translatable="false"`. Mantenha intactos
   os marcadores (`%1$s`, `%d`) e os escapes de XML: `tests/test_string_format_arguments.py` lê cada texto de cada
   idioma em comparação com o inglês, e um especificador que mudou de lugar ou de letra
   (`%1$d` escrito `%1$s` para uma contagem) é uma `IllegalFormatConversionException` na linha que desenha aquela
   linha da tela, em uma TV configurada nesse idioma e em nenhum outro lugar - a linha nunca aparece e a compilação
   continua verde. O sufixo da pasta é o qualificador que o Android lê:
   `de` para um idioma, `zh-rCN` para um idioma com região, ou a forma BCP-47 que a árvore também usa,
   `b+sr+Latn`, para um idioma com sistema de escrita (`values-sr-Latn` não é uma pasta que ele leia).
2. Um idioma também pode precisar de um dos outros arquivos que `values/` traz. Adicione-o só quando `values/` tiver o
   mesmo arquivo, e só com os nomes que esse arquivo define: `tests/test_translation_recipe_files.py` cobra as duas
   coisas.
   - `bools.xml`: `date_single_line` falso quando os nomes dos dias da semana e dos meses do idioma não cabem em uma
     linha (`values-de`, `values-el`, `values-es`, `values-b+es+419`, `values-ast`, `values-pt`, `values-ru`,
     `values-sl`, `values-uk` e `values-hu` o definem), e `rtl_app_grid`/`rtl_menu_bar` verdadeiros para um idioma
     da direita para a esquerda (`values-iw`).
   - `fonts.xml`: aponte `font_body`, `font_regular` e as outras `font_*` para as famílias do sistema quando a Outfit
     incluída não tem glifos para as letras do idioma (`values-vi`, #833).
   - `lunar.xml`: o formato da data lunar, a expressão do mês intercalar e os nomes dos troncos e ramos, para um idioma
     que os nomeia ele mesmo (`values-zh-rCN`, `values-zh-rTW`, `values-vi`, `values-ko`). Mantenha
     `lunar_stems` com dez itens e `lunar_branches` com doze: `Lunar.java` indexa os dois por posição,
     então uma lista curta derruba o launcher em uma TV que usa esse idioma e nada em nenhum outro lugar.
3. Adicione o idioma a `launcher/app/src/main/res/xml/locales_config.xml`, na forma de tag: uma pasta de idioma que não
   está registrada ali não pode ser escolhida só para o launcher no Android 13+.
4. Adicione o idioma à lista Languages em `docs/launcher.md`, com o nome que essa lista usa, e o mesmo nome à tabela
   `NAMES` em `tests/test_locales_registered.py`. Essa tabela é o único mapa do qualificador que o Android lê
   (`sr-Latn`) para o nome em inglês que a página usa ("Serbian (Latin)"), então
   `test_the_name_table_covers_every_folder` fica vermelho até que os dois estejam lá: "a language has no English name
   in this test's table". A entrada em `locales_config.xml` do passo 3 não o satisfaz.
5. Para corrigir um texto que falta nos idiomas existentes, adicione-o a todas as pastas `values-*` que puder, na mesma
   ordem do `strings.xml` padrão. Um texto que falta cai para o inglês (`launcher/app/lint.xml`), mas uma opção nova
   precisa dos seus textos em todos os idiomas. O sentido contrário também conta: um texto que você renomeia ou apaga em
   `launcher/app/src/main/res/values/strings.xml` precisa ser renomeado ou apagado em todos os idiomas junto com ele,
   porque um nome que o padrão não tem mais não é lido por nada -
   `tests/test_string_format_arguments.py` o aponta uma vez por pasta, então renomear uma chave deixa vermelhas todas as
   pastas de idioma cujo arquivo ainda traz o nome antigo - uma falha por pasta, não uma no total.
6. Mover textos fixos no código para os recursos é bem-vindo; não junte a isso mudanças de compilação sem relação.
7. Confira o limite de tamanho antes de enviar. Os textos de um idioma vão no APK de release, e esse APK precisa
   ficar abaixo de 655,360 B (640 KB): `launcher/app/build/outputs/apk/release/app-release.apk`, medido com
   `stat -c %s` no Linux ou `stat -f %z` no macOS, e conferido pelo job "Launcher build and unit tests"
   em todo pull request. O `README.md` informa o launcher com cerca de 609 KB, então um idioma completo pode ser a
   diferença entre o verde e uma compilação que falha. Um idioma que não cabe é uma decisão do mantenedor, não
   algo a incluir cortando textos ([#1271](https://github.com/Gathin23/cleanyourtv/issues/1271)).
8. Compile o launcher, defina o idioma da TV (Android 13+: `tools/tv.py 'cmd locale set-app-locales com.gathin.tvhome --locales <tag>'`)
   e anexe uma captura de tela. Idiomas da direita para a esquerda espelham o layout como o hebraico;
   `tests/test_hebrew_resources.py` confere que `layout-iw` mantém todas as views.
9. A contagem de idiomas muda junto com a pasta. Seis páginas principais a informam no texto alternativo do cartão e na
   linha `| **N languages** |` - `README.md`, `README.nl.md`, `README.de.md`, `README.uk.md`,
   `README.tr.md` e `README.hu.md` - e o `STATS` de `tools/readme_stats.py` a traz para as imagens, então um idioma
   adicionado sem elas deixa essas páginas e o cartão afirmando o número antigo.
   Outras seis a informam só nessa linha, em algarismos: `README.he.md`, `README.pt-BR.md`, `README.uz.md`,
   `README.fr.md`, `README.es.md` e `README.el.md`. Nenhuma das seis traz o bloco de marcas gerado nem o cartão, então
   `tools/gen_tables.py` não as escreve de forma alguma, e nada mais as lia: um idioma adicionado sem mudar essas linhas
   deixou as páginas principais em hebraico e em português oferecendo um idioma a menos do que o launcher traz, com a
   suíte verde, e a página uzbeque - cuja linha diz `til`, não o turco `dil` que a verificação já conhecia - também
   estava fora da verificação.
   `tests/test_readme_language_count.py` lê a linha em todas as doze.
   Enquanto isso, `tests/test_gen_tables_translated_counts.py` falha na página traduzida ('355 tv-modellen ·
   97 merken · 30 talen · ' != '… 29 talen · '). Rode `python3 tools/gen_tables.py` depois de adicionar a pasta: ele
   muda o número nas páginas que escreve e em `STATS`, avisa que `docs/stats.png` e `docs/card.jpg` precisam ser
   redesenhados com a fonte (`--font Fredoka.ttf`), e o `--check` dele - o que o job "README tables" da CI roda -
   sai com 1 até que tudo concorde.

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
