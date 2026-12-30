> Tradução para o português do Brasil de [docs/workflows/perf-ab.md](../../workflows/perf-ab.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: medir uma mudança de desempenho do launcher, antes e depois

**Quando usar:** qualquer mudança em `launcher/`. A verificação de regressão abaixo é opcional para a maioria delas
(cerca de seis minutos em uma TV), mas bem-vinda. Uma mudança feita para deixar o launcher mais rápido ou mais
leve, ou uma cuja verificação falhe, segue depois o método completo que a #666 usou, para mostrar de quanto foi a
diferença e para onde foi o tempo.

## A verificação de regressão, para qualquer mudança no launcher (opcional)

1. **Antes de mudar qualquer coisa,** instale a build de base com `launcher/build-and-install.sh` e rode:

   ```bash
   TV_HOST=<tv ip> tools/venv/bin/python -I tools/bench.py --out-dir work/bench-before
   ```

2. Faça a mudança, instale a sua build do mesmo jeito e rode
   `tools/venv/bin/python -I tools/bench.py --out-dir work/bench-after`.
3. Compare os dois arquivos `result.json`. Deixe de fora qualquer campo que seja `null` nos dois:

   | Campo | Falha quando o valor de depois está |
   |---|---|
   | `response_ms.p50` | mais de 10% e 5 ms acima do de antes |
   | `return_to_home_ms.p50` | mais de 10% e 10 ms acima do de antes |
   | `cold_start_ms.p50` | mais de 10% e 30 ms acima do de antes |
   | `jank_pct` | mais de 1 ponto acima do de antes |
   | `pss_mb` | mais de 2 MB acima do de antes |
   | `idle_launcher_cpu_pct` | mais de 0,5 ponto acima do de antes |

   Mais dois números ficam no mesmo arquivo, sem limite aqui. `movement_ms` é o fim dos quadros que uma tecla
   desencadeou, então uma mudança que faz o foco assentar mais tarde - um deslize de destaque mais longo, um
   quique a mais, uma rolagem mais lenta - o altera enquanto `response_ms` fica onde estava: compare-o do mesmo
   jeito que `response_ms` quando a sua mudança mexer com movimento. `idle_cpu_pct` é a CPU ociosa da TV inteira,
   não a do launcher (essa é `idle_launcher_cpu_pct`, acima), então outros apps o alteram; leia-o como contexto.

4. **Se um campo falhar,** siga o método abaixo com aquele cenário (`home`, `cold` ou `nav`) para achar o custo.
   Corrija e volte ao passo 2. Correções que costumam funcionar:
   - fazer o trabalho depois do primeiro quadro;
   - pular o trabalho quando nada mudou;
   - decodificar as imagens no tamanho de exibição;
   - guardar os resultados em vez de recalculá-los.
5. Ponha os seis campos, antes e depois, no PR, mais o `movement_ms` quando a sua mudança mexer com movimento. Se
   um recurso precisa custar alguma coisa, dê o número e o motivo. Quando ele estiver funcionando, dedique mais
   uma passada ao custo dele.

Algumas notas sobre os números:
- **Ruído:** duas execuções da mesma build em uma TCL C755 diferiram em 0 ms na resposta às teclas, em até 45 ms na
  partida a frio e em 1 MB no PSS, e os limites ficam acima disso. Repita as duas builds se um campo cair perto do
  limite.
- **Tempo de execução:** uma execução completa leva cerca de 6 minutos, e a TV precisa ficar acordada durante ela:
  um aparelho que entra em espera derruba o ADB, e a execução para ali sem gravar o `result.json`.
- **TVs que não registram teclas injetadas:** `return_to_home_ms` é `null`, e `response_ms` inclui a ida e volta do
  ADB. Ele ainda compara duas builds na mesma TV. Leia `keys.measured` em relação a `keys.lost` antes de confiar
  nele: onde quase nenhuma tecla foi medida (34 de 108 em uma Sony BRAVIA UR3, cujo `input` leva cerca de 480 ms),
  rode as duas builds de novo com `--frame-time`. Cada quadro que reage é então cronometrado a partir do próprio
  vsync, e a volta à tela inicial, pelo `TotalTime` de `am start -W`, e o `result.json` diz `"timing": "frame"`.
  Esses números deixam de fora o caminho da própria tecla até o app, então compare uma execução cronometrada por
  quadro apenas com outra execução cronometrada por quadro da outra build, nunca com uma padrão.

## O método completo

Ferramentas: [`tools/trace.py` e `tools/trace_report.py`](../tools/trace.md),
[`tools/flamechart.py`](../tools/flamechart.md) e [`tools/screendiff.py`](../tools/screendiff.md).
Instale-as uma vez:

```bash
tools/venv/bin/pip install -r tools/requirements-perf.txt
```

Copie esta lista de verificação para as suas notas e vá marcando:

```
- [ ] 1. Escrever o cenário e as fatias que você espera reduzir
- [ ] 2. Fazer o trace da build de base, 5 execuções
- [ ] 3. Fazer o trace da sua build, 5 execuções
- [ ] 4. Relatório; se a mudança não aparece ali, voltar ao código
- [ ] 5. Desenhar os flame charts
- [ ] 6. Capturas de tela idênticas, ou a mudança visual descrita
- [ ] 7. Conferir o comportamento que a sua mudança poderia quebrar
- [ ] 8. Escrever tudo
```

## 1. Decida antes de medir

Escreva duas coisas:
- **O cenário:** `home` (a volta à tela inicial), `cold` (partida) ou `nav` (direcional, desenho).
- **Os nomes das fatias** que a sua mudança deve remover ou encurtar, por exemplo `activityResume`,
  `RV OnBindView`.

Eles viram o cenário do `trace.py` e o `--highlight` do `flamechart.py`. Escolhê-los depois de olhar os resultados
não prova nada.

## 2–3. Faça o trace das duas builds

Instale cada build com `launcher/build-and-install.sh`, usando a mesma configuração, o mesmo tema e o mesmo papel de
parede. Deixe a tela inicial parada por um minuto depois de cada instalação e então grave:

```bash
tools/venv/bin/python -I tools/trace.py home --runs 5 --out traces/before   # build de base instalada
tools/venv/bin/python -I tools/trace.py home --runs 5 --out traces/after    # a sua build instalada
```

## 4. Relatório

```bash
tools/venv/bin/python tools/trace_report.py traces/before --vs traces/after --markdown
```

- **Nenhuma mudança, ou as etapas erradas mudaram:** corrija o código antes de desenhar qualquer coisa.
- **Uma execução com asterisco** (acima do dobro da mediana) fica na tabela, identificada como valor atípico.

## 5. Desenhe

```bash
tools/venv/bin/python tools/flamechart.py traces/before traces/after \
    --highlight '<the slices from step 1>' \
    --subtitle '<TV>, <Android version> · magenta: <what they are>' --out work/chart.png
```

Para uma mudança na tela inicial, acrescente os quadros depois da partida:

```bash
tools/venv/bin/python tools/flamechart.py traces/before traces/after \
    --window start:1500 --threads RenderThread --highlight '^DrawFrame' --out work/frames.png
```

As duas imagens são gravadas em `work/`, a pasta em que os resultados do bench do passo 1 já estão e que o git
mantém fora da árvore: rode `mkdir -p work` antes se você pulou aquela verificação.

## 6. Capturas de tela

Tire a mesma captura de tela nas duas builds e depois compare:

```bash
tools/venv/bin/python -I tools/tv.py --screenshot shots/before.png HOME DPAD_RIGHT   # em cada build
tools/venv/bin/python tools/screendiff.py shots/before.png shots/after.png \
    --mask <clock box> --blur <network name box> --out shots/before-after.png
```

`identical` sustenta "nenhuma mudança visível". Se ele disser `different`, descubra o motivo antes de publicar.

## 7. Comportamento

Na TV, confira o que a sua mudança poderia quebrar e anote o que você viu. Para a volta à tela inicial, por exemplo:
- um app desativado enquanto outro app estava na frente some na volta;
- o foco volta ao bloco de onde você saiu;
- Home estando na tela inicial vai para o primeiro bloco.

## 8. O pull request

- **Testado em:** a TV, a versão do Android e o firmware.
- **As tabelas:** `trace_report.py --markdown` antes, depois e a mudança, com os valores atípicos identificados.
- **Os gráficos:** cada um com o seu `--highlight` informado.
- **As capturas de tela:** o par do `screendiff.py` e o resultado dele.
- **As verificações de comportamento:** o que você conferiu e o que viu.
- **Deixe de fora** `traces/` e as capturas de tela brutas: são grandes e contêm detalhes da sua TV. Os gráficos são
  desenhados em `work/` pelo mesmo motivo: o lugar deles é a descrição, não a árvore.
