> Tradução para o português do Brasil de [examples/tcl-40s5400a/README.md](../../../../examples/tcl-40s5400a/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 40S5400A (C06): a unidade do Brasil na V034 (TV+ OS)

**TV:** TCL "Smart TV", tipo de cliente `TCL-LA-MT9221-01` (TV+ OS), device C06, build AR2101,
software `V8-T221T01-LF1V034.000077`, TV+ OS `V5.2.0 (V8-2203260-MF1V520)`, Android TV 11
(SDK 30), MediaTek MT9221, kernel 4.19.116 armv7l, 1280x720 @ 213dpi, ~940 MB de RAM
(`low_ram=true`). Mesma plataforma da TCL L40S66E (V030) e da primeira unidade brasileira de
`tcl-40s5400a`, em um build mais antigo.

![stock home](../../../../examples/tcl-40s5400a/stock-home.png)
![new home](../../../../examples/tcl-40s5400a/new-home.png)

## O que aconteceu aqui

Uma sessão nesta unidade, não um teste de vários dias. O debloat foi feito em três ondas (bloco TCL, voz,
Google/duplicados), cada uma seguida de um sync, uma espera e um reinício, com uma captura de tela e uma
verificação do Chromecast depois de cada onda e depois do reinício; o launcher foi instalado como Início e o
launcher original desativado depois, como na lista de `tcl-40s5400a`.

## Desativados

14 pacotes em três ondas (bloco TCL, voz, Google/duplicados), todos com
`pm disable-user --user 0`, nunca desinstalados:

- Conta/promoções TCL: `com.tcl.usercenter`, `com.tcl.waterfall.overseas`, `com.tcl.esticker`,
  `com.tcl.useragreement`, `com.tcl.copydatatotv`, `android.autoinstalls.config.tcl.device`
- Voz: `com.tcl.micmanager`, `com.tcl.smartalexa`, `com.google.android.tv.assistant`
- Google/duplicados: `com.google.android.partnersetup`, `com.google.android.onetimeinitializer`,
  `com.google.android.syncadapters.calendar`, `com.tcl.android.webview`,
  `com.google.android.apps.nbu.smartconnect.tv` (uma VPN de economia de dados, não transmissão)

`com.google.android.feedback` já vinha desligado de fábrica e não foi tocado. Também não foram tocados
`com.google.android.katniss`, `com.google.android.tvrecommendations` (Leanback Core Services
neste chipset), TalkBack, TTS, backdrop, Netflix, Prime Video, Stan e os outros pré-instalados.

**De volta após o reinício:** `com.tcl.usercenter` e `com.tcl.smartalexa` são religados por
este firmware a cada boot, como na unidade brasileira em `tcl-40s5400a`. Eles ficam ociosos;
não são desativados de novo após cada boot. Um teste de sideload também reativou `com.tcl.esticker`,
que foi desativado novamente. Contagem final: 28 desativados (15 na linha de base + 14 menos os dois que
voltaram, mais o esticker desativado de novo).

## Mantidos de propósito

`com.tcl.tv` + `com.tcl.tvinput` (TV ao vivo, HDMI, AV, sintonizador — quatro entradas registradas),
`com.tcl.suspension` (Quick Panel de fontes), `com.tcl.t_solo`, `com.tcl.keyhelp`,
`com.tcl.autopair` + `com.tcl.tcl_bt_rcu_service` (controle Bluetooth), `com.tcl.system.server`
e `com.tcl.factory.view` (PERSISTENT), `com.tcl.guard` (PERSISTENT nesta unidade — uma fonte do
fabricante avisa que congelar pacotes PERSISTENT deixa o sistema inconsistente),
`com.tcl.settings`, `com.tcl.providers.config`, `com.tcl.initsetup`, `com.tcl.dashboard`,
`com.tcl.messagebox`, `com.tcl.partnercustomizer` (botão TKey), `com.tcl.rc.ota`,
`com.tcl.ttvs` (atualizador de firmware; o proprietário escolheu mantê-lo pela segurança do Cast),
`mediashell` + Play services (Chromecast), `com.google.android.tv.remote.service` e `setupwraith`
(ele é dono da rede Wi-Fi salva via `cname=`).

## Launcher

Compilado no Docker (`tools/docker-build.sh`), instalado com `launcher/build-and-install.sh`,
que desativou `com.google.android.tvlauncher` depois que a tela Início passou. `com.gathin.tvhome/.MainActivity`
foi confirmada como `ResumedActivity` e como `mFocusedApp`. O `tv.py --push` simples estourou o tempo limite
no APK e em um APK de teste de 4,4 MB, então foi usado `tools/b64push.py` (blocos em base64 + md5).

## Verificação

Capturas de tela depois de cada onda; Chromecast conferido depois de cada onda e depois do reinício (porta
8009 em LISTEN, `mediashell` e `gms` rodando). Sync + 60 s de espera antes do reinício — este
firmware perde o estado desativado se for reiniciado imediatamente depois de um lote. O DNS privado AdGuard
(`dns.adguard-dns.com`, modo `hostname`) resolve normalmente. Uma sessão de algumas horas,
não um teste de vários dias; conferido após reinício uma vez.

Nem `power_on_home` nem `power_on_home_always` conseguiram impedir o firmware de abrir
`com.tcl.tv` alguns segundos depois do boot. O proprietário escolheu aceitar isso e apertar Home.
Não afirme que esses assistentes funcionam neste firmware.

## Reative um app / desfaça

```
TV_HOST=<tv ip> tools/venv/bin/python tools/tv.py pm enable <package>
TV_HOST=<tv ip> tools/restore.sh examples/tcl-40s5400a/debloat.txt
```

A lista está em [`debloat.txt`](../../../../examples/tcl-40s5400a/debloat.txt) como a unidade do Brasil, 2026-11-19 (V034) desta
pasta. Os scripts de conveniência que
foram usados nesta unidade (`install-launcher.sh`, `restore-all.sh`, `batch1-3.txt`) eram locais da
sessão e não fazem parte deste relato.
