> Tradução para o português do Brasil de [docs/devices/waipu-tv-box.md](../../devices/waipu-tv-box.md). Em caso de divergência, prevalece a página em inglês.

# waipu.tv Box (SEID00BWP, Android 14): `pm disable*` é recusado, o launcher substitui o app waipu como Home

Uma sessão em 2026-10-29, apenas resultados do mesmo dia. É por isso que isto está registrado aqui e não em
`examples/`: o CONTRIBUTING pede alguns dias de convivência com uma lista. O box é o sucessor com Android 14
do [waipu.tv Stick](waipu-tv-stick.md) e se comporta da mesma forma na maior parte do que vem a seguir.

## Identifique o aparelho

| Campo | Valor |
|---|---|
| Nome comercial | waipu.tv Box (`ro.product.model` `waipu.tv Box`) |
| Fabricante | SEI (`ro.product.manufacturer`), device e placa `SEID00BWP`, hardware `amlogic` |
| Android | 14 (SDK 34), build `UKG3.250115.001.2396` |
| Fingerprint | `waiputv/SEID00BWP/SEID00BWP:14/UKG3.250115.001/2396:user/release-keys` |
| Tela | 1920x1080, densidade 320 |
| ADB | porta 5555 após um aviso de confirmação; `ro.adb.secure=1` |
| Serviços do fabricante | `com.nes.coreservice`, `com.nes.tvglobalkeyhandler`, `com.nes.blerc`, `com.nes.remoteota.waipu`, `com.nes.skywayclient`, `com.nes.leanbacklauncher.partnercustomizer` |

## `pm disable-user` é recusado

`tools/disable.sh` com cinco pacotes inofensivos (`android.autoinstalls.config.sei`,
`com.android.adservices.api`, `com.android.backupconfirm`, `com.android.cameraextensions`,
`com.android.cts.ctsshim`) recebeu `Warning! This command is illegal!` para todos, e
`pm list packages -d` continuou vazio, como no stick e no
[Nokia Streaming Box 8000](../../../examples/nokia-streaming-box-8000/README.md).

`pm uninstall --user 0` também é recusado para os apps pré-instalados:
`Warning! com.google.android.play.games is a core application in the system, it can not be uninstalled!`,
e o mesmo para `com.zdf.android.mediathek`.

O que funciona, como no stick: `pm suspend --user 0 <pkg>` (`new suspended state: true`) junto com
`cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore` e `cmd appops write-settings`. Suspensos aqui, por
escolha do dono: `com.google.android.play.games` e `com.zdf.android.mediathek`. Ainda não verificado depois
de um reinício neste box.

Desfazer, por pacote: `pm unsuspend --user 0 <pkg>` e `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND allow`.

## Tela inicial

Como no stick, o app waipu é o launcher (tela inicial) original. Antes da instalação,
`de.exaring.waipu/.MainActivity` e o `com.android.tv.settings/.system.FallbackHome` das Configurações
(prioridade -1000) eram os únicos candidatos a HOME, então não há nada a desativar, e o app waipu precisa
continuar ativado. Instale com:

```sh
STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 TV_HOST=<box ip> launcher/build-and-install.sh
```

O `set-home-activity` funcionou: `cmd package resolve-activity` e `mFocusedApp` apontaram ambos para
`com.gathin.tvhome/.MainActivity`, e o botão Início abre o launcher. O app waipu abre normalmente pela dock
ou pela grade de apps.

O app waipu ainda tem o receiver de boot `de.exaring.waipu/.entrypoint.RichBootReceiver` e
`START_ACTIVITIES_FROM_BACKGROUND` (`granted=true`), que no stick o trazem para cima do launcher depois de
um boot a frio. Este box roda o launcher com `HomeKeyService` e isto no `config.json` do tema:

```json
"live_tv_package": "de.exaring.waipu",
"power_on_home": true
```

para que uma janela do waipu que se abra sozinha depois do boot ou ao ligar a tela volte para a tela inicial
até o primeiro toque de tecla. Diferentemente do `stock_home_redirect`, isso não atrapalha quando você abre o
waipu de propósito. **Ainda não verificado depois de um boot a frio**, e também ainda não verificado se o
launcher sobrevive a um reinício: `com.nes.coreservice` está neste box, e no TiVo Stream 4K ele remove no
boot os apps HOME instalados por sideload (veja as
[notas do TiVo](../../../examples/tivo-stream-4k/README.md)); no stick, não removeu.

## Relógio

O box veio com `time_12_24` definido para 12 horas, embora a interface esteja em alemão, então o launcher
mostrava `6:54 PM`. O relógio do launcher segue a configuração do sistema:

```sh
TV_HOST=<box ip> tools/tv.py 'settings put system time_12_24 24'
```
