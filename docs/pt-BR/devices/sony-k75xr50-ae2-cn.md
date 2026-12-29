> Tradução para o português do Brasil de [docs/devices/sony-k75xr50-ae2-cn.md](../../devices/sony-k75xr50-ae2-cn.md). Em caso de divergência, prevalece a página em inglês.

# Sony K-75XR50 (BRAVIA 4K AE2, China): nenhum pacote do Google, e o que deixa Display & Sound em branco

O `K-75XR50` é um BRAVIA de 75 polegadas vendido na China. Ele informa `BRAVIA 4K AE2` / `BRAVIA_AE2` e traz a
mesma string de build `UKN4.250422.001` do AE2 norte-americano em
[`examples/sony-bravia-ae2/`](../../../examples/sony-bravia-ae2/debloat.txt), mas não é o mesmo produto:
este firmware não tem nenhum serviço do Google, a tela Início original é o Dangbei, e o app de Configurações roda a
pilha de imagem/som da Sony para a China. Essas diferenças importam mais que o nome do modelo, então ganham uma
nota própria.

Uma sessão, uma unidade, um reinício, 37 pacotes desativados e o launcher de referência instalado. Isso é uma
nota, não uma lista de `examples/` - o [`CONTRIBUTING.md`](../CONTRIBUTING.md) pede alguns dias de
convivência com uma lista antes, e nada aqui passou por teste prolongado de reinício nem foi repetido em um
segundo aparelho.

## Identifique o firmware, não o nome comercial

| Campo | Valor observado |
|---|---|
| Modelo comercial | Sony `K-75XR50`, 75 polegadas |
| Mercado | China (firmware `_CN`, sem pacotes do Google) |
| `ro.product.model` | `BRAVIA 4K AE2` |
| `ro.product.device` | `BRAVIA_AE2` |
| Android / SDK | 14 / 34 |
| `ro.build.display.id` | `BRAVIA_AE2_CN-user 14 UKN4.250422.001 603100 release-keys` |
| SoC | `ro.soc.manufacturer=Mediatek`, `ro.soc.model=MT5838` |
| RAM | 4,6 GB (`MemTotal: 4765492 kB`) |
| Painel / interface | painel 3840x2160, interface Android em 1920x1080, densidade 640 |
| Home original | `com.dangbei.TVHomeLauncher/com.dangbei.leard.leradlauncher.ui.sony.main.MainActivity` |
| `ro.adb.secure` | `1` |
| Pacotes do Google | nenhum: sem `com.google.android.apps.tv.launcherx`, sem `com.google.android.tungsten.setupwraith`, sem `com.android.vending` |

Vale ler a densidade antes de mexer nela: este painel informa 640 em 1080p, e
[`sony-k85xr70-ae2.md`](sony-k85xr70-ae2.md) registra a mesma plataforma voltando de um boot com densidade
dobrada. Não copie uma densidade entre unidades.

## Chegando ao ADB

O pareamento sobrevive a um reinício; a porta não. A porta 5555 fica fechada depois de todo reinício neste
firmware, então a sequência, a cada vez, é: `adb mdns services`, ache o `_adb-tls-connect._tcp` da TV,
`adb connect <ip>:<mdns port>`, depois `adb -s <ip>:<mdns port> tcpip 5555`. A porta mdns muda a cada boot. Com
`ro.adb.secure=1`, a primeira conexão mostra o aviso RSA na TV.

`settings put global adb_wifi_enabled 0` desliga de novo a chave principal da depuração sem fio;
a Depuração USB é uma chave separada e fica ligada até alguém desligá-la.

## Troca da tela Início sem launcherx

Nenhuma das duas proteções do Google TV se aplica aqui: não há `setupwraith` reivindicando HOME, nem
`launcherx` para desativar. A tela Início original é o Dangbei, cujo nome de pacote não está na lista de launchers
originais das ferramentas, então passe-o explicitamente:

```sh
STOCK_LAUNCHER=com.dangbei.TVHomeLauncher launcher/build-and-install.sh
```

O script instala e troca a tela Início com `cmd package set-home-activity com.gathin.tvhome/.MainActivity`.
Mantenha o launcher original ativado até o novo responder a HOME, reinicie uma vez e então confirme com
`dumpsys activity activities | grep mFocusedApp` antes de qualquer outra coisa. Neste aparelho a troca se
manteve ao longo de dois reinícios.

## `com.sony.dtv.sensingfusionservice` não é bloat de câmera

Este é o achado que vale levar para outro AE2. O pacote se encaixa naturalmente num grupo de "voz e câmera" -
ele vem ao lado de `sensingcamera.*` e `distancealert` - e desativá-lo parece inofensivo até alguém abrir as
Configurações.

**Sintoma.** As Configurações listam a entrada ("Display & Sound" neste build), apertar OK não faz nada, e a
tecla Voltar derruba o app de Configurações junto.

**Evidência no log.** Cada toque produz:

```text
W ActivityManager: Unable to start service Intent { act=ISensingDevice
  pkg=com.sony.dtv.configsettings
  cmp=com.sony.dtv.sensingfusionservice/.SensingFusionService } U=0: not found
E AndroidRuntime: Process: com.sony.dtv.configsettings
E AndroidRuntime: java.lang.IllegalStateException: AutoAdjustSettingBinder is not ready yet.
E AndroidRuntime:   at com.sony.dtv.sonysystemservice.audiopictureautoadjust.IAutoAdjustSetting$Stub$Proxy.getValue
```

`com.sony.dtv.configsettings/.DisplaySoundActivity` lê o estado do ajuste automático de imagem/som através de
`IAutoAdjustSetting`, que o `com.sony.dtv.sonysystemservice` implementa sobre o binder `ISensingDevice`
do `sensingfusionservice`. Sem binder, sem estado, e a activity lança uma exceção antes de montar os
fragments dela - e é por isso também que o Voltar falha depois com um `NullPointerException` em
`MenuItemManager.isPowerNoticeDialogVisible` (o fragment manager nunca foi definido). O
`com.sony.dtv.ecodashboard` lê a mesma interface e também trava.

**Reativar exige um reinício.** `pm enable --user 0 com.sony.dtv.sensingfusionservice` sozinho não basta.
Logo depois dele o travamento para e os sete binders `DirectSettings` se conectam (`IAutoAdjustSetting`,
`IPictureSetting`, `IAudioControl`, `ITargetState`, `IContentControlSetting`, `IAcousticOptimization`,
`IPowerModule`), e ainda parece quebrado: a activity abre uma janela transparente e não desenha nada. A
mesma entrada desenhou normalmente - 398 quadros - depois do boot seguinte, com o buffer de crash vazio. Se
você cair nisso, ative o pacote e reinicie antes de procurar uma segunda causa.

## Lendo uma página de configurações da Sony em branco neste aparelho

O `screencap` não é uma testemunha confiável aqui. Enquanto `com.sony.dtv.configsettings` é dono da janela em
foco, o `screencap` devolvia um PNG de 0 byte ou o quadro que estava na tela antes de a página abrir. O que
responde:

```sh
tools/tv.py "dumpsys gfxinfo com.sony.dtv.configsettings | grep 'Total frames rendered'"
tools/tv.py "dumpsys window windows | grep -A6 DisplaySoundActivity"
```

Uma página que funciona conta quadros enquanto você move o D-pad (`Total frames rendered` cresce, 398 depois do
reinício acima); uma quebrada fica em `1`. A própria janela informa `mHasSurface=true` nos dois estados, então
uma surface não é evidência de uma página desenhada.

Duas linhas de log parecem causas e não são, neste build: `Unable to start service ...
com.mediatek.dtv.tvinput.framework.server` (esse pacote nem está instalado, e nenhum pacote `com.mediatek.*`
foi desativado) e `Failed to find provider info for
com.google.android.apps.tv.launcherx.coreservices.UserModeContentProvider` (não há launcherx num firmware da
China). Os oito avisos `notifySystemStatusChanged is called before initialization` por abertura são um
sintoma da inicialização que falhou, não ruído do firmware: eles somem quando a página funciona.

## O que foi mantido, e por quê

- `com.sony.dtv.sonysystemservice`, `com.sony.dtv.configsettings`, `com.sony.dtv.pictureaudio.autoadjustsettings`:
  a pilha de imagem/som de que a entrada de Configurações acima depende. O último é também a única interface
  do lado do cliente para o ajuste automático.
- `com.sony.dtv.tvinput.*`, todos os pacotes `com.mediatek.*`, `com.sony.dtv.tvlin`: HDMI e o seletor de
  entradas. `com.sony.dtv.tvinput.dvbtuner` é recusado de cara pela proteção de hardware de entrada do
  `tools/disable.sh`, então nunca foi desativado.
- `com.sony.dtv.remotecontrol*`, `irblaster*`, `devicecontrolservice`, `inputinjectionproxy`,
  `com.uei.quicksetsdk`, `com.sony.dtv.partnerkeycn`: controle, IR e pareamento Bluetooth. O `partnerkeycn`
  trata as teclas de atalho do controle e não está na lista de manutenção das ferramentas - mantenha-o mesmo
  assim.
- `com.sony.dtv.settingsprovider`, `imeproxy`, `ime.chww`, `seeds.auth`, `notificationcenter`,
  `smartmediaapp`, `photoservice`, `webapi`.
- `com.sony.dtv.update*`, `upgradesetup`, `otaurlprovisioning`: a cadeia de atualização de firmware, mantida por
  escolha do dono.
- Mantidos por escolha do dono, não por dependência: `com.ktcp.video` (Tencent), `com.cibn.tv` (Youku),
  `com.cctv.tv`, `com.hunantv.market`, `com.quark.yun.tv`, `com.ugreen.nasprotv`, `com.sony.dangbeimarket`,
  `org.smarttube.stable`, o gerenciador de token da Netflix e o serviço de áudio Dolby.

## A lista como foi aplicada

Uma sessão, um reinício, uma unidade. Leia-a como um ponto de partida e comente o que você precisar.

```text
# Telemetry and usage reporting
com.sonyericsson.idd.agent
com.sony.dtv.usercontext
com.sony.dtv.lastaccess
com.sony.dtv.crashlogcollector
com.sony.dtv.sonybugreportsys

# Demo mode, the stock screensavers, and Sony extras
com.sony.dtv.demosupport
com.sony.dtv.demosystemsupport
com.sony.dtv.multiscreendemo
com.sony.dtv.braviashow
com.sony.dtv.livingfit                          # the default screensaver; ClockDream replaces it
com.sony.dtv.osat.music.toast
com.sony.dtv.calibrationmonitor
com.sony.dtv.gestureapp

# Voice assistant and camera (the remote's voice key stops working - owner's choice)
com.sony.dtv.searchapp
com.sony.dtv.interactivetvutil
com.sony.dtv.interactivetvutil.output
com.sony.dtv.videochatrecord
com.sony.dtv.sensingcamera.settings
com.sony.dtv.sensingcamera.fwupdate
com.sony.dtv.distancealert
com.sony.dtv.seeds.iot
# com.sony.dtv.sensingfusionservice is NOT in this group, see above

# Casting and DLNA
com.hpplay.happyplay.aw
com.sonyericsson.dlna
com.sony.huey.dlna.module
com.sony.dtv.homenetwork

# Antenna tuner and broadcast services (the owner does not watch antenna TV)
com.sony.dtv.broadcastclock.broadcastrequirementcontrol
com.sony.dtv.broadcastclock.clocksyncservice
com.sony.dtv.broadcastsettings
com.sony.dtv.servicemode.tuner
com.sony.dtv.serviceinformation

# Kids, account and help
com.sony.dtv.kidsprofileadapter
com.sony.dtv.mysony
com.sony.dtv.customersupport
com.sony.dtv.smarthelp
com.sony.dtv.helpguidecontents

# Home, after the replacement was confirmed as HOME
com.dangbei.TVHomeLauncher

# Disabled by hand, outside the batch
com.ktcp.tvvideo                                # a second Tencent build next to com.ktcp.video
```

São 37 entradas: 36 dos lotes e `com.ktcp.tvvideo` à mão. `com.smgtech.vvdplayer`,
`com.gitvdemo.video` e `com.xiaodianshi.tv.yst` foram desativados com os lotes e reativados pelo dono
depois, então não estão na lista acima.

## Aparelhos chineses de varejo mentem sobre a identidade dos apps

O rótulo no bloco da tela inicial não é o pacote. Neste aparelho, `com.gitvdemo.video` aparece como um
assistente de transmissão da CCTV e é o build do iQIYI (银河奇异果), `com.xiaodianshi.tv.yst` é o app de TV do
Bilibili, e `com.smgtech.vvdplayer` é um assistente de transmissão da SMG. Pergunte ao dono o que um bloco abre
antes de desativar o pacote por trás dele.

## Limites

- Uma unidade, uma sessão de cerca de uma hora, um reinício. Sem teste de vários dias, sem um segundo AE2, sem
  ciclo de atualização de firmware.
- A lista de pacotes é a do dono, aplicada pelo `tools/disable.sh` em cinco lotes com uma captura de tela
  entre os lotes; esta nota traz as partes que valem para outro aparelho.
- Nada aqui foi verificado contra um segundo AE2 da China, e nada se afirma sobre o AE2 norte-americano em
  `examples/`: mesma string de build, produto diferente.
- Promova isto a `examples/sony-bravia-ae2-cn/` quando alguém tiver convivido com a lista por alguns dias, visto
  o que uma atualização de firmware restaura, e puder dizer se uma segunda unidade se comporta da mesma forma.
