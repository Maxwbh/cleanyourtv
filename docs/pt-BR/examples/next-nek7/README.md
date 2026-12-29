> Tradução para o português do Brasil de [examples/next-nek7/README.md](../../../../examples/next-nek7/README.md). Em caso de divergência, prevalece a página em inglês.

# Next NEK7

Um box Amlogic fabricado pela MECOOL e vendido na Turquia como Next NEK7: Android TV 9 (SDK 28), build
`PPR1.180610.011` / `V9.20221214.151020`, produto `franklin`, placa `newton`, um build `userdebug` com
`ro.adb.secure=0`. Não tem entrada HDMI, e tem um sintonizador DVB-S/S2 cujo driver este firmware nunca
carrega, então de fábrica ele se comporta como o box de streaming para o qual esta lista foi escrita: veja
"O sintonizador de satélite" abaixo antes de definir `live_tv_package` em
`launcher/app/src/main/res/values/config.xml`.

A tela inicial original é o `com.droidlogic.mboxlauncher` da Droidlogic. O launcher (tela inicial) do Google
(`com.google.android.leanbacklauncher`) parece um segundo caminho de volta, mas neste firmware o APK é um
stub: 604 KB sem nenhuma activity, então nunca consegue aparecer como Home. Veja "A tela inicial quando o
launcher some" abaixo antes de desligar os dois launchers.

## Aplicar

```bash
TV_HOST=<box ip> tools/disable.sh examples/next-nek7/debloat.txt
TV_HOST=<box ip> launcher/build-and-install.sh
```

```bash
TV_HOST=<box ip> launcher/build-and-install.sh
```

`com.droidlogic.mboxlauncher` é um dos launchers originais que o script reconhece pelo nome, então a tela
inicial deste box é desativada sem precisar ser nomeada; `STOCK_LAUNCHER=<package>` ainda substitui o que ele
escolheria.

A tela inicial foi confirmada de duas formas: `dumpsys window | grep mCurrentFocus` apontou o novo launcher e,
depois de um reinício, `pm list packages -d` ainda tinha os mesmos pacotes e a tela inicial continuava sendo a
nova.

## Desfazer

```bash
TV_HOST=<box ip> tools/restore.sh examples/next-nek7/debloat.txt com.droidlogic.mboxlauncher
```

## A tela inicial quando o launcher some

Duas coisas neste firmware tornam uma tela inicial quebrada pior que o normal, e as duas foram medidas em um
segundo NEK7.

Primeiro, a rede de segurança nunca aparece: `com.android.tv.settings/.system.FallbackHome` é a única Home que
resta quando o launcher está desligado, e ela não desenha nada. A tela vira um painel escuro liso, sem texto, e
`uiautomator dump` retorna um `FrameLayout` vazio, sem filhos. Nada na tela pode ser pressionado para
consertar.

Segundo, o `com.google.android.leanbacklauncher` não consegue assumir. Ele foi ativado com
`pm enable --user 0 com.google.android.leanbacklauncher com.google.android.leanbacklauncher.partnercustomizer`,
e nesse estado ativado o `pm list packages -e` mostrava os dois, o `dumpsys package` dizia `enabled=1`, e mesmo
assim nenhum aparecia em
`cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.HOME`; com o launcher
que funciona desativado, a tela inicial caiu no FallbackHome vazio. O APK instalado explica:

```bash
adb pull /system/priv-app/LeanbackLauncher/LeanbackLauncher.apk
$ANDROID_HOME/build-tools/34.0.0/aapt2 dump xmltree --file AndroidManifest.xml LeanbackLauncher.apk | grep -c 'E: activity'
# 0
$ANDROID_HOME/build-tools/34.0.0/aapt dump badging LeanbackLauncher.apk | head -2
# package: name='com.google.android.leanbacklauncher' versionCode='1901105100' versionName='90.11.5-100-4440948' ...
# (no application, no launchable-activity)
```

Ou seja, desligar esse stub não custa nada, e ele não é um caminho de volta. Com os dois pacotes de tela inicial
originais desligados, o ADB é o único caminho de recuperação, e funciona:

```bash
adb shell pm enable --user 0 com.gathin.tvhome
adb shell am start -a android.intent.action.MAIN -c android.intent.category.HOME
```

Não foi preciso reiniciar nem usar `set-home-activity`: o FallbackHome se encerra sozinho segundos depois de uma
Home real ser ativada, e a preferência de tela inicial armazenada sobrevive a um ciclo de desativar/ativar,
então o launcher volta como padrão no próximo toque na tecla Início e depois de um reinício. Uma falha de
processo também se recupera sozinha: `kill -9` no launcher deixou um novo pid com a mesma tela inicial em foco
alguns segundos depois.

Para uma reserva de verdade, uma pequena tela inicial de terceiros basta. Testado neste box:
`tw.hungmi.justalauncher` ([just-a-launcher](https://github.com/hungmi/just-a-launcher), MIT, APK de 34 KB,
minSdk 21, `HOME` e `LEANBACK_LAUNCHER`, sem propagandas, sem telemetria, sem serviços). Instalado ao lado do
launcher e deixado ativado mas não como padrão, não custa nada até ser necessário, e então desenha uma grade de
apps em vez de uma tela em branco:

```bash
adb install just-a-launcher.apk
# leave com.gathin.tvhome as the default Home; the fallback only runs if that one is gone
adb uninstall tw.hungmi.justalauncher   # to remove it again
```

Medidos no mesmo box, os dois como Início e ociosos: just-a-launcher 33.7 MB de PSS e 0% de CPU, o launcher
52.2 MB de PSS e 0% de CPU. Desativar o launcher e pressionar Início trouxe o just-a-launcher, e a grade dele
foi desenhada; ativar o launcher trouxe o launcher de volta sem comandos extras.

## ADB neste box

A depuração de rede é o único transporte, na porta 5555, e ela sobrevive a reinícios. `ro.adb.secure=0`
significa que não há aviso "Allow USB debugging?" (permitir depuração USB?): qualquer dispositivo na mesma rede
obtém um shell neste box enquanto a depuração estiver ligada, então desligue-a quando o trabalho terminar.

## screencap retorna 0 bytes neste firmware

`tools/tv.py --screenshot` grava um PNG vazio neste box, em todas as telas, incluindo Configurações e a nova
tela inicial — não só na TV ao vivo ou no HDMI, como na nota do prompt. Ele falha do mesmo jeito como root, e o
logcat diz por quê:

```bash
tools/tv.py 'logcat -c; screencap -p /data/local/tmp/e.png; logcat -d -t 30'
# W SurfaceFlinger: FB is protected: PERMISSION_DENIED
```

Então nada pode ser verificado por pixels neste aparelho. Isso é por unidade, não por build: um segundo NEK7 no
mesmo firmware retorna PNGs completos (`screencap` grava 268 KB, `tools/tv.py --screenshot` funciona), então
confira a unidade antes de recorrer às verificações por texto. Duas verificações por texto o substituem e
concordam com o que a tela mostra:

```bash
tools/tv.py 'dumpsys window | grep mCurrentFocus'
tools/tv.py 'uiautomator dump /data/local/tmp/ui.xml; cat /data/local/tmp/ui.xml'
```

O dump trouxe a saudação, o relógio, a data, o nome do Wi-Fi e as pílulas, então as próprias views do launcher
são alcançáveis por esse caminho. Os toques nas pílulas são tirados dos `bounds` do dump e enviados com
`input tap <x> <y>`: a pílula Configurações abriu `com.android.tv.settings/.MainSettings`, e `KEYCODE_HOME` voltou
para a nova tela inicial a partir de Configurações e do YouTube.

## O sintonizador de satélite

O box tem um frontend DVB-S/S2 (um demodulador AVL6221C, com `/dev/dvb0.*` ao lado), e a lista acima mantém o
`th.dtv` ativado para ele. O que nunca acontece é o `insmod`: `/vendor/build.prop` define
`ro.platform.vs.dtv=1`, enquanto `/vendor/etc/init/hw/init.amlogic.board.rc` carrega `vs_frontend_fe.ko` apenas
quando essa propriedade é 0, então falta o `/dev/dvb0.frontend0` e o app de TV ao vivo informa ausência de sinal
em todos os transponders.

```bash
tools/tv.py 'getprop ro.platform.vs.dtv'          # 1
tools/tv.py 'ls /dev/dvb0.*'                      # ca0 ca1 demux0-2 dvr0-2 net0-2, and no frontend0
```

Carregar o módulo é um passo com root que grava em uma partição do sistema, o que nada neste repositório faz,
então `live_tv_package` fica vazio aqui e o box passa pelo debloat como o aparelho de streaming que a lista
descreve. Com o módulo carregado, o frontend se registra — `DVB: registering adapter 0 frontend 0 (vs_frontend)`,
`Detect demod type [ DVBS2/S2X AVL6221C ]` — e o `th.dtv` sintoniza, com uma condição do lado do app: a
alimentação do LNB na configuração de antena precisa estar em On. Até estar, o `logcat` repete `lock tp freq`
com `voltage:0` e `Sat Tuner[0] ---> Unlocked`; com ela em On, o mesmo transponder responde
`Sat Tuner[0] ---> Locked` (11747 H 27500, 64% de sinal e 49% de qualidade na primeira unidade). Uma busca
naquele transponder ainda assim armazenou 0 serviços, o que se encaixa com a lista atual do Türksat 4A:
11747 H 27500 não está mais nela, e 12380 V 27500 ou 12423 H 30000 são os transponders de busca de rede a tentar
no lugar.

As duas unidades também saem da rede sozinhas. O driver UWE5621 falha em economia de energia
(`sprdwl_tx_ba_mgmt ... tx_addba failed, reason=1, lut_index=6, tid=0, map=64`) e a conexão morre junto;
`iw dev wlan0 set power_save off` a segura, mas o Android liga a economia de energia de novo, então um NEK7 que
cai do Wi-Fi está se comportando como o driver dele, não como algo que a lista fez.

## O que a lista desliga

21 pacotes: os apps de teste de fábrica e de burn-in, um "TVOptimizer" do fabricante distribuído como
`com.android.core.process` com um receiver `BOOT_COMPLETED`, um SDK de consentimento de propaganda distribuído
como app, um daemon eco-saver, a lista de instalação automática da Play, os enviadores de feedback e de relatórios
de bugs, dois serviços de recomendação, três proteções de tela, `printspooler`, `camera2` e o player de música
original, os dois adaptadores de sincronização do Google, o descontinuado Play Music e o app pré-instalado
"MoviePlayer" / Film Oynatıcı, enquanto o MX Player fica. Os apps de streaming do próprio dono, D-Smart Go, o app
do YouTube e o app de IPTV da própria Next, estão na lista comentados com "this set has them off; uncomment to
disable" (este aparelho os tem desligados; descomente para desativar): eles estavam desligados neste box, mas uma
lista compartilhada deixa em paz os apps do próximo dono. Um receptor que o dono não usa também sai:
AirPin PRO (`com.waxrain.airplaydmr`), que inicia no boot, tem `INSTALL_PACKAGES` e `DELETE_PACKAGES` e escutava
nas portas 49153, 5000, 7000, 7100, 7700 e 8888. O Miracast (`com.droidlogic.miracast`) é deixado ligado, então o
espelhamento de tela a partir de um celular Android continua funcionando, assim como o servidor de ferramentas que
o dono roda (`dev.vodik7.atvtoolsserver`, nas portas 15020 e 19002-19005). Forçar a parada do AirPin deixou a
porta 8888, que pertence ao serviço `supercam` do fabricante e não faz parte desta lista.

Mantidos de propósito: todos os serviços `com.droidlogic.*` (configurações, navegador de arquivos, serviço de
legendas, controle remoto Bluetooth, Miracast), o atualizador de firmware `com.droidlogic.vsota`, a loja do
fabricante e a gaveta de sideload, `th.dtv`, o app de IPTV da própria Next, os apps de IPTV do dono, a Netflix e
o hook dela, o Assistente, a Play Store e o Play Services.

## Apps que a grade não mostra

Nem todo app instalado aparece na tela inicial. A grade é preenchida a partir de `LEANBACK_LAUNCHER`, e neste
firmware alguns apps declaram apenas a categoria `LAUNCHER` de celular, então ficam invisíveis: o Miracast
(`com.droidlogic.miracast`, cuja única entrada é `.WiFiDirectMainActivity`), o `com.ceyhan.sets` do dono e a loja
do fabricante `com.vs.market`. Reconferido em um segundo NEK7: `com.ceyhan.sets` tem um `category.LAUNCHER` e
nenhum `LEANBACK_LAUNCHER`, e a única activity de `com.droidlogic.miracast` traz apenas `category.LAUNCHER`.
Nenhum dos dois está faltando por acaso. Eles podem ser trazidos pela App library do launcher, cujas escolhas
ficam no `library_apps.txt` privado dele, ou de forma duradoura por meio de `library_apps` em
`launcher/app/src/main/res/values/config.xml` (ou no `config.json` de um tema). O Miracast foi deixado ativado de
propósito: é o espelhamento de tela que ainda funciona depois que o AirPin é desligado.

## Dock

A dock na sessão desta pasta tinha quatro posições: SmartTube, o app de IPTV do dono, CloudStream e o app de
satélite (`th.dtv`), que assumiu a quarta posição quando o app do YouTube foi desativado: `fill_dock` coloca ali o
próximo app da grade em vez de deixar um buraco. Mude `dock_apps` e `columns` em
`launcher/app/src/main/res/values/config.xml` antes de rodar `launcher/build-and-install.sh` de novo, ou envie um
tema com `tools/theme.sh`, que não precisa recompilar.
