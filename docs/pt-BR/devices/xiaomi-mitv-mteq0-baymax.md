> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mteq0-baymax.md](../../devices/xiaomi-mitv-mteq0-baymax.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MTEQ0 (baymax): notas sobre o firmware da China

Testado em uma Xiaomi TV EA Pro 55" (MiTV-MTEQ0, `baymax`, vendida como L55MA-EP), MediaTek/MStar,
painel 3840x2160, Android 10 / API 29, firmware do mercado chinês `23.6.26.4028`
(`QQ2A.200305.004.A1`). Sem serviços do Google. Lista de debloat:
[`examples/xiaomi-mitv-mteq0/debloat.txt`](../../../examples/xiaomi-mitv-mteq0/debloat.txt).
Um dia de uso, duas reinicializações, vários ciclos de espera.

## Home

A mesma lista de permissões de HOME por nome de pacote do MiTV-AETP0
([`xiaomi-mitv-aetp0-dofus.md`](xiaomi-mitv-aetp0-dofus.md)). Com o ID padrão `com.gathin.tvhome`, o
`set-home-activity` imprime `Success`, mas o HOME continua resolvendo para `com.mitv.tvhome`, e desativá-lo
deixa `com.android.tv.settings/.system.FallbackHome` (tela preta).

A identidade opcional funcionou aqui como documentado para o AETP0:

```bash
tools/venv/bin/python -I tools/tv.py 'pm path com.ts.launcher'        # must print nothing
(cd launcher && ./gradlew assembleRelease -PlauncherApplicationId=com.ts.launcher)
tools/venv/bin/python -I tools/b64push.py launcher/app/build/outputs/apk/release/app-release.apk /data/local/tmp/ts.apk
tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/ts.apk'
tools/venv/bin/python -I tools/tv.py 'cmd package set-home-activity --user 0 com.ts.launcher/com.gathin.tvhome.MainActivity'
tools/venv/bin/python -I tools/tv.py 'cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME'
```

O `resolve-activity` respondeu `com.ts.launcher/com.gathin.tvhome.MainActivity`, também com o
`com.mitv.tvhome` desativado, depois de uma reinicialização e depois de um force-stop. O
`com.mitv.cloudcontrol` já estava desativado; a lista de permissões que ele tinha baixado continua no disco. O
overlay opcional do launcher fica em `/sdcard/Android/data/com.ts.launcher/files/config.json`.

Um redirecionamento por acessibilidade a partir do FallbackHome não é uma alternativa duradoura neste
aparelho: veja a seção sobre espera.

Um segundo MiTV-MTEQ0, no HyperOS `22.6.27.2363`, leu a própria lista de permissões no logcat do
`MitvConfigParser` e descobriu qual pacote realmente responde ao botão de configurações:
[`xiaomi-mitv-mteq0/xiaomi-mitv-mteq0.md`](xiaomi-mitv-mteq0/xiaomi-mitv-mteq0.md).

## A espera força a parada de apps de terceiros

Pressionar Power coloca o aparelho em `xiaoai_mode` (tela apagada). Dois segundos depois, o
`MitvPowerManagerService` chama `MitvActivityManagerService.killAllThirdApp`, que força a parada de todo app
não pertencente ao sistema que esteja em execução, a menos que a regra da nuvem (`MitvConfigParser`, flag
`0x8000`) o isente. O Android então remove de vez o serviço de acessibilidade de um app parado à força de
`enabled_accessibility_services`, então um assistente de Home ou de teclas baseado em acessibilidade some
depois da primeira espera. Os listeners de notificação são vinculados de novo depois de um force-stop, os
serviços de acessibilidade não. Um app HOME de verdade é simplesmente iniciado de novo ao despertar.

Os primeiros toques em Power também mostram um guia em chinês sobre o modo de tela apagada. Ele para depois de
`settings.xiaoai.ui.max.count` (5) toques; `settings put global settings.xiaoai.ui.count 5` o pula.

## O ADB fecha a cada inicialização

O `AdbService` inicia com o ADB ligado, depois o `com.xiaomi.mitv.settings` (`SettingsUtil`) grava
`adb_enabled=0` cerca de quatro segundos após a inicialização. Reative em Settings > Account & Security >
ADB debugging. O `persist.adb.tcp.port` continua 5555, então ligá-lo de novo reabre a porta de rede.

## Entradas

A URI de canal passthrough que o launcher envia é aceita, mas não troca a fonte.
O `com.xiaomi.mitv.tvplayer/.ExternalSourceActivity` com a ação `com.xiaomi.mitv.tvplayer.EXTSRC_PLAY`
e um extra inteiro `input` troca, com a mesma numeração do MiTV-MFTR0
([`xiaomi-mitv-mftr0-freeguy.txt`](../../devices/xiaomi-mitv-mftr0-freeguy.txt)):

O overlay pronto para enviar é o [`examples/xiaomi-mitv-mteq0/config.json`](../../../examples/xiaomi-mitv-mteq0/config.json):
envie-o com `TV_HOST=<tv ip> tools/theme.sh examples/xiaomi-mitv-mteq0` depois de instalar o launcher.
Ele mantém inalterados os padrões compartilhados do launcher e aplica essa rota somente quando este perfil de
aparelho é enviado.

| Entrada | TvInputInfo ID | `input` |
|---|---|---|
| HDMI 1 | `com.mediatek.tvinput/.hdmi.HDMIInputService/HW5` | 23 |
| HDMI 2 | `com.mediatek.tvinput/.hdmi.HDMIInputService/HW6` | 24 |
| HDMI 3 | `com.mediatek.tvinput/.hdmi.HDMIInputService/HW7` | 25 |
| AV | `com.mediatek.tvinput/.composite.CompositeInputService/HW2` | 2 |

Um dispositivo HDMI-CEC aparece como uma entrada extra (`.../HDMI200008`) cujo pai é a porta em que ele está.
HDMI 1 e 2 foram verificados pela sessão de entrada de TV (`dumpsys tv_input`); as capturas de tela de HDMI
saem vazias.

## Wi-Fi 5 GHz

O `ClientModeImpl.setDefaultCountryCode` em `wifi-service.jar` pega o código de país do Wi-Fi de
`Settings.Global service_region`, depois de `ro.mitv.region`, e recorre a `CN`. Os dois estão vazios neste
aparelho, então o driver roda com `CN` e nunca vê redes de 5 GHz nos canais 100-144 (um roteador no canal 104
ficou invisível; os roteadores Xiaomi escolhem canais permitidos na China, então funcionam). Correção:

```bash
tools/venv/bin/python -I tools/tv.py 'settings put global service_region VN'   # your country code
# then Wi-Fi off and on (or reboot); dumpsys wifi shows mDriverCountryCode
```

## Instalando apps

- O `com.android.packageinstaller` é o MiTVPackageInstaller da Xiaomi, que não tem activity para
  `android.content.pm.action.CONFIRM_INSTALL`. Uma loja que confirma uma sessão do PackageInstaller (o Aptoide
  usa uma para APKs divididos) fica esperando em 80% para sempre. O shell do adb pode aceitar essa sessão com
  `IPackageInstaller.setPermissionsResult(sessionId, true)`. Lojas que abrem o APK com `ACTION_VIEW` (MStore,
  Aptoide para APKs únicos) funcionam normalmente.
- Lojas de terceiros precisam de "install unknown apps":
  `appops set <pkg> REQUEST_INSTALL_PACKAGES allow`.
- Sem serviços do Google: o app oficial do YouTube TV mostra "device does not meet requirements", e um build
  antigo da busca por voz do Google recebe HTTP 400 do servidor de fala. O SmartTube e o build do Stremio para
  Android TV funcionam.

## Idioma e teclado

`framework-res`, as configurações de TV e as configurações da Xiaomi vêm apenas em inglês e chinês. O shell tem
`CHANGE_CONFIGURATION`, então uma pequena ferramenta com `app_process` que chame
`IActivityManager.updatePersistentConfiguration` pode definir uma lista de localidades (por exemplo,
`vi-VN,en-US`); os apps com essa tradução a seguem, e o sistema recorre ao inglês, não ao chinês. Ela
sobreviveu às reinicializações (guardada em `system_locales`).

O único IME é o Sogou (`com.sohu.inputmethod.sogou.tv`). Instale outro teclado primeiro, selecione-o com
`ime enable` / `ime set` e só então desative o Sogou. O IME selecionado sobreviveu ao force-stop da espera.

## O que o shell não consegue fazer aqui

- `pm disable-user` em um componente: `Shell cannot change component state for ... to 3`.
- `pm hide`: exige `MANAGE_USERS`.
- `pm uninstall -k --user 0` em um app de sistema: `DELETE_FAILED_INTERNAL_ERROR`
  (`Attempt to delete unknown system package`).
- Apps persistentes continuam rodando quando desativados (`com.xiaomi.mitv.upgrade`,
  `com.mediatek.TimeMeasurementAgent`); `am force-stop` também não os para.
- Todo app da Xiaomi roda como `android.uid.system`, então o bloqueio de rede por app não é possível; o DNS
  privado (um resolvedor que bloqueia anúncios) é o único filtro no nível de rede.

## Botões do controle

Manter Home pressionado abre o Xiaomi Smart Home (`mLongPressOnHomeBehavior=3`), manter Menu pressionado abre o
painel inteligente; os dois não fazem nada depois que esses apps são desativados. O toque duplo em Home ainda
abre o painel de recentes de `com.xiaomi.mitv.systemui` (feche os apps por lá). A tecla de microfone não envia
nenhum evento de tecla; o serviço de Bluetooth a entrega apenas para `com.xiaomi.voicecontrol`.
