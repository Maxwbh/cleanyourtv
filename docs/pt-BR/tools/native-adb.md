> Tradução para o português do Brasil de [tools/native-adb.md](../../../tools/native-adb.md). Em caso de divergência, prevalece a página em inglês.

# Usar uma conexão pareada do ADB do Google

O cliente em Python continua sendo o padrão. Se a TV oferece Depuração sem fio criptografada,
o `adb_shell` não consegue falar o protocolo TLS dela. O backend opcional do ADB do Google permite que as ferramentas
existentes usem essa conexão sem abrir uma porta ADB em texto simples.

Instale primeiro o platform-tools do Google e as dependências usuais de `tools/requirements.txt`.
Na TV, ative a Depuração sem fio. Faça o pareamento com o endereço, a porta e o código de **Pair device
with pairing code** (Parear o dispositivo com um código de pareamento) e depois conecte ao endereço e à porta separados,
que aparecem na tela principal da Depuração sem fio:

```bash
adb pair <tv-ip>:<pairing-port>
adb connect <tv-ip>:<connection-port>
export TV_ADB_BINARY=/absolute/path/to/adb
export TV_HOST=<tv-ip>:<connection-port>
tools/venv/bin/python -I tools/tv.py --probe
```

O ADB do Google cuida do pareamento e da autenticação; as ferramentas não leem a chave privada dele nem
implementam TLS. Use a porta de conexão atual da tela principal: ela pode mudar quando a depuração
é desligada e ligada ou quando a TV reinicia. `TV_HOST` e `TV_PORT` têm o significado de sempre. Endereços IPv6
usam `[address]:port`. O executável também pode ser um nome no PATH, como `adb`.

O backend exige um transporte já conectado e autorizado. Toda operação seleciona
exatamente esse endpoint com `adb -s`; ele nunca recorre a outra TV nem executa `adb tcpip`
para mudar o modo de depuração da TV. O `close()` dele deixa em execução a conexão e o servidor
compartilhados do ADB do Google, então outras ferramentas que os usam continuam funcionando.

A configuração é lida pelo `tools/tv.py`, então toda ferramenta que alcança a TV por meio dele usa o
backend: os scripts `tools/disable.sh`, `tools/restore.sh`, `tools/theme.sh` e
`launcher/build-and-install.sh`, e as ferramentas em Python, `tools/check.py` (a verificação depois de uma
atualização de firmware), `tools/privacy.py`, `tools/bench.py`, `tools/trace.py`,
`tools/theme_restart.py`, `tools/b64push.py`, `tools/recovery.py` e `tools/manage.py`.
As verificações de segurança que eles já fazem continuam sendo executadas e, em um aparelho cujo único ADB de rede é a
Depuração sem fio, é assim que a verificação depois de uma atualização roda sem abrir a porta em texto simples com
`adb tcpip 5555`. Faça backup primeiro e siga o `PROMPT.md` antes de mudar uma TV. Por exemplo:

```bash
tools/venv/bin/python -I tools/tv.py --screenshot shots/before.png
```

Ao terminar, desligue na TV a Depuração sem fio e qualquer outro modo de depuração ativado
e revogue as autorizações. Verifique a porta de conexão que você anotou com
`python3 tools/adb-closed.py <tv-ip> <connection-port>` antes de reiniciar e, depois do reinício, verifique que
a depuração continua desligada. Códigos de pareamento, chaves e capturas de tela ficam privados.

## macOS: um `adb` padrão que não alcança a rede local

No macOS 15 (Sequoia), o comando `adb` inicia seu próprio daemon de servidor (`adb fork-server server`) e
deixa o trabalho com ele. A privacidade de Rede Local concede a permissão ao app que executou o comando -
Terminal, iTerm2, VS Code - e esse daemon sobrevive ao comando, o que o relato interpreta como a
permissão não chegar até ele: `adb connect <tv-ip>:5555` responde `failed to connect to '<tv-ip>:5555': No
route to host (65)` enquanto o `tools/tv.py`, na mesma janela, alcança a TV. Relatado no macOS Sequoia
em [#3336](https://github.com/Gathin23/cleanyourtv/issues/3336), que não informa o modelo da TV.

O cliente em Python não precisa de nada aqui, já que abre o próprio socket a partir da janela que tem a
permissão. O binário padrão é o que `TV_ADB_BINARY` executa para um pareamento de Depuração sem fio, e o que
`adb install` e `adb push` usam. O relay abaixo, por sua vez, roda nessa janela: ele escuta no
loopback, que a verificação de Rede Local não cobre, e encaminha para a TV a partir do processo que
tem a permissão. Salve-o como `relay.py`:

```python
#!/usr/bin/env python3
"""Forward 127.0.0.1:<local port> to <tv ip>:<tv port>, for a stock adb blocked on macOS."""
import socket
import sys
import threading


def pipe(src, dst):
    try:
        while data := src.recv(65536):
            dst.sendall(data)
    except OSError:
        pass
    finally:
        for sock in (src, dst):
            sock.close()


def main():
    tv_host, tv_port, local_port = sys.argv[1], int(sys.argv[2]), int(sys.argv[3])
    server = socket.socket()
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind(("127.0.0.1", local_port))
    server.listen(8)
    print(f"relaying 127.0.0.1:{local_port} -> {tv_host}:{tv_port}", flush=True)
    while True:
        client, _ = server.accept()
        try:
            upstream = socket.create_connection((tv_host, tv_port), timeout=10)
            upstream.settimeout(None)  # the connect timeout must not cut an idle session off later
        except OSError as e:
            print(f"cannot reach {tv_host}:{tv_port}: {e} (is the TV on, and network debugging still on?)",
                  flush=True)
            client.close()
            continue
        threading.Thread(target=pipe, args=(client, upstream), daemon=True).start()
        threading.Thread(target=pipe, args=(upstream, client), daemon=True).start()


main()
```

Uma tentativa que não consegue alcançar a TV, por recusa ou por tempo esgotado, é impressa e o relay volta a
esperar o próximo cliente, o mesmo limite que o `tools/relay.py` mantém em torno da conexão dele. Sem isso
o erro encerraria o programa, e uma TV que estivesse em espera durante um comando `adb` deixaria todos os comandos
seguintes recusados na porta de loopback até o relay ser iniciado de novo.

Inicie-o para a porta que o `adb` precisa alcançar e dê o endereço de loopback tanto ao `adb` quanto às ferramentas:

```bash
python3 relay.py <tv-ip> 5555 15555
adb connect 127.0.0.1:15555
export TV_ADB_BINARY=adb
export TV_HOST=127.0.0.1:15555
tools/venv/bin/python -I tools/tv.py --probe
```

Um pareamento passa por uma segunda cópia, na porta de pareamento, enquanto a primeira mantém a conexão:
por exemplo, `python3 relay.py <tv-ip> 37123 37123` e depois `adb pair 127.0.0.1:37123`, já que as duas
portas são diferentes. Duas coisas a ter em mente, pois ele contorna a negação em vez de corrigi-la:

- Ele precisa ficar em execução enquanto o `adb` for usado. Se você o parar, a conexão que ele mantém parecerá uma
  TV que sumiu; `adb kill-server` só reconecta por ele enquanto ele estiver escutando.
- O que ele encaminha é a porta em texto simples, embora só a partir de `127.0.0.1`, então nada mais na rede
  alcança a TV por ele. O cliente em Python não precisa de relay nenhum, e uma janela que seja ela mesma
  negada pela privacidade de Rede Local continua falhando: isso é o item sobre macOS em
  [docs/TROUBLESHOOTING.md](../TROUBLESHOOTING.md#conexão), não este.
