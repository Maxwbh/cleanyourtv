> Tradução para o português do Brasil de [docs/devices/philips-65oled856.md](../../devices/philips-65oled856.md). Em caso de divergência, prevalece a página em inglês.

# Philips 65OLED856/12: limpeza, passagem do Início e Início ao ligar

Verificado na TV real do proprietário em uma sessão de instalação em 20–21 de novembro de 2026,
por Wi-Fi. Esta **não é uma lista de debloat testada por vários dias**. Ela registra as
alterações de pacotes e o comportamento do launcher observados nesta unidade; ela não torna segura a
aplicação aqui da lista de outro modelo Philips.

## Identifique o firmware

| Campo | Valor observado |
|---|---|
| Modelo comercial | Philips `65OLED856/12` |
| Modelo informado pelo Android | `2021/22 Philips UHD Android TV` |
| Android / SDK | Android TV 11 / 30 |
| Build | `RTT2.211108.001 release-keys`, incremental `21029` |
| Home original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo | `org.droidtv.playtv` |

O modelo comercial foi confirmado na própria TV, em vez de inferido do modelo genérico
informado pelo Android. Observações relacionadas sobre Philips estão em
[`philips-50pus8517`](../../../examples/philips-50pus8517/debloat.txt) e
[`philips-65oled807`](../../../examples/philips-65oled807/debloat.txt); as seleções de pacotes
mais amplas deles não foram copiadas para este aparelho.

## Alterações observadas nesta sessão

As listas de pacotes, a lista de já desativados, as propriedades, os três namespaces de configurações,
o Início original e as informações de entradas foram salvos antes das alterações. A ferramenta de
recuperação existente registrou o estado original antes da primeira desativação ou mudança de Home.
As funções dos pacotes foram inspecionadas com `dumpsys package`; a limpeza usou a ferramenta de
desativação existente em pequenos lotes, com capturas de tela entre eles e sem nenhum override de segurança.
Tudo foi desativado para o usuário 0, nunca desinstalado.

| Grupo | Pacotes desativados durante a sessão |
|---|---|
| Análise de dados da Philips, avaliados juntos porque compartilham um processo | `org.droidtv.candeebug`, `org.droidtv.gel` |
| Relatórios do framework e feedback do Google | `org.droidtv.tv.frameworklogger`, `com.google.android.feedback` |
| Fileira de recomendações da Philips e o backend, nessa ordem | `org.droidtv.nettvrecommender`, `org.droidtv.recommendation` |
| Home original, depois que o substituto estava rodando e em foco | `com.google.android.tvlauncher` |

A releitura depois do reinício conferiu exatamente com o conjunto original de desativados mais esses sete
pacotes. Os pacotes já desativados Aurora e Freeview regional foram deixados
como estavam. Nenhum pacote precisou ser reativado durante esta sessão.

`org.droidtv.usagelogger` pedia `TV_INPUT_HARDWARE` e foi deixado ativado; a
ausência de um `TvInputService` declarado não foi usada para sobrepor a proteção de segurança.
Os atualizadores de firmware `org.droidtv.oad` e `com.easy.oad` continuaram ativados, assim como os
quatro apps de streaming usados aqui: Netflix, Prime Video, Disney+ e YouTube. Serviços de TV/entradas,
teclado, controle remoto/Bluetooth, Play Store/Services, Ambilight/Hue e componentes de proteção
do painel não foram tocados. Voz, transmissão, DLNA, controle por IP e recursos de áudio
foram mantidos como estavam; manter não é afirmar que todos os caminhos foram testados.

## Passagem do Home

O launcher de referência foi compilado a partir do checkout de origem `f63a1ebc` (versão 3.6,
versionCode 15), com mudanças pessoais apenas no `config.xml`. O launcher original foi
inicialmente mantido ativado enquanto o substituto era instalado e verificado.

Neste firmware, `cmd package set-home-activity` informou `Success` enquanto o Início continuava
resolvendo para o launcher original ativado. A consulta de Home listava o Início original com prioridade
2, o substituto com 0 e o fallback das Configurações do Android com -1000; o setupwraith não era
um candidato a Home. Isso se parece com a observação sobre o
[`65PUG7406/78`](philips-65pug7406-78.md), mas foi verificado separadamente nesta unidade.

Uma abertura MAIN/HOME explícita de `com.gathin.tvhome/.MainActivity` foi confirmada como a
activity em foco e retomada, e a captura de tela dela foi inspecionada, antes que o launcher original
fosse desativado com a ferramenta de desativação protegida. O Início então resolveu para o novo
launcher, e pressionar Home o mostrou. Nenhum script de instalação nem verificação de segurança foi alterado.

## Ligar a TV, navegação e verificações do proprietário

O launcher usou `live_tv_package=org.droidtv.playtv`. Inputs listou HDMI 1–4 e
Live TV, além de entradas analógicas informadas pela placa; nenhum mapeamento de entradas foi
alterado. As verificações com o D-pad cobriram as bordas da dock e da grade, as pontas da barra superior e o movimento
entre fileiras. As capturas de tela da TV ao vivo saíam vazias nesta unidade; verificações de estado das activities
foram usadas quando a imagem capturada estava vazia.

Sem nenhum assistente ativado, o primeiro reinício manteve o novo launcher como Início padrão, mas
a Philips abria `org.droidtv.playtv` automaticamente. A pedido do proprietário, a opção existente
`power_on_home_always` foi ativada com `HOME_KEY_SERVICE=1`. O assistente foi
confirmado ativado e vinculado depois do reinício, e o novo Home ficou em foco sem
injetar uma tecla Home. `boot_to_live_tv` continuou desligado. O launcher não tinha
`WRITE_SECURE_SETTINGS`.

O proprietário confirmou o controle físico, a reprodução por streaming nos quatro apps da dock,
imagem/som do HDMI e Ambilight. Depois que o assistente foi ativado, o proprietário confirmou
separadamente que manter Volume Up pressionado ainda subia o volume normalmente e que a espera/despertar abria o
novo Home. Este é um resultado desta unidade, não uma garantia sobre o comportamento da repetição de tecla
em outro firmware. Um force-stop desliga os assistentes de acessibilidade; veja
[Solução de problemas](../TROUBLESHOOTING.md).

## Encerramento da depuração e limitações

O proprietário revogou as autorizações de depuração, desativou a depuração e fez um reinício
completo. `tools/adb-closed.py <tv ip>` então informou a porta 5555 fechada, com conexão
recusada. A Depuração sem fio estava desligada, nenhum serviço de depuração TLS era anunciado,
e o proprietário confirmou que o novo Home e o Wi-Fi voltaram. A API de controle
JointSpace da Philips também respondeu depois do reinício final.

Este continua sendo um relato de uma única sessão. A manutenção dos pacotes por vários dias, uma restauração completa,
todas as portas HDMI, CEC/eARC, recepção do sintonizador, HbbTV, reprodução de mídia USB e todos os caminhos
de transmissão não foram estabelecidos. O plano de restauração foi conferido, mas não executado. É preciso um
uso normal ao longo de vários dias, com qualquer falha e pacotes reativados registrados, antes
de propor uma lista reutilizável em `examples/`.
