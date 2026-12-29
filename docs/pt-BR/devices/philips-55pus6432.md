> Tradução para o português do Brasil de [docs/devices/philips-55pus6432.md](../../devices/philips-55pus6432.md). Em caso de divergência, prevalece a página em inglês.

# Philips 55PUS6432/12 (QM163E, MediaTek MT5890, Android TV 8.0)

Observado em uma TV, na França, em uma única sessão. Este é um relato de aparelho, **não uma lista de debloat**:
os pacotes abaixo foram desativados na mesma noite, então não houve vários dias de convivência com eles.

Esta é a plataforma Philips de 2016, um ano mais antiga que os aparelhos `TPM171E` em
[`philips-55pus7503`](../../../examples/philips-55pus7503/debloat.txt) e
[`philips-65pus8102`](../../../examples/philips-65pus8102/debloat.txt). Ela foi atualizada para o Android 8.0, então o
launcher de referência (`minSdk 26`) roda nela. Os nomes dos pacotes são compartilhados com essas listas, mas o
app de TV ao vivo não.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Philips `55PUS6432/12` (`persist.sys.set_type`) |
| Product / model | `QM16XE_U` / `QM163E`; `ro.tpvision.product.hwboard` é `2K16EU4_10` |
| SoC / RAM | MediaTek MT5890 (`ro.board.platform` `mt5890`), `armeabi-v7a`; 1,3 GB (`MemTotal: 1375036 kB`), cerca de 50 MB livres com o launcher rodando |
| Android / SDK | `8.0.0` / `26` |
| Firmware | `QM163E.0.26.70.1`, compilado em 2020-05-29, patch de segurança 2019-09-01 |
| Fingerprint | `PHILIPS/QM16XE_U/QM16XE_U:8.0.0/OPR5.170623.014/026701:user/release-keys` |
| Tela | interface 1920x1080 a 320 dpi |
| Armazenamento | `/data` 3,6 GB, 84% usado antes de qualquer mudança; `/system` 96% usado |
| Home original | `com.google.android.tvlauncher` |
| TV ao vivo | `org.droidtv.zapster/.playtv.activity.PlayTvActivity` (não existe `org.droidtv.playtv`) |

## Conectando

A depuração USB sozinha abriu o ADB de rede na 5555, com o aviso habitual "Allow USB debugging?"
(`ro.adb.secure=1`).

## O que foi desativado

As primeiras seções da lista do 55PUS7503, mais os apps de compartilhamento de adesivos e do Twitter da Philips
das opções comentadas dela. Todos os pacotes estavam presentes neste firmware; o ACR da Inscape e a Alexa não
estão instalados aqui.

```
com.google.android.feedback
com.google.android.tvtutorials
com.google.android.tvrecommendations
com.google.android.partnersetup
com.google.android.videos
org.droidtv.demome
org.droidtv.nettvrecommender
org.droidtv.usagelogger
org.droidtv.candeebug
org.droidtv.gel
org.droidtv.tv.frameworklogger
org.droidtv.sticker
org.droidtv.twittershare
com.google.android.tvlauncher
```

`com.google.android.music` e `com.google.android.play.games` já estavam desativados. Mantidos de propósito:
Google Assistant (`com.google.android.katniss`), Chromecast, a loja NetTV e seus web apps,
`org.droidtv.nettvbrowser` (HbbTV), `org.droidtv.eum` (em vez disso, oculto no launcher),
`org.droidtv.smarttvhome` e todos os pacotes de sintonizador, HDMI, configurações e fábrica.

Desativar não libera espaço. Seis desses pacotes tinham atualizações do Play em `/data/app` (`tvlauncher`,
`videos`, `play.games`, `tvrecommendations`, `candeebug`, `gel`); remover essas atualizações levou o espaço
livre em `/data` de 593 MB para 746 MB. Neste firmware isso **reativa** cada pacote na versão de fábrica,
inclusive o launcher original, então cada um precisa ser desativado de novo logo em seguida,
`com.google.android.tvlauncher` primeiro.

## Home

O launcher de referência assumiu a tela Início com `cmd package set-home-activity` depois que
`com.google.android.tvlauncher` foi desativado, e a manteve depois de um reinício. O `HomeKeyService` estava
vinculado depois do reinício. A tecla Início do controle chega como `keyCode=3, scanCode=102` (o firmware a
registra como `TPVKeys`).

Em um `config.json`, `live_tv_package` é `org.droidtv.zapster`.

Apertar Home a partir da TV ao vivo ou do YouTube trouxe o launcher de volta em cerca de 1,3 s. Nos primeiros
dois minutos depois de um boot a frio, a TV fica ocupada iniciando os próprios serviços: o launcher teve um ANR
("no window has focus") uma vez nessa janela, foi reiniciado, e um toque em Home então levou cerca de 6,5 s.
Depois disso ele respondeu normalmente. `loadavg` marca de 70 a 80 nesse ponto e continua assim depois, com as
CPUs quase sempre ociosas, então não é um número útil neste aparelho.

## Controle

Com esses pacotes desativados e o launcher de referência como Início, o dono verificou as teclas Início, TV e
Source do controle: TV abre a TV ao vivo e Source abre o menu de fontes da Philips.

## Não verificado

A tecla do microfone, a reprodução em cada entrada HDMI e o despertar da espera não foram testados nesta sessão.
