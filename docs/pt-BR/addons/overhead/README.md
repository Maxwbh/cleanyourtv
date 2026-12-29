> Tradução para o português do Brasil de [addons/overhead/README.md](../../../../addons/overhead/README.md). Em caso de divergência, prevalece a página em inglês.

# Overhead

Uma proteção de tela (o "Daydream" do Android) para qualquer Android TV ou Google TV que mostra os aviões acima de um
lugar que você escolhe, ao vivo, em um mapa desenhado para a tela: cada avião com seu indicativo de chamada, altitude e
velocidade, um rastro que se apaga mostrando por onde ele passou e um cartão sobre um deles (companhia aérea, tipo,
matrícula, a rota quando ela é plausível, altitude, subida ou descida, velocidade e rumo). Um avião que acabou de
aparecer recebe o cartão primeiro; fora isso, o cartão passa para o próximo avião a cada 10 segundos. Entre as
atualizações de 4 segundos, cada avião segue voando suavemente com sua velocidade, curva e subida, então nada dá saltos.
Helicópteros têm um ícone próprio com o rotor girando. Um relógio e "12 aviões no ar" ficam em um canto.

Seis visuais: **Radar noturno** (anéis verdes e uma varredura giratória), **Minimalista claro**, **Minimalista escuro**
(o mesmo desenho plano em tons de ardósia suaves, sem brilho), **CRT retrô** (âmbar, linhas de varredura),
**Carta aeronáutica** (azul-marinho, rosa dos ventos, aviões coloridos pela altitude) e **Aurora** (véus coloridos lentos).

A proteção de tela não usa teclas: qualquer tecla acorda a TV de volta para onde ela estava. Pacote `com.gathin.overhead`. No Android TV,
ela aparece como **Overhead** nas configurações de proteção de tela da TV; as configurações do Google TV só oferecem a
proteção de tela Ambient do próprio Google, então nele é o `setup.sh` que torna o Overhead a proteção de tela. Na tela inicial do cleanyourtv, ele também é um cartão de módulo, **Overhead**: OK
mostra a imagem na hora, Esquerda e Direita mudam o estilo (e o mantêm, também para a proteção de tela), OK abre as
configurações, Voltar retorna à tela inicial.

![Overhead em uma TV: aviões sobre um mapa no estilo radar noturno](../../../../addons/overhead/screenshot.jpg)

## O que você pode configurar

| Configuração | Padrão | `setup.sh` | Na TV |
|---|---|---|---|
| Centro do mapa, em graus decimais | 51.4700, -0.4543 (London Heathrow, como exemplo) | `LAT=` `LON=` | dois campos de texto |
| Raio: do centro às bordas esquerda e direita | 20 km | `RADIUS_KM=` 5 a 125 | 5, 10, 15, 20, 30, 40, 60, 80, 125 km |
| Estilo | `radar` | `STYLE=` `radar`, `minimal`, `dusk` (minimalista escuro), `retro`, `chart`, `aurora` | OK passa por eles; Esquerda e Direita no cartão |
| Unidades | `aviation` (pés e níveis de voo, nós) | `UNITS=` `aviation` ou `metric` (m, km/h) | OK alterna |
| Cantos do HUD: onde o cartão e o relógio podem ficar | `rotate` (os quatro cantos, em sequência) | `HUD=` `rotate` ou `diagonal` (só superior direito e inferior esquerdo) | OK alterna |
| Marca central: o ponto do centro, seu anel pulsante e o anel da bússola | `auto` (somente em um aeroporto) | `CENTRE_MARK=` `auto`, `on` ou `off` | OK alterna |
| Rastros: quanto do trajeto de cada avião é desenhado | `short` (cerca dos últimos 90 s) | `TRAIL=` `short`; os últimos `30s`, `60s`, `120s` ou `300s`; os últimos `2km`, `5km`, `10km`, `20km` ou `40km` de trajeto; ou `full` (o trajeto completo desde que o avião apareceu) | OK alterna |
| Texto do relógio: o relógio e sua linha "aviões no ar" | `100` (%) | `CLOCK_SIZE=` `100`, `115`, `130`, `150`, `175` ou `200` | OK alterna |
| Texto do cartão: o cartão sobre um avião, que cresce junto | `100` (%) | `CARD_SIZE=` as mesmas opções | OK alterna |
| Rótulos dos aviões: o indicativo e a altitude ao lado de cada avião | `100` (%) | `LABEL_SIZE=` as mesmas opções | OK alterna |
| Pista em uso: uma linha abaixo de "aviões no ar", como "BUD · pousos 13R · decolagens 13L" | `off` | `RUNWAY_INFO=` `off` ou `on` | OK alterna |
| Lugares movimentados enquanto não há nada no ar | `off` | `BUSY_PLACES=` `off` ou `on` | OK alterna |
| De qual aeroporto trata a linha da pista | `auto` (o aeroporto mais próximo do centro que tenha pistas no mapa) | `RUNWAY_AIRPORT=` `auto`, ou um código IATA (`BUD`) ou ICAO (`LHBP`) | só pelo `setup.sh` |
| Quando a proteção de tela inicia: minutos sem pressionar uma tecla | o da própria TV | `IDLE_MINUTES=` | as configurações de proteção de tela ou de energia da própria TV |

A área visível tem 2 x o raio de largura e a altura que o formato da tela der: 40 x 22,5 km no padrão de 20 km em uma
TV 16:9. O detalhe do mapa acompanha a escala, não o estilo: em 20 km você vê vilarejos, bairros e estradas até as
secundárias; em 40 km, cidades e as estradas maiores; em 80 km, cidades grandes. Os anéis do radar mudam junto (1, 2, 5,
10, 20 ou 50 km), no máximo cinco.

Tudo fica guardado em `settings.txt`, no armazenamento do próprio app, um `key=value` por linha:

```
lat=51.4700
lon=-0.4543
radius_km=20
style=radar
units=aviation
hud=rotate
centre_mark=auto
trail=short
clock_size=100
card_size=100
label_size=100
runway_info=off
runway_airport=auto
busy_places=off
```

Uma chave ausente ou um valor fora da faixa usa o padrão daquela chave; `lat` e `lon` só valem juntos.

Por padrão, a marca central e o anel da bússola só aparecem quando há um aeroporto a até 3 km do centro; assim, eles não
são desenhados quando o centro foi escolhido para enquadrar, por exemplo, uma casa e um aeroporto em dois cantos.
`centre_mark=on` sempre os desenha; `off`, nunca. Os anéis de alcance do radar não são afetados.

Um rastro ganha um ponto a cada meio segundo. `short` guarda os últimos 180 pontos (cerca de 90 segundos) e os apaga aos
poucos em direção à cauda. As opções de tempo e de km guardam os pontos desse último trecho e se apagam do mesmo jeito;
`full` guarda o trajeto completo enquanto o avião está na tela e apaga só os 30% mais antigos, até 35% do brilho, para
que continue legível de onde ele veio. Quando o avião sai, o rastro se apaga com ele. Os tamanhos de texto multiplicam o
do próprio estilo (o texto do CRT retrô já é maior); em 200% o relógio e o cartão ainda cabem dentro das margens da
tela, e os ícones dos aviões mantêm o tamanho.

### Lugares movimentados

Com `busy_places=on`, o mapa não fica parado em um céu vazio. Quando nada esteve no ar na sua tela por dois minutos, ele
vai para um aeroporto movimentado, com 20 km ao redor: London Heathrow, Frankfurt, Dubai, Tokyo Haneda, Sydney ou Los
Angeles. A linha abaixo do relógio passa então a mostrar o nome do lugar. Ele fica lá por até três minutos e segue
adiante após 30 segundos quando aquele lugar também está vazio. Uma em cada oito requisições pergunta sobre o seu próprio
centro, ou seja, mais ou menos a cada meio minuto; assim que houver algo no ar ali, o mapa volta para casa. O próximo
mapa carrega antes de a tela mudar. A linha da pista só aparece no seu próprio centro. Quando o adsb.fi não responde, o
mapa fica onde está.

### Pista em uso

Com `runway_info=on`, o bloco do relógio ganha mais uma linha, no mesmo texto da contagem de aviões: o código do
aeroporto e a pista que ele parece estar usando, por exemplo `BUD · landing 13R · taking off 13L` (em português, "BUD ·
pousos 13R · decolagens 13L"; em húngaro, `BUD · leszállás 13R · felszállás 13L`), só a parte vista até agora
(`BUD · landing 13R`) ou `BUD · runway 31` quando pousos e decolagens usam a mesma cabeceira. Nada aparece até que um
avião a revele; quando o último sinal tem mais de 10 minutos, a linha avisa (`· 25 min ago`). É um palpite a partir do
tráfego, não uma informação do controle de tráfego aéreo.

Como ele deduz, a cada consulta: um avião abaixo de 4000 pés que desce a 300 pés/min ou mais, voa a até 15° da direção de
uma pista e a até 400 m do prolongamento do seu eixo, entre 8 km antes daquela cabeceira e o meio da pista, está pousando
naquela cabeceira. Um que sobe do mesmo jeito, do meio da pista até 8 km depois da extremidade oposta, está decolando;
também está decolando um que rola pela pista, a até 100 m do seu eixo, a 40 nós ou mais e pelo menos 5 nós mais rápido que na posição anterior (um
pouso desacelera ali, então não conta). Só posições recentes contam. Um sinal no sentido oposto apaga o outro modo, já que
o aeroporto inverteu a operação. As pistas são as do próprio mapa (as linhas de pista do OpenMapTiles a até 4 km do rótulo
do aeroporto); o aeroporto é o de `RUNWAY_AIRPORT` ou, com `auto`, o mais próximo do centro da tela que tenha pistas no
mapa. A linha é omitida quando esse aeroporto ou suas pistas não estão no mapa.

Limitações: ela precisa de tráfego, então uma noite tranquila não mostra nada ou mostra uma resposta antiga. A regra de
altitude é fixa em 4000 pés (altitude de pressão), então aeroportos muito acima do nível do mar não são cobertos. Os
designadores vêm do `ref` da pista no mapa, quando existe; sem ele, são calculados a partir do rumo verdadeiro,
arredondado para 10°, enquanto os designadores reais são magnéticos; por isso, onde a declinação magnética é grande (mais
de uns 5°), o número pode errar por um; L, C e R vêm então da posição lado a lado das pistas paralelas. O aeroporto só é
escolhido pelo `setup.sh`; as configurações na TV ligam e desligam a linha.

As configurações na TV ficam na entrada da própria proteção de tela (Configurações da TV > Proteção de tela > Overhead >
configurações) e atrás do OK no cartão. O Google TV não tem entrada de configurações para outras proteções de tela, então
nele use o cartão ou o `setup.sh`.

## Instalar

JDK 17 e Android SDK 34, como no launcher, e o `tools/venv` do README principal. Os pequenos scripts `gradlew`
reutilizam o Gradle wrapper de versão fixada do launcher com esta pasta como projeto, então mantenha esta pasta dentro do
repositório ao compilar.

```sh
TV_HOST=192.168.1.50 addons/overhead/build-and-install.sh
```

```powershell
powershell -ExecutionPolicy Bypass -File addons\overhead\build-and-install.ps1 -TvHost 192.168.1.50
```

## Definir o lugar e torná-lo a proteção de tela

Experimente primeiro pelo cartão e mantenha sua proteção de tela atual: `--settings-only` (`-SettingsOnly`) grava as
configurações e não muda mais nada na TV. Abra o Overhead pela tela inicial para vê-lo.

```sh
TV_HOST=192.168.1.50 LAT=51.4700 LON=-0.4543 RADIUS_KM=30 addons/overhead/setup.sh --settings-only
```

Quando gostar, rode sem a opção: isso também torna o Overhead a proteção de tela da TV.

```sh
TV_HOST=192.168.1.50 LAT=51.4700 LON=-0.4543 addons/overhead/setup.sh
TV_HOST=192.168.1.50 STYLE=chart UNITS=metric IDLE_MINUTES=10 START=1 addons/overhead/setup.sh
TV_HOST=192.168.1.50 addons/overhead/setup.sh --defaults            # configurações de volta ao padrão; a proteção de tela continua
TV_HOST=192.168.1.50 addons/overhead/setup.sh --off                 # proteção de tela e tempo limite anteriores de volta
```

```powershell
addons\overhead\setup.ps1 -TvHost 192.168.1.50 -Lat 51.4700 -Lon -0.4543 -RadiusKm 30 -SettingsOnly
addons\overhead\setup.ps1 -TvHost 192.168.1.50 -Lat 51.4700 -Lon -0.4543 [-Style chart] [-Units metric] [-IdleMinutes 10] [-Start]
addons\overhead\setup.ps1 -TvHost 192.168.1.50 -Defaults
addons\overhead\setup.ps1 -TvHost 192.168.1.50 -Off
```

Só o que você informa é alterado; as outras configurações na TV ficam como estão. Os valores são conferidos antes de
qualquer coisa chegar à TV e gravados pelo provider do próprio app, que só o shell do ADB pode usar. A proteção de tela e o
tempo limite para apagar a tela que a TV tinha antes da primeira execução ficam guardados para o `--off`, que restaura os dois; `build-and-install.sh --uninstall`
faz o `--off` e remove o app.

`IDLE_MINUTES` define `screen_off_timeout`, o tempo depois do qual a TV inicia a proteção de tela; na maioria das TVs, o
mesmo valor está em Configurações da TV > Proteção de tela (ou Economia de energia) como "When to start" (Quando
iniciar). Alguns aparelhos entram em espera nesse momento, em vez de abrir a proteção de tela: nesse caso, escolha o tempo
nas configurações da própria TV.

O Overhead é uma proteção de tela comum e não mantém a tela ligada: enquanto ele roda, a TV continua contando como ociosa,
então o timer "turn off after" (desligar após) da própria TV (por exemplo, 15 minutos sem pressionar uma tecla) desliga o
aparelho como faria com a proteção de tela original. O cartão aberto pela tela inicial é uma tela de app comum, então a
proteção de tela da TV também pode iniciar por cima dele.

A tela de relógio do próprio CleanYourTV é separada da proteção de tela escolhida nas configurações da TV, e duas chaves
de tema a abrem a partir da tela inicial (o aerial, por exemplo, define as duas). O Overhead não exige nenhuma mudança no
launcher; o que as chaves fazem com ele:

| Chave do tema | O que acontece na tela inicial |
|---|---|
| `home_idle_clock_minutes` acima de 0 | Depois desse número de minutos, o relógio abre no lugar do Overhead, e o Overhead só inicia por cima do relógio quando o tempo ocioso da própria TV se esgota. Defina como 0 para que o tempo ocioso da TV inicie o Overhead diretamente. |
| `back_opens_clock: true` | Voltar abre o relógio. Ele não mantém a tela ligada, então o Overhead ainda inicia após o tempo ocioso da TV. |
| `back_opens_clock: false` (o padrão) | Voltar na tela inicial não faz nada; o Overhead inicia após o tempo ocioso da TV. |

Voltar na tela inicial não consegue iniciar o Overhead em si: ali o launcher só abre o próprio relógio.

Suas coordenadas ficam na TV (o provider, `settings.txt` e as requisições abaixo); mantenha-as fora das capturas de tela
que você compartilha e fora dos commits.

## Fontes de dados e seus termos

| O quê | De onde | Com que frequência | Termos |
|---|---|---|---|
| Posições, indicativos, tipos e matrículas das aeronaves | API de dados abertos do [adsb.fi](https://adsb.fi) (`opendata.adsb.fi/api/v3/lat/…/lon/…/dist/…`), sem chave | a cada 4 s enquanto está na tela; após um erro, 8 s dobrando até 2 min (servidor ou rede) ou 60 s dobrando até 15 min (requisição recusada), para que uma TV nunca o sobrecarregue | uso pessoal e não comercial, no máximo 1 requisição por segundo, e o adsb.fi precisa ser creditado: a tela sempre mostra "adsb.fi" |
| O mapa | blocos vetoriais do [OpenFreeMap](https://openfreemap.org) (esquema OpenMapTiles) | uma vez por lugar: os blocos e o mapa montado ficam em cache na TV por 30 dias (para um lugar movimentado, só o mapa montado) | © OpenMapTiles, © colaboradores do OpenStreetMap (ODbL), sempre mostrado na tela |
| Rotas e companhias aéreas no cartão | [adsbdb.com](https://www.adsbdb.com) primeiro, depois [hexdb.io](https://hexdb.io), pelo indicativo; a lista de companhias do adsbdb pelo prefixo de três letras do indicativo | para as aeronaves na tela, primeiro a do cartão; no máximo uma requisição a cada 2 s somando os dois, cada indicativo em cache por 7 dias | APIs gratuitas, sem chave (o adsbdb permite 512 requisições por minuto por endereço); as listas de rotas são trabalho de David J Taylor e Jim Mason e são apenas consultadas e mostradas, nunca distribuídas com o app |

A linha de atribuição "adsb.fi · © OpenMapTiles · © OpenStreetMap" está sempre na tela e se move junto com o relógio e o
cartão.

**Limites de requisições e várias TVs em uma casa.** Estes são serviços gratuitos; respeite os limites deles. Todas as TVs
de uma casa chegam a eles pelo mesmo endereço público, então suas requisições se somam:

| Serviço | Uma TV, no máximo | Três TVs | O limite |
|---|---|---|---|
| adsb.fi | 1 requisição a cada 4 s | 0,75 por segundo | 1 por segundo por endereço |
| adsbdb.com | 20 por minuto, e só para indicativos que ela não viu nos últimos 7 dias | 60 por minuto | 512 por minuto por endereço |
| hexdb.io | 10 por minuto, da mesma forma | 30 por minuto | nenhum publicado; uma recusa o pausa por um minuto |
| OpenFreeMap | uma vez por lugar, depois 30 dias pelo cache | | |

Até três TVs rodando o Overhead ao mesmo tempo ficam dentro de todos os limites. Uma quarta chegaria a uma requisição por
segundo no adsb.fi, e mais do que isso passaria do limite: o adsb.fi então recusa requisições, e cada TV recua por conta
própria (60 s dobrando até 15 min), de modo que as TVs ficam mais lentas em vez de sobrecarregá-lo, e o mapa fica
desatualizado. Fique em três ao mesmo tempo. As consultas de rota continuam poucas por mais movimentado que o céu esteja:
cada indicativo é consultado uma vez por semana, uma requisição por vez com intervalo de 2 s.

**Por que alguns cartões não têm rota.** As rotas dos dois serviços vêm de listas da comunidade que muitas vezes estão
desatualizadas ou pertencem a outro voo com o mesmo indicativo, e cada um conhece rotas que o outro não tem; por isso, os
dois são consultados e é mostrada a primeira rota que passa em três verificações: confirmada no último ano (o hexdb.io
informa uma data; o adsbdb não, então suas rotas contam como recentes), o avião está no caminho (passar por ele acrescenta
no máximo 30% à distância direta) e ele está indo na direção do destino (dentro de 75 graus). Perto de qualquer um dos
aeroportos (60 km), as duas últimas não são verificadas, pois os aviões fazem curvas ali. Com a linha da pista ligada, o
que o avião acabou de fazer também conta: um avião visto pousando naquele aeroporto não recebe uma rota para outro lugar
e, sem nenhuma rota, o próprio cartão informa isso ("BUD · pousos 13R"). Tudo o que falha é omitido, em vez de ser
mostrado errado. A companhia aérea aparece sempre que o adsbdb conhece o prefixo do indicativo, com ou sem rota.

O mapa carrega enquanto uma linha "Carregando o mapa… 42%" aparece no canto; sem rede, a tela ainda mostra o que tem e diz
"Sem dados de voo – nova tentativa em 2 min", e nunca para por causa de um erro.

## Marcas permanentes na tela (burn-in)

Nada fica parado. O mapa, os anéis, a bússola e o centro se movem juntos em uma figura lenta de ±16 px (períodos de 23 e
31 minutos), em passos bem menores que um pixel. O relógio, o cartão e a atribuição trocam de canto a cada 10 minutos com
uma transição de 3 segundos e, enquanto isso, deslizam ±10 px por conta própria. Com `hud=diagonal`, eles alternam só entre o canto superior direito e o inferior esquerdo (a atribuição fica no inferior direito), o que mantém livres os cantos superior esquerdo e inferior direito, para uma casa e um aeroporto posicionados ali. A varredura, a aurora
e os aviões se movem de qualquer jeito. Os estilos escuros mantêm o mapa discreto: o elemento mais brilhante que fica no
lugar está abaixo de 35%.

## Memória

O app mantém um bitmap do mapa: do tamanho da tela mais uma margem de 48 px, RGB_565 (cerca de 4,7 MB em 1080p). Uma
thread em segundo plano o desenha uma vez por lugar e estilo. Com `busy_places=on`, o app mantém um segundo bitmap
enquanto o próximo mapa carrega. Tudo o que é feito por quadro são linhas, círculos e textos curtos. O app os desenha
cerca de 30 vezes por segundo, quase sem alocações. Um rastro `short` ocupa 1,4 KB por avião; os mais longos começam com
0,8 KB e dobram conforme a necessidade, pulam pontos a menos de 2 px (um helicóptero pairando não acrescenta nenhum) e
param em 4.096 pontos (48 KB): ali, a metade mais antiga é reduzida a um ponto sim, outro não, para que um rastro `full`
longo mantenha a cauda. Os dados do mapa são simplificados para a resolução da tela e guardados em disco, então iniciar
com um mapa em cache não exige baixar blocos. Algumas threads em segundo plano (download do mapa, desenho do mapa,
aeronaves, rotas), e só enquanto a imagem está na tela: quando a proteção de tela ou o cartão fecha, elas param. Feito
para TVs com 1 GB de RAM.

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | Para buscar as aeronaves no adsb.fi, os blocos do mapa no OpenFreeMap e as rotas e companhias aéreas no adsbdb.com e no hexdb.io, por HTTPS, enquanto a proteção de tela ou o cartão está na tela. |

Isso é tudo. O que sai: o centro e o raio do mapa para o adsb.fi (é essa a pergunta que ele responde; com `busy_places=on`, também os dos lugares movimentados), requisições
de blocos para o OpenFreeMap (que revelam a região) e o indicativo do avião no cartão para o adsbdb.com e o hexdb.io, cada uma com o user
agent `cleanyourtv-overhead/1.0`; cada serviço vê o endereço IP da TV, como em qualquer visita. Sem conta, sem chave, sem
telemetria, sem anúncios, sem serviço em segundo plano, sem permissão de localização: o lugar é o que você digitou. As
configurações e os caches ficam no armazenamento do próprio app (os backups estão desativados). O provider pelo qual o
`setup.sh` grava exige `WRITE_SECURE_SETTINGS`, que o shell do ADB tem e os apps não, então nenhum outro app consegue
alterar as configurações.

## Testado em

TCL Smart TV Pro (G08), Google TV 14 (firmware AU02): o cartão nos estilos radar, chart e minimal, em inglês e húngaro, e o Overhead como proteção de tela da TV
(iniciado após o tempo ocioso, e a TV ainda se desligou sozinha no seu próprio timer de desligamento).
A leitura da configuração, o pipeline do mapa, o modelo de movimento, o buffer de rastros, o parser do provider, o
recuo após erros e as verificações de rota têm testes unitários de JVM (`./gradlew testReleaseUnitTest`).
