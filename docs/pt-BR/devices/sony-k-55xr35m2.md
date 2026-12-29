> Tradução para o português do Brasil de [docs/devices/sony-k-55xr35m2.md](../../devices/sony-k-55xr35m2.md). Em caso de divergência, prevalece a página em inglês.

# Sony K-55XR35M2 (BRAVIA 3, `BRAVIA CT1`): uma sessão, não uma lista

Uma sessão em 2026-11-09. Isto não é uma entrada de `examples/` nem uma lista para aplicar.
Os pacotes abaixo foram desativados com `pm disable-user --user 0`, sobreviveram a um reinício
e não houve dias de convivência com eles. As teclas de app, Input e Settings do controle físico
não foram apertadas, e uma transmissão (cast) a partir de um celular não foi testada.

O Android chama este aparelho de `BRAVIA CT1`. O nome comercial no aparelho é K-55XR35M2, vendido como
BRAVIA 3. Ele não é o [BRAVIA 9 II](../../../examples/sony-bravia-9-ii/debloat.txt)
(`BRAVIA_AE3`, `UKN4`) nem o [BRAVIA 8](sony-bravia-4k-ae2-eu-remote-keys.md)
(`BRAVIA_AE2`, `UKN4`). Copiar qualquer uma dessas listas para este chassi apontaria a TV ao vivo para um
pacote que este firmware não usa.

## Identifique o firmware

| Campo | Valor observado |
|---|---|
| Modelo comercial | Sony K-55XR35M2 (BRAVIA 3) |
| Fabricante | `Sony` |
| Modelo Android | `BRAVIA CT1` |
| Device / product | `BRAVIA_CT1` / `BRAVIA_CT1_BR23_M_A` |
| Chassi | `bravia3_gr6tp` (`vendor.mtk.hbbtv.chassisname`) |
| Família HbbTV | `com.sony.LE.G200` |
| SoC | MediaTek MT9690 (`ro.boot.vendor.cf.hardware`, `ro.hardware.vulkan`) |
| ABI da CPU | somente `armeabi-v7a` |
| Android / API | 14 / 34, `ro.product.first_api_level=34` |
| Build | `UKN5.250921.001`, incremental `614020073`, `user/release-keys` |
| Patch de segurança | 2026-04-05 |
| `ro.adb.secure` | `1` |

O número de série, o Android ID, os endereços MAC e o nome da rede foram omitidos.

## Home original

A tela Início original era `com.google.android.apps.tv.launcherx`. O `com.google.android.tungsten.setupwraith`
também reivindicava HOME, com prioridade maior que o `launcherx`, através da `RecoveryActivity` dele.
`cmd package set-home-activity` mostrou `Success` e não mudou nada enquanto o `launcherx` ainda
estava ativado.

A rede salva em uso pertencia a `android.uid.system`, o que foi verificado mais de uma vez, então
desativar o `setupwraith` não a apagou. Isso é o oposto da nota do BRAVIA 9 II,
em que uma rede salva durante o assistente de configuração inicial pertence ao `setupwraith` e o Android
a apaga quando esse pacote é desativado. Leia `cname=` em `dumpsys wifi` no aparelho à sua
frente. A resposta desta unidade não é motivo para pular essa verificação.

Ordem que funcionou: desativar o `setupwraith` enquanto o `launcherx` ainda era dono da tela Início, depois
desativar o `launcherx`, depois `set-home-activity`. O `resolve-activity` para HOME e o app em foco
eram ambos `com.gathin.tvhome/.MainActivity`. Depois de um reinício, a tela foi a
`FallbackHome` do Android por alguns segundos, depois o novo launcher. Ele não abriu a TV ao vivo, então
`boot_to_live_tv` ficou sem definir. Nenhum assistente de teclas foi ligado.

É o `launcher/build-and-install.sh` que deveria fazer essa troca. Neste firmware ele não
faz, até que o `launcherx` não esteja mais ativado.

## TV ao vivo e entradas

A TV ao vivo é `com.mediatek.tv.oneworld.tvcenter`. Não é `com.sony.dtv.tvlin` (BRAVIA 9 II)
nem `com.sony.dtv.tvx` (listas mais antigas da Sony). O HDMI é `com.mediatek.external`. O menu de
entradas é `com.sony.dtv.smartui`. O sintonizador DVB deixado ativado foi
`com.mediatek.dtv.tvinput.dvbtuner`.

Esses pacotes foram identificados e mantidos. Imagem, áudio e um canal sintonizado não foram
verificados nesta sessão.

## O que foi desativado

Vinte e três pacotes, todos com `pm disable-user --user 0`, nenhum desinstalado. Depois do
reinício, o conjunto de desativados era o mesmo de 27 pacotes de antes: estes 23, mais quatro que
já estavam desativados quando a sessão começou
(`com.mediatek.dtv.tvinput.isdbtuner`, `com.mediatek.dtv.tvinput.atsctuner`,
`com.mediatek.opapp`, `com.sony.dtv.b2b.vendorprotocol`). O firmware não religou nenhum
deles. Nada aqui foi reativado e testado de novo, porque ainda não houve convivência
com nada.

Telemetria e promoções:

- `tv.samba.ssm`, `tv.samba.ssm.ui`, `com.sony.dtv.sambacontrol`
- `com.google.android.feedback`, `com.android.tv.feedbackconsent`, `com.android.adservices.api`
- `com.sony.dtv.promos`, `com.sony.dtv.sonyselect`, `com.sony.dtv.sonytab`
- `android.autoinstalls.config.google.gtvpai`

Demonstração de loja e ajuda:

- `com.mediatek.tv.retaildemo`, `com.sony.dtv.demosupport`, `com.sony.dtv.multiscreendemo`
- `com.sony.dtv.smarthelp`, `com.sony.dtv.helpguidecontents`

Home, para que o novo launcher pudesse assumi-la:

- `com.google.android.tungsten.setupwraith`
- `com.google.android.apps.tv.launcherx`

Desligados porque este dono não os usa, não porque o chassi exige:
`com.crunchyroll.crunchyroid`, `com.sonypicturescore`, `com.google.android.play.games`,
`com.sonyliv`, `com.graymatrix.did` (ZEE5), `com.playstation.remoteplay.tv`.

Deixados ativados de propósito: Netflix, Prime Video, YouTube, YouTube Music, JioHotstar,
Spotify, voz, os pacotes do Chromecast e do AirPlay, espelhamento de tela e o atualizador de
firmware da Sony. A reprodução de cada um não foi verificada de novo depois das desativações.

## Depuração

A Depuração sem fio escuta na própria porta TLS (`adb mdns services` lista
`_adb-tls-connect._tcp`). Essa porta muda. `adb tcpip 5555` foi o que abriu a porta
simples para as ferramentas. `adb_enabled` já estava `0` enquanto a porta 5555 ainda respondia,
porque a depuração sem fio estava ligada e `service.adb.tcp.port` era `5555`.

Desligar a depuração sem fio fez tanto aquela porta TLS quanto a 5555 recusarem conexão.
O shell caiu quando elas fecharam, então a autorização salva não foi revogada daqui,
e o aparelho não foi reiniciado depois desse fechamento. Um reinício anterior, com a depuração sem fio
ainda ligada, tinha deixado a 5555 fechada até que `adb tcpip 5555` fosse executado de novo, e a
porta TLS voltou. Esta nota não afirma que qualquer das portas continue fechada após um boot
depois que a depuração for desligada.

## O que esta sessão não verificou

As teclas Netflix, Prime Video, YouTube, Input e Settings do controle, o volume mantido pressionado,
a imagem HDMI, o sintonizador e uma transmissão (cast) a partir de um celular. No BRAVIA 8, essas teclas de
app e a Settings são entregues só ao `launcherx`, então, com esse pacote desativado, elas podem não fazer
nada aqui também. Isso não foi medido neste aparelho. Nenhum assistente de teclas foi ativado,
porque em outros builds da Sony ele custa a repetição do volume mantido pressionado.
