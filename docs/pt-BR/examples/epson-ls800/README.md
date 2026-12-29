> Tradução para o português do Brasil de [examples/epson-ls800/README.md](../../../../examples/epson-ls800/README.md). Em caso de divergência, prevalece a página em inglês.

# Epson LS800 (projetor a laser com Android TV 14)

Módulo Android TV HA90 da Epson (fabricado pela Askey, placa `sti6202d101`, Amlogic), firmware
UKG3.250826.001 (`u-2.05-U-0`, junho de 2026). As duas metades funcionam: a lista de debloat e o launcher
Clean Your TV como Home. Testado em 21 de outubro de 2026.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 10 pacotes que foram desativados, agrupados e comentados, com o que manter e por quê (o `build-and-install.sh` desativa o launcher original além disso) |
| `config.json` | Ordem da dock e blocos ocultos; envie com `tools/theme.sh` |

Todos os comandos rodam a partir da raiz do repositório, com o IP do projetor em `TV_HOST`.

## Ligar o ADB

Settings → Device Preferences → About → pressione OK em **Build** 7 vezes e depois Developer options. Este
firmware só oferece **Wireless debugging** (Depuração sem fio, TLS), não o ADB por rede comum, então pareie uma vez
com o `adb` do Google ([platform-tools](https://developer.android.com/tools/releases/platform-tools)):

1. Developer options → Wireless debugging → ligue → **Pair device with pairing code**.
2. `adb pair <ip>:<pairing port> <code>` e depois `adb connect <ip>:<port shown under IP address & Port>`.
3. `adb tcpip 5555`, para o `tools/tv.py` (porta 5555) funcionar. Aqui ela voltou sozinha depois de reiniciar.

O Android desliga a Depuração sem fio sempre que o Wi-Fi cai, então pareie de novo se a porta sumir.

## Instalar, do zero ou de novo

```bash
TV_HOST=<projector-ip> tools/disable.sh examples/epson-ls800/debloat.txt
TV_HOST=<projector-ip> launcher/build-and-install.sh
TV_HOST=<projector-ip> tools/theme.sh examples/epson-ls800
```

Compilar exige o JDK 17 e o Android SDK (`ANDROID_HOME`, plataforma 34). No Android 14,
o próprio `build-and-install.sh` envia o APK e roda `pm install -r`, então nenhuma confirmação na tela é
necessária.

### Extras configurados nesta unidade

```bash
# Names in the Inputs menu (this firmware has no Inputs screen in Settings to rename them).
# Undo: settings delete secure tv_input_custom_labels
TV_HOST=<projector-ip> tools/tv.py "settings put secure tv_input_custom_labels 'com.droidlogic.tvinput%2F.services.Hdmi2InputService%2FHW6,ARC:com.droidlogic.tvinput%2F.services.Hdmi3InputService%2FHW7,Nintendo%20Switch'"
```

A HDMI 1 se nomeia sozinha por CEC ("PlayStation 5"). O envio do log de operação da Epson é desligado em
Projector Settings → Information → Projector Operation Log Information, e não desativando
`com.epson.logcollection` (isso trava a tela Information).

## Reativar um app

```bash
TV_HOST=<projector-ip> tools/tv.py 'pm enable com.instagram.airwave'
```

Use o nome do pacote em `debloat.txt`. Para colocar tudo de volta, as ferramentas compartilhadas fazem cada parte:

```bash
# The list, and the stock launcher with it
TV_HOST=<projector-ip> tools/restore.sh examples/epson-ls800/debloat.txt com.google.android.tvlauncher
# The theme this folder pushed
TV_HOST=<projector-ip> tools/theme.sh --reset
# The Inputs names set above
TV_HOST=<projector-ip> tools/tv.py 'settings delete secure tv_input_custom_labels'
```

O `tools/restore.sh` deixa o novo launcher instalado, como faz com todas as listas; remova-o em
Settings → Apps do projetor se quiser que ele saia. Uma pasta de lista não traz script próprio: as pastas
que traziam um foram reduzidas às ferramentas compartilhadas ([#1717](https://github.com/Gathin23/cleanyourtv/issues/1717)).

## Mudar a dock ou o papel de parede

Edite `dock_apps` em `config.json` (quatro nomes de pacotes, da esquerda para a direita; `tools/tv.py 'pm list packages'`
os lista) e envie de novo:

```bash
TV_HOST=<projector-ip> tools/theme.sh examples/epson-ls800
```

Para um papel de parede, coloque um `wallpaper.jpg` (1920x1080) ao lado do `config.json` e envie do mesmo jeito;
`themes/README.md` tem as opções de escurecimento e rotação. `tools/theme.sh --reset` volta para a
configuração embutida do launcher.

## Botões do controle

Home, Input, Settings, o botão do menu do projetor, o microfone, Voltar e o volume funcionam todos sem o
launcher original. Dois botões são tratados pelo firmware antes de qualquer app os ver:

- **YouTube** envia `KEYCODE_MACRO_3`, que o framework do sistema da Epson fixa para o YouTube Music; neste
  firmware o YouTube Music encaminha direto para o YouTube. Mantenha o YouTube Music ativado, ou o botão
  abre a página dele na Play Store. Ele não pode ser remapeado para outro app.
- **Apps** (`ALL_APPS`) não faz nada depois que o launcher original é desativado: o Android 14 só o envia a um
  launcher do sistema. Reativar `com.google.android.tvlauncher` o traz de volta (junto com o trabalho em
  segundo plano da tela inicial original); a grade do novo launcher já lista todos os apps.

## Quando terminar

Desligue **USB debugging** (Depuração USB) e **Wireless debugging** (Depuração sem fio) nas Developer options,
revogue ali as autorizações de depuração, reinicie e verifique que o ADB está fechado:

```bash
tools/venv/bin/python tools/adb-closed.py <projector-ip>
```
