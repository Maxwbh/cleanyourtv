> Tradução para o português do Brasil de [addons/game-day/README.md](../../../../addons/game-day/README.md). Em caso de divergência, prevalece a página em inglês.

# Game Day

Os próximos jogos dos seus times na tela inicial (Game Day = Dia de jogo), em contagem regressiva, a partir de
calendários que você já tem. Para o launcher [Clean Your TV](../../../../README.pt-BR.md) ele declara um
[cartão de módulo](../../modules.md) ("Game Day", em que OK abre as configurações dele) e, com a chave
`game_day` do launcher, entrega à tela inicial o próximo jogo de cada time: o painel abaixo do relógio mostra
"Minnesota Wild at Dallas Stars" e "Puck drop in 2h 18m", depois "Live now" (Ao vivo agora) enquanto o jogo
acontece, e alterna entre os seus times a cada 30 segundos. Em qualquer outra tela inicial de Android TV ele é um
app comum com as suas configurações.

![As configurações do Game Day em uma TV](../../../../addons/game-day/screenshot.jpg)

- **Qualquer time, qualquer esporte, dos seus próprios calendários.** O Game Day lê links de assinatura de
  calendário: Stanza, o feed "adicionar ao calendário" do próprio time, o "Endereço secreto no formato iCal" do
  Google Agenda, um site de tabelas de jogos que você possa usar para uso pessoal. Um link por time. Ele não traz
  nenhuma fonte própria de tabelas (veja abaixo).
- **Uma vez por time.** O próximo evento de cada calendário dentro de uma semana ganha uma vez; um jogo que está
  em dois dos seus calendários (quando você segue os dois times) aparece uma vez só. Nada dentro de uma semana: o
  painel fica oculto.
- **Sem placares.** Não há dados ao vivo: "Live now" vai do início do evento no calendário até o fim dele (ou a
  duração típica de um jogo), e nunca se mostra placar, período nem entrada, então nada é estragado por spoiler.
- **A palavra de cada esporte.** Cada calendário é associado a um esporte, que define a palavra antes da contagem
  regressiva (o app a mostra em inglês):

| Esporte | Palavra |
|---|---|
| American football, Rugby, Soccer (futebol americano, rúgbi, futebol) | Kickoff |
| Australian rules football (futebol australiano) | First bounce |
| Badminton, Pickleball, Table tennis, Tennis, Volleyball (badminton, pickleball, tênis de mesa, tênis, vôlei) | First serve |
| Baseball, Softball (beisebol, softbol) | First pitch |
| Basketball (basquete) | Tip-off |
| Boxing, MMA (boxe, MMA) | Opening bell |
| Cricket (críquete) | First ball |
| Curling | First stone |
| Darts (dardos) | Game on |
| Field hockey (hóquei sobre a grama) | Push-back |
| Gaelic football, Hurling (futebol gaélico, hurling) | Throw-in |
| Golf (golfe) | Tee time |
| Handball (handebol) | Throw-off |
| Hockey (hóquei no gelo) | Puck drop |
| Horse racing (corrida de cavalos) | Post time |
| Lacrosse | Face-off |
| Motor racing, flag start (automobilismo, largada com bandeira: NASCAR, IndyCar, carros esporte) | Green flag |
| Motor racing, light start (automobilismo, largada com luzes: F1, F2, F3, MotoGP, Formula E) | Lights out |
| Pro wrestling (luta livre profissional) | Bell time |
| Rowing, Sailing (remo, vela) | Start gun |
| Cycling, Esports, Other (ciclismo, e-sports, outro) | Starts |

  Um evento do calendário que não é um jogo (um draft, uma mensagem de boas-vindas) mostra o próprio título com
  "Starts". No automobilismo e nos outros esportes individuais, treinos, classificações e sessões de shootout
  dizem "Starts", e o evento principal recebe a palavra.

## Por que não há uma fonte de tabelas embutida

Dados esportivos gratuitos com placares ao vivo não estão disponíveis em termos que permitam um app como este: os
sites das ligas e os feeds não oficiais mais conhecidos proíbem a coleta automatizada, e os serviços que a
permitem exigem que cada pessoa se cadastre para obter uma chave. Os calendários que você assina são feitos para
ser buscados por apps de calendário, e o Game Day é um deles, para os seus próprios calendários na sua própria
TV. Só você sabe quais calendários pode usar; o Game Day não busca mais nada.

## Como configurar

Com o controle: abra o Game Day, **Adicionar calendário**, e digite ou cole o link, um nome, o esporte e uma cor
(36, em três tons). Links longos, como o endereço secreto do Google, são cansativos de digitar com um controle, e
por isso existe também um script.

De um computador: copie `calendars.example.txt` para `calendars.txt` (ignorado pelo git: os links são segredos),
coloque um calendário por linha no formato `sport | name | link`, opcionalmente `| colour`, e execute

```bash
TV_HOST=<tv ip> addons/game-day/setup.sh        # Windows: addons\game-day\setup.ps1 -TvHost <tv ip>
```

Ele substitui a lista na TV e imprime como cada calendário foi carregado. Os links nunca são impressos nem
mostrados por completo: as configurações mostram `calendar.google.com/…`.

Na tela inicial, defina a chave `game_day` do launcher como `io.github.justinnewman.gameday` em `config.xml` ou em
um tema (veja [`docs/switches.md`](../../switches.md)). Com o painel de F1 do seu tema (`race_calendar`)
também ativado, o fim de semana de F1 entra no rodízio como uma vez. Use ou esse painel ou um calendário de F1
aqui, não os dois, ou o fim de semana aparece duas vezes.

## Compilar e instalar

JDK 17 e a plataforma 34 do Android SDK com build-tools 34.0.0, como para o launcher:

```bash
cd addons/game-day && ./gradlew assembleRelease
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py --push app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Aperte Home: o launcher pergunta uma única vez se deve mostrar o cartão.

**Aparelhos TCL:** o gerenciador de inicialização de apps do firmware (`TclAppBoot`) se recusa a iniciar um app a
pedido de outro app se ele não tiver o app-op `AUTO_START` da TCL, então a tela inicial não vê jogos e o script
recebe "Could not find provider". Os scripts de configuração o permitem para o Game Day; para fazer isso à mão:
`tools/tv.py 'appops set io.github.justinnewman.gameday AUTO_START allow'`.
Visto em uma TCL 55Q77K (Google TV 14); `appops reset io.github.justinnewman.gameday` desfaz.

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | Só para buscar os links de calendário que você adiciona, no máximo uma vez por dia cada. Nada mais vai para a internet. |

Sem conta, sem telemetria, sem anúncios, sem serviço em segundo plano: um calendário só é buscado quando a tela
inicial ou as configurações pedem os jogos e a cópia dele tem mais de um dia, e uma busca que falha mantém a
última cópia boa. O que a tela inicial lê (quem joga, quando, a cor) é compartilhado por um provider somente
leitura que nunca contém um link; a porta de entrada do script de configuração exige `WRITE_SECURE_SETTINGS`, que
só o shell do ADB tem. Nada entra em backup.

## Testado em

Hisense 75U75N (`hengshan`), Google TV 12, firmware `STT2.230310.002`, em 26 de outubro de 2026: dois calendários
pelo script de configuração (um feed do Stanza por meio do endereço secreto do Google Agenda, e o feed do próprio
time por meio de uma importação do Google), as configurações e a grade de 36 cores com o controle, e a tela
inicial com a chave `game_day` do launcher: as contagens regressivas, "Live now" a partir de um calendário de
teste, o rodízio com pontos, e um fim de semana de F1 de teste como uma vez.

## Mantenedor

[@justin-newman](https://github.com/justin-newman)
