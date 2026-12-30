> Tradução para o português do Brasil de [examples/philips-google-tv-ta1/README.md](../../../../examples/philips-google-tv-ta1/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips Google TV TA1 (65PUS8729/60)

Philips 65PUS8729/60 (TPV, PH1M_WW_9972, MediaTek), Google TV 14, build UKN2.241117.001, cerca de 2,8 GB de RAM.
Passou por debloat em 2026-10-25 e recebeu um launcher (tela inicial) personalizado.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os pacotes que foram desativados, nos dois lotes em que foram aplicados, com o que é cada um |

Todos os comandos são executados a partir da raiz do repositório e precisam do cliente Python uma vez:
`python3 -m venv tools/venv && tools/venv/bin/pip install -r tools/requirements.txt`.
Eles também precisam do ADB por rede: Settings > System > About > pressione Build 7 vezes, depois Developer
options > ligue a Depuração USB e aceite o aviso "Allow USB debugging?" na primeira vez que um comando
conectar.

## O que mudou

- **Desativados** (nunca desinstalados): análise da TP Vision (`candeebug`, `gel`), atribuição de parceiros e
  instalações automáticas, a demonstração de loja, Samba TV, Control4, AirPlay, HbbTV, a conversão de texto em
  voz do Google, Play Games, sincronização de agenda, Netflix, Prime Video, o app de filmes da Google TV,
  YouTube Music, ivi, o navegador integrado, os apps Philips PlayFi e de galeria NFT, o assistente de
  configuração e o launcher original da Google TV.
- **Mantidos**: tudo o que reproduz HDMI e o sintonizador, o menu de entradas, o pareamento do controle,
  teclados, Play Store e Play Services, Assistente, Chromecast (a transmissão pelo celular pode parar depois de
  uma reinicialização com o setupwraith desligado), atualizações de firmware.
- **Wi-Fi primeiro**: a rede salva pertencia ao `setupwraith`, e desativá-lo enquanto era assim tiraria a TV
  do Wi-Fi e do ADB. A rede foi esquecida e adicionada de novo antes de a lista ser executada; confira
  `dumpsys wifi | grep -o 'cname=[^ ]*'` na sua antes de aplicar as duas últimas linhas.
- **Memória**: cerca de 100 MB a mais livres após o lote 2 (PSS usado de 1,62 GB para 1,52 GB), quadros do
  launcher com 0,28 % de travamentos.

## Verificar

Uma reinicialização a frio depois da lista traz a TV de volta ao Início com ADB e Wi-Fi, sem falhas no log de
crashes. HDMI e TV ao vivo não foram exercitados nesta unidade.

## Segundo aparelho: Philips Google TV TA5

Mesmo dispositivo (`PH1M_WW_9972`) e build (`UKN2.241117.001/3000669`, patch 2026-07-05), Países Baixos, som
por HDMI eARC para uma soundbar, sem sintonizador em uso. O lote 3 do `debloat.txt` é o deste aparelho; o
cabeçalho dele diz o que foi mantido. A memória livre no Início passou de cerca de 0,71 GB para 0,98 GB após
uma reinicialização (`MemAvailable`).

### Botões do controle com o launcherx desativado

O `org.droidtv.GlobalKey` roteia o controle remoto. Registrado neste aparelho com o launcher original
desativado:

| Botão | Scancode / keycode | O que o GlobalKey faz | Sem o launcherx |
|---|---|---|---|
| Engrenagem | 141 / `KEYCODE_GLOBAL_FUNCTION` | inicia `launcherx/.dashboard.DashboardActivity` pelo componente | nada (código de resultado -92) |
| Apps (grade 3x3) | 801 / `KEYCODE_LOCAL_OTT1` | inicia `android.intent.action.ALL_APPS` | nada (-91: sem quem trate) |
| Netflix, YouTube, Prime Video | - | inicia o próprio app | funciona |
| Volume | - | - | funciona, e continua repetindo quando mantido |

O `HomeKeyService` ou o `InputKeyService` vinculado com o filtro de teclas ligado custou a rampa de volume aqui
(um passo por toque), como nos outros aparelhos em `docs/devices/tcl-55p71b-g09-key-repeat.md`.

### Todos os botões e a rampa de volume juntos

O proprietário queria todos os botões e a rampa, o que exigiu a configuração do Sony VU3 de
`docs/TROUBLESHOOTING.md`:

1. `pm enable com.google.android.apps.tv.launcherx` e, no `config.json` do tema,
   `"stock_home_redirect": "com.google.android.apps.tv.launcherx"` e `"key_filter": false`.
2. `HomeKeyService` ativado (`HOME_KEY_SERVICE=1`). O Início agora abre o launcherx por um instante e cai neste
   launcher; a engrenagem volta a abrir o painel da Google TV; manter o volume pressionado continua com a
   rampa.
3. Com o launcherx ativado, o GlobalKey entrega a ele as aberturas de Netflix, YouTube e Prime Video, e o
   Android as bloqueia como inícios em segundo plano (`BAL_BLOCK`, código de resultado 102) enquanto este
   launcher está na frente. `appops set com.google.android.apps.tv.launcherx SYSTEM_ALERT_WINDOW allow`
   trouxe os três de volta.
4. O botão de apps envia `ALL_APPS`, que o launcherx agora também atende, então o Android mostrou um seletor no
   primeiro toque; escolher este launcher e "Always" uma vez resolveu.

### "Switching to audio system" em toda vez que liga

Com uma soundbar no eARC, toda vez que ligava aparecia um aviso de dois segundos do
`org.droidtv.tv.tpvaudiomanager`: "Switching to audio system. We recommend using an Ultra High Speed HDMI
cable." O cabo estava bom. A importância das notificações do pacote é fixa, o Não perturbe não o detém, e
tirar o launcherx de `android.app.role.SYSTEM_TELEVISION_NOTIFICATION_HANDLER`
(`cmd role remove-role-holder`) só dura até a próxima inicialização. O que permaneceu desligado entre
reinicializações foi o ouvinte de notificações do launcherx, que desenha esses avisos:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'cmd notification disallow_listener com.google.android.apps.tv.launcherx/com.google.android.apps.tv.launcherx.coreservices.notificationlistener.TvNotificationListenerService'
```

Nenhuma outra notificação aparece na tela depois disso. Desfaça com `allow_listener` e o mesmo componente.

## Terceiro aparelho: 55OLED718/12

Um Philips 55OLED718/12 (OLED, Bulgária) informa o mesmo modelo, placa e build. Passou por debloat em
2026-10-27, com Ethernet cabeada, e foi usado por seis dias. Os detalhes estão no fim do `debloat.txt`; o que
foi diferente:

- **O `demome` ficou**: o `tools/disable.sh` o pulou naquela unidade porque ele pede `TV_INPUT_HARDWARE`.
- **setupwraith e launcherx continuaram ativados**, por causa do Chromecast (o setupwraith guarda as
  credenciais do Cast) e das redes Wi-Fi salvas que pertenciam ao setupwraith. Com o launcherx desativado, a
  `RecoveryActivity` do setupwraith tomava o Início, e o `pm disable-user` só nessa activity, ou na
  `.home.HomeActivity` do launcherx, é recusado (`Shell cannot change component state`). O launcher entrou com
  `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1`.
- **Início sem o flash da Google TV**: o GlobalKey inicia `launcherx/.home.HomeActivity` pelo componente, então
  o `stock_home_redirect` sozinho mostrava a Google TV por cerca de 0,1 s a cada toque em Início. Com
  `"key_filter": true` e `"home_long_press_home": true` no tema, o `HomeKeyService` pega a tecla Início primeiro
  e a Google TV nunca inicia (`ActivityTaskManager: START` mostra apenas este launcher). A engrenagem continua
  abrindo o painel rápido da Philips (`org.droidtv.philipstvdrawer`), e Apps abre este launcher.
- **Volume**: o preço disso é a rampa de volume, como no aparelho TA5: uma tecla mantida avança um passo. O
  firmware só aplica mudanças de volume que vêm de uma tecla; `media volume --adj` e `--set` a partir do shell
  não mudaram nada, então o `consume_volume_keys` também não consegue repeti-las. O proprietário preferiu não
  ter o flash a ter a rampa.
- **Proteção de tela**: com o `dreamx` desativado e ainda selecionado como proteção de tela, a TV passava a
  dormir depois do tempo limite de 10 minutos da proteção de tela. Selecionar a proteção de tela de relógio do
  launcher resolveu: `settings put secure screensaver_components com.gathin.tvhome/.ClockDream`.
- **Mimi mantido**: com `io.mimi.sdk.service` e `io.mimi.tvapp` desativados, o HBO Max perdeu de 33 a 46 % dos
  quadros em algumas sessões de reprodução (`dumpsys media.metrics`; a sincronização A/V por tunneling da
  MediaTek falhava no início, `DVB_DECCMD_AVSYNC`), com a CPU longe de ocupada. Depois que os dois foram
  reativados, ele reproduziu sem problemas nos dois dias seguintes. Um aparelho e um app, portanto não está
  provado, mas vale manter o Mimi se um app de streaming engasgar.
- **Segundo perfil**: um segundo perfil da Google TV é o usuário 10 do Android, com cerca de 70 pacotes; os
  correspondentes foram desativados com `pm disable-user --user 10`, que o `tools/disable.sh` e o `restore.sh`
  não cobrem.
- **Memória**: cerca de 920 a 960 MB disponíveis com o launcher, um complemento do Home Assistant e o YouTube
  rodando.

## Quarto aparelho: 65OLED818/12

Um Philips 65OLED818/12 (OLED, Itália) informa o mesmo modelo, placa e build. No Wi-Fi, sem sintonizador em
uso. Passou por debloat em 2026-11-24, em quatro lotes, com uma captura de tela depois de cada um e duas
reinicializações; ainda não foi usado por vários dias. O fim do `debloat.txt` lista o que foi diferente.

- **Início como no terceiro aparelho**: a rede Wi-Fi salva pertencia ao setupwraith, então ele e o launcherx
  continuaram ativados. O launcher entrou com
  `TV_HOST=<tv ip> STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh`, com
  `home_long_press_home` true e `stock_home_redirect` definido como `com.google.android.apps.tv.launcherx` em
  `launcher/app/src/main/res/values/config.xml`. Na inicialização, o launcherx aparece por um instante e passa
  para este launcher. O proprietário pressionou todos os botões do controle (Início curto e mantido,
  engrenagem, Apps, YouTube, Prime Video, Source, microfone) e todos funcionaram; uma tecla de volume mantida
  avança um passo, como nos outros aparelhos.
- **Início em toda vez que liga**: o Philips volta para a última fonte. Com `power_on_home_always` true e
  `HOME_KEY_SERVICE=1`, HDMI 2 seguido de suspensão e despertar voltou para este launcher.
- **Entrada do sintonizador DVB**: o `pm disable-user` a aceitou sem `TVINPUT_ALLOW`, e o firmware a reativou
  em toda inicialização. A demonstração de loja foi pulada pela verificação de driver de entrada do
  `tools/disable.sh`, como no terceiro aparelho.
- **Entradas**: HDMI 1 a 4, Component e Composite listadas no menu Inputs do launcher após as duas
  reinicializações.

## Quinto aparelho: 55OLED849/12

Um Philips 55OLED849/12 (OLED, França) se identifica como Philips Google TV TA5, com a mesma placa e build
(`UKN2.241117.001/3000669`, patch 2026-07-05). No Wi-Fi, com TV aberta assistida pelo sintonizador. Passou por
debloat em 2026-12-01, em seis lotes, com uma captura de tela depois de cada um e duas reinicializações a
frio; ainda não foi usado por vários dias. O fim do `debloat.txt` lista o que foi diferente.

- **Wi-Fi pertencente ao sistema**: `dumpsys wifi | grep -o 'cname=[^ ]*'` mostrava apenas
  `android.uid.system:1000`, então o setupwraith foi desativado primeiro, sozinho, enquanto o launcherx ainda
  era o Início, e o `launcher/build-and-install.sh` então assumiu o Início e desativou o launcherx. Nenhuma
  rede precisou ser esquecida. O Chromecast ficou desligado por escolha.
- **Sem assistente de teclas**: o launcher entrou sem `HOME_KEY_SERVICE`, então uma tecla de volume mantida
  continua com a rampa. O proprietário pressionou Início, Source, os botões de apps e uma tecla de volume
  mantida no controle real, e tudo funcionou.
- **Ligar**: após uma reinicialização a frio, a TV foi do FallbackHome para este launcher em cerca de 6 s e não
  abriu a TV ao vivo sozinha. Da espera, ela volta para a última fonte, TV ao vivo incluída; o proprietário
  manteve isso, então `power_on_home_always` continua desligado.
- **Configuração do launcher**, em `launcher/app/src/main/res/values/config.xml`: `live_tv_package`
  `org.droidtv.playtv`, que também é a primeira de quatro posições da dock, e `hidden_apps`
  `org.droidtv.demome`, `org.droidtv.eum` e `com.omni.ssutv.eu` (`/product/app/SSUTV`, finalidade não
  verificada; apenas oculto, continua ativado). `org.droidtv.channels` aparece como um bloco "Guide TV". O menu
  Inputs listou HDMI 1 a 4, Component, Composite e Live TV, e a Live TV abriu pela dock.
- **Proteção de tela**: o dreamx foi desativado depois de
  `settings put secure screensaver_components com.gathin.tvhome/.ClockDream`, como no terceiro aparelho.
- **Segundo perfil**: um segundo perfil da Google TV (usuário 10 do Android) existe neste aparelho e foi
  deixado como estava.
- **Fechando o ADB**: a Depuração sem fio estava ligada além da Depuração USB. Ela se desligou sozinha na
  primeira reinicialização, e o `tools/adb-closed.py <tv ip> <port>` informou a porta antiga dela fechada. Com
  a Depuração USB desligada, as autorizações revogadas e uma reinicialização pelas Configurações, a porta 5555
  ficou recusando conexões (`tools/adb-closed.py <tv ip>`).

## Sétimo aparelho: 65OLED718/12

Um Philips 65OLED718/12 (OLED, Espanha) informa o mesmo modelo, placa e build (`UKN2.241117.001/3000518`,
patch de segurança 2026-01-05, Philips SW TPM231WW_R.201.100.228.212). No Wi-Fi, sem sintonizador em uso, com
um console no HDMI 2. Passou por debloat em 2026-12-16, em cinco lotes, com uma captura de tela depois de cada
um e várias reinicializações a frio; todos os pacotes continuaram desativados em todas elas. Ainda não foi
usado por vários dias. O fim do `debloat.txt` lista o que foi diferente.

- **Início como no terceiro, quarto e sexto aparelhos**: o Chromecast foi mantido, então setupwraith e
  launcherx continuaram ativados (quatro das redes Wi-Fi salvas pertenciam ao setupwraith, a que estava em uso
  a `android.uid.system`). O launcher entrou com `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1`,
  `home_long_press_home` true, `stock_home_redirect` definido como launcherx e `volume_pauses_filter` true. O
  proprietário pressionou todos os botões do controle e todos funcionaram.
- **Dois perfis da Google TV são um só usuário do Android aqui**: escolher o segundo perfil no seletor do
  launcherx registra `Switch Account` e o `am get-current-user` continua 0, então a lista e o launcher valem
  para os dois perfis igualmente; só a conta Google muda. O usuário 10 separado do Android (tipo
  `com.android.tv.profile`, cerca de 73 pacotes de sistema) não é um perfil que alguém escolha, e foi deixado
  em paz. Depois que um perfil é escolhido, o launcherx abre o próprio início alguns segundos após a janela do
  seletor, o que a exceção de deep link do assistente de teclas (pensada para resultados do Assistente)
  interpretou como aberto de propósito, então a Google TV ficava na tela em vez de ser mandada de volta a este
  launcher. Isso foi relatado ao mantenedor como uma issue, em vez de alterado aqui.
- **O Chromecast sumiu dos celulares no mesmo dia, e não foi a lista**: a conta Google do proprietário estava no
  beta do Google Play services, e o beta 26.50.31, instalado sozinho naquela manhã, não tinha o módulo Cast
  para TV (`Unknown dynamite feature cast_tv_dynamite`). O receptor parava em
  `Attempting to connect to CastAuth gmscore module...` e nunca abria as portas 8008/8009. Com todos os pacotes
  da lista reativados, sem o assistente de teclas e sem DNS privado, ele falhava do mesmo jeito. Sair do beta e
  Play Store > Google Play services > Uninstall (apenas as atualizações, voltando para 25.22.34) trouxe o Cast
  de volta, e ele continuou funcionando com a lista inteira aplicada de novo. A entrada está em
  `docs/TROUBLESHOOTING.md`.
- **Não force a parada nem limpe o receptor do Cast enquanto investiga**: neste aparelho, as duas ações
  deixaram o `com.google.android.apps.mediashell` parado (`stopped=true`), e um pacote parado não recebe o
  broadcast de inicialização, então ele não voltou nem depois de reiniciar. Abrir a tela de configurações dele
  uma vez (`am start -n com.google.android.apps.mediashell/.settings.CastSettingsActivity`) resolveu isso.
- **Extras da Philips**: o `org.droidtv.m7opapp` foi desativado sem `TVINPUT_ALLOW`; o `org.droidtv.demome` foi
  pulado pela verificação de driver de entrada do `tools/disable.sh`, como nos outros aparelhos. A tela
  ambiente Aurora foi oculta com `hidden_apps` em vez de desativada (as notas do 50PUS8517 dizem que o xtv a
  tenta para sempre quando está desligada). O Philips Moments (fotos do celular por QR code ou PIN) foi
  desativado, e nada o tentou de novo em 30 s de log.
- **Proteção de tela**: definida como `com.gathin.tvhome/.ClockDream` antes de o dreamx ser desativado, como no
  terceiro aparelho.
- **Fechando o ADB**: não há Depuração sem fio neste aparelho. A porta 5555 continuou respondendo até a chave
  da Depuração USB ficar de fato desligada; depois disso e de uma reinicialização pelas Configurações, o
  `tools/adb-closed.py` a informou recusada.

## Reativar um app

Na TV: Settings > Apps > See all apps > Show system apps (ou "Disabled apps"), escolha o app, Enable.
Por ADB:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm enable --user 0 com.netflix.ninja'
```

Depois apague ou comente a linha dele no `debloat.txt`, para que uma execução posterior não o desative de novo.
Para desfazer a lista inteira:
`TV_HOST=<tv ip> tools/restore.sh examples/philips-google-tv-ta1/debloat.txt com.google.android.apps.tv.launcherx`.
