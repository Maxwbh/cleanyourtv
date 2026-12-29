> Tradução para o português do Brasil de [docs/devices/cellecor-mt9255t.md](../../devices/cellecor-mt9255t.md). Em caso de divergência, prevalece a página em inglês.

# Smart TV Cellecor (placa MediaTek MT9255T), Índia

Android 9 (SDK 28), firmware `mt5862-userdebug 9 PPR2.180905.006.A1 TVOS-04.16.031.01.12 dev-keys`,
`ro.product.model` `mt9255t_ek_zsn3`, `ro.product.device` `mt5862`, `ro.product.manufacturer` `MediaTek`; nada no
`getprop` diz Cellecor, e o dono não encontrou um número de modelo. Cerca de 925 MB de RAM, 1280x720 a 240 dpi. A
linha de firmware é a mesma do projetor [Wanbo T6R Max](wanbo-t6r-max.md) (`TVOS-04.16.031.01.12`, launcher (tela
inicial) Zeasn Whale), com os próprios aplicativos `com.vstv.*` do fabricante da TV ao redor.

Este é um relato de uma única sessão, não uma lista de vários dias. Oito pacotes foram desativados em quatro lotes,
o launcher assumiu o Início, e tudo isso se manteve depois de duas reinicializações.

## ADB de rede

Porta 5555 (`service.adb.tcp.port` e `persist.adb.tcp.port` ambos `5555`), não 5877 como no Wanbo. Antes de a
Depuração USB estar ligada, a TV respondia ao ping e nada na 5555; depois, ela anunciava `_adb._tcp` por mDNS como
`adb-unidentified` em `Android.local`, que é o jeito mais rápido de encontrá-la. `ro.adb.secure=0`: não há aviso
"Allow USB debugging?". Com a Depuração USB desligada, `tools/adb-closed.py <tv ip>` informou a 5555 fechada.

O aparelho caía do Wi-Fi por alguns segundos a cada poucos minutos durante a sessão (o ping falha, depois volta);
os comandos enviados nessa janela expiram. Tente de novo em vez de interpretar isso como um comando recusado.

## Início

- Launcher original: `com.zeasn.whale.saas` (Zeasn Whale, um carrossel de banners e fileiras patrocinadas baixados
  da Zeasn a cada Início). O único outro pretendente a HOME é `com.vstv.fbhome/.FallbackHome`.
- O `launcher/build-and-install.sh` não conhece este launcher, então instale com `STOCK_LAUNCHER=none`. O Início
  foi resolvido para `com.gathin.tvhome` de imediato, mas, enquanto o Zeasn estava ativado, ele iniciava a própria
  `MainActivity` (a partir do próprio uid) cerca de 30 ms depois de cada toque em Início e cobria o novo launcher.
  Desativar `com.zeasn.whale.saas` com `tools/disable.sh` acabou com isso; o Início se manteve de dentro de outros
  aplicativos e depois das duas reinicializações, e o aparelho liga direto no Início (`am_set_resumed_activity`
  neste build do Android 9), não na TV ao vivo.
- Botões do controle remoto: o dono apertou Início, Input e os botões de aplicativos no controle de verdade depois
  da troca, e todos funcionaram sem nenhum dos assistentes de teclas ativado.
  `com.vstv.global.service/com.vstv.accessibility.RMService` é um serviço de acessibilidade ativado no aparelho de
  fábrica; ele foi deixado como estava.

## Configurações

`android.settings.SETTINGS` é resolvido para o aplicativo do fabricante `com.vstv.septembersettings/.TheActivity`
("System Setting": rede, imagem, som), então a pílula Settings abre esse. As configurações de TV do AOSP,
`com.android.tv.settings/.MainSettings`, estão instaladas e ativadas, mas não têm filtro para a ação padrão, e o
dono queria que elas fossem acessíveis. Adicioná-las a `settings_fallback_components` em
`launcher/app/src/main/res/values/config.xml` (uma chave exclusiva do `config.xml`) dá ao menu de Configurações
mantido pressionado uma linha **Native settings** que as abre; um toque curto continua no aplicativo do fabricante.

```xml
<item>com.android.tv.settings/com.android.tv.settings.MainSettings</item>
```

## Aplicativos sem entrada leanback

O Prime Video pré-instalado (`com.amazon.avod.thirdpartyclient`), o reprodutor USB do fabricante
(`com.vstv_india.mediacenter`) e o build da Netflix neste aparelho (`com.netflix.mediaclient`) declaram apenas
`LAUNCHER`, então não ganham bloco até que `app_library` esteja ligado e eles estejam listados em `library_apps`;
depois disso podem ir para `dock_apps`.

## Nome do Wi-Fi no launcher

Como no Wanbo, a localização está desligada e a pílula de rede diz "Wi-Fi". Aqui,
`settings put secure location_mode 3` sozinho não mudou nada: `location_providers_allowed` continuou vazio.
`settings put secure location_providers_allowed +gps` e depois `+network` ligaram a localização, e a pílula passou
a mostrar o nome da rede (não há provedor de localização instalado, então nada é localizado). Desfaça com `-gps`,
`-network` e `location_mode 0`.

## Testando um OK mantido pressionado

`input keyevent --longpress` envia o pressionar e o soltar no mesmo instante, então o launcher lê isso como um
clique. O usuário do shell está no grupo `input` aqui, e gravar o próprio scancode do receptor IR mantém a tecla
pressionada de verdade. OK é o scancode 28 no layout deste aparelho (`/vendor/usr/keylayout/Vendor_3697_Product_0001.kl`,
`key 28 DPAD_CENTER`), não 352 nem 353 como no `Generic.kl`:

```bash
tools/tv.py 'sendevent /dev/input/event0 1 28 1; sendevent /dev/input/event0 0 0 0; sleep 1.2; sendevent /dev/input/event0 1 28 0; sendevent /dev/input/event0 0 0 0'
```

## Pacotes desativados (uma sessão, duas reinicializações)

```text
# Batch 1
com.android.browser                 # stock browser, ran in the background
com.android.soundrecorder
com.vstv.tv.assistant               # "TV Assistant" preload; nothing else uses it
# Batch 2 (owner does not use them)
com.vstv.mcast                      # Miracast / screen mirroring
com.vs.phoneremote.google           # phone-as-remote service; PERSISTENT (see below)
# Batch 3, after the new launcher was confirmed as Home
com.zeasn.whale.saas                # stock launcher
# Batch 4
in.startv.hotstar.dplus.tv          # 2023 Disney+ Hotstar preload (Google Mobile Ads, Firebase); the current JioHotstar is a separate package
zeasn.open.technical.tv.store       # Zeasn app store: starts at boot, network receiver, updated itself silently
```

`com.vs.phoneremote.google` tem o sinalizador `PERSISTENT`: o `pm disable-user` o registra como `disabled-user`,
mas o processo dele estava rodando de novo depois da reinicialização. `com.google.android.tv.remote.service` vem
desativado de fábrica.

## Mantidos de propósito

- Essenciais, conferidos com `dumpsys package`: `com.vstv.septembersettings` (o aplicativo de configurações, Wi-Fi
  incluído), `com.vstv.global.service` (teclas do controle, atalhos, o serviço de acessibilidade acima),
  `com.vstv.input` (o menu Input, `TV_INPUT_BUTTON`), `com.vstv.fbhome` (FallbackHome), `com.mediatek.autopair`
  (pareamento do controle Bluetooth, persistente), `com.actions.hidaudio` (o microfone do controle),
  `com.mediatek.tvinput`, `com.mediatek.tvinputservice.arbitratorservice`, `com.mediatek.wwtv.tvcenter`.
- Atualizações de firmware e de aplicativos: `com.vstv.ota` (firmware) e `com.vstv.upgradecenter`, que inicia no
  boot e envia atualizações aos aplicativos do fabricante com uid de sistema (`com.vstv.septembersettings`,
  `com.vstv.global.service` e `com.vstv_india.mediacenter` são todos `UPDATED_SYSTEM_APP`).
- Busca por voz: `com.google.android.katniss`, `com.vs.phone.remote.search.assistants`.
- Fábrica: `com.vstv.factory` e `com.vstv.factory.test` (menu de fábrica, teste de fábrica com uma entrada de TV
  própria). Nunca foram abertos, não foram desativados.

Nenhum pacote dedicado de telemetria do fabricante (um enviador de estatísticas ou de logs) foi encontrado; essa
verificação lê os componentes declarados, não o código.

## Entradas

A pílula Inputs lista HDMI 1, HDMI 2 e duas linhas chamadas AV: a placa registra duas entradas de vídeo composto
(`TvInputHardwareInfo` tipo 3), então ambas são do próprio aparelho, não uma duplicata do launcher.
