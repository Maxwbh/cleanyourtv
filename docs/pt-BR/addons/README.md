> Tradução para o português do Brasil de [addons/README.md](../../../addons/README.md). Em caso de divergência, prevalece a página em inglês.

# Complementos

Apps pequenos e opcionais de Android TV que se conectam ao launcher como um **cartão de módulo**, mantidos neste
repositório para serem fáceis de encontrar, compilar e revisar. O launcher em [`launcher/`](../../../launcher/) nunca
depende deles: ele é compilado, testado e tem o tamanho verificado sem esta pasta, então um complemento não pode
deixar o núcleo maior nem mudar o comportamento dele. Você só instala um complemento se quiser.

## Complementos

| Complemento | O que faz | Autor | Testado em | Permissões | Captura de tela |
|---|---|---|---|---|---|
| [Tatami](tatami/README.md) | Uma proteção de tela com quartinhos que se rearranjam em movimento lento e silencioso, em dois visuais que se alternam, desenhada ao vivo na TV e sem rede; o cartão a mostra em tela cheia, com os efeitos a um toque de distância | [@PBandDev](https://github.com/PBandDev) | Sony Android TV 10 (modelo não divulgado) | Nenhuma | <img src="../../../addons/tatami/screenshot.jpg" width="240" alt="Tatami em uma TV"> |
| [Marble Clock](marble-clock/README.md) | Um relógio de bolinhas rolantes como proteção de tela e cartão: uma roda ergue uma bolinha por minuto, e os trilhos de cinco minutos e de horas viram quando enchem; desenhado na TV, sem rede | [@magicdude4eva](https://github.com/magicdude4eva) | TCL 65Q7D Pro (Google TV 14) | Nenhuma | <img src="../../../addons/marble-clock/screenshot.jpg" width="240" alt="Marble Clock em uma TV"> |
| [Jewish Calendar](jewish-calendar/README.md) | Datas hebraicas e gregorianas offline, saudações de feriados e do Shabat, e uma proteção de tela de relógio opcional | [lionlev21](https://github.com/lionlev21) | Android TV 12 (modelo não divulgado) | Nenhuma | <img src="../../../addons/jewish-calendar/screenshot.jpg" width="240" alt="Jewish Calendar em uma TV"> |
| [Nepali Calendar](nepali-calendar/README.md) | Datas Bikram Sambat e gregorianas offline em devanágari e alfabeto latino, uma grade do mês BS com fins de semana e datas nacionais fixas em vermelho, e uma proteção de tela de relógio opcional | [@1yuv](https://github.com/1yuv) | Hisense 50A6H4 (SmartTV 4K, songshan), Android TV 11 | Nenhuma | <img src="../../../addons/nepali-calendar/screenshot.jpg" width="240" alt="Nepali Calendar em uma TV"> |
| [Frigate Glance](frigate-glance/README.md) | Pop-ups das câmeras do Frigate por cima do que estiver em reprodução | [NickLD](https://github.com/NickLD) | TCL 65Q650G | sobreposição, acessibilidade (teclas do cartão), rede, serviço em primeiro plano, início no boot | <img src="../../../addons/frigate-glance/screenshot.jpg" width="240" alt="Frigate Glance em uma TV"> |
| [Capacity Stats](capacity-stats/README.md) | Identificação do processador, barras de RAM/armazenamento, ranking da última amostra de PSS e fechamento manual de apps em segundo plano, com exceções | [lionlev21](https://github.com/lionlev21) | Android TV 12 (modelo não divulgado); TCL 65QM751G (Android 12) | `DUMP`, `PACKAGE_USAGE_STATS` para o ranking de processos; `KILL_BACKGROUND_PROCESSES` para o fechamento manual | <img src="../../../addons/capacity-stats/screenshot.jpg" width="240" alt="Capacity Stats em uma TV"> |
| [Weather](weather/README.md) | O clima de uma cidade: agora, a qualidade do ar pelo índice dos EUA e os próximos três dias, do Open-Meteo (sem chave) | [@Sumyabazar1](https://github.com/Sumyabazar1) | Hisense SmartTV 4K FFM (lushan), Google TV 12 | `INTERNET` | <img src="../../../addons/weather/screenshot.jpg" width="240" alt="Weather em uma TV"> |
| [Photo Prints](photo-prints/README.md) | Suas próprias fotos como proteção de tela: cópias impressas com data, distribuídas sobre um céu que segue a hora do dia, e um cartão que inicia a apresentação | [@shivamsingh262](https://github.com/shivamsingh262) | Sony BRAVIA KD-65X82L (Google TV 12) | Nenhuma | <img src="../../../addons/photo-prints/screenshot.jpg" width="240" alt="Photo Prints em uma TV"> |
| [Photo screensaver](photo-screensaver/README.md) | Suas próprias fotos e clipes MP4 como proteção de tela da TV e como cartão, com zoom lento e transições suaves (20 s cada por padrão); opcionalmente hora, datas das fotos, cópias impressas sobre um céu, clima e as fotos do dia do Bing | [JorickGU](https://github.com/JorickGU) | TCL 43P69K (Google TV 12), TCL 75QM8L (Google TV 14) | `INTERNET`, só com a opção de clima ativada; localização aproximada, só para o clima sem uma cidade digitada. `INTERNET` também com as fotos do dia do Bing ativadas (desativadas por padrão): o feed e as fotos do Bing em bing.com, uma lista de dias anteriores do site de terceiros bing.npanuhin.me, cerca de 340 MB de fotos guardados na TV | <img src="../../../addons/photo-screensaver/screenshot.jpg" width="240" alt="Photo screensaver em uma TV"> |
| [Prayer Times](prayer-times/README.md) | Os horários de oração de hoje para uma cidade, do Aladhan (sem chave), a próxima oração com contagem regressiva, datas gregoriana e do Hijri | [@majnioui](https://github.com/majnioui) | Xiaomi TV (MiTV-MOOR2), Google TV 11 | `INTERNET`, início no boot, wake lock, alarme exato, sobreposição (só com os lembretes ativados) | <img src="../../../addons/prayer-times/screenshot.jpg" width="240" alt="Prayer Times em uma TV"> |
| [TV Hub](tv-hub/README.md) | Um só guia de TV ao vivo para listas M3U/XMLTV, Dispatcharr e sintonizadores HDHomeRun, com um player Media3 e atalhos para os apps de TV ao vivo instalados | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android TV 14) | `INTERNET` | <img src="../../../addons/tv-hub/screenshot.jpg" width="240" alt="TV Hub em uma TV"> |
| [Headphones](headphones/README.md) | Fones de ouvido Bluetooth sem complicação: para onde vai o som, os fones pareados com a bateria, um atalho de pareamento e uma proteção de silêncio que pausa e silencia os alto-falantes quando os fones caem | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | Bluetooth (só dispositivos pareados) | <img src="../../../addons/headphones/screenshot.jpg" width="240" alt="Headphones em uma TV"> |
| [TV Static](tv-static/README.md) | Um momento de TV fora do ar sempre que a tela liga: a imagem se abre a partir de uma linha brilhante, com chuvisco e chiado, barras coloridas ou uma antiga tela de "sem sinal" por 3 a 10 s, e depois se dissolve no que estava na tela; o cartão define o estilo, o som e a duração | [@luyzfernando08](https://github.com/luyzfernando08) | Xiaomi Mi Box S (Android TV 9), Philco da Skyworth (Android TV 14) | serviço em primeiro plano (monitora quando a tela liga), início no boot, exibição sobre outros apps | <img src="../../../addons/tv-static/screenshot.jpg" width="240" alt="TV Static em uma TV"> |
| [Open on wake](wake-app/README.md) | Abre o app que você escolher sempre que a tela liga, opcionalmente em um link (um vídeo, um canal); o cartão mostra o app como imagem e define a espera | [@luyzfernando08](https://github.com/luyzfernando08) | Xiaomi Mi Box S (Android TV 9), Philco da Skyworth (Android TV 14) | serviço em primeiro plano (monitora quando a tela liga), início no boot, exibição sobre outros apps | <img src="../../../addons/wake-app/screenshot.jpg" width="240" alt="Open on wake em uma TV"> |
| [Brightness](brightness/README.md) | Escurece a imagem abaixo do mínimo da própria TV em qualquer app (e nos ajustes de imagem em TVs Realtek), com um modo noturno de tom quente programável e a volta à tela normal com um toque | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | sobreposição, serviço em primeiro plano, início no boot | <img src="../../../addons/brightness/screenshot.jpg" width="240" alt="Brightness em uma TV"> |
| [Sleep Timer](sleep-timer/README.md) | Um timer para dormir: de 15 a 120 minutos, uma contagem regressiva de um minuto por cima do que estiver em reprodução, com "Mais 15 minutos", e depois a espera; por HDMI-CEC, a TV desliga junto com a box | [@luyzfernando08](https://github.com/luyzfernando08) | Xiaomi Mi Box S (Android TV 9) | acessibilidade (só a ação de bloquear a tela), exibição sobre outros apps, alarmes exatos, wake lock, início no boot | <img src="../../../addons/sleep-timer/screenshot.jpg" width="240" alt="Sleep Timer em uma TV"> |
| [Scoreboard](scoreboard/README.md) | Um ranking de uso dos apps de streaming que acompanha aberturas e tempo assistido, com abertura do app pelo direcional | [@EricWoodford](https://github.com/EricWoodford) | TiVo Stream 4K (Android TV 12) | `PACKAGE_USAGE_STATS` (concedida via ADB) | <img src="../../../addons/scoreboard/screenshot.jpg" width="240" alt="Scoreboard em uma TV"> |
| [Quiet Hours](quiet-hours/README.md) | Um limite de volume para a noite (ou o dia todo): o volume volta ao limite sempre que passa dele, uma TV no mudo não é alterada e os fones de ouvido podem ficar sem limite | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | serviço em primeiro plano, início no boot | <img src="../../../addons/quiet-hours/screenshot.jpg" width="240" alt="Quiet Hours em uma TV"> |
| [Remote Access](remote-access/README.md) | Se a TV está aberta ao controle remoto pela rede: a depuração de rede (ADB) e sua porta, o endereço da TV, o Tailscale e um botão que desativa a depuração de rede | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | estado da rede; `WRITE_SECURE_SETTINGS` concedida via ADB, só para o botão de desativar | <img src="../../../addons/remote-access/screenshot.jpg" width="240" alt="Remote Access em uma TV"> |
| [Bluetooth Connect](bluetooth-connect/README.md) | Caixas de som e fones Bluetooth pareados com um botão de conectar/desconectar, que falta nas configurações da própria TV | [@thenewnano](https://github.com/thenewnano) | Philips UHD Android TV (Android 14) | Dispositivos por perto (`BLUETOOTH_CONNECT`), concedida via ADB | <img src="../../../addons/bluetooth-connect/screenshot.jpg" width="240" alt="Bluetooth Connect em uma TV"> |
| [AirPlay Status](airplay-status/README.md) | Como iPhones e Macs veem esta TV: o nome dela no AirPlay, se oferece espelhamento de tela ou só áudio (e por quê), e os outros receptores AirPlay da rede | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | rede (só escuta mDNS), estado da rede | <img src="../../../addons/airplay-status/screenshot.jpg" width="240" alt="AirPlay Status em uma TV"> |
| [Sources](sources/README.md) | As entradas da TV pelos nomes que os próprios aparelhos informam por HDMI-CEC ("PlayStation 5", e não "HDMI 2"), com o estado de cada um, e a TV ao vivo; OK troca de entrada | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | Nenhuma | <img src="../../../addons/sources/screenshot.jpg" width="240" alt="Sources em uma TV"> |
| [Smart Home](smart-home/README.md) | O Home Assistant na TV: clima e preços de combustível de relance, cenas, luzes e interruptores (OK alterna, esquerda e direita regulam o brilho), climatização, temperatura e umidade, portas e janelas, e fechaduras mostradas, mas nunca abertas | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14); Sony BRAVIA (Android 9) | `INTERNET` (só o seu Home Assistant) | <img src="../../../addons/smart-home/screenshot.jpg" width="240" alt="Smart Home em uma TV"> |
| [Ad Blocking](ad-blocking/README.md) | Seu Pi-hole (6 ou 5) ou AdGuard Home na TV: as consultas de hoje e a parcela bloqueada, e um único OK para pausar o bloqueio por cinco minutos | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | `INTERNET` (só o seu bloqueador) | <img src="../../../addons/ad-blocking/screenshot.jpg" width="240" alt="Ad Blocking em uma TV"> |
| [Startup & Branding](startup-branding/README.md) | Uma tela de boas-vindas só sua: sua imagem, uma cor de fundo e uma linha de texto, em tela cheia por alguns segundos ou até você apertar Voltar ou OK, com prévia ao vivo, ajuste de escala Ajustar/Preencher/Esticar/Original e uma verificação de compatibilidade do que a TV permite sem root | [@maxhayim](https://github.com/maxhayim) | MOKA M1G (Android TV 11) | Nenhuma | <img src="../../../addons/startup-branding/screenshot.jpg" width="240" alt="Startup & Branding em uma TV"> |
| [World Clock](world-clock/README.md) | De um a seis relógios offline com datas, diferenças em relação ao UTC e diferenças de dia; busca de cidades e controle pelo direcional | [@SaviorOneZero](https://github.com/SaviorOneZero) | Samsung C71KW-200 / AT&T Osprey (Android TV 11) | Nenhuma | <img src="../../../addons/world-clock/screenshot.jpg" width="240" alt="World Clock em uma TV"> |
| [Flock](flock/README.md) | Uma simulação interativa de revoada com separação, alinhamento e coesão, controlada pelo controle da TV | Colaboradores do CleanYourTV | TCL 32S5K (Android TV 14) | Nenhuma | <img src="../../../addons/flock/screenshot.jpg" width="240" alt="Flock em uma Android TV da TCL"> |
| [News screensaver](news-screensaver/README.md) | Manchetes dos seus próprios feeds RSS e Atom como proteção de tela da TV e como cartão, uma de cada vez, com a fonte, há quanto tempo saiu, um código QR para a matéria e navegação com Esquerda/Direita; os feeds (com nomes), os segundos por manchete e o tempo de inatividade são definidos com o `setup.sh` ou na TV | [@modist](https://github.com/modist) | Philips 2021/22 UHD Android TV (Android 11) | `INTERNET` | <img src="../../../addons/news-screensaver/screenshot.jpg" width="240" alt="News screensaver em uma TV"> |
| [Digital Rain](digital-rain/README.md) | Uma proteção de tela no estilo Matrix: katakana espelhado e dígitos caindo em rastros verdes com pontas brilhantes, desenhada na TV, sem rede; o cartão a inicia na hora | [@dennis-oleary](https://github.com/dennis-oleary) | NVIDIA SHIELD Android TV Pro 2019 (Android TV 11) | Nenhuma | <img src="../../../addons/digital-rain/screenshot.jpg" width="240" alt="Digital Rain em uma TV"> |
| [Winter Cabin](winter-cabin/README.md) | Uma proteção de tela de uma cabana tranquila com neve caindo, luz de lareira e luzinhas de árvore piscando, desenhada na TV; o cartão abre uma prévia em tela cheia | [@TylerBuza](https://github.com/TylerBuza) | Hisense SmartTV 4K FFM (Android TV 11) | Nenhuma | <img src="../../../addons/winter-cabin/screenshot.jpg" width="240" alt="Proteção de tela Winter Cabin em uma TV"> |
| [Night Train](night-train/README.md) | A vista de um vagão-leito que dá a volta na Áustria: o trem leva uma hora de uma parada à outra e para em um de 26 lugares na hora cheia, com os pontos turísticos na janela e a hora no relógio da plataforma; a luz e a neve seguem o relógio e a estação do ano, e o túnel de Koralm tem morcegos; desenhada na TV, sem rede | [@magicdude4eva](https://github.com/magicdude4eva) | TCL 65Q7D Pro (Google TV 14) | Nenhuma | <img src="../../../addons/night-train/screenshot.jpg" width="240" alt="Night Train em uma TV"> |
| [Bluetooth Toggle](bluetooth-toggle/README.md) | Para o Android 12 e mais antigos (o 13 e mais novos não deixam os apps ligar ou desligar o Bluetooth). Um interruptor de Bluetooth de um toque: o bloco desativa ou ativa o Bluetooth, um pequeno painel mostra o estado, e Parear acessório fica a um toque de distância | [@justin-newman](https://github.com/justin-newman) | Hisense 75U75N (hengshan), Google TV 12 | Bluetooth (`BLUETOOTH_CONNECT`) | <img src="../../../addons/bluetooth-toggle/screenshot.jpg" width="240" alt="Bluetooth Toggle em uma TV"> |
| [TV Inspector](tv-inspector/README.md) | O que o controle envia (nome da tecla, código da tecla, scan code, dispositivo) e o que a TV consegue reproduzir: modos de exibição, HDR, decodificadores de vídeo, saídas e formatos de áudio, dispositivos de entrada; cada linha também vai para o logcat, para um `tv.json` ou um relato de bug | [@shaharukhs](https://github.com/shaharukhs) | TV Sansui (Skyworth eleonas, MediaTek MT9676), Android TV 14 | Nenhuma | <img src="../../../addons/tv-inspector/screenshot.jpg" width="240" alt="TV Inspector em uma TV"> |
| [Game Day](game-day/README.md) | O próximo jogo de cada time na tela inicial, com contagem regressiva ("Disco em jogo em 2h 18min", e depois "Ao vivo agora"), a partir dos links de calendário que você adicionar: qualquer time, qualquer esporte, sem placares; uma vez para cada time, em rodízio, junto com o fim de semana de F1 do tema | [@justin-newman](https://github.com/justin-newman) | Hisense 75U75N (hengshan), Google TV 12 | `INTERNET` (só os seus links de calendário) | <img src="../../../addons/game-day/screenshot.jpg" width="240" alt="Game Day em uma TV"> |
| [Haunted](haunted/README.md) | Uma proteção de tela de Halloween (e um cartão que a inicia): as fotos noturnas do tema em transição suave, morcegos passando, um fantasma subindo, o brilho trêmulo de uma abóbora de Halloween e um pequeno relógio, desenhada na TV, sem rede | Colaboradores do CleanYourTV | Xiaomi Mi TV 4A (MiTV-MOOQ1), Android 10 | Nenhuma | <img src="../../../addons/haunted/screenshot.jpg" width="240" alt="Haunted em uma TV"> |
| [Orrery](orrery/README.md) | Um planetário mecânico de latão com os planetas onde estão hoje e, depois, o céu acima de você nesta noite, com as constelações, a Lua e os planetas visíveis, alternando a cada dois minutos; o lugar vem do fuso horário da TV, não da localização dela; desenhado na TV, sem rede | [@magicdude4eva](https://github.com/magicdude4eva) | TCL 65Q7D Pro (Google TV 14) | Nenhuma | <img src="../../../addons/orrery/screenshot.jpg" width="240" alt="Orrery em uma TV"> |
| [Lịch Vạn Niên](lich-van-nien/README.md) | Almanaque lunar vietnamita, offline: o bloco diz se hoje é hoàng đạo (auspicioso) ou hắc đạo e lista as horas boas do dia; OK abre a data lunar, o can chi, a estrela e o trực do dia, um anel de 12 horas com os animais do zodíaco e para o que o dia é favorável ou o que deve evitar; Esquerda/Direita passam os dias | [@mevvmevvcodinggarg](https://github.com/mevvmevvcodinggarg) | Expressluck AiPro4K (sepolia), Android TV 14 | início no boot (reativa o bloco de hoje) | <img src="../../../addons/lich-van-nien/screenshot.jpg" width="240" alt="Lịch Vạn Niên em uma TV"> |
| [Neon Dream](neon-dream/README.md) | Uma proteção de tela neon e um cartão: uma cidade na chuva ou uma grade synthwave com um relógio flutuando por cima; cena, cores (magenta, âmbar, verde) e relógio são definidos na tela do próprio app, com uma Prévia e um atalho para o menu de proteção de tela | [@SmartGenius2](https://github.com/SmartGenius2) | Challenger R3 (Android TV 11) | Nenhuma | <img src="../../../addons/neon-dream/screenshot.jpg" width="240" alt="Neon Dream em uma TV"> |
| [Koi Pond](koi-pond/README.md) | Um lago de carpas em pixel art visto de cima, como proteção de tela e cartão: carpas e filhotes sobre um fundo ondulante com uma rede de luz, vitórias-régias e lótus, a hora do dia conforme o relógio, com vaga-lumes depois de escurecer, chuva de vez em quando e, no cartão, OK inicia um guia de respiração (inspirar 4 s, expirar 6 s) enquanto as setas jogam uma pedrinha; desenhado na TV, sem rede | [@nottoobright](https://github.com/nottoobright) | TCL Smart TV Pro G08 (Google TV 14) | Nenhuma | <img src="../../../addons/koi-pond/screenshot.jpg" width="240" alt="Koi Pond em uma TV"> |
| [Cuckoo Clock](cuckoo-clock/README.md) | Um relógio cuco em forma de chalé, como proteção de tela e cartão: o cuco sai na hora cheia e uma vez na meia hora, os dançarinos, a roda-d'água e o lenhador se mexem, e há neve no telhado no inverno; o canto fica desativado até você ativá-lo com OK no cartão, e em silêncio das 22:00 às 8:00; desenhado na TV, sem rede | [@magicdude4eva](https://github.com/magicdude4eva) | TCL 65Q7D Pro (Google TV 14) | Nenhuma | <img src="../../../addons/cuckoo-clock/screenshot.jpg" width="240" alt="Cuckoo Clock em uma TV"> |
| [Files card](files-card/README.md) | Um cartão para o seu gerenciador de arquivos: OK abre o Amaze File Manager, ou outro que esteja instalado (X-plore, Solid Explorer, FX, CX, Files by Google); ele só inicia o app | [@maxhayim](https://github.com/maxhayim) | MOKA R8G (Android 14) | Nenhuma | <img src="../../../addons/files-card/screenshot.jpg" width="240" alt="Files card em uma TV"> |
| [Panchang](hindu-calendar/README.md) | O panchang hindu de hoje, lido no nascer do sol: tithi, nakshatra, yoga e karana com a hora em que cada um termina, nascer e pôr do sol, o Rahu Kala, o Yamaganda, o Gulika e o Abhijit do dia, o mês e o número do dia em um de cinco calendários regionais (norte da Índia, guzerate, marata, tâmil, bengali) para a cidade que você escolher, e uma grade do mês com o tithi e o nakshatra de cada dia, calculados offline | [@Your-Voldemort](https://github.com/Your-Voldemort) | Noble Skiodo NS 2K SmartTV (Skyworth sunnyvale), Android TV 14 | Nenhuma | <img src="../../../addons/hindu-calendar/screenshot.jpg" width="240" alt="Panchang em uma TV"> |
| [Hindi Panchang](hindi-panchang/README.md) | Panchang lunar hindu e calendário Vikram Samvat offline, com 12 ilustrações mensais, luas em 3D, tithi, festivais, Suvichar, cidades incluídas e coordenadas manuais | [@anujmishra11](https://github.com/anujmishra11) | Hisense 65U8G (Android TV 10) | Nenhuma | <img src="../../../addons/hindi-panchang/screenshot.jpg" width="240" alt="Hindi Panchang em uma TV"> |
| [Floating Clock](floating-clock/README.md) | Um relógio flutuante minimalista `HH:mm.ss`, como proteção de tela e cartão: os cinco primeiros dígitos flutuam de leve no lugar e só sobem devagar quando há troca de dígito, enquanto o último dígito dos segundos flui sempre para cima em um fio que ondula e se apaga sobre um brilho ambiente sutil, desenhado ao vivo na TV, sem rede | [@shirui-liu](https://github.com/shirui-liu) | TCL Google TV (TCL C02_2K_GLB, Android 9) | Nenhuma | <img src="../../../addons/floating-clock/screenshot.jpg" width="240" alt="Floating Clock em uma TV"> |
| [Releases](releases/README.md) | Seu Sonarr e seu Radarr em uma só tela: o que foi adicionado por último, o que é lançado hoje e o que chega nos próximos 7 dias, com um link para a fila de downloads: cada download com o progresso e o tempo restante, e cada importação bloqueada com o motivo | [@Pauwelz](https://github.com/Pauwelz) | Sony XR-55X90J (BRAVIA_VH2_EU), Google TV 12 | `INTERNET` (só o seu Sonarr e o seu Radarr; as chaves de API ficam no armazenamento do próprio app) | <img src="../../../addons/releases/screenshot.jpg" width="240" alt="Releases em uma TV"> |
| [Overhead](overhead/README.md) | Uma proteção de tela e um cartão com as aeronaves acima de um lugar que você escolher, ao vivo do adsb.fi, sobre um mapa vetorial desenhado para a tela, em seis estilos (radar noturno, minimalista claro, minimalista escuro, CRT retrô, carta aeronáutica, aurora): códigos de chamada, altitudes, rastros que se apagam e um cartão sobre um avião, com a rota quando ela é plausível; lugar, raio, estilo e unidades são definidos com o `setup.sh` ou na TV | Colaboradores do CleanYourTV | TCL Smart TV Pro (G08), Google TV 14 | `INTERNET` | <img src="../../../addons/overhead/screenshot.jpg" width="240" alt="Overhead em uma TV"> |
| [Jain Panchang](jain-panchang/README.md) | Panchang jainista Digambar offline, em hindi: uma grade do mês com o udaya tithi e a forma da Lua de cada dia, Ashtami, Chaturdashi, festivais e os kalyanaks de todos os 24 Tirthankaras em açafrão, e, do dia escolhido, o fim do tithi, o nakshatra, o nascer do sol e os próximos dias de parv, para a cidade que você escolher | [@saranshj4](https://github.com/saranshj4) | Hisense HiSmartTV A4 (firmware Vu), Android TV 9 | Nenhuma | <img src="../../../addons/jain-panchang/screenshot.jpg" width="240" alt="Jain Panchang em uma TV"> |
| [Preview rows](preview-rows/README.md) | As fileiras dos canais de pré-visualização dos apps (`TvContract.PreviewPrograms`) como cartões estáticos; OK abre o item, e vídeos nunca são reproduzidos automaticamente | [@jain05vaibhav](https://github.com/jain05vaibhav) | Xiaomi Mi TV 4A (MiTV-MOOQ1), Android TV 10; Xiaomi Mi Box 4 (MIBOX4), Android TV 9 | `READ_TV_LISTINGS` (durante o uso ou com `pm grant`) | <img src="../../../addons/preview-rows/screenshot.jpg" width="240" alt="Preview rows em uma TV"> |
| [Fireplace](fireplace/README.md) | Fogo a lenha em uma lareira de tijolos que ocupa a tela toda em pixel art, como proteção de tela e cartão: uma fornalha 3D em ray casting com sete toras, três camadas de chamas iluminadas pelo fogo, brasas acesas e faíscas flutuando, com um brilho quente nas bordas da tela para o Ambilight; desenhada na TV, sem rede | [@mparuszewski](https://github.com/mparuszewski) | Philips 50PUS8804 (Android TV 12) | Nenhuma | <img src="../../../addons/fireplace/screenshot.jpg" width="240" alt="Fireplace em uma TV"> |
| [Continue watching](continue-watching/README.md) | Os títulos em andamento do Watch Next do Android TV, em lista: o banner ou ícone do app, o título e o app, e OK retoma o item no app dele; as entradas concluídas e antigas ficam de fora | [@kanishk-sachdeva](https://github.com/kanishk-sachdeva) | TCL 55QM51L (Google TV 14) | `READ_TV_LISTINGS` | <img src="../../../addons/continue-watching/screenshot.jpg" width="240" alt="Continue watching em uma TV"> |
| [Sound Check](sound-check/README.md) | O som está atrasado, e a esquerda e a direita estão do lado certo? Gotas de luz caem em água parada à noite e soam como sinos; você move o sino com as setas até ele soar no momento em que a gota toca a água, ou diz de que lado ouviu, e recebe a resposta em palavras simples; desenhado e reproduzido na TV, sem rede e sem microfone | [@Betelheize](https://github.com/Betelheize) | Sony XR-65X90K, Google TV 12 | Nenhuma | <img src="../../../addons/sound-check/screenshot.jpg" width="240" alt="Sound Check em uma TV"> |

Um widget, um bloco de informações, um cartão de armazenamento ou de casa inteligente: se puder existir como um
pequeno app próprio, pode morar aqui. Veja as regras abaixo.

## Como funciona um complemento

Um complemento é um app comum de Android TV com seu próprio projeto Gradle em `addons/<name>/`. Ele declara um
cartão com o contrato de cartão de módulo já existente: o passo a passo está em [`docs/modules.md`](../modules.md)
e a especificação em [`docs/specs/card.md`](../specs/card.md). O launcher encontra o cartão, pergunta uma vez
ao dono da TV e o mostra como um bloco com o nome, a legenda e a cor de brilho do complemento. Nada mais
liga os dois.

Para compilar um (JDK 17, Android SDK 34, como para o launcher), a partir da raiz do repositório:

**macOS / Linux:**

```bash
cd addons/<name> && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/<name>/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

**Windows (Prompt de Comando):**

```bat
set TV_HOST=<tv ip>
cd addons\<name>
gradlew.bat assembleRelease
cd ..\..
tools\venv\Scripts\python.exe -I tools\tv.py --push addons\<name>\app\build\outputs\apk\release\app-release.apk /data/local/tmp/addon.apk
tools\venv\Scripts\python.exe -I tools\tv.py "pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk"
```

<details>
<summary><b>Quando algo dá errado com <code>gradlew.bat assembleRelease</code></b></summary>

Se a compilação falhar com:

```text
FAILURE: Build failed with an exception.

What went wrong:
Could not determine the dependencies of task ':app:lintVitalReportRelease'.
> SDK location not found. Define a valid SDK location with an ANDROID_HOME environment variable or by setting the sdk.dir path in your project's local properties file at 'C:\...\addons\<name>\local.properties'.
```

**Solução:**

Crie um arquivo `local.properties` dentro de `addons/<name>/` apontando para o caminho de instalação do seu Android SDK:

```properties
sdk.dir=C:/Users/<user name>/AppData/Local/Android/Sdk
```

*(Substitua `<user name>` pelo seu nome de usuário do Windows. Use barras normais: a barra invertida é um caractere de escape neste arquivo.)*

</details>

Ou deixe o `tools/manage.py` fazer isso do jeito do criador: ele lista todos os complementos com a captura de
tela de cada um, mostra quais estão na TV e instala ou atualiza um deles rodando o `install.sh` ou o
`build-and-install.sh` do próprio complemento (ou os três passos acima, quando não há nenhum):
```bash
tools/venv/bin/python -I tools/manage.py list addons
TV_HOST=<tv ip> tools/venv/bin/python -I tools/manage.py status
TV_HOST=<tv ip> tools/venv/bin/python -I tools/manage.py install weather
```

Para remover um, use o `--uninstall` do próprio complemento, quando houver. O `manage.py remove <add-on>` envia
`pm uninstall <package>` e nada mais, então o app sai, mas o que ele tiver configurado na TV continua apontando
para ele: oito complementos restauram algo antes - a proteção de tela que a TV tinha antes da instalação (`fireplace`, `haunted`,
`koi-pond`, `news-screensaver`, `overhead`, `photo-screensaver`, `tatami`) ou o serviço que ele adicionou à
lista de acessibilidade (`sleep-timer`).
```bash
TV_HOST=<tv ip> addons/tatami/install.sh --uninstall
TV_HOST=<tv ip> tools/venv/bin/python -I tools/manage.py remove weather
```
O `tv-static`, o `wake-app`, o `startup-branding` e o `sound-check` também aceitam `--uninstall`; o deles é esse mesmo `pm uninstall`.

## Regras

- **Um app próprio.** Uma pasta por complemento, `addons/<name>/`, com seu próprio projeto Gradle
  (`settings.gradle` ou `settings.gradle.kts`, `app/`), seu próprio nome de pacote e seu próprio README.
- **Somente pela especificação de cartão de módulo.** Um complemento nunca edita nada em `launcher/`, e
  `launcher/` nunca faz referência a `addons/`. Se a sua ideia precisa de uma mudança dentro do launcher, ela não é
  um complemento. Nesse caso, abra uma issue primeiro.
- **Nenhum APK pré-compilado** no repositório. As pessoas compilam a partir do código-fonte, como com o launcher.
- **Permissões às claras.** O README do complemento lista cada permissão que ele pede e o motivo, além de
  qualquer acesso à rede ou serviço em segundo plano, e a coluna Permissões da tabela acima traz a
  mesma lista em uma linha: quem passa os olhos por ela vê o que cada complemento pode fazer sem abrir o README dele,
  então um complemento cujo manifesto pede algo que a coluna omite é um bug nesta página.
  Valem as regras de [`docs/modules.md`](../modules.md):
  nenhuma telemetria sem consentimento prévio (opt-in), nenhum anúncio, arte própria.
- **O que o repositório não aceita.** Um complemento baseado em serviço de acessibilidade, acesso às notificações, READ_LOGS, sobreposição, receptor
  de boot, WRITE_SECURE_SETTINGS, injeção de entrada ou servidor na rede local fica de fora (a regra está em
  [`MAINTAINER.md`](../github/maintainer/MAINTAINER.md)), e um projeto que precise de um deles fica em seu próprio repositório, com uma linha em
  [`SHOWCASE.md`](../SHOWCASE.md). O acesso à rede é solicitado em uma issue ou no pull
  request antes de a pasta ser escrita, e um complemento cujo propósito é reativar a depuração sem fio
  fica retido em vez de ser aceito.
- **Testado em uma TV de verdade.** Diga qual no README e na tabela acima.
- **Uma captura de tela.** `addons/<name>/screenshot.jpg`: o complemento em uma TV de verdade, seu cartão na grade ou
  sua própria tela, em JPEG, 16:9 (1280×720 é mais que suficiente) e com menos de 300 KB, mostrada na coluna
  Captura de tela da tabela. É a primeira coisa que as pessoas veem aqui e em [cleanyour.tv/addons](https://cleanyour.tv/addons).
  Faça a captura com `tools/tv.py --screenshot shot.png` (ou `adb exec-out screencap -p > shot.png`) e depois
  `sips -s format jpeg -s formatOptions 85 -z 720 1280 shot.png --out screenshot.jpg` em um Mac.
  Desfoque tudo o que for pessoal: nomes de Wi-Fi, pessoas, endereços. Os complementos marcados como "wanted" (procura-se) na tabela
  são anteriores a esta regra; uma captura de tela para um deles é bem-vinda.
- **Quem criou mantém.** Issues sobre um complemento são atribuídas ao autor dele. Um complemento que
  quebra nas versões atuais do Android TV, ou que fica sem manutenção, pode ser removido. O histórico continua no
  git, e você pode mantê-lo vivo em um fork listado em [`SHOWCASE.md`](../SHOWCASE.md).

## Como adicionar um

Abra um pull request que adicione `addons/<name>/` e uma linha à tabela acima. A CI principal não é
bloqueada pelos complementos: um workflow separado compila o que mudou em `addons/`, e
`tests/test_addons.py` confere as regras da pasta (projeto Gradle próprio, um README com uma seção
Permissions, uma captura de tela, nenhum APK, uma linha nesta tabela mostrando a captura) e que o launcher nunca inclui nem referencia esta pasta.
`tests/test_addon_permissions_index.py` confere a coluna Permissões de cada linha e a seção
Permissions do próprio complemento com as linhas `uses-permission` do `AndroidManifest.xml` dele, para que uma permissão nova
não chegue a uma TV sem que as duas páginas digam isso.
