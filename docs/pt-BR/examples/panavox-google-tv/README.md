> Tradução para o português do Brasil de [examples/panavox-google-tv/README.md](../../../../examples/panavox-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# Panavox Google TV (Android TV 14)

Vendida apenas no Uruguai. A placa é a mesma da AiPro2K que já está neste repositório; só o firmware difere.

## Aparelho

| | |
|---|---|
| Marca | Panavox (somente Uruguai) |
| Placa | A mesma da AiPro2K, firmware diferente |
| Device | Expressluck, `dongnae` |
| Android | Android TV 14 |
| Firmware | UKN6.260116.001 |
| RAM | 1 GB (MemTotal cerca de 930 MB) |
| Interface | 1280x720 a 213 dpi, 60 FPS |

## Como fica a TV depois da limpeza

Tudo abaixo continua igual após reiniciar.

- **Controle remoto:** todas as teclas funcionam, exceto duas: o microfone (o assistente de voz, `katniss`, está desativado) e a tecla de engrenagem. O launcher (tela inicial) oferece duas outras formas de chegar às Configurações.
- **Entradas:** Início → Entradas lista HDMI 1, HDMI 2, HDMI 3 e composto (RCA). O sintonizador não aparece ali, mas continua funcionando pelo controle.
- **Proteção de tela:** a proteção de tela do Google faz parte da limpeza, então a proteção de tela Clock é definida no lugar (comando abaixo).

## Procedimento de limpeza

Na TV: Settings → Device Preferences → About (Configurações → Preferências do dispositivo → Sobre) → pressione OK em **Build** sete vezes → Developer options (Opções do desenvolvedor) → ative **USB debugging** (Depuração USB).

```
export TV_HOST=<the TV's IP address>
python3 -m venv tools/venv && tools/venv/bin/pip install -r tools/requirements.txt

# check the TV is reachable
tools/venv/bin/python -I tools/tv.py --probe
tools/venv/bin/python -I tools/tv.py 'pm list packages'

# install the launcher first, so the TV always has a Home app
launcher/build-and-install.sh

# apply the cleanup (run it again if the stock launcher entry was skipped)
tools/disable.sh examples/panavox-google-tv/debloat.txt

# optional: the Aurora theme
tools/theme.sh themes/aurora

# the list disables Google's screensaver, so set the Clock screensaver
tools/venv/bin/python -I tools/tv.py "settings put secure screensaver_components com.gathin.tvhome/.ClockDream"
```

Quando terminar, desligue a depuração USB em Developer options.

## Pacotes desativados

A lista está em [debloat.txt](../../../../examples/panavox-google-tv/debloat.txt).

## Restaurar

```
tools/restore.sh examples/panavox-google-tv/debloat.txt com.google.android.apps.tv.launcherx
```
