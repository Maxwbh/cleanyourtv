> Tradução para o português do Brasil de [tools/relay.md](../../../tools/relay.md). Em caso de divergência, prevalece a página em inglês.

# tools/relay.py

Encaminha uma porta deste computador para a porta ADB da TV. Use-o quando o seu assistente de programação executa os
comandos em um sandbox que alcança este computador, mas não os outros dispositivos da sua rede. O Claude Code no macOS é
o caso mais comum: a privacidade de Rede Local bloqueia o sandbox dele, então o `tools/tv.py` esgota o tempo ou diz "No
route to host", mesmo que a TV responda a partir de um terminal comum.

```bash
# Em um terminal comum (Terminal, iTerm, VS Code), e deixe em execução:
tools/venv/bin/python -I tools/relay.py 192.168.1.50

# Depois, onde quer que o assistente execute as ferramentas:
export TV_HOST=127.0.0.1 TV_PORT=15555
tools/venv/bin/python -I tools/tv.py --probe
```

- **Opções:** `--tv-port` se a porta ADB da TV não for 5555, ou informe-a junto com o endereço (`192.168.1.50:5877`);
  `--port` para outra porta local (execute um relay por TV, cada um na sua porta), ou `--port 0` para que uma
  livre seja escolhida - a porta obtida está na linha que ele imprime. O endereço da TV usa por padrão
  `$TV_HOST` e a porta, `$TV_PORT`, como no `tools/tv.py`.
- **Ele imprime o `TV_HOST`/`TV_PORT` a usar**, e uma linha cada vez que não consegue alcançar a TV.
- **Pare-o com Ctrl-C** quando terminar.
- **Verifique que o ADB está fechado a partir de um terminal comum**, no IP da TV: `tools/adb-closed.py 192.168.1.50`.
  Pelo relay, `127.0.0.1` responde pelo relay, não pela TV, e de dentro do sandbox o IP da TV não
  responde de forma alguma, o que não prova nada. Com o `TV_HOST`/`TV_PORT` das ferramentas ainda exportado nesse
  terminal, ele para em "TV_PORT=15555 is a relay's port": execute `unset TV_HOST TV_PORT` antes.

## Segurança

- **Ele escuta apenas em `127.0.0.1`**, nunca na sua rede, e não tem opção para mudar isso. Outros
  dispositivos não conseguem usá-lo para alcançar a sua TV.
- **Os programas deste computador conseguem alcançar a porta ADB da TV por ele enquanto está em execução.** O ADB
  continua exigindo uma chave que a TV tenha aceitado ("Allow USB debugging?", "Permitir a depuração USB?"), mas pare o
  relay quando terminar, assim como você fecharia o próprio ADB de rede.

## Quando falha

- **"cannot reach 192.168.1.50:5555"**, impresso pelo relay: a TV está desligada ou em espera (algumas TVs saem da
  rede), em outra rede, ou a depuração de rede foi desligada. As ferramentas então veem a conexão
  ser redefinida pelo outro lado. Se a porta citada não for a da TV, ela veio de um `TV_PORT` exportado neste terminal:
  execute `unset TV_PORT` ou informe a porta da TV junto com o endereço (`192.168.1.50:5555`).
- **"cannot listen on 127.0.0.1:15555"**: já há um relay em execução nessa porta. Use-o ou escolha outra com
  `--port`.
- **"TV_PORT=15555 is a relay's port"**: o `TV_HOST`/`TV_PORT` das ferramentas está exportado neste terminal, então
  o relay encaminharia para o IP da TV na porta de um relay. Execute `unset TV_HOST TV_PORT` e informe o endereço IP
  da TV, ou informe a porta da TV junto com o endereço (`192.168.1.50:5555`).
- **"that is the relay itself"**: o endereço da TV foi informado como `127.0.0.1` com a porta do próprio relay, talvez
  por causa de um `TV_HOST=127.0.0.1:15555` exportado para as ferramentas neste terminal. Informe o endereço IP da TV.
- **"that is a URL, not the TV's address"** / **"that is a path, not the TV's address"**: o endereço veio
  de um navegador ou de uma página e traz um esquema ou um caminho (`http://192.168.1.50:5555`, `192.168.1.50/6/system`).
  Nenhum dos dois faz parte de um endereço, então o relay responde antes de iniciar, em vez de encaminhar para um host
  com o nome da URL. Informe só o IP (ou IP:porta).
- **"that is not the TV's address: an IPv6 address goes in brackets, closed, with only a port after them"**:
  falta o `]` no endereço IPv6 entre colchetes, ou há texto depois dele (`[fe80::1`, `[fe80::1]x:5877`); só um
  `:porta` pode vir depois do colchete de fechamento. Escreva `[fe80::1]:5555`, ou informe só o endereço e passe
  `--tv-port`.
- **"give the TV's IP address"**: nenhum endereço na linha de comando e nenhum `TV_HOST` exportado (uma variável
  só com espaços conta como não definida). Informe o IP da TV ou exporte `TV_HOST` como no primeiro exemplo.
- **"there is no address before the port"**: o endereço foi informado como `:5555` (ou `[]:5555`), sem nada antes
  dos dois-pontos. Ponha o IP da TV antes da porta: `192.168.1.50:5555`.
- **"--port: not a port number"** / **"--tv-port: not a port number"**: o valor está fora de 1-65535. `--port 0`
  pede uma porta local livre; `--tv-port` não tem um valor assim, já que a porta da TV é aquela em que a
  depuração dela escuta.
- **"not a port number: 'abc'"**, sem nenhuma opção na frente: o `TV_PORT` exportado neste terminal não é um
  número de 1 a 65535. Execute `unset TV_PORT` ou informe a porta da TV junto com o endereço (`192.168.1.50:5555`).
