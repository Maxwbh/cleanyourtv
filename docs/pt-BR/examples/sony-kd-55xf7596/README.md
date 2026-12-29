> Tradução para o português do Brasil de [examples/sony-kd-55xf7596/README.md](../../../../examples/sony-kd-55xf7596/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KD-55XF7596 (Android TV 9)

**Modelo:** Sony KD-55XF7596 (2018, série X75F), firmware da UE
**Plataforma:** `BRAVIA_ATV3_4K_EU` / dispositivo `BRAVIA_ATV3_4K`, MediaTek mt5891 (`ro.build.product` ainda diz `BRAVIA_ATV2`)
**SO:** Android TV 9 (SDK 28), build `PTT1.190515.001.S54 672201`, patch de segurança 2022-01-05
**RAM / armazenamento:** 2 GB, `/data` de 8.1 GB

Mesma build de firmware de [`sony-xbr-65x900f/`](../../../../examples/sony-xbr-65x900f/debloat.txt), então esta lista é aquela
mais as sobras que [`sony-kd-55xe8596/`](../../../../examples/sony-kd-55xe8596/debloat.txt) desativa, com as escolhas deste dono.

## O que foi testado

- Os 38 pacotes em [`debloat.txt`](../../../../examples/sony-kd-55xf7596/debloat.txt), aplicados com `tools/disable.sh` em seis blocos (Samba TV
  e promoções, demo, telemetria, ajuda, recursos opcionais, modo hotel e sobras). Depois de cada bloco:
  captura de tela da tela Início, Netflix, HDMI 1 e a entrada DVB-T, e o log de crashes. Nenhuma falha.
- Reiniciada depois: os 38 ainda desativados, nada reativado pelo firmware. A RAM livre após o boot
  foi de cerca de 200 MB para cerca de 500 MB.
- Launcher compilado de `launcher/` e instalado com `launcher/build-and-install.sh`. Home confirmada
  com `dumpsys window | grep mFocusedApp` antes e depois de um reinício. Netflix, YouTube, Input, Settings
  e Início funcionam no controle real sem os serviços de acessibilidade. A pílula de Entradas alterna para HDMI 1.
- Nenhuma antena estava conectada: para DVB-T, só foi verificado se o serviço do sintonizador respondia, não a
  recepção.

## Segunda unidade (65 polegadas, UE, 2026-10-28)

`tools/tv.py --probe` neste aparelho retorna a mesma identidade da unidade de 55 polegadas: modelo
`BRAVIA 4K GB ATV3`, dispositivo `BRAVIA_ATV3_4K`, produto `BRAVIA_ATV3_4K_EU`, firmware
`PTT1.190515.001.S54 672201`. O tamanho em polegadas é o informado pelo dono; o getprop não traz um nome
KD-65. O painel é 3840x2160 e a placa é mt5891.
[`sony-kd-55xf8096/`](../../../../examples/sony-kd-55xf8096/debloat.txt) tem essa mesma fingerprint, então as duas listas não
podem ser distinguidas por um prefixo de fingerprint.

`com.gathin.tvhome` era o app Home em foco, e `com.google.android.tvlauncher` estava desativado. Já
desativados desta lista: Samba TV, promoções, Sony Select, bivlinfo, as fileiras de recomendações, a
instalação automática Bravia, os três pacotes de demonstração, os agentes de dispositivo da Sony e da
Qterics, os dois relatores de bugs, o feedback e os três apps de ajuda. Ainda ativados, portanto não testados
nesta unidade: Discover, os dois pacotes de personalização do launcher, a sobreposição do Sony Select e todos
os pacotes em "Off by choice" e "Hotel / professional mode". Esta unidade não foi conferida após reinício e
não foi usada por vários dias. `com.sony.dtv.scrums.action` está instalado e foi deixado ativado.

## Terceira unidade (65 polegadas, UE, 2026-10-31)

Mesma identidade e fingerprint de novo (`BRAVIA 4K GB ATV3`, `BRAVIA_ATV3_4K_EU`,
`PTT1.190515.001.S54 672201`), na Ethernet embutida. Nada estava desativado antes da execução e
`com.google.android.tvlauncher` era a Home.

- `tools/disable.sh` em seis lotes, as seções da lista, com uma captura de tela da tela Início, Live TV e Netflix
  depois de cada um. 35 linhas da lista foram executadas: `com.google.android.inputmethod.japanese` e
  `com.google.android.music` não estão instalados nesta unidade, e `com.sony.dtv.smarthomesettings` estava
  ativado de fábrica aqui, então a proteção de entradas de TV o pulou e ele ficou ligado.
- Por escolha do dono, os pacotes DLNA e `com.google.android.tv.remote.service` também saíram (estão no bloco
  "Left enabled" da lista). Nenhuma falha, e Início, Live TV, Netflix e o controle não foram afetados.
- Reiniciada duas vezes: tudo continuou desativado, nada voltou. O MemAvailable após o boot foi de cerca de
  230 MB para cerca de 770 MB.
- Um Projectivy Launcher instalado pelo usuário (`com.spocky.projengmenu`) também responde à HOME. Ele foi
  desativado antes de `launcher/build-and-install.sh` rodar, então só restaram o launcher original e o
  FallbackHome da Sony de quem assumir.
- Launcher compilado com `tools/docker-build.sh` (sem JDK local) e instalado com `SKIP_BUILD=1`.
  `mFocusedApp` era `com.gathin.tvhome` antes e depois de um reinício. Ao ligar, a TV vai do FallbackHome direto
  para o launcher (no Android 9 a tag do log de eventos é `am_set_resumed_activity`, não
  `wm_set_resumed_activity`), então nem `power_on_home` nem `boot_to_live_tv` é necessário.
- No controle real, Netflix, YouTube, Input, Home, Action Menu e TV funcionam todos sem os serviços de
  acessibilidade. A pílula de Entradas nomeia o HDMI 1 pelo dispositivo CEC conectado nele, e selecioná-lo dá
  imagem e som; `dumpsys tv_input` mostra então a entrada do dispositivo CEC
  (`ExternalTvInputService/HDMI100003`), não `HW2`.
- O tema `aurora` foi aplicado com `tools/theme.sh`. A interface continua em 1920x1080 / 320 dpi.
- Este firmware não tem Depuração sem fio: o ADB de rede funciona junto com a Depuração USB. Com ela desligada
  e a TV reiniciada, `tools/adb-closed.py` informou a 5555 fechada.
- Testada ao longo de uma noite, não usada por vários dias.

## Quarta unidade (43 polegadas KD-43XF7596BAEP, UE, 2026-11-05)

Mesma identidade, fingerprint e build de firmware (`BRAVIA 4K GB ATV3`, dispositivo `BRAVIA_ATV3_4K`, produto
`BRAVIA_ATV3_4K_EU`, firmware `PTT1.190515.001.S54 672201`, patch de segurança 2022-01-05) no chassi de 43
polegadas (`KD-43XF7596BAEP`). A placa é MediaTek mt5891 (`armeabi-v7a`, 2 GB de RAM).

- **Prioridade e resolução do botão HOME:** neste firmware Android TV 9 (API 28), executar
  `cmd package set-home-activity com.gathin.tvhome/.MainActivity` retorna `Success`, mas apertar o botão HOME
  físico do controle continuava antes abrindo o Google TV Launcher. O `PackageParser.java` do AOSP limita à
  força as prioridades de apps que não são de sistema a `0`, enquanto o `com.google.android.tvlauncher`
  original declara `priority 2`. Desativar o launcher original com `tools/disable.sh` (ou
  `pm disable-user --user 0 com.google.android.tvlauncher`) remove o candidato de prioridade 2 do resolvedor,
  permitindo que `cmd package set-home-activity` tenha efeito, de modo que o botão HOME físico abre o
  CleanYourTV sem o assistente de acessibilidade.
- **Verificação no Android 9:** o Android 9 não tem `cmd package get-home-activity` (acrescentado no Android
  11+). A verificação nativa é feita com
  `cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME`
  (retorna `isDefault=true com.gathin.tvhome/.MainActivity`), e o foco da janela é verificado com
  `dumpsys window | grep -E 'mCurrentFocus|mFocusedApp'`.
- **Debloat e verificação após reinício:** verificou-se que é seguro desativar `com.google.android.videos`,
  `com.google.android.youtube.tvmusic`, `com.google.android.tvrecommendations` e
  `com.google.android.play.games` para o usuário 0, liberando RAM em segundo plano no MT5891 de 2 GB, sem
  tocar no YouTube original (`com.google.android.youtube.tv`), no Chromecast embutido
  (`com.google.android.apps.mediashell`), na Play Store e no Play Services. Conferido após reinício: todos os
  pacotes desativados continuaram desativados e o CleanYourTV voltou normalmente no boot.
- Sintonizador de Live TV (`com.sony.dtv.tvx`), troca de entradas e Kodi 21.3 Omega testados e funcionando
  normalmente.

## Quinta unidade (43 polegadas KD-43XF7596, UE, 2026-12-09)

Mesma identidade, fingerprint e build de firmware de novo (`BRAVIA 4K GB ATV3`, `BRAVIA_ATV3_4K_EU`,
`PTT1.190515.001.S54 672201`, patch de segurança 2022-01-05), no Wi-Fi. Só a configuração "Works with Alexa"
estava desligada antes da execução, e o launcher original era a Home.

- `tools/disable.sh` em quatro lotes, com a tela Início e o log de crashes verificados depois de cada um. Todas as
  linhas ativas da lista saíram, exceto o Assistente e o parser de voz dele, o YouTube Music e a proteção de
  tela ambiente, que o dono usa. O teclado japonês e o Play Music não estão instalados nesta unidade.
- Por escolha do dono, o espelhamento, o trio DLNA, o broadcaster SDDP, a configuração de parceiros, o Netflix
  e o Prime Video também saíram, assim como as linhas comentadas "Fifth unit" no fim da lista. Sem antena,
  elas incluem YouView, HbbTV, os dois prompts de sintonia e a Lista de Títulos Gravados, que de outro modo
  esta página deixa como estão, por não terem sido testados. Nenhuma falha.
- Launcher compilado de `launcher/` e instalado com `launcher/build-and-install.sh`, com `live_tv_package`
  vazio e o app de TV da Sony e o guia de programação dele ocultos. Depois de um reinício, todos os pacotes
  continuavam desligados, a tela Início abriu no launcher e o Wi-Fi reconectou sozinho. O MemAvailable era de cerca
  de 660 MB antes da execução e cerca de 965 MB depois do reinício.
- O dono apertou Home, Input, Settings/Action Menu e o microfone no controle real, e todos funcionam. A imagem
  HDMI não foi verificada nesta unidade. Uma sessão, não usada por vários dias.

## Mantidos de propósito

Chromecast, espelhamento de tela, DLNA, o controle pelo celular, o controle IP da Sony (`webapi.core`,
`remoteaccess`) e `com.sony.dtv.b2b.vendorprotocol` para automação residencial, Prime Video e atualizações de
firmware da Sony. Deixados como estão, por não terem sido testados: YouView (`com.sony.dtv.youview`,
`com.youview.tv.servicehost`), `interactivetvutil`, `b2b.noderuntime.*`, Vewd/HbbTV, `dialservice`.

## Notas deste firmware

- O Android 9 não tem `topResumedActivity`. Verifique o que está na tela com
  `dumpsys activity activities | grep mResumedActivity`; `mFocusedApp` está em `dumpsys window`.
- HDMI 1 é `com.sony.dtv.tvinput.external/.ExternalTvInputService/HW2`, DVB-T é
  `com.sony.dtv.tvinput.tuner/.DvbTerrCableInputService/HW0`. A entrada ativa aparece em
  `dumpsys tv_input | sed -n '/sessionStateMap/,$p' | grep inputId`.
- Capturas de tela do Netflix, HDMI e Live TV vêm vazias (0 byte).
- `disable.sh` pula `com.sony.dtv.smarthomesettings`: ele pede `TV_INPUT_HARDWARE`. É um falso positivo aqui
  (`pm query-services -a android.media.tv.TvInputService` não o lista), e o pacote já vinha desativado neste
  aparelho.
- Com `katniss` e `backdrop` desligados, `voice_interaction_service` e `screensaver_components` ainda os
  nomeiam. O Android ignora componentes desativados, e deixar as configurações significa que o `restore.sh` traz
  os dois de volta.
- O filtro HOME do `tvlauncher` original tem prioridade 2: `set-home-activity` só tem efeito depois que ele é
  desativado, o que `build-and-install.sh` faz na ordem certa.
- Nenhuma sobrescrita de tela: 1920x1080, densidade 320, `display_density_forced` null, antes e depois.

config.xml usado: `hidden_apps` `com.sony.dtv.tvx` e `com.sony.dtv.tvxlauncher.programguide`,
`live_tv_package` `com.sony.dtv.tvx`.
