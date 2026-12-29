> Tradução para o português do Brasil de [examples/xvision-50xyu765/README.md](../../../../examples/xvision-50xyu765/README.md). Em caso de divergência, prevalece a página em inglês.

# X.Vision 50XYU765 (CVTE TP.MT9632.PC752, MediaTek m7332), Android 11: notas

Um aparelho no Irã, dois dias de uso normal, debloat e o launcher (tela inicial) de referência. Settings →
System Info mostra apenas "Production Model XYU Series", "Firmware Version 20221215_115723", Android 11,
4 núcleos e uma Mali-G52; `tools/tv.py --probe` informa fabricante `MAADIRAN`, dispositivo `m7332`, build
`m7332_eu-userdebug`. O menu de fábrica chama a placa de `TP.MT9632.PC752`. A mesma família de software CVTE de
`examples/sankey-smart-tv-hi3751v350/` e `examples/vision-2024vision43stv/`, em um chip MediaTek. A mesma placa
`m7332_eu`, com o Yandex TV em vez do launcher da própria CVTE e com uma sequência de teclas diferente para o
menu de fábrica, está em `docs/devices/tuvio-tq55ufgsv1.md`.

## Ativar o ADB

Não há tela de Opções do desenvolvedor (Developer options) nem um Build number (Número da versão) para
pressionar: os únicos apps de configurações são `com.cvte.settings` e `com.cvte.tv.setting`, e o
`com.android.settings` nem está instalado. O ADB fica no menu de fábrica da CVTE:

1. Mude primeiro para uma fonte (TV ou HDMI). O menu não abre a partir da tela inicial.
2. Pressione **MENU** e depois **1 1 4 7** rapidamente.
3. **DEBUG → ADB ENABLE → ON**, depois saia com Voltar. O cursor abre em **SHIPPING INIT**, uma redefinição de
   fábrica: não pressione OK ali. As linhas marcadas com `>>>` (SHIPPING INIT, AGING MODE, SW UPGRADE, BOARD
   INIT) são executadas na hora; as linhas marcadas com `--->` abrem um submenu. Não toque em nada além de DEBUG.

No aparelho testado, **ADB ENABLE já estava ON de fábrica**. `ro.adb.secure` está vazio neste build userdebug,
então a porta 5555 responde sem o aviso "Allow USB debugging?": qualquer pessoa na rede ganha um shell enquanto
ela estiver ligada. Desligue-a (**OFF**) no mesmo menu quando terminar e confira com
`tools/adb-closed.py <tv ip>`. Enquanto está ligada, `sys.usb.config` é `adb`, e em uma placa CVTE MediaTek
parecida (`docs/devices/mtek-mk32cs1nb.md`) os dispositivos USB não eram reconhecidos até ela ser desligada e o
aparelho ser desconectado da tomada uma vez.

Abrir o menu dessa forma não acionou um modo de fábrica: o menu de fontes, as entradas e o controle continuaram
funcionando durante várias reinicializações. Nunca inicie os pacotes de fábrica (`com.cvte.fac.menu`,
`com.cvte.factory.*`) via ADB.

## Coisas que este firmware não tem ou tem de outro jeito

- **A Play Store e o Play Services estavam desativados antes de qualquer mudança** (`enabled=3`, o estado
  desativado pelo usuário), e **voltaram a ficar ativados sozinhos na mesma noite**: nem esta lista nem o
  proprietário mexeram neles, e eles continuaram ativados durante os dois dias. Trate o estado deles como do
  firmware, não como parte da lista. O proprietário usa o Cafe Bazaar e o NetStore. Lojas instaladas por
  sideload precisam da permissão de instalação, e sem um app de Configurações do Android não há tela para isso:
  conceda via ADB, por exemplo
  `appops set com.farsitel.bazaar.tv REQUEST_INSTALL_PACKAGES allow`, depois `appops write-settings`.
- **Sem página de Informações do app e sem gerenciador de apps.** `APPLICATION_DETAILS_SETTINGS`,
  `MANAGE_APPLICATIONS_SETTINGS` e `MANAGE_UNKNOWN_APP_SOURCES` não resolvem para nada. A única forma de
  desinstalar pela TV é a grade Apps original, que é `com.stark.store`; é por isso que a lista mantém a loja
  por padrão.
- **Sem exFAT.** `/proc/filesystems` lista vfat, ntfs e ext4, e nada carrega exFAT; formate pendrives como FAT32
  ou NTFS.
- **Sem FallbackHome.** `com.cvte.tv.launcher.space` é a única atividade HOME, então continua ativado.
- **Dois intents de Início.** `ro.CVT_EN_COMMON_HOME_INTENT=1`: Início e a inicialização enviam `MAIN` + `HOME`
  + `COMMON_HOME`. `ro.CVT_EN_HOME_KEY_ENTER_TV=1`: Início pressionado enquanto uma tela inicial está à frente
  troca para a última fonte, então o primeiro toque de Início a partir da tela inicial cai na TV ao vivo e o
  segundo volta.
- **As entradas são registradas** no TvInputManager (HDMI 1-3 são `HW6`-`HW8`, AV `HW2`, os sintonizadores `HW0`
  e `HW1`), mas nada no aparelho trata a URI padrão de canal passthrough. As entradas só trocam pelo player TIF
  da CVTE:
  `am start -a com.cvte.intent.ACTION_TIF_PLAYER -n com.cvte.tv.api.impl/com.cvte.tv.api.vendor.common.base.tif.TvSupportActivity --ez tune true --ei sourceId N --es toActivity com.cvte.tv.setting.TvSettingActivity`,
  com N sendo o número depois de `/HW`: DTV 0, ATV 1, AV 2, HDMI 1-3 6, 7, 8 (todos conferidos com
  `dumpsys tv_input`).

## HDMI-CEC

O CEC vem desligado (`settings get global hdmi_control_enabled` é 0), embora a placa o tenha
(`ro.CVT_EN_CEC=1`). Ligado com `settings put global hdmi_control_enabled 1`, o serviço CEC do Android funciona
neste aparelho: um PlayStation 5 respondeu com seu nome, e o TvInputManager o listou como entrada filha da sua
porta (`com.mediatek.tvinput/.hdmi.HDMIInputService/HDMI100004`), que o menu suspenso de vidro Inputs do
launcher mostra como "PlayStation 5 · HDMI 1" com um ponto Connected. Com o `config.json` desta pasta, a pílula
Inputs abre o seletor da CVTE em vez disso (veja "Pílula Inputs" abaixo), então os nomes só aparecem onde o
menu suspenso é usado. O que foi visto no aparelho testado:

- **As portas correspondem aos rótulos.** O PS5 informou `1.0.0.0`, `2.0.0.0` e `3.0.0.0` nas tomadas rotuladas
  HDMI 1, 2 e 3, que são `HW6`, `HW7` e `HW8`.
- **Um cabo movido pode deixar a porta antiga.** Na tomada 3, o PS5 anunciou `3.0.0.0` apenas em
  `<Active Source>`, o que não atualiza a lista de dispositivos do Android, então o menu suspenso continuou
  com "HDMI 1" até uma nova varredura: `settings put global hdmi_control_enabled 0`, depois `1` (uma
  inicialização a frio faz o mesmo). Depois disso passou a mostrar "HDMI 3".
- **Despertar e espera são mais duas opções, ambas desligadas por padrão.** `hdmi_control_auto_wakeup_enabled`
  permite que um dispositivo desperte a TV: com ela ligada, o `<Text View On>` do PS5 chegou quando ele foi
  ligado. `hdmi_control_auto_device_off_enabled` faz a TV transmitir `<Standby>` quando é desligada; a TV o
  enviou, mas este PS5 continuou ligado. No despertar seguinte, a TV envia `<Request Active Source>`, e um PS5
  que ainda está ligado responde com `<Active Source>`, mas o aparelho permanece no Início: o tratador da própria
  CVTE não trocou de entrada, então escolha o PS5 em Inputs. Despertar a TV pelo PS5 também caiu no Início.
- **O controle remoto vai para o dispositivo.** Na entrada de um dispositivo CEC, a TV encaminha as teclas do
  controle como `<User Control Pressed>`; o PS5 as ignorou, então o controle parecia morto ali. Início não é
  encaminhado e volta ao Início; o próprio PS5 é comandado pelo controle dele.

## O launcher de referência

Instale-o deixando o launcher original intocado e com o assistente de Início ligado, depois envie o
`config.json` desta pasta:

```sh
TV_HOST=<tv ip> STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/xvision-50xyu765
```

- **Seletor de Início.** `set-home-activity` cobre apenas o `HOME` simples, então o primeiro toque em Início
  mostra o seletor do Android ("LauncherSpace4" ou "Home"). Escolha **Home**, depois **Always** (Sempre), no
  controle real: um OK injetado no seletor foi capturado pelo tratamento de teclas da CVTE e trocou para a TV ao
  vivo. Depois disso, os dois intents resolvem para o novo launcher, e a escolha sobreviveu a reinstalações e
  reinicializações.
- **Ao ligar.** O novo Início não é direct-boot-aware, então o aparelho ainda inicia no launcher original
  (#1201, #1448). O `stock_home_redirect` com `HOME_KEY_SERVICE=1` o redireciona: a tela inicial original
  aparece por alguns segundos, depois o novo launcher sobe, em toda reinicialização testada.
- **`key_filter` desligado.** Com o assistente de Início filtrando teclas, manter Volume + pressionado avançava
  um passo por pressionamento em vez de subir em rampa, a troca que `docs/devices/tcl-55p71b-g09-key-repeat.md`
  descreve. O `stock_home_redirect` funciona a partir de eventos de janela, não de filtragem de teclas, então o
  `config.json` define `key_filter` como false: o volume volta a subir em rampa (verificado no controle real) e
  o redirecionamento continuou funcionando depois de uma reinicialização. O preço são os remapeamentos de botões
  do assistente, de que este aparelho não precisa.
- **Pílula Inputs.** Sem um pacote de TV ao vivo definido, ela abre o seletor de fontes da própria CVTE
  (`source_panel_service`). O menu suspenso de vidro do launcher listaria as portas HDMI, mas suas linhas usam a
  URI de passthrough, à qual nada responde aqui (veja acima).
- **Blocos TV e Files.** `com.cvte.tv.setting` (TV ao vivo) e `com.android.documentsui` (o gerenciador de
  arquivos do Android) não têm entrada leanback, então `library_apps` os coloca na tela inicial, com
  `app_labels` e a arte `banner_tv` incluída. O bloco TV abre a última fonte; as teclas de canal do controle
  funcionam ali.
- `com.android.traceur` (System Tracing) aparece como um bloco e não consegue abrir sem as Opções do
  desenvolvedor, então `hidden_apps` o remove.

Capturas de tela funcionam na tela inicial original e no novo launcher; a TV ao vivo e o HDMI dão um quadro em
branco.
