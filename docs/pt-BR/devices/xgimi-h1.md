> Tradução para o português do Brasil de [docs/devices/xgimi-h1.md](../../devices/xgimi-h1.md). Em caso de divergência, prevalece a página em inglês.

# XGIMI H1 (MStar `guava`, GMUI V1.5.3, Android 5.1.1): `pm disable-user` recusado, `pm hide` funciona

Este é um relato de um proprietário sobre um projetor, **não uma lista de debloat para as ferramentas do
repositório**. O shell adb não consegue desativar pacotes neste firmware (próxima seção), então
deliberadamente não há entrada em `examples/`. O que segue é o que o ADB comum mostra nesta unidade, para que
outro proprietário de um projetor GMUI possa julgar por conta própria. O firmware é de 2017 e não recebe
atualizações.

| Campo | Valor observado |
|---|---|
| Modelo comercial | XGIMI H1 (tela About: Machine model `H1`, System version `GMUI V1.5.3`) |
| Modelo / dispositivo Android | `XGIMI TV` / `guava`, `ro.product.brand=MStar` |
| Fingerprint | `MStar/aosp_guava_en/guava:5.1.1/LMY47V/V1.5.3:userdebug/test-keys` |
| Android / API | 5.1.1 / 22, `armeabi-v7a` |
| RAM / armazenamento | 2 GB (`MemTotal` 1997736 kB) / 10,5 GB `/data` |
| Início original | `com.xgimi.launcher` (`com.xgimi.mslauncher.LauncherActivity`) |
| ADB | ADB pela rede na 5555 de fábrica, `ro.adb.secure=1` (o aviso "Allow USB debugging?" aparece) |

## `pm disable-user` é recusado, `pm hide` funciona

Pelo shell adb, `pm disable-user <pkg>` e `pm disable <component>` falham para todos os pacotes:

```text
Error: java.lang.SecurityException: Permission Denial: attempt to change component state from pid=..., uid=2000, package uid=...
```

`pm hide <pkg>` e `pm unhide <pkg>` funcionam no mesmo shell (verificado com `com.lee.gallery3d`, depois
revertido), como no [Whaley WTV55K1](whaley-wtv55k1.md) e no [Skyworth 55G6](skyworth-9r52-g6.md). Os scripts
`tools/disable.sh` e `tools/restore.sh` do repositório só desativam e ativam, então um arquivo de lista para
este projetor não poderia ser aplicado nem desfeito com eles. Os pacotes abaixo não passaram por `pm hide` um a
um; esta nota os mapeia, não relata um conjunto ocultado.

O `launcher/build-and-install.sh` também não ajuda aqui: o launcher (tela inicial) de referência precisa do
Android 8.0 (minSdk 26). Um launcher de terceiros com minSdk 21, instalado com `adb install`, assumiu o Início
pelo seletor do Android "Select a Home app" ("Always"); o launcher original continuou ativado como reserva.

## O que os pacotes fazem

Todo app da XGIMI e da MStar abaixo roda como `android.uid.system`, então sua lista de permissões é a do uid de
sistema inteiro e não diz nada sobre o pacote em si. O que o pacote declara, sim:

| Pacote | O que declara |
|---|---|
| `com.gimi.adservice` | `GimiAdBootBroadcastReciver`, `com.gimi.access.AppInstallBroadcast` e `com.xgimi.tongji.TongjiReceiver` ("tongji" significa "estatísticas") |
| `com.xgimi.vcontrol` | Controle remoto pelo celular: `NettyService`, `WebService`, `DownloadService`, `AppInstalledBroadcastRecevier` |
| `com.xgimi.filefly` | Envio de arquivos: `UcontrolService` e `ApkInstallerService` |
| `com.xgimi.wirelessscreen` | Receptor Miracast/AirPin com seu próprio `UpgradeService` |
| `com.waxrain.airplaydmr` | Receptor WaxPlay AirPlay/DLNA (em `/data/app`), sete portas TCP |
| `com.android.mcast` | Receptor `MMCastDemo` da MStar |
| `cm.aptoidetv.pt.xgimi_market` | Loja Aptoide TV |
| `cn.wps.moffice_i18n_TV` | WPS Office, traz `com.appsflyer.MultipleInstallBroadcastReceiver` |
| `com.android.chrome` 59, `com.google.android.youtube.tv` 1.3.11 | Pré-instalados de 2017 |
| `com.google.android.gms` 10.2.98, `com.google.android.gsf`, `com.google.android.gsf.login`, `com.android.vending` 6.3.16 | Pilha do Google de 2017; sem apps atuais para a API 22 |
| `com.android.exchange`, `com.android.inputmethod.pinyin`, `com.xgimi.doubanfm`, `com.xgimi.xgimimusicparseservice`, `com.lee.gallery3d`, `com.mstar.android.pppoe` | Sincronização de e-mail, teclado Pinyin, música e galeria da XGIMI, discador PPPoE |
| `com.xgimi.minitvfactory`, `mstar.factorymenu.ui` | Menus de fábrica (nunca abertos); `minitvfactory` tem um receptor de inicialização |
| `com.mstar.tv.service`, `com.mstar.tv.tvplayer.ui`, `com.mstar.android.providers.tv`, `com.mstar.miscsetting`, `com.mstar.tvsetting` | Middleware de TV, entrada, teclas de atalho: manter |
| `com.xgimi.launcher`, `com.xgimi.appmanager`, `com.xgimi.bootwizard`, `com.xgimi.inputmethod`, `com.xgimi.filemanager`, `com.xgimi.gimiplayer` | Início original, lista de apps, assistente de primeira execução, teclado, navegador de arquivos USB e player |

Um app com uid de sistema mantinha uma conexão HTTP sem criptografia com `47.103.94.254:80` (Alibaba Cloud),
lida em `/proc/net/tcp`. Não se chegou a identificar qual dos pacotes com uid de sistema a fez.

## Portas de rede abertas

| Porta | Dono (uid de `/proc/net`, processo pelo `ps` e pelos arquivos `.rc` do init) |
|---|---|
| TCP 139, 445 | root (`smbd`) |
| TCP 554 | root (`livecap`, um serviço do init) |
| TCP 15735, 15737; UDP 16735, 16737 | root (`ucontrolMDNS`, um serviço do init) |
| TCP 16740, 16741 | uid de sistema (apps de controle pelo celular e de envio de arquivos da XGIMI) |
| TCP 5000, 7000, 7100, 7700, 49153, 55560, 55570 | `com.waxrain.airplaydmr` |

### O Samba roda como root a cada inicialização

Um serviço do init inicia `smbd` e `nmbd` como root a cada inicialização, com acesso de convidado aos
compartilhamentos. Desativar ou ocultar o FileManager não o interrompe, porque quem o inicia é o init, não o
app, e sem root não dá para desligá-lo a partir do projetor: mantenha este projetor em uma rede própria, e fora
da internet se ele só precisar da rede local.
