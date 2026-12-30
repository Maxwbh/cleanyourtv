> Tradução para o português do Brasil de [docs/devices/tcl-55p71b-g09-key-repeat.md](../../devices/tcl-55p71b-g09-key-repeat.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55P71B Pro (G09, Google TV 12): um assistente de teclas vinculado custa a repetição automática do controle

Relato de um dono: [#763](https://github.com/Gathin23/cleanyourtv/issues/763). Uma unidade, uma sessão: TCL
55P71B Pro "Smart TV Pro", dispositivo `G09`, Android 12 (Google TV), firmware `STT2.230203.001.AS23`,
Amlogic.

## O sintoma

Mantenha pressionado volume mais ou menos e o volume anda um passo, na tela inicial e dentro de um app.
Apertar o botão essa quantidade de vezes dá essa quantidade de passos. O controle não é necessariamente o
problema, e o debloat também não: o mesmo controle volta a subir o volume normalmente assim que nenhum
serviço de acessibilidade que filtre teclas esteja vinculado, e para onde vão as repetições está a um
`getevent -lt` de distância - se o kernel ainda as imprime enquanto o botão é mantido pressionado, elas estão
sendo descartadas acima do driver.

## A bissecção

O dono ativou os dois assistentes opcionais do launcher um de cada vez e depois juntos:

| `enabled_accessibility_services` | mantendo volume mais/menos |
| --- | --- |
| `HomeKeyService` e `InputKeyService` juntos | um passo por aperto |
| só `HomeKeyService` | um passo por aperto |
| só `InputKeyService` | um passo por aperto |
| `""`, com `accessibility_enabled 0` | sobe continuamente |

Tudo ou nada. Não é um assistente tratando mal o `VOLUME_UP`: o dump, enquanto está quebrado, lista os dois
como `Service[label=Home button, capabilities=8]` e `Service[label=Home, capabilities=8]`, e a capability 8 é
`CAPABILITY_CAN_FILTER_KEY_EVENTS`. Qualquer serviço vinculado que peça para filtrar eventos de teclas coloca
o caminho de entrada deste firmware em um modo em que o primeiro aperto chega e as repetições que vêm depois
são descartadas.

Leia o estado sem mudar nada:

```sh
tools/tv.py 'settings get secure enabled_accessibility_services'
tools/tv.py 'settings get secure accessibility_enabled'
tools/tv.py 'dumpsys accessibility'
```

Para recuperar a repetição em um teste, e para recolocar os assistentes depois:

```sh
# keep the string the first read printed; the empty list also unbinds TalkBack and any other service
tools/tv.py "settings put secure enabled_accessibility_services ''; settings put secure accessibility_enabled 0"
tools/tv.py "settings put secure enabled_accessibility_services com.gathin.tvhome/com.gathin.tvhome.HomeKeyService:com.gathin.tvhome/com.gathin.tvhome.InputKeyService; settings put secure accessibility_enabled 1"
```

Essa segunda linha são os dois assistentes do launcher, não "o valor": grave de volta o que a leitura
imprimiu. `theme.sh` já regrava a lista depois de enviar um tema, `am force-stop com.gathin.tvhome` a derruba
sozinho (veja [TROUBLESHOOTING](../TROUBLESHOOTING.md)), e executar de novo `launcher/build-and-install.sh`
sem `INPUT_KEY_SERVICE=1`/`HOME_KEY_SERVICE=1` deixa os assistentes desligados.

## Não é o launcher que está engolindo as repetições

Os dois assistentes retornam `false` para teclas que não mapeiam, então uma tecla de volume nunca chega ao
código do launcher e não é consumida ali: `InputKeyService.onKeyEvent` deixa passar tudo o que não está em
`app_keys`, `input_key_keycodes`, `KEYCODE_TV` ou `KEYCODE_TV_INPUT`, e `HomeKeyService` deixa passar tudo
exceto `KEYCODE_ALL_APPS` e os keycodes/scancodes de configurações. A repetição se perde antes de o app ver o
evento. O que o relato não contém é uma linha de `onKeyEvent` para uma tecla de volume mantida pressionada,
então "o filtro da plataforma descarta a repetição" é a leitura que o autor do relato faz da bissecção, não
um log capturado. Um relato futuro que registre o evento de repetição chegando a um assistente e sendo
repassado devolveria a culpa ao launcher.

## O que os assistentes compram, e quanto isso custa

Os botões para os quais um assistente existe neste controle:

| Botão | O que chega | Assistente |
| --- | --- | --- |
| Engrenagem (configurações da TV) | `KEYCODE_NOTIFICATION` 83, scancode 561 | `settings_key_keycodes` / `settings_key_scancodes`, `HOME_KEY_SERVICE=1` |
| Netflix | keycode do fornecedor 4062, scancode 472 | `app_keys`, `INPUT_KEY_SERVICE=1` |
| Prime Video | keycode do fornecedor 4099 | `app_keys` |
| YouTube | keycode do fornecedor 4065 | `app_keys` |
| Entrada | `KEYCODE_TV` / `KEYCODE_TV_INPUT` | `InputKeyService`, e a própria TCL desenha esse painel neste aparelho |

Os keycodes do fornecedor não chegam a nada sozinhos: o `KeyDownBehaviorReceiver` de `com.tcl.ttvs` registra
`keyString=4062 keyCode=4062 type=IR` e não age sobre nada. Esses botões eram atendidos pela tela Início original,
e a [lista de exemplo G09](../../../examples/tcl-g09-google-tv/debloat.txt) desativa o launcherx, então depois
da limpeza só um assistente pode atendê-los. É daí que vem a troca: neste firmware não dá para ter os botões
e a subida contínua do volume ao mesmo tempo, porque os dois precisam da mesma capability de filtro.

## A mesma troca em um aparelho Xiaomi MediaTek

Um segundo dono relatou isso em [#944](https://github.com/Gathin23/cleanyourtv/issues/944): Xiaomi
MiTV-MOSR4 (`irobot`, MediaTek), Google TV / Android 11 (SDK 30), firmware `RTM5.220609.003.1265`.
Manter volume mais pressionado com `InputKeyService` e `HomeKeyService` vinculados o move um passo, e só com
`InputKeyService` continua sendo um passo; `dumpsys accessibility` lista o serviço vinculado com
`capabilities=8`. Mesmo sintoma, mesma capability, segundo fornecedor e segunda versão do Android.

Duas coisas diferem da bissecção acima, e vale guardar as duas. O controle com a lista vazia não foi
executado: neste aparelho, limpar a lista desconecta os botões para os quais os assistentes foram
instalados - com o launcherx desativado, os botões Input, Settings, YouTube e Netflix dele só chegam ao
`com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver`, que inicia activities do launcherx e trava
(a [nota do MOSR4](xiaomi-mitv-mosr4.md) tem essa parte, e a linha de instalação dela passa os dois
assistentes). Então "a subida volta sem nenhum serviço vinculado" só tinha sido medido no G09, até que a Mi
TV 4A abaixo também executou esse controle. E a string de build da issue não é a que aquela nota traz
(`RTM5.220609.003/1585`, escrita em outra unidade do mesmo modelo), então trate as duas como unidades
separadas até que as duas fingerprints sejam lidas: o modelo, a família de firmware e o comportamento são o
que elas têm em comum.

Isso ainda basta para desvincular o mecanismo de "este firmware": as teclas de volume recebem a consulta
antecipada da política de janelas no Android 11 e 12, em dois fornecedores, sempre que um serviço vinculado
tem `CAPABILITY_CAN_FILTER_KEY_EVENTS`. A troca e as escolhas abaixo são as mesmas nos dois aparelhos. A
sugestão do próprio autor do relato - um assistente que sintetize a repetição com
`adjustSuggestedStreamVolume` enquanto uma tecla de volume é mantida pressionada - é código do launcher, e no
máximo uma opção desligada por padrão; não está nesta nota.

## Para onde vai a repetição em um aparelho Hisense com soundbar CEC

Um terceiro aparelho, com um log da tecla mantida pressionada: Hisense 75U75N (`hengshan`, MediaTek),
Google TV / Android 12, firmware `STT2.230310.002`, mercado dos EUA, uma unidade, uma noite. O som vai por
HDMI eARC para uma soundbar com system audio por HDMI-CEC ligado, então cada passo de volume sai da TV como
uma tecla de volume CEC `<User Control Pressed>`.

| `enabled_accessibility_services` | mantendo volume mais |
| --- | --- |
| só `HomeKeyService` (`capabilities=8` no `dumpsys accessibility`) | um passo por aperto |
| `""`, com `accessibility_enabled 0` | sobe continuamente |

`InputKeyService` não foi testado neste aparelho. Com o assistente vinculado, o `logcat` para um aperto
mantido por 2.7 s:

- `InputDispatcher: notifyKey` mostra o down e, 2.7 s depois, o up, sem nada no meio. O controle não envia
  repetições próprias; o dispatcher as cria enquanto uma tecla que ele despachou continua pressionada.
- `WindowManager: interceptKeyTi keyCode=24 down=true` aparece duas vezes, a primeira com
  `interceptDelayTime=144`, a segunda 145 ms depois.
- `HdmiCecLocalDeviceTv` então envia um passo de volume, e o histórico CEC em `dumpsys hdmi_control` tem um
  `<User Control Pressed> 05:44:41` e a liberação dele para todo o tempo mantido.

Esse padrão combina com o filtro de teclas de acessibilidade do Android 12: com um serviço pedindo para
filtrar teclas, as teclas de volume vão para o `interceptKeyBeforeDispatching` da política de janelas antes
de qualquer serviço vê-las, e a segunda chamada é essa verificação repetida depois do atraso que ela pediu.
Neste firmware a política responde enviando ela mesma o passo CEC e informando que a tecla foi consumida,
então o evento termina dentro do filtro. Nenhum serviço o recebe, e o dispatcher nunca recebe a tecla
mantida a partir da qual criaria as repetições. Uma build de teste cujo assistente mudava o volume por conta
própria enquanto uma tecla de volume era mantida pressionada não enviou um segundo passo CEC, então neste
aparelho o assistente também nunca viu a tecla. Isso é um log do lado do framework, lido contra o filtro do
AOSP; ainda não tem uma linha de `onKeyEvent` de um assistente, que é o que a seção "Não é o launcher que
está engolindo as repetições" pede.

O que os assistentes comprariam neste aparelho, segundo `dumpsys window policy` e `logcat`:

| Botão | O que chega | Sem um assistente |
| --- | --- | --- |
| Engrenagem | `KEYCODE_NOTIFICATION` 83, scancode 598 | uma tecla global para o `GlobalKeyListener_Receiver` do launcherx, então nada depois que ele é desativado |
| YouTube | `KEYCODE_BUTTON_3` 190 | o mesmo caminho de tecla global |
| Prime Video, Disney+, Tubi | 295, 607, 606 | a política os consome e o `com.vt.tv.smartsense` da Hisense pede ao launcherx para abrir o app com `com.google.global_button.ACTION_LAUNCH_APP`, endereçada ao launcherx; outro app registrado para essa ação não recebeu nada |
| Netflix, Entrada | | funcionam, por receivers da Hisense e da MediaTek que continuam ativados |

Manter o launcherx ativado enquanto outro launcher detém a tela Início não funcionou aqui: reativado, ele tomou a
Home de volta (`cmd package resolve-activity` o nomeava embora `android.app.role.HOME` tivesse sido dado ao
novo launcher), e o shell não pode desativar só a activity de home dele (`SecurityException` de
`pm disable-user` no componente). O dono ficou com a subida contínua e abriu mão dos cinco botões.

## Um segundo aparelho Hisense, sem soundbar

Uma Hisense SmartTV 4K FFM (`songshan`, MediaTek, Android 11, `RTT2.220118.001`, a segunda unidade em
[`examples/hisense-smarttv-4k-ffm-android11`](../../../examples/hisense-smarttv-4k-ffm-android11/debloat.txt))
faz o mesmo com só o `InputKeyService` vinculado: volume mais mantido pressionado chega como um aperto, e o
próprio log de teclas do firmware (`WindowManager: interceptKeyTi keyCode=24 down=true repeatCount=0`) não
mostra nenhuma repetição depois dele. O controle com a lista vazia também não foi executado ali. O dono
manteve o assistente para os botões YouTube, Prime Video, Disney+, Peacock e engrenagem e convive com um
passo por aperto.

## Uma TCL G08 com Android 12, e `consume_volume_keys`

Uma TCL 75Q7C (G08, Google TV 12, `STT2.221228.001 AS36`, a segunda unidade em
[`examples/tcl-g08-eu-android12`](../../../examples/tcl-g08-eu-android12/README.md)) faz o mesmo com os dois
assistentes vinculados: manter volume mais por dois segundos registra um
`handleKeyBeforeQueueing ... ACTION_DOWN ... KEYCODE_VOLUME_UP ... repeatCount=0`, o `ACTION_UP` dois
segundos depois, e uma mudança de volume (`setStreamVolumeIndex`) no meio. `consume_volume_keys` true não
trouxe a subida de volta ali: a repetição do próprio launcher (`VolumeKeys`) nunca mudou o volume, então os
assistentes não parecem receber a tecla de volume nesta build, e a opção, feita para o passo duplo da G03,
não tem o que repetir. O controle com a lista vazia não foi executado. O dono manteve os assistentes para os
botões engrenagem, YouTube e TCL.

Uma TCL 75Q7CXB (G08, Google TV 14, `UTT2.250416.001 AU02`), com launcherx e setupwraith desativados e este
launcher como Início, perde a subida do mesmo jeito, e também só com o `HomeKeyService`: com os dois
assistentes vinculados, e depois com `enabled_accessibility_services` definido só como `HomeKeyService`
(`dumpsys accessibility` mostrando um serviço vinculado), o volume mais mantido pelo dono andou um passo por
aperto nas duas vezes. Essa rodada com um assistente também manteve funcionando os botões de apps em
`app_keys` e a engrenagem em `settings_key_keycodes`. A 55Q6C em
[`examples/tcl-q7c-google-tv`](../../../examples/tcl-q7c-google-tv/README.md), na mesma build, continuou subindo
com o `HomeKeyService` vinculado, mas manteve o launcherx ativado e passou por `stock_home_redirect`; então
nesta build um assistente vinculado basta para custar a subida depois que o launcherx sai. O controle com a
lista vazia também não foi executado aqui.

Uma TCL 55QM8B na mesma build (`G08_4K_GB`, `UTT2.250416.001 AU02`, Alemanha, a terceira unidade em
[`examples/tcl-c89b-google-tv`](../../../examples/tcl-c89b-google-tv/README.md)), com launcherx e setupwraith
desativados, mediu o mesmo: o dono manteve volume mais antes de o `HomeKeyService` ser vinculado e o volume
subiu, depois com só ele vinculado e andou um passo por aperto. `consume_volume_keys` não mudou nada, como na
75Q7C acima. `volume_pauses_filter` trouxe parte disso de volta: um manter pressionado a frio ainda andou um
passo, mas um toque seguido de um manter dentro da pausa de 4 s subiu na velocidade do próprio firmware, e a
engrenagem (`settings_key_keycodes` 83) e os botões Netflix, Prime Video e YouTube em `app_keys` continuaram
funcionando depois que a pausa terminou. O dono manteve essa configuração. Uma sessão, no Wi-Fi e sem
soundbar; o controle com a lista vazia não foi executado.

## O caminho no código-fonte do Android 12, e um aparelho Philips medido dos dois jeitos

A leitura da Hisense acima se confirma linha por linha no AOSP `android12-release`, e um quarto fornecedor
mede o mesmo. Com um filtro de entrada instalado, `InputDispatcher::notifyKey` entrega toda tecla ao filtro
antes de qualquer coisa ser enfileirada. Para uma tecla, `AccessibilityInputFilter` vai para
`KeyboardInterceptor.onKeyEvent`, cujo `getEventDelay` consulta a política de janelas primeiro apenas para
Volume Mais e Menos (`mPolicy.interceptKeyBeforeDispatching(null, event, policyFlags)`), e retorna sem
repassar o evento quando a resposta é negativa. Em uma TV (`mUseTvRouting`),
`PhoneWindowManager.interceptKeyBeforeDispatching` responde a uma tecla de volume com
`dispatchDirectAudioEvent(event)` e `key_consumed`, que é `-1`. Então a tecla dá seu único passo de volume
dentro dessa verificação e é descartada ali: nenhum serviço de acessibilidade a recebe, e ela nunca chega a
`InputDispatcher::dispatchKeyLocked`, o único lugar que registra uma tecla mantida
(`mKeyRepeatState.lastKeyEntry`) e sintetiza as repetições dela a cada `getKeyRepeatDelay()`, 50 ms. É por
isso que o `onKeyEvent` não tem nada para registrar, e que um assistente também não consegue repetir a tecla
sozinho. Fonte:
[KeyboardInterceptor.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android12-release/services/accessibility/java/com/android/server/accessibility/KeyboardInterceptor.java),
[PhoneWindowManager.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android12-release/services/core/java/com/android/server/policy/PhoneWindowManager.java),
[InputDispatcher.cpp](https://android.googlesource.com/platform/frameworks/native/+/refs/heads/android12-release/services/inputflinger/dispatcher/InputDispatcher.cpp).

Medido em uma Philips 65OLED804/12 (TPM191E, Android TV 12, `STT2.230526.001`, a quinta unidade em
[`examples/philips-tpm191e`](../../../examples/philips-tpm191e/debloat.txt)), som por HDMI ARC para um sistema
de home cinema, com `getevent -lt` no controle e o log de eventos de volume em `dumpsys audio`. Em uma TV,
`AudioService.handleVolumeKey` registra um `adjustSuggestedStreamVolume` para o down (`VOL_ADJUST_START`) e
um para o up (`VOL_ADJUST_END`), então um par é um aperto:

| `enabled_accessibility_services` | Volume Menos mantido | `dumpsys audio` |
| --- | --- | --- |
| só `HomeKeyService` (`capabilities=8`) | 3.0 s | o início e o fim, nada no meio |
| `null`, com `accessibility_enabled 0` | 1.07 s | o início, 14 repetições com 50 ms de intervalo a partir de cerca de 250 ms, o fim |

O controle enviou um `DOWN` e um `UP` por aperto nas duas rodadas, nunca uma repetição própria, então todo
passo da segunda linha veio do dispatcher; 20 passos por segundo também é o motivo de uma tecla mantida
disparar neste aparelho. Apertos únicos dão um passo dos dois jeitos.
`settings put secure long_press_timeout` não é um jeito de desacelerar a subida aqui: o dispatcher marca a
primeira repetição com `FLAG_LONG_PRESS`, que é o que a ação de pressionar e segurar Home espera, e com 800
definido essa ação ainda disparava 400 ms depois do down, antes e depois de um reinício.

## Uma Xiaomi Mi TV 4A com Android TV 10, com o controle da lista vazia executado

Uma versão que as seções acima não têm: Xiaomi Mi TV 4A (MiTV-MOOQ1, `tarzan`, MediaTek), Android TV 10
(SDK 29), firmware `QTG3.200305.006.6148`, controle Bluetooth original da Xiaomi, launcher compilado de um
download da `main` de 2026-10-28 ([#2446](https://github.com/Gathin23/cleanyourtv/issues/2446)).
`com.google.android.tvlauncher` foi desativado por `launcher/build-and-install.sh`, e os dois botões que este
dono queria chegam ao launcher original pelo nome, e não por um keycode do fornecedor:

- **Entrada** (`KEYCODE_TV_INPUT`, 178): o handler `GlobalKey` do firmware não repassa a tecla, ele inicia
  `com.android.tv.action.VIEW_INPUTS` com um componente explícito,
  `com.google.android.tvlauncher/.inputs.InputsPanelActivity`, então com o tvlauncher desativado o `logcat`
  termina em `GlobalKey: ActivityNotFound` e o aperto não faz absolutamente nada. `INPUT_KEY_SERVICE=1` com
  `handle_view_inputs` true traz o botão de volta, mas não respondendo a essa intent:
  `InputKeyService.onKeyEvent` consome a tecla Input e inicia uma intent `VIEW_INPUTS` **nova** sem
  componente, e `handle_view_inputs` deixa o launcher abrir o menu de entradas dele para essa nova intent.
  Ele não consegue redirecionar a intent explícita do firmware, que é endereçada ao tvlauncher.
- **PatchWall** (`KEY_WWW`; `getevent -lt` imprime `MSC_SCAN 000c0196` e depois `KEY_WWW DOWN`): nada depois
  que `com.mitv.tvhome.atv` é desativado. `scan:150:com.spotify.tv.android` em `app_keys` abre o Spotify no
  lugar - o remapeamento que a [lista redmi-mitv-mooq3](../../../examples/redmi-mitv-mooq3/debloat.txt) registra
  como ainda não testado em um controle real, testado aqui.

`InputKeyService` era o único assistente vinculado, `HomeKeyService` nunca foi ativado neste aparelho, e
`dumpsys accessibility` o listava como um `Service[label=Inicio, ..., capabilities=8]`:

| `enabled_accessibility_services` | mantendo Volume Mais |
| --- | --- |
| `com.gathin.tvhome/.InputKeyService` | um passo por aperto |
| `''`, com `accessibility_enabled 0` | sobe continuamente |
| `InputKeyService` gravado de volta | um passo por aperto de novo |

A terceira linha é a medição que [#944](https://github.com/Gathin23/cleanyourtv/issues/944) não pôde fazer.
Limpar a lista mata os dois botões aqui também, então é um teste e não uma configuração para se manter, mas
foi executado para ver a subida voltar - e por isso a frase acima já não se apoia só no G09.
`consume_volume_keys` não foi testado, e só com `HomeKeyService` também não foi testado, então este aparelho
dá a linha de um assistente, e não a bissecção tudo ou nada que o G09 tem.

O Android TV 10 é mais antigo que o código-fonte `android12-release` lido acima, que não foi relido para o
SDK 29: o mecanismo afirmado aqui é o `capabilities=8` no dump e as três linhas, não uma linha do
`KeyboardInterceptor`. O dono manteve os dois botões e convive com o volume em passos - a segunda Escolha
abaixo - então nada naquela seção muda.

## Uma Sony BRAVIA VH21 em que os botões sobrevivem ao controle

Todos os aparelhos acima pagam pela subida com botões. Um não. Sony BRAVIA XR-55A95K (`BRAVIA_VH21`,
produto `BRAVIA_VH21_M_UC`, MediaTek), Google TV 12 (Android 12, SDK 31), build
`BRAVIA_VH21_M_UC-user 12 STT2.230505.001.S136 682241`, firmware dos EUA, Ethernet cabeada, a segunda
unidade em [`examples/sony-bravia-4k-vh21-us`](../../../examples/sony-bravia-4k-vh21-us/debloat.txt).
`launcherx` e `setupwraith` os dois desativados, este launcher como Home. Uma unidade, uma noite.

Instalado com `INPUT_KEY_SERVICE=1`, como foi a primeira unidade daquela pasta:

| `enabled_accessibility_services` | mantendo Volume Mais |
| --- | --- |
| `com.gathin.tvhome/.InputKeyService` (o único serviço vinculado) | um passo por aperto |
| `""`, com `accessibility_enabled 0` | sobe continuamente |

Até aqui é o par de linhas da Mi TV 4A em um quinto fornecedor. O que difere é quanto o controle custa, que
em todos os aparelhos acima eram os botões:

| Botão, sem nenhum serviço vinculado | |
| --- | --- |
| Entrada | continua abrindo uma lista de entradas |
| Configurações | continua funcionando |
| Home | continua funcionando |
| Voltar | continua funcionando |

Todos os quatro foram apertados no controle real, que é o único jeito de saber: uma tecla injetada não prova
nada para um botão que pode passar por um assistente. Então, nesta build, o assistente não é troca nenhuma -
ele não compra nada que o firmware já não fazia, e custa a subida. O dono limpou a lista e a manteve limpa.

Qual pacote responde ao botão Input aqui não foi estabelecido. `com.sony.dtv.globalkeyoverlay` e
`com.sony.dtv.devicecontrolservice` estão instalados e ativados neste aparelho e são os candidatos óbvios,
mas nenhuma linha de `logcat` que nomeasse um deles foi capturada, então a linha acima registra o
comportamento, não a causa. Também não foi verificado se o painel que abre é o menu de entradas do próprio
launcher ou o da Sony - só que o botão abre um. `HomeKeyService` nunca foi vinculado, então não há
bissecção tudo ou nada aqui, apenas a linha de um assistente e o controle.

A leitura prática para um aparelho Sony com este firmware: instale sem `-InputKeyService` e depois aperte os
botões. Ative um assistente só para um botão que esteja de fato morto, e conte com perder a subida quando
fizer isso.

## Escolhas

- **Manter a repetição e dispensar os assistentes.** Não passe `INPUT_KEY_SERVICE=1` nem
  `HOME_KEY_SERVICE=1` na instalação. O preço é o botão de engrenagem e os botões de apps do controle: veja o
  [exemplo G09](../../../examples/tcl-g09-google-tv/README.md), cuja linha de instalação passa
  `INPUT_KEY_SERVICE=1` exatamente para esses botões, então um aparelho que se comporta como este paga por
  eles com a subida do volume. O botão Input continua funcionando ali sem assistente nenhum.
- **Manter os botões e aceitar o volume em passos.** As teclas de volume continuam mudando o volume, um passo
  por aperto; o launcher não consegue fazer a plataforma voltar a subir continuamente. Ajustar o volume por
  um app de celular ou pelo controle de um AVR/soundbar não foi comparado neste aparelho.
- **Manter o launcherx ativado e não vincular assistente nenhum.** A tela Início original atende esses botões, então
  a repetição sobrevive. É a única configuração que tem os dois, e o preço é a tela inicial original que a
  limpeza estava substituindo.

- **Manter os dois com um leitor de log que inicia sozinho.** Em uma G10 os botões voltaram sem nenhum filtro
  de teclas vinculado: um serviço de acessibilidade que não filtra nada lê o log de teclas do window manager
  (`READ_LOGS`) e abre o app, e o sistema o vincula de novo depois de cada boot. Veja
  [`tcl-g10-app-keys.md`](tcl-g10-app-keys.md); não foi testado neste G09.
  Um pronto para aparelhos Hisense que registram `interceptKeyTi keyCode=N down=true repeatCount=0` é o
  Remote buttons, um projeto cujo repositório foi removido do GitHub desde então: testado em uma Hisense
  65Q6N (`lushan`, Google TV 12), onde os botões engrenagem, YouTube, Prime Video, Disney+, Apps e
  Live TV abriram seus apps e o volume mantido pressionado continuou subindo. Ele precisa de `READ_LOGS` via
  ADB, o que o deixa ler o log de todos os apps, então pergunte antes de instalá-lo. Ele ainda não interpreta
  as linhas da TCL.

- **Manter os dois com um listener que você inicia à mão.** Um script executado pelo usuário `shell` pode
  atender os botões de apps sem nenhum serviço vinculado, então a subida continua; veja "Os dois ao mesmo
  tempo" abaixo. Ele não volta depois de um reinício, então é iniciado de novo a cada vez.

- **Manter os dois com `consume_volume_keys`.** Em uma unidade AS24 a repetição de volume do próprio launcher
  deu os dois: TCL Smart TV Pro, dispositivo `G09`, produto `G09_4K_GB`, Google TV 12, firmware
  `STT2.230203.001.AS24`, Índia, medido em 3 de novembro de 2026. launcherx e setupwraith estavam
  desativados com este launcher como Início, e `InputKeyService` era o único serviço vinculado, com filtragem
  de teclas ligada e `app_keys` mapeando 4062 para Netflix, 4099 para Prime Video, 4065 para YouTube e 4166
  para Sony LIV, mais `83:settings` para a engrenagem. Antes da opção, essa configuração dava um passo por
  aperto, como na bissecção acima. Com `"consume_volume_keys": true` no tema, o dono manteve Volume Mais e
  Menos no controle real e os dois subiram/desceram continuamente, um único toque moveu exatamente um passo,
  e os botões mapeados continuaram funcionando (Netflix foi o apertado para confirmar). A opção faz os
  assistentes engolirem Volume Mais/Menos e repetirem eles mesmos uma tecla mantida (depois de 500 ms, a cada
  60 ms; veja [`themes/README.md`](../themes/README.md)), então a subida aqui é do launcher, não do
  dispatcher, e precisa de `key_filter` ligado: com a filtragem desligada o assistente nunca vê a tecla. A
  G08 acima é o resultado oposto, em que os assistentes não pareciam receber a tecla de volume e a opção não
  tinha o que repetir, então mantenha o volume pressionado depois de defini-la em vez de presumir. Não
  verificado: um reinício depois da opção, ou uma configuração com soundbar ou HDMI eARC. Não testado na
  unidade AS23 de onde vem a bissecção. Em uma TCL 50P7K com AS23 (mesmo produto `G09_4K_GB`, só
  `InputKeyService`) não houve subida: um Volume Mais mantido andou um passo, como na G08.

- **Manter os botões e uma subida depois de um toque com `volume_pauses_filter`.** Onde o
  `consume_volume_keys` não tem o que repetir, uma mudança de volume pode em vez disso pausar a filtragem de
  teclas dos assistentes por 4 s: o primeiro aperto dá um passo, e um aperto ou um manter pressionado dentro
  da pausa repete como de costume. Na TCL 55QM8B (G08, Google TV 14) acima, um toque seguido de um manter
  subiu continuamente e os botões mapeados continuaram funcionando; um manter sem um toque antes continua
  sendo um passo. Em uma G09, uma TCL 50P7K com AS23 e só `InputKeyService`, deu o mesmo: um toque e depois
  um manter subiu e desceu continuamente, e Netflix, Prime Video, YouTube e a engrenagem (`83:settings`)
  continuaram funcionando (a seção "TCL 50P7K" do
  [exemplo G09](../../../examples/tcl-g09-google-tv/README.md)).

As duas primeiras são uma alternância, não uma correção: duas gravações de `settings` de uma linha trocam
entre os dois comportamentos quando você quiser, mas nunca os dois ao mesmo tempo.

## Os dois ao mesmo tempo: um listener que você inicia à mão

Uma unidade com o mesmo produto, `G09_4K_GB`, e a mesma build, `STT2.230203.001.AS23` (Android 12, patch de
segurança 2025-09-05), e um controle Bluetooth que se identifica como `BT_RC813A_B4`, teve os três botões de
apps e a subida do volume juntos, sem nenhum serviço de acessibilidade vinculado. Isso não contradiz a
bissecção acima: ela trata de serviços que filtram teclas, e isto não usa nenhum. Um dono, uma unidade, e as
únicas verificações foram apertar os botões reais Netflix, Prime Video e YouTube, manter volume mais e menos
e um dia de uso comum.

**O que lê os botões.** Com `enabled_accessibility_services` vazio e `accessibility_enabled 0` (o controle da
bissecção), um script executado pelo usuário `shell` lê o nó de entrada consumer-control do controle com
`getevent` e inicia um app quando uma de três teclas é pressionada. As teclas são os scancodes da tabela
acima, 472, 473 e 569, que o `getevent` imprime como `0001 01d8`, `0001 01d9` e `0001 0239`. O nó é
encontrado pelo nome, não por `/dev/input/event<N>`, como explica a seção de
[TROUBLESHOOTING](../TROUBLESHOOTING.md) sobre remapear os botões sem um assistente de teclas, junto com a
limitação de que um leitor não consegue consumir um aperto. Aqui isso não custa nada visível só porque esses
keycodes do fornecedor não chegam a mais nada depois que o launcherx é desativado (`KeyDownBehaviorReceiver`
acima); isso foi lido desta nota, não medido de novo com o script.

**Mantenha-o lendo o nó certo.** O controle dorme e reconecta, e a cada vez o sistema recria o nó de entrada
dele. Um `getevent` ainda aberto no antigo (`ls -l /proc/<pid>/fd` mostra `event9 (deleted)`) nunca mais
recebe um evento e nunca termina, então os botões param de funcionar silenciosamente até o script ser
reiniciado. Isso apareceu depois de cerca de um dia. O script abaixo verifica isso a cada três segundos e
reabre o novo nó. É o script que rodou, com as linhas de log removidas e os caminhos encurtados:

```sh
#!/system/bin/sh
NAME='BT_RC813A_B4 Consumer Control'   # the node's name in `getevent -p`
echo $$ > /data/local/tmp/keys.pid
find_dev() { getevent -p 2>/dev/null | grep -B1 "name: .*\"$NAME\"" | head -1 | sed 's/.*: //'; }
open_app() { am start -a android.intent.action.MAIN -c android.intent.category.LEANBACK_LAUNCHER -n "$1" >/dev/null 2>&1; }
while true; do
  DEV=$(find_dev)
  if [ -z "$DEV" ]; then sleep 5; continue; fi
  (
    getevent "$DEV" 2>/dev/null | while read -r line; do
      case "$line" in
        *"0001 01d8 00000001"*) open_app com.netflix.ninja/.MainActivity ;;
        *"0001 01d9 00000001"*) open_app com.amazon.amazonvideo.livingroom/com.amazon.ignition.IgnitionActivity ;;
        *"0001 0239 00000001"*) open_app com.google.android.youtube.tv/com.google.android.apps.youtube.tv.activity.ShellActivity ;;
      esac
    done
  ) &
  sleep 1
  while true; do
    GP=$(pgrep -f "getevent $DEV" | head -1)
    [ -z "$GP" ] && break
    if ls -l /proc/$GP/fd 2>/dev/null | grep -q '(deleted)'; then kill $GP 2>/dev/null; break; fi
    NOW=$(find_dev)
    if [ -n "$NOW" ] && [ "$NOW" != "$DEV" ]; then kill $GP 2>/dev/null; break; fi
    sleep 3
  done
  wait
  sleep 2
done
```

**Inicie-o à mão**, desvinculado da sessão de depuração, senão ele morre junto com ela, como faz a seção do
Streamer: `setsid nohup sh /data/local/tmp/keys.sh > /dev/null 2>&1 < /dev/null &`. Ele não volta depois de um
reinício; inicie-o de novo do mesmo jeito. O loop espera pelo controle quando ele não está conectado e volta
a ler quando ele retorna.

Não coberto: o botão de engrenagem (esse continua com um assistente, e portanto com a repetição perdida), os
botões que o próprio sistema atende, iniciá-lo de novo depois de um reinício ou queda de energia, a espera,
um segundo controle, e se algum firmware além desta build deixa o usuário `shell` ler o nó do controle.

## Limitações

Uma unidade, uma build de firmware (`STT2.230203.001.AS23`), uma sessão. Só volume mais/menos foi mantido
pressionado: canal mais/menos, um D-pad mantido (avanço) e as teclas de mídia não foram testados, então
"repetição automática" aqui significa a tecla que foi medida. Se um serviço de filtro que não seja o do
launcher (TalkBack, um app de controle remoto) faz o mesmo não foi testado; a capability no dump é o único
fator comum visto. Nenhum boot a frio, nenhum segundo controle. As outras duas unidades G09 deste repositório
(`G09_4K_GB` AS24 do Reino Unido no Brasil, e `G09_4K_GB_32BIT` AS10) nunca olharam para isso, então a
afirmação vale para a build, não para "G09". Nenhuma correção do lado do launcher é oferecida, e nenhuma deve
ser esperada: um app pode recusar a tecla - estes dois já fazem isso - mas não consegue devolver à pilha de
entrada uma repetição que a plataforma descartou, e colocar `VOLUME_UP` em `app_keys` abriria um app em vez
de subir o volume.
