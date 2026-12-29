> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mooq0-android11.md](../../devices/xiaomi-mitv-mooq0-android11.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MOOQ0 (croods): firmware europeu da P1 de 43 polegadas

Android TV 11, build `RTM4.220307.164.8835`, placa `m7632`, 1,7 GiB de RAM. A
[lista MOOQ0](../../../examples/xiaomi-mitv-mooq0/debloat.txt) existente é para o Android TV 10. Aplicamos um
subconjunto selecionado neste build do Android 11 e a TV continuou utilizável, inclusive depois de um reinício.
Isto não é uma afirmação de que todas as entradas da lista foram testadas: apps opcionais foram mantidos por
escolha e alguns nomes de pacotes da lista não estão instalados neste firmware.

## Launcher e funções da TV

Quem é dono usa o Projectivy como launcher. A entrada de TV da MediaTek e os serviços principais de TV, o
pareamento do controle Bluetooth e o serviço de teclas de atalho foram mantidos ativados. Quem é dono também
manteve o Miracast, o Mi Cast e os players de mídia USB disponíveis; a reprodução e o espelhamento não foram
testados de novo separadamente neste firmware.

## Netflix

Desativar a Netflix para o usuário 0 não sobreviveu a um reinício neste build: o firmware a liga de novo, então
deixe a linha dela comentada.

`NetflixObserver` não é um pacote instalado separado aqui: o receptor e os componentes de launcher dele ficam
dentro de `/system/priv-app/TvServices/TvServices.apk`, pacote `com.mediatek.tv.service`. O receptor da tecla
Netflix trata o keycode global 265. O receptor de boot atualiza a contagem de teclas dele; a inspeção deste APK
não encontrou código que reative a Netflix. Mantenha `com.mediatek.tv.service` ativado, porque ele também
fornece funções principais de TV e do controle.

## Build `8313` com o controle russo de varejo

Uma segunda unidade P1 43", Android TV 11, build `RTM4.220307.164.8313` (`release-keys`),
`ro.config.low_ram=true`, 1,7 GB de RAM. O Início original era `com.google.android.tvlauncher`;
`com.mitv.tvhome.atv` (PatchWall) podia ser aberto, mas não respondia ao Home. `com.duokan.factorytest` não está
instalado neste build.

O que foi feito: 29 pacotes desativados no total, dos quais 16 vieram da
[lista MOOQ0](../../../examples/xiaomi-mitv-mooq0/debloat.txt) em dois lotes com uma captura de tela após cada um
(telemetria e promoções, depois serviços em segundo plano, apps pré-instalados, Miracast e Mi Cast) e mais 4
depois que o launcher passou a ser o Início (PatchWall, `michannel`, a proteção de tela ambiente do Google,
`tvrecommendations`). Outros oito já estavam desativados quando o trabalho começou, entre eles Netflix e Prime
Video, e o launcher original foi desativado pelo `launcher/build-and-install.sh` depois que o novo foi
confirmado como Home. Quem é dono manteve o Chromecast, as atualizações de firmware, os players de mídia USB, o
Mi TV+ e o assistente de voz. Depois de um reinício, `pm list packages -d` estava idêntico (29 antes, 29 depois)
e o Início ainda resolvia para o novo launcher. A Netflix tinha sido desativada por quem é dono antes de a lista
ser aplicada e continuou desativada nesse único reinício, diferente da unidade `8835` acima.

### O controle não tem botão Input

O controle russo de varejo tem Power, o assistente de voz, um anel com OK, um botão PatchWall (quatro
quadrados), Voltar, Home, quatro botões de apps (Netflix, Okko, ivi, KinoPoisk) e volume. Não há botão Input ou
Source, então `input_key_keycodes` 130 e `handle_view_inputs` da seção acima não têm o que mapear neste
controle. O `getevent -lt` informou cinco teclas diferentes para os cinco botões abaixo do anel, na ordem em que
foram pressionados: `KEY_WWW`, `KEY_VIDEOPHONE`, `KEY_COFFEE`, `KEY_LOGOFF`, `KEY_CONTROLPANEL`. Qual tecla
pertence a qual botão foi deduzido dessa ordem e não foi conferido um botão de cada vez. Com o PatchWall
desativado, nenhum desses botões faz nada.

### Um serviço de teclas custa o volume mantido pressionado

Com `INPUT_KEY_SERVICE=1`, o `InputKeyService` do launcher foi ativado e manter o volume para cima pressionado
não repetia: um passo por toque. Com o serviço desligado, manter o volume para cima e para baixo repetia
normalmente. Conferido à mão com o controle real, nessa ordem, nesta única unidade. É a mesma troca do TCL
G09 (`docs/devices/tcl-55p71b-g09-key-repeat.md`), então deixe o serviço desligado aqui, a menos que você
prefira ter os botões de apps mapeados em vez do volume mantido pressionado.

### Uma terceira unidade 8313 (2026-11): o conjunto opcional e o launcher de referência

Mesmo build `RTM4.220307.164.8313`, varejo russo, uma sessão. 32 pacotes desativados ao todo: 28 entradas da
[lista MOOQ0](../../../examples/xiaomi-mitv-mooq0/debloat.txt) em cinco lotes com uma captura de tela após cada
um, `com.xiaomi.amazon.alexa`, Netflix e Prime Video (esses três já estavam desligados quando a sessão
começou), e o launcher original pelo script `launcher/build-and-install.sh`, depois que o launcher de referência
era o Home. Todos eles continuaram desativados depois de um reinício e de um desligamento forçado. Por escolha
de quem é dono, o assistente (`com.google.android.katniss`) e o Chromecast
(`com.google.android.apps.mediashell`) foram desligados além do conjunto de espelhamento/mídia que a unidade
5135 usou (cabeçalho da lista); o atualizador de firmware, os players de mídia USB e os apps de streaming de
quem é dono ficaram ligados. A Netflix continuou desligada após o reinício e o desligamento forçado neste build,
como na primeira unidade 8313 e diferente da `8835`.

O Início passou para o próprio `launcher/`, não para o Projectivy: o script de instalação só desativou o launcher
original depois que `dumpsys activity activities` o mostrou como o app em foco, e ele continuava sendo o Início
depois do reinício e do desligamento forçado. A pílula de Entradas lista HDMI 1-3, AV e TV ao vivo. A proteção de
tela foi apontada para `com.gathin.tvhome/.ClockDream` antes de `com.mitv.dream` ser desligado, a ordem que a nota
da #81 no cabeçalho da lista descreve, e o dream continuou desligado. A dock tem os cinco apps de quem é dono em
cinco colunas, definidos no próprio config.xml do launcher para esta TV, então nenhuma dock vira padrão para
todos os donos de MOOQ0.

Controle, conferido à mão com os botões reais: os botões dos apps Okko, ivi e KinoPoisk funcionam; o botão
Netflix não faz nada com a Netflix desligada; o botão PatchWall e o microfone não fazem nada com o PatchWall e o
katniss desligados; o volume mantido ainda repete sem nenhum assistente de teclas ativado - o outro lado da troca
acima. Depois de ligar, a TV vai para a última entrada em vez do Início (#81); apertar Home traz o launcher de
volta.

## Canal +/- avança dois canais: HbbTV (unidade espanhola, build `8835`)

Uma MOOQ0 de varejo espanhola no `RTM4.220307.164.8835`, uma sessão (2026-11), controle Bluetooth. Um toque em
Canal + no controle real mostrou o banner de informações do próximo canal, sem imagem, e cerca de 1,5 s depois a
TV pulou para o canal seguinte a esse. Canal - fez o mesmo. Quem é dono notou isso primeiro depois que o launcher
de referência foi instalado, mas não tinha sido conferido antes, e o launcher não era a causa: a TV ao vivo fica
em primeiro plano durante a troca de canais, e o launcher nunca vê a tecla.

O que o `logcat` mostrou para um toque real (`com.mediatek.wwtv.tvcenter`, activity
`com.mitv.livetv.tv.MainActivity`):

1. `ACTION_DOWN` de `KEYCODE_CHANNEL_UP` (`scanCode=402`, `flags=0x8`): o `TuneManager` da TV ao vivo sintoniza
   um canal adiante (`tuneToChannel: tune to channel <id>`).
2. `ACTION_UP`: `key is handled in hbbtv`, depois `sending native key not handled msg`.
3. Cerca de 1,5 s depois, o serviço do sintonizador informa uma ressintonização que ele mesmo iniciou,
   `MtkTvInput(ChannelSelStatusThread)... doNotifyChannelRetuned,channelUri = content://android.media.tv/channel/<next id>`,
   e a TV ao vivo a segue (`retune request received and sync is finished`): o segundo passo.

Um `input keyevent KEYCODE_CHANNEL_UP` injetado (`scanCode=0`) registrou os mesmos dois primeiros passos, mas
nenhuma ressintonização, e moveu exatamente um canal. Então teste com o controle real: uma tecla injetada não
reproduz isto.

Estas coisas não mudaram o comportamento, tentadas nesta ordem: desligar o `InputKeyService` do launcher
(`enabled_accessibility_services` vazio, `accessibility_enabled 0`), duas buscas completas de canais e reativar
`com.mitv.tvhome.mitvplus` (o Mi TV+ adiciona uma entrada de TV própria). A TV ao vivo também registra
`mCurrentNode does not match mCurrentChannel, syncing` em um toque, mas registra isso para a tecla injetada
também, que avançou um canal só, então essa linha não é a causa.

A solução: desligar o HbbTV no menu de configurações da própria TV ao vivo. Depois disso, Canal + e - passaram a
mover um canal por vez no controle real, e o Mi TV+ foi desligado de novo sem alteração. O custo são os serviços
HbbTV ("botão vermelho") das emissoras. Os canais abertos, o guia e as legendas não são afetados.

Outras duas observações da mesma unidade:

- O botão Input do controle abriu a lista de entradas com o launcher como Início e o `InputKeyService` desligado
  (`handle_view_inputs` true no `config.xml`), então esta unidade manteve o volume mantido pressionado e o botão
  Input sem assistente de teclas.
- Depois de uma busca, os canais saíram na ordem em que o sintonizador os encontrou (Cuatro no 1), com o país
  definido como Espanha (`persist.sys.country` decodifica para `ESP`). As transmissões terrestres espanholas
  raramente têm LCN, então a lista precisa ser ordenada à mão na edição de canais da TV ao vivo, e uma nova
  busca não conserta a ordem.
