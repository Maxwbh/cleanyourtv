> Tradução para o português do Brasil de [examples/xiaomi-mitv-mssp2/README.md](../../../../examples/xiaomi-mitv-mssp2/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MSSP2 (volver): notas

## Verificação inicial no Android TV 9 / PI.6305

Uma outra MiTV-MSSP2 (`volver`, Xiaomi), Android TV 9 / SDK 28, firmware
`PI.6305 release-keys`, foi testada durante uma sessão de configuração em 2026-11-17, por Wi-Fi, sem
dispositivos USB nem adaptador Ethernet USB. Estas são observações iniciais, não vários dias de
validação em uso normal. A limpeza usou pequenos lotes específicos do aparelho em vez de aplicar o
`debloat.txt` desta pasta sem alterações, então este relato não valida todas as entradas daquela lista.

- A tela Início original era `com.google.android.tvlauncher/.MainActivity`.
  O launcher de referência 3.5, compilado do código-fonte, foi instalado com sucesso e virou a Home.
  Depois do reinício, tanto o componente Home resolvido quanto a janela em foco eram
  `com.gathin.tvhome/.MainActivity`.
- O estado dos pacotes desativados foi relido depois do reinício. O Wi-Fi e o controle continuaram
  funcionando. O launcher mostrou os apps de dock selecionados, navegou entre o dock e a grade de apps,
  abriu o menu suspenso de entradas HDMI/AV/TV ao vivo, abriu as Configurações da TV e voltou para a Home.
  A reprodução HDMI real, os controles de canal do sintonizador e cada tecla de app dedicada do controle
  não foram verificados um a um nesta sessão.
- O Assistant (`com.google.android.katniss`), o Chromecast (`com.google.android.apps.mediashell`),
  o atualizador de firmware (`com.xiaomi.mitv.updateservice`), a Play Store e o Play Games foram mantidos
  ativados, e os estados de ativação foram verificados. Isso não é um teste funcional separado de
  cada recurso.
- O PatchWall (`com.mitv.tvhome.atv`) voltou a ficar ativado depois de uma atualização de app durante a
  sessão. Ele foi desativado mais uma vez, usando o registro de recuperação original, e continuou
  desativado no reinício seguinte. O atualizador de firmware foi mantido ativado; esta observação
  não estabelece qual atualizador iniciou a mudança, nem que todo reinício o reative.
- A opção de tema `show_stats` embutida mostrou a RAM usada/total e o armazenamento livre na tela Início
  com o tema ambient-glass. Ela não precisou de um cartão de módulo Capacity Stats ativo.

A estabilidade de longo prazo e a recuperação por meio da execução real de uma restauração completa
continuam não verificadas.

### Estado exato dos pacotes registrado depois do reinício

Os pacotes a seguir foram observados desativados depois do reinício final com o launcher de referência.
Isto registra as escolhas feitas nesta unidade; não substitui a lista de debloat que vem nesta pasta e não é
uma recomendação para desativar apps que outro dono usa.

| Finalidade nesta sessão | Pacotes desativados |
|---|---|
| Análises da Xiaomi | `com.miui.tv.analytics`, `com.xiaomi.statistic` |
| Feedback e relatórios de bugs | `com.google.android.feedback`, `com.google.android.tv.bugreportsender` |
| PatchWall, conteúdo web promovido e instalações automáticas de parceiros | `com.mitv.tvhome.atv`, `com.xm.webcontent`, `android.autoinstalls.config.xiaomi.amelie` |
| Serviços de recomendação | `com.google.android.tvrecommendations`, `com.google.android.leanbacklauncher.recommendations` |
| Limpador e serviço de impressão | `com.xiaomi.mitv.tvmanager`, `com.android.printspooler` |
| Apps não usados, escolhidos pelo dono | `com.netflix.ninja`, `com.amazon.amazonvideo.livingroom`, `com.google.android.videos`, `com.google.android.youtube.tvkids`, `com.google.android.youtube.tvmusic`, `com.google.android.apps.tachyon`, `com.airconsole.androidtv` |
| Home original, depois que a substituta foi instalada e verificada | `com.google.android.tvlauncher` |

Os sete apps não usados, escolhidos pelo dono, acima foram desativados só porque este dono não os usava.
YouTube (`com.google.android.youtube.tv`), Spotify (`com.spotify.tv.android`), Play Store
(`com.android.vending`) e Play Games (`com.google.android.play.games`) foram mantidos ativados.
O pacote mais antigo `com.google.android.leanbacklauncher` não foi desativado nesta sessão;
as verificações de Home continuavam resolvendo para o novo launcher. O middleware de entrada/TV, os serviços
de controle e Bluetooth, o teclado, o Play Services, o Assistant, o Chromecast e as atualizações de firmware
foram preservados.

## Segunda unidade com Android TV 9: verificação no PI.5514

Mais uma MiTV-MSSP2 (`volver`, Xiaomi), Android TV 9 / SDK 28, firmware `PI.5514 release-keys`,
MediaTek m5621, build low-RAM, unidade de varejo da UE de 32 polegadas (L32M6-6AEU), foi configurada em uma
sessão em 2026-12-16 por Wi-Fi, sem dispositivos USB nem adaptador Ethernet USB. Estas são observações
iniciais, não vários dias de validação. A limpeza usou pequenos lotes específicos do aparelho em vez de aplicar
o `debloat.txt` desta pasta sem alterações, então este relato não valida todas as entradas daquela lista
(`com.google.android.music` não está instalado neste build, e `com.google.android.videos` já estava
desativado antes da sessão).

- A tela Início original era `com.google.android.tvlauncher/.MainActivity`. O launcher de referência 3.7,
  compilado do código-fonte, foi instalado com `launcher/build-and-install.ps1` e virou a Home. Depois do
  reinício, tanto o componente Home resolvido quanto a janela em foco eram
  `com.gathin.tvhome/.MainActivity`; o `com.google.android.leanbacklauncher`, mais antigo, foi desativado
  depois dessa troca.
- A proteção de tela do sistema foi apontada para `com.gathin.tvhome/.ClockDream` antes de
  `com.google.android.backdrop` ser desativado; o dream de relógio foi visto na tela.
- O estado dos pacotes desativados foi relido depois do reinício, e todos os pacotes listados abaixo
  continuaram desativados. O Wi-Fi e o controle continuaram funcionando.
- O menu Inputs do launcher listava HDMI 1, HDMI 2 (ARC), HDMI 3, AV e TV ao vivo; a entrada TV ao vivo
  iniciava `com.mitv.livetv.nav.TurnkeyUiMainActivity` em `com.mediatek.wwtv.tvcenter`. As Configurações da TV
  abriam `com.android.tv.settings/.MainSettings`. As capturas de tela da TV ao vivo e do HDMI voltaram vazias,
  como observado acima. Nenhuma antena, cabo ou fonte AV/HDMI estava conectada, então o sintonizador e a
  reprodução HDMI não foram verificados.
- Com o controle físico, Home, Input/Source, volume (toque e manter pressionado) e as teclas de app do controle
  funcionaram; apps do dock e da grade abriam. O Assistant (`com.google.android.katniss`), o Chromecast
  (`com.google.android.apps.mediashell`), o controle pelo celular (`com.google.android.tv.remote.service`),
  o atualizador de firmware (`com.xiaomi.mitv.updateservice`), a Play Store (`com.android.vending`),
  o Play Services e o Gboard continuaram ativados. O Play Games foi desativado nesta unidade por escolha do
  dono, e a Play Store continuou abrindo.

### Pacotes observados desativados depois do reinício

| Finalidade nesta sessão | Pacotes desativados |
|---|---|
| Análises e estatísticas da Xiaomi | `com.miui.tv.analytics`, `com.xiaomi.statistic` |
| Feedback e relatórios de bugs | `com.google.android.feedback`, `com.google.android.tv.bugreportsender` |
| PatchWall, conteúdo web promovido e instalações automáticas de parceiros | `com.mitv.tvhome.atv`, `com.xm.webcontent`, `android.autoinstalls.config.xiaomi.amelie` |
| Serviços de recomendação e sobreposição flutuante | `com.google.android.tvrecommendations`, `com.google.android.leanbacklauncher.recommendations`, `com.xiaomi.floatingframe` |
| Limpador, serviço de impressão e pré-cargas não usadas | `com.xiaomi.mitv.tvmanager`, `com.android.printspooler`, `com.xiaomi.mimusic2`, `com.mitv.gallery`, `com.mitv.videoplayer`, `com.xiaomi.mitv.mediaexplorer`, `com.google.android.play.games` |
| Navegador de casca WebView embutido | `org.chromium.webview_shell` |
| Launcher antigo, depois que o launcher de referência virou a tela Início | `com.google.android.leanbacklauncher` |
| Google Backdrop, depois da troca de proteção de tela | `com.google.android.backdrop` |
| Launcher original, desativado por `launcher/build-and-install.ps1` depois da troca | `com.google.android.tvlauncher` |

`com.google.android.videos` já estava desativado antes da sessão e continuou desativado.
A estabilidade de longo prazo e a recuperação por meio da execução real de uma restauração completa continuam
não verificadas.

## TV ao vivo: as teclas de canal só funcionam num sintonizador escolhido no menu de fontes da Xiaomi

Visto em uma segunda unidade, Android TV 11, firmware `RTT2.211214.001.933`, Itália, com o controle real. Essa
unidade foi limpa em lotes próprios em vez de com a lista desta pasta, então estas são notas sobre o aparelho,
não sobre a lista.

O app de TV ao vivo é `com.mediatek.wwtv.tvcenter` (`com.mitv.livetv.nav.TurnkeyUiMainActivity`). Ele tem duas
entradas de sintonizador, `com.mediatek.tvinput/.tuner.TunerInputService/HW0` e `.../HW5`; nesta unidade os
canais estavam na HW0.

Abrir esse app a partir do launcher reabre a fonte de que ele se lembra. Se essa fonte for uma porta HDMI,
Canal +/− não fazem nada, então um bloco "Live TV" parece abrir a entrada errada.

Não corrija isso com uma troca direta de sintonizador: nem uma entrada `launch_actions`
`com.mediatek.wwtv.tvcenter=input:com.mediatek.tvinput/.tuner.TunerInputService/HW0` nem `live_tv_input_id`
definido com esse id. Ambos abrem o sintonizador, e os canais reproduzem, mas o app não assume como própria uma
fonte de sintonizador iniciada de fora:

- Canal +/− e as teclas numéricas não fazem nada.
- A fonte de que o próprio app se lembra continua no HDMI.

As teclas ainda chegam ao app (`mCurrentFocus` é `TurnkeyUiMainActivity`, e o logcat mostra
`MiTVWindowPolicyInjector: mKeyHandlerManager.handleAction166` seguido de uma verificação `PWDShow`). Ele só
as ignora.

O que funciona:

1. Deixe `launch_actions` e `live_tv_input_id` sem definir para `com.mediatek.wwtv.tvcenter`.
2. Na TV ao vivo, aperte a tecla de fonte do controle (`KEYCODE_TV_INPUT` abre o mesmo painel) e escolha a
   entrada de TV ali uma vez.

A partir daí o bloco abre os canais, e Canal +/− e as teclas numéricas funcionam. Troque para HDMI e volte
por esse mesmo painel, para que a fonte lembrada pelo app continue correta.

O valor especial de `live_tv_input_id` `content://android.media.tv/channel` que o MiTV-MSSP1 usa (#1941) não foi
testado aqui.

Não é a causa: religar `com.mitv.tvhome.michannel` ou `com.mitv.tvhome.atv` (PatchWall) não trouxe de volta
as teclas de canal. Os dois foram desativados de novo depois.

As capturas de tela da TV ao vivo voltam vazias neste aparelho, então pergunte à pessoa o que a tela mostra. Uma
tecla enviada com `input keyevent` pode parecer ter funcionado no logcat (linhas de áudio e de informação do
programa) quando o canal não mudou.
