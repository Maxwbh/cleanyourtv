> Tradução para o português do Brasil de [themes/CREATE_A_THEME.md](../../../themes/CREATE_A_THEME.md). Em caso de divergência, prevalece a página em inglês.

# Crie um tema

Um tema é uma pasta em `themes/<name>/` que muda o visual do launcher sem recompilar o APK.
Este guia é o prompt para dar ao seu agente de programação (ele precisa de acesso ao shell da TV). Siga-o
na ordem e você termina com um tema que pode ser compartilhado como pull request.

Referência: [`themes/README.md`](README.md) lista todas as chaves, e [`themes/retro/`](../../../themes/retro/) é um
exemplo completo.

## 0. Antes de começar

- O launcher Clean Your TV está instalado e é a tela inicial (Home) da TV.
- `TV_HOST` aponta para a TV, e `tools/theme.sh` (ou `tools/theme.ps1`) funciona.
- Leia [`themes/README.md`](README.md). Todas as chaves são opcionais, e todas as chaves dos exemplos abaixo
  constam da tabela Chaves de lá; uma chave que a tabela não lista é ignorada, então um `config.json` com
  defeito nunca quebra a tela inicial.

## 1. Pergunte ao usuário (não adivinhe)

1. **Papel de parede:** por horário do dia (uma imagem para a manhã, a tarde e a noite) ou uma única imagem
   estática?
2. **De onde vêm as imagens?** Arquivos do próprio usuário, ou download de
   [wallhaven.cc](https://wallhaven.cc), [4kwallpapers.com](https://4kwallpapers.com) ou outro
   site que ele indicar. Prefira imagens com licença livre declarada (CC0 / CC BY) que o repositório possa
   redistribuir: veja o formato em themes/sweden/CREDITS.md. Nunca inclua uma imagem cuja licença
   não nos permita redistribuí-la.
3. **Visual:** cor de fundo, se a faixa do dock é visível ou invisível, o destaque do foco,
   o número de colunas e se os botões do topo têm só o ícone.
4. **Apps:** o tema não deve fixar apps; o dock se preenche com os apps instalados pelo usuário. Se ele
   quiser uma ordem fixa, colete os nomes dos pacotes (`tools/tv.py 'pm list packages'`).
5. **Nome** da pasta do tema (minúsculas, com hifens).

## 2. Consiga as imagens

- Redimensione cada uma para 1920x1080 e mantenha-a abaixo de cerca de 300 KB (JPEG, qualidade 80-85).
- Por horário do dia: dê a elas os nomes `morning.jpg`, `evening.jpg` e `night.jpg` e coloque-as em
  `themes/<name>/wallpapers/`.
- Estática: salve uma como `themes/<name>/wallpaper.jpg`.
- Nunca faça commit de uma imagem que você não tem o direito de compartilhar.
- Uma imagem que não foi desenhada por você precisa de um `CREDITS.md` ao lado, no formato que
  [`sweden/CREDITS.md`](../../../themes/sweden/CREDITS.md) usa: o arquivo de origem de cada imagem, quem a fotografou e
  a licença sob a qual é redistribuída. É desse arquivo que o crédito é lido:
  `tests/test_theme_picture_credits.py` exige uma linha nele para cada imagem que a pasta traz, e
  `tests/test_theme_row_claims.py` confere com ele a licença que a sua linha declara (passo 6), então uma
  linha que declara uma licença precisa do arquivo na pasta.

## 3. Escreva `themes/<name>/config.json`

Exemplo por horário do dia:

```json
{
  "background_color": "#000000",
  "dock_band": false,
  "glass_style": "rim",
  "dock_title": false,
  "columns": 5,
  "ambient_glow": false,
  "app_glow": false,
  "icon_only_buttons": true,
  "icon_only_inputs": true,
  "wifi_status_color": true,
  "tile_menu": true,
  "wallpaper": true,
  "wallpaper_rotation_minutes": 60,
  "wallpaper_moods": {
    "morning": ["morning.jpg"],
    "evening": ["evening.jpg"],
    "night": ["night.jpg"]
  },
  "wallpaper_dim": 10,
  "wallpaper_order": "sequential",
  "reduced_motion": true
}
```

Exemplo estático:

```json
{
  "background_color": "#000000",
  "wallpaper": true,
  "wallpaper_rotation_minutes": 0,
  "wallpaper_dim": 10
}
```

`wallpaper_moods` precisa de `wallpaper_rotation_minutes` maior que 0 para carregar a coleção; para uma
única imagem, defina-o como 0 e use `wallpaper.jpg`.

## 4. Envie e confira na TV real

```bash
TV_HOST=<tv ip> tools/theme.sh themes/<name>
```

Faça uma captura de tela com o foco no dock e depois olhe para ela:

```bash
TV_HOST=<tv ip> tools/tv.py --screenshot shots/<name>.png
```

Corrija o que parecer errado (contraste, corte, espaçamento) antes de seguir em frente.

## 5. Salve a captura de tela

Copie a captura de tela para `themes/<name>/screenshot.jpg`, 1280x720 (16:9), com menos de 300 KB. Ela é
obrigatória: um tema sem ela falha nos testes. O foco deve estar no dock para que o destaque e
o nome apareçam.

## 6. Acrescente a linha

Acrescente uma linha à tabela em [`themes/README.md`](README.md):

```markdown
| [`retro/`](../../../themes/retro/) | What it looks like in one line | <img src="../../../themes/retro/screenshot.jpg" width="320" alt="retro theme"> |
```

Três coisas que uma linha declara são conferidas, então uma linha copiada de uma vizinha traz junto os números
da vizinha: `tests/test_theme_row_claims.py` compara um número de colunas e as fileiras da grade abaixo do dock
("six columns", "no grid rows below") com `columns` e `rows_below_dock` desse tema - ou com o valor embutido no
launcher quando o tema não define nenhuma das duas -, uma rotação que a linha declara ("a new one every 20
minutes", "every hour") com `wallpaper_rotation_minutes` desse tema - uma linha que declara uma rotação com a
chave não definida promete algo que o launcher não faz, já que um tema sem a chave não alterna nada - e uma
licença que ela declara ("The photos are CC BY / CC BY-SA, not MIT") com o `CREDITS.md` desse tema, que a
pasta então precisa ter. Uma linha que não declara nada disso não gera aviso.

Depois, aumente a contagem na linha de recursos Temas de cada página inicial que a declara: `README.md`
("`N ship in themes/`"), `README.de.md`, `README.nl.md`, `README.uk.md`, `README.hu.md`, `README.tr.md`,
`README.pt-BR.md`, `README.he.md`, `README.uz.md`, `README.fr.md`, `README.es.md` e `README.el.md` (as sete
últimas em algarismos), cada uma com suas próprias palavras. Essas doze páginas são as que declaram a contagem
hoje, não a regra. `tests/test_readme_theme_count.py` conta as pastas daqui que têm um `config.json` e falha em
uma página cujo número não seja essa contagem, informando a página e as pastas
(`README.de.md says 14 themes and themes/ holds 15: aurora, ...`), então a página que você deixar para trás é
a que trava o PR - e uma página que passa a declarar a contagem deve ser acrescentada à lista desse teste.

## 7. Abra o pull request

- Um assunto por PR.
- Diga em qual TV, versão do Android e firmware você testou.
- Coloque uma captura de tela da TV na descrição do PR.
- As contribuições são publicadas sob a licença MIT do repositório.

## Observações

- **Os apps são escolha do usuário.** Não fixe no código um dock que só funciona na sua TV. Recomende
  o [SmartTube](https://github.com/yuliskov/smarttube) como substituto opcional do YouTube, mas não
  o exija.
- **Dê crédito a quem criou.** Se você modificar o tema de outra pessoa, renomeie a pasta e o identificador
  para que as duas versões possam coexistir.
- **Sem rede no launcher.** Um tema é feito só de arquivos locais; ele nunca baixa nada.
