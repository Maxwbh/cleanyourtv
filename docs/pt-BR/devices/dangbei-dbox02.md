> Tradução para o português do Brasil de [docs/devices/dangbei-dbox02.md](../../devices/dangbei-dbox02.md). Em caso de divergência, prevalece a página em inglês.

# Dangbei DBOX02 (Mars Pro 2): configuração inicial com Android TV 11

Esta nota registra o [relato de uma única sessão e o acompanhamento](https://github.com/Gathin23/cleanyourtv/issues/2162)
do proprietário, não uma lista de debloat testada por vários dias. O aparelho roda Android TV 11 (SDK 30),
firmware `RTM9.241015.060`. O launcher (tela inicial) de referência foi compilado a partir do código-fonte. O
proprietário conferiu a tecla Início, o controle remoto e o estado dos pacotes após reiniciar, depois desativou
a depuração e confirmou que a porta do ADB estava fechada após outra reinicialização.

Não aplique a lista de outro projetor só porque ele também tem componentes MediaTek. Os dez pacotes abaixo
descrevem as escolhas deste proprietário neste firmware; não são uma lista pronta para aplicar.

## Troca da tela inicial e rede Wi-Fi salva

`cmd package set-home-activity` informou `Success`, mas o Google TV continuava sendo resolvido como Home. O
launcher substituto foi instalado e estava visivelmente em execução antes de os pacotes originais de Home
serem desativados com a ferramenta protegida em PowerShell do repositório. Depois disso, o resolvedor de HOME
e a atividade em primeiro plano apontavam para `com.gathin.tvhome/.MainActivity`, inclusive após reiniciar.
Nenhum assistente de acessibilidade para Home ou Entrada foi ativado.

Antes de desativar `com.google.android.tungsten.setupwraith`, o proprietário descobriu que ele era o dono da
rede Wi-Fi salva. Ele esqueceu a rede e se conectou a ela de novo pelas Configurações da TV, e então conferiu
que `com.android.tv.settings` era o dono da nova rede salva. Pular essa verificação poderia deixar outra
unidade sem a conexão salva. Guarde os estados originais dos pacotes e o registro de recuperação para que a
ferramenta protegida de restauração possa reverter as mudanças da sessão.

## Pacotes alterados nesta sessão

O proprietário desativou estes pacotes para o usuário 0; todos os dez continuaram desativados após a
reinicialização de validação. Nada foi desinstalado. Os aplicativos opcionais de mídia e de jogos foram
desativados por escolha pessoal, não porque este modelo exija a remoção deles.

| Grupo | Pacotes |
|---|---|
| Feedback e configuração da tela Início original | `com.google.android.feedback`, `com.mediatek.android.leanbacklauncher.partnercustomizer` |
| Aplicativos de mídia e jogos sem uso | `com.netflix.ninja`, `com.amazon.amazonvideo.livingroom`, `com.iqiyi.i18n.tv`, `com.google.android.youtube.tvmusic`, `com.google.android.play.games`, `com.google.android.videos` |
| Pretendentes originais a tela Início, só depois de verificado o substituto | `com.google.android.tungsten.setupwraith`, `com.google.android.apps.tv.launcherx` |

Os pacotes do Freeview já estavam desativados antes desta sessão e não fazem parte dessas dez mudanças. Os
pacotes inspecionados não permitiram identificar nenhum pacote separado de telemetria do fabricante; o
prefixo SDMC, sozinho, não foi tratado como evidência de rastreamento.

O proprietário manteve ativados o serviço de foco/keystone do projetor, os serviços de controle remoto e
Bluetooth da SDMC, os serviços de TV/entrada da MediaTek, o ditado por voz do Google, o teclado, a Play Store
e o Play Services, o receptor Chromecast e o atualizador de firmware. Preservar esses pacotes não prova, por
si só, que todos os recursos foram testados.

## O que foi conferido e o que continua em aberto

O proprietário conferiu a navegação com o direcional nas bordas do launcher, Entradas e Configurações, a
abertura de apps pelo dock, o controle remoto físico, vídeo com som e o ditado por voz. O vídeo por HDMI
funcionou, e a tecla Início voltou do HDMI para o launcher substituto. O conjunto de pacotes desativados
persistiu após reiniciar. Depois de a depuração ser desativada e as autorizações revogadas, uma tentativa de
conexão ADB após a reinicialização foi recusada.

Esta foi uma única sessão de configuração, não vários dias de uso. A transmissão real pelo Chromecast, o
pareamento de caixa de som Bluetooth, a espera prolongada e uma restauração completa não foram testados. O
relato não demonstra que as mesmas escolhas de pacotes sejam seguras em outro firmware da Dangbei.
