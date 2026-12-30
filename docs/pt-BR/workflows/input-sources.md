> Tradução para o português do Brasil de [docs/workflows/input-sources.md](../../workflows/input-sources.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Troca de entrada HDMI/AV

**Quando usar:** para diagnosticar ou mudar como o launcher troca para uma entrada HDMI ou AV em um aparelho: uma
fileira Inputs que abre a coisa errada, um `input_action` / `input_sources` ausente, um botão de entrada ou um
relato de que "o HDMI não funciona". Percorra a lista de verificação inteira mesmo quando o pedido cita um só
modelo ou uma só porta. Percorrer todos os itens é obrigatório; corrigir no mesmo pull request todas as lacunas
que você encontrar, não.

A troca de entrada não é um mecanismo só. Um aparelho pode usar o `ACTION_VIEW` padrão da URI do canal (confira
qual app o reivindica, [#805](https://github.com/Gathin23/cleanyourtv/issues/805)), uma ação ou componente do
fabricante em `input_action`, números de entrada do fabricante em `input_sources`, ou apenas o próprio painel de
entradas. A correção de um mecanismo não diz nada sobre outro.

## Checklist

Escreva o resultado de cada item no pull request ou no relatório da tarefa, ou diga por que ele não se aplica.

1. **Material existente.** Leia a pasta de `examples/` e as notas do modelo, os modelos relacionados da mesma
   placa ou marca, e as issues e pull requests abertos e fechados sobre o mesmo mecanismo.
2. **Mecanismo.** Diga qual este aparelho usa: `VIEW` padrão da URI do canal, uma ação ou componente do OEM, ou
   outra coisa. Não leve uma correção de um mecanismo para outro sem evidência deste aparelho.
3. **Inventário.** Liste todas as entradas HDMI/AV que o aparelho informa (`dumpsys tv_input`), com o id da
   entrada, o id de hardware e o valor de origem, não só a porta do relato. Um aparelho cujo `dumpsys tv_input`
   não mostra nada não tem entrada nenhuma para inventariar: o menu dele é o painel do próprio firmware, então o
   mapeamento é `source_panel_service` (o componente do painel, uma activity ou um serviço) e/ou
   `source_panel_action` (a ação à qual ele responde), com `source_panel_extra` para o extra de que alguns
   painéis precisam - [`examples/vidda-c1s-mt9669`](../../../examples/vidda-c1s-mt9669/) é esse aparelho. Registre
   ali o componente que você verificou, em vez de um id de entrada.
4. **Configuração.** Confira se `input_action`, `input_sources` ou o equivalente aplicável existem para o modelo
   e concordam com o inventário. Um modelo pode ter uma lista de debloat e ainda assim não ter o mapeamento de
   entradas.
5. **Evidência por valor.** Marque cada valor com uma destas opções: verificado no aparelho do relato com imagem
   e som externos; só verificação da entrada ou da sessão; emprestado de um modelo relacionado; não testado.
6. **O que falta.** Liste o que não foi conferido e o que está fora do escopo. Uma verificação parcial, um
   mapeamento emprestado ou uma verificação só da sessão nunca é descrita como verificação completa em aparelho
   real.
7. **Escopo.** Limite a mudança ao que a evidência sustenta. Relate as outras lacunas; elas não precisam ser
   corrigidas no mesmo pull request.

Omitir itens não verificados e depois dizer "corrigido" ou "verificado" não é aceitável. Itens não verificados
podem ficar, desde que estejam visíveis.

Chaves: `input_action`, `input_sources`, o painel `source_panel_service` / `source_panel_action` /
`source_panel_extra` acima e as entradas de `app_keys` no formato `input:<input id>` estão descritas em
[`themes/README.md`](../../../themes/README.md).

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.

Uma entrada de `input_sources` é conferida por `tests/test_manage_set_input_sources.py`: o `set` de
`tools/manage.py` recusa uma que o launcher ignoraria (`InputSources.mapped()`: sem `=`, com o `=` em primeiro, com
uma `/` na metade esquerda, com uma metade direita que não é nem `-` nem um número inteiro, ou uma segunda entrada
para uma entrada de vídeo já mapeada), de modo que um mapeamento que não mudaria nada na TV é relatado antes de o
tema ser enviado.
