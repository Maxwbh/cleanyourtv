> Tradução para o português do Brasil de [examples/sony-bravia-4k-ur3/README.md](../../../../examples/sony-bravia-4k-ur3/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA 4K UR3: notas

A lista é o [`debloat.txt`](../../../../examples/sony-bravia-4k-ur3/debloat.txt); o cabeçalho dela nomeia todas as unidades em que foi aplicada. Esta
página reúne notas que não cabem no cabeçalho de uma lista.

## Nona unidade: KD-55XH9505 (XH95 2020, UE)

`BRAVIA_UR3_EU-user 10 QTG3.200305.006.S63 661521` (um build mais antigo que o das outras unidades), MediaTek
mt5893, somente 32 bits (`armeabi-v7a`), 2,3 GB de RAM com 100 MB de swap zram. A interface roda em 1920x1080 e
densidade 320 (960x540 dp) no painel 4K. Observado entre 2026-11-27 e 2026-12-11, com um launcher (tela inicial)
compilado a partir de `launcher/` mais mudanças do próprio dono, no controle de voz Bluetooth original
("SONY TV VRC 001"). Cada nota diz como foi verificada: com o controle de verdade, a partir da saída do `logcat`
ou do `dumpsys`, ou apenas com teclas injetadas por ADB.

### Teclas do controle: quais um aplicativo pode capturar

`dumpsys window policy` lista as teclas globais que este build envia a um receiver fixo, seja qual for o
aplicativo na frente:

| Tecla | Vai para |
|---|---|
| TV | `com.youview.poa` (Freeview Play), `GlobalKeyReceiver` |
| Input | `com.sony.dtv.tvx`, `InputKeyReceiver` |
| REC LIST (`KEYCODE_TV_CONTENTS_MENU`), HDMI 1 a 4 | `com.sony.dtv.tvx`, `GlobalKeyReceiver` |
| Help | aplicativo de suporte ao cliente da Sony |
| `KEYCODE_BUTTON_2` a `16` | vários receivers da Sony (serviço do fabricante, menu Bravia Sync, demonstração, PS Now e outros) |

A tecla Guide não está nessa tabela, mas `dumpsys activity broadcasts history` mostra cada toque chegando como
`android.intent.action.GLOBAL_BUTTON` com `KEYCODE_GUIDE` no `com.youview.poa`, que abre a tela do próprio
YouView. Não se encontrou qual arquivo faz esse mapeamento: os overlays em `/product/overlay` não podem ser lidos
sem root. Netflix e Google Play abrem seus aplicativos pelo nome (`com.netflix.action.NETFLIX_KEY_START`, a
`TvMainActivity` da Play Store), e i+ e EXIT chegam como teclas comuns ao aplicativo na frente, então nenhuma delas
pode ser tomada. O `sendevent` é recusado sem root, então a entrada crua também não pode ser forjada.

REC LIST é a exceção. Pressionada no Início ou em um aplicativo, o aplicativo de TV a atende com um intent
implícito `com.sony.dtv.intent.action.RECORDED_LIST` (registrado pelo `ActivityTaskManager` como
`START u0 {act=com.sony.dtv.intent.action.RECORDED_LIST ...} from uid` do `com.sony.dtv.tvx`). Qualquer aplicativo
instalado pode declarar essa ação e receber cada toque, sem filtro de teclas de acessibilidade. Isso foi verificado
com o controle de verdade. Duas coisas aprendidas ao fazer isso:

- Uma activity que o atende faz um aplicativo de vídeo em tela cheia (aqui o SmartTube) cair em picture-in-picture,
  porque iniciar uma activity por cima dele conta como sair. Ler a linha `START` no `logcat` e desenhar uma
  sobreposição de acessibilidade, em vez disso, evitou o problema.
- Com o `com.sony.dtv.recapp` desativado e nada atendendo o intent, o aplicativo de TV mostra um aviso "Feature not
  available" a cada toque. Configurações > Apps > TV > Notificações desligadas deixa o `com.sony.dtv.tvx` como
  `importance=NONE` em `dumpsys notification`. Isso custa a notificação "Device guide" dele. Não se confirmou,
  isoladamente, se o aviso então para.
- Em uma entrada HDMI, o aplicativo de TV não envia o intent. Ele registra
  `Tvx-TvPlayer: Receive global key event: code=KEYCODE_TV_CONTENTS_MENU`, passa a tecla ao dispositivo HDMI por
  CEC (`shouldSendTitleListKeyForWatchingCec() ret = true`) e se traz para a frente. Um aplicativo que precise do
  REC LIST ali tem de ler essa linha.

Com o `com.youview.poa` desativado, uma Guide injetada no Início chegou ao launcher. Não foi verificado com o
controle de verdade se Guide e TV fazem então alguma coisa dentro de outros aplicativos.

Qualquer serviço de acessibilidade que filtre eventos de teclas faz uma tecla mantida chegar uma vez: o volume
mantido anda um passo por toque enquanto um está vinculado, como o
[TROUBLESHOOTING.md](../../TROUBLESHOOTING.md) descreve para outros aparelhos. Confirmado aqui com o controle
de verdade. Teclas injetadas com `adb shell input` pulam os filtros de acessibilidade, então só o controle de
verdade mostra isso.

### Picture-in-picture

- `am stack resize <stack id> <left> <top> <right> <bottom>` move ou redimensiona a pilha fixada (separada por
  espaços; vírgulas dão `NumberFormatException`). Uma nova janela PiP sempre abre primeiro no canto inferior
  direito (cerca de `1366 777 1808 1026`). Estacionada fora da tela (borda esquerda em 1930 ou mais), o vídeo
  mantém o som sem imagem.
- O próprio fechar do SystemUI deixa o som do SmartTube tocando. Pausar antes pela sessão de mídia do aplicativo
  o interrompe. Ler as sessões de outros aplicativos exige um ouvinte de notificações, que o shell pode conceder
  com `cmd notification allow_listener <package>/<service>`. SmartTube, Stremio e Spotify publicam sessões que
  informam posição e duração e aceitam seek-to.
- `AccessibilityWindowInfo.isInPictureInPictureMode()` encontra a janela sobre o Início e sobre aplicativos, mas
  não sobre uma entrada HDMI, nem enquanto está estacionada fora da tela. Nos dois casos,
  `dumpsys activity activities | grep -c mWindowingMode=pinned` ainda a contava, enquanto
  `am stack list | grep -c mWindowingMode=pinned` respondia 0.
- Em uma entrada HDMI, `dumpsys media_session` nomeia o `com.sony.dtv.tvx` como a sessão do botão de mídia, então
  uma tecla genérica de reproduzir ou pausar (e `media dispatch play`) vai para o aplicativo de TV, não para o
  aplicativo em PiP. O `cmd media_session` não tem comando de shell neste build.
- **O PiP não sobrevive a uma entrada HDMI.** Com o SmartTube reproduzindo em PiP, mudar para um PS5 no HDMI o
  pausou e deixou a janela invisível (`isVisible=false mHasSurface=false`), com
  `[J]TVRemoteServiceAgent: [ANDROID_PIP] pipClosedHandleThread` no `logcat`. Fixá-la de novo com
  `am stack move-top-activity-to-pinned-stack` foi desfeito em milissegundos por
  `com.sony.dtv.pipmonitor.PipMonitor$1.onActivityUnpinned`, seguido de `TV_MtkTvConfig: Enter setPipMode:false`.
  O PipMonitor é parte do `com.sony.dtv.sonysystemservice` (persistente, sem componente próprio), que a lista
  mantém, então isso não foi levado adiante. Essa refixação forçada também deixou a tela preta, com o foco das
  teclas em uma janela do SmartTube não desenhada. Início e depois `am force-stop` do SmartTube trouxeram a TV de
  volta. Não tente isso em um aparelho que alguém está usando.
- Iniciar um vídeo no Início enquanto o SmartTube reproduzia em PiP pausou o SmartTube e perdeu a janela PiP.

### Espera

- A tecla liga/desliga do controle entrega `ACTION_SCREEN_OFF` e `ACTION_SCREEN_ON` a um receiver que um
  aplicativo registra em tempo de execução. O `com.sony.dtv.sonysystemservice` também envia
  `com.sony.dtv.intent.action.SCREEN_ON`, depois do que o `AudioOutputService` registra
  `SCREEN_ON Detected -> Change speakers`.
- Um vídeo deixado em PiP continua reproduzindo enquanto a TV está em espera. Pausar a sessão de mídia dele em
  `ACTION_SCREEN_OFF` o parou (verificado pelo dono).
- A activity do Início continua retomada durante a espera: `dumpsys activity activities` mostrava o launcher como
  `mResumedActivity` ao longo do desligar e ligar. Um launcher com vídeo ou música próprios precisa parar isso por
  conta própria em `ACTION_SCREEN_OFF`. Aqui, reiniciar um papel de parede em vídeo na mesma activity depois de
  despertar o deixava congelado; recriar a activity em `ACTION_SCREEN_ON` foi o contorno tentado (ainda não
  confirmado ao longo de muitos dias).
- Quando o sistema matou o launcher por memória, o serviço de acessibilidade dele continuou em
  `enabled_accessibility_services`, mas `dumpsys accessibility` mostrava `Bound services:{}`. Apagar e gravar essa
  configuração de novo o vinculou. Uma reinstalação ou `am force-stop` também o deixa sem vínculo.

### Vídeo e som

- Um clipe 4K 60 fps HEVC em um `SurfaceView` (o plano de vídeo) reproduz suavemente. O mesmo clipe em um
  `TextureView` renderizou 212 quadros em 15 s (cerca de 14 fps), com 54% de quadros com engasgo em
  `dumpsys gfxinfo`.
- Quando um vídeo começa a reproduzir, o som que um aplicativo já está tocando corta por cerca de 0,15 s e volta
  cerca de 10 dB mais alto. Medido na própria música do launcher quando o próprio vídeo dele começava, com um
  microfone na sala e os horários do `logcat` alinhados em várias execuções. Iniciar a música depois do vídeo
  evitou isso. Outros aplicativos não foram medidos.
- Um aplicativo pausado pode reter um decodificador: o Stremio em segundo plano segurava o
  `OMX.dolby.vision.dvhe.st.decoder` (`dumpsys media.resource_manager`), e o `MediaPlayer` de outro aplicativo
  então falhava em todos os clipes com `(1/-2147479552)` até o Stremio ser fechado.

### ADB e ferramentas

- O `pm install` de um APK em `/sdcard` é recusado pelo SELinux
  (`avc: denied { read } ... tcontext=u:object_r:sdcardfs:s0`,
  "Consider using a file under /data/local/tmp/"). Copie-o para `/data/local/tmp` primeiro.
- Um aplicativo que adicionou a permissão `INTERNET` em uma atualização recebia
  `SocketException: socket failed: EPERM` em todos os sockets até a TV ser reiniciada.
- O `screencap` devolve um arquivo vazio enquanto uma entrada HDMI está na tela (39 de 40 capturas tinham 0 byte),
  e uma vez enquanto o diálogo "Allow USB debugging?" estava aberto.
- O `uiautomator dump` falha com `ERROR: could not get idle state.` enquanto algo na tela está animando.
- O `screenrecord --size 960x540` funciona, e foi usado para percorrer transições quadro a quadro.

### Soundbar em eARC

Com uma soundbar eARC no HDMI 3, `hdmi_control_auto_device_off_enabled` e `hdmi_system_audio_control_enabled`
são 1, e o `dumpsys hdmi_control` mostrava a TV transmitindo `<Standby>` em cada desligamento. A soundbar não
desligava junto com a TV; nada na lista estava envolvido (nenhum pacote de CEC, HDMI ou áudio está nela). Depois de
desconectar a soundbar da energia por 30 s, reencaixar o cabo HDMI e definir a entrada da soundbar como HDMI ARC,
ela passou a desligar. Não se registrou qual das três coisas resolveu.
