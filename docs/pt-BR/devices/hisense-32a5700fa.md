> Tradução para o português do Brasil de [docs/devices/hisense-32a5700fa.md](../../devices/hisense-32a5700fa.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 32A5700FA: Android TV 11, HiSmart 2K ATV4 (hamamatsucho), firmware europeu

Uma unidade, Itália, testada em uma sessão em 2026-11-04 com três reinicializações. Isto registra
observações, não uma lista de debloat de vários dias.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Hisense 32A5700FA |
| `ro.product.model` / device / product | `HiSmart 2K ATV4` / `hamamatsucho` / `fushan_emeu` |
| Android / SDK | Android TV 11 / 30 |
| Firmware (`ro.build.display.id`) | `RTO6.250225.001` |
| RAM | 924 MB, UI 1280×720 |
| ADB | rede, porta 5555, `ro.adb.secure=1` |
| App de TV ao vivo / launcher original | `com.mediatek.wwtv.tvcenter` / `com.google.android.tvlauncher` |

Este é o build europeu da placa que
[`examples/hisense-hismart-2k-atv4-hamamatsucho/`](../../../examples/hisense-hismart-2k-atv4-hamamatsucho/)
cobre para a Índia (firmware `RTO6.250817.001`). Três das 14 entradas daquela lista não existem aqui: não há o
rastreador ACR `tv.anoki.acr.controller` nem as lojas de parceiros `com.cvte.startpartnertv` ou
`com.cvte.startpartnertvvod`. Os apps de streaming pré-instalados são italianos (RaiPlay, Mediaset Infinity),
além de Netflix, Prime Video e Disney+.

A sessão usou a revisão de código `04aec4b7`. O launcher foi compilado com `tools/docker-build.sh`. A única
mudança local foi o dock no `config.xml`, sem mudanças em Java nem em permissões.

## Pacotes desativados nesta sessão

Todos os 14 foram aplicados com `tools/disable.sh` em quatro lotes, com uma captura de tela depois de cada um.
Desativá-los não gerou nenhum aviso de NOCHK nem de driver de entrada neste firmware.
Todos os 14 continuaram desativados depois de cada uma das três reinicializações, o launcher original
(desativado pelo `launcher/build-and-install.sh`) depois das duas últimas, e o firmware não reativou nenhum
deles na inicialização.
O `com.google.android.marvin.talkback` já estava desativado quando o aparelho chegou.

| Pacote | Grupo |
|---|---|
| `com.google.android.feedback` | telemetria |
| `com.google.android.tvrecommendations` | fileiras de recomendações do launcher original |
| `com.google.android.leanbacklauncher.partnercustomizer` | fileiras promocionais de parceiros |
| `android.autoinstalls.config.hisense.laoshan` | configuração de instalação automática silenciosa de apps de parceiros |
| `fusion.android.tv.demo` | demonstração de loja |
| `com.mstar.android.tv.disclaimercustomization` | tela de aviso legal de loja |
| `com.android.printspooler` | framework de impressão |
| `com.google.android.videos` | escolha do dono: Google Play Movies (também dois TvInputServices para prévias) |
| `com.google.android.youtube.tvmusic` | escolha do dono: YouTube Music |
| `com.google.android.play.games` | escolha do dono: Google Play Games |
| `com.google.android.backdrop` | escolha do dono: proteção de tela Ambient |
| `com.disney.disneyplus` | escolha do dono: Disney+ |
| `com.google.android.katniss` | escolha do dono: Google Assistente (o botão de microfone do controle para de funcionar) |
| `com.google.android.apps.mediashell` | escolha do dono: Chromecast integrado |

Como no build da Índia, com o `partnercustomizer` desligado o launcher original perde os ícones de Entradas e
Wi-Fi.
Mantidos: todos os pacotes `com.mediatek.*`, `com.cvte.autobacklight`, `com.airoha.android.btd`,
`com.google.android.tv.remote.service`, Play Store e Play services, Gboard e os apps de streaming em uso.
Os pacotes de fábrica (`com.at.factory.factorymanager`, `com.cvte.fac.menu`, `com.cvte.tv.at`,
`com.cvte.tv.hisensefac`, `com.cvte.tv.fac.rus_apk`, `com.hisensefac.daemon`, `mediatek.factorymenu.ui`,
`com.mediatek.testpq`) nunca foram abertos. O `com.at.factory.factorymanager` vem para a frente por cerca de um
segundo a cada inicialização por conta própria; isso é o firmware.

Depois da sessão, `pm query-services -a android.media.tv.TvInputService` ainda listava as seis entradas
`com.mediatek.tvinput` (Tuner, HDMI, VGA, Composite, Component, SCART) e `com.mediatek.tv.service`.

## Passagem da Home

Antes da passagem, o HOME era reivindicado apenas por `com.google.android.tvlauncher/.MainActivity` e pelo
`FallbackHome` das Configurações. O `setupwraith` não reivindicava o HOME, e o Wi-Fi salvo pertencia a
`android.uid.system:1000`. A rede funcionava por Wi-Fi, sem nenhum dispositivo USB conectado.

O `launcher/build-and-install.sh` (`SKIP_BUILD=1`, sem serviços de teclas) teve sucesso em uma execução.
O `set-home-activity` fez efeito, e o `mFocusedApp` apontava para `com.gathin.tvhome/.MainActivity`. Depois de
uma reinicialização a frio, a sequência de inicialização foi `FallbackHome`, depois o launcher novo, depois um
instante do gerenciador de fábrica e então o launcher de novo.

Nem `InputKeyService` nem `HomeKeyService` foi ativado. O dono confirmou no controle físico que Home, os botões
Netflix, YouTube e Prime Video, Input, Settings e manter Volume Up pressionado funcionavam. O menu Entradas
listava HDMI 1, HDMI 2, Composite e Live TV.

## TV ao vivo ao ligar e ao despertar

O dono queria TV ao vivo toda vez que ligasse, inclusive ao despertar da espera, com a tela Início ainda abrindo o
launcher. Isso não exigiu recompilar, apenas um `config.json` de tema com `"open_on_start_choice": true` e
`"open_on_start_on_wake": true`. Ele foi enviado com `tools/theme.sh`, e então foi escolhido
Launcher settings → Open on start → Live TV.

As verificações:

- Depois de uma reinicialização, o `wm_set_resumed_activity` mostrou
  `com.mediatek.wwtv.tvcenter/.nav.TurnkeyUiMainActivity` cerca de três segundos depois do launcher.
- `input keyevent SLEEP` a partir da tela Início e depois `WAKEUP` trouxeram a TV ao vivo para a frente, e a tela Início
  então voltou ao launcher.
- O dono confirmou o mesmo com o botão Power do controle.

`TV_HOST=<tv ip> tools/theme.sh --reset`, ou Open on start → Off, desfaz.

## Observações e limitações

- Com TV ao vivo ou HDMI na frente, o `screencap` volta vazio, como em outros aparelhos MediaTek.
  Pelo ADB de rede, algumas chamadas de `tools/tv.py` travaram enquanto a carga média marcava cerca de 100.
  Eram threads do kernel em estado D, e o `top` mostrava a CPU quase toda ociosa.
- O DNS privado (`dns.adguard-dns.com`) foi validado neste firmware.
- Só uma sessão: não houve uso de vários dias, busca de antena, teste de imagem HDMI ou de CEC, e uma execução
  completa do `tools/restore.sh` não foi testada.
- No final, o ADB de rede foi desligado. A Depuração sem fio já estava desligada, sem serviço
  `_adb-tls-connect`. O dono revogou as autorizações e, depois de uma reinicialização, o `tools/adb-closed.py`
  informou a porta 5555 fechada.
