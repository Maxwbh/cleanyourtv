> Tradução para o português do Brasil de [docs/devices/toshiba-32v35mp.md](../../devices/toshiba-32v35mp.md). Em caso de divergência, prevalece a página em inglês.

# Toshiba 32V35MP: Android TV 11, Hisense/CVTE hayward

Uma unidade, testada durante uma sessão de configuração em 2026-10-27, incluindo várias reinicializações por
software. Isto registra observações, não uma lista de debloat de vários dias. O proprietário informou o
modelo comercial; o Android a identifica como `Toshiba TV`, Android 11 / SDK 30, firmware
`RTMA.250416.097`. É uma TV de 1 GB com interface de launcher (tela inicial) em 1280×720, conectada por
Wi-Fi, sem nenhum dispositivo USB ou HDMI conectado.

A [Motorola MT4310](../../../examples/motorola-mt4310/README.md) e a
[Polytron 2K](../../../examples/polytron-2k-hayward/) compartilham a plataforma hayward, mas as listas delas
cobrem firmware diferente e escolhas diferentes sobre pesquisa por voz, transmissão e apps de streaming.
Não aplique nenhuma das duas listas só porque o nome da placa coincide.

A sessão usou a revisão de código-fonte `57733360177173c880a023380a864114a03feb25`, com configuração local de
recursos do launcher para o dock e movimento reduzido. Os recursos do complemento Bluetooth também foram
configurados localmente; não houve mudanças no código Java nem nas permissões do launcher.

## Troca da tela Início e o controle remoto

Com o substituto instalado, os pretendentes a HOME eram:

| Componente | Prioridade |
|---|---:|
| `com.google.android.tvlauncher/.MainActivity` | 2 |
| `com.gathin.tvhome/.MainActivity` | 0 |
| `com.android.tv.settings/.system.FallbackHome` | -1000 |

`set-home-activity` informou `Success`, mas a resolução de HOME continuava retornando o launcher original.
`com.google.android.tungsten.setupwraith` não reivindicava HOME neste firmware e continuou ativado. A consulta
de HOME com direct boot retornou o `FallbackHome` das Configurações; nenhuma atividade de fábrica foi
aberta.

O substituto foi aberto explicitamente e conferido antes de desativar a tela Início original. Uma reinicialização
inicial com a tela Início original ainda ativada terminou e o ADB voltou. Depois da troca protegida com
`tools/disable.sh`, tanto o resolvedor de HOME quanto a janela em primeiro plano identificaram
`com.gathin.tvhome/.MainActivity`; isso se manteve nas reinicializações por software seguintes. Este é o
resultado observado neste firmware, não um motivo para pular as verificações de CVTE/Home do
[PROMPT.md](../PROMPT.md) em outra unidade.

O proprietário confirmou que Home, YouTube, Input/fonte, Configurações, pesquisa por voz e Aumentar volume
mantido pressionado no controle físico funcionaram. Nem `InputKeyService` nem `HomeKeyService` foi ativado. O
menu Entradas mostrou HDMI 1, HDMI 2, Composto e TV ao vivo. Os provedores de entrada incluíam
`com.mediatek.tvinput` e `com.mediatek.tv.service`; estes e os serviços de TV/entrada/controle remoto
continuaram ativados. Não foram testadas imagem HDMI, CEC nem recepção do sintonizador.

## Pacotes desativados durante esta sessão

Estes 20 pacotes foram desativados nesta sessão para o usuário 0 e continuavam desativados na última
verificação após reiniciar. Este é um registro de escolhas aprovadas pelo proprietário, incluindo apps sem
uso, não uma lista pronta para aplicar nem uma afirmação de que todo item é bloatware. Nada foi desinstalado.
Os backups dos pacotes e a lista aplicada foram guardados localmente para o `tools/restore.sh`; uma
restauração completa não foi testada.

| Pacote | Finalidade / escolha do proprietário |
|---|---|
| `android.autoinstalls.config.hisense.hayward` | Configuração de instalação automática de apps de parceiros; veja a nota sobre a proteção abaixo |
| `com.mediatek.android.leanbacklauncher.partnercustomizer` | Fileiras promocionais de parceiros |
| `fusion.android.tv.demo` | Demonstração de loja |
| `com.google.android.feedback` | Enviador de feedback |
| `com.google.android.partnersetup` | Configuração de parceiros do Google |
| `com.mstar.android.tv.disclaimercustomization` | Aviso legal de loja/configuração; veja a nota sobre a proteção abaixo |
| `com.google.android.youtube.tvkids` | YouTube Kids |
| `com.google.android.youtube.tvmusic` | YouTube Music |
| `in.startv.hotstar` | JioHotstar |
| `com.sonyliv` | SonyLIV |
| `com.graymatrix.did` | ZEE5 |
| `com.mxtech.videoplayer.ad` | MX Player |
| `com.google.android.videos` | Google TV / Play Filmes |
| `com.google.android.play.games` | Google Play Games |
| `com.jio.web.androidtv` | Navegador JioSphere / JioPages |
| `nextapp.fx` | FX File Explorer |
| `com.microsoft.rdc.android` | Microsoft Remote Desktop |
| `net.easyjoin.applauncher` | SideApps / launcher de apps instalados por sideload |
| `cm.aptoide.pt` | Aptoide |
| `com.google.android.tvlauncher` | Home original, somente depois das verificações de troca acima |

A proteção de drivers de entrada inicialmente reteve os pacotes de configuração de instalação automática e de
aviso legal: os despejos desses pacotes não tinham seção `requested permissions:`. Os manifestos dos APKs
extraídos não continham nem permissões solicitadas nem serviços de entrada, e uma consulta separada de
`TvInputService` identificou os pacotes de entrada da MediaTek. Apenas esses dois pacotes receberam uma
exceção pontual da verificação de entrada depois da inspeção; a proteção não foi alterada. O estado
desativado deles sobreviveu à reinicialização, mas a ausência de um dispositivo HDMI conectado limita o que
esta sessão demonstra.

## Netflix e recomendações voltam no boot

A Netflix (`com.netflix.ninja`) e o `com.google.android.tvrecommendations` voltaram ativados depois de terem
sido desativados. Linhas do log de boot atribuíram as duas ações ao
`com.at.factory.factorymanager.CommonManager` do firmware:

```text
enableApp : com.netflix.ninja
enableApp : com.google.android.tvrecommendations
```

O gerenciador de fábrica não foi mexido. As recomendações continuaram ativadas e não adicionaram fileiras ao
launcher substituto. A Netflix foi brevemente suspensa como experimento separado e permaneceu suspensa após
reiniciar, mas essa suspensão foi desfeita: **Netflix e Prime Video
(`com.amazon.amazonvideo.livingroom`) estavam ambos ativados na configuração final**, a pedido do
proprietário. Os dois foram abertos com sucesso; não foi um teste longo de reprodução nem de DRM.

YouTube, BrowseHere, Play Store e USB Media Player foram mantidos no dock. Google Assistant, Chromecast,
atualizações de firmware, Google Play services, teclado, Bluetooth e os componentes necessários de
TV/entrada/controle remoto também foram mantidos. Manter esses pacotes ativados não demonstra que a
reprodução por transmissão ou a instalação de uma OTA tenham sido testadas. O DNS não foi alterado.

## Observações sobre Bluetooth e pouca memória

O [complemento Bluetooth](../addons/bluetooth-toggle/README.md) existente abriu a tela de pareamento de acessórios
com `switch_on_open=false` e `close_after_seconds=0`. Abri-la deixou o rádio Bluetooth ativado; o
pareamento de um acessório novo e o áudio por Bluetooth não foram testados.

As escalas de animação de janela e de transição em `0.5` sobreviveram à reinicialização. A escala de duração
do animator, também definida como `0.5`, voltou para `0.6`. O limite global de processos em segundo plano do
Android permaneceu em Padrão. Apenas Netflix e Prime Video receberam as restrições `RUN_IN_BACKGROUND` e
`RUN_ANY_IN_BACKGROUND`; a isenção total de energia do sistema da Netflix foi removida, enquanto a entrada
separada except-idle dela permaneceu. Essas configurações sobreviveram à reinicialização e os dois apps
continuaram abrindo. As configurações de recuperação foram salvas localmente. Isso não demonstra ganho de
velocidade, compatibilidade de reprodução prolongada nem uma receita universal de ajuste de RAM.

## Verificações restantes

Não houve uso de vários dias, boot a frio com desligamento da tomada, teste de espera longa nem restauração
completa. HDMI/CEC, recepção do sintonizador, reprodução por transmissão, instalação de OTA, reprodução de
mídia por USB e pareamento Bluetooth continuam sem verificação. O ADB de rede foi usado com autorização na
TV; o proprietário adiou o desligamento da depuração, então o fechamento da porta de depuração não foi
verificado. Backups brutos, capturas de tela, detalhes de rede e identificadores do aparelho não foram
incluídos neste relato de propósito.
