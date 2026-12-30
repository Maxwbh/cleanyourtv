> Tradução para o português do Brasil de [docs/devices/philips-50puh8215-96.md](../../devices/philips-50puh8215-96.md). Em caso de divergência, prevalece a página em inglês.

# Philips 50PUH8215/96 no Android TV 11

Esta TV do mercado de Taiwan informa o modelo `TPM191E`. Ela roda Android TV 11 (SDK 30), build `RTT2.211108.001/3565`.

A mesma placa aparece em [`philips-tpm191e`](../../../examples/philips-tpm191e/debloat.txt), mas aquela lista descreve o Android TV 12 e um build de firmware diferente. A unidade com Android 9 dela também é de um build diferente. Esta nota registra uma unidade com Android 11 testada em 2026-10-24. Não é uma lista de debloat de vários dias.

## Pacotes alterados nesta unidade

O estado inicial tinha 195 pacotes instalados e 16 pacotes Freeview já desativados. Os seis pacotes a seguir foram desativados com `pm disable-user --user 0`, uma chamada por pacote, em três lotes. Uma captura de tela foi conferida depois de cada lote.

| Grupo | Pacotes |
| --- | --- |
| Análises da Philips | `org.droidtv.candeebug`, `org.droidtv.gel` |
| Conteúdo e promoções da Philips | `org.droidtv.nettvrecommender`, `org.droidtv.recommendation`, `org.droidtv.nettv.market`, `org.droidtv.sticker` |

A instalação do launcher (tela inicial) desativou separadamente o `com.google.android.tvlauncher` depois que `com.gathin.tvhome/.MainActivity` abriu. O `cmd package set-home-activity` sozinho informou sucesso, mas deixou o launcher original no Início. Depois que o pacote original foi desativado e o Início foi definido de novo, o `resolve-activity` e o `mFocusedApp` apontaram o novo launcher. Uma reinicialização preservou o Início e as sete desativações.

O `org.droidtv.usagelogger` continuou ativado porque solicita `TV_INPUT_HARDWARE`. O `com.google.android.tvrecommendations` continuou ativado porque é dono do painel de notificações em firmwares TPM191E relacionados. A TV ao vivo e os serviços de entrada, os serviços do controle e do Bluetooth, a Play Store, o Play Services, a voz, o Chromecast, o Miracast, as atualizações de firmware e os aplicativos de streaming do dono continuaram ativados. Esta sessão não testou a reprodução em cada aplicativo de streaming nem uma atualização de firmware.

## Launcher e entradas

O launcher de referência foi compilado e instalado no SDK 30. A unidade usa `org.droidtv.playtv` para a TV ao vivo. Seus quatro aplicativos no dock eram Netflix, Disney+, 動畫瘋 e YouTube. O launcher mostrava a grade de aplicativos, o dock, o menu de entradas e o status da Ethernet; `eth0` era a interface de rede integrada ativa.

O menu de entradas listava HDMI 1 a 4, YPbPr e Live TV. Selecionar HDMI 1 mudou a entrada de TV ativa para a entrada `HDMIInputService/HW5` com `hdmi_port=1`. A captura por HDMI retornou zero bytes, então essa verificação confirma a seleção da entrada, não uma imagem visível. O dono relatou que os botões Input, Settings e os botões dedicados de aplicativos do controle de verdade funcionaram depois da mudança do Início. Nenhum assistente de teclas de acessibilidade foi ativado.

O aparelho já tinha os 16 pacotes Freeview desativados antes deste trabalho. Uma restauração precisa deixá-los desativados. O componente de Início original é `com.google.android.tvlauncher/.MainActivity`; reative esse pacote antes de selecioná-lo como Início.

## Observação sobre a proteção de tela

Os DreamServices instalados eram Android Colors, Google Backdrop e o Clock do launcher. O dono selecionou `com.gathin.tvhome/.ClockDream` como proteção de tela do sistema. A pré-visualização **Start now** da TV exibiu o Clock, e o `dumpsys dreams` apontou esse serviço como o dream ativo. A ativação automática por inatividade não foi medida por ADB; o dono relatou que a TV entrou em suspensão normalmente.

Neste firmware, o menu de tempo da proteção de tela oferece 5, 15 e 30 minutos, 1 e 2 horas, ou Never. Ele grava em `settings system screen_off_timeout`. Um valor solicitado de 10 minutos (`600000` ms) é lido de volta corretamente, mas o menu deixa o rótulo de tempo em branco porque 10 minutos não é uma opção listada. Escolher um tempo listado substitui esse valor personalizado.
