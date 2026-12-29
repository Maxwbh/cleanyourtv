> Tradução para o português do Brasil de [docs/devices/wanbo-t2-android9.md](../../devices/wanbo-t2-android9.md). Em caso de divergência, prevalece a página em inglês.

# Wanbo T2 (Android 9, MediaTek `mt5862`): notas de uma única sessão

Observado em um projetor em uma tarde, com dois reinícios, não em vários dias de uso comum. Isto é um relato de
dispositivo, **não uma lista de debloat validada**. É uma placa diferente da do
[T2 Max com Android 6](wanbo-t2-max-android6.md) (MStar `bennet`): este roda Android 9, aceita
`pm disable-user` e roda o launcher sem alterações.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Wanbo T2; a tela About do próprio projetor diz `T2`, o Android informa `SMART Projector` |
| Placa | `ro.product.device` `mt5862_bga_1g`, fabricante `MediaTek`, 4 × Cortex-A53, somente `armeabi-v7a` |
| Android / SDK | `9` / `28` |
| Build | `mt5862_bga_1g-userdebug 9 PPR2.180905.006.A1 TVOS-04.16.031.01.12 dev-keys` |
| `ro.build.fingerprint` | `MStar/eng_wwt/eng_wwt:4.4.4/KTU84P/2.0.13:userdebug/test-keys` (não é a build real) |
| RAM | 843,520 kB de `MemTotal`, cerca de 350 MB disponíveis na tela inicial original |
| Tela | 1920x1080 a 320 dpi |
| Home original | `com.zeasn.whale.open.launcher.technical` ("Whale" da Zeasn); `FallbackHome` é a única outra HOME |
| Live TV / HDMI | `com.mediatek.wwtv.tvcenter`; uma entrada HDMI, `com.mediatek.tvinput/.hdmi.HDMIInputService/HW5` |

## Conexão

As configurações do próprio projetor mostram uma tela "About Projector" sem linha Build number. Destaque
**Version** e mantenha OK pressionado por cerca de dez segundos: as Opções do desenvolvedor deslizam pela
direita. Ative ali a Depuração USB.

O ADB de rede então responde na **5555**. `ro.adb.secure` não está definido nesta build userdebug, então não há
aviso "Allow USB debugging?": qualquer dispositivo na LAN obtém um shell enquanto a chave está ligada.

**Não reinicie com a Depuração USB ligada.** Depois de um reinício com ela ligada, o projetor subiu em espera
(precisou do botão liga/desliga), e a chave do Wi-Fi se desligava de novo toda vez que era ligada. Desligar a
Depuração USB trouxe o Wi-Fi de volta na hora; ligá-la de novo depois manteve o Wi-Fi e o ADB funcionando até
o próximo reinício. Um segundo reinício com a depuração desligada foi normal. A causa provável é um módulo
Wi-Fi no barramento USB interno que perde a porta host enquanto a depuração está ligada no boot (o mesmo padrão
dos dispositivos USB em [PROMPT.md](../PROMPT.md)), mas isso não foi medido.

`screencap` retorna aqui um quadro todo zerado (um PNG branco), em todas as telas. `uiautomator dump` ainda lê
o texto das telas comuns do Android, e `dumpsys activity activities | grep mResumedActivity` diz o que está na
frente.

## Pacotes desativados nesta sessão

Todos com `tools/disable.sh`, em pequenos lotes; a tela Início funcionou depois de cada lote e o conjunto sobreviveu
aos dois reinícios.

| Pacote | Função neste firmware |
|---|---|
| `com.zeasn.asdprovider.zhiyuan6681` | Portal de dispositivo da Zeasn: conteúdo da tela inicial e a verificação de atualização de firmware (`OTA_PULL_CHECK`) |
| `com.zeasn.services.general` | Busca, clima e "weekly" para a Home Zeasn original |
| `com.zeasn.mygoogle` | App de atalho "My Google" instalado pela loja da Zeasn |
| `com.google.android.feedback` | Feedback do Google |
| `com.mstar.android.media.tests` | App de teste de mídia da MStar |
| `com.mediatek.androidbox` | `WFDSinkTest`, um receptor de teste de Miracast |
| `com.memoryclean.chijimlee` | Limpador de memória iniciado no boot |
| `com.chijimlee.cleancacheutil` | Limpador de cache iniciado no boot |

O launcher original foi desativado por `launcher/build-and-install.sh`, não pela lista. Com os dois limpadores
da chijimlee desativados, os receptores AirPlay e EShare embutidos estavam rodando depois de cada reinício;
antes, o serviço AirPlay foi encontrado parado. Isso é uma observação, não uma causa medida.

Mantidos, por causa dos componentes: `com.chijimlee.trapezoid` (keystone e zoom), `com.chijimlee.tyylauncher`
(as teclas globais do controle, não uma tela Início), `com.mediatek.wwtv.tvcenter`, `com.mediatek.tvinput`,
`com.mediatek.loadingequalizer` (um serviço de entrada de TV que segue o volume), `com.mediatek.autopair`,
`com.mediatek.hotkey.dispatcher`, os receptores de transmissão `com.ecloud.*`, `com.jrm.localmm` (player USB) e
a loja da Zeasn `zeasn.open.technical.tv.store.zy.mtkwtv`, que é de onde o Netflix instalado se atualiza.
`fusion.android.tv.demo` (`RetailDisplay`) escuta o botão Input, então foi deixado como está, sem testar. Os
apps de fábrica `com.chijimlee.factorymode` e `mediatek.factorymenu.ui` não foram abertos.

## Launcher

`STOCK_LAUNCHER=com.zeasn.whale.open.launcher.technical launcher/build-and-install.sh` (o launcher compilado no
Docker, `SKIP_BUILD=1`) o instalou, e a tela Início resolveu para ele depois dos dois reinícios. No controle físico,
Home, Voltar, Menu, as teclas de volume e Mute funcionaram sem nenhum assistente de teclas ativado. O layout
de teclas do controle (`Vendor_3697_Product_0001.kl`) mapeia dois botões extras para `MOUSE` (664, o modo
cursor do próprio controle) e `SETTING` (677); o firmware trata os dois. A pílula Inputs abriu a fonte HDMI
com o `live_tv_package` padrão; uma imagem no HDMI não foi verificada.

O Netflix instalado (`com.netflix.mediaclient`) e o player USB só têm uma entrada `LAUNCHER`, então precisam
de `library_apps` (config ou tema) para aparecer como blocos.

## Google Play

O Google Play Services era `23.03.13` (variante `080306`), e o YouTube ainda era o de fábrica `2.11.08`. Entrar
na Play entrava em loop: o login web terminava, depois `AuthPII` registrava
`Long live credential not available` e `GetToken` `BadAuthentication`, e a Play pedia de novo ou mostrava
"No connection".

## AirPlay

O receptor embutido (`com.ecloud.eairplay`, "Eshare-…") se anuncia como `AppleTV3,2`, `srcvers=220.68`. Um
iPad mais antigo espelhou nele. Um iPhone atual conectou e o receptor iniciou o decodificador, mas o celular
não enviou vídeo (cerca de 9 kbit/s em `wlan0`), então a tela ficou vazia. Um app receptor da Google Play
espelhou esse iPhone.

## Encerramento

A Depuração USB foi desligada no final, e `tools/adb-closed.py <tv ip>` informou a 5555 recusada.
