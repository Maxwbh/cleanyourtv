> Tradução para o português do Brasil de [docs/devices/kivi-65u710kb.md](../../devices/kivi-65u710kb.md). Em caso de divergência, prevalece a página em inglês.

# KIVI 65U710KB (`bangbae`, MediaTek m7322, Android TV 11): a tecla Netflix derruba o serviço da TV e as configurações de imagem param de ser aplicadas

Relato de dono: uma unidade, sem número de issue. Um aparelho com debloat na pilha MediaTek do fabricante,
launcher instalado e como Início, Netflix desativada por escolha quando isto foi relatado. Pressionar a
tecla Netflix do controle depois disso derrubou o serviço de configurações da TV, e nada avisou: os menus de
imagem e som continuavam salvando seus números enquanto a tela não mudava, até o dono reiniciar
no dia seguinte.

## Identifique o firmware

| Campo | Valor relatado |
|---|---|
| Modelo de varejo | KIVI 65U710KB, vendida como "KIVI 4K Android TV" |
| Produto / dispositivo | `MTCMSD6886EU_KIVI` / `bangbae` |
| SoC | MediaTek `m7322` (`ro.board.platform`, `ro.hardware`) |
| Android / SDK | Android TV 11 / 30 - não é Google TV |
| `ro.build.display.id` | `RTO8.260427.001` |
| Patch de segurança | 2025-11-01 |
| RAM | 1,349 MB |
| Home original | `com.google.android.tvlauncher` (desativada depois que o launcher virou Home) |
| Pilha do fabricante | `com.mediatek.tv.service`, `com.mediatek.tvinput`, apps `com.mstar.*` |

É uma pilha MediaTek com nomes da MStar, e `com.cvte.*` está ausente, então as notas CVTE em `examples/`
(inclusive a regra de que uma placa CVTE mantém o próprio launcher ativado) não se aplicam aqui.

## O sintoma

Os controles deslizantes de contraste, brilho, saturação e luz de fundo salvam: `settings get global picture_contrast`
respondeu 90 depois que o dono moveu o controle, e a imagem não mudou. O dono entendeu que o
debloat tinha quebrado as configurações de imagem, o que está perto: a interface de configurações funcionava, a
metade que aplica o valor não.

## Para onde o valor vai

O app de configurações é honesto sobre isso no próprio log. O `PictureFragment.onPreferenceChange` termina em
`putSettingValueInt`, e nada mais vem depois - nenhuma linha de `TV_MtkTvConfig` ou `setConfigValue`:

```
21:10:46.922 E PictureFragment: onPreferenceChange preference == picture_contrast  73
21:10:46.929 E PictureFragment: isNotFirstChange = 1
```

A outra metade é `com.mediatek.tv.service/com.mediatek.tv.agent.TVMenuSettingsService`
(`TvServices.apk`): o `mSettingObserver` dele observa as mesmas chaves de `Settings.Global` e envia cada
uma para a API da TV. `picture_auto_backlight` e `picture_mode` não dependem dele - o fragmento
chama `TVSettingConfig` para esses dois por conta própria - enquanto as outras quatro chaves não têm outro
escritor. O serviço não estava em execução:

```
* ServiceRecord{ccf3f5d ... TVMenuSettingsService}
    app=null   startRequested=false   crashCount=1
    lastActivity=-21h33m
```

e o `system_server` já tinha desistido de reiniciá-lo:

```
2026-11-15 17:33:29 system_server_wtf
android.util.Log$TerribleFailure: Restarting service that is not needed:
  ServiceRecord{ccf3f5d u0 com.mediatek.tv.service/com.mediatek.tv.agent.TVMenuSettingsService}
    at com.android.server.am.ActiveServices.performServiceRestartLocked
```

## Por que ele morreu

O dropbox tem o crash do mesmo segundo, e o gatilho foi o controle remoto:

```
2026-11-15 17:33:29 system_app_crash
Process: com.mediatek.tv.service (PID 3548, UID 1000)
java.lang.RuntimeException: Unable to start receiver com.mstar.netflixobserver.NetflixKeyReceiver:
  android.content.ActivityNotFoundException: No Activity found to handle
  Intent { act=com.netflix.action.NETFLIX_KEY_START flg=0x10020000 pkg=com.netflix.ninja }
    at com.mstar.netflixobserver.NetflixObserver.resumeNetflix(NetflixObserver.java:285)
    at com.mstar.netflixobserver.NetflixKeyReceiver.onReceive(NetflixKeyReceiver.java:128)
```

O botão Netflix chega como `KEYCODE_MTKIR_NETFLIX` (265) de
`/system/usr/keylayout/ttxkeymap.ini`, a camada do fabricante o transforma em um broadcast
`android.intent.action.GLOBAL_BUTTON`, e o `NetflixKeyReceiver` - um receiver dentro de
`com.mediatek.tv.service`, rodando como uid 1000 - inicia `com.netflix.action.NETFLIX_KEY_START` em
`com.netflix.ninja`. O debloat tinha desativado esse pacote, o `resumeNetflix` chama `startActivity`
sem um `try`/`catch`, e a exceção sai do `onReceive`: o framework conta isso como um receiver que
travou e derruba junto o processo `com.mediatek.tv.service` inteiro. Ele é reiniciado para a TV ao vivo
e o HDMI, mas não o `TVMenuSettingsService` - o `performServiceRestartLocked` trata os serviços
extras como desnecessários.

## Recuperação

Um reinício. O serviço é iniciado no boot (o `createTime` dele era o horário do boot; estava rodando havia três
dias quando morreu) e lê os valores armazenados, então os números que o dono já tinha salvado voltaram
como estavam. Confirme que ele está vivo antes de continuar investigando um problema de imagem:

```sh
tools/tv.py 'dumpsys activity services com.mediatek.tv.service | grep -A 6 TVMenuSettingsService'
```

`app=ProcessRecord{... com.mediatek.tv.service/1000}` é a aparência de um que funciona;
`app=null` é o estado quebrado.

## Desarmar a tecla: o que não funciona

Nada disto funcionou neste build, e cada item é barato de descartar novamente:

- **Desativar o receiver.** `pm disable-user --user 0
  com.mediatek.tv.service/com.mstar.netflixobserver.NetflixKeyReceiver` é recusado:
  ```text
  java.lang.SecurityException: Shell cannot change component state for
    com.mediatek.tv.service/com.mstar.netflixobserver.NetflixKeyReceiver to 3
  ```
  O shell não pode mudar o estado de ativação de um componente de um pacote do sistema, e `adb root`
  responde `adbd cannot run as root in production builds`. Desativar o pacote inteiro não é uma
  opção - ele é o sintonizador, as entradas e a TV ao vivo.
- **Remapear o botão.** O despachante de teclas de atalho do fabricante (`com.mediatek.hotkey.dispatcher`) lê
  `/vendor/etc/hot-key-info.ini`, que mapeia só Amazon, Google Play e a tecla IR assist, então
  não há entrada da Netflix para mudar; `/vendor` é montado como `ro`
  (`/dev/block/dm-2 ... ext4 (ro,...)`), e `/data/system/devices/keylayout`, a substituição gravável,
  não existe neste firmware.
- **Fazer o `resumeNetflix` retornar cedo.** O ramo OAD dele lê `vendor.mtk.3rd.flag` por meio de
  `SaveValue.readWorldStringValue` a partir de
  `content://com.mediatek.tv.internal.data/global_value`, mas a mesma string é referenciada por
  `MtcLiveTVSetupWizard`, `LiveTV`, `TvSettingsPlus` e `MtcFactoryCommandService`: ela significa
  "atualização de firmware em andamento" para a TV inteira, não uma chave por app. Não vale a pena.

## As duas saídas

1. Deixe a tecla armada e não a pressione; se for pressionada, reinicie, o que mantém os valores.
2. `pm enable --user 0 com.netflix.ninja`: `com.netflix.ninja/.MainActivity` declara
   `com.netflix.action.NETFLIX_KEY_START`, então o intent é resolvido e o receiver não pode lançar exceção. A
   tecla então abre a Netflix, e `pm disable-user --user 0 com.netflix.ninja` desfaz. Escolha
   isto só se o dono estiver disposto a ver a Netflix iniciar - um app de streaming desativado não
   desarma o botão dele no controle.

A lista publicada segue este segundo caminho: `com.netflix.ninja` está comentado, então a tecla abre a
Netflix em vez de derrubar o serviço da TV.

## Para a mesma placa

A lista mais próxima é [`examples/kivi-43u740nb/`](../../../examples/kivi-43u740nb/debloat.txt), a
irmã de 43 polegadas com o mesmo fingerprint e build. Ela mantém `fusion.android.tv.demo`, o partner
customizer, `com.mediatek.testpq`, `com.mediatek.mtc.factory`, `mediatek.factorymenu.ui` e
`com.mediatek.wwtv.setupwizard` pela tecla Input, pelo pareamento Bluetooth e pelas configurações de imagem. Os
dois aparelhos vêm com controles diferentes, este um KIVI RC20; neste aparelho esses seis pacotes ficaram
desativados por semanas e o RC20 ainda abria o menu Input, pareava e reconectava o controle Bluetooth após um
ciclo completo de energia, aplicava as configurações de imagem após reiniciar e lia um pen drive, então a lista
daqui desativa todos os 48. O conselho de manter da versão de 43 polegadas é sobre o controle daquele aparelho,
não deste.

As listas que tratam este botão o encontram como `com.mstar.netflixobserver`, e cada uma decide
de um jeito: as listas da Xiaomi Mi TV 4S e da MiTV-MSSP3 desativam o pacote, a da OnePlus TV o mantém
para a tecla ainda funcionar, e as da Hisense e da Panasonic deixam a linha comentada. Neste
build, o nome é apenas um prefixo de classe dentro de `com.mediatek.tv.service`, nenhum pacote o carrega, e
`pm list packages | grep netflixobserver` não responde nada - então "a tecla Netflix é tratada" em uma
lista não é uma promessa de que a tecla está desarmada. Verifique qual dos dois casos um aparelho tem antes de
aplicar uma:

```sh
tools/tv.py 'pm list packages | grep netflixobserver'
tools/tv.py 'dumpsys package com.mediatek.tv.service | grep -i NetflixKeyReceiver'
```

Uma resposta com pacote significa que a lista pode decidir; só a segunda linha significa que a tecla não pode
ser desativada pelo shell, e o dono precisa conviver com isso ou manter o app ativado. O restante da limpeza
nesta unidade - 48 pacotes, launcher como Início, verificada com reinício, e os seis pacotes de mesma placa
confirmados como desnecessários com o controle do próprio aparelho - está publicado como
[`examples/kivi-65u710kb/`](../../../examples/kivi-65u710kb/debloat.txt). A pilha do fabricante dele
(`com.mediatek.tvinput`, `com.mediatek.tv.agent`, MediaTek, `com.google.android.tvlauncher` original)
é mais próxima de [`examples/oneplus-tv-cebu/`](../../../examples/oneplus-tv-cebu/debloat.txt), que foi
testada em outro modelo e só deve ser aplicada aqui nome por nome.
