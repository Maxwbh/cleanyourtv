> Tradução para o português do Brasil de [examples/hisense-u75-hengshan-android14/README.md](../../../../examples/hisense-u75-hengshan-android14/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 65U75K (hengshan) com Google TV 14

Complemento de [`debloat.txt`](../../../../examples/hisense-u75-hengshan-android14/debloat.txt). Mesma placa MediaTek **hengshan** que
[`../hisense-u75-hengshan/`](../../../../examples/hisense-u75-hengshan/) (Google TV 12 / `STT2.230310.002`); esta pasta
é uma **65U75K** dos EUA com Android 14, build `UKN4.250714.107` (`00.00.00.193`). A string do modelo continua sendo
`SmartTV 4K FFM`. Cerca de 2,4 GB de RAM. A tela é 3840×2160 com um override de 1920×1080 na densidade 320 —
deixe isso como está.

## Rampa de volume + tela inicial personalizada

A mesma troca da nota da 65U7ESG da Colômbia na página do GTV12: vincular o `HomeKeyService` com
`key_filter: true`, deixar o `com.google.android.apps.tv.launcherx` **ativado** e depois definir
`stock_home_redirect` como launcherx mantém a tecla de Volume pressionada em rampa enquanto a tela inicial é redirecionada para o
`com.gathin.tvhome`. Instale com:

```bash
STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/hisense-u75-hengshan-android14
```

O `tools/restore.sh` / `tools/check.py` deve receber o launcherx como segundo argumento quando necessário,
porque esta lista o deixa de fora de propósito.

## Proteção de tela (Photos Ambient)

O `com.google.android.apps.tv.dreamx` (Backdrop) funciona. Este firmware não tem
`com.android.systemui.Somnambulator`, e um app instalado por sideload não pode chamar `IDreamManager.dream()`
(`ACCESS_DREAM_MANAGER`). Iniciar o dream configurado via
`am start -a com.google.android.pano.action.SLEEP` (`DaydreamVoiceAction` do TvSettings) funciona.
O `com.google.android.apps.mediashell` precisa continuar **ativado** para os álbuns do Google Photos Ambient; ele não está
nesta lista. Desativar os extras de transmissão (pacotes Miracast / DLNA / AirPlay) é seguro além disso.

O Ambient não tem chave de tema escuro; a apresentação de slides Dynamic usa fundos de colagem em tons pastel — Basic é em tela cheia.

## setupwraith e Wi‑Fi

Antes de desativar o `com.google.android.tungsten.setupwraith`, esqueça e reconecte o Wi‑Fi nas Configurações para que
o `cname` da rede salva seja `android.uid.system`, e não setupwraith. Caso contrário, o aparelho esquece a
rede e o ADB pela rede morre no meio da sessão. O `tools/disable.sh` verifica isso.

## AirPlay

O `com.mediatek.partner.airplay_sys` é um priv-app `system_ext` persistente: o `pm disable-user` nem
sempre mantém os processos relacionados mortos entre reinicializações sem root. Apenas na base do melhor esforço.

## HDMI‑ARC / soundbar

Com um soundbar na porta HDMI 3 (ARC), quedas intermitentes de áudio e flashes de “erro de reprodução” nos apps
estavam associados a ruído de CEC `HotPlugDetectionAction` e desconexões ocasionais de hotplug nessa
porta — não à qualidade do Wi‑Fi. Reconectar o cabo ARC resolveu nesta unidade. Saída temporária:
`cmd hdmi_control setsam off` direciona `STREAM_MUSIC` para os alto-falantes da TV (`Devices: speaker`);
`cmd hdmi_control setsam on` (ou a renegociação do soundbar) traz o ARC de volta.

## SmartTube (opcional)

Esta unidade instalou por sideload o SmartTube estável (`org.smarttube.stable`) e desativou o
`com.google.android.youtube.tv` original. Essa linha é um comentário no `debloat.txt`, ao lado dos outros
apps de streaming não usados: descomente-a para desligar o YouTube original como esta unidade fez. O `config.json` coloca o SmartTube no dock
e oculta o YouTube original; edite a gosto.

## Aplicar / desfazer

```bash
TV_HOST=<tv ip> tools/disable.sh examples/hisense-u75-hengshan-android14/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/hisense-u75-hengshan-android14/debloat.txt com.google.android.apps.tv.launcherx
```
