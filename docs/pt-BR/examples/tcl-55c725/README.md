> Tradução para o português do Brasil de [examples/tcl-55c725/README.md](../../../../examples/tcl-55c725/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55C725

A QLED de 55" da TCL da série C725 (device `BeyondTV4`, produto `G03_4K_GB`, string do modelo "Smart TV Pro",
Realtek `rtd288o`, família de software R51MT05), 2 GB de RAM, 10 GB de `/data`. Android TV 11 (SDK 30) rodando
o launcher do Google TV (`launcherx`), build `RP1A.200622.001`, software `V8-R51MT05-LF1V620`. Unidade
italiana, na Ethernet com o Wi-Fi desligado. Dois controles: o **TCL RC902V** Bluetooth (aparece como
`TCL_RC902V_U1`) e o **TCL RC802NU YUI1** infravermelho.

Com debloat feito e rodando o launcher deste repositório como Início, configurada e conferida em uma unidade real
em 2026-10-20/21, incluindo um reinício. Nada é desinstalado; o `debloat.txt` lista cada pacote desativado e o
motivo. Listas mais próximas: [`tcl-43c645/`](../../../../examples/tcl-43c645/) (mesmo software R51MT05, launcherx) e
[`tcl-65c725/`](../../../../examples/tcl-65c725/) (mesma série e device BeyondTV4, mas com o `tvlauncher` mais antigo).

Todos os comandos rodam a partir da raiz do repositório com o IP da TV em `TV_HOST`, e precisam do ADB ligado:
Configurações > Sistema > Sobre > pressione Versão do Android TV OS 7 vezes, depois Opções do desenvolvedor >
Depuração USB, e aceite o pedido. A porta 5555 estava aberta sem pareamento por Depuração sem fio;
`ro.adb.secure=1`.

## Instalação

```bash
TV_HOST=<tv-ip> tools/disable.sh examples/tcl-55c725/debloat.txt
TV_HOST=<tv-ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh <your theme folder>      # with the config.json below
```

Defina a proteção de tela antes de o dreamx sair:
`tools/tv.py 'settings put secure screensaver_components com.android.dreams.basic/.Colors'`
(ou `com.gathin.tvhome/.ClockDream`). Depois confira que o serviço de botões do controle está **vinculado**, não
só ativado (veja Peculiaridades): `tools/tv.py 'dumpsys accessibility' | grep 'Bound services'`.

## Desfazer

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/tcl-55c725/debloat.txt com.google.android.apps.tv.launcherx
```

## O que mudou

**Desativados nesta passagem** (12): o conteúdo da tela inicial da TCL (`tclhome_passive`) e o navegador "TCL
Channel" (`waterfall.overseas`), o `partnersetup` do Google e o instalador automático de pré-instalação
`gtvpai`, o `onetimeinitializer`, a sincronização de agenda, o navegador de teste WebView do AOSP, o WebView da
própria TCL (as Configurações da TV e os apps da TCL continuaram funcionando, sem falhas no log), Play Filmes,
Play Games, TCL T-Cast e o modo ambiente. Depois a instalação do launcher desativou o `launcherx`.

**Já encontrados desativados** e mantidos na lista (16), todos das listas `tcl-43c645` ou `tcl-g10`: análise de
dados da TCL (`com.tcl.bi`), canais FAST, app show, personalizador de parceiro, adesivo de loja, caixa de
mensagens, guard, ajuda de teclas, contrato de usuário, e-manual, central de mídia USB, o painel, Rakuten TV,
feedback do Google, TalkBack e o assistente de configuração. Também encontrados desativados e deixados fora da
lista porque não foram conferidos um a um: `factory.view` (que a lista da 43C645 manda manter), galeria,
navegador, câmera, mensagens, central de usuário, Alexa, logkit, YouTube Music, spooler de impressão,
atualizações dinâmicas do sistema.

**Mantidos de propósito:** Netflix, YouTube, Prime Video e todo app instalado pelo usuário; busca por voz
(`katniss` do Google e `com.tcl.assistant`); Chromecast, Miracast; o atualizador de firmware da TCL
(`versionUpdateApp`); o controle remoto pelo celular do Google TV; a Game Bar; o T-solo (áudio da TV para fones
Bluetooth); TV ao vivo e HDMI.

Verificados após cada lote: Home, TV ao vivo, Ethernet. Depois do reinício, o Início, os 13 pacotes desativados
(incluindo o launcherx), o serviço de botões vinculado e a Ethernet continuavam todos no lugar.

## Botões do controle: remapeados

Com o `launcherx` desativado, os botões de apps, TV, Settings e o do teclado numérico não faziam nada. A TCL
envia keycodes próprios, e só o launcher original os atendia. O `HomeKeyService` (`HOME_KEY_SERVICE=1`) os
traz de volta a partir de `app_keys` e `settings_key_keycodes`, casados por **keycode**, então uma entrada cobre
os dois controles.

Os keycodes foram lidos com uma linha de log temporária no serviço de acessibilidade do launcher; os nomes vêm
dos layouts de teclas da TV, `/system/usr/keylayout/Generic.kl` (Bluetooth) e `mtkinp.kl` (IR), ambos legíveis
aqui. Cada botão foi confirmado com os controles reais.

| Botão | scancode RC902V (BT) | scancode RC802NU YUI1 (IR) | Nome TCL | Keycode | Mapeado para |
|---|---|---|---|---|---|
| Netflix | 242 | 758 | `TCL_NETFLIX` | **4062** | `com.netflix.ninja` |
| YouTube | 245 | — | `TCL_YOUTUBE` | **4065** | `com.google.android.youtube.tv` |
| Prime Video | 752 | 752 | `TCL_PRIMEVIDEO` | **4099** | `com.amazon.amazonvideo.livingroom` |
| TV / guia | 365 | — | `TCL_EPG` | **4001** | `com.tcl.tv` (TV ao vivo) |
| TV (IR) | — | 456 | `TCL_QUICK_MENU` | **4020** | `com.tcl.tv` (TV ao vivo) |
| Settings (engrenagem) | 233 | 561 | `TCL_SET` | **4077** | configurações da TV |
| Teclado numérico | 235 | — | `TCL_NUMBER` | **4056** | `com.tcl.suspension` (painel rápido TCL), por escolha de quem é dono |
| Input | — | 471 | `TV_INPUT` | 178 | funciona sem ajuda (`com.tcl.suspension`) |

O RC902V informa os mesmos ids Bluetooth (vendor `0x0417`, product `0x0304`) que o RC833 da TCL 43P7K
(firmware G10), e Netflix, YouTube, Prime Video e TV enviam os mesmos keycodes. A engrenagem difere: 4077 aqui,
83 naquele firmware. **Não** ative também o `InputKeyService`, porque ele lê `app_keys` igualmente e todo botão
de app abriria o app duas vezes.

O tema usado nesta unidade (`config.json`, com `themes/aurora/wallpaper.jpg` como `wallpaper.jpg`):

```json
{
  "dock_apps": ["com.netflix.ninja", "com.google.android.youtube.tv", "com.disney.disneyplus", "com.amazon.amazonvideo.livingroom"],
  "hidden_apps": [],
  "live_tv_package": "com.tcl.tv",
  "columns": 4,
  "background_color": "#070A14",
  "wallpaper": true,
  "settings_key_keycodes": [4077],
  "app_keys": ["4062:com.netflix.ninja", "4065:com.google.android.youtube.tv", "4099:com.amazon.amazonvideo.livingroom",
               "4001:com.tcl.tv", "4020:com.tcl.tv", "4056:com.tcl.suspension"]
}
```

### Unidade brasileira: o controle RC902V_M2

Uma segunda 55C725 no mesmo firmware (`V8-R51MT05-LF1V620`, fingerprint
`TCL/G03_4K_GB/BeyondTV4:11/RP1A.200622.001/AR09:user/release-keys`), Brasil, no Wi-Fi, configurada em
2026-10-21 com o mesmo `debloat.txt` e conferida depois de um reinício. O controle Bluetooth dela aparece como
`TCL_RC902V_M2` e tem seis botões de apps: Netflix, Prime Video, **Globoplay**, **Disney+**, YouTube e
**TCL**. Com o `launcherx` desativado, nenhum deles fazia nada. Scancodes de `tools/tv.py 'getevent -lt'`
(nomes de `Generic.kl`):

| Botão | Scancode | Nome TCL |
|---|---|---|
| Netflix | 242 | `TCL_NETFLIX` (também chega por IR como 758 no `mtkinp`) |
| YouTube | 245 | `TCL_YOUTUBE` |
| Prime Video | 752 | `TCL_PRIMEVIDEO` |
| Globoplay | 586 | `TCL_GLOBO_PLAY` |
| Disney+ | 762 | `TCL_DISNEY` |
| TCL | 227 | `TCL_QUICK_MENU` |

Os keycodes que o Android dá ao Globoplay e ao Disney+ são próprios da TCL e não aparecem em nenhum log aqui,
então eles são mapeados por scancode. Um botão pode abrir qualquer app instalado, não só o próprio; nesta
unidade, Prime e Globoplay foram para apps que quem é dono usa, e o botão TCL para uma porta HDMI com uma
entrada `input:` (precisa da mudança no launcher da
[#766](https://github.com/Gathin23/cleanyourtv/pull/766)). HDMI 1 a 4 são `…/HW1413744128`, `…/HW1413744384`,
`…/HW1413744640` e `…/HW1413745664` (`hdmi_port=N` em `dumpsys tv_input`); `…/HW1413743104` é AV. Todos os
seis foram confirmados com o controle real.

```json
"app_keys": ["scan:242:com.netflix.ninja", "scan:245:com.google.android.youtube.tv",
             "scan:762:com.disney.disneyplus", "scan:752:com.amazon.amazonvideo.livingroom",
             "scan:586:com.globo.globotv",
             "scan:227:input:com.tcl.tvinput/.passthroughinput.TvPassThroughService/HW1413744640",
             "4062:com.netflix.ninja", "4065:com.google.android.youtube.tv",
             "4001:com.tcl.tv", "4020:com.tcl.tv", "4056:com.tcl.suspension"]
```

**No Wi-Fi, confira quem é dono das redes salvas antes de o setupwraith sair.** Aqui a rede em uso tinha sido
salva na primeira configuração, então `tools/disable.sh` pulou o setupwraith. Esquecê-la e conectar de novo nas
Configurações a passou para `com.android.tv.settings`, mas uma rede salva antiga, fora de alcance, ainda
pertencia ao setupwraith e o manteve pulado: `cmd wifi list-networks` as lista, e `cmd wifi forget-network <id>`
removeu essa, depois do que a lista desativou o setupwraith com o Wi-Fi ainda ativo.

### TCL 65C655 Pro: o controle BT_RC813_MA

Uma unidade de 65" no mesmo build (`TCL/G03_4K_GB/BeyondTV4:11/RP1A.200622.001/AR09:user/release-keys`,
`V8-R51MT05-LF1V620`, 2 GB), no Wi-Fi, configurada em 2026-10-23. O mesmo `debloat.txt` foi aplicado em cinco
lotes com uma captura de tela após cada um, o launcher instalado com `-HomeKeyService` e a TV reiniciada três
vezes: nada voltou a ligar no boot. Deixados ligados: a central de mídia USB e o modo ambiente (escolha de quem
é dono) e o painel (não testado).
Netflix, Prime Video e YouTube Music foram desligados por escolha, então os botões deles abrem outros apps aqui.

- **Deixe o `com.google.android.tv.remote.service` ligado se você usa voz.** Ele também hospeda o
  `AtvSearchAssistantService`. Com ele desativado, o botão de microfone do controle parou de funcionar;
  reativá-lo trouxe a voz de volta sem reiniciar.
- **O setupwraith era dono da rede em uso.** Esquecê-la e conectar de novo nas Configurações a passou para as
  Configurações, e a lista então desativou o setupwraith com o Wi-Fi ainda ativo.

O controle Bluetooth aparece como `BT_RC813_MA`. Os botões de apps dele enviam os mesmos scancodes que o
RC902V e o RC902V_M2 acima, lidos com `tools/tv.py 'getevent -lt'` e mapeados por scancode. Todos foram
confirmados com o controle real. Home envia um `KEY_HOMEPAGE` comum e Input funciona sem ajuda.

| Botão | Scancode | Nome Linux |
|---|---|---|
| YouTube | 245 | `KEY_DISPLAY_OFF` |
| Netflix | 242 | `KEY_VIDEO_PREV` |
| Prime Video | 752 | `KEY_PRIMEVIDEO` |
| TCL Channel | 227 | `KEY_SWITCHVIDEOMODE` |
| Settings (engrenagem) | 233 | `KEY_FORWARDMAIL` (`settings_key_scancodes`) |

```json
"settings_key_scancodes": [233],
"app_keys": ["scan:245:com.google.android.youtube.tv", "scan:242:com.stremio.one",
             "scan:752:com.crunchyroll.crunchyroid",
             "scan:227:input:com.tcl.tvinput/.passthroughinput.TvPassThroughService/HW1413744640"]
```

`settings_key_scancodes` existe apenas no `config.xml` (um tema não pode definir scancodes). HDMI 1 a 4 têm os
mesmos ids de entrada da unidade brasileira.

Três coisas vistas nesta unidade, ainda não conferidas nas outras:

- **O serviço de botões é desligado a cada boot.** Depois de cada um de três reinícios,
  `settings get secure accessibility_enabled` estava em `0` e `dumpsys accessibility` mostrava
  `Bound services:{}`, com `com.gathin.tvhome/.HomeKeyService` ainda listado. Voltar só a flag para `1` não o
  vinculou; limpar a lista e gravá-la de novo (como o `build-and-install` faz) vinculou. Até isso ser
  corrigido, os botões remapeados precisam dessa alternância por ADB depois de cada vez que a TV liga. É o mesmo
  estado da [#1047](https://github.com/Gathin23/cleanyourtv/issues/1047) (docs/TROUBLESHOOTING.md).
- **Com o `HomeKeyService` vinculado, um toque de volume move dois passos.** Manter pressionado ainda repete, e
  com o serviço desvinculado um toque volta a ser um passo. O `getevent` mostra um único toque por apertada,
  então o firmware parece aplicar a tecla de volume tanto antes do filtro quanto quando o serviço a devolve.
- **Logo depois do `build-and-install`, o Início deixava na tela o app anterior ou a imagem HDMI.** O launcher
  tinha o foco, mas `dumpsys activity a` o mostrava com `mOccludesParent=false`, então o app de baixo ficava
  `PAUSED` e visível (e a imagem HDMI continuava tocando). `am force-stop com.gathin.tvhome`, ou um reinício,
  resolveu: a instância seguinte tinha `mOccludesParent=true`, e o Início funcionou a partir de apps, HDMI e
  Configurações.

Memória do launcher nesta unidade: cerca de 23 MB PSS, com cerca de 430 MB de RAM disponível no Home.

## Entradas

Cinco entradas de TV são publicadas: o sintonizador `com.tcl.tvinput/.TDTVInputService/HW1413742848` e quatro
passthroughs HDMI, `com.tcl.tvinput/.passthroughinput.TvPassThroughService/HW1413743104`, `…HW1413744128`,
`…HW1413744384` e `…HW1413744640`, que o `com.tcl.tv` abre. O menu de Entradas do launcher mostra os rótulos
definidos nas configurações da TV (aqui "XBOX · HDMI 2", "PS3 · HDMI 3") e o estado da conexão, e deixa de fora
as entradas ocultadas lá (`tv_input_hidden_inputs`). É por isso que só duas linhas HDMI aparecem nesta unidade.

## Recursos

Depois das mudanças, launcher com o papel de parede aurora, 4 por fileira:

| | Usado | Livre |
|---|---|---|
| RAM (2 GB) | ~1,55 GB | ~490 MB disponíveis |
| Swap (1 GB) | ~130 MB | ~900 MB |
| `/data` (10 GB) | 2,5 GB | 7,4 GB |
| Launcher (`com.gathin.tvhome`) | ~78 MB PSS | |

Antes das mudanças havia 370 MB disponíveis, mas isso foi lido em um momento diferente, então não é um número
limpo de antes/depois. A CPU não foi medida em repouso: a leitura feita 2 minutos após o boot (~16%) só mostra
apps iniciando.

## Peculiaridades do firmware

- **O serviço de botões pode continuar ativado, mas desvinculado**, depois que o launcher é reinstalado e o tema
  enviado: `enabled_accessibility_services` o lista, e `dumpsys accessibility` mostra `Bound services:{}`. O
  Android só o vincula de novo quando a lista muda, então defina-a como `""` e depois de volta para
  `com.gathin.tvhome/.HomeKeyService`.
- **O sideload funciona.** Todo app instalado pelo usuário aqui é um APK dividido. Reinstalar um com uma sessão
  de instalação que grava todas as partes (`pm install-create -r` / `install-write` / `install-commit`) deu
  certo, e o launcher também. A transferência em base64 do launcher passou na verificação md5 aqui, diferente
  do que ocorreu na 43C645.
- **Capturas de tela** voltam vazias enquanto a TV ao vivo ou o HDMI está na tela; confira
  `dumpsys activity activities | grep mResumedActivity`.
- `dumpsys window policy` lista teclas globais para pacotes que esta TV não tem (`com.android.tv`,
  `com.realtek.tv.*`); nenhum deles é o das teclas de apps do launcher original.
