> Tradução para o português do Brasil de [docs/devices/acer-r4g.md](../../devices/acer-r4g.md). Em caso de divergência, prevalece a página em inglês.

# Acer R4G 50" (MOKA `R4_GTV`, Google TV 14): o firmware reativa pacotes a cada boot

Relato de dono da issue #1106, por [@madhusoodhans](https://github.com/madhusoodhans) (diagnóstico também na #1135),
Índia. Quatro dias de uso sem reiniciar e depois uma queda de energia. Isto é uma nota,
não uma lista: neste firmware, uma lista que só desativa não consegue manter a tela inicial original afastada,
por isso não há pasta `examples/` para ele.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Acer R4G 50" |
| Fabricante / dispositivo | MOKA / `R4_GTV` |
| Placa | Realtek `rtd2851m`, 2 GB de RAM, ARM de 32 bits |
| Android | Google TV 14 |
| Build | `UKR1.260308`, patch de segurança `2026-04-05` |
| Fingerprint | `ACER/ACER_NFF/R4_GTV:14/UKR1.260308/5597:user/release-keys` |

A Panasonic 4KTV-3MUP da #1116 é a mesma plataforma MOKA `R4_GTV`, no mesmo build `UKR1.260308`,
e mostra o mesmo comportamento.

## O que acontece

O dono desativou 31 pacotes em pequenos lotes e depois desativou `com.google.android.apps.tv.launcherx`
e `com.google.android.tungsten.setupwraith` para que um novo launcher pudesse manter a Home. Funcionou até o
primeiro boot a frio. Depois disso, a tela inicial ficava preta, enquanto volume, HDMI e as teclas de apps ainda
funcionavam, e o logcat mostrava o `.RecoveryActivity` do setupwraith sendo iniciado como HOME a cada ~130 ms:

```
I/ActivityTaskManager: START u0 {act=android.intent.action.MAIN cat=[android.intent.category.HOME] ... cmp=com.google.android.tungsten.setupwraith/.RecoveryActivity (has extras)}
```

## Por quê

O `com.android.tv.settings` da Acer/Realtek é modificado. A cada boot, o `.system.FallbackHome` dele executa
`SetPmodServiceJob`, que chama `disableOrEnableApk(1)` e reativa todos os pacotes de uma lista fixa
de 60, a menos que um flag de fábrica `P_MODE` esteja definido (isso exige root). O setupwraith está na lista.
Quando ele volta, o `.RecoveryActivity` dele (prioridade HOME 1) supera qualquer launcher de terceiros
(prioridade 0) e fica em loop tentando trazer de volta o launcherx desativado. A espera e o despertar não
executam o job; só um boot a frio executa.

O que o shell não consegue fazer aqui: `pm hide` precisa de `MANAGE_USERS`, e desativar apenas o
`.RecoveryActivity` é recusado (`Shell cannot change component state`).

## O que isso significa para um debloat

- **Mantenha `launcherx` e `setupwraith` ativados nesta TV.** Um novo launcher ainda pode assumir o botão
  Home com `HOME_KEY_SERVICE=1` e `stock_home_redirect=com.google.android.apps.tv.launcherx`,
  que é como a Panasonic da #1116 o usa (aquela issue acompanha uma correção de boot a frio para o
  redirecionamento).
- Estes 20 estão na lista do firmware, então desativá-los só dura até o próximo boot a frio:

  ```
  com.google.android.tungsten.setupwraith
  com.google.android.katniss
  com.google.android.apps.tv.dreamx
  com.google.android.videos
  com.google.android.play.games
  com.google.android.feedback
  com.apps.ota
  com.apps.authota
  com.realsil.ota
  com.google.android.tv.dfuservice
  com.apps.biz.mt
  com.mk.tv.meeting.service
  com.apps.function.audiolink
  com.mk.tv.timeclock
  com.apps.tvmanager
  com.apps.esticker
  com.apps.esticker3
  com.apps.function.gdpr
  com.apps.scast
  com.creative.fastscreen.tv
  ```

- Estes 11 continuaram desativados após boots a frio (`launcherx` entre eles, e foi isso que deixou a tela
  inicial preta quando o setupwraith voltou):

  ```
  android.autoinstalls.config.scbc.device
  com.alphainventor.filemanager
  com.android.tv.feedbackconsent
  com.apps.mk.wd
  com.apps.wifihotspot
  com.google.android.apps.tv.launcherx
  com.jio.media.stb.ondemand
  com.mk.tv.systemserver
  com.mxtech.videoplayer.television
  com.realtek.leanbacklauncher.partnercustomizer
  com.yupptv.scope.tvapp
  ```

O dono foi além da regra deste projeto de apenas desativar para manter o próprio launcher como Home.
Esses passos não estão documentados aqui.

## Um segundo aparelho com o mesmo firmware (`R3_GTV`): o loop pode causar bootloop na TV

Uma Acer R3G - o modelo `R3G` de
[`examples/acer-ar32hdigu2841at`](../../../examples/acer-ar32hdigu2841at/README.md), `R3_GTV`,
`rtd2841a`, Google TV 14 no `UKR1.260612` (incremental `2624`) - teve `launcherx` e `setupwraith`
desativados do mesmo jeito e não parou em uma tela inicial preta. Entrou em bootloop: o `system_server` morria a cada
um a dois minutos e a TV reiniciava sozinha. O `logcat -d -b crash` tinha

```
FATAL EXCEPTION IN SYSTEM PROCESS: android.display
java.lang.IllegalArgumentException: positionChildAt: container=Task=... is not a child of container=Task=...
    at com.android.server.wm.Task.moveToBack(Task.java:4765)
```

e o `logcat -d | grep RecoveryActivity` tinha

```
E SetupWraith|RecoveryActivity: LauncherX HomeActivity not found on device. Skipping enable.
```

cerca de 20 vezes por segundo, com dezenas de tarefas `type=home` sob a raiz home. A tempestade de `START` é o
que derrubava o `system_server` ali: o `Task.moveToBack` alcançou um contêiner que já tinha desanexado
e lançou `positionChildAt` na thread de display. O ADB permaneceu acessível o tempo todo, então a saída continua
sendo a de baixo: ative o launcher original, observe a contagem parar de crescer e então reinicie.

Tentado neste aparelho antes de o launcher original voltar, e nada disso moveu a Home:

- `cmd package set-home-activity --user 0 <new launcher>` imprimiu `Success` e
  `cmd role get-role-holders android.app.role.HOME` o nomeava, enquanto `dumpsys activity activities`
  continuava retomando `com.google.android.apps.tv.launcherx/.home.HomeActivity`. O registro preferido do
  launcherx (`dumpsys package preferred-activities`, `mAlways=true`) superava a função (role).
- `pm disable-user --user 0 com.google.android.apps.tv.launcherx/.home.HomeActivity` é recusado:
  `java.lang.SecurityException: Shell cannot change component state ...`, como acima.
- `pm disable-user --user 0 com.google.android.tungsten.setupwraith` informou `disabled-user` e
  estava ativado de novo após o boot a frio seguinte (o `SetPmodServiceJob` acima).

A configuração que este projeto suporta na plataforma é a que a pasta dela já dá: mantenha
`launcherx` e `setupwraith` ativados e assuma a tela Início com `HOME_KEY_SERVICE=1` e
`stock_home_redirect=com.google.android.apps.tv.launcherx`.

## Se a tela inicial já está preta depois de reiniciar

Confirme que é isso: `tools/tv.py 'logcat -d | grep RecoveryActivity'`. Depois reative o launcher
original imediatamente e não reinicie enquanto o `.RecoveryActivity` estiver na tela (um reinício nesse
momento restaurou de fábrica uma Xiaomi MiTV-MOSR4, veja [TROUBLESHOOTING](../TROUBLESHOOTING.md)):

```sh
tools/tv.py 'pm enable --user 0 com.google.android.apps.tv.launcherx'
```
