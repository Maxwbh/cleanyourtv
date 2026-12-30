> Tradução para o português do Brasil de [docs/workflows/docs-notes.md](../../workflows/docs-notes.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Documentação e notas de solução de problemas

**Quando usar:** uma entrada de solução de problemas, uma correção no `PROMPT.md` ou qualquer outra mudança na
documentação.

- `docs/TROUBLESHOOTING.md` é agrupado por títulos (Connecting, Working on the TV e depois um por problema
  maior). Uma entrada é um item que abre com o sintoma em negrito, depois a causa e a correção, citando o
  modelo da TV e o firmware em que foi vista.
- A correção de algo em que o seu agente travou geralmente pertence ao `PROMPT.md`, como uma única frase a mais,
  neutra em relação à marca. Conhecimento específico de uma marca vai em `examples/` ou `docs/devices/`.
  Mudanças nas próprias regras de segurança vão para o mantenedor.
- Qual desses dois é o caso depende do aparelho, não da nota: uma unidade cujo código de produto corresponde a
  uma pasta de `examples/` que já está aqui e com a mesma build (uma segunda unidade, uma versão com outra marca
  ou um tamanho irmão) é uma segunda unidade daquele aparelho, e as notas dela vão no `README.md` daquela pasta,
  em uma seção própria - ou em uma segunda lista `debloat` ao lado da primeira, no formato que o passo 1 de
  `docs/workflows/tv-list.md` descreve -, e não em uma página própria em `docs/devices/`; um modelo de varejo,
  uma região ou uma linha de firmware diferente pode ter a própria pasta. Uma página em `docs/devices/` é para
  um aparelho que ainda não tem lista testada, ou para notas sobre a unidade que uma pasta já mede.
- Uma nota em `docs/devices/` recebe um link de uma página por onde o leitor passa: a linha da pasta dela em
  `examples/README.md`, quando o modelo tem lista própria, e a seção "Notes for models that have no tested list
  yet" dessa página, quando não tem. `tests/test_device_notes_index.py` falha em uma nota para a qual nada
  aponta, e foi assim que três delas foram encontradas paradas, sem ninguém ler. Essa seção também é uma
  afirmação: uma entrada arquivada ali diz que o modelo não tem lista, então, quando a lista chega, o link passa
  para a linha da tabela, onde `index_notes_with_their_own_list` o quer.
- Uma página nova em `docs/`, mesmo em uma pasta própria, recebe um link de uma página por onde o leitor passa:
  `CONTRIBUTING.md`, `README.md`, `AGENTS.md` ou uma página de `docs/` que já tenha link.
  `tests/test_docs_pages_reachable.py` percorre todas as páginas abaixo de `docs/` e falha em uma para a qual
  nada aponta (`pages under docs/ that nothing links to: docs/<the new page>.md`); um caminho dentro de um bloco
  de código é um exemplo, não um link. Foi assim que `docs/DOS-AND-DONTS.md` foi encontrada, uma página cuja
  própria regra é "no screenshots or reports in `docs/` that nothing links to" e que nada no repositório citava.
- Os comandos de uma nota e a tabela `Device` dela são os dois lugares em que os dados do aparelho do próprio
  colaborador acabam colados, e os dois são lidos: `tests/test_doc_addresses.py` quer `<tv ip>` ou
  `192.168.1.50` onde estava o endereço da unidade, e `tests/test_doc_identifiers.py` não quer nenhum endereço
  MAC nem Android ID, cada um relatado como `docs/devices/<name>.md:<line>: <the value>`. Um número de série não
  tem um formato que um teste consiga reconhecer, então é deixado de fora à mão:
  `docs/devices/coop-cotv-0001.md` já trouxe um na tabela Device enquanto as notas ao redor diziam que o número
  de série ficava de fora (removido desde então). As duas proteções leem a mesma frase do AGENTS.md que as
  listas seguem. Um comando que a nota mostra está sujeito a duas regras que não tratam do endereço. O que passa
  a `tools/disable.sh`, `restore.sh` ou `theme.sh` uma lista, uma pasta de tema ou `--reset` precisa indicar a
  TV, ou `tests/test_sh_commands_name_the_tv.py` o reprova como um comando que para antes de enviar qualquer
  coisa, com `Set TV_HOST to your TV's IP address`. O que inicia uma ferramenta em Python precisa indicar um
  interpretador na frente dela, ou `tests/test_documented_tool_commands.py` responde `Permission denied`
  (saída 126): as ferramentas são 100644 no git, exceto `tv.py` e `adb-closed.py`, e as páginas indicam o venv
  do checkout na frente delas, `tools/venv/bin/python -I tools/<x>.py`, já que esse venv também guarda os
  pacotes que elas importam.
  `TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py --fix <list>` passa nas duas, e é o formato que as
  notas já mostram.
- Vários testes fixam fatos nas notas de `docs/devices/`, no `PROMPT.md` e no `docs/TROUBLESHOOTING.md` (os
  arquivos `tests/test_*_note.py`). Se você reescrever um desses trechos, rode a suíte e preserve o fato.
- Dois deles avaliam onde o trecho fica, não só o que ele diz, então uma frase verdadeira ainda pode deixar a
  suíte vermelha. `tests/test_g09_key_repeat_note.py` quer a opção `key_filter` citada em exatamente uma seção,
  a que traz o bisect do G09/MOSR4, então um segundo item que a mencione falha com
  `key_filter is documented in 2 sections`: descreva o comportamento onde a opção não é o assunto.
  `tests/test_connecting_no_wireless_note.py` lê o *primeiro* item que cita tanto `adb tcpip 5555` quanto
  `adb devices` como a rota por cabo, então um item de Connecting colocado acima desse toma o lugar dele e três
  casos falham diante dos requisitos do item antigo (#1489, `TV_PORT`, `over USB`): adicione o seu abaixo dele,
  ou cite só um dos dois comandos.
- A documentação e o README andam juntos: uma lista nova ganha seu `tv.json` (as tabelas de TVs são geradas a
  partir dele), e um tema, complemento ou ferramenta ganha sua linha onde as outras estão.

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
