> Tradução para o português do Brasil de [tools/flamechart.md](../../../tools/flamechart.md). Em caso de divergência, prevalece a página em inglês.

# tools/flamechart.py

Desenhe um PNG de flame chart antes/depois a partir de traces do `tools/trace.py`: uma faixa por thread, todos os
painéis em uma mesma escala de tempo e o trabalho que a sua mudança visa em magenta, com o total. Use-o para mostrar
*onde* surge uma diferença apontada pelo `tools/trace_report.py`; anexe a tabela do relatório ao lado dele.

```bash
tools/venv/bin/pip install -r tools/requirements-perf.txt     # acrescenta o Pillow
tools/venv/bin/python tools/flamechart.py traces/before traces/after \
    --highlight '^(activityResume|RV OnBindView)$' \
    --title 'Back to Home: Home press to first frame' \
    --subtitle 'TCL C755, Google TV 14 · magenta: onResume and tile binding' \
    --out chart.png
```

`--out` é o PNG a gravar; uma pasta, um nome sem extensão e uma pasta que não existe são recusados
antes de os traces serem abertos, para que um erro de digitação não pareça um gráfico que falhou. Uma pasta que o
sistema de arquivos não aceita consultar - uma dentro de uma pasta que o seu usuário não pode percorrer, ou um nome mais
longo do que o sistema de arquivos aceita - é recusada com esse motivo, em vez de um pedido para criá-la, já que a pasta
já existe ou nada consegue criá-la. Um caminho em `TRACE` é verificado do mesmo jeito, antes de o mecanismo de trace ser
iniciado: um caminho que não existe resulta em `not a file: <path>`, as palavras que o `tools/trace_report.py` usa, e
uma pasta sem nenhum `.pftrace` faz com que a mensagem cite a pasta.
Uma saída que seja o mesmo arquivo que qualquer trace de entrada (inclusive por links simbólicos e hard links) é
recusada com código de saída 2 antes de o mecanismo iniciar, então desenhar o gráfico não pode sobrescrever uma gravação.

Mantenha as gravações `nav` separadas das de início (`cold`, `coldsys`, `home`, `custom`) ao escolher a
mediana de uma pasta, como no relatório. Entre painéis, `nav` sempre desenha a gravação inteira, então compará-la
com a janela `first-frame` ou `start:MS` de um início é recusado antes de o mecanismo iniciar, e uma
saída já existente fica intacta. Desenhe-as separadamente ou use explicitamente `--window all` para comparar gravações
inteiras em todos os painéis. O cenário no arquivo que acompanha um trace tem precedência sobre o nome do arquivo, como
no relatório.

| Opção | Padrão | Observações |
|---|---|---|
| `TRACE ...` | | Primeiro o "antes", em seguida o "depois" (até 4). Uma pasta desenha a sua execução mediana, pela primeira medida que todas as execuções tenham entre tempo até o primeiro quadro, tempo mediano de quadro e desenho mediano da RenderThread; o painel informa a execução e a medida. Uma pasta em que nenhuma delas esteja em todas as execuções é recusada. |
| `--highlight REGEX` | `^(activityResume\|RV OnBindView)$` | Nomes dos slices a desenhar em magenta e somar. Os filhos de uma correspondência contam uma vez só. |
| `--window` | `first-frame` | `first-frame`: do início do launcher ao primeiro quadro desenhado. `start:MS`: um intervalo fixo a partir do início. `all`: a gravação inteira (sempre, no caso de `nav`). |
| `--threads` | `main,RenderThread` | Faixas, pelo nome da thread no processo do launcher. Nomes repetidos ou apelidos da mesma thread mantêm só a primeira faixa, então o trabalho destacado dela é contado uma vez. |
| `--package` | `com.gathin.tvhome` | O pacote do launcher. Um fork compilado com outro nome - o [SHOWCASE.md](../SHOWCASE.md) lista vários - não desenha nada sem esta opção: as faixas são as threads daquele pacote, então a execução para em `no <package> process in the trace`. |
| `--out` | | O PNG a gravar; obrigatório. |
| `--labels` | `Before,After` | Os rótulos dos painéis, separados por vírgula e na ordem dos traces; um painel depois do último rótulo recebe o nome `Run 3`, `Run 4`. |
| `--title` | `Launcher: start to first frame` | O título, no canto superior esquerdo. |
| `--subtitle` | | Uma linha abaixo do título: a TV, a build, o que magenta significa aqui. |
| `--engine` | | Um `trace_processor_shell` para ler os traces, em vez do que é baixado; a mesma opção do `tools/trace_report.py` ([tools/trace.md](trace.md)). |
| `--width` | `1600` | A largura do PNG em pixels; a altura acompanha as faixas. |

Uma mudança na tela inicial costuma precisar de dois gráficos:
- **O início:** os padrões, com `--highlight` definido para os slices que você removeu.
- **Os quadros depois dele:** `--window start:1500 --threads RenderThread --highlight '^DrawFrame'`.

## Regras

- **Escolha o `--highlight` antes de olhar.** Cite os slices que a sua mudança deve remover e só então desenhe. Uma
  regex ajustada ao que quer que tenha diminuído não prova nada.
- **Passe pastas, não execuções avulsas.** A ferramenta escolhe a execução mediana. Se passar traces avulsos, diga por quê.
- **Magenta é só o tempo da thread principal e da de renderização.** Trabalho transferido para outra thread ou para a
  GPU não sumiu: acrescente essa thread como faixa ou use os números de GPU do `nav`.
- **Slices inacabados não têm fim medido.** O eixo de `all` e `nav` cobre slices concluídos com
  duração positiva, assim como as faixas. Um processo sem nenhum é recusado em vez de gerar um gráfico vazio.

O método completo de antes/depois para um pull request está em [`docs/workflows/perf-ab.md`](../workflows/perf-ab.md).
