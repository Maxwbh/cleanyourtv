> Tradução para o português do Brasil de [docs/devices/onvo-4k-atv5.md](../../devices/onvo-4k-atv5.md). Em caso de divergência, prevalece a página em inglês.

# ONVO 4K TV (Expressluck sepolia, Google TV 14): notas do mesmo dia, tela inicial do Google TV mantida e redirecionada

Observado em um televisor em 2026-11-14. Este é um relato de uma única sessão com um reinício, não uma lista de
debloat de vários dias. É a mesma placa Expressluck `sepolia` de
[`examples/tesla-q55e655gus`](../../../examples/tesla-q55e655gus/debloat.txt) (Google TV 14, UKN6) e
[`examples/aipro4k`](../../../examples/aipro4k/debloat.txt) (Android TV 14, UKN7). O build do firmware dele difere
dos dois, e este proprietário manteve a tela inicial original e o assistente de configuração ativados.

| Campo | Valor observado |
|---|---|
| Marca comercial / fabricante | ONVO / Expressluck |
| Modelo / produto / dispositivo no Android | ONVO TV / `ONVO_4K_ATV5` / `sepolia`, MediaTek |
| Sistema | Google TV sobre Android 14, SDK 34 |
| Build do firmware | `UKN6.260116.014`, patch de segurança 2026-01-01 |
| RAM / tela | MemTotal 1840784 kB; painel 3840 × 2160, interface 1920 × 1080 a 320 dpi (override de `wm size`, não alterado) |
| Home original | `com.google.android.apps.tv.launcherx` |
| TV ao vivo | `com.mediatek.tv.oneworld.tvcenter` (definido como `live_tv_package`) |

## Conexão

O ADB de rede é só por Depuração sem fio: a porta 5555 recusa, `ro.adb.secure` é `1`. O aparelho anuncia
`_adb-tls-connect._tcp` via mDNS. Depois de um `adb pair`, as ferramentas chegaram a ele pela conexão pareada com
`TV_ADB_BINARY=adb` ([`tools/native-adb.md`](../tools/native-adb.md)), sem `adb tcpip`. A Depuração
sem fio estava desligada de novo depois do reinício, e a porta dela era nova quando o proprietário a ligou outra vez.

## Wi-Fi salvo e Cast

- `dumpsys wifi` mostra a rede salva com `com.google.android.tungsten.setupwraith` como dono, então o `tools/disable.sh`
  pularia o assistente.
- `dumpsys package com.google.android.tungsten.setupwraith` lista um
  `...setupwraith.libs.castinfo.CastInfoProvider`, como nos builds do Chromecast e do Streamer em
  [Solução de problemas](../TROUBLESHOOTING.md).
- O receptor Cast aqui assina com `jni_client_auth_creds_mediadrm` (logcat `cast_shell`), o caminho com que o TCL Q7C
  transmite depois que o assistente é desligado. Se este aparelho transmite com o setupwraith desativado **não** foi testado.

## Pacotes desativados nesta sessão

Aplicados em um lote com [`tools/disable.sh`](../../../tools/disable.sh), todos para `disabled-user`, relidos depois de um
reinício. Nada foi desinstalado. Este é um registro de uma unidade, não uma lista validada:

```text
tv.anoki.acr.anokiacroptin
com.android.adservices.api
com.android.ondevicepersonalization.services
com.android.federatedcompute.services
com.google.android.feedback
com.android.tv.feedbackconsent
com.google.android.partnersetup
com.mediatek.tv.launcher.partner
com.mediatek.tv.retaildemo
com.google.android.play.games
com.google.android.syncadapters.calendar
```

Mantidos por escolha do proprietário: a busca por voz `com.google.android.katniss`, o Cast `com.google.android.apps.mediashell`
e `com.mediatek.dialservice`, `com.mediatek.miracast`, os serviços de karaokê `com.audiocn.karaoke.global.micmanager`
e `com.loostone.tuning`, o YouTube Music e a proteção de tela `com.google.android.apps.tv.dreamx`. Também mantidos: o
atualizador `com.mediatek.tv.systemupdater`, o middleware e as entradas da TV, o pareamento do controle remoto e do Bluetooth e todos os
pacotes de fábrica ou de teste (nenhum foi aberto).

Já desativados antes da sessão, deixados como estavam: `com.cltv.hybrid`, `com.cltv.mal`,
`com.at.factory.androidtvaidlservice`, `com.expressluck.factorymanager`, `com.ctv.factorytest`,
`com.mediatek.dtv.tvinput.isdbtuner`, `com.mediatek.dtv.tvinput.atsctuner`, `com.mediatek.opapp` e
`com.netflix.ninja` como `disabled-user`. A Netflix estava **ativada** (estado 1) depois do reinício, embora nada na
sessão a tenha ativado.

## Tela inicial: launcherx mantido, redirecionado

Para manter a rede salva e o Cast sem reconectar, o launcherx e o setupwraith ficaram ativados. O launcher assumiu o
Home através do redirecionamento de [`examples/sony-bravia-vu3/README.md`](../../../examples/sony-bravia-vu3/README.md):
`stock_home_redirect` definido como launcherx, `key_filter` false, `restore_key_services` true, mais o `live_tv_package`
acima. Ele foi instalado com
`STOCK_LAUNCHER=none RESTORE_KEY_SERVICES=1 HOME_KEY_SERVICE=1` [`launcher/build-and-install.sh`](../../../launcher/build-and-install.sh).

- `cmd package set-home-activity` imprimiu `Success` e o Início continuou resolvendo para o launcherx, como no Tesla. O
  script parou na verificação de Home, como as notas do VU3 preveem, antes de ativar o assistente. O `HomeKeyService` foi então
  ativado manualmente, e `WRITE_SECURE_SETTINGS` concedida manualmente para o `restore_key_services`.
- Uma reinstalação posterior do mesmo jeito deixou `enabled_accessibility_services` como `null`: o assistente precisou ser listado de novo
  manualmente.
- A partir de um app, o Início caiu em `com.gathin.tvhome/.MainActivity` depois de um breve quadro do launcherx. Após o
  reinício, `wm_set_resumed_activity` passou por `FallbackHome`, launcherx e então o launcher. O menu Inputs listou HDMI 1–3,
  AV e Live TV.
- Com `app_library` ligado, um navegador de celular instalado por sideload (sem activity `LEANBACK_LAUNCHER`) foi adicionado à tela inicial e aberto pelo bloco dele.
- Confirmado pelo proprietário no controle físico e em um celular: Home de dentro de um app abre o launcher, o
  Volume mantido pressionado continua repetindo (`key_filter` false, então sem filtragem de teclas), os botões de apps do controle continuam abrindo seus apps
  (o launcherx os atende), e a transmissão a partir de um celular funciona com o setupwraith ativado.

Existe um segundo usuário do Android (id 10, sem estar em execução) neste aparelho. A sessão alterou apenas o usuário 0.
