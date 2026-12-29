> Tradução para o português do Brasil de [docs/devices/xgimi-xr13a.md](../../devices/xgimi-xr13a.md). Em caso de divergência, prevalece a página em inglês.

# XGIMI XR13A (kasol), Google TV 14

Relato de proprietário lido do projetor pelo app de celular Clean Your TV em 2026-10-24 (app 0.3.4). Uma unidade. O app desativou dois pacotes e deixou a tela inicial do Google TV no lugar. A lista com que se conviveu nesta mesma unidade de 2026-10-26 a 2026-10-30 é [examples/xgimi-horizon-20/debloat.txt](../../../examples/xgimi-horizon-20/debloat.txt).

As outras listas da XGIMI são de projetores diferentes. O [MoGo 3 Pro](../../../examples/xgimi-mogo-3-pro/debloat.txt) também é Google TV 14, mas seu device é `altai` e sua build é `UKNV.260707.001`. O [Horizon S Pro](../../../examples/xgimi-horizon-s-pro/debloat.txt) e o [MoGo 2](../../../examples/xgimi-mogo-2/debloat.txt) são Android 11. Não copie as linhas de pacotes deles para esta unidade.

| Campo | Valor observado |
|---|---|
| Modelo comercial | XGIMI Horizon 20 (número de modelo XR13A) |
| Fabricante / marca | `XGIMI` |
| Device / product | `kasol` / `athenamin` |
| Android / API | Android 14 / 34 |
| Build | `UKN6.260116.134`, incremental `15692712`, `user/release-keys` |
| Fingerprint | `XGIMI/athenamin/kasol:14/UKN6.260116.134/15692712:user/release-keys` |
| Google Play services | presente |
| Home original | `com.google.android.apps.tv.launcherx/.home.HomeActivity` (prioridade 2) |
| Também reivindica a tela Início | `com.google.android.tungsten.setupwraith/.RecoveryActivity` (prioridade 1), `com.android.tv.settings/.system.FallbackHome` (prioridade -1000) |

O app de celular correspondeu ao conjunto da marca XGIMI, não a um perfil exato. A troca da tela Início foi bloqueada porque o assistente de configuração é o dono da rede Wi-Fi salva (`WIZARD_WIFI`). Desativar esse assistente derrubaria a rede, e, sem uma lista testada para este modelo, o app deixa o assistente ligado. A nova tela inicial não foi instalada naquela passagem. Uma sessão posterior na mesma build a instalou; veja [Troca do launcher](#troca-do-launcher-2026-10-26).

## O que mudou

Desativados para o usuário principal, e ainda desativados quando o relatório foi lido:

```text
com.google.android.feedback
com.xgimi.bugreportsender
```

Já desativados de fábrica, deixados como estavam:

```text
com.mediatek.dtv.tvinput.atsctuner
com.mediatek.dtv.tvinput.isdbtuner
com.mediatek.tv.oneworld.tvcenter
```

`com.mediatek.dtv.tvinput.dvbtuner` e `com.mediatek.tis` estavam ativados. Também estavam `com.netflix.ninja` e a Play Store.

## Ainda ativados, e não testados desativados

Estes pacotes da XGIMI estavam ativados. Nos outros projetores XGIMI, os de hardware, controle remoto e imagem continuam ativados, e o `com.xgimi.xrmservice` reativa o launcher original a partir do controle remoto. Nada aqui mostra que o mesmo corte seja seguro no `kasol`. Não inicie o `com.xgimi.factoryservice` nem o `com.xgimi.minitvfactory`: em algumas placas, abrir um pacote de fábrica ativa uma flag que o shell não consegue desfazer.

```text
com.xgimi.atvwifiverify
com.xgimi.autoinstall
com.xgimi.autokst
com.xgimi.factoryservice
com.xgimi.gimiplayer
com.xgimi.mateservice
com.xgimi.minitvfactory
com.xgimi.misckey
com.xgimi.ota.accessories
com.xgimi.overseas.xgimiatvbootwizard
com.xgimi.rgbdupgrade
com.xgimi.smartaccessories
com.xgimi.tof
com.xgimi.uiconfiguration
com.xgimi.windowsystem
com.xgimi.xgimiiotserver
com.xgimi.xgimiservice
com.xgimi.xrmservice
```

Também continuam ativados, e mantidos pelo conjunto da marca no app: `com.google.android.apps.tv.launcherx`, `com.google.android.tungsten.setupwraith`, `com.google.android.katniss`, `com.google.android.apps.mediashell`, `com.google.android.apps.tv.dreamx`, `com.google.android.youtube.tv`, `com.google.android.youtube.tvmusic`, `com.google.android.play.games`, `com.google.android.marvin.talkback`, `com.google.android.tv.inputplayer`, `com.google.android.tv.remote.service`, `com.mediatek.tv.retaildemo`, `com.mediatek.tv.systemupdater`.

O relatório listou 165 apps de sistema e 19 outros apps apenas por contagem. Esses 19 são instalações do próprio proprietário e não são candidatos a uma lista.

## Troca do launcher, 2026-10-26

Mesma unidade e mesma build (`UKN6.260116.134`, incremental `15692712`). Uma sessão, não vários dias, por isso nenhuma lista foi escrita a partir dela: a lista abaixo cobre as leituras de 2026-10-26 a 2026-10-30.

O `pm install` do launcher (tela inicial) de referência teve sucesso (SDK 34, acima do `minSdk` 26). A primeira execução de `launcher/build-and-install.ps1` iniciou o `com.gathin.tvhome`, desativou o `com.google.android.apps.tv.launcherx`, depois encontrou a tela Início em `com.google.android.tungsten.setupwraith/.RecoveryActivity` e reativou o `launcherx`. Essa reversão deixou o projetor na tela inicial original.

A rede Wi-Fi salva foi então esquecida e conectada de novo nas Configurações. `dumpsys wifi` mostrou `cname=android.uid.system:1000` e nenhum dono `setupwraith`. `pm disable-user --user 0 com.google.android.tungsten.setupwraith` depois dessa verificação deixou o ADB no ar (`--probe` ainda respondia na porta 5555). Uma segunda instalação então deixou a tela Início em `com.gathin.tvhome/.MainActivity`, confirmada com `mFocusedApp`.

Mais tarde, depois do envio de um tema, o `launcherx` estava ativado de novo e era o dono da Home. `pm disable-user` e `cmd package set-home-activity` recolocaram o `com.gathin.tvhome`. O `com.xgimi.xrmservice` foi deixado ativado: em outras placas XGIMI ele recoloca o launcher original, e não foi testado desativado aqui. Uma reinicialização não fez parte desta sessão; a verificação de 2026-10-30 relatou uma que voltou para o launcher limpo (veja [A lista](#a-lista)).

O proprietário manteve o assistente de voz (`com.google.android.katniss`), o Chromecast (`com.google.android.apps.mediashell`) e o `com.mediatek.tv.systemupdater`. `com.android.tv.settings` continuou ativado. Os pacotes de hardware, imagem, controle remoto e fábrica da XGIMI na lista acima não foram tocados, e os pacotes de fábrica não foram iniciados.

Também desativados na sessão de 2026-10-26, além dos dois pacotes de 2026-10-24. Eles continuavam desativados na manhã de 2026-10-29, exceto o `launcherx`, que foi reativado. Os apps de streaming e mídia neste bloco são escolha deste proprietário, não linhas para copiar:

```text
com.mediatek.tv.retaildemo
com.android.tv.feedbackconsent
com.google.android.partnersetup
com.android.adservices.api
com.android.providers.calendar
com.google.android.syncadapters.calendar
com.android.providers.contacts
com.android.providers.userdictionary
com.apple.atve.androidtv.appletv
fr.francetv.pluzz
tv.arte.plus7
com.spotify.tv.android
fr.m6.m6replay
com.google.android.youtube.tvmusic
com.google.android.play.games
com.esaba.downloader
info.kodono.pop_files
info.kodono.popvideoplayer
org.videolan.vlc
com.mediatek.wwtv.mediaplayer
com.tcl.browser
com.canal.android.canal
fr.tf1.mytf1
com.google.android.tungsten.setupwraith
com.google.android.apps.tv.launcherx
```

`com.tcl.browser` é o bloco BrowseHere (ele registra o esquema `browsehere`). `themes/scenes` mostra os papéis de parede ilustrados e deixa o dock vindo do `config.xml`. `themes/nature-calm` substitui o dock e define seis colunas. `cinematic_home` foi experimentado e redefinido; é a arte do app em foco, não um papel de parede.

## Reprodução, 2026-10-28

Na manhã seguinte, a tela Início ainda era o `com.gathin.tvhome` quando a TV foi ligada. Havia dois avisos naquela tela. Netflix e Disney+ abriam, mas nenhum dos dois iniciava um episódio. Reativar o Accueil TV (`com.google.android.apps.tv.launcherx`, o nome nas configurações em francês) junto com o serviço de notificações dele fez os dois reproduzirem. Deixe o `launcherx` ativado neste projetor. Outros aparelhos Google TV relatam a mesma falha como erro `tvq-pb-101` da Netflix quando esse pacote está desativado; esta unidade não foi verificada quanto a esse código. Em uma TV JVC, o manipulador do painel de notificações também fica no `launcherx`: com o pacote desativado, o `TvNotificationPanel` não abre.

`com.google.android.tvrecommendations` não está instalado neste projetor. O serviço de notificações reativado junto com o Accueil TV faz parte do `launcherx`.

Na manhã de 2026-10-29, o proprietário relatou uma inicialização normal. Uma verificação somente leitura na mesma manhã encontrou todos os pacotes do bloco acima ainda desativados, exceto o `launcherx`, o `setupwraith` ainda desativado, e o `launcherx` ainda ativado e ainda como Home. A Netflix estava na frente (`com.netflix.ninja/.MainActivity`). Nada foi alterado. A manhã de 2026-10-30 foi igual: uma inicialização normal, os mesmos pacotes, o `launcherx` ainda como Início, a Netflix na frente de novo. O proprietário havia confirmado o controle remoto no dia anterior.

Manter o nosso launcher na frente, com o `launcherx` deixado ativado, exige `stock_home_redirect` definido como `com.google.android.apps.tv.launcherx` e o `HomeKeyService` ligado. Em 2026-10-30, o `config.json` no aparelho tinha tanto `stock_home_redirect` quanto `key_filter` em false, e `enabled_accessibility_services` listava `com.gathin.tvhome/.HomeKeyService`. `cmd package resolve-activity` para HOME ainda respondia `launcherx` (prioridade 2). O proprietário relata que uma reinicialização volta para o launcher limpo. O ADB respondeu nessa verificação. A Netflix estava na frente, então a própria reinicialização não foi acompanhada daqui. Em outras placas XGIMI, `key_filter` em false é o que mantém a tecla de volume pressionada repetindo; isso não foi conferido de novo aqui.

## A lista

[examples/xgimi-horizon-20/debloat.txt](../../../examples/xgimi-horizon-20/debloat.txt) são os pacotes acima que continuaram desativados de 2026-10-26 a 2026-10-30, exceto o `launcherx`, que foi reativado. O Wi-Fi se manteve com o `setupwraith` desativado. O proprietário confirmou o controle remoto em 2026-10-29 e, em 2026-10-30, o HDMI e depois o foco e o keystone: mover o projetor reenquadrou a imagem, e recolocá-lo restaurou o enquadramento. O ajuste de zoom foi redefinido nesse movimento. O proprietário relata que a mesma redefinição de zoom já acontecia antes desta limpeza. No mesmo dia, uma reinicialização voltou para o launcher limpo, com o `launcherx` deixado ativado e o redirecionamento acima em vigor. Esqueça a rede Wi-Fi salva e conecte-se a ela de novo antes de qualquer tentativa de desativar o `com.google.android.tungsten.setupwraith`, e confirme depois que a rede não pertence mais ao assistente.
