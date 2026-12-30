> Tradução para o português do Brasil de [examples/hisense-u75-hengshan/README.md](../../../../examples/hisense-u75-hengshan/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense U75 / 75U75N / 65U7ESG (hengshan), Google TV 12

Notas sobre a placa `hengshan`, firmware `STT2.230310.002`. A primeira lista veio de um U75 da América Latina; as
notas do 75U75N são de uma unidade dos EUA (um dono, a partir de 2026-10-22); um relato de um 55U7N de 2026-10-24
(#1326) confirma a placa, o build e a troca do volume abaixo. Um 65U7ESG da Colômbia (2026-10-25) tem sua própria
lista, `debloat-65u7esg.txt`, e
[um jeito de manter os botões de aplicativos e a rampa de volume](#65u7esg-os-botões-de-aplicativos-e-a-rampa-de-volume-juntos).
Um 65U86LUA dos EUA (2026-11-09) tem `debloat-65u86lua.txt` e
[notas sobre como ler as configurações de imagem e som pelo log](#65u86lua-configurações-de-imagem-e-som-lidas-do-log).
Um 75U75LUA da América Latina (2026-11-15) tem `debloat-75u75lua.txt` e
[os botões do controle com um volume mantido que ainda faz rampa](#75u75lua-os-botões-do-controle-com-volume_pauses_filter).

## TV ao vivo e entradas

O aplicativo de TV ao vivo é `com.vt.tv.tvcenter`, e ele também reproduz as entradas HDMI: o menu Inputs do
launcher (tela inicial) lista HDMI 1 a 4, AV e Live TV, e uma linha HDMI abre
`com.vt.tv.tvcenter/.LiveTVMainActivity` naquela porta. HDMI e TV ao vivo dão capturas de tela vazias, como na
maioria dos aparelhos. O `config.json` daqui o define como `live_tv_package` e oculta o bloco dele.

## Tela

`wm size` informa um painel 3840x2160 com uma substituição de 1920x1080, e densidade 320: essa é a própria escala
de interface do firmware, não um experimento que sobrou. Deixe como está.

## O controle remoto

O controle do 75U75N ("SmartRC") pareia por Bluetooth e recorre ao infravermelho como alternativa: com o Bluetooth
desligado, os toques nas teclas vêm do receptor IR da TV e o D-pad continua funcionando. Os botões dele, lidos com
`getevent -lt` e `logcat`:

| Botão | Keycode | Sem assistente de teclas, depois que o launcherx é desativado |
|---|---|---|
| Netflix | não capturado | funciona |
| Input | não capturado | funciona |
| Engrenagem | 83 (`KEY_NOTIFICATION`, scancode 598) | nada: tecla global do launcherx |
| YouTube | 190 (`KEY_FN_F4`) | nada: tecla global do launcherx |
| Prime Video | 295 (`KEY_FN_F3`) | nada |
| Disney+ | 607 (`KEY_ZOOMIN`) | nada |
| Tubi | 606 (`KEY_ZOOMOUT`) | nada |

No caso de Prime Video, Disney+ e Tubi, a window policy consome a tecla e o `com.vt.tv.smartsense` pede ao
launcherx que abra o aplicativo com `com.google.global_button.ACTION_LAUNCH_APP`, endereçado ao launcherx, então
nenhum outro aplicativo pode atendê-lo. O `config.json` mapeia os cinco para o `HomeKeyService`
(`HOME_KEY_SERVICE=1`): a engrenagem abre o painel de configurações rápidas e os botões de aplicativos, seus
aplicativos.

Isso custa a rampa de volume. Com o assistente vinculado, manter o volume pressionado anda um passo por toque. Com
uma soundbar CEC, o log do 75U75N mostra por quê: o filtro de acessibilidade entrega as teclas de volume à window
policy, que envia o passo CEC e as consome, então nada se repete. A soundbar é o que o log daquela unidade explica,
não o que a perda exige: um 55U7N na mesma placa e build anda um passo por toque só com o `HomeKeyService` e
nenhuma soundbar no relato (#1326), e o log dele repete as linhas de botões de aplicativos acima (o
`GlobalKeyReceiver` recebe 295, 607 e 606 com o launcherx desativado e nada abre). A captura com a tecla mantida
pressionada não foi feita, então o passo CEC não está comprovado ali. O log e as escolhas estão em
[a nota sobre a repetição de teclas](../../devices/tcl-55p71b-g09-key-repeat.md). Reativar o launcherx para
atender os botões faz o Início voltar a ele neste firmware. O dono do 75U75N ficou com a rampa e roda sem o
assistente; o 65U7ESG mantém os dois, com o launcherx ligado atrás do launcher
([abaixo](#65u7esg-os-botões-de-aplicativos-e-a-rampa-de-volume-juntos)).

## Som por uma soundbar

Com uma soundbar em HDMI ARC/eARC e o controle de volume por HDMI-CEC ligado, a TV encaminha os toques de volume à
soundbar, e sua sobreposição de volume mostra apenas + e −. A soundbar devolve o nível por CEC
(`<Report Audio Status>` em `dumpsys hdmi_control`), mas este firmware não mostra um número para ele.

## 65U7ESG: os botões de aplicativos e a rampa de volume juntos

Uma quarta unidade: um Hisense 65U7ESG da Colômbia, um aparelho de mostruário, no mesmo device e build (incremental
`00.00.00.135`, patch de segurança 2025-05-01). Ele aplicou `debloat-65u7esg.txt` em 2026-10-25. O controle SmartRC
envia os códigos da tabela acima e preenche as duas lacunas: Netflix é 265 (`KEY_FN_F5`, scancode 470), atendido
pelo `com.mstar.netflixobserver` com o launcherx ligado ou desligado, e Input abre o menu de entradas próprio da
Hisense sem assistente.

A troca do volume deu o mesmo resultado nos alto-falantes da TV, sem soundbar: manter Volume Up pressionado por
cerca de 1,5 s deu 9 passos sem assistente e 1 com o `HomeKeyService` vinculado, lidos de
`dumpsys audio | grep adjustSuggestedStreamVolume`, em que todo passo vem `from android/WindowManager`. O
`consume_volume_keys` não ajuda aqui: a window policy pega a tecla de volume dentro do filtro de acessibilidade,
então o assistente nunca a recebe.

O que mantém os dois é deixar o launcherx ativado e fazer o assistente encaminhar a tela inicial dele, sem filtrar
teclas:

1. Mantenha o setupwraith desativado e reative o launcherx: `pm enable --user 0 com.google.android.apps.tv.launcherx`.
2. Defina estas duas chaves no tema (ou em `config.xml`):
   ```json
   { "key_filter": false, "stock_home_redirect": "com.google.android.apps.tv.launcherx" }
   ```
3. Instale o launcher com `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh`, para que o script
   deixe o launcherx ligado e vincule o assistente.

O launcherx então volta a atender YouTube, Prime Video, Disney+ e a engrenagem (o painel dele), a Netflix mantém o
próprio receiver, e uma tecla de volume mantida faz rampa (10 passos em cerca de 1,5 s com o assistente
vinculado). Um toque em Início mostra a tela inicial do Google TV por cerca de 0,4 s antes deste launcher; no boot
são cerca de 5 s, até a sondagem de boot do assistente. Depois de uma espera (o `STR_SUSPEND` da Hisense), o
launcher e o assistente continuavam ativos. Isso custa o que o launcherx custa: cerca de 300 MB de RAM e seus
serviços em segundo plano. Rode `tools/check.py` e `tools/restore.sh` com o launcherx como segundo argumento, já
que a lista o deixa de fora de propósito.

Outras notas daquela unidade:

- A TV digital da Colômbia é DVB-T2, então o `tv.mopa.ginga` (ISDB-Tb) e o `com.vt.tv.interactive`
  (`.atsc.InteractMainService`) não fazem nada lá; um canal de antena e o HDMI 1 reproduziram depois que ambos
  foram desativados.
- `net.vidaatv.hisense.android.tv` e `com.vidaa.oemtabcontentprovider` não estão instalados nele.
- O setupwraith era dono da rede Wi-Fi salva durante a configuração. O aparelho está na Ethernet integrada
  (`eth0`, `mt5896-gmac`), então a lista foi aplicada com `FORCE_SETUPWRAITH=1` e a rede salva foi descartada. O
  setupwraith também guarda um `CastInfoProvider` aqui; a transmissão não é usada nesta unidade, então o efeito de
  desativá-lo sobre a transmissão não foi testado.
- O AirPlay fica em `com.mediatek.AirplayAPK`, `com.mediatek.airplaydaemon` e
  `com.mediatek.partner.airplay_sys`. Desligado em Configurações > Sistema > AirPlay e HomeKit
  (`persist.sys.vt.tv.airplay.enable=0`), o aparelho para de anunciar `_airplay`, mas os dois processos do AirPlay
  ainda ocupam cerca de 167 MB e ele ainda anuncia `_hap` (HomeKit).
- O DNS privado funciona neste aparelho: com `dns.adguard-dns.com`, HBO Max, YouTube, Netflix, Disney+ e Prime
  Video reproduziram.
- O modo loja já estava desligado nesta unidade de mostruário (`persist.sys.vt.storemode=false`); desativar
  `com.vt.storemode` não mudou nada visível.

## 65U86LUA: configurações de imagem e som, lidas do log

Uma quinta unidade: um Hisense 65U86LUA dos EUA, no mesmo device e build (incremental `00.00.00.166`, patch de
segurança 2026-02-05), com uma soundbar Dolby Digital no HDMI 1 (ARC). Ele aplicou `debloat-65u86lua.txt` em
2026-11-09 e mantém a tela inicial própria do Google TV: nenhum outro launcher está instalado. Tudo abaixo é
daquela única noite.

### Como isso foi testado

- **Configurações e propriedades, antes e depois.** A `settings list` dos três namespaces e o `getprop` foram
  salvos, o dono mudou uma opção de imagem com o controle, e as duas cópias foram comparadas.
- **O log.** `logcat -d -t '<time>'` de logo antes de cada passo, lido em busca do que o aplicativo de
  Configurações enviou e do que o middleware da TV aplicou.
- **Reprodução de cada tipo de sinal.** Um vídeo do YouTube para SDR, um vídeo HDR no YouTube para HDR10 e um
  filme Dolby Vision no Disney+, cada um iniciado por ADB e deixado reproduzindo por cerca de 30 segundos antes de
  o log ser lido. Nenhuma fonte HDMI e nenhuma antena foram conectadas, então essas entradas não foram testadas.
- **Mudanças de pacotes, uma de cada vez,** cada uma seguida de uma verificação do Início, do processo
  `com.vt.tv.smartsense`, da rede Wi-Fi salva e do log em busca de travamentos, depois uma reinicialização e as
  mesmas verificações de novo. Uma segunda reinicialização seguiu o único pacote que foi reativado.

### Onde ficam as configurações de imagem

Não nas configurações do Android. Mudar Motion Enhancement de Off para Smooth para Film não mudou nenhuma
configuração nem propriedade. O aplicativo de Configurações chamou o middleware da Hisense em vez disso, e o log
mostra a chamada e o valor:

```
setMemc.vt_hs_av_service D.Buffer(8 bytes): { 04 00 00 00 01 00 00 00}     <- Smooth
setMemc.vt_hs_av_service D.Buffer(8 bytes): { 04 00 00 00 02 00 00 00}     <- Film
HISMW@videoctrl: [UpdateMemcMode:9904] [video ctrl] update memc value: 2, ret = 0.
```

Portanto, 0 é Off, 1 é Smooth e 2 é Film, e não se encontrou nada executável a partir do `adb shell` que defina
isso: o controle remoto é o jeito de mudar. Ler é outra história. Cada vez que um fluxo começa, o middleware
registra cada item de imagem que aplica, então o valor em vigor para o que está reproduzindo pode ser conferido sem
olhar a tela:

```
HISMW@PqBunchCtrl: [DumpPqBunch:269] [12/22] pqItem: '8:MEMC', size: 4, value = 0.
HuiVout : [_HUI_VOutProcessPqBunch:7302]: PqBunch MJC_Effect: id = [8] PqData = [0]
TvRenderServiceCallback: HdrType = HDR10
```

O mesmo dump lista `6:NR`, `7:MPEG_NR`, `23:AIPQ`, `25:SUPER_RES`, `5:SHARPNESS`, `11:DYN_CONTRAT`,
`26:DECONTOUR` e os demais. Os valores são mantidos por fonte, por tipo de HDR e por modo de imagem, então uma
leitura cobre uma combinação: nesta unidade, SDR, HDR10 e Dolby Vision nos aplicativos de streaming mostravam cada
um `MEMC` 0. Os padrões de fábrica para cada combinação estão em `tv_picture_setting_default_values.json` em
`/vendor/tvconfig/config/app/`, legível pelo shell: `MJC_Effect` (suavização de movimento) é `Middle` em sete das
quinze vagas de modo de imagem para SDR, por isso um aparelho que parece certo em um aplicativo pode suavizar em
outro.

### O que o `com.vt.tv.aipq` faz

Lido do APK dele com jadx. Ele observa o aplicativo em primeiro plano e liga a "AIPQ scene detection" para
aplicativos de uma lista de nomes que ele baixa da Hisense, e só atua enquanto duas configurações globais são ambas
1: `picture_aipq_kill_switch` (padrão 1, reescrita a partir da lista baixada) e `picture_aipq_smart_scene`
(padrão 0). Nenhuma estava definida nesta unidade, e apenas o `.EmptyService` dele estava rodando. Em Dolby Vision,
o middleware desliga a imagem com IA por conta própria (`ai pq locked off due to dolby vision picture mode`).

### Som para uma soundbar que só aceita Dolby Digital

Com Digital Audio Output em pass-through, um filme do Disney+ em Dolby Digital Plus chegou à soundbar como PCM:
a soundbar não aceita Plus, então não havia nada a repassar. O log nomeia as três partes:

```
Input format(0x2,EAC3), user output setting(Bypass).
AVR cap: LPCM(ch:0) DD(1) DDP(0) DDP_ATMOS(0,byte3:0x0) ...
DigitalOutputFormat Spdif(1,PCM), ARC(1,PCM), eARC(0,Not Connected)
```

Com Configurações > Som > Digital Audio Output em Dolby Digital, o mesmo filme saiu como
`ARC(2,DD), Enc(2,DD)`. Essa configuração codifica tudo: um vídeo do YouTube (Opus, decodificado para PCM) também
saiu como Dolby Digital, então fontes estéreo são comprimidas mais uma vez no caminho. A linha `AVR cap` é o jeito
mais rápido de ver o que uma soundbar nesta placa aceita.

### Operando os aplicativos por ADB

A Netflix dá capturas de tela de 0 byte, menus inclusive, e um intent `http://www.netflix.com/watch/<id>` abriu o
aplicativo sem iniciar o título, então não dá para conduzi-la às cegas. Os menus do Disney+ saem normalmente nas
capturas (só o vídeo fica preto) e podem ser percorridos com
`tools/tv.py --screenshot shots/01.png DPAD_DOWN`. Uma reinicialização trouxe o ADB na porta 5555 de volta
sozinho.

### Outras notas daquela unidade

- O dono desativou o `com.vt.tv.customerlauncher` (`OEMConfig`) e limpou os dados do
  `com.google.android.apps.tv.launcherx`; a aba "Hisense" no topo da tela inicial sumiu. Uma fileira "Sponsored"
  abaixo de Continuar assistindo também tinha sumido naquela noite. Não se estabeleceu qual passo a removeu: a
  página inicial é montada a partir de uma resposta do servidor, e nenhuma chave para essa fileira foi encontrada
  nas strings do APK do launcher.
- `com.vt.tv.aipq`, `com.vt.tv.smartservice` e `com.vt.tv.ai_sense` foram desativados um de cada vez, e a
  reinicialização depois deles foi normal: Início, Wi-Fi, ARC e reprodução voltaram, e o log teve um
  `Unable to start service ... com.vt.tv.smartservice/...SmartService ... not found` e nenhum travamento. O
  `debloat.txt` mantém os dois primeiros e alerta contra o terceiro, e um único boot não responde a isso, então a
  lista deixa os três comentados. O `com.vt.tv.ai_sense` foi reativado na mesma noite, e a reinicialização depois
  disso também foi normal.
- O `tools/tv.py --pull` não buscou arquivos em `/vendor/tvconfig/` nem em `/product/overlay/` nesta unidade,
  enquanto `tools/tv.py "cat <file>"` leu os de `/vendor/tvconfig/`.

## 75U75LUA: os botões do controle com `volume_pauses_filter`

Uma sexta unidade: um Hisense 75U75LUA da América Latina, no mesmo device e build (incremental `00.00.00.132`),
no Wi-Fi, apenas com controle infravermelho (`MTK Smart TV IR Receiver`, sem controle Bluetooth). Ele aplicou
`debloat-75u75lua.txt` em 2026-11-15, com o launcherx e o setupwraith desativados e este launcher como Início.

### Os botões

Lidos com `getevent -lt` no nó do receptor IR enquanto o dono apertava cada botão no controle de verdade:

| Botão | Tecla evdev (scancode) | Keycode | Com o launcherx desativado |
|---|---|---|---|
| YouTube | `KEY_FN_F4` | 190 | nada |
| Prime Video | `KEY_FN_F3` | 295 | nada |
| Disney+ | `KEY_ZOOMIN` | 607 | nada |
| Tubi | `KEY_ZOOMOUT` | 606 | nada (o Tubi está desativado nesta unidade) |
| Input | `KEY_F14` (184) | não lido | nada |
| Engrenagem | `KEY_NOTIFICATION` | 83 | nada |
| Netflix | `KEY_FN_F5` | 265 | funciona |

Os keycodes são os da [tabela acima](#o-controle-remoto): os nomes evdev coincidem. O toque em Prime Video foi seguido
0,6 s depois por uma linha `KEY_F20` que nenhum outro botão produziu; isso não foi investigado.
`dumpsys window policy` encaminha `KEYCODE_BUTTON_3` (YouTube) e `KEYCODE_NOTIFICATION` (engrenagem) para o
`GlobalKeyListener_Receiver` do launcherx, então nada mais os recebe depois que ele é desativado.

Diferente do 65U7ESG, o Input não fez nada aqui sem assistente. `com.android.tv.action.VIEW_INPUTS` é atendido
pelo menu de entradas próprio da Hisense (`com.vt.tv.input/.view.activity.MainActivity`), então
`handle_view_inputs` só adicionaria um seletor. Mapear o botão pelo scancode para essa activity traz o menu de
volta.

### O que foi definido

Em `launcher/app/src/main/res/values/config.xml` (cada chave aqui pode, em vez disso, ir no `config.json` de um
tema):

```json
{
  "app_keys": [
    "190:com.google.android.youtube.tv",
    "295:com.amazon.amazonvideo.livingroom",
    "607:com.disney.disneyplus",
    "scan:184:com.vt.tv.input/.view.activity.MainActivity"
  ],
  "settings_key_keycodes": [83],
  "settings_key_panel": true,
  "volume_pauses_filter": true
}
```

instalado com `HOME_KEY_SERVICE=1 launcher/build-and-install.sh` (`-HomeKeyService` no Windows).

### A rampa de volume

Antes do assistente, um Volume Up mantido fazia rampa. Com o `HomeKeyService` vinculado e
`volume_pauses_filter` ligado, o dono apertou cada botão mapeado no controle de verdade e todos funcionaram
(YouTube, Prime Video e Disney+ abriram, Input abriu o menu de entradas da Hisense, a engrenagem o painel de
configurações do launcher), e um toque em Volume Up seguido de manter pressionado fez a rampa. É a primeira vez que
a chave foi usada nesta placa: as outras unidades daqui escolheram entre os botões e a rampa, ou mantiveram o
launcherx ativado atrás de `stock_home_redirect`, que mostra a tela inicial do Google TV por um momento a cada toque
em Início. O dono recusou isso por esse motivo.

Não verificado: manter pressionado sem um toque antes (as notas da chave esperam um passo), uma soundbar ou o
volume por HDMI-CEC, e os botões depois de uma reinicialização com o assistente ligado.

### Outras notas daquela unidade

- O setupwraith era dono da rede Wi-Fi em que a TV estava. O dono esqueceu a rede nas Configurações e conectou-se
  de novo; o `dumpsys wifi` então a mostrou criada por `com.android.tv.settings`, e desativar o setupwraith deixou
  o Wi-Fi e o ADB ativos. A transmissão não foi testada depois.
- Dois aplicativos do Deezer foram instalados pela Play Store: `deezer.android.tv` (versão 4.4.2, o antigo
  aplicativo de TV, que já não funcionava para o dono) e `deezer.android.app` (o atual). O dock usa o segundo.
- Fechando o ADB: com as autorizações de depuração revogadas e a Depuração USB desligada, e depois uma
  reinicialização, o `tools/adb-closed.py` ainda encontrou a porta 5555 aberta, e a Depuração USB aparecia ligada de
  novo nas Opções do desenvolvedor. Desligada uma segunda vez e com reinicialização, a porta recusou a conexão.
- O DNS privado funciona neste aparelho: com `dns.adguard-dns.com`, a TV o validou e o YouTube carregou.
