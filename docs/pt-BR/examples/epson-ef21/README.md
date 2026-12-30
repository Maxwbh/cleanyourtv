> Tradução para o português do Brasil de [examples/epson-ef21/README.md](../../../../examples/epson-ef21/README.md). Em caso de divergência, prevalece a página em inglês.

# Epson EF-21 (projetor laser com Google TV 14)

Placa fabricada pela SDMC (modelo `HB35`, dispositivo `himalaya`, MediaTek m7332, 1,8 GB de RAM), firmware
UKNV.260904.001. A mesma placa do [BenQ GV32](../benq-gv32/README.md), cuja lista serve de ponto de partida
para esta. As duas metades funcionam: a lista de debloat e o launcher (tela inicial) Clean Your TV como Início.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 13 pacotes que a lista desativa (YouTube, YouTube Music e Netflix, também desligados nesta unidade, estão comentados), agrupados e comentados, com o que manter e por quê (o `build-and-install.sh` desativa o launcherx além disso) |
| `config.json` | Ordem da dock e o bloco oculto do player USB; envie com `tools/theme.sh` |

Todos os comandos são executados na raiz do repositório, com o IP do projetor em `TV_HOST`.

## Ativando o ADB

Settings → System → About (Configurações → Sistema → Sobre) → pressione OK em **Android TV OS build** 7 vezes,
depois Developer options (Opções do desenvolvedor) → **Depuração USB**. Nesta unidade, só isso já abriu o ADB
pela rede na porta 5555:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --probe
```

Aceite "Allow USB debugging?" no projetor na primeira vez.

## Instalar, do zero ou de novo

1. **Primeiro tire a rede Wi-Fi do assistente de configuração.** A rede salva na primeira configuração
   pertence ao `com.google.android.tungsten.setupwraith`, e o Android a apaga no momento em que o setupwraith
   é desativado. No projetor: Settings → Network & Internet → sua rede → Forget (Esquecer), depois conecte-se a
   ela novamente. Confira com `tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"` (deve aparecer
   `android.uid.system`).
2. Execute:

```bash
TV_HOST=<tv ip> tools/disable.sh examples/epson-ef21/debloat.txt
TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/epson-ef21
```

3. A lista desativa a proteção de tela ambiente do Google, então ative a proteção de tela de relógio do
   launcher:

```bash
TV_HOST=<tv ip> tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream; settings put secure screensaver_enabled 1'
```

## Botões do controle

Sem o launcher original, estes continuam funcionando sozinhos: Início, Voltar, volume, o direcional, Input e
o botão do Prime Video. A lista deixa YouTube, YouTube Music e Netflix comentados; se você
descomentá-los, os botões do YouTube e da Netflix não farão nada.

O botão Settings (engrenagem) não faz nada depois que o launcherx é desativado: ele envia o scancode 249, que o
layout de teclas do controle não mapeia. As Configurações continuam a um toque de distância na pílula Configurações
do launcher (Início, depois Cima). O serviço de teclas do launcher (`HOME_KEY_SERVICE=1`) poderia mapeá-lo de
volta, mas nesta placa um serviço de filtragem de teclas vinculado descarta as repetições de tecla mantida
pressionada (manter o volume pressionado move um passo por pressionamento). A
[nota sobre a tecla Settings](../../devices/epson-ef21-settings-key.md) traz a engrenagem de volta com uma
sobreposição de layout de teclado, sem assistente de teclas, então o volume mantido pressionado continua subindo
em rampa.

## Reativar um app

```bash
TV_HOST=<tv ip> tools/tv.py 'pm enable com.netflix.ninja'
```

Use o nome do pacote em `debloat.txt`. Para colocar tudo de volta e devolver o Início ao launcherx:

```bash
TV_HOST=<tv ip> tools/restore.sh examples/epson-ef21/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv ip> tools/theme.sh --reset
```

Depois, `tools/tv.py 'pm uninstall com.gathin.tvhome'` remove o próprio launcher.

## Depois de uma atualização de firmware

O atualizador da Epson fica ativado. Uma atualização pode reativar pacotes, então confira depois e desative-os
de novo:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py examples/epson-ef21/debloat.txt --fix
```

## Mudar a dock ou o papel de parede

Edite `dock_apps` em `config.json` (nomes de pacotes, da esquerda para a direita; `columns` define quantos
espaços há), depois envie de novo:

```bash
TV_HOST=<tv ip> tools/theme.sh examples/epson-ef21
```

Para um papel de parede, coloque um `wallpaper.jpg` (1920x1080) ao lado de `config.json` e envie do mesmo jeito;
`themes/README.md` traz as opções de escurecimento e rotação. `tools/theme.sh --reset` volta à
configuração integrada do launcher.

## Quando terminar

Desligue a **Depuração USB** em Developer options, revogue ali as autorizações de depuração, reinicie
e confira que o ADB está fechado:

```bash
tools/venv/bin/python -I tools/adb-closed.py <tv ip>
```
