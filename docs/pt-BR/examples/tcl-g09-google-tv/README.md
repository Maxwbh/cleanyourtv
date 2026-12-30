> Tradução para o português do Brasil de [examples/tcl-g09-google-tv/README.md](../../../../examples/tcl-g09-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL Smart TV Pro G09 (Google TV, Android 12)

Firmware do Reino Unido `G09_4K_GB` (STT2.230203.001 AS24, Amlogic T5M, 2 GB de RAM), configurada no Brasil.
As duas metades funcionam nesta TV: a lista de debloat e o launcher (tela inicial) do Clean Your TV como
Home. Testado em 19 de outubro de 2026, incluindo uma reinicialização.

Para a **55P7L no AS23**, veja [a rota de redirecionamento da tela Início original](#tcl-55p7l-g09-as23-redirecionamento-da-tela-início-original).
Aquela unidade mantém a tela inicial do Google TV e o assistente de configuração ativados; as escolhas de
pacotes testadas nela diferem da lista AS24 e da sequência de instalação a seguir.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 35 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Ordem do dock, apps ocultos, app de TV ao vivo, colunas; envie com `tools/theme.sh` |
| `debloat-50p7k.txt` | Uma TCL 50P7K no AS23 com as escolhas do proprietário: veja [abaixo](#tcl-50p7k-g09-as23) |

Todos os comandos são executados a partir da raiz do repositório, com o IP da TV em `TV_HOST`. A depuração USB
precisa estar ligada enquanto você os executa (Settings → System → Developer options).

## Instalar, do zero ou de novo

A ordem importa: o assistente de configuração (setupwraith) é desativado enquanto a tela inicial do Google TV
ainda é a dona da tela Início; depois o `build-and-install.sh` inicia o novo launcher e só então desativa o
launcherx.

```bash
TV_HOST=<tv-ip> tools/disable.sh examples/tcl-g09-google-tv/debloat.txt
INPUT_KEY_SERVICE=1 TV_HOST=<tv-ip> launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/tcl-g09-google-tv
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'
```

A última linha troca a proteção de tela Ambient (`dreamx`, desativada pela lista) pelo relógio (Clock) do
launcher.

## Desfazer tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/tcl-g09-google-tv/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.google.android.apps.tv.dreamx/.service.Backdrop'
```

O launcher continua instalado, mas deixa de ser a Home. Nunca reative apenas o
`com.google.android.tungsten.setupwraith` sozinho enquanto o novo launcher for a tela Início; o `restore.sh` traz a
tela inicial do Google TV de volta primeiro.

## Reativar um app

```bash
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'pm enable com.tcl.ui_mediaCenter'
```

Comente a linha dele em `debloat.txt` para que a próxima execução o deixe em paz. Sem computador: Settings
(Configurações) → Apps → See all apps (Ver todos os apps) → Show system apps (Mostrar apps do sistema) →
escolha o app → Enable (Ativar). Os dois desativados por escolha são `com.google.android.apps.mediashell`
(Chromecast integrado) e `com.tcl.ui_mediaCenter` (player de mídia USB).

## Mudar a ordem do dock

Edite `dock_apps` em `config.json`: nomes de pacotes, da esquerda para a direita; um app que não esteja
instalado é pulado. `tools/tv.py 'pm list packages -3'` lista os instalados. Envie de novo com a linha do
`theme.sh` acima, sem precisar recompilar. `com.tcl.tv` e `com.tcl.suspension` estão em `hidden_apps` porque a
pílula Entradas já cobre a TV ao vivo e as entradas. Todas as chaves:
[`themes/README.md`](../../themes/README.md).

## Teclas de apps do controle

Com a tela inicial do Google TV desativada, as teclas Netflix, Prime Video e YouTube do controle TCL não fazem
nada: elas enviam códigos de tecla próprios da TCL, que o gerenciador de atalhos da TCL entrega à tela inicial
original. O `config.json` as mapeia de volta por meio do `InputKeyService` do launcher, e é por isso que a
linha de instalação acima passa `INPUT_KEY_SERVICE=1`. Passe de novo a cada reinstalação; uma reinstalação
remove o serviço da lista de acessibilidade.

**Peça isso apenas se você quiser as teclas mais do que um volume que sobe em rampa.** Depois que um serviço
de filtragem de teclas é vinculado, manter aumentar/diminuir volume pressionado move um passo em vez de
repetir, na TV inteira, e um assistente ou os dois não faz diferença - veja
[a nota sobre repetição de teclas na G09](../../devices/tcl-55p71b-g09-key-repeat.md) para a bisseção e a
terceira opção (deixar o launcherx ativado). Em uma unidade AS24, `"consume_volume_keys": true` em
`config.json` manteve os dois; veja [abaixo](#input_key_service1-e-a-repetição-de-volume). A tecla Input abaixo não
precisa de assistente.

| Tecla | Código de tecla | Scancode | Observação |
|---|---|---|---|
| Netflix | 4062 | 472 | `app_keys` |
| Prime Video | 4099 | 473 | `app_keys` |
| YouTube | 4065 | 569 | `app_keys` |
| Sony LIV | 4166 | 641 | `app_keys`; no controle da Índia |
| Disney+ | | | continua funcionando sozinha |
| TCL Channel | 4020 | 456 | abre `com.tcl.waterfall.overseas`, que a lista desativa; mapeie para qualquer app que quiser |
| Escudo (TCL Guard) | 4140 | 660 | abre o TGuard, que a lista desativa; livre para mapear |
| TV | 4001 | 365 | `app_keys`; controle do Chile (50C6KS); o firmware também envia uma tecla Guide junto |
| WEB | 4159 | 651 | `app_keys`; controle do Chile (50C6KS); abre o navegador da TCL onde estiver instalado |

Descobertos com o `logcat` enquanto se pressionava cada tecla: a TCL registra cada toque como
`handleKeyBeforeQueueing event=KeyEvent { ... keyCode=..., scanCode=... }` do `WindowManager`. Teclas injetadas
por ADB nunca chegam ao `InputKeyService`, então confira com o controle de verdade.

## `INPUT_KEY_SERVICE=1` e a repetição de volume

Em uma segunda unidade (55P71B Pro, mesmo product `G09_4K_GB`, firmware `STT2.230203.001.AS23`, Índia),
qualquer serviço de acessibilidade de filtragem de teclas vinculado quebra a repetição automática de teclas:
manter o volume pressionado move um passo por toque, com qualquer assistente sozinho ou com os dois. Nesta
build é tudo ou nada — ou as teclas de apps acima funcionam, ou a repetição de volume funciona. O `key_filter`
no launcher (`"key_filter": false` no `config.json`) deixa o serviço vinculado com a filtragem desligada, que
é a metade dessa escolha que mantém a repetição; veja
[docs/TROUBLESHOOTING.md](../../TROUBLESHOOTING.md) e
[a nota da unidade](../../devices/tcl-55p71b-pro-g09.md). A mesma unidade também perdeu de vez o bipe de
volume quando o launcherx foi desativado — reativar todos os pacotes desativados não o trouxe de volta.

Em uma unidade com firmware `STT2.230203.001.AS24` (`G09_4K_GB`, Índia, medido em 3 de novembro de 2026), a
chave `consume_volume_keys` do launcher entregou os dois. launcherx e setupwraith estavam desativados com este
launcher como Início, `InputKeyService` era o único serviço vinculado, com a filtragem de teclas ligada e
`app_keys` mapeando Netflix, Prime Video, YouTube e Sony LIV (tabela acima), mais `83:settings` para a
engrenagem. Essa configuração movia um passo por toque. Com `"consume_volume_keys": true` acrescentado ao
`config.json` e enviado com `theme.sh`, o proprietário manteve Aumentar e Diminuir volume pressionados no
controle de verdade e os dois fizeram a rampa, um toque ainda movia um passo, e a Netflix ainda abria. O
assistente engole as teclas de volume e repete ele mesmo uma tecla mantida, então precisa do `key_filter`
ligado. Uma unidade: uma reinicialização após a mudança e uma configuração com soundbar ou eARC não foram
conferidas, e não foi testado no AS23. Detalhes na
[nota sobre repetição de teclas](../../devices/tcl-55p71b-g09-key-repeat.md#escolhas).

## TCL 55P7L (G09, AS23): redirecionamento da tela Início original

Uma unidade adicional relatada na [#2268](https://github.com/Gathin23/cleanyourtv/issues/2268): TCL 55P7L
relatada pelo proprietário, modelo de sistema `Smart TV Pro`, device `G09`, Google TV / Android 12 (SDK 31),
firmware `STT2.230203.001.AS23`. Testada em 27 de outubro de 2026 com o launcher 3.1 compilado de
`6ffa7fa5df7c38714cd89fd77fe636c53e759083`, incluindo uma reinicialização e verificações com o controle
físico.

Esta unidade usa a rota de redirecionamento em vez de desativar a tela Início original:

- Mantenha `com.google.android.apps.tv.launcherx` e `com.google.android.tungsten.setupwraith` ativados.
- Ative e vincule o `HomeKeyService` do CleanYourTV. Nenhum serviço de acessibilidade do Projectivy
  continuou ativo.
- Defina `stock_home_redirect` como `com.google.android.apps.tv.launcherx` no `config.xml`.
- Defina `home_long_press_home=true` e `power_on_home_always=true` no tema.
- `APP_AUTO_START=allow` também foi persistido para `com.gathin.tvhome` neste firmware.

Só com `stock_home_redirect`, o assistente ficou vinculado, mas a tela inicial do Google TV permaneceu na tela
após reiniciar até o CleanYourTV ser aberto à mão. Com as duas opções de tema acrescentadas, a `MainActivity`
do CleanYourTV tornou-se a janela em foco após reiniciar sem ser aberta à mão. As duas opções foram
acrescentadas juntas, não isoladas separadamente; isto registra a combinação que funciona, não uma afirmação
sobre qual opção era necessária.

O proprietário confirmou Home física, Netflix, Prime Video, YouTube, TCL Channel, Configurações e canais
funcionando. **Mantenha `com.tcl.waterfall.overseas` ativado se quiser a tecla dedicada do TCL Channel**: ele
foi desativado inicialmente e depois reativado para recuperar essa tecla. Desativar
`com.google.android.videos` não significava desativar o pacote distinto da tela inicial do Google TV,
`launcherx`.

A repetição de volume continua sendo uma troca também nesta unidade. Com a filtragem de teclas ativa, manter
Aumentar ou Diminuir volume pressionado mudava um passo por toque. Uma comparação anterior com a Home/o
assistente de configuração originais desativados e sem assistente de acessibilidade restaurou a repetição, mas
perdeu vários atalhos do fabricante. O proprietário escolheu os atalhos funcionando com volume passo a passo e
restaurou os pacotes originais. Isto não é uma correção da repetição de volume; veja
[a nota sobre repetição de teclas na G09](../../devices/tcl-55p71b-g09-key-repeat.md).

O relato da 55P7L registrou os seguintes pacotes ainda desativados após reiniciar, usando as ferramentas
protegidas de desativação/restauração do projeto. São escolhas deste proprietário, não uma validação do
`debloat.txt` compartilhado acima para esta unidade:

```text
com.tcl.logkit
com.google.android.feedback
com.tcl.interactive
com.tcl.tv.tclhome_passive
com.tcl.messagebox
com.google.android.videos
com.google.android.play.games
com.tcl.ocean.instructions
com.tcl.exhibit
com.tcl.hotelmenu
```

Assistentes de voz, transmissão, HDMI, sintonizador, teclado, controle remoto/Bluetooth, Play Store/Services e
atualizações foram preservados. O proprietário manteve Netflix, YouTube, UniTV, Prime Video, F1 TV, Globoplay,
YouTube Music, Moonlight e Downloader. Não se afirma nenhuma melhoria de desempenho medida.

## TCL 50P7K (G09, AS23)

Uma **TCL 50P7K** no Brasil: modelo de sistema `Smart TV Pro`, device `G09`, product `G09_4K_GB`, Google TV /
Android 12 (SDK 31), firmware `STT2.230203.001.AS23`, por Wi-Fi. Configurada em 19 de novembro de 2026 com
[`debloat-50p7k.txt`](../../../../examples/tcl-g09-google-tv/debloat-50p7k.txt) e o launcher do Clean Your TV como Início (launcherx e setupwraith
desativados), passando por duas reinicializações, com todas as teclas abaixo pressionadas no controle de
verdade.

```bash
TV_HOST=<tv ip> tools/disable.sh examples/tcl-g09-google-tv/debloat-50p7k.txt
INPUT_KEY_SERVICE=1 TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/tcl-g09-google-tv
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'
```

Desfazer: `TV_HOST=<tv ip> tools/restore.sh examples/tcl-g09-google-tv/debloat-50p7k.txt com.google.android.apps.tv.launcherx`.

- **O setupwraith era dono da rede Wi-Fi salva** (`cname=com.google.android.tungsten.setupwraith`), e o
  `tools/disable.sh` o recusou até a rede ser esquecida e conectada de novo nas Configurações, o que a passou
  para o `com.android.tv.settings`. A TV voltou com um novo endereço DHCP depois de reconectar, então procure
  o endereço de novo antes de reconectar o ADB. O setupwraith foi então desativado enquanto o launcherx ainda
  era a tela Início, e o `launcher/build-and-install.sh` passou a tela Início na primeira execução.
- **O `com.tcl.ttvs` é mantido**: nesta unidade ele contém a `SystemUpdateActivity`, então é o atualizador de
  firmware além de ser a análise de uso da TCL.
- **Controle:** Netflix (4062, scan 472), Prime Video (4099, scan 473) e YouTube (4065, scan 569) funcionam
  por meio do `InputKeyService` com os `app_keys` do `config.json` desta pasta. A engrenagem envia
  `KEYCODE_NOTIFICATION` (83, scan 561) e não faz nada até `"83:settings"` ser acrescentado a `app_keys`;
  então ela abre as Configurações. A tecla Input abre o painel de fontes da própria TCL sem nenhuma entrada.
- **Volume:** com o `InputKeyService` vinculado, um Aumentar volume mantido chegava ao window manager como um
  único toque para baixo com `repeatCount=0`, e o toque para cima só na soltura, 3,7 s depois: um passo.
  `"consume_volume_keys": true` não mudou isso no AS23. `"volume_pauses_filter": true` mudou: o primeiro toque
  ainda move um passo, e um toque ou pressão mantida dentro dos 4 s seguintes faz a rampa, nas duas direções,
  com a Netflix e a engrenagem ainda funcionando. A configuração desta unidade foi o `config.json` desta pasta
  com o próprio dock e estas duas mudanças:

  ```json
  "app_keys": [
    "4062:com.netflix.ninja",
    "4099:com.amazon.amazonvideo.livingroom",
    "4065:com.google.android.youtube.tv",
    "83:settings"
  ],
  "volume_pauses_filter": true
  ```
- **Ao ligar:** após uma reinicialização completa, o launcher era a tela Início e o `com.tcl.tv` não veio sozinho
  para a frente (`logcat -b events | grep wm_set_resumed_activity`), então nem `power_on_home` nem
  `boot_to_live_tv` é definido.
- Com a Localização desligada (o padrão aqui), a pílula de Wi-Fi diz "Wi-Fi" em vez do nome da rede.

## Smart TV Pro (G09, AS23, Brasil): só HDMI, sem assistente de teclas

Outra unidade AS23: modelo de sistema `Smart TV Pro`, product `G09_4K_GB`, Google TV / Android 12 (SDK 31),
firmware `STT2.230203.001.AS23`, versão de software da TCL `V8-0013T02-LF1V144` (Settings → About), por Wi-Fi.
Configurada em 4 de dezembro de 2026 com o `debloat.txt` desta pasta sem o `com.tcl.ttvs` (o atualizador de
firmware aqui, como na 50P7K acima) e o launcher do Clean Your TV como Início, passando por duas
reinicializações, com Home, Input, a engrenagem e o volume mantido conferidos no controle de verdade. Usada só
para HDMI, então o proprietário não tinha uso para as teclas de apps e escolheu a rampa de volume: o
`launcher/build-and-install.sh` rodou sem `INPUT_KEY_SERVICE` nem `HOME_KEY_SERVICE`, e
`enabled_accessibility_services` continuou vazio.

- **A engrenagem funciona sem nenhum assistente vinculado.** `"settings_key_keycodes": [83]` no tema permite
  que a própria janela do launcher capture a engrenagem (`KEYCODE_NOTIFICATION`, scan 561) na tela Início e abra as
  Configurações, enquanto manter Aumentar ou Diminuir volume pressionado ainda faz a rampa, já que nenhum
  serviço de filtragem de teclas está vinculado. Só na Home: dentro de uma entrada HDMI, o toque vai para o
  `com.tcl.tv`. As teclas de apps (Netflix, Prime Video, YouTube) continuam mortas nesta rota.
- **O `com.tcl.channelplus` voltou ativado após cada uma das duas reinicializações**; nada mais voltou. A
  50P7K acima não viu nada voltar no mesmo firmware, então isso varia entre unidades. Deixe-o como está em vez
  de desativá-lo a cada boot.
- **Blocos HDMI no dock.** `launch_actions` transforma um bloco em uma troca de entrada, uma entrada por
  pacote, então três pacotes da TCL que de qualquer forma estão na tela carregam as três portas HDMI,
  renomeados com `app_labels`. Nesta placa, `HW15`, `HW16` e `HW17` são HDMI 1, 2 e 3: o `com.tcl.tv`
  registra `label='HDMI 3'` para `HW17` ao trocar. Os blocos `com.tcl.suspension` e `com.tcl.dashboard` são
  sacrificados para isso; a tecla Input ainda abre o painel de fontes.

  ```json
  "dock_apps": ["com.tcl.tv", "com.tcl.suspension", "com.tcl.dashboard", "com.android.tv.settings"],
  "launch_actions": [
    "com.tcl.tv=input:com.tcl.tvinput/.TvPassThroughService/HW15",
    "com.tcl.suspension=input:com.tcl.tvinput/.TvPassThroughService/HW16",
    "com.tcl.dashboard=input:com.tcl.tvinput/.TvPassThroughService/HW17"
  ],
  "app_labels": ["com.tcl.tv=HDMI 1", "com.tcl.suspension=HDMI 2", "com.tcl.dashboard=HDMI 3"],
  "app_banners": ["com.tcl.tv=banner_tv", "com.tcl.suspension=banner_tv", "com.tcl.dashboard=banner_tv"],
  "hidden_apps": [],
  "settings_key_keycodes": [83]
  ```
- **Usage & Diagnostics (Uso e diagnóstico) fica em branco com o setupwraith desativado** (Settings →
  Privacy): a página é um slice do provider `com.google.android.settings.usage` do setupwraith, como o painel
  de Contas nas unidades do Chile abaixo. Para chegar a ela, `pm enable com.google.android.tungsten.setupwraith`,
  mude a configuração sem pressionar a tecla Início e depois desative o assistente de novo. A rede Wi-Fi
  precisa pertencer antes ao `com.android.tv.settings`, como acima.
- **"Microphone ... enabled" ao ligar** é o microfone de campo distante embutido na TV: o
  `TclMicStatusManager` da TCL no system_server lê a chave deslizante de hardware (`tcl_speech_switch`,
  mantida em `persist.tcl.far_field_mic_status`) no boot. Nenhum pacote o controla e o shell não consegue
  mudá-lo; deslizar a chave do aparelho para desligado consegue, e depois a propriedade lê `0`.
- Também desativados nesta unidade, escolhas do proprietário que não estão no `debloat.txt`:
  `com.tcl.miracast`, `com.tcl.airplay2`, `com.amlogic.airplay`, `com.netflix.tokenmanager` (a própria Netflix
  sem uso), `com.android.printspooler`, `com.google.android.syncadapters.calendar`, `com.android.dreams.basic`
  e `com.droidlogic.imageplayer` (apenas um visualizador de imagens em tela cheia). HDMI e Configurações
  funcionaram depois; conferido ao longo de uma noite, não de vários dias.

## TCL 50C6KS e 50P7L (G09, AS24, Chile)

Mais duas unidades, configuradas em 13 e 14 de novembro de 2026 e conferidas após reiniciar: uma
**TCL 50C6KS** (product `G09_4K_GB`) e uma **TCL 50P7L** (product `G09_4K_GB_32BIT`), ambas placa `TC8000`,
SoC `AMLT963D4`, Google TV 12, firmware `STT2.230203.001.AS24` (o fingerprint da build termina em AS25 na
50C6KS e AS10 na 50P7L). Ambas seguiram a mesma rota da instalação acima: esta lista aplicada com estas linhas
mantidas ativadas, o launcherx desativado depois que a nova tela Início foi confirmada, nada reativado pelo firmware
após reiniciar. Diferentemente da 55P7L AS23 acima, a 50P7L no AS24 não precisou de redirecionamento da tela Início
original.

Mantidos ativados pelo proprietário: `com.tcl.initsetup` (busca de canais),
`com.google.android.tv.remote.service` (controle pelo celular e microfone), `com.tcl.gamebar`,
`com.google.android.apps.tv.dreamx` (proteção de tela Ambient mantida), `com.google.android.apps.mediashell`
(Chromecast), `com.tcl.ui_mediaCenter` e `com.mirakulo.astrotv.service`. A Alexa (`com.tcl.smartalexa`) foi
desativada porque a TCL não a oferece no Chile: `sys.showalexa` já era `false` antes de qualquer mudança, o
app lê o país `CL` e diz que não está disponível no país atual, e reativar o `com.tcl.ttvs` não mudou isso.

A tela Início era o launcher do próprio proprietário, uma adaptação do launcher deste repositório com
`InputKeyService` e `VolumeKeys` incorporados, não o `com.gathin.tvhome` em si. O que encontraram:

- **O Chromecast continua funcionando com o setupwraith desativado** na 50C6KS, como na
  [unidade G08 da UE](../tcl-g08-eu-android12/README.md); a [TCL 65C6K](../tcl-65c6k-google-tv/README.md)
  perdeu a transmissão com isso.
- **Wi-Fi:** na 50C6KS, uma rede salva pertencia ao setupwraith (`dumpsys wifi`) e foi esquecida antes de o
  assistente ser desativado; a rede em uso já pertencia a `android.uid.system`. Na 50P7L, também, então o
  setupwraith foi desativado sem precisar reconectar.
- **Repetição de volume na 50C6KS:** com o serviço de filtragem de teclas vinculado, manter Aumentar volume
  pressionado enviava um DOWN e, 2,7 s depois, um UP em `handleKeyBeforeQueueing`, sem repetições, e as teclas
  de volume nunca chegavam ao serviço de acessibilidade. Portanto, `consume_volume_keys` não podia ajudar
  nesta unidade, diferentemente da unidade AS24 da Índia [acima](#input_key_service1-e-a-repetição-de-volume).
  Medido com a adaptação, não com o `com.gathin.tvhome`. `volume_pauses_filter`, que deu rampa à
  [50P7K acima](#tcl-50p7k-g09-as23) no AS23, não foi testado nestas unidades. O proprietário manteve as teclas
  de apps (nas duas unidades) e o volume passo a passo.
- **TV ao vivo com um aparelho HDMI-CEC:** o `com.tcl.tv` aberto sozinho retoma a última fonte, então, com um
  player CEC ligado, ele cai naquela entrada HDMI, não na antena. Abrir
  `TvContract.buildChannelUriForPassthroughInput()` para a entrada de sintonizador do sistema
  (`TunerInputService/HW2`) cai no sintonizador. Considere apenas uma entrada `TYPE_TUNER` de um app de
  sistema: o VLC registra uma entrada `TYPE_TUNER` própria.
- Com o setupwraith desativado, Settings → Accounts & sign-in fica vazio: esse painel é desenhado pelo
  assistente.

## Notas sobre este aparelho

- A tecla Input do controle continua funcionando sem a tela inicial do Google TV: a própria TCL desenha esse
  painel. O `INPUT_KEY_SERVICE` só é necessário para as teclas de apps acima.
- Também verificado em `G09_4K_GB` com firmware `STT2.230203.001.AS24` na Índia, com a mesma lista de debloat.
- Mesmas listas e teclas em uma segunda unidade com firmware STT2.230203.001 AS10 (G09_4K_GB_32BIT).
- Também verificado em uma TCL 55V6C (product `G09_4K_GB_NF`, firmware `STT2.230203.001.AS24`) na Colômbia,
  incluindo uma reinicialização. Esta unidade também traz o `com.tcl.magiconnectfree` (MagiConnect, o app
  complementar de celular da TCL), que a lista desativa. Se uma soundbar TCL estiver conectada por HDMI eARC,
  mantenha o `com.tcl.UpdatePeripheral` ativado para que a soundbar receba atualizações de firmware.
- O AS24 também perde a repetição de volume. Na 55V6C, com `HomeKeyService` e `InputKeyService` vinculados,
  as teclas de engrenagem e de apps funcionam, mas manter aumentar volume pressionado move um passo.
  Desvincular os dois restaura a repetição.
- Na 55V6C, a tecla de engrenagem não faz nada após o `build-and-install.sh` e funciona após a primeira
  reinicialização, sem nenhum assistente vinculado. As teclas Netflix, Prime Video e YouTube continuam sem
  mapeamento.
- O Wi-Fi da 55V6C é um módulo MediaTek em um barramento USB 2.0 interno (`btmtk_usb`). Espere cerca de 100 a
  125 Mbps nas duas direções, o que é suficiente para 4K. Testes de velocidade no navegador da TV marcam menos
  porque a CPU os limita.
- As atualizações de firmware vêm pelo Play Services e não são tocadas.
- Capturas de tela saem pretas enquanto HDMI ou TV ao vivo está na tela; pressione a tecla Início antes.
- Desligue a depuração USB quando terminar; o launcher continua funcionando sem ela.
- Com o `com.tcl.ttvs` desativado, o TvSettings recorre ao rastreador de apps da própria TCL: um serviço em
  primeiro plano (`com.tcl.awareness.component.services.LoopTaskService`) que lê o app aberto a cada 2 s e
  mantém o TvSettings (77-90 MB) preso na memória para sempre. Ativar o ttvs de novo não resolve, já que ele
  roda a mesma consulta periódica e volta a ligar o relatório de BI. Em vez disso, tire o primeiro plano do
  TvSettings: `adb shell appops set com.android.tv.settings START_FOREGROUND ignore`. O serviço então roda
  como um serviço comum, o TvSettings cai para o cache e o Android pode recuperá-lo; o menu rápido da TCL (a
  tecla Menu do controle) continua abrindo. Desfaça com `allow` em vez de `ignore`. Detalhes em #887.

### Escala de animação da interface (0,5x)

Neste chipset Amlogic T5M de 2 GB, a latência de navegação e de troca de apps pode ser reduzida visivelmente cortando pela metade as escalas de animação padrão de 1.0x:

```bash
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put global window_animation_scale 0.5'
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put global transition_animation_scale 0.5'
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put global animator_duration_scale 0.5'
```

Para voltar ao padrão 1.0x:

```bash
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put global window_animation_scale 1.0'
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put global transition_animation_scale 1.0'
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put global animator_duration_scale 1.0'
```

### Recuperar RAM do YouTube original

Se você substituir o app original do YouTube por um cliente alternativo como o SmartTube (`org.smarttube.stable`, ~75 MB de RAM), desativar o `com.google.android.youtube.tv` original recupera quase ~500 MB de RAM (~395 MB do processo do app + ~100 MB do processo de recomendações) nesta TV de 2 GB:

```bash
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'pm disable-user --user 0 com.google.android.youtube.tv'
```
