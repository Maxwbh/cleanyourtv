> Tradução para o português do Brasil de [examples/tcl-g06-us-google-tv/README.md](../../../../examples/tcl-g06-us-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL Smart TV, G06 (Google TV 11, firmware dos EUA)

Placa MediaTek MT9221 (dispositivo `G06`, produto `G06_2K_US`), build AR2101 / AR38, software TCL
V8-T221T04-LF1V122. As duas metades funcionam: a lista de debloat e o launcher Clean Your TV como Início, com a
tela inicial do Google TV mantida por trás dele para os botões de apps do controle. Testado em 31 de outubro de 2026.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 21 pacotes que a lista desativa (a Netflix, desligada neste aparelho, está comentada), agrupados e comentados, com o que manter e por quê |
| `config.json` | Ordem da dock, o bloco Live TV oculto e o redirecionamento do launcherx; envie com `tools/theme.sh` |

Todos os comandos rodam a partir da raiz do repositório, com o IP da TV em `TV_HOST`.

## Ligar o ADB

Este firmware não tem Depuração sem fio. Settings → Device Preferences → About → pressione OK em **Build**
7 vezes, depois Developer options → **USB debugging**. Só isso já abre a porta 5555 por Wi-Fi; não é preciso
cabo. Aceite o pedido "Allow USB debugging?" na TV na primeira vez que `tools/tv.py` conectar.

## Instalação

1. **Primeiro tire a rede Wi-Fi do assistente de configuração.** A rede salva durante a configuração inicial
   pertence a `com.google.android.tungsten.setupwraith`, e o Android a apaga quando o setupwraith é
   desativado. Na TV: Settings → Network & Internet → sua rede → Forget, depois conecte de novo. Confira
   com `tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"`: o setupwraith não deve mais aparecer.
2. Rode:

```bash
TV_HOST=<tv ip> tools/disable.sh examples/tcl-g06-us-google-tv/debloat.txt
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/tcl-g06-us-google-tv
TV_HOST=<tv ip> tools/tv.py 'pm enable com.google.android.apps.tv.launcherx'
```

Espere cerca de um minuto antes de reiniciar: nesta plataforma, um reinício logo depois de `pm disable-user` pode trazer de volta
o último lote.

## Botões do controle (TCL_RC902N_M1, Bluetooth)

Os botões do YouTube e do Prime Video enviam códigos de tecla da TCL (4065 e 4099) que só o launcherx atende, e
o botão de engrenagem só abria as configurações da TV com o launcherx ativado. Com o launcherx desativado, os três não faziam
nada. Por isso o `build-and-install.sh` desativa o launcherx, e o último comando acima o ativa de novo.
O `config.json` então define `"stock_home_redirect": "com.google.android.apps.tv.launcherx"` e
`"key_filter": false`: o assistente do launcher manda o Início de volta para o novo launcher sempre que a tela
inicial do launcherx aparece, sem filtrar teclas.

Verificado no controle real com essa configuração: Home, Voltar, o D-pad, volume (manter Volume Up pressionado ainda sobe em rampa),
Input, o microfone (busca por voz), YouTube, Prime Video e a engrenagem (configurações da TV). Pressionar Home pode mostrar
o launcherx por um instante antes do novo launcher. O pequeno botão TV (guia) ofereceu um seletor para o que ele
deveria fazer; o proprietário o definiu como Plex ali.

Ainda mortos: o botão de marcador (a lista para assistir do Google TV, atendido só na própria tela inicial do launcherx) e
os botões cujos apps foram desativados neste aparelho: Netflix, TCL Channel e o botão de painel. Mapeá-los com
`app_keys` exige `key_filter` ligado, o que custa a rampa de volume ao manter a tecla pressionada em aparelhos TCL como
[o G09](../../devices/tcl-55p71b-g09-key-repeat.md); o proprietário manteve a rampa.

## Reativar um app

```bash
TV_HOST=<tv ip> tools/tv.py 'pm enable com.netflix.ninja'
```

Para devolver tudo e dar o Início ao launcherx de novo:

```bash
TV_HOST=<tv ip> tools/restore.sh examples/tcl-g06-us-google-tv/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv ip> tools/theme.sh --reset
```

## Quando terminar

Revogue as autorizações de depuração USB, desligue a **USB debugging** em Developer options, reinicie e
confira se o ADB está fechado:

```bash
tools/venv/bin/python tools/adb-closed.py <tv ip>
```
