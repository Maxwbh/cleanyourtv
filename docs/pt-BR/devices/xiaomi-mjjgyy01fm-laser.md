> Tradução para o português do Brasil de [docs/devices/xiaomi-mjjgyy01fm-laser.md](../../devices/xiaomi-mjjgyy01fm-laser.md). Em caso de divergência, prevalece a página em inglês.

# TV/projetor laser Xiaomi MJJGYY01FM: notas sobre launcher e firmware no Android 6

[Português (Brasil)](#português-brasil) · [简体中文](#简体中文)

## Português (Brasil)

Testado em uma TV/projetor laser Xiaomi MJJGYY01FM em 2026-10-25. Esta é uma
nota de aparelho, não uma lista de debloat nem uma proposta de reduzir o `minSdk` do launcher (tela inicial).
O Início original, as Configurações, os controles do projetor e a pilha de mídia foram mantidos
ativados de propósito.

### Identidade

| Campo | Valor observado |
|---|---|
| Modelo comercial | `MJGYY01FM` |
| `ro.product.model` | `MiProjA1` |
| `ro.product.device` / `ro.product.name` | `rainman` / `rainman` |
| Plataforma | Amlogic `gxbaby` |
| Android / SDK | 6.0.1 / 23 |
| Build | `7.10.25.761` |
| Fingerprint | `Xiaomi/rainman/rainman:6.0.1/MHC19J/761:user/release-keys` |
| Características | `tv,projector` |
| Tela | 1920x1080, densidade 320 |

### Por que este aparelho não é alvo de debloat

O app de Configurações original é responsável pela correção de trapézio, pelo foco motorizado, pelos
controles de proporção de tela e pelo pop-up de fontes. O sistema original também oferece o player da Xiaomi
e a reprodução via SMB. Desativar `com.xiaomi.mitv.settings`, `com.mitv.tvhome` ou
o player do fabricante é, portanto, uma péssima escolha padrão para esta família.

Um build local do Android 6, fora da árvore, foi usado no teste do launcher. Ele protegia
chamadas de API 24+ como `forceHasOverlappingRendering`, `getLocales`,
`registerDefaultNetworkCallback` e `isUserUnlocked`, e fornecia alternativas
para APIs Java/de recursos mais novas. Esse build não faz parte do launcher upstream;
o projeto continua exigindo Android 8 (API 26), como discutido em #857.

### Teclas Início e de fonte

As teclas Início e de fonte do controle remoto físico não chegaram a um serviço de
acessibilidade de terceiros neste firmware: nenhum keycode 3 ou 178 foi observado enquanto
os botões eram pressionados. Trate as duas teclas como pertencentes ao firmware. A configuração
testada usava entradas explícitas na tela para alternar entre o launcher limpo e o
Início original, em vez de afirmar que essas teclas poderiam ser capturadas.

### Proteção de tela privada

`settings get secure screensaver_enabled` retornou `0`, mas o firmware ainda
iniciava `com.mitv.screensaver/.RenderActivity` depois de vários minutos. Seu
tempo limite privado era `screen_saver_timeout=240000`. Este não é o caminho
padrão de dream do Android.

Nesta unidade, um assistente de acessibilidade local do aparelho reconhecia essa janela,
enviava `com.duokan.intent.action.exit.screensaver` e voltava ao launcher.
Um teste deliberado de `show.screensaver` voltou à interface limpa, e o
processo principal da proteção de tela se encerrou.

Isso suprime a tela visual de anúncios; não remove o Início do fabricante,
os serviços de push nem o `:centralservice` persistente da proteção de tela. Enquanto o anúncio
estava visível, seu processo principal usava cerca de 50 MB de PSS e 5-8% de CPU; o Início
original continuava em torno de 177 MB de PSS. Não descreva isso como debloat.

Reinstalar o APK do launcher pode limpar o vínculo do serviço de acessibilidade dele.
Confira a lista de ativados depois de uma atualização do APK se esse comportamento local do
aparelho for necessário.

### Entradas

`dumpsys tv_input` mostrou oito serviços `com.droidlogic.tvinput` vinculados, mas um
`inputMap` vazio, então o `TvInputManager` não retornou nenhuma linha de passthrough. O caminho do
fabricante neste firmware é:

```text
action: com.xiaomi.mitv.tvplayer.EXTSRC_PLAY
component: com.xiaomi.mitv.tvplayer/.ExternalSourceActivity
integer extra: input
```

O `PortConverter` das Configurações da Xiaomi mapeava os índices de TV 2, 3 e 5 para os números de fonte
23, 24 e 25. Provavelmente são HDMI 1/2/3, mas nenhuma fonte HDMI estava conectada
durante este teste, então a ordem física das portas continua sem verificação. O mecanismo
já mesclado do #722 e a discussão do #1655 são os trabalhos existentes relevantes.

### Limites do ADB e do controle remoto

O ADB pela rede fica desligado depois de uma reinicialização. Enquanto o aparelho estava acordado, o MiLink na
TCP 6091 e o MiTV Assistant na TCP 6095 estavam acessíveis. O Wake-on-LAN não o
despertou da espera profunda; ligar a frio exige IR ou HDMI-CEC.

### Limites

Uma unidade e um build de firmware. A ordem das portas HDMI, uma regressão completa de inicialização a frio
e o vínculo de acessibilidade após uma reinicialização completa ainda precisam de verificações separadas.
Nenhum recurso original do projetor foi removido, e não se afirma haver uma lista de debloat.

## 简体中文

本说明基于 2026-10-25 在一台小米 `MJGYY01FM` 激光电视/投影仪上的实测。
这不是 debloat 列表，也不是要求上游降低 launcher `minSdk` 的提案。原桌面、
原设置、投影控制和媒体栈均有意保持启用。

### 设备身份

| 字段 | 实测值 |
|---|---|
| 零售型号 | `MJGYY01FM` |
| `ro.product.model` | `MiProjA1` |
| `ro.product.device` / `ro.product.name` | `rainman` / `rainman` |
| 平台 | Amlogic（晶晨）`gxbaby` |
| Android / SDK | 6.0.1 / 23 |
| 固件 | `7.10.25.761` |
| 指纹 | `Xiaomi/rainman/rainman:6.0.1/MHC19J/761:user/release-keys` |
| 设备特征 | `tv,projector` |
| 显示 | 1920x1080，密度 320 |

### 为什么这台设备不适合照常 debloat

原设置负责梯形矫正、电动对焦、画面比例和信号源弹窗；原系统还提供小米
播放器和 SMB 播放。因此，对这台设备默认禁用 `com.xiaomi.mitv.settings`、
`com.mitv.tvhome` 或厂商播放器并不合适。

桌面测试使用了一个设备本地的 Android 6 独立构建。该构建为
`forceHasOverlappingRendering`、`getLocales`、
`registerDefaultNetworkCallback`、`isUserUnlocked` 等 API 24+ 调用增加了
版本判断，并为较新的 Java/资源 API 提供了回退。这个构建不属于上游
launcher；项目继续要求 Android 8（API 26），参见 #857 的讨论。

### Home 和信号源键

按真实遥控器时，第三方无障碍服务没有收到 Home 和信号源键：按键触发时没有
观察到 keycode 3 或 178。应把这两个键视为固件托管。测试方案使用屏幕上的
明确入口在新桌面和原桌面之间切换，不声称这些按键已被应用层捕获。

### 私有屏保

`settings get secure screensaver_enabled` 返回 `0`，但固件仍会在数分钟后
启动 `com.mitv.screensaver/.RenderActivity`。它自己的超时是
`screen_saver_timeout=240000`，并不是标准 Android dream 路径。

在本机上，一个设备本地的无障碍辅助服务识别到该窗口后发送
`com.duokan.intent.action.exit.screensaver`，并回到 launcher。主动触发
`show.screensaver` 的测试也回到了干净界面，屏保主进程随后退出。

这只是抑制广告画面，并不会移除厂商桌面、推送服务或屏保常驻的
`:centralservice`。广告显示时，主进程约占 50 MB PSS 和 5%～8% CPU；
原桌面仍约占 177 MB PSS。不要把它描述成 debloat。

重新安装 launcher APK 可能清除其无障碍服务绑定。如果依赖这个设备本地行为，
每次升级 APK 后都要检查启用列表。

### 输入源

`dumpsys tv_input` 显示八个 `com.droidlogic.tvinput` 服务已绑定，但
`inputMap` 为空，因此 `TvInputManager` 没有返回 passthrough 输入。这台固件的
厂商路径是：

```text
action: com.xiaomi.mitv.tvplayer.EXTSRC_PLAY
component: com.xiaomi.mitv.tvplayer/.ExternalSourceActivity
integer extra: input
```

小米设置中的 `PortConverter` 把电视输入索引 2、3、5 映射为源编号 23、24、25。
这些很可能是 HDMI 1/2/3，但测试时没有连接 HDMI 信号源，所以物理端口顺序仍
未验证。相关的现有工作是已合并的 #722 和正在讨论的 #1655。

### ADB 和远程控制限制

网络 ADB 在每次重启后关闭。设备唤醒时，MiLink 的 TCP 6091 和 MiTV Assistant
的 TCP 6095 可访问。Wake-on-LAN 无法从深度待机唤醒本机；冷启动需要红外或
HDMI-CEC。

### 限制

单台设备、单套固件。HDMI 端口顺序、完整冷启动回归以及完整重启后的无障碍
绑定仍需单独检查。没有移除任何原厂投影功能，也不声称存在 debloat 列表。
