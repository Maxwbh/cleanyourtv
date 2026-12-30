> Tradução para o português do Brasil de [docs/restore.md](../restore.md). Em caso de divergência, prevalece a página em inglês.

# Restaurando sua TV

[Voltar ao README](../../README.pt-BR.md#restaurando-sua-tv)

Guarde a lista que você aplicou. Uma linha devolve a TV ao que era:

```bash
TV_HOST=192.168.1.50 tools/restore.sh examples/<your tv>/debloat.txt                                    # Android TV
TV_HOST=192.168.1.50 tools/restore.sh examples/<your tv>/debloat.txt com.google.android.apps.tv.launcherx  # Google TV
```

No Windows, o mesmo comando para desfazer é:

```powershell
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost 192.168.1.50 examples\<your tv>\debloat.txt
```

e no Google TV a chamada recebe também o launcher original, `-Stock
com.google.android.apps.tv.launcherx`, depois da lista. `TV_HOST=... tools/restore.sh` não funciona no
PowerShell: isso define uma variável e depois chama um programa que o Windows não tem.

## O que o registro guarda

Antes de alterar qualquer coisa, `tools/disable.sh` anota como a TV estava:

- para cada pacote da lista, se estava ativado, já desativado ou não instalado;
- qual componente era o dono da tela Início;
- as três escalas de animação.

Esse registro fica em `~/.cleanyourtv/`, um arquivo por TV e lista.

- O arquivo recebe o nome do endereço pelo qual a TV foi acessada, então é `TV_HOST` que escolhe o registro:
  uma execução sem ele para com a mensagem do tv.py e não envia nada à TV, em vez de recorrer à
  lista inteira por causa de um registro que não consegue nomear.
- A lista também faz parte do nome: os oito caracteres depois do endereço são um hash do caminho da
  lista, resolvido antes; assim, `examples/x/debloat.txt`, `./examples/x/debloat.txt` a partir daquela pasta e
  um link simbólico para o arquivo chegam todos ao mesmo registro. Uma cópia da lista - uma que você guarda com suas
  anotações, um segundo checkout - é um arquivo diferente, com nome próprio: desfazer a partir dela não encontra
  registro, diz `no recovery record for this TV and list` enquanto o registro do original da cópia está
  em `~/.cleanyourtv/`, e segue o caminho sem registro descrito abaixo, que ativa todos os pacotes da lista,
  inclusive os que você mesmo tinha desativado. Desfaça com o arquivo que você aplicou, no checkout de onde você
  limpou a TV.
- O mesmo arquivo também pode gerar dois hashes. Um hard link, ou a mesma lista escrita com outras maiúsculas em
  um disco que não as diferencia (macOS, por padrão), é um só arquivo alcançado por um caminho com hash diferente:
  a execução encontra o registro feito para aquele arquivo e mostra qual usou (`using <record>, the
  record taken for this list under another spelling of its path`), em vez de recorrer à
  lista inteira.
- Entre dois registros que indicam esta TV e esta lista, não há escolha automática: a execução mostra os dois
  caminhos e para antes que qualquer coisa chegue à TV (`this TV and list have two recovery records:` e depois `Nothing
  was changed on the TV`). Ou são o nome antigo deste endereço ao lado do atual, ou duas grafias da lista que
  gravaram cada uma um registro antes de a busca acima existir, e eles podem discordar sobre o que estava ativado
  antes da limpeza - qual deles é esta TV, o script não tem como saber. Tire do caminho, conscientemente, o que não é
  o estado desta TV antes da limpeza e execute de novo.
- Uma segunda execução da mesma lista mantém o primeiro registro, em vez de gravar o estado já limpo por cima dele.
- Se você acrescentou pacotes à lista desde então, essa execução os adiciona ao registro antes de desativá-los, e
  um pacote da lista que não estava instalado antes, mas agora está instalado e ativado, é registrado como ativado.
- `check.py --fix` faz o mesmo antes de desativar qualquer coisa.

Guarde a lista que você aplicou. O script de restauração reproduz o registro, então um pacote que você mesmo tinha
desativado continua desativado e a tela Início volta para o componente que era o dono dela.

## O argumento do launcher original

O argumento `stock launcher` é só um plano B: havendo registro, é o launcher que de fato era o dono da tela Início
que a recebe de volta, e o argumento só é usado quando nada respondia pela HOME na ocasião
ou quando o launcher deste projeto era o dono dela.

O registro também anota se os launchers originais conhecidos estavam ativados, estejam na lista ou não, e o launcher
original só é reativado se estava:

- Um que já estava desativado (de fábrica, ou porque o script de instalação o tinha desativado antes de você
  aplicar esta lista) continua desativado e, se o launcher deste projeto era o dono da tela Início então, a tela Início volta para ele.
- Um registro anterior a essa anotação não informa isso; nesse caso, o script deixa aquele launcher como está
  e mostra o `tools/tv.py 'pm enable <package>'` que o reativa.

## Sem registro

Sem registro (uma execução antiga, um registro que você apagou ou a TV acessada em um novo endereço - o registro
é arquivado sob o endereço em que foi feito), o script avisa e recorre a ativar a
lista inteira e redefinir as escalas para `1.0`, que é o que ele fazia antes.

Um registro da mesma lista sob outro endereço é informado, com o arquivo, antes de esse lote rodar, já que
é o caso em que o plano B ativa pacotes que você tinha desativado antes da limpeza: desfaça
naquele endereço, ou renomeie o registro para o nome que a execução mostra. Se o outro endereço é uma
segunda TV que você limpou com a mesma lista, os dois registros estão certos e não há nada errado.

## Vendo o plano antes de enviar

Ao desfazer, cada comando é mostrado com `$ ` conforme é enviado. O mesmo lote pode ser mostrado sem enviar nada:

```bash
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/recovery.py --commands examples/<your tv>/debloat.txt
```

Ele mostra as linhas `pm enable`, o `cmd package set-home-activity` que devolve a tela Início e as três
escalas de animação. Não é preciso TV nem cliente ADB: o endereço em `TV_HOST` é só o que dá nome ao
registro, então uma execução sem ele para e avisa, em vez de procurar sob um nome que não pode conhecer. Também é
assim que se vê o plano B sem registro, descrito acima, antes de rodar: sem registro naquele endereço, o lote
ativa todos os pacotes da lista, e o comando o mostra e avisa, em vez de enviá-lo.

## O que a execução verifica depois

Depois do lote, `tools/restore.sh` relê a TV e sai com 1 quando a restauração, afinal, não se
confirmou - um pacote que o plano ativou e que continua desativado para o usuário 0 (`Still disabled after the restore,
although the plan enables them`) ou uma tela Início que resolve para um componente diferente do que está no
registro (`Home did not go back`). Cada uma dessas linhas termina com o comando `tools/tv.py` que conclui
aquele pacote ou aquela tela Início manualmente. Uma leitura que falha ou não informa nenhum componente só diz que a
verificação não pôde rodar (`Could not check Home`), o que não é o mesmo que uma restauração que falhou.

A saída 2 diz respeito à linha de comando, não à restauração: uma palavra que não é uma lista de debloat mais o
pacote opcional do launcher original - uma opção copiada de outro script, uma segunda lista, uma palavra a mais -, e
nada foi enviado à TV.

## Uma lista aplicada com `pm hide`

Três listas daqui são aplicadas com `pm hide` em vez de `pm disable-user`, porque o firmware delas recusa
o segundo para o shell: [FFALCON r34a0](../../examples/ffalcon-r34a0-cn/debloat.txt),
[PPTV p34a4p](../../examples/pptv-p34a4p/debloat.txt) e
[Redmi MiTV-ANTL0](../../examples/redmi-mitv-antl0/debloat.txt). O [XGIMI H1](../devices/xgimi-h1.md) oculta pelo
mesmo motivo, sem lista. Nelas, o comando de desfazer acima não consegue trazer um pacote de volta: ele envia
`pm enable`, que muda se um pacote está ativado e deixa oculto um que está oculto, e a verificação lê
`pm list packages -d --user 0`, que também não o informa - então a execução pode terminar sem erros com a TV
inalterada. Os cabeçalhos dizem isso e trazem o lote, com `pm unhide` no lugar de `pm enable`:

```bash
grep -vE '^\s*(#|$)' examples/<your tv>/debloat.txt | sed -E 's/\s+#.*$//' \
  | awk '{print "pm unhide " $1}' | TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --batch
```

`pm unhide` precisa de `MANAGE_USERS`, que o shell tem até o Android 6 e não tem a partir do 7.0; portanto, isso cobre
só os aparelhos mais antigos. [A página de solução de problemas](TROUBLESHOOTING.md#trabalhando-na-tv) traz o resto
desse limite.

## O que a restauração não altera

Ela deixa o novo launcher instalado (remova-o em Configurações → Apps da TV se quiser)
e não sabe de pacotes que você desativou fora da lista. Para voltar a usá-lo depois, execute o
script de instalação de novo; ele descobre qual launcher desativar mesmo quando a tela Início voltou para o
seletor do Android. Se a TV estiver inacessível, a própria página Configurações → Apps também pode reativar pacotes.

A proteção de tela também não está no registro. Se você escolheu a proteção de tela Relógio
([`docs/launcher.md`](launcher.md)), ou se as notas de uma pasta mandaram definir outra, o comando de desfazer deixa
essa escolha como está: o registro guarda os pacotes, o componente de Home e as três escalas
de animação, e nenhuma outra configuração. Remova o novo launcher depois disso e a proteção de tela ainda aponta para
`com.gathin.tvhome/.ClockDream`, um aplicativo que a TV não tem mais - defina a que você quer nas configurações de
proteção de tela da TV, ou por ADB com `settings put secure screensaver_components <component>` e
`screensaver_default_component`. Qualquer outra coisa que você mudou manualmente seguindo as notas de uma pasta, como
um formato de som surround ou nomes personalizados das entradas, também continua como você definiu.
