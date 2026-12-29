> Tradução para o português do Brasil de [docs/devices/amazon-fire-tv-aftma08c15.md](../../devices/amazon-fire-tv-aftma08c15.md). Em caso de divergência, prevalece a página em inglês.

# Amazon Fire TV Stick AFTMA08C15: notas de sessão

Observado em um único aparelho em 25 de outubro de 2026. O dono o chama de **Fire TV Stick
4K Plus**; o aparelho informa **AFTMA08C15**, Android 11 / SDK 30, Fire OS
**8.1.8.5**, build **RS8185.3891N**. Confira o modelo e o build informados em vez
de presumir que outro Stick com nome comercial parecido se comporta do mesmo jeito.

Estas são observações de uma única sessão, não uma lista de debloat testada nem uma mudança no
launcher (tela inicial) do CleanYourTV. O [projeto externo dumbtv](https://github.com/humblemuzzu/dumbtv)
foi usado no commit `14c74e1728360bb42dd8fa749416101fd545f4b2`, com o dumbtv Home
**1.3** (`tv.dumbtv.home`, código de versão 4). As configurações e o assistente citados abaixo pertencem
a esse projeto, não ao `com.gathin.tvhome`. Siga o [PROMPT.md](../PROMPT.md)
para backups, pacotes protegidos, verificações com o controle físico e fechamento do ADB.

## Escopo e preservação das atualizações

Os estados de pacotes, pacotes desativados, propriedades, tela inicial e os três namespaces
de configurações foram salvos antes das mudanças. Não havia pacotes desativados inicialmente.
Com outro aparelho Android conectado, toda chamada ADB selecionou o Stick
explicitamente (`adb -s <tv ip>:5555`); os scripts do dumbtv usaram `ADB_SERIAL`.

O dono manteve o Prime Video, a Alexa, todos os aplicativos do usuário e o YouTube original. Nenhum filtro
de DNS foi instalado. Trinta e dois pacotes da lista de limpeza do projeto externo foram
desativados em quatro lotes de oito, com capturas de tela entre os lotes; nenhum foi
desinstalado e nenhum lote relatou falha suspeita. Um processo de telemetria sobrevivente
(`com.amazon.neo.minerva.logcat`) também recebeu do script as restrições de app-op
em segundo plano e a entrada na lista de bloqueio de rede medida em segundo plano. Portanto, apenas
reativar os pacotes não desfaria todas as mudanças feitas por esse script.

Para preservar as atualizações de firmware:

- `com.amazon.tv.forcedotaupdater.v2` e `com.amazon.tv.easyupgrade` foram mantidos.
- A etapa externa `lockdown.sh` foi pulada: ela também restringe o trabalho em segundo plano
  do atualizador, então apenas manter os pacotes do atualizador ativados é insuficiente.
- A configuração de DNS/VPN não foi alterada.
- O script de limpeza define as escalas de animação de janela e de transição como `0.5`.
  Ambas foram restauradas para o `1.0` do backup; nenhum ganho ou perda na velocidade
  das animações foi medido neste aparelho.

Uma reinicialização após a limpeza voltou para a tela inicial da Amazon e restaurou a conexão ADB.
Os 32 pacotes desativados continuaram desativados também após a reinicialização posterior do launcher.
Esta execução curta não comprova a segurança dos pacotes no longo prazo, atualizações de firmware
bem-sucedidas nem redução do tráfego de telemetria; nenhuma lista de debloat reutilizável é submetida.

## Um teste de Início injetado que passou não pegou uma falha com o controle real

O launcher da Amazon continuou ativado. O instalador do dumbtv ativou o serviço de
acessibilidade dele, `tv.dumbtv.home/tv.dumbtv.home.Guard`, e definiu o parâmetro global do
alarm-manager `min_futurity=0`. O script de verificação dele encontrou o assistente vinculado e
uma tecla Início injetada voltou para o dumbtv. Após uma reinicialização, o dumbtv já estava em primeiro
plano antes de a verificação rodar, e essas checagens passaram de novo.

**Mesmo assim, o controle físico do Fire TV abriu a tela inicial da Amazon mais tarde.** Naquele
momento o assistente ainda estava ativado e vinculado, `accessibility_enabled` era `1`
e `min_futurity=0` continuava presente. Um assistente vinculado e uma checagem
`adb shell input keyevent HOME` que passa não comprovaram um tratamento confiável da tecla Início
física.

Os logs mostraram várias aberturas da tela inicial em intervalos curtos, com algumas aberturas do
dumbtv no meio. Isso sugere uma interação de temporização, mas não isola a causa nem
prova que pressionamentos repetidos causaram a falha.

A recuperação documentada pelo projeto externo, executar de novo `scripts/launcher.sh -y`
com o `ADB_SERIAL` correto, reinstalou a mesma versão e revinculou o assistente
dele. Em seguida, as Configurações do Fire TV foram abertas com:

```sh
adb -s <tv ip>:5555 shell am start -a android.intent.action.MAIN -c android.intent.category.LEANBACK_SETTINGS
```

O dono pressionou brevemente Início uma vez no controle físico do Fire TV e confirmou
que o dumbtv abriu. Esse é um único teste de recuperação bem-sucedido, não uma prova de que pressionamentos
rápidos, pressionamentos longos ou outra reinicialização após a recuperação sejam confiáveis. Não
remova a tela inicial da Amazon nem desative mais pacotes para contornar essa observação.

## Controle do projetor e HDMI-CEC

O dono relatou que controla o Stick com o controle remoto do projetor conectado.
Após a instalação do launcher, `dumpsys hdmi_control` ainda informava
`mHdmiControlEnabled: true` e `mHdmiCecVolumeControlEnabled true`; a configuração global
`hdmi_control_enabled` era `1`. Os serviços de HDMI/CEC e do controle foram deixados
como estavam. Estas são verificações de configuração: a navegação pelo controle do projetor e o comportamento
do volume com a tecla mantida pressionada após as mudanças não foram confirmados depois pelo dono.

## Papéis de parede e ordem dos apps no Fire OS 8

O ADB não conseguiu ler `/sdcard/Android/data/tv.dumbtv.home/files/home.conf`
(`Permission denied`). O dumbtv 1.3 aceita uma alternativa com permissão de escrita:

```text
/sdcard/Android/media/tv.dumbtv.home/home.conf
/sdcard/Android/media/tv.dumbtv.home/wallpapers/
```

A [documentação do launcher dele](https://github.com/humblemuzzu/dumbtv/blob/14c74e1728360bb42dd8fa749416101fd545f4b2/launcher/README.md)
descreve esse caminho. A configuração da pasta de mídia é mesclada uma única vez às configurações
existentes quando a tela inicial volta; só as chaves fornecidas são alteradas. Os arquivos de papel de parede
das duas pastas suportadas são considerados. Este é um suporte específico do app, não uma forma geral
de contornar as restrições do Android aos dados de apps.

Três paisagens JPEG de 1920 x 1080 foram copiadas para a pasta de papéis de parede de mídia,
cerca de 1,1 MB no total. Esta configuração colocou os apps pedidos em primeiro lugar:

```ini
background=image
dim=40
rotate=hourly
order=custom
apps.order=com.amazon.firetv.youtube,com.netflix.ninja,com.crunchyroll.crunchyroid,in.startv.hotstar
```

Os quatro nomes de pacotes foram conferidos com os pacotes instalados neste Stick.
Sair da tela inicial para as Configurações e voltar aplicou as mudanças sem forçar a parada
do launcher. O foco inicialmente continuou no app selecionado antes, então a fileira
foi rolada para a esquerda antes de avaliar a ordem. Uma captura de tela do aparelho confirmou o
papel de parede e **YouTube, Netflix, Crunchyroll, JioHotstar** como os quatro primeiros blocos.
A troca de hora em hora foi configurada, mas um teste de troca ao longo de uma hora não foi feito.
Nenhuma foto, APK, configuração privada ou captura de tela do aparelho está incluída aqui.

## Verificações restantes e limites da recuperação

Reprodução, Alexa, volume com a tecla mantida pressionada, controle pelo controle do projetor, pressionamentos
rápidos/longos de Início e persistência após reinicializar depois da recuperação continuam sem verificação. O fechamento
da depuração ainda estava pendente quando estas notas foram escritas; uma conexão ADB voltar após uma
reinicialização não é evidência de que a depuração foi fechada.

O `launcher/install.sh --undo` externo documenta devolver a tela inicial à Amazon
mantendo o dumbtv como app instalado; esse desfazer não foi exercitado nesta
sessão. Revise o script externo de restauração completa em relação ao estado salvo antes
de usá-lo: ele redefine mais do que os estados de ativação dos pacotes. Nenhum root, escrita na partição
do sistema ou redefinição de fábrica foi usado ou testado.
