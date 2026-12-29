> Tradução para o português do Brasil de [docs/watch-next.md](../watch-next.md). Em caso de divergência, prevalece a página em inglês.

# Como ler o Continue watching

Um launcher pode mostrar as fileiras que outros apps publicam no Continue watching (Continuar assistindo, ou
Watch Next) do sistema e nos canais de pré-visualização. Elas ficam no provider de TV, por trás de
`TvContract.WatchNextPrograms` e `TvContract.PreviewPrograms`.

- **Permissão:** `android.permission.READ_TV_LISTINGS`, uma permissão de tempo de execução. Peça-a com
  o diálogo normal ou conceda-a por um shell: `pm grant <package> android.permission.READ_TV_LISTINGS`.
- **Não é necessária:** `com.android.providers.tv.permission.ACCESS_ALL_EPG_DATA` é
  `signature|privileged`, então um app instalado por sideload não pode tê-la. Só com `READ_TV_LISTINGS`, uma
  consulta retorna as linhas do próprio app que consulta mais todas as linhas marcadas como `searchable`.
- **Consulte sem selection:** quem chama sem `ACCESS_ALL_EPG_DATA` recebe uma `SecurityException`
  quando passa uma. Leia a tabela inteira e filtre no código.
- **Nomeie as colunas:** passe a projection que você lê em vez de `null`. Em uma Philips TPM191E (Android TV 12), a
  projection padrão do provider inclui `split_id`, uma coluna que a tabela `watch_next_programs` dele não tem, então
  uma consulta com projection `null` falha com `SQLiteException: no such column: split_id`.
- **Alguns apps não publicam nada.** As linhas só existem se o app as escreve e as marca como
  searchable, e alguns apps não fazem nem uma coisa nem outra; por isso, consulte na TV de destino antes de contar
  com um app. Consulte a partir de um app que tenha `READ_TV_LISTINGS`, não pelo shell: o shell não a tem, então
  `content query --uri content://android.media.tv/watch_next_program` (ou `channel`,
  `preview_program`) mostra `No result found.` e não consegue dizer se algum app publica linhas.
- **Visto em um Chromecast with Google TV 4K** (Google TV 14, `UTTC.250917.004`): um build de teste
  com `READ_TV_LISTINGS`, consultando sem selection, viu 6 canais e 51 programas de
  prévia, todos do YouTube e do Spotify, e nenhuma linha de Watch Next. As URIs dos pôsteres eram `https://` (fora
  um pôster do Spotify, `android.resource://`), então um leitor precisa de acesso à rede para mostrar a maioria
  deles; `intent_uri` trazia URIs `intent:`. O Plex (`com.plexapp.android` 2026.20.0, que pede
  `WRITE_EPG_DATA`) não tinha linhas de canal, de prévia nem de Watch Next visíveis. Sem
  `ACCESS_ALL_EPG_DATA`, um leitor vê só as próprias linhas mais as linhas marcadas como `searchable`, então linhas
  do Plex que não sejam searchable também ficariam invisíveis: a sonda não distingue "não publica nada" de
  "publica só linhas não searchable".
- **Visto em uma TCL 75Q7C** (G08, Google TV 12, `STT2.221228.001 AS36`), o mesmo tipo de sonda: 43 linhas de Watch
  Next, do Prime Video (14), HBO Max (`com.wbd.stream`, 10), Jellyfin (7), Wholphin (6), Moonfin (4) e
  SkyShowtime (2), mais 339 programas de prévia (os 60 que a sonda imprimiu eram todos do SkyShowtime). A Netflix,
  instalada, não tinha linhas visíveis. Dos pôsteres de Watch Next, 32 eram `https://` (Prime Video, HBO Max,
  SkyShowtime) e 11 eram `content://`, dos provedores de imagem dos próprios clientes Jellyfin, que um leitor abre
  sem acesso à rede. Os valores 0, 1 e 2 de `watch_next_type` (continuar, próximo, novo) apareceram todos; as linhas
  de próximo episódio do Jellyfin não tinham `last_playback_position_millis`. O `intent_uri` do Prime Video abriu o
  app no seletor de perfil em uma partida a frio.
- **Visto em uma TCL C6K** (Google TV 14, `UTT2.250416.001 AU02`): o mesmo tipo de build de teste viu 25 linhas de
  Watch Next: Crunchyroll 19, Prime Video 3, Netflix 2 e Jellyfin for Android TV 1. Os quatro preenchem `title`,
  `season_display_number`, `episode_display_number`, `poster_art_uri`, `intent_uri`, `watch_next_type`,
  `last_engagement_time_utc_millis`, `last_playback_position_millis` e `duration_millis`; só Crunchyroll e
  Jellyfin acrescentam `episode_title`. Os valores 0 (continuar), 1 (próximo) e 2 (novo, do Prime Video) de
  `watch_next_type` apareceram todos. Os pôsteres eram `https://`, exceto os `content://` do Jellyfin. As linhas
  permanecem: a mais antiga tinha seis meses, e uma linha de "continuar" estava em 99% do episódio, então um leitor
  filtra por hora de engajamento e progresso.
  O YouTube não publicou linhas de Watch Next, só canais de pré-visualização ("Recommended for you", "Trending", "YouTube
  Music"). O Stremio (`com.stremio.one`) também não publicou nenhuma; ele mantém um canal de prévia chamado "Continue
  Watching" cujas linhas trazem `last_playback_position_millis` e `duration_millis`, mas nenhuma coluna de data,
  então não podem ser ordenadas nem envelhecidas por tempo.
- **Visto em uma TCL 55C655** (G10, Google TV 12, `STT2.230203.001 AS16`), o mesmo tipo de sonda com o launcherx ainda
  ativado: 34 linhas de Watch Next, RaiPlay (`it.rainet.androidtv`) 17, DAZN 10, Prime Video 5 e Netflix 2; Disney+
  e Mediaset Infinity, ambos instalados, não tinham nenhuma. As quatro mais novas eram os quatro primeiros cartões da
  própria fileira Continue watching do Google TV, na mesma ordem, então neste aparelho a fileira original vem da
  tabela local. Todos os pôsteres eram `https://` (raiplay.it, nflxso.net da Netflix, a CDN de imagens da Amazon), e
  algumas linhas do RaiPlay não tinham pôster. O RaiPlay muitas vezes põe um slogan em `title` em vez do nome do
  programa ("Ogni giorno un nuovo episodio" para uma série diária), então um cartão só de texto pode ficar
  incompreensível. As linhas do DAZN eram canais, `watch_next_type` 2, com último engajamento
  433 dias antes. Programas de prévia: DAZN 55, Prime Video 30, TCL `channelplus` 30, Netflix 16, YouTube 7.
- **Visto em uma Philips 65PUS7354/12** (TPM191E, Android TV 12, `STT2.230526.001`): um build do launcher com
  `READ_TV_LISTINGS`, consultando sem selection, falhou em `split_id` com uma projection `null` (acima) e funcionou
  quando passou a nomear as 13 colunas que lê. Aí viu uma linha de Watch Next, do RTP Play (`pt.rtp.play`). O Plex
  (`com.plexapp.android`) não tinha nenhuma visível, nem depois de um título ser reproduzido em parte e parado, então
  neste aparelho a fileira Continue watching de um launcher instalado por sideload não consegue mostrar o Plex. Os
  programas de prévia não foram lidos.
- **Visto em uma Skyworth SWTV-24AE-FHD** vendida como Telefunken (`beomil`, Google TV 14, `UKN4.250714.138`), com o
  launcher original (`launcherx`) e o setupwraith desativados, um build de teste com `READ_TV_LISTINGS`, consultando
  sem selection, viu 17 canais e linhas de Watch Next de 3 apps. A Netflix também estava visível aqui: 2 linhas de
  Watch Next, ambas com `watch_next_type` 0 (continuar), com pôsteres `https://` e deep links
  `https://www.netflix.com/...` que abriram o título na Netflix. O VLC tinha 1 e o navegador da TCL pré-instalado 30
  (tipo 2, promoções). Programas de prévia: navegador da TCL 30, ARTE 25 (3 canais), Prime Video 21, Spotify 20,
  YouTube 17 (canais "Recommandations personnalisées", "Tendances", "YouTube Music"), VLC 1; o Plex tinha 6 canais e
  nenhum programa, e o canal do France.tv tinha 18 programas em uma noite e nenhum na seguinte. Todos os canais
  tinham `browsable` 0: com o launcher original desligado, nada marca um canal para a tela inicial, então um leitor
  que só aceita canais browsable não mostra nada, e um que pega o primeiro canal de um app pode cair em um vazio (o
  canal ao vivo do ARTE). O dono avaliou que a fileira "personalizada" do YouTube e a única fileira do Spotify
  (episódios de podcast, sem mudar ao longo de um dia) eram genéricas, e não escolhas das suas contas; a TV tem duas
  contas do YouTube e duas do Spotify. Os pôsteres eram `https://`, fora dois `content://` e dois
  `android.resource://`.

Fonte: `createSqlParams()` em `packages/providers/TvProvider/src/com/android/providers/tv/TvProvider.java`
(AOSP) contém a lógica de `READ_TV_LISTINGS` e `searchable`; as duas permissões são definidas no
`AndroidManifest.xml` desse módulo.

## Como abrir uma linha e mostrar o pôster

`intent_uri` e `poster_art_uri` contêm o que o app que publicou escreveu, seja o que for; por isso, um launcher ou
complemento que abre uma linha ou desenha o pôster dela trata os dois como entrada não confiável.

- **Capture `RuntimeException` em volta de `Intent.parseUri` e `startActivity`.** `parseUri` lê `launchFlags=` com
  `Integer.decode`, então um valor malformado é uma `NumberFormatException`, não uma `URISyntaxException`. A abertura
  lança exceção quando a activity não existe mais ou não é exportada, e `FileUriExposedException` para um link
  `file:` vindo de um app com target Android 7.0 ou posterior. Recorra à intent de abertura do próprio app.
- **Aponte a intent para o app da linha.** Primeiro `setSelector(null)`: uma parte `SEL` na URI define um selector, o
  Android resolve esse selector em vez da intent, e `setPackage` lança exceção enquanto houver um definido. Depois
  `setPackage(package_name)`. Um componente nomeado prevalece sobre o pacote, então só inicie um quando
  `getComponent()` estiver no pacote da linha.
- **Deixe `URI_ALLOW_UNSAFE` de fora,** para que `parseUri` descarte as flags `FLAG_GRANT_*_URI_PERMISSION` que uma
  linha pedir.
- **Reduza a amostragem do pôster pela altura e também pela largura** (`inJustDecodeBounds`, depois `inSampleSize` a
  partir da maior proporção): uma imagem não mais larga que o cartão, mas com 60.000 px de altura, é decodificada
  inteira quando só as larguras são comparadas, cerca de 115 MB com 960 px de largura em `RGB_565`.
- **Um pôster que falha é um cartão sem pôster.** Capture também `OutOfMemoryError` e siga para a próxima linha.
  `Bitmap.createScaledBitmap` retorna a própria origem quando o tamanho já coincide, então só recicle a origem
  quando a cópia for um objeto diferente.

Fonte: `parseUriInternal()`, `setSelector()` e `setPackage()` no `Intent.java` do AOSP (`android-14.0.0_r1`), e
o Javadoc de `FileUriExposedException` e `Bitmap.createScaledBitmap`. Nada disso foi executado em uma TV.
