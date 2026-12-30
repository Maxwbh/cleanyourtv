> Tradução para o português do Brasil de [docs/devices/jmgo-n1-air-k631cn.md](../../devices/jmgo-n1-air-k631cn.md). Em caso de divergência, prevalece a página em inglês.

# Projetor JMGO N1 Air (K631CN, LunaOS da China): `pm disable-user` é recusado, e a tela Início é reconcedida por um hook dentro do `system_server`

Duas sessões, 2026-11-19 e 2026-11-20. Dois dias de resultados, e é por isso que isto está registrado aqui
e não em `examples/`: o CONTRIBUTING pede alguns dias de convivência com uma lista. Há mais duas razões:
este firmware recusa todos os caminhos de desativação, então os pacotes abaixo estão **suspensos**, não
desativados, e `tools/restore.sh` não desfaz um pacote suspenso; como desfazer está nesta nota.

Esta é a build da China (LunaOS, `com.jmgo.launcher` como Início), não a build Google TV da mesma família
que [`examples/jmgo-n1s-4k-lonavla/`](../../../examples/jmgo-n1s-4k-lonavla/debloat.txt) e
[`examples/jmgo-n1s-holan/`](../../../examples/jmgo-n1s-holan/debloat.txt) cobrem, onde `pm disable-user`
funciona. Nenhum dos nomes de pacotes delas é seguro de copiar para este sem conferir: o launcher (tela
inicial), a loja de apps e a proteção de tela são todos diferentes.

## Identifique o aparelho

| Campo | Valor |
|---|---|
| Nome comercial | JMGO N1 Air 超亮版 (Ultra Bright Edition; 坚果 N1 Air na caixa), `ro.product.model` `K631CN` |
| Fabricante | `ro.product.manufacturer` e `ro.product.brand` são ambos o genérico `MediaTek`; dispositivo e placa `K631CN` |
| Android | 13 (SDK 33), `TP1A.220624.021.A1`, build do fabricante `LunaOS 1.1.31.9`, interface `7.6.4.032` |
| Fingerprint | `MediaTek/K631CN/K631CN:13/TP1A.220624.021.A1/1.1.31.9:userdebug/dev-keys` |
| Build | `ro.build.type=userdebug`, mas `ro.debuggable=0`: sem `adb root`, sem `su` |
| SoC e ABI | MediaTek, apenas `armeabi-v7a` (32 bits) |
| Memória | 2 GB de RAM / 64 GB, `ro.config.low_ram=false` |
| Tela | 1920x1080, densidade 320, sem override de `wm size` |
| Home | `com.jmgo.launcher` original, activity Home `com.jmgo.launcher/com.jmgo.os.home.HomeActivity` |
| ADB | `ro.adb.secure=0`: a porta 5555 aceita qualquer host da rede local sem o aviso Permitir |

## `pm disable-user` é recusado, `cmd package suspend` funciona

Todos os caminhos de desativação respondem sem mudar nada:

```text
pm disable-user --user 0 <package>       exit 1, silent, enabled stays 0
pm disable / cmd package disable         SecurityException: Shell cannot change component state for <pkg> to 2
pm disable-until-used                    SecurityException, same message, to 4
pm hide                                  SecurityException: neither user 2000 nor current process has MANAGE_USERS
```

O `pm disable-user` é o interessante: ele sai com 1 e não imprime absolutamente nada, nem mesmo o
`Warning! This command is illegal!` que os boxes waipu dão, então o código de saída é o único sinal. O
próprio `com.android.printspooler` do AOSP é recusado do mesmo jeito, e foi assim que a verificação
descartou um problema de permissão com os pacotes do fabricante.

`cmd package suspend --user 0 <package>` funciona, responde `new suspended state: true`, e o pacote não
roda de novo até ser retirado da suspensão; uma reinicialização manteve todos eles suspensos. O que um
pacote suspenso nesta build não pode fazer: abrir uma activity, iniciar um serviço em segundo plano ou
receber um broadcast. Isso é perto o bastante de desativado para o propósito, mas não é o mesmo estado:

- `pm list packages -d` continua vazio, porque o pacote ainda está `enabled=0`. Leia
  `dumpsys package <pkg> | grep suspended` em vez disso, ou o trabalho vai parecer não ter feito nada.
- `tools/restore.sh` envia `pm enable`, que não faz nada em um pacote suspenso. Desfaça pacote por pacote
  com `cmd package unsuspend --user 0 <pkg>`.
- Um pacote suspenso que o sistema fica tentando abrir faz aparecer a `SuspendedAppActivity`
  ("应用已暂停", app suspenso) em vez de ser pulado em silêncio. Aqui isso foi a proteção de tela, abaixo.

Suspensos e deixados suspensos nesta unidade, por escolha do proprietário:

```text
com.jmgo.spider          manufacturer telemetry, broadcast receivers only, no launcher activity
com.jmgo.miiot           Mi Home / IoT account link, never paired
com.jmgo.os.guide        first-run tips and tutorial cards
com.jmgo.music           preloaded media app, unused (VLC covers local playback)
com.jmgo.player          same
com.jmgo.browser         same
com.jmgo.os.gamecenter   game-centre recommendation rows
```

Mais dois foram suspensos durante a sessão e **colocados de volta**, ambos enquanto se lidava com a
proteção de tela (próxima seção): o próprio `com.jmgo.os.dream` e o `com.jmgo.imagebrowser4k`, o
visualizador de imagens do qual ela lê. Com a proteção de tela desligada pelas configurações abaixo, o
visualizador de imagens pode ser suspenso de novo; ele só foi restaurado porque a proteção de tela mostra
a `SuspendedAppActivity` sem ele.

Mantidos de propósito, porque o projetor ou o proprietário precisam: `com.jmgo.appstore` (a loja oficial,
o proprietário a queria), `com.jmgo.helpcenter`, `com.jmgo.update`, `com.jmgo.holacast.x` (transmissão,
casting), `com.softwinner.tvremoteserver`, `com.bajintech.assistant`, `com.jmgo.ai.voice`, os apps em uso
(`com.xiaodianshi.tv.yst`, `com.quark.yun.tv`, `org.videolan.vlc`, `com.limelight.unofficialA`,
`com.ugreen.tvnas`) e os pacotes dos quais a óptica e o controle remoto dependem: `com.jmgo.hippo`
(tratamento de teclas e brilho), `com.jmgo.autokeystone`, `com.jmgo.tofautofocus`,
`com.jmgo.autobrightness`, `com.jmgo.dewarping`, `com.jmgo.aieyeprotector`, `com.jmgo.a2dpsinkservice`,
`com.jmgo.remotecontrolota`, `com.jmgo.systemapi`, `com.jmgo.setting.x`, `com.jmgo.PackageInstaller`,
`com.jmgo.fallbackhome`, `com.jmgo.tv` (abre HDMI/AV e responde a HOME), `com.jmgo.inputmethod.pinyin`,
`com.jmgo.launcher` e todos os pacotes `com.mediatek.*` e `com.mstar.*`.

## A tela Início é reconcedida por um hook dentro do `system_server`

O launcher substituto instala e roda, `cmd package set-home-activity` responde `Success`, e
`resolve-activity` o indica. Um toque na tecla Início do controle e o launcher original volta para a
frente, com a tela Início preferida trocada de volta. Nada na camada de apps está fazendo isso:

- O `logcat` mostra o toque como `START ... cat=[HOME] cmp=com.jmgo.launcher/com.jmgo.os.home.HomeActivity
  from uid 0`: despachado pelo `system_server` a partir de uma preferência que ele mantém, então a
  preferência foi reescrita antes do despacho.
- `JmgoWmHook` roda dentro do `system_server`, não em `com.jmgo.launcher`. O toque registra
  `startHomeHook reason:startDockOrHome, fromHomeKey:true`, depois `findHomeComponent`, depois
  `setPreferHome packageName:com.jmgo.launcher`, e então inicia `com.jmgo.os.home.HomeActivity` e
  `com.jmgo.launcher/.home.standard.ui.MovieHomeActivity`.
- O `defaultLauncherPkg = com.jmgo.launcher` dentro dessa chamada está fixo no código do firmware. Não é
  uma propriedade nem uma configuração, então não pode ser mudado pelo shell.

O que foi tentado e não funcionou, para que a próxima pessoa não precise repetir:

| Tentativa | Resultado |
|---|---|
| Adicionar um serviço de acessibilidade que filtra teclas a `enabled_accessibility_services` | Reescrito em menos de um segundo; o `JmgoKeyAccessibilityService` do fabricante vigia a lista |
| `FLAG_REQUEST_FILTER_KEY_EVENTS` no novo serviço | O flag é aplicado (`flags=0x20`, `KeyboardInterceptor` aparece como ativado em `dumpsys accessibility`), mas `onKeyEvent` nunca é chamado, então o serviço nem está na cadeia de despacho |
| Suspender `com.jmgo.launcher` | A tecla Início abre a `SuspendedAppActivity`, não o substituto; e a abertura da tela Início pelo uid 0 passa por fora da suspensão, então o launcher original aparece mesmo assim |
| Desativar só a activity Home de `com.jmgo.launcher` | `Shell cannot change component state` |
| Gravar `settings global current_package_name` / `running_package_name` | Trocado de volta em segundos |
| `adb root` | Recusado, `ro.debuggable=0` e sem `su` |

Portanto, não há como *segurar* a tela Início nesta build sem perder o controle remoto: `com.jmgo.hippo` trata as
teclas e o brilho, então suspendê-lo leva o controle junto. O que funciona é não disputar a vaga da Home:

- Deixe `com.jmgo.launcher` ativado e faça um observador de janelas colocar o substituto de volta em vez
  de segurar a vaga da Home. O `config.xml` não consegue pedir esse observador: `stock_home_redirect` é o
  nome mais próximo, e ele compara a classe da activity da janela, não o pacote (o launcher o preenche a
  partir das activities `CATEGORY_HOME` do pacote indicado, o descompasso que o terceiro item registra);
  e `home_guard_package` é um nome que o launcher não lê em lugar nenhum (não há essa string no
  `config.xml`, nem essa chave em `Config.java`), então defini-lo não muda nada. O observador de onde vêm
  estes números é uma mudança no `HomeKeyService`: ele mesmo observa as janelas deste pacote e envia uma
  intent Home quando uma vem para a frente. Medido com essa mudança, 540 ms do toque até o substituto
  estar em foco, ainda em foco em cinco amostras três segundos depois, e ainda funcionando 71 s depois de
  uma reinicialização sem nenhum ADB envolvido.
- Aplique um debounce de cerca de 2 s ao observador, na mesma mudança: este firmware emite 2-3 eventos de
  janela por toque, e cada `openHome()` é uma abertura `NEW_TASK|RESET_TASK_IF_NEEDED` que entrega uma
  nova intent à `MainActivity` e repete a animação de "voltar ao primeiro bloco", o que parece a tela
  inicial tremendo. Registrado uma vez por toque depois do debounce.
- Mantenha `stock_home_redirect` **vazio**. Definido como `com.jmgo.launcher`, ele nunca corresponde: o
  redirecionamento coleta a activity `CATEGORY_HOME` `com.jmgo.os.home.HomeActivity`, enquanto a janela
  que de fato vem para a frente é `home.standard.ui.MovieHomeActivity`, iniciada pela ação privada
  `com.jmgo.os.action.movie.HOME`. Pior, isso faz o teste "a Home original ficou" dar verdadeiro depois de
  cada toque, então o launcher recorre a uma abertura direta do componente, que cai em uma tarefa padrão e
  tem a camada escondida pelo mesmo hook: o processo está vivo, a janela está invisível, e o pedido de
  foco responde `NOT_VISIBLE`.

## O que cada tecla do controle realmente envia

Registrado uma vez com `getevent -lt` no receptor BLE (`JMGO Controller`, 0508:0111) e de novo a partir de
`WindowManager: interceptKeyTq` para os mesmos toques, de modo que o keycode e a janela que ele abre são o
mesmo evento. Este controle não tem tecla de fonte de entrada; os equivalentes mais próximos são 设置
(configurações) e 菜单 (menu), e por isso são essas as duas medidas aqui:

| Tecla | Keycode | O que acontece |
|---|---|---|
| 桌面 (início) | 706, que a política reescreve para 3 (`KEYCODE_HOME`) | `HomeActivity` original, substituto de volta à frente 90 ms depois |
| 设置 (configurações) | 605 | `com.jmgo.setting.x` abre o painel dele sobre o launcher |
| 菜单 (menu) | 82 (`KEYCODE_MENU`) | o menu do próprio substituto, nada do lado do fabricante |
| 返回 (voltar) | 4 (`KEYCODE_BACK`) | nada, esta é uma activity raiz |

- 桌面 (início) não é `KEYCODE_HOME` na transmissão. O controle envia `BTN_8`, a política transforma isso
  no keycode 706 e só então em 3, então nada que observe HOME na camada de entrada chega a vê-lo. Isso
  basta para explicar por que um `input keyevent 3` injetado e um toque real se comportam de forma
  diferente nesta unidade.
- 设置 (configurações) é uma sobreposição, não uma activity: `input_focus` passa para
  `com.jmgo.setting.x` e volta, enquanto `com.gathin.tvhome.MainActivity` nunca é pausada, então o guarda
  não tem nada a corrigir. O próximo toque em 桌面 (início) a fecha: `input_cancel` na janela do painel no
  momento em que a tecla é consumida, depois o canal de entrada dela é descartado.
- Nenhuma delas interrompe mais nada: o processo do launcher manteve o mesmo pid em todos os toques, o
  serviço de acessibilidade continuou vinculado e nenhum `Force stopping` apareceu. O popup do 菜单 (menu)
  é do substituto; a `MainActivity` trata o `KEYCODE_MENU` ela mesma.

## A espera sobrevive; um desligamento completo, não

O menu de energia tem quatro entradas: 关机 (desligar), 重启 (reiniciar), 休眠 (espera) e 关闭光源 (fonte
de luz desligada). As duas entradas de espera nunca chegam ao Android; 关机 (desligar) é a única que quebra
o guarda:

| Ação | O que o Android vê | Guarda depois |
|---|---|---|
| 休眠 (espera) | nada: `mLastSleepTime=0`, `/proc/uptime` ininterrupto | ainda vinculado, launcher ainda à frente |
| 关闭光源 (fonte de luz desligada) | nada, mesmas leituras | ainda vinculado |
| 重启 (reiniciar) | uma inicialização completa | volta a vincular durante a inicialização, launcher à frente em 44 s |
| 关机 (desligar) | desligamento e depois uma inicialização a frio | **permanece desvinculado** |

Medido com o controle: dois minutos em 休眠 (espera), despertado, o launcher substituto ainda estava à
frente, sem nenhum ADB envolvido; 关闭光源 (fonte de luz desligada) se comporta igual, motor de luz
desligado e Android intocado. O caso do desligamento quebra em dois passos.

### 1. O limpador de processos do fabricante para o launcher na saída

Durante o desligamento, `com.jmgo.hippo` roda `StrKillProcessUtils.clearBackagroundApplication`, que
força a parada do app em primeiro plano:

```text
23:11:55.158  Force stopping com.gathin.tvhome : from pid 1532
23:11:55.456  am_proc_start {GuardRevival}          <- the process is started again immediately
23:11:57.446  STR start off
```

A lista de exceções dele são 32 nomes `com.jmgo.*` fixos no código, mais tudo que responda `isSystemApp` ou
`isSystemUpdateApp`. Um launcher de terceiros não é nenhum dos dois, então é parado. O reinício em 298 ms
não ajuda; o estrago está no próximo passo, não no fato de o processo ter sumido.

### 2. O AMS não relê a lista depois de um force-stop

Os serviços realmente em uso ficam em uma lista dentro do `AccessibilityManagerService`, preenchida uma
vez na inicialização a partir de `enabled_accessibility_services`. O force-stop do pacote remove a entrada
dele dessa lista. O valor nas Configurações continua lá, mas este firmware desligou a notificação que
faria o AMS lê-lo de novo:

```text
23:35:45.148  SettingsProvider: mutateSecureSetting disable modify enabled_accessibility_services
```

Então tudo isto deixa o AMS inalterado: gravar o valor de novo, apagá-lo, alternar `accessibility_enabled`
0 → 1, `cmd accessibility` e desativar e reativar o componente. O componente é vinculado de novo contra a
mesma lista desatualizada; nada a relê.

Duas coisas trazem o guarda de volta, e ambas funcionam porque provocam uma releitura em vez de um novo
vínculo:

- uma reinicialização (o AMS lê a lista ao subir), e
- reinstalar o APK (`PACKAGE_REPLACED` é o único evento de pacote que este AMS leva em conta).

Regra prática para esta unidade: use 休眠 (espera) ou 关闭光源 (fonte de luz desligada) para a espera do
dia a dia. Se 关机 (desligar) for pressionado por engano, um 重启 (reiniciar) traz o launcher de volta em
cerca de 40 s; nada mais curto faz isso.

Uma inicialização a frio depois de 重启 (reiniciar), com o launcher substituto e o guarda no lugar, caiu no
substituto cinco vezes em cinco, guarda vinculado em 44 s. A inicialização depois de 关机 (desligar) não é
uma inicialização diferente: o guarda já estava desvinculado antes de ela começar, e é por isso que nada se
recupera na subida.

## Proteção de tela: a propaganda em tela cheia do fabricante

A proteção de tela é `com.jmgo.os.dream/com.jmgo.os.dream.core.service.JGDreamService` e, nesta build, ela
reproduz uma propaganda de filme em tela cheia assim que entra. Suspendê-la é a correção errada aqui: o
sistema ainda tenta abri-la e mostra a `SuspendedAppActivity` sobre a tela inicial. Desligá-la onde o
firmware espera ser informado basta:

```sh
settings put secure screensaver_enabled 0
settings put secure screensaver_activate_on_sleep 0
settings put secure screensaver_activate_on_dock 0
```

As três estavam em `1`. Com elas em `0`, `mShowingDream` fica `false` e o painel entra em espera no
`screen_off_timeout` (180 s aqui), do qual uma tecla do controle desperta. O pacote do fabricante continua
instalado e ativado, então nada mais que mexa nele quebra.

## A tela se move nos apps, não só na tela inicial

Um deslocamento para cima e para baixo de alguns pixels, visível na tela inicial e dentro dos apps, em uma
unidade que não fazia isso antes da sessão. Vale registrar porque a causa não era a óbvia.

Comparações de `screencap` voltaram idênticas quadro a quadro (0 px em 10 quadros, e a camada da tela
inicial não produziu nenhum quadro em 6 s), então a composição do Android não está se movendo: o
deslocamento acontece depois dela, na geometria da projeção, e uma captura de tela não consegue
mostrá-lo; é preciso uma câmera de celular.

O que move a geometria é o `com.jmgo.autokeystone`, e especificamente o
`com.jmgo.autokeystone.tof.TofRealTimeKeystone`, que mantém o giroscópio a 50 Hz
(`samplingPeriod=20000us`) e ajusta a correção trapezoidal em malha fechada, tendo o eixo vertical como
principal. Isso por si só é normal e não causa deslocamento. O que não era normal: `dumpsys sensorservice`
mostrou o mesmo giroscópio registrado várias e várias vezes em 30 segundos, por quatro pids diferentes, um
deles a página de fábrica abaixo. Duas fontes de dados de orientação guiando uma só geometria significam
que ela é corrigida para lá e para cá, que é como o deslocamento se parecia.

Deixar o `com.jmgo.autokeystone` recarregar uma vez resolveu (o proprietário desligou e ligou a opção
"实时梯形校正" (correção trapezoidal em tempo real) do próprio projetor), e depois disso o recurso pode
ficar ligado sem o deslocamento voltar.
Conferido depois: um processo `com.jmgo.autokeystone`, uma conexão `TofRealTimeKeystone` em
`dumpsys sensorservice`. Também conferido no caminho e descartado: `dynamic_black_enabled=0`,
`smart_illuminate_enabled=0`, `picture_pixel_shift=0`, brilho automático desligado
(`screen_brightness_mode=0`), o modo de exibição inalterado (`mActiveModeId=2`) e a leitura de distância do
TOF estável em `3689` entre as amostras, então o motor de autofoco não estava oscilando.

Duas armadilhas no caminho:

- **Não inicie `com.jmgo.autokeystone/.tof.ui.MainActivity` pelo ADB.** É a página de calibração de fábrica
  (ela compartilha o registro do `TofRealTimeKeystone`) e traz "正面零位校准" (calibração de zero frontal) e
  "复位光机顶点" (redefinir os pontos de canto do motor óptico), que sobrescrevem a calibração óptica.
  Esta sessão a abriu por engano, não apertou nada e saiu; o deslocamento acima veio em seguida. Nada
  neste repositório precisa dessa página.
- `settings get system jmgo_low_latency_before` guarda `{"keystone_realtime":1,...}`: entrar no modo
  jogo/baixa latência grava a correção trapezoidal em tempo real de volta como **ligada**, então depois de
  um jogo a opção do projetor precisa ser conferida de novo.

`am force-stop` e `cmd package suspend` não param este pacote (ele roda sob o uid de sistema compartilhado
e volta em dez segundos), então não recorra a eles.

## Outros comportamentos do firmware

- O fabricante vincula um serviço de acessibilidade por meio do broadcast privado
  `action.jmgo.request.accessibility.service`, com o componente no extra `compontentNameStr` (o erro de
  grafia é deles) e o próprio uid como remetente. O `JmgoKeyAccessibilityService` do `com.jmgo.hippo` é o
  dono do canal em uma unidade original.
- A grade de apps estava vazia com o launcher de referência porque os apps do projetor só registram
  `CATEGORY_LAUNCHER`, não `CATEGORY_LEANBACK_LAUNCHER`: existem oito entradas leanback, quatro no dock,
  uma é o próprio launcher, e as demais estavam ocultas. `library_apps` no `config.xml` é o que traz a
  loja de apps, o cliente de NAS, o app de transmissão e o gerenciador de arquivos. Um app do dock que não
  seja uma entrada leanback também precisa estar em `library_apps`, ou a célula dele no dock fica vazia.
- `rows_below_dock=0` significa "nenhuma fileira de grade abaixo do dock", não "dock embaixo com a grade
  acima": os blocos extras são posicionados fora da tela. Com uma grade, mantenha em 1 ou mais.

## O que não foi verificado

- Vários dias de uso, e se algum pacote suspenso faz falta: isto cobre duas sessões, não os dias que o
  CONTRIBUTING pede.
- As teclas de voz e volume do controle, que não foram pressionadas. As teclas de configurações e menu
  estão na tabela de teclas acima; este controle não tem tecla de fonte de entrada, então não há o que
  pressionar para ela nesta unidade.

## ADB

**Desligue de novo as duas opções de depuração nas Configurações do próprio projetor quando a sessão
terminar**: com `ro.adb.secure=0` e `persist.adb.tcp.port=5555`, qualquer coisa na rede local que alcance a
porta 5555 ganha um shell sem nenhum aviso. Ambas ficaram ligadas durante toda esta sessão, que foi como a
nota foi feita.
`tools/venv/bin/python -I tools/adb-closed.py <tv ip>` é a verificação de que a porta está fechada, e não
apenas de que a opção está desligada.
