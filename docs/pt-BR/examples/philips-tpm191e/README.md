> Tradução para o português do Brasil de [examples/philips-tpm191e/README.md](../../../../examples/philips-tpm191e/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips TPM191E: notas do aparelho e outros estados de unidades observados

Verificado em uma Philips 50PUS8505, TP Vision TPM191E (`PH9M_EA_5599`), Android TV 12 / API 31, firmware `STT2.230526.001`. Ela compartilha a plataforma e a família de firmware do [`debloat.txt`](../../../../examples/philips-tpm191e/debloat.txt) já existente nesta pasta, mas este não foi um teste dessa lista completa.

## O que foi verificado

- Foi desativado um subconjunto de 13 pacotes da lista existente, escolhido pelo dono: análises da Philips, registro de uso, pacotes de demonstração e de promoção/loja; os pré-carregados Sticker e Fitness Buddy; e os pacotes do Google de feedback/somente de configuração. Nada foi desinstalado.
- Após uma reinicialização, todos os 13 pacotes selecionados continuaram desativados.
- O launcher (tela inicial) do repositório foi instalado e depois o launcher original foi desativado. A tela Início resolveu para `com.gathin.tvhome/.MainActivity` após a instalação e estava em foco durante as verificações de navegação.
- Os botões Sources e Settings do controle físico continuaram abrindo os menus internos da Philips. O menu de Entradas do launcher informou HDMI e YPbPr, com a TV ao vivo configurada como `org.droidtv.playtv`; nenhuma entrada AV separada foi informada.

Este é um relato de uma única sessão, não um teste de debloat de vários dias. O `debloat.txt` completo não foi aplicado a este modelo. Reprodução em apps de streaming, reprodução de TV aberta/HDMI, reprodução por pendrive USB, remapeamento de atalhos de apps e repetição do volume com tecla mantida pressionada não foram validados aqui. Mantenha as escolhas de pacotes da lista existente comentadas, a menos que correspondam ao seu próprio uso.

## Philips 55OLED854/12: notas de uma única sessão

Verificado em uma Philips 55OLED854/12 (OLED, Polônia), mesma placa TP Vision TPM191E e mesmo firmware da
unidade principal acima (`STT2.230526.001`). Os detalhes e os nomes dos pacotes estão na nota "Fourth unit" do
`debloat.txt`; esta seção cobre o lado do launcher.

- O launcher do repositório foi instalado e depois o launcher original foi desativado, na mesma ordem da unidade
  50PUS8505. A tela Início resolveu para `com.gathin.tvhome/.MainActivity` e continuou em foco ali.
- A gaveta Sources (pílula de Entradas) listou USB, Network, uma unidade de gravação conectada, um Switch na
  HDMI 1, um Xbox na HDMI 2, HDMI 3, HDMI 4 e YPbPr, cada um nomeado corretamente pelo HDMI-CEC quando um
  dispositivo informava um nome. `org.droidtv.eum` foi desativado por pouco tempo e depois reativado ao ler as
  notas do philips-50pus8517, sem testar a gaveta enquanto ele estava desligado — então esta unidade confirma que a
  gaveta funciona com o `eum` ativado, não que desativá-lo de fato a quebre aqui também; essa parte da
  descoberta da outra placa foi aceita com base na confiança, a mesma cautela aplicada a `nettvbrowser`,
  `menudataapp` e `nettvregistration` (veja o `debloat.txt`).
- O botão Settings do controle parou de responder quando o launcher original foi desativado, a mesma
  categoria de problema da TCL G09 em `docs/TROUBLESHOOTING.md`. Descoberto com `adb shell
  getevent -lt` enquanto o botão era pressionado: este controle envia `KEY_OPTION` sem `MSC_SCAN`, então
  o framework informa
  diretamente o scancode 357. Mapeá-lo com `settings_key_scancodes` do `config.xml` e
  `-HomeKeyService` consertou o botão, mas ativar a filtragem de teclas do `HomeKeyService` quebrou a repetição de
  Volume +/− com tecla mantida, a mesma troca descrita nas notas da TCL G09. O dono escolheu manter a
  repetição do volume, então esta unidade fica com `key_filter` false: o botão Settings não faz nada, e
  as Configurações são acessadas pelo botão na tela do próprio launcher.
- `app_library` e `library_button` foram usados para reduzir a tela inicial aos apps escolhidos pelo dono (4 no
  dock + 4 na grade), com todo o resto (incluindo o bloco da própria Play Store e o bloco "How-to videos" do
  `org.droidtv.eum`) movido para a tela da biblioteca em vez de `hidden_apps` removê-los
  de vez. Nota para quem tentar o mesmo: `app_library`/`library_apps` apenas *adicionam* apps
  que de outra forma não apareceriam (apps comuns que não são de TV); eles não ocultam nada. Ocultar um
  bloco já visível da grade principal ainda exige `hidden_apps`.
- A proteção de tela OLED (veja o `debloat.txt`) apareceu mais de uma vez durante a sessão, cada vez
  após alguns minutos de capturas de tela feitas um passo de cada vez, e não por ociosidade real; é
  manutenção real do OLED, não algo provocado pelo debloat nem pelo launcher.
- Uma reinicialização do zero foi feita uma vez, antes da instalação do launcher, para confirmar a persistência
  da lista de debloat e fazer a verificação do log em ociosidade; o launcher, o mapeamento do botão Settings e o
  `com.google.android.tvrecommendations` (desativado depois que o launcher assumiu a tela Início) ainda não passaram
  por uma reinicialização nesta unidade.

## Philips 65OLED804/12: notas após três dias

Verificado em uma Philips 65OLED804/12 (OLED, 2019, Alemanha), mesma placa e mesmo firmware Android 12 da unidade
principal (`STT2.230526.001`); ela saiu de fábrica com Android TV 9. Os detalhes dos pacotes estão na nota "Fifth
unit" do `debloat.txt`; esta seção cobre o lado do launcher.

- O script de instalação rodou até o fim: início a frio em cerca de 1,3 s, sem o timeout de primeira inicialização que
  a lista da 75PUS8505 descreve. Com
  o launcher original ainda ativado, a tela Início ficou com ele (o filtro HOME dele tem prioridade 2, como a
  lista da 75PUS8505 explica); o novo launcher assumiu a tela Início no momento em que o original foi desativado. A tecla
  Início a partir da TV ao vivo então caiu em `com.gathin.tvhome/.MainActivity` (`mFocusedApp`).
- config.xml como na 65PUS9435: `live_tv_package` `org.droidtv.playtv`; `hidden_apps`
  `org.droidtv.playtv`, `org.droidtv.demome`, `org.droidtv.eum`, `org.droidtv.channels`,
  `com.vewd.core.browserui`.
- O menu de Entradas listou HDMI 1 a 4, YPbPr e TV ao vivo, com o nome HDMI-CEC de um sistema de home cinema na
  HDMI 1. O som vai por HDMI ARC para esse sistema; pressionamentos únicos de Volume +/− chegam a ele com ou sem
  o assistente de teclas.
- Um pressionamento longo de Início não fazia nada com o controle lento de terceiros desta casa, até que
  `home_long_press_home` foi definido e o launcher reinstalado com `-HomeKeyService`. A causa e as
  linhas de log estão em `docs/TROUBLESHOOTING.md`. Isso foi notado primeiro depois que um player de Blu-ray acordou a TV por
  HDMI-CEC e a TV ligou nessa entrada; acabou sendo coincidência, já que o mesmo pressionamento longo
  também falhava a partir da TV ao vivo.
- Tudo o que está acima sobreviveu a três reinicializações, uma delas a frio; a TV volta na TV ao vivo
  depois de ligada, como o firmware faz sozinho, e a tecla Início a partir dali abre o launcher.

## Outra unidade 65OLED804/12: apenas o estado inicial

Em 25 de outubro de 2026, uma outra TV Philips informou `65OLED804/12` como nome de dispositivo do Android. As propriedades do sistema identificam a plataforma como TPM191E / `PH9M_EA_5599`, MediaTek MT5887, Android TV 12 / API 31, fingerprint `Philips/PH9M_EA_5599/PH9M_EA_5599:12/STT2.230526.001/4215:user/release-keys`, correspondente ao firmware acima.

Na observação, a tela Início ainda resolvia para o `com.google.android.tvlauncher/.MainActivity` original. Os pacotes Freeview/TP Vision citados acima estavam desativados. `com.google.android.youtube.tvmusic` também estava desativado, mas o histórico dessa desativação não foi determinado. Nenhum pacote adicional tinha sido desativado para limpeza, e a lista de debloat compartilhada não foi aplicada a esta unidade. Esta é uma observação do estado inicial, não um teste de debloat ou de launcher.

## Philips 50PUS7354: notas de uma única sessão

Verificado em uma Philips 50PUS7354 (LED, 2019, França, em Wi-Fi), mesma placa TP Vision TPM191E e mesmo firmware da
unidade principal (`STT2.230526.001`), com o controle Philips original. Os detalhes dos pacotes estão na nota "Sixth
unit" do `debloat.txt`; esta seção cobre o lado do launcher. Uma sessão com duas reinicializações, não um teste de vários dias.

- `launcher/build-and-install.sh` rodou até o fim sozinho: início a frio em 1,7 s, e a tela Início passou para
  `com.gathin.tvhome/.MainActivity` depois que o launcher original foi desativado (`mFocusedApp`).
- O menu de Entradas listou HDMI 1 / MHL, HDMI 2 a 4 (um computador na HDMI 3 pelo nome HDMI-CEC, marcado como conectado),
  YPbPr e TV ao vivo, com `live_tv_package` `org.droidtv.playtv`. A TV ao vivo abriu por ali, e a tela inicial voltou
  opaca sobre a imagem.
- Os botões SOURCES e Settings do controle continuaram funcionando com o launcher original desativado: SOURCES abre
  a gaveta de fontes do `org.droidtv.channels`, o botão Settings o `org.droidtv.philipstvdrawer`. Então este controle não
  precisou do `settings_key_scancodes` 357 da quarta unidade.
- Os botões Netflix e Rakuten TV do controle não faziam nada quando a Netflix estava desativada (o Rakuten TV não está instalado
  nesta unidade). Netflix é a tecla Linux 632 (`KEY_ONSCREEN_KEYBOARD` em `getevent -lt`); o `KeyInputMgrSvc` registra
  `Netflix key=632` e a entrega ao `NetflixLaunchService`. Rakuten TV é 779 (`GlobalKeyRcv`:
  `key=779,scan=779`). `app_keys` `scan:632:<package>` e `scan:779:<package>`, instalados com
  `HOME_KEY_SERVICE=1`, abriram os apps escolhidos no lugar (verificado no controle real).
- Com o `HomeKeyService` vinculado, manter Volume + pressionado moveu um passo por pressionamento, como na quarta e na quinta unidades.
  `consume_volume_keys` true não trouxe a rampa de volta aqui; pressionamentos únicos continuaram mudando um passo. O dono manteve
  o assistente de teclas.
- Um pressionamento longo de Início também não fazia nada com o controle Philips original, não só com o controle lento
  de terceiros da quinta unidade: dois pressionamentos longos registraram `START u0 {act=android.intent.action.ALL_APPS pkg=com.android.tv.settings}`
  e ficaram no app. `home_long_press_home` consertou; a tela inicial abre ao soltar.
- O firmware abre `org.droidtv.playtv` a cada boot (`wm_set_resumed_activity`: FallbackHome e depois
  PlayTvActivity). `power_on_home_always` com `HOME_KEY_SERVICE=1` trouxe a tela inicial cerca de 9 s depois, e o dono
  confirmou que entrar em espera e ligar pelo controle também cai na tela inicial.

## Philips 43PUS7304/12: notas de uma única sessão

Verificado em uma Philips 43PUS7304/12 (LED, 2019, Alemanha, em Wi-Fi), mesma placa TP Vision TPM191E e mesmo firmware da
unidade principal (`STT2.230526.001`), com o controle Philips original. Os detalhes dos pacotes estão na nota "Seventh
unit" do `debloat.txt`; esta seção cobre o lado do launcher. Uma sessão com duas reinicializações, não um teste de vários dias.

- `launcher/build-and-install.sh` com `HOME_KEY_SERVICE=1` rodou até o fim sozinho: início a frio em 1,8 s, a tela Início passou
  para `com.gathin.tvhome/.MainActivity` depois que o launcher original foi desativado (`mFocusedApp`) e continuou ali
  após reiniciar.
- config.xml como na 50PUS7354: `live_tv_package` `org.droidtv.playtv`, `hidden_apps` `org.droidtv.playtv`,
  `org.droidtv.demome`, `org.droidtv.eum`; `home_long_press_home` e `power_on_home_always` true. Um Início mantido pressionado e
  ligar pelo controle caem os dois na tela inicial; Volume +/− mantido muda um passo por pressionamento, como nas outras unidades.
- SOURCES e o botão Settings continuaram funcionando no controle real com o launcher original desativado.
- Um bloco para a lista de canais da Philips: deixar `org.droidtv.channels` fora de `hidden_apps` e definir
  `launch_actions` `org.droidtv.channels=org.droidtv.intent.action.CHANLIST`, `app_labels`
  `org.droidtv.channels=Favoriten` e `app_banners` `org.droidtv.channels=banner_tv` dá um bloco que abre a
  lista de canais sobre a TV ao vivo, onde as listas de favoritos são escolhidas. Verificado no controle real.
- Os botões Rakuten TV e Netflix do controle, lidos com `getevent -lt`: 779 (`030b`) e 632
  (`KEY_ONSCREEN_KEYBOARD`), os mesmos scancodes da 50PUS7354. `app_keys` `scan:779:<package>` e
  `scan:632:com.google.android.youtube.tv` abriram os apps escolhidos pelo controle real.

## Philips 50PUS7304/12: notas de uma única sessão

Verificado em uma Philips 50PUS7304/12, mesma placa TPM191E / `PH9M_EA_5599` e mesmo firmware Android TV 12 / API 31
`STT2.230526.001` das unidades acima. Uma sessão em 15 de novembro de 2026; este não é um teste de vários dias, e a
lista compartilhada `debloat.txt` não foi aplicada por inteiro.

- As desativações escolhidas pelo dono foram `com.google.android.feedback`, `com.google.android.partnersetup`,
  `com.google.android.onetimeinitializer`, `com.google.android.syncadapters.calendar`,
  `org.droidtv.nettvrecommender`, `com.vewd.core.browserui`, `org.droidtv.nettv.market`,
  `org.droidtv.demome`, `org.droidtv.amazonalexa`, `com.phorus.playfi.softap` e
  `com.google.android.katniss`. `com.google.android.videos` não estava instalado. Isto registra as escolhas de um dono;
  não as adiciona à lista compartilhada para toda TV TPM191E.
- `org.droidtv.candeebug`, `org.droidtv.gel`, `org.droidtv.usagelogger` e `org.droidtv.demome` pediam
  `TV_INPUT_HARDWARE`. O dono manteve os três primeiros. Só o `demome` foi desativado com `TVINPUT_ALLOW=1`, depois de
  verificar o pacote dele e o registro de entradas. `dumpsys tv_input` ainda listava o sintonizador MediaTek e os serviços
  HDMI 1–4 após a instalação do launcher; a reprodução pelo sintonizador e por HDMI não foi retestada.
- O launcher da unidade usou `org.droidtv.playtv` para a TV ao vivo e um dock com Netflix, Prime Video, YouTube e NOW.
  Crunchyroll, Mediaset Infinity, Play Store e RaiPlay apareceram na grade de apps. A reprodução nos apps não foi testada;
  a solução de problemas do YouTube foi explicitamente deixada de lado.
- `com.phorus.playfi.tv` se reativou sozinho após reiniciar, como em outras unidades TPM191E. O launcher ocultou esse bloco,
  além do bloco Guide do `org.droidtv.channels` e do bloco How-to do `org.droidtv.eum`; esses três pacotes continuaram ativados.
  O pacote App Gallery `org.droidtv.nettv.market` foi desativado, então o atalho dele no controle não funciona mais.
- `launcher/build-and-install.sh` iniciou `com.gathin.tvhome/.MainActivity` antes de desativar o launcher original
  e depois definiu o novo launcher como Home. A tela inicial e a grade de apps foram capturadas. O usuário revogou as autorizações
  do ADB antes de reiniciar; a porta 5555 ficou fechada após a reinicialização, então a tela Início não foi consultada de novo via ADB.
- Com a Depuração USB ligada e `adb_wifi_enabled` em `0`, a porta TCP 5555 respondia. Depois de desativar o ADB e
  reiniciar, `tools/adb-closed.py` a informou fechada. Não deixe a depuração ativada nesta TV.

## Philips 65PUS8204/12: notas de uma única sessão

Verificado em uma Philips 65PUS8204/12 (LED, 2019, Reino Unido, em Ethernet), mesma placa TP Vision TPM191E e mesmo firmware da
unidade principal (`STT2.230526.001`), com o controle Philips original. Os detalhes dos pacotes estão na nota "Eighth
unit" do `debloat.txt`; esta seção cobre o lado do launcher. Uma sessão com três reinicializações, não um teste de vários dias.

- O launcher foi compilado com `tools/docker-build.sh` e instalado com `SKIP_BUILD=1 launcher/build-and-install.sh`,
  que rodou até o fim sozinho: início a frio em 2,0 s, e a tela Início passou para `com.gathin.tvhome/.MainActivity` depois que o
  launcher original foi desativado (`mFocusedApp`).
- config.xml: `live_tv_package` `org.droidtv.playtv`; `hidden_apps` `org.droidtv.playtv`, `org.droidtv.eum`;
  `columns` 6; `home_long_press_home` e `power_on_home_always` true, instalado com `HOME_KEY_SERVICE=1`.
- O menu de Entradas listou HDMI 1 / MHL, HDMI 2 a 4 (HDMI 3 marcada como conectada), YPbPr e TV ao vivo. A HDMI 3 abriu
  `org.droidtv.playtv` na entrada `hdmi_port=3` (a captura sai vazia, como em toda entrada HDMI), e a tela inicial voltou
  opaca sobre a imagem. Um `KEYCODE_TV_INPUT` injetado não fez nada, como um `KEYCODE_TV` injetado na quinta
  unidade; o botão SOURCES real abriu a gaveta de fontes do `org.droidtv.channels`.
- SOURCES, o botão Settings (`org.droidtv.philipstvdrawer`) e Netflix (mantida instalada) continuaram funcionando no
  controle real com o launcher original desativado. Um pressionamento longo de Início não fazia nada até `home_long_press_home`, como
  da quinta à sétima unidades, e, com o `HomeKeyService` vinculado, manter Volume + pressionado movia um passo por pressionamento.
- O firmware abre `org.droidtv.playtv` a cada boot (`wm_set_resumed_activity`: FallbackHome e depois
  PlayTvActivity). Com `power_on_home_always`, o dono confirmou que entrar em espera e ligar pelo controle cai na
  tela inicial, e após uma reinicialização o `mFocusedApp` era o launcher.
- O botão Rakuten TV do controle é o 779 (`030b` em `getevent -lt`), como na sexta e na sétima unidades. O botão
  com um ícone de borboleta é novo aqui: envia `02b7`, scancode 695, que o `GlobalKeyRcv` registra como
  `key=326,scan=695` e `App Gallery: 326`, e depois envia `org.droidtv.ACTION.LAUNCH_APP_GALLERY`. Só o
  `org.droidtv.nettv.market` declara essa ação (a MarketMainActivity dele), e o lote 2 do `debloat.txt` o
  desativa, então, depois da lista, o botão não faz nada (`cmd package query-activities -a
  org.droidtv.ACTION.LAUNCH_APP_GALLERY` responde "No activities found"). `app_keys` `scan:779:<package>` e
  `scan:695:<package>`, instalados com `HOME_KEY_SERVICE=1`, abriram os apps escolhidos pelo controle real (Apple TV
  e Disney+ aqui; o `ActivityTaskManager` registrou as duas aberturas).

## Philips 65PUS7354/12: notas

Verificado em uma Philips 65PUS7354/12 (LED, Portugal, em Ethernet), mesma placa TP Vision TPM191E e mesmo firmware da
unidade principal (`STT2.230526.001`), com o controle Philips original. Os detalhes dos pacotes estão na nota "Ninth unit"
do `debloat.txt`; esta seção cobre o lado do launcher.

- `launcher/build-and-install.sh` com `HOME_KEY_SERVICE=1` rodou até o fim sozinho: início a frio em 1,5 s, e a tela Início
  passou para `com.gathin.tvhome/.MainActivity` depois que o launcher original foi desativado (`mFocusedApp`).
- config.xml: `live_tv_package` `org.droidtv.playtv`; `hidden_apps` `org.droidtv.playtv`, `org.droidtv.demome`,
  `org.droidtv.eum`; `columns` 5; `home_long_press_home` e `power_on_home_always` true.
- O menu de Entradas listou HDMI 1 / MHL (um sistema de som pelo nome HDMI-CEC, marcado como conectado), HDMI 2, HDMI 3,
  HDMI 4 (um console de jogos pelo nome HDMI-CEC), YPbPr e TV ao vivo.
- O firmware abre `org.droidtv.playtv` a cada boot (`wm_set_resumed_activity`: FallbackHome e depois
  PlayTvActivity); com `power_on_home_always`, o launcher apareceu cerca de 7 s depois, e o `mFocusedApp` era o
  launcher após uma reinicialização.
- Verificado no controle real com o launcher original desativado: um Início mantido pressionado cai na tela inicial (`home_long_press_home`),
  SOURCES e o botão Settings continuaram funcionando, e Volume +/− mantido muda um passo por pressionamento com o `HomeKeyService`
  vinculado, como nas outras unidades.
- Os botões Netflix (632), Rakuten TV (779) e App Gallery (695) do controle, os mesmos scancodes da sexta à
  oitava unidades, abriram os apps escolhidos com `app_keys` `scan:632:<package>`, `scan:779:<package>` e
  `scan:695:<package>`.

## Philips 58PUS8505/12: notas após duas semanas

Verificado em uma Philips 58PUS8505/12 (LED, Espanha, em Wi-Fi), mesma placa TP Vision TPM191E e mesmo firmware da unidade
principal (`STT2.230526.001`), com o controle Philips original (Bluetooth, com microfone). Aplicado em 21 de outubro,
verificado de novo em 7 de novembro de 2026. A casa assiste à TV aberta por um app, não pelo sintonizador.

- A lista principal com Prime Video e YouTube Music comentados, o Assistente (`katniss`) desligado por escolha.
  O script de desativação do Windows pulou `org.droidtv.usagelogger` e `org.droidtv.demome` (TV_INPUT_HARDWARE), como na
  65PUS9435, e `com.google.android.tvrecommendations` foi por último, depois que o launcher já tinha a Home. Tudo continuou
  desativado ao longo de uma reinicialização e das duas semanas; um log de 30 s em ociosidade não mostrou loop de novas tentativas.
- `launcher/build-and-install.ps1` rodou até o fim sozinho: início a frio em 2,3 s, e 2,7 s em uma reinstalação com
  `-InputKeyService`.
- Um pressionamento longo de Início não fazia nada, como na quinta e na sexta unidades: o `getevent -lt` mostrou que o pressionamento que falhou durou
  0,42 s contra `long_press_timeout` 400, e registrou
  `START u0 {act=android.intent.action.ALL_APPS pkg=com.android.tv.settings}`. Esta unidade foi configurada antes de
  `home_long_press_home` existir, então usa `app_keys` `KEYCODE_HOME:com.gathin.tvhome` com `-InputKeyService`
  no lugar; desde então, um Início mantido pressionado abre a tela inicial no controle real.
- O botão TV do controle envia `KEYCODE_TV` (`key=170,scan=170`). Com `-InputKeyService`, ele abre a gaveta de
  fontes por padrão; `app_keys` `KEYCODE_TV:<package>` abriu um app no lugar, verificado no controle real. Rakuten
  TV é 779, como da sexta à nona unidades, e `scan:779:<package>` também funcionou.
- O botão de microfone do controle não pode ser remapeado nesta unidade. Cada pressionamento chega por Bluetooth como HID
  `0x0c0221`, é reenviado como `KEY_SEARCH` no dispositivo de entrada `TPV_SMTRC`, e o firmware registra
  `scanCode = 217` e `NettvLoggerLocalSvc: LogKeyEvent: key=602,scan=217`. Com o `katniss` desativado, nada
  abre, e nenhum dos `app_keys` `scan:217:<package>`, `KEYCODE_SEARCH:<package>`, `KEYCODE_VOICE_ASSIST:<package>`,
  `KEYCODE_ASSIST:<package>` ou `602:<package>` chegou ao `InputKeyService`: nenhuma abertura foi registrada para nenhum deles.

## Philips 50PUS7354/12 (República Tcheca): notas de uma única sessão

Verificado em uma segunda Philips 50PUS7354/12 (LED, República Tcheca, em Ethernet), mesma placa TP Vision TPM191E e mesmo firmware
da unidade principal (`STT2.230526.001`), com o controle Philips original. Os detalhes dos pacotes estão na nota
"Eleventh unit" do `debloat.txt`; esta seção cobre o lado do launcher. Uma sessão com três reinicializações, não um teste de vários dias.

- Compilado com `tools/docker-build.sh` e instalado com `SKIP_BUILD=1 HOME_KEY_SERVICE=1 launcher/build-and-install.sh`,
  que rodou até o fim sozinho: a tela Início passou para `com.gathin.tvhome/.MainActivity` depois que o launcher original foi desativado
  (`mFocusedApp`) e continuou ali após reiniciar.
- config.xml: `live_tv_package` `org.droidtv.playtv`, também o primeiro espaço do dock; `hidden_apps` `org.droidtv.eum`,
  `org.droidtv.channels`, `com.phorus.playfi.tv`; `columns` 6; `home_long_press_home` e `power_on_home_always` true.
- O menu de Entradas listou HDMI 1 / MHL, HDMI 2 a 4, YPbPr e TV ao vivo. A troca para uma entrada não foi testada.
- O firmware abre `org.droidtv.playtv` a cada boot (`wm_set_resumed_activity`: FallbackHome e depois
  PlayTvActivity); com `power_on_home_always`, o launcher apareceu cerca de 6 s depois.
- Verificado no controle real com o launcher original desativado: um Início curto e um mantido caem na tela inicial, e SOURCES e
  o botão Settings continuaram funcionando. Com o `HomeKeyService` vinculado, Volume +/− mantido muda um passo por pressionamento, como nas
  outras unidades.
- Os botões Netflix (632), Rakuten TV (779) e App Gallery (695) do controle, os mesmos scancodes da sexta à
  nona unidades, abriram os apps escolhidos com `app_keys` `scan:632:<package>`, `scan:779:<package>` e
  `scan:695:<package>` (o `ActivityTaskManager` registrou cada abertura). Antes do mapeamento, nenhuma linha de tecla da Netflix era
  registrada, então não se sabe se o botão Netflix falhava sem ele.
- `wm size` já mostrava `Override size: 1920x1080` no painel 3840x2160 antes de qualquer mudança, sem
  override de densidade; foi deixado como estava.
- A porta 5555 estava aberta só com a Depuração USB ligada (`adb_wifi_enabled` 0). Com a Depuração USB desligada e as autorizações
  revogadas, após uma reinicialização `tools/adb-closed.py` a informou fechada.
