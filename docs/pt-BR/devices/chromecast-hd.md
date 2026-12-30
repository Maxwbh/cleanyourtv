> Tradução para o português do Brasil de [docs/devices/chromecast-hd.md](../../devices/chromecast-hd.md). Em caso de divergência, prevalece a página em inglês.

# Chromecast HD (Google TV): CleanYourTV como Início

Notas sobre a configuração de um dongle Chromecast HD (Android TV 14 / SDK 34) para usar o
`com.gathin.tvhome` como Início no lugar do launcher (tela inicial) original do Google TV. Este é um
registro de uma única unidade, não uma lista para aplicar às cegas em qualquer Chromecast HD. A lista de pacotes
testada para este modelo (`boreal`, Chromecast with Google TV HD) é
[`examples/google-chromecast-gtv-hd/`](../../../examples/google-chromecast-gtv-hd/debloat.txt), cujo
cabeçalho registra o comportamento do setupwraith em mais detalhes.

## Identifique o aparelho

| Campo | O que conferir |
|---|---|
| Modelo | `Chromecast HD` (Google TV / dongle Chromecast with Google TV) |
| Android | TV 14, SDK 34 |
| Pacote do Início (original) | `com.google.android.apps.tv.launcherx` |
| Pacote de configuração | `com.google.android.tungsten.setupwraith` |

Confirme na unidade antes de desativar qualquer coisa:

```sh
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py \
  'cmd package resolve-activity -c android.intent.category.HOME'
```

## Defina o CleanYourTV como Início

Antes de desativar o `com.google.android.tungsten.setupwraith`, verifique se ele não é o dono da rede Wi-Fi
salva: o Android apaga as redes salvas de um app quando o app é desativado, e este dongle não tem Ethernet, então
isso leva junto o Wi-Fi e o ADB. `$ADB` abaixo é `adb -s <tv ip>:<adb port>`:

```sh
ADB="adb -s <tv ip>:<adb port>"
$ADB shell dumpsys wifi | grep -o 'cname=[^ ]*'
```

Se o resultado for `com.google.android.tungsten.setupwraith`, a rede foi salva durante o assistente da primeira
inicialização: esqueça-a em Configurações > Rede e Internet e conecte-se a ela de novo (aí passa a mostrar
`android.uid.system:1000`). O `tools/disable.sh` pula o setupwraith enquanto ele ainda é dono da rede e avisa;
`FORCE_SETUPWRAITH=1` ignora essa proteção e perde a rede.

Depois aplique a lista testada e execute o script de instalação. O `tools/disable.sh` desativa o setupwraith, que
responde à HOME na frente do launcherx, e o próprio `launcher/build-and-install.sh` desativa o
`com.google.android.apps.tv.launcherx` depois de instalar o launcher, reativando-o se o Início não passar para o
novo:

```sh
TV_HOST=<tv ip> tools/disable.sh examples/google-chromecast-gtv-hd/debloat.txt
TV_HOST=<tv ip> TV_PORT=<adb port> TV_ADB_BINARY=<path to adb> \
  ./launcher/build-and-install.sh
```

Desativar o `com.google.android.tungsten.setupwraith` pode quebrar a transmissão em aparelhos
Chromecast / Google TV (o receptor do Cast depende do setupwraith). Se você precisa da transmissão,
mantenha o setupwraith ativado e use outra forma de manter o CleanYourTV como Início.

Verifique se o botão Início físico resolve para `com.gathin.tvhome/.MainActivity`:

```sh
$ADB shell input keyevent 3
$ADB shell cmd package resolve-activity -c android.intent.category.HOME
```

Se for outro launcher que responde à HOME, o script de instalação para e informa qual é: passe-o como
`STOCK_LAUNCHER=<package>` e o script desativa esse pacote depois da transferência.

## Lista de verificação

```sh
# Home resolves to CleanYourTV
$ADB shell cmd package resolve-activity -c android.intent.category.HOME

# Stock launchers are in the disabled list
$ADB shell pm list packages -d | grep -E "launcherx|setupwraith"
```

## Reversão

Reative os launchers originais se quiser voltar atrás:

```sh
$ADB shell pm enable com.google.android.apps.tv.launcherx
$ADB shell pm enable com.google.android.tvlauncher
$ADB shell pm enable com.google.android.tungsten.setupwraith
```

Sobre a depuração: se você ativou a Depuração sem fio, desative-a e revogue as autorizações quando
terminar, depois reinicie. O launcher continua funcionando depois que a depuração ADB é desativada.
