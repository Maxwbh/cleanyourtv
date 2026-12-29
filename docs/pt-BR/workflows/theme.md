> Tradução para o português do Brasil de [docs/workflows/theme.md](../../workflows/theme.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Adicionar um tema

**Quando usar:** um visual novo que as chaves de `themes/README.md` já conseguem expressar.

1. Crie `themes/<name>/config.json` usando apenas chaves da tabela de `themes/README.md`;
   `themes/default/config.json` é o ponto de partida. Mantenha-o abaixo de 64 KB: o launcher não lê de jeito nenhum
   um arquivo maior, então um envio o recusa em vez de mandar um tema que a TV descartaria.
2. Adicione `wallpaper.jpg` ou uma pasta `wallpapers/` se ele os usar: escuros, 1920x1080, com menos de cerca de
   300 KB cada, e arte que você tem o direito de usar. `tests/test_theme_wallpapers.py` cobra esses números de cada
   imagem (uma imagem 16:9 menor serve, o launcher a redimensiona) e aponta a que o launcher nunca desenharia: um
   arquivo de `wallpapers/` que não é JPEG, PNG nem WebP, ou uma imagem única que não se chama `wallpaper.jpg`.
   Imagens que você não desenhou precisam de um `CREDITS.md` ao lado delas, no formato de `themes/sweden/CREDITS.md`:
   `tests/test_theme_picture_credits.py` exige ali uma linha para cada imagem que a pasta traz.
3. Envie-o a uma TV real com `TV_HOST=<tv ip> tools/theme.sh themes/<name>` e tire o `screenshot.jpg` da tela inicial
   com o foco no dock: um JPEG de 1280x720 (16:9), com no máximo 300 KB. Nada de montagem, nada de emulador.
   `tests/test_themes.py` falha sem ele.
4. Adicione uma linha à tabela de `themes/README.md` mostrando a captura de tela, como as outras. Três coisas que as
   linhas vizinhas trazem são conferidas por `tests/test_theme_row_claims.py`: a contagem de colunas e as fileiras da
   grade abaixo do dock ("six columns", "no grid rows below") com `columns` e `rows_below_dock` daquele tema, uma
   rotação ("a new one every 20 minutes") com o `wallpaper_rotation_minutes` dele, e uma licença
   ("CC BY, not MIT") com o `CREDITS.md` dele, que a pasta então precisa trazer.
5. Aumente a contagem na linha de recurso Themes de cada página principal que a informa: hoje `README.md` ("`N ship
   in themes/`"), `README.de.md`, `README.nl.md`, `README.uk.md`, `README.hu.md`, `README.tr.md`,
   `README.pt-BR.md`, `README.he.md`, `README.uz.md`, `README.fr.md`, `README.es.md` e `README.el.md`
   (as sete últimas em algarismos), cada uma com as próprias palavras; as doze são as páginas de hoje, não a regra.
   `tests/test_readme_theme_count.py` conta as pastas que trazem um `config.json` e falha em uma página cujo número
   não é essa contagem, citando a página e as pastas (`README.nl.md says 10 themes and
   themes/ holds 11: aurora, ...`). Um idioma cujos numerais por extenso o teste ainda não conhece é uma página que ele
   não consegue ler, então uma tradução nova que informe a contagem precisa dessas palavras na tabela dele - ou escreve
   a contagem em algarismos, o que não exige linha na tabela. O link é lido com ou sem as crases em volta da pasta,
   então uma página que escreve `themes/` como link simples é avaliada como as outras, em vez de ficar fora da
   contagem.
6. Um visual que precisa de uma chave nova é antes uma opção do launcher, em um PR próprio.

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
