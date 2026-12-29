> Tradução para o português do Brasil de [examples/sunwind-sun-led32xs305/README.md](../../../../examples/sunwind-sun-led32xs305/README.md). Em caso de divergência, prevalece a página em inglês.

# SunWind SUN-LED32XS305 (Yandex TV / YaOS, Android 11)

TV HD de 32" vendida na Rússia. Placa CVTE `TP.MT9256.PB721` (MediaTek MT9256, o chip do
[sber-salute-tv-pb766](../sber-salute-tv-pb766/README.md)), Android 11 / API 30, build `RP1A.200720.011 dev-keys`,
`armeabi-v7a`, sem criptografia baseada em arquivos (`ro.crypto.type` vazio). YaOS: sem Play Store, só a loja de
apps da Yandex.
O conjunto de apps bate com o do [artel-43d1200b](../artel-43d1200b/README.md), que esta lista segue.

## Obtendo o ADB

As Opções do desenvolvedor aparecem depois de pressionar Build sete vezes, mas o YaOS removeu a seção Debugging,
e abrir `com.android.tv.settings/.system.development.DevelopmentActivity` diretamente (com o Activity Launcher
do F-Droid, instalado a partir de um pendrive) mostra a mesma página cortada. O `UsbDebuggingActivity` de
`com.yandex.io.sdk` é apenas o aviso "Allow USB debugging?", não uma chave.

O ADB é **Debug > ADB ENABLE** no menu de fábrica completo da CVTE (`com.cvte.fac.menu`). No Android 11 esse
pacote não tem activity que se possa abrir, então ele foi aberto com um pequeno APK de atalho da comunidade que
inicia o serviço do menu, como o [artel-cvte-mt5863](../../../../examples/artel-cvte-mt5863/debloat.txt) descreve para outra placa
CVTE. Não mude mais nada nesse menu: ele também contém configurações de retroiluminação, painel e modo de
fábrica. O ADB de rede então respondeu na 5555.

`ro.adb.secure=0` neste firmware: não há aviso "Allow" e qualquer dispositivo na rede ganha um shell, então
feche-o quando terminar:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put global adb_enabled 0'
tools/venv/bin/python -I tools/adb-closed.py <tv ip>
```

## Debloat

```bash
TV_HOST=<tv ip> tools/disable.sh examples/sunwind-sun-led32xs305/debloat.txt
```

Aplicado em dois lotes com uma inicialização a frio (cabo de energia fora) depois de cada um; o `tools/check.py`
não encontrou nada reativado, também quatro dias depois.
Kinopoisk, VK Video, Rutube, Flex (`innova.films.android.tv`), Yandex Music e Yandex Browser continuaram
funcionando.
Kinopoisk, Efir e Yandex Music não têm entrada própria no launcher: abrem pelo bloco Yandex Home, então o
`com.yandex.tv.home` continua ativo e fica no dock.

## Launcher

Compilado com `tools/docker-build.sh` e instalado com `STOCK_LAUNCHER=none`, como a regra da CVTE pede:

```bash
SKIP_BUILD=1 STOCK_LAUNCHER=none TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/sunwind-sun-led32xs305
```

O `set-home-activity` pegou: a tecla Início do controle abre o launcher novo, também depois de uma inicialização a
frio. Logo depois de ligar, a Yandex Home é mostrada uma vez; um toque em Home muda para o launcher. A Yandex
Home não foi desativada, pois nenhuma lista para esta placa testou essa inicialização.

## Peculiaridades

- O cliente YouTube da Yandex (`com.yandex.tv.ytplayer`, um build Cobalt) não carregava na Rússia enquanto
  outros apps alcançavam o YouTube; o [SmartTube](https://github.com/yuliskov/SmartTube)
  (`org.smarttube.stable`) está no dock no lugar dele.
- Com o `com.yandex.tv.daydream` desativado, não há proteção de tela até que outra seja definida:
  `TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'`.
- O receptor Miracast (`com.mediatek.androidbox`, mostrado como "KindLink") está oculto na tela Início, mas mantido.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/sunwind-sun-led32xs305/debloat.txt
```
