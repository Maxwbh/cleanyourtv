> Tradução para o português do Brasil de [tools/trace.md](../../../tools/trace.md). Em caso de divergência, prevalece a página em inglês.

# tools/trace.py e tools/trace_report.py

Grave traces do Perfetto do launcher na TV e depois gere um relatório de onde o tempo dele é gasto. Só para os números
principais (latência das teclas, travamentos, início a frio, PSS), use o `tools/bench.py`: ele não precisa de nenhuma
instalação extra. Para desenhar o resultado para um pull request, use o `tools/flamechart.py` ([guia](flamechart.md)).

## Preparação

```bash
tools/venv/bin/pip install -r tools/requirements-perf.txt
```

Gravar exige apenas `tools/requirements.txt` e uma TV com Android 9 ou mais recente. A primeira execução do relatório
baixa o mecanismo de consulta do Perfetto (cerca de 13 MB, SHA-256 verificado) para `~/.local/share/perfetto`. Para
evitar isso, baixe você mesmo o `trace_processor_shell` e passe `--engine PATH`. O caminho é lido antes de qualquer
trace ser aberto, então precisa ser um arquivo com o bit de execução ativado: um caminho vazio, um erro de digitação,
uma pasta ou um arquivo em que você esqueceu o `chmod +x` recebe como resposta o código de saída 2 com o caminho citado,
em vez de um traceback do Perfetto que não cita nenhum dos dois. O `tools/flamechart.py` aceita a mesma opção e responde
do mesmo jeito.

No Android 9 e 10, os serviços de trace da TV precisam ser ativados antes; eles só vêm ativados por padrão
a partir do Android 11. Veja a [configuração do serviço de trace](https://perfetto.dev/docs/quickstart/android-tracing#starting-the-tracing-services)
do Perfetto para o pré-requisito `persist.traced.enable` em dispositivos que não são Pixel. Esta ferramenta não muda essa
configuração. Ela envia uma configuração de trace binária, que o Android 9 aceita sem a opção `--txt` acrescentada no
Android 10.

## Gravar

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/trace.py home --runs 5 --out traces/before
```

`--out` é a pasta em que os traces são gravados, e ela é criada se não existir. Um arquivo onde deveria estar a
pasta, um caminho que passa por um arquivo, um `--out` vazio e um nome que o sistema de arquivos não aceita consultar
(um mais longo do que o sistema de arquivos permite para um nome, ou um dentro de uma pasta que este usuário não pode
abrir) são recusados antes de qualquer coisa ser pedida à TV.

Uma TV que não pode ser alcançada interrompe a execução com a frase do `tools/tv.py` - uma porta que recusa, uma porta de
Depuração sem fio que pede TLS, um endereço em que nada responde ou, antes de qualquer coisa ser pedida à TV,
a falta de `TV_HOST` e um `TV_PORT` que não é um número de porta - e com código de saída 2, antes de a pasta ser criada.
Nada foi gravado, então nada fica pela metade: o `tools/bench.py`, o `tools/check.py` e o
`tools/b64push.py` respondem do mesmo jeito a uma TV assim.

| Cenário | O que é gravado | Use para |
|---|---|---|
| `home` | HOME pressionada enquanto outro app está na frente | A maioria das mudanças na tela inicial |
| `cold` | `am start -W` depois de uma parada forçada, com outro app na frente | Trabalho na inicialização (`onCreate`, configuração, fontes) |
| `coldsys` | `am force-stop` com a tela inicial na frente; o Android a reinicia | O reinício depois que a tela inicial foi encerrada por falta de memória |
| `nav` | 24 movimentos do direcional, com 0.35 s de intervalo | Foco, rolagem, desenho |
| `custom` | `--step CMD` (pode ser repetido) depois de `--setup CMD` | Qualquer outra coisa; passos `sleep N` definem a duração |

Mantenha as esperas em passos `sleep` literais e isolados, como `--step 'sleep .5'` ou
`--step 'sleep "0.5s"'`. Espaços em branco, números entre aspas e os sufixos `s`, `m`, `h`, `d` são contados
na duração da gravação e aguardados neste computador. Uma variável ou um comando de shell composto é enviado
sem alteração à TV; o tempo de execução dele não pode ser inferido, então mantenha as esperas dele em passos literais
separados.

- **Saída:** cada execução grava `<scenario>-<n>.pftrace` (10–20 MB) e um `.json` com os comandos e o
  modelo e a build da TV. `traces/` está no gitignore.
- **O outro app:** `--app package/activity` ou, por padrão, as Configurações da TV. Tanto esta ferramenta quanto o
  `bench.py` trazem uma instância existente para a frente entre as execuções, em vez de empilhar novas activities de
  Configurações. Eles não limpam os dados do outro app nem forçam a parada dele. Verifique que ele responde
  depois de uma sessão longa; um histórico já acumulado não é removido por esta opção.
- **O pacote:** `--package` informa o launcher, `com.gathin.tvhome`, a menos que a sua build tenha outro
  (um fork: o [SHOWCASE.md](../SHOWCASE.md) lista vários). Ele decide qual processo a gravação acompanha e
  qual o relatório lê, então um fork precisa passá-lo igualmente a `trace.py`, `trace_report.py` e
  `flamechart.py`: com o nome errado, o relatório imprime `–` em cada etapa em vez de dizer que o
  pacote não estava no trace, e o gráfico para em `no <package> process in the trace`.

## Quando uma gravação falha

Cada mensagem abaixo interrompe a execução no ponto em que ela falhou, com código de saída 1: as execuções já gravadas
continuam em `--out`, a que falhou não é gravada lá, e um `<scenario>-<n>.pftrace` anterior nesse caminho é
mantido - o arquivo puxado da TV fica em uma pasta temporária ao lado dele, e só um trace com conteúdo substitui
o arquivo. Cada mensagem é a última linha do traceback da execução.

- **`perfetto did not start on the TV (it ships with Android 9 and later): <the TV's answer>`** - o
  início voltou com `not found`, `inaccessible` ou um erro, citado depois dos dois-pontos. O Android 8 e
  anteriores não têm perfetto, e no 9 e no 10 os serviços de trace da TV ficam desligados até serem ativados
  ([Preparação](#preparação)); a ferramenta não muda essa configuração.
- **`perfetto is still running after the completion wait; no trace was pulled`** - é a duração definida na própria
  configuração de trace que encerra a gravação, e ela não tinha terminado 60 s depois do último passo. Nada foi puxado,
  o arquivo nesse caminho é de uma execução anterior ou não existe, e a gravação na TV é deixada como está.
- **`perfetto wrote an empty trace; run with --runs 1 and see tools/trace.md`** - o perfetto iniciou (a
  resposta dele é lida primeiro) e o arquivo que ele gravou não tinha dados, então o arquivo puxado foi descartado, o que
  estava nesse caminho foi mantido e a cópia da TV foi removida. `--runs 1` grava um único trace, então a falha é dessa
  única execução, e não de uma dentre várias. Duas coisas a verificar: os serviços de trace no Android 9 e 10
  ([Preparação](#preparação)) e a duração da gravação, que é de 3 s antes do primeiro passo, os `sleep`s
  da lista de passos e 2 s depois dela - portanto uma execução `custom` cujos passos não têm `sleep` grava por cerca de 5 s.

Uma falha ao limpar a pasta temporária local depois que um trace completo ou seus metadados JSON já foram publicados
imprime um aviso citando esse arquivo. Ele continua gravado, e os metadados e as gravações seguintes ainda são tentados;
a pasta `.trace-*` que sobrou pode ser removida quando o sistema de arquivos permitir. Falhas de download, de gravação
dos metadados e de publicação continuam interrompendo a execução.

## Relatório

Mantenha os traces `nav` separados dos traces de início (`home`, `cold`, `coldsys`, `custom`), já que as contagens de
quadros deles usam janelas de tempo diferentes. Cada conjunto de entrada e os dois lados de `--vs` precisam usar a mesma
família. Para uma pasta que contenha as duas, passe os arquivos correspondentes, como `traces/nav-*.pftrace`, em vez da
pasta.

```bash
tools/venv/bin/python tools/trace_report.py traces/before --vs traces/after --markdown
```

| Cenário | Números |
|---|---|
| Inícios (`home`, `cold`, `coldsys`, `custom`) | Do início ao primeiro quadro desenhado; as etapas dentro dele (`bindApplication`, `onCreate`, `onStart`, `onResume`, primeiro layout e desenho); depois os quadros desenhados e os prazos perdidos nos 1.5 s seguintes |
| `nav` | Tempo de quadro (mediana, percentil 90); desenho da RenderThread; espera pela GPU; prazos perdidos |

Com `--vs`, uma terceira tabela mostra a mudança em cada mediana. Uma execução acima do dobro da mediana recebe um
asterisco.

Slices ainda abertos quando a gravação termina não têm duração medida. O relatório deixa essas durações
de fora e conta apenas os desenhos concluídos. Se o primeiro desenho da RenderThread não terminou, o tempo até o primeiro
quadro também fica indisponível; as etapas do ciclo de vida concluídas continuam sendo relatadas.

Os tempos de quadro e os prazos perdidos precisam do [FrameTimeline](https://perfetto.dev/docs/data-sources/frametimeline),
disponível no Android 12 e mais recentes. Sem os dados dele para o processo do launcher, essas métricas são omitidas
(ou mostradas como `–` ao lado das execuções medidas). O `nav` continua contando os desenhos da RenderThread e relata a
duração deles e as esperas pela GPU quando disponíveis; a duração de um desenho não é o tempo completo do quadro.

## Regras

- **Repita as execuções.** Grave 5 execuções por build, na mesma TV, com a mesma configuração, tema e papel de parede.
  Compare as medianas.
- **Mantenha as execuções com asterisco.** Em geral são pressão de memória em uma TV de 1 GB. Relate-as; não as descarte.
- **Não execute `am start` depois de uma parada forçada com a tela inicial na frente.** O Android já reiniciou a tela
  inicial, então `onResume` aparece duas vezes. Use `cold` ou `coldsys`.
- **Os inícios a frio usam a intent HOME.** O `bench.py` e o trace `cold` enviam `MAIN` com a categoria
  `HOME`. Iniciar só o componente pode criar uma task comum ao lado da task Home, de modo que um
  toque posterior em Home cria outra instância. Compare execuções gravadas com o mesmo comando de início.
- **Verifique o controle depois.** Uma parada forçada desliga os assistentes de acessibilidade. O `trace.py` recoloca a
  lista depois da última execução, mas em alguns aparelhos TCL um assistente ainda não se conecta (`docs/TROUBLESHOOTING.md`).
- **Procure no lugar certo os ganhos de GPU.** Menos overdraw aparece como espera pela GPU em `nav`, não como tempo da
  thread principal.
- **Não espere ganho de latência de trabalho fora da thread principal.** Ele elimina trabalho, mas não encurta o
  tempo até o primeiro quadro.
- **Nunca faça commit dos arquivos `.pftrace`.** Eles contêm a lista de processos da TV.

O método completo de antes/depois para um pull request está em [`docs/workflows/perf-ab.md`](../workflows/perf-ab.md).
