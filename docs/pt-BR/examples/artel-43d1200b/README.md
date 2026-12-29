> Tradução para o português do Brasil de [examples/artel-43d1200b/README.md](../../../../examples/artel-43d1200b/README.md). Em caso de divergência, prevalece a página em inglês.

# Artel 43D1200B (Yandex TV / YaOS, Android 9)

Placa CVTE, MediaTek `m5621`, Android 9 / API 28, build `PPR2.180905.006.A1`, incremental `2951076306`
(2025-03-21), cerca de 0,9 GB de RAM (`low_ram`), armeabi-v7a, Uzbequistão. O primeiro aparelho com Yandex TV com uma
lista de vários dias aqui; [`docs/devices/hi-vhix-43f169msy.md`](../../devices/hi-vhix-43f169msy.md) é
a mesma plataforma, apenas com notas. Controle IR, Ethernet; sem Play Store: o YouTube (`com.yandex.tv.ytplayer`)
e o Kinopoisk chegam e são atualizados pelo `com.yandex.launcher.updaterapp`.

Testado em um aparelho por uma semana, usado apenas para YouTube e Kinopoisk. Nenhuma fonte HDMI ou de antena foi
conectada, então as fileiras de Entradas não foram testadas com sinal.

## Conectar

O ADB pela rede na porta 5555 estava aberto de fábrica (`persist.adb.tcp.port=5555`, `ro.adb.secure=1`:
a TV pede para autorizar o computador uma vez). Depois que `adb_enabled` foi apagado pelo shell, a Depuração USB em
Settings (Configurações) > Developer options (Opções do desenvolvedor; toque em Build sete vezes para mostrá-las) não abriu a 5555 de novo, mesmo após uma
reinicialização; a porta voltou quando a chave de depuração de rede no mesmo menu foi ligada. Como em
[TROUBLESHOOTING](../../TROUBLESHOOTING.md) (#2632), confie no `tools/adb-closed.py <tv ip>`, não no menu.

A TV obtém o endereço por DHCP, e ele mudou durante a semana: confira em Configurações > Rede.

## Debloat

```bash
TV_HOST=<tv ip> tools/disable.sh examples/artel-43d1200b/debloat.txt
```

Cinco apps da Yandex que uma casa pode usar (Alice, Browser, Music, o reprodutor de vídeo, os canais Efir) e
o reprodutor USB e o receptor Miracast estão comentados: estavam desligados no aparelho testado por escolha
do dono. Os serviços de sistema da Yandex ficam: a conta Yandex usada no login do Kinopoisk fica ali.

Nada voltou após reinicializações, depois que os apps de sistema da Yandex se atualizaram sozinhos (3.245 para 3.367), nem uma
semana depois (`tools/check.py`).

## Launcher

Como diz a regra da CVTE: o launcher (tela inicial) foi definido como Início com `cmd package set-home-activity`, a TV reiniciou, a tela inicial
e o ADB voltaram, e só então o `com.yandex.tv.home` foi desativado (a última linha da lista). Os botões Início, Input e Settings
do controle real abrem as telas do launcher sem nenhum serviço de teclas ligado.
[`config.json`](../../../../examples/artel-43d1200b/config.json) coloca o YouTube e o Kinopoisk no dock, oculta o bloco da tela inicial original e define
`input_uri_scheme` como `live-tv`, que o reprodutor de fontes do YaOS atende.

Um minuto após o boot, havia cerca de 335 MB disponíveis antes de a tela inicial original ser desativada e cerca de 380 MB depois
(`dumpsys meminfo`, não é um benchmark).

## Peculiaridades

- Proteção de tela: `screensaver_components` aponta para a proteção de tela de vídeo da Yandex, então, depois da lista, não há nenhuma
  até que outra seja definida, por exemplo o relógio do launcher:
  `settings put secure screensaver_components com.gathin.tvhome/.ClockDream`.
- Energia: um toque curto na tecla de energia é o modo de espera suspend-to-RAM da MStar, não desligamento; um toque longo abre um
  menu com desligamento de verdade. `tools/tv.py --reboot` deixa o aparelho em espera: pressione ligar no controle.
- O fuso horário veio como `Asia/Oral` (o mesmo UTC+5 do `Asia/Tashkent` do Uzbequistão), com o fuso horário automático ligado.

## Feche o ADB depois

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put global adb_enabled 0'
tools/venv/bin/python -I tools/adb-closed.py <tv ip>
```

A porta continuou fechada após uma reinicialização, e o aparelho parou de anunciar `_adb._tcp` por mDNS.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/artel-43d1200b/debloat.txt com.yandex.tv.home
```
