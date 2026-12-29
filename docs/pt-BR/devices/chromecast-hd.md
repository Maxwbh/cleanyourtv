> Tradução para o português do Brasil de [docs/devices/chromecast-hd.md](../../devices/chromecast-hd.md). Em caso de divergência, prevalece a página em inglês.

# Chromecast HD (Google TV): CleanYourTV como Início

Notas sobre a configuração de um dongle Chromecast HD (Android TV 14 / SDK 34) para usar o
`com.gathin.tvhome` como Início no lugar do launcher (tela inicial) original do Google TV. Este é um
registro de uma única unidade, não uma lista para aplicar às cegas em qualquer Chromecast HD.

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

Compile e instale o launcher e depois desative os launchers originais, para que o botão Início
caia no CleanYourTV:

```sh
TV_HOST=<tv ip> TV_PORT=<adb port> TV_ADB_BINARY=<path to adb> \
  ./launcher/build-and-install.sh
```

```sh
ADB="adb -s <tv ip>:<adb port>"
$ADB shell pm disable-user --user 0 com.google.android.apps.tv.launcherx
$ADB shell pm disable-user --user 0 com.google.android.tvlauncher || true
$ADB shell pm disable-user --user 0 com.google.android.tungsten.setupwraith
$ADB shell cmd role add-role-holder --user 0 android.app.role.HOME com.gathin.tvhome
```

Desativar o `com.google.android.tungsten.setupwraith` pode quebrar a transmissão em aparelhos
Chromecast / Google TV (o receptor do Cast depende do setupwraith). Se você precisa da transmissão,
mantenha o setupwraith ativado e use outra forma de manter o CleanYourTV como Início.

Verifique se o botão Início físico resolve para `com.gathin.tvhome/.MainActivity`:

```sh
$ADB shell input keyevent 3
$ADB shell cmd package resolve-activity -c android.intent.category.HOME
```

Se houver outro launcher de terceiros e você quiser se livrar dele, desative-o para o
usuário 0 depois de conferir qual é o pacote:

```sh
$ADB shell pm list packages | grep -i launcher
$ADB shell pm disable-user --user 0 <other-launcher-package>
```

Depois confira novamente se o botão Início resolve para `com.gathin.tvhome/.MainActivity`.

## Lista de verificação

```sh
# Home resolves to CleanYourTV
$ADB shell cmd package resolve-activity -c android.intent.category.HOME

# Stock launchers disabled
$ADB shell pm list packages | grep -E "gathin|launcherx|setupwraith"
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
