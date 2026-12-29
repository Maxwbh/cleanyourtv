> Tradução para o português do Brasil de [addons/world-clock/README.md](../../../../addons/world-clock/README.md). Em caso de divergência, prevalece a página em inglês.

# World Clock (Relógio mundial)

Complemento opcional e off-line do CleanYourTV. Ele abre por um bloco comum da Android TV ou por um cartão de
módulo spec-1. A primeira visualização contém **Local, Londres e Sydney**. É um app Android
independente; nada muda no código-fonte, na configuração, na identidade de assinatura ou no comportamento da tela Início do launcher.

Escolha até seis relógios. Cada um mostra a hora, a data local, a diferença em relação ao UTC e a diferença de
dias de calendário em relação à data local da TV. Local segue o fuso horário configurado na TV. Os fusos com
nome usam as regras da plataforma, incluindo as mudanças de horário de verão e diferenças de horas fracionadas.
A precisão depende do relógio da TV e dos dados de fuso horário instalados; este app não baixa atualizações nem determina a localização.

## Teclas do controle remoto

- As setas movem entre os relógios, Adicionar cidade, Formato do relógio e Proteção de tela. O movimento horizontal é espelhado em RTL.
- OK em um relógio abre Trocar cidade, Mover para a posição anterior, Mover para a próxima posição e Remover cidade, quando aplicável.
- Adicionar cidade abre uma lista pesquisável. Pressione OK no campo de texto para usar o teclado da TV, Baixo para
  escolher um resultado ou a ação Concluído do teclado para retornar à lista. Voltar cancela sem editar os relógios.
- Formato do relógio oferece a configuração da TV, 12 horas ou 24 horas.
- Pelo menos um relógio permanece. Voltar sai do app. As atualizações dos relógios mudam o texto sem reconstruir o foco.

Os nomes das cidades vêm do catálogo de fusos horários IANA da TV, e não de um banco de dados geográfico
completo de cidades. A busca também aceita nomes de região/fuso. A grafia antiga Katmandu é exibida e
pesquisável como Kathmandu. Não há GPS nem consulta à rede.

![Relógio mundial em uma Android TV](../../../../addons/world-clock/screenshot.jpg)

## Proteção de tela

Proteção de tela abre um menu fácil de usar com o controle remoto, com Prévia, Fundo, Movimento, Brilho do
relógio e Configurações de proteção de tela da TV. Escolha Relógio mundial nas configurações de proteção de tela
do Android da TV para usá-lo automaticamente. Instalar o app ou abrir a Prévia não o seleciona nem muda o tempo
limite da TV. O sistema controla a ativação e a saída por tecla; a Prévia retorna com uma nova pressão de botão
ou com Voltar. Alguns firmwares interceptam as teclas de energia/volume antes que um app as receba.

Todos os relógios configurados aparecem juntos na mesma ordem salva: uma fileira para um a três relógios, duas
fileiras para quatro a seis. São usados as cidades e o formato de relógio do app normal. Não há paginação nem uma
segunda lista de cidades para manter. Os relógios flutuam diretamente sobre o fundo, sem painéis.

Mapa-múndi (o padrão), Campo de estrelas, Céu em degradê e Preto são fundos off-line incluídos no app. O
movimento desloca os relógios lentamente dentro de uma margem reservada e anima o campo de estrelas/degradê a no
máximo 15 atualizações por segundo. O movimento reduzido mantém tudo parado e não agenda nenhum quadro de
animação. O brilho do relógio muda apenas a opacidade do texto; ele não grava o brilho do sistema. O Android
também pode escurecer uma proteção de tela real de acordo com a política de energia da TV. Não se usa flag de tela ligada nem wake lock.

O relógio de inatividade do CleanYourTV, exclusivo da tela Início (`home_idle_clock_minutes`), é separado da proteção de
tela selecionada no Android. Selecionar Relógio mundial substitui o dream do Android, não essa Activity explícita
da Home. O temporizador exclusivo da tela Início tem padrão 0/desativado; deixe-o desativado ao usar a proteção de tela
do Android. Este complemento nunca edita o launcher, seu tema, a função de Home ou as configurações. Firmwares de
TV sem seletor de proteção de tela ainda podem usar a Prévia; apps comuns não têm permissão para gravar a seleção segura diretamente.

A [silhueta decorativa do mapa](../../../../addons/world-clock/app/src/main/res/raw/world_map.txt) é feita com Natural Earth,
[dados de domínio público](https://www.naturalearthdata.com/about/terms-of-use/), a partir de
[1:110m land, v5.1.2](https://github.com/nvkelso/natural-earth-vector/blob/v5.1.2/geojson/ne_110m_land.geojson).
Os anéis de terra e lagos usam a [projeção Equal Earth](https://proj.org/en/stable/operations/projections/eqearth.html).
Eles foram simplificados a 0,10 grau, os anéis pequenos abaixo de 0,15 grau quadrado foram omitidos e as
coordenadas projetadas foram arredondadas para 0,1 unidade de viewport. Gere-o de novo com o [gerador do mapa](../../../../addons/world-clock/tools/build_map.py)
e sua entrada fixada. Todos os cálculos de projeção são feitos em tempo de desenvolvimento. É um fundo, sem
fronteiras nem marcadores de cidades. Um Canvas Path retido evita um bitmap de tela cheia ou o cache de uma
biblioteca de mapas. As 96 estrelas são geradas uma vez a partir de uma semente fixa. Não há blocos de mapa nem recursos baixados.

## Permissões

Nenhuma permissão solicitada. Sem rede, telemetria, anúncios, assinatura, conta, biblioteca nativa,
sobreposição, serviço de acessibilidade, receiver de inicialização, alarme ou worker em segundo plano sempre em execução.
O sistema vincula o ClockDream apenas como proteção de tela, protegido por BIND_DREAM_SERVICE em seu serviço;
isso é uma restrição a quem chama, não uma permissão que o app solicita. A Prévia não é exportada.
SharedPreferences locais guardam os IDs de fuso selecionados, o formato do relógio e a aparência da proteção de
tela. O backup automático/transferência entre dispositivos está desativado. O texto dos relógios é atualizado na
virada de cada minuto e reage a mudanças de hora, data e fuso horário do sistema enquanto está visível. Sair da
Activity, ocultar a janela ou parar/desvincular o dream interrompe os callbacks. O app não mantém a TV acordada.

## Compilação

JDK 17, Gradle 8.9, Android SDK platform/build-tools 34; Android Gradle plugin 8.5.2.

```sh
./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease
```

Use `--offline` quando as dependências de compilação já estiverem em cache. A compilação release usa a
configuração padrão de assinatura debug local do Android. Guarde a mesma chave privada de assinatura
para atualizações posteriores sem desinstalar; nenhuma chave nem APK pré-compilado deve ir em uma contribuição.

O app tem como alvo o Android 8.0/API 26 e posteriores e não tem restrição de ABI nativa. O JUnit é só para
testes; não há dependências em tempo de execução. Um cartão de módulo tem legenda estática e abre esta tela; ele
não pode exibir relógios ao vivo dentro da grade da tela Início do launcher. A proteção de tela usa o DreamService da plataforma.

## Validação

Testado em um Samsung C71KW-200 / AT&T Osprey, Android TV 11, ARMv7, em 1920×1080.
A captura de tela acima é da TV física, redimensionada para 1280×720. As verificações de entrada usam
D-pad/OK/Voltar injetados pelo despachante de entrada do Android, e não um controle físico.

Os 41 testes JVM cobrem lacunas/sobreposições do horário de verão, datas de transição diferentes, mudanças de
fuso local, diferenças na linha de data, diferenças de horas fracionadas, formatação, configurações salvas,
edições da lista, busca, todos os alvos de foco/alcançabilidade para um a seis relógios em LTR/RTL, deslocamento
limitado, contagem de fileiras, ordem de brilho e cancelamento de entrada/liberações órfãs na prévia. A montagem release e o lint
passam com zero erros ou avisos.

Uma compilação de instrumentação Android apenas local passou em mais 56 casos nessa TV: recuperação de
SharedPreferences danificadas; todos os layouts de um a seis relógios em escala de fonte de 100%, 150% e 200% em
contextos de configuração LTR e RTL; limpeza de callbacks/receivers da prévia para todos os fundos e opções de
movimento; e todas as 156 transições de setas na Activity real. Os casos de layout medem a largura e a altura do
texto e pegaram um erro de corte do rótulo da cidade com texto a 200%, corrigido mantendo o mínimo do
dimensionamento automático em dp físicos e permitindo que o tamanho preferido siga a escala da fonte.
Esses contextos alternativos não mudam o idioma global nem as configurações de fonte da TV. As mudanças de
instrumentação e de manifesto só para teste foram removidas depois dos testes.

A versão release final assinada também foi exercitada pela interface da TV: os quatro fundos, os três níveis de
brilho do texto, campo de estrelas em movimento e parado, os seis relógios salvos no dream nativo do Android,
saída por tecla e persistência das cidades/aparência depois de uma reinicialização a frio do processo. As cidades
e a aparência originais foram restauradas; a proteção de tela selecionada e o tempo limite existente do sistema,
de cinco minutos, foram mantidos. Esta compilação assinada tem 54.175 bytes (cerca de 53 KiB); a assinatura pode mudar o tamanho do APK.

A suíte do repositório executou 1.497 testes quando este complemento foi contribuído: 1.496 passaram, com um
caso opcional de trace real do Perfetto pulado. As verificações anteriores da versão 0.1 no aparelho cobriram a
digitação de cidade no teclado da TV, trocar/mover/remover, cancelamento de busca vazia, o limite de seis
relógios, o formato de 24 horas, a reinicialização a frio e a abertura pelo cartão de módulo.

O banco de dados de fusos horários instalado na TV fornece as regras. Não há sincronização de hora pela rede,
sobreposição de horário comercial nem relógio ao vivo dentro da grade do launcher. Outras versões do Android e
resoluções de tela ainda precisam de cobertura em aparelhos físicos; os contextos de layout RTL/escala de fonte
não substituem uma verificação completa com o idioma do sistema/controle físico. Não se faz nenhuma afirmação de
desempenho de memória, CPU ou tempo de quadro. Nenhum APK ou chave privada está incluído nesta contribuição de código-fonte.
