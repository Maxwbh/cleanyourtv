> Tradução para o português do Brasil de [addons/tv-hub/README.md](../../../../addons/tv-hub/README.md). Em caso de divergência, prevalece a página em inglês.

# TV Hub

Um só guia de TV ao vivo para Android TV, Google TV e Fire TV: suas playlists M3U e guias XMLTV,
um servidor [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr), sintonizadores de antena HDHomeRun e
atalhos para os apps de TV ao vivo que você já tem, em uma única interface feita para o controle remoto.

Um complemento do CleanYourTV: um app normal que você pode instalar em qualquer launcher, com um cartão de
módulo para que, no CleanYourTV, ele possa ficar no dock como **TV Hub · Live channels** (canais ao vivo) depois
que você aprovar.

Gratuito, com licença MIT, sem anúncios, sem contas, sem rastreamento, sem serviços em segundo plano. Ele não vem
com nenhum canal: reproduz as fontes que você adiciona. Use somente playlists e serviços que você tem permissão para assistir.

## Capturas de tela

Feitas em uma MOKA R8G (Android TV 14) com as fontes de demonstração de `tools/make_fixtures.py`. O vídeo em si
não aparece nas capturas do player porque a TV o deixa de fora das capturas de tela.

| | |
| :-: | :-: |
| <img src="../../../../addons/tv-hub/docs/screenshots/guide.jpg" width="420" alt="Guia: grade de programação com uma linha do agora"> | <img src="../../../../addons/tv-hub/docs/screenshots/live-tv.jpg" width="420" alt="TV ao vivo: categorias e canais com o programa atual e o próximo"> |
| Guia | TV ao vivo |
| <img src="../../../../addons/tv-hub/docs/screenshots/home.jpg" width="420" alt="Início: assistidos recentemente e favoritos"> | <img src="../../../../addons/tv-hub/docs/screenshots/favorites.jpg" width="420" alt="Favoritos"> |
| Início | Favoritos |
| <img src="../../../../addons/tv-hub/docs/screenshots/sources.jpg" width="420" alt="Fontes com o status de cada uma"> | <img src="../../../../addons/tv-hub/docs/screenshots/welcome.jpg" width="420" alt="Primeira abertura: todas as fontes são opcionais"> |
| Fontes | Primeira abertura |

## O que funciona

| | Status |
| :- | :- |
| Playlists M3U / M3U8 por http e https | Funciona: `tvg-id`, `tvg-name`, `tvg-logo`, `tvg-chno`, `group-title`, `#EXTGRP`, user agent e referrer de `#EXTVLCOPT`, `x-tvg-url` / `url-tvg` no cabeçalho |
| Guias XMLTV (.xml e .xml.gz) | Funciona: lidos em fluxo, nunca carregados inteiros; associados por `tvg-id`, ou pelo nome de exibição nos canais que não têm um |
| Dispatcharr | Funciona por meio dos endereços documentados `/output/m3u[/profile]` e `/output/epg[/profile]` |
| Sintonizadores de rede HDHomeRun | Funciona: descoberta por UDP ou endereço digitado, lista de canais do `lineup.json` do próprio sintonizador. Sem guia (veja abaixo) |
| Apps de TV ao vivo instalados | Atalhos que abrem o app (Pluto TV, Tubi, Plex, Kodi, Channels, HDHomeRun, YouTube TV, Sling, Philo, Haystack, Live Channels, TiviMate ou qualquer app de TV que você escolher) |
| Guia | Grade de programação, agora e a seguir, categorias, favoritos, assistidos recentemente, busca, detalhes do programa |
| Player | Media3: streams HLS e progressivos (MPEG-TS, MP4 e os outros contêineres que o Media3 lê), canal acima/abaixo, canal anterior, digitação de número, faixas de áudio e legenda, recuperação e alternativa em caso de falha |
| Reproduzir um canal quando o app abre | Desativado por padrão. Ativado, o app abre direto no player, no último canal assistido, ou no menor número de canal na primeira vez, como faz um decodificador de TV. Voltar, no player, retorna ao hub |
| Unificação | Canais com o mesmo `tvg-id` em várias fontes aparecem uma vez só; o player alterna entre os streams deles em caso de falha. Pode ser desativada |
| Cartão de módulo do CleanYourTV | Declarado conforme a spec 1 (`res/xml/module_card.xml`) |

### O que não foi feito, de propósito ou ainda

- **Nenhum canal de apps de streaming.** Pluto TV, Tubi, Plex e os demais não publicam lista de canais nem
  guia para outros apps, então o TV Hub apenas os abre. Ele nunca os mostra como canais.
- **Nenhum guia do HDHomeRun.** O guia da SiliconDust vem do serviço de nuvem dela, com um token do dispositivo;
  o TV Hub fica na sua rede. Adicione um guia XMLTV para ter a programação (o Dispatcharr pode criar um).
- **Nenhum sintonizador USB.** Isso exige uma entrada de TV ou um driver do fabricante; não foi tentado.
- **Nenhum login do Xtream Codes.** Não implementado. Muitos serviços também fornecem um endereço M3U; o Dispatcharr
  pode receber uma conta Xtream e servi-la como M3U.
- **Nada de DASH, RTSP, RTMP ou multicast UDP.** Essas entradas são ignoradas e contadas na tela Sources.
- **Nada de DRM.** Canais criptografados falham com uma mensagem que diz isso.
- **Nada de gravação, catch-up ou atualização do guia em segundo plano.** O guia é atualizado quando o app abre
  (se tiver mais de 12 horas, por padrão) ou quando você pressiona Refresh (Atualizar).
- **Só em inglês** por enquanto; as strings estão no código, ainda não nos recursos.
- **Nenhum backup nem importação da configuração** por enquanto.

## Instalar

Compile (abaixo) e instale a partir da raiz do repositório, como em todo complemento:

```bash
cd addons/tv-hub && ./gradlew assembleDebug && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/tv-hub/app/build/outputs/apk/debug/app-debug.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

ou `adb install -r app/build/outputs/apk/debug/app-debug.apk`. Ele abre pela lista de apps da TV como
**TV Hub**; na Fire TV, fica em Apps > Your Apps (Seus apps).

O APK de debug é assinado com uma chave descartável que muda de uma máquina para outra. Para qualquer coisa que você
vá manter, compile uma release com a sua própria chave (abaixo): o launcher vincula a aprovação do cartão à chave de
assinatura, e uma chave diferente faz com que ele pergunte de novo.

## Configurar

Na primeira abertura, o TV Hub oferece cada fonte; todas são opcionais, e **Skip for now** (pular por enquanto) vai
direto para o hub. Mais tarde, vá em **Sources > Add a source** (Fontes > Adicionar uma fonte).

- **M3U playlist**: o endereço da playlist. Se a playlist indicar um guia no cabeçalho, esse guia também é
  lido (dá para desativar por fonte). Você pode informar um endereço XMLTV separado.
- **XMLTV guide**: um guia para canais de qualquer fonte.
- **Dispatcharr**: o endereço em que você abre o Dispatcharr, por exemplo `http://192.168.1.50:9191`, e, se quiser,
  o nome de um perfil de saída. O Dispatcharr só serve seu M3U/EPG às redes que você permite nas configurações dele;
  "refused access (HTTP 403)" significa que a rede da TV ainda não está nessa lista.
- **HDHomeRun**: **Scan the network** (procurar na rede), ou digite o endereço do sintonizador. A TV aberta muitas
  vezes é vídeo MPEG-2, que muitos chips de Android TV não conseguem decodificar (o Chromecast com Google TV entre
  eles); em um HDHomeRun EXTEND, marque **Ask the tuner for H.264** (pedir H.264 ao sintonizador).
- **Streaming apps**: marque os apps instalados que devem aparecer como atalhos em Home.

**Check** (verificar) lê uma fonte uma vez sem salvar, então um endereço errado aparece na hora.

**Settings > Play a channel when the app opens** (reproduzir um canal quando o app abre) transforma o hub em um decodificador de TV: o app abre no player em vez de Home, retomando o último canal assistido, ou o menor número de canal na primeira execução. Os números dos canais vêm de `tvg-chno` na playlist; sem eles os canais continuam lá, na ordem da lista, e só a digitação de número não tem com o que corresponder.

## Controle remoto

| Onde | Tecla | O que faz |
| :- | :- | :- |
| Em todo lugar | Voltar | Volta para o menu da esquerda; no menu, sai do app |
| Listas e guia | OK | Reproduz o canal (um programa futuro abre os detalhes dele) |
| Listas e guia | Manter OK pressionado | Adiciona aos favoritos ou remove deles |
| Guia | Esquerda / Direita | Programa anterior ou próximo; Esquerda no primeiro vai para o menu |
| Guia | Info ou Menu | Detalhes do programa |
| Guia | Canal + / - | Uma página acima ou abaixo |
| Player | Cima / Baixo, Canal + / - | Próximo canal ou canal anterior da lista em que você começou |
| Player | Esquerda ou Last | Canal anterior |
| Player | Dígitos | Sintoniza pelo número do canal |
| Player | OK | Mostra o que está passando; depois de um erro, tenta de novo |
| Player | Menu, Legendas ou manter OK pressionado | Faixas de áudio e legenda |
| Player | Voltar | Volta para o guia; a reprodução para e o player é liberado |

## Cartão de módulo

O `AndroidManifest.xml` coloca o filtro `com.gathin.tvhome.category.DOCK_CARD` e o meta-data
`com.gathin.tvhome.card` na `MainActivity`, a mesma activity exportada do
`LEANBACK_LAUNCHER`, como [a spec](https://github.com/Gathin23/cleanyourtv/blob/main/docs/specs/card.md) exige:

```xml
<card spec="1" label="TV Hub" caption="Live channels" accent="#4FA3E0" />
```

O launcher o encontra na próxima vez que a tela inicial vier para a frente e pergunta uma vez. Nada aparece até
você escolher **Mostrar cartão**, e você pode mudar a resposta mantendo OK pressionado na pílula Configurações dele. O TV Hub
não altera nada em `launcher/`. Em outros launchers o cartão é ignorado e o TV Hub é um app comum.

## Permissões

- `INTERNET` é a única permissão: playlists, guias, logos e streams, e somente para as fontes que você adiciona.
- "Scan the network" envia um broadcast UDP na porta 65001 para a rede local, somente quando você o pressiona.
- `usesCleartextTraffic` está ativado porque servidores domésticos (Dispatcharr, HDHomeRun, um NAS) e muitas playlists usam http simples.
- Visibilidade de pacotes: os apps de TV ao vivo conhecidos estão listados em `<queries>`, e "Show every TV app"
  (mostrar todos os apps de TV) usa uma consulta de intent `LEANBACK_LAUNCHER`. Sem `QUERY_ALL_PACKAGES`.
- As configurações das fontes (endereços, que muitas vezes contêm nome de usuário e senha) são criptografadas com uma
  chave AES guardada no Android Keystore. Em uma TV cujo Keystore esteja com defeito, elas passam para o armazenamento
  privado do app, sem criptografia; o app registra no log uma linha que diz isso.
- Os backups estão desativados, então nada disso sai da TV. Os logs nunca incluem de um endereço mais que o host.
- Sem analytics, sem relatórios de falhas, sem chamadas de rede, exceto para as fontes que você adiciona e os logos que elas indicam.
- Nada roda em segundo plano: sem serviços, sem jobs, sem alarmes. A reprodução para quando você sai do player.

## Testado em

MOKA R8G (Android 14, 1080p, 2 GB de RAM): fontes, guia, reprodução, alternativa em caso de falha, favoritos e atalhos
de apps; os resultados e o que ainda não foi testado estão em [docs/TESTING.md](../../../../addons/tv-hub/docs/TESTING.md). O cartão em si
foi conferido no APK compilado, mas ainda não em uma TV com este launcher.

Hisense HiSmartTV A4 (xiaoyushan, MStar m7322, Android TV 9 / SDK 28, firmware PTMR.190127.037,
1.8 GB de RAM, armeabi-v7a): uma playlist M3U de 106 canais com `tvg-chno`, guia, reprodução,
canal acima/abaixo, digitação de número e **Play a channel when the app opens** a partir de uma partida a frio. O
cartão de módulo foi oferecido pelo launcher e recusado ("Manter oculto"), então foi usado o bloco normal.

## Compilar

JDK 17 e o Android SDK (platform 34), como para o launcher:

```bash
./gradlew testDebugUnitTest lintDebug assembleDebug
# app/build/outputs/apk/debug/app-debug.apk
```

Uma release assinada com a sua própria chave (mantenha o keystore fora do repositório):

```bash
keytool -genkeypair -v -keystore ~/tvhub-release.jks -alias tvhub -keyalg RSA -keysize 4096 -validity 10000
TVHUB_KEYSTORE=~/tvhub-release.jks TVHUB_KEYSTORE_PASSWORD=... TVHUB_KEY_ALIAS=tvhub TVHUB_KEY_PASSWORD=... ./gradlew assembleRelease
apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk | grep SHA-256
```

Publique esse SHA-256 com cada release, como pede o guia de módulos do CleanYourTV.

## Como é feito

Kotlin, no mínimo Android 8.0 (API 26), target 34. Views comuns do Android e o SQLite do framework: sem
Compose, Room, WorkManager nem biblioteca de imagens, para continuar pequeno em TVs de 1 GB (APK de release de cerca de 1.2 MB).

```
model/      Channel, Programme, SourceConfig
parse/      M3uParser, XmltvParser, XmltvTime, ChannelMerger  (pure Kotlin, unit-tested)
source/     Providers (M3U, XMLTV, Dispatcharr), HdHomeRun, Apps
data/       Repository (refresh, state), Db (SQLite), SecureStore (Keystore), Http, Prefs
ui/         MainActivity and its pages, GuideView (canvas grid), SourceEditorActivity, OnboardingActivity
player/     PlayerActivity (Media3)
```

Como testar em uma TV, com fontes de demonstração: [docs/TESTING.md](../../../../addons/tv-hub/docs/TESTING.md).
Licenças de terceiros: [THIRD_PARTY_NOTICES.md](../../../../addons/tv-hub/THIRD_PARTY_NOTICES.md).
Mantido por [@maxhayim](https://github.com/maxhayim); os problemas do TV Hub vão para lá.
