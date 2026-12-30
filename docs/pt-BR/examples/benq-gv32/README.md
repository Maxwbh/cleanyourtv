> Tradução para o português do Brasil de [examples/benq-gv32/README.md](../../../../examples/benq-gv32/README.md). Em caso de divergência, prevalece a página em inglês.

# BenQ GV32 (projetor portátil com Google TV 14)

Placa fabricada pela SDMC (produto `BenQ_GV01`, dispositivo `himalaya`, MediaTek m7332, 1,8 GB de RAM),
firmware UKNV.260626.001. As duas metades funcionam: a lista de debloat e o launcher (tela inicial) Clean
Your TV como Home. Testado em 21 de outubro de 2026.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 8 pacotes que foram desativados, agrupados e comentados, com o que manter e por quê (`build-and-install.sh` desativa o launcherx além deles) |
| `config.json` | Ordem do dock, bloco oculto e os botões Configurações e de perfil; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP do projetor em `TV_HOST`.

## Ligando o ADB

Settings → Device Preferences → About (Configurações → Preferências do dispositivo → Sobre) → pressione OK
em **Build** 7 vezes, depois Developer options (Opções do desenvolvedor) →
**Depuração sem fio** → **Pair device with pairing code** (parear com código). Depois, com o `adb` do
Google:

```bash
adb pair <ip>:<pairing port> <code>
adb connect <ip>:<port>        # the IP address & Port line on the Wireless debugging screen
adb tcpip 5555                 # so tools/tv.py works
```

A porta de conexão é aleatória e é anunciada por mDNS, que não atravessa o NAT do WSL2; varrer as portas
30000-50000 do projetor atrás da que aceita `adb connect` a encontra.

## Instalar, do zero ou de novo

1. **Primeiro, tire a rede Wi-Fi do assistente de configuração.** A rede salva na primeira configuração
   pertence a `com.google.android.tungsten.setupwraith`, e o Android a apaga no momento em que o
   setupwraith é desativado. No projetor: Settings → Network & Internet (Configurações → Rede e Internet)
   → sua rede → Esquecer, e depois conecte-se de novo. Confira com
   `tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"` (deve dizer `android.uid.system`).
2. Execute:

```bash
TV_HOST=<projector-ip> tools/disable.sh examples/benq-gv32/debloat.txt
TV_HOST=<projector-ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<projector-ip> tools/theme.sh examples/benq-gv32
```

O `disable.sh` pula o setupwraith sozinho enquanto ele ainda é dono do Wi-Fi, então o passo 1 só importa
para a troca do launcher: com o setupwraith ativado, a `RecoveryActivity` dele reivindica a tela Início atrás do
launcherx.

## Botões do controle ("RCI078/079", Bluetooth)

Sem o launcher original, estes continuam funcionando sozinhos: Início, Voltar, volume, o D-pad, os botões
YouTube, Netflix e Prime Video, Input (o seletor de entradas do Google), foco, correção trapezoidal
automática, o botão de ajuda da BenQ (Support Center) e o microfone.

Dois botões só eram atendidos pelo launcherx e ficam mortos sem ele. O `config.json` os mapeia por
scancode, o que precisa do HomeKeyService do launcher (`HOME_KEY_SERVICE=1` acima):

| Botão | Scancode (tecla Linux) | Mapeado para |
|---|---|---|
| Configurações (engrenagem) | 189 (`KEY_F19`) | Configurações do Android |
| Perfil (pessoa) | 433 (`KEY_LOGOFF`) | Plex (o seletor de perfis do Google TV ficava no launcherx) |

**A troca:** enquanto qualquer serviço de acessibilidade que filtra teclas estiver vinculado, este firmware
descarta as repetições de tecla mantida pressionada, então manter o Volume + pressionado move um passo em
vez de subir continuamente, como no
[TCL G09](../../devices/tcl-55p71b-g09-key-repeat.md). Verificado dos dois jeitos nesta unidade: a
subida contínua volta assim que o assistente é desvinculado. Para preferir a subida contínua, deixe de fora
`HOME_KEY_SERVICE=1`, ou desligue o assistente:

```bash
TV_HOST=<projector-ip> tools/tv.py "settings put secure enabled_accessibility_services ''; settings put secure accessibility_enabled 0"
```

### Ou manter a subida contínua e o botão Configurações, com o launcherx redirecionado

Testado na mesma unidade em 30 de outubro de 2026 com o launcher 3.2, conferido com o controle real e depois
de uma reinicialização, do jeito que a
[lista do Google TV Streamer](../../../../examples/google-tv-streamer-4k-kirkwood/debloat.txt) descreve: launcherx ativado de
novo, a tela inicial dele mandada de volta para este launcher e o assistente ligado sem filtrar teclas.
Adicione estas chaves ao `config.json` e deixe de fora `app_keys` (elas precisam de filtragem de teclas):

```json
"stock_home_redirect": "com.google.android.apps.tv.launcherx",
"key_filter": false
```

```bash
TV_HOST=<projector-ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<projector-ip> tools/theme.sh examples/benq-gv32
TV_HOST=<projector-ip> tools/tv.py 'pm enable com.google.android.apps.tv.launcherx'
```

O volume mantido pressionado sobe continuamente, o botão Configurações abre as Configurações pelo launcherx,
e a busca por voz de uma música ou vídeo volta a trazer resultados. A tecla Início mostra o launcherx por um
instante e depois este launcher. O setupwraith continua desativado.

O preço é o botão de perfil. O launcherx responde a ele abrindo `.home.HomeActivity` e depois
`.profile.chooser.ProfileChooserActivity`, e o redirecionamento vê a primeira e traz este launcher de volta
cerca de 100 ms depois, por cima do seletor, então o botão parece não fazer nada.

Se o launcher sofrer force-stop enquanto o launcherx está na tela, a tela Início fica no launcherx até outro app
abrir: com `key_filter` em false, o assistente nunca vê a tecla Início. Coloque o assistente de volta
gravando `enabled_accessibility_services` de novo, como o comando em Botões do controle acima faz, mas com
`com.gathin.tvhome/.HomeKeyService`.

## Manter Power pressionado mostra um círculo cinza vazio

Isso é o firmware, não o debloat nem o launcher: o overlay de produto dele
(`framework-res__auto_generated_rro_product.apk`) define `config_globalActionsList` como um array vazio,
então o menu de energia abre sem entradas. Ele fica igual com o launcher em force-stop. Em vez disso,
reinicie por Settings → System → Restart (Configurações → Sistema → Reiniciar).

## Reativar um app

```bash
TV_HOST=<projector-ip> tools/tv.py 'pm enable com.instagram.airwave'
```

Use o nome do pacote de `debloat.txt`. Para devolver tudo e dar a tela Início ao launcherx novamente:

```bash
TV_HOST=<projector-ip> tools/restore.sh examples/benq-gv32/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<projector-ip> tools/theme.sh --reset
```

Desligue o assistente de teclas como mostrado em Botões do controle, e
`tools/tv.py 'pm uninstall com.gathin.tvhome'` remove o próprio launcher.

## Mudar o dock ou o papel de parede

Edite `dock_apps` no `config.json` (nomes de pacotes, da esquerda para a direita; `columns` define quantas
vagas) e envie de novo:

```bash
TV_HOST=<projector-ip> tools/theme.sh examples/benq-gv32
```

Para um papel de parede, coloque um `wallpaper.jpg` (1920x1080) ao lado do `config.json` e envie do mesmo
jeito; `themes/README.md` tem as opções de escurecimento e rotação. `tools/theme.sh --reset` volta à
configuração integrada do launcher.

## Quando terminar

Desligue a **Depuração USB** e a **Depuração sem fio** nas Opções do desenvolvedor, revogue ali as
autorizações de depuração, reinicie e confira que o ADB está fechado:

```bash
tools/venv/bin/python tools/adb-closed.py <projector-ip>
```
