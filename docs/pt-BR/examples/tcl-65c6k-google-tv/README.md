> Tradução para o português do Brasil de [examples/tcl-65c6k-google-tv/README.md](../../../../examples/tcl-65c6k-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 65C6K (G08, Google TV 14)

A lista e o cabeçalho dela são da primeira unidade, um 65C6K da América Latina, só debloat. Este arquivo acrescenta as
unidades relatadas desde então, com o que fizeram de diferente.

## Segunda unidade: 55C6K, Vietnã, Wi-Fi, launcher substituído

TCL 55C6K (QD-Mini LED, 55"), modelo "Smart TV Pro", dispositivo `G08`, produto `G08_4K_GB`, MediaTek `mt5896`, o mesmo
`UTT2.250416.001 AU02`, vi-VN, no Wi-Fi. Configurada em 31 de outubro de 2026 em quatro lotes com capturas de tela entre eles,
depois o launcher de referência; reiniciada uma vez depois: todos os pacotes continuaram desativados, nada se reativou sozinho,
e a TV subiu no novo Home (`FallbackHome` e depois `com.gathin.tvhome`), não na TV ao vivo. Um dia de uso, não
semanas.

**Escolhas diferentes da primeira unidade:** YouTube Music (`com.google.android.youtube.tvmusic`), Assistente
(`com.google.android.katniss`) e o atualizador de soundbar (`com.tcl.UpdatePeripheral`) mantidos, então essas três linhas
foram comentadas; Prime Video (`com.amazon.amazonvideo.livingroom`) desativado, com a linha "Kept on this unit" dele
descomentada. Chromecast (a transmissão para quando o setupwraith é desligado), AirPlay, Miracast, T-Cast, a barra de jogos, o player e a galeria de mídia USB, Netflix e
YouTube mantidos, como na primeira unidade. Os apps locais (FPT Play, VTVcab Prime, TV360, VTV Go) foram instalados pelo
proprietário e não estão na lista.

**Passagem para o launcher.** Como na primeira unidade, o Wi-Fi salvo pertencia ao setupwraith
(`dumpsys wifi | grep -o 'cname=[^ ]*'`). A primeira execução de `launcher/build-and-install.sh` desativou o launcherx, encontrou
o Início na `.RecoveryActivity` do setupwraith e devolveu o launcherx sozinha. Esquecer a rede e conectar
de novo em Settings > Network & Internet passou a rede para `com.android.tv.settings`; então o setupwraith foi desativado com
`tools/disable.sh` (Wi-Fi e ADB continuaram de pé) e a segunda execução assumiu o Início, com o launcherx desativado. Com o setupwraith desligado,
a transmissão para esta TV para de funcionar; ativá-lo de novo traz a transmissão de volta.

O que foi verificado na TV: Home e o menu Inputs (HDMI 1-4 e Live TV, `live_tv_package` `com.tcl.tv`) depois
da passagem; depois do reinício, o proprietário pressionou os botões reais Input, Settings, de apps e do microfone, e todos
funcionaram com o launcher original desativado e **nenhum assistente de teclas ativado**, e manter Volume Up pressionado continuou subindo em rampa. Isso
difere das unidades C7K em `examples/tcl-55c7k-uk/README.md`, que precisaram do InputKeyService para os botões
de apps; foi a verificação de um proprietário em um controle. O YouTube continuou carregando com o DNS privado do AdGuard. O complemento Weather
e os temas scenes e cinematic também rodaram nesta unidade (o `dock_apps` do tema cinematic substituído pelo do proprietário).
A Depuração sem fio ficou desligada o tempo todo; depois que a Depuração USB foi desligada e as autorizações revogadas,
`tools/adb-closed.py` informou a porta 5555 fechada, e de novo após um reinício.

## Terceira unidade: 55C6K, Índia, Onkyo 2.1, launcher substituído e botões remapeados

TCL 55C6K (QD-Mini LED, 55"), modelo "Smart TV Pro", dispositivo `G08`, produto `G08_4K_GB`, MediaTek `mt5896` (MT9689),
o mesmo `UTT2.250416.001 AU02`, en-IN / `Asia/Kolkata`, no Wi-Fi. Configurada em outubro de 2026 com o launcher de referência,
25 pacotes de bloat desativados a partir da lista e DNS privado do AdGuard (`dns.adguard-dns.com`). Apps de streaming regionais
(JioCinema, Disney+ Hotstar, Sony LIV) e Moonlight / Stremio foram mantidos e usados diariamente.

**Sistema de som Onkyo 2.1 integrado:**
Este aparelho tem um sistema de alto-falantes Onkyo 2.1 integrado. Pacotes de áudio conferidos com `dumpsys package` que precisam continuar
ativados:
- `com.mediatek.speakerservice` (subsistema de alto-falantes integrados)
- `com.dolby.android.audio.service` e `com.dolby.android.audio.calibration` (processamento Dolby Atmos)
- `com.tcl.hearaid` (som e acessibilidade)
`com.tcl.UpdatePeripheral` (atualizador de firmware para soundbars TCL externas) foi desativado, sem impacto nos alto-falantes
internos Onkyo 2.1.

**Botões do controle e remapeamento:**
O `TclKeyLayoutMap` da TCL passa botões específicos de marca do controle para o app em primeiro plano antes do despacho,
permitindo que sejam capturados e remapeados por um assistente de acessibilidade (testado com o Key Mapper 4.6.1):
- **Botão TCL Channel:** envia o keycode Android `4020` (remapeado para o Stremio).
- **Botão CH:** envia o keycode Android `4001` (remapeado para o Moonlight).
- **Botão Input:** envia `KEYCODE_TV_INPUT`, que o firmware da TCL encaminha para `com.tcl.suspension` antes que os
  serviços de acessibilidade o vejam; não pode ser redirecionado.

Para permitir que um remapeador de teclas inicie no boot no firmware TCL G08 com Android 14:
- `appops set <package> AUTO_START allow; appops write-settings` (o `TclAppBoot` bloqueia o início automático a menos que `AUTO_START` seja permitido)

**Launcher e Wi-Fi:**
A passagem foi igual à da segunda unidade: esquecer e reconectar o Wi-Fi em Settings > Network & Internet passou a posse do
setupwraith para `com.android.tv.settings` antes de desativar o setupwraith. Ao reiniciar por ADB, use `tools/tv.py --reboot`
ou `svc power reboot`: um `adb shell reboot` cru antes que o system server tenha sincronizado o estado da rede pode descartar
credenciais de Wi-Fi recém-salvas.

## Quarta unidade: 85C6K, República Tcheca (firmware da UE), Wi-Fi, só debloat

TCL 85C6K (QD-Mini LED, 85"), modelo "Smart TV Pro", dispositivo `G08`, produto `G08_4K_GB`, `ro.boot.product=C6K`,
`ro.boot.extension=TCL_QDMINI_4K`, tipo de cliente `TCL-EU-MT9653-S1`, cs-CZ, no Wi-Fi, com uma Apple TV no HDMI 1 (eARC)
e um PS5 no HDMI 2. O Android informa apenas "Smart TV Pro", e `ro.odm.tcl.panel_size` marca 55 neste aparelho de 85"; o
nome real do modelo está em Settings > System > About > Status > Product information. O debloat foi feito em 23 de novembro de 2026 com
`tools/disable.sh` em seis lotes com uma captura de tela depois de cada um, mantendo o launcher original e o setupwraith (o setupwraith era dono
do Wi-Fi salvo). Uma noite e três reinícios, não um teste de vários dias.

**Começou no Android 12 e terminou neste build.** O aparelho veio com `STT2.221228.001 AS35` (Android 12 da UE), então os
primeiros cinco lotes seguiram `examples/tcl-g08-eu-android12/debloat.txt`. O atualizador da TCL (`com.tcl.ttvs`, atualização automática ligada)
tinha baixado a atualização do Android 14 em segundo plano e publicado "System update downloaded"; o reinício seguinte, uma verificação
depois de um lote, a instalou como atualização A/B (`reboot,ota` nos motivos de boot, depois `UTT2.250416.001 AU02`, patch de
segurança 2025-12-05). Todos os pacotes desativados continuaram desativados; `com.iplayer.android.webview` (BBC WebView, desativado no
lote 2) foi removido do firmware pela atualização. Não há como voltar ao Android 12, então em um aparelho com Android 12 da UE
confira `dumpsys notification --noredact | grep android.title` em busca de uma atualização baixada antes de qualquer reinício. O sexto lote
seguiu esta lista e `examples/tcl-g08-au-android14/debloat.txt` no novo build.

**O que ela desligou, em comparação com esta lista.** Todas as linhas ativas, exceto estas, deixadas ativadas de propósito:
`com.tcl.interactive` (a lista do Android 12 da UE descobriu que os overlays de fonte quebram sem ele; não testado aqui),
`com.tcl.guard` (ele libera memória, e o swap enchia rápido no Android 12), `com.tcl.UpdatePeripheral` (os atualizadores ficam),
`com.google.android.katniss` (o Assistente é usado), e `android.autoinstalls.config.google.gtvpai` e
`com.google.android.partnersetup` (não estão nas listas de partida; não testados). `com.tcl.hotelmenu` não existe neste
aparelho. Das linhas "Kept on this unit", ela desligou `com.tcl.magiconnectfree` e o Prime Video, e manteve Chromecast,
AirPlay, Miracast, a barra de jogos, o player e a galeria de mídia USB, Netflix e YouTube. Além da lista, ela desligou
mais treze: as quatro linhas sob "Spare webviews" (agora na lista), as três comentadas como de um só dia até agora e seis
comentadas no fim das linhas "Kept on this unit" (Play Movies, Disney+, HBO Max, iQIYI, `com.tcl.t_solo`,
`com.tcl.hearaid`). O som dos alto-falantes da TV com `com.tcl.hearaid` desligado não foi verificado.

**A fileira TCL Channel na tela inicial desapareceu.** Diferente da aba TCL da primeira unidade, este aparelho da UE tinha uma fileira "TCL Channel" de
promoções de apps (sledovani.tv, O2 TV, Magenta TV, Spotify) que continuou depois que `com.tcl.channelplus` e
`com.tcl.waterfall.overseas` foram desligados, e sumiu com `com.tcl.partnercustomizer`. Logo depois disso, a fileira "Your
apps" mostrava um bloco morto "TCL Channel" (Play Store: "Item not found"); ele sumiu depois do reinício seguinte. A
fileira Apps do painel de fontes ainda mostra os blocos TCL Channel e User Guide, como na primeira unidade.

**Verificado:** depois de cada lote, Home, o painel de fontes da tecla Input (AirPlay, TV, HDMI 1), Wi-Fi e ADB; depois do último
lote, Netflix, YouTube e Play Store; depois de cada um dos três reinícios, o mesmo conjunto de desativados. Não verificado: TV ao vivo,
sessões de Chromecast, AirPlay e Miracast, os botões do controle real, o som.

**Também visto neste aparelho:** um microfone de campo distante integrado, ligado (`persist.tcl.far_field_mic_status=1`, uma chave
física aparece como o dispositivo de entrada `mic_mute`), sem nenhum modelo de hotword registrado; `com.tcl.ttvs` roda os serviços de BI,
estatísticas de uso e dados de rastreamento da TCL, além do T-Cast. A interface é renderizada em 1920x1080 no painel 4K
(`ro.surface_flinger.max_graphics_width=1920`, `vendor.mtk.osd_size=1080p`); vídeo e entradas HDMI são 4K completo.

O ADB de rede foi desligado depois e `tools/adb-closed.py` informou a porta 5555 fechada; a Depuração sem fio
nunca foi ligada.

Desfazer, como na própria linha Undo da lista:

```
TV_HOST=<tv ip> tools/restore.sh examples/tcl-65c6k-google-tv/debloat.txt com.google.android.apps.tv.launcherx
```

O setupwraith não está na lista; reative-o com `tools/tv.py 'pm enable com.google.android.tungsten.setupwraith'`
depois que o launcherx for dono do Início de novo.
