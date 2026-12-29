> Tradução para o português do Brasil de [tools/screendiff.md](../../../tools/screendiff.md). Em caso de divergência, prevalece a página em inglês.

# tools/screendiff.py

Verifique que uma captura de tela de antes e uma de depois são idênticas fora das regiões que você mascarar e grave o par
lado a lado com os detalhes privados desfocados. Todo PR de desempenho afirma "no visible change"; isto comprova.

```bash
tools/venv/bin/pip install -r tools/requirements-perf.txt     # Pillow
tools/venv/bin/python tools/screendiff.py shots/before.png shots/after.png \
    --mask 90,40,900,220 --blur 1265,125,1525,197 --out shots/before-after.png
```

| Código de saída | Impresso | Significado |
|---|---|---|
| 0 | `identical (1 region masked): ...` | Nenhum pixel fora das máscaras difere em mais de 8 |
| 1 | `different: N pixels differ ..., inside x0,y0,x1,y1` | Descubra o motivo antes de publicar |
| 2 | um erro | Tamanhos diferentes, uma caixa fora da imagem, uma captura de tela ilegível (a mensagem diz se é a `before` ou a `after`, e uma imagem cortada no meio conta), um `--out` ou `--diff` que ele não consegue gravar, um que cite qualquer uma das duas capturas - o par seria gravado por cima da imagem que está sendo comparada - e um que recebeu um nome vazio - `--out "$OUT"` com `OUT` não definido: omita a opção para comparar sem gravar |

| Opção | Observações |
|---|---|
| `--mask x0,y0,x1,y1` | Fica fora da comparação. Pode ser repetida. Só para o que muda sozinho: relógio, saudação, linha de estatísticas, legenda do papel de parede. |
| `--blur x0,y0,x1,y1` | Pixelada nas duas capturas do par. Pode ser repetida. Para o nome do Wi-Fi, fotos de conta. Não afeta a comparação. |
| `--out PNG` | O par com rótulos, na escala de `--scale` (padrão 0.5). Um nome que seja o do arquivo `before` ou `after` é recusado antes de qualquer um ser lido, então um `--out` digitado errado não pode sobrescrever uma captura de tela. |
| `--scale N` | Tamanho de cada captura no par, maior que 0 e no máximo 1 (padrão 0.5). Cada dimensão redimensionada mantém pelo menos um pixel. A comparação e o `--diff` usam a resolução original. |
| `--diff PNG` | Os pixels que diferem, em branco sobre preto. A mesma regra: nenhuma das duas capturas pode ser citada. |
| `--labels` | Os dois rótulos acima do par, separados por vírgula (`Before,After` por padrão); qualquer quantidade diferente de dois é recusada. |
| `--threshold N` | Diferença de canal a ignorar (padrão 8, ruído de compressão). |

Cada imagem de saída só substitui um relatório existente depois que a codificação termina. Uma gravação que falha
deixa esse relatório intacto e remove o arquivo novo parcial. Um link simbólico no destino é mantido; uma saída
com vários hard links é recusada, em vez de deixar os outros nomes dela com a imagem antiga.

## Caixas

As caixas são `x0,y0,x1,y1` em pixels da captura de tela. Em uma TV 1080p com o layout padrão:
- **Saudação, relógio e data:** `90,40,900,220`.
- **Nome da rede:** cerca de `1265,125,1525,197`.

A barra superior muda de lugar conforme a configuração, e o layout em hebraico a espelha. Leia os limites da pílula de
Wi-Fi na sua TV:

```bash
tools/venv/bin/python -I tools/tv.py 'uiautomator dump /data/local/tmp/ui.xml >/dev/null; grep -o "id/btnWifi\"[^>]*bounds=\"[^\"]*\"" /data/local/tmp/ui.xml; rm /data/local/tmp/ui.xml'
```

## Regras

- **Faça as duas capturas de tela do mesmo jeito.** Os mesmos toques de tecla, a mesma espera, o mesmo tema e papel de
  parede: `tools/tv.py --screenshot shots/before.png HOME DPAD_RIGHT`.
- **Nunca mascare uma região que a sua mudança afeta.**
- **Não aumente o `--threshold` para fazer uma diferença sumir.** Se algo realmente mudou, diga o quê no PR.
- **Compare a tela inicial, não a TV ao vivo, HDMI ou Netflix.** Esses saem vazios na captura na maioria das TVs.

O método completo de antes/depois para um pull request está em [`docs/workflows/perf-ab.md`](../workflows/perf-ab.md).
