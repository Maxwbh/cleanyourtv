> Tradução para o português do Brasil de [addons/tv-hub/docs/TESTING.md](../../../../../addons/tv-hub/docs/TESTING.md). Em caso de divergência, prevalece a página em inglês.

# Testar o TV Hub

## Automatizado (roda em qualquer computador e na CI)

```bash
./gradlew testDebugUnitTest lintDebug assembleDebug assembleRelease
```

- `M3uParserTest`: atributos, vírgulas entre aspas, `#EXTGRP`, `#EXTVLCOPT`, esquemas ignorados, BOM e CRLF, entrada vazia e entrada que não é playlist.
- `XmltvParserTest`: formatos de hora e fusos, filtragem dos canais desejados, a janela de tempo, associação pelo nome de exibição, horários inválidos, entidades, um guia vazio.
- `ChannelMergerTest`: unificação somente por `tvg-id`, unificação desativada, chaves estáveis para duplicados, ids do guia por nome, ordenação por número de canal.
- `ProvidersTest`: endereços do Dispatcharr, lista de canais do HDHomeRun (DRM ignorado, transcodificação), o CRC do pacote de descoberta, ocultação de dados sensíveis no log.

Para conferir se o cartão entrou no APK: `aapt2 dump xmltree app/build/outputs/apk/debug/app-debug.apk --file res/xml/module_card.xml`
deve mostrar `label="TV Hub"`, `caption="Live channels"`, `spec=1` e `accent=#ff4fa3e0`.
Nada disso prova coisa alguma em uma TV; o resto desta página, sim.

## Fontes de demonstração

```bash
python3 tools/make_fixtures.py 192.168.1.50        # o endereço deste computador na LAN
python3 -m http.server --directory fixtures/out 8000
```

| Endereço | O que exercita |
| :- | :- |
| `http://IP:8000/demo.m3u` | Seis entradas: um stream HLS que funciona (Big Buck Bunny, CC BY), um stream 404, um stream que recorre à alternativa, um canal sem guia, um host inacessível e uma entrada `udp://` que é ignorada. O cabeçalho dela indica `demo.xml` |
| `http://IP:8000/backup.m3u` | Tem o mesmo `tvg-id` do canal 3: com a unificação ativada, o 3 falha na demo e é reproduzido daqui |
| `http://IP:8000/demo.xml` | Programação de três canais, de uma hora atrás até dois dias à frente (gere de novo a cada dia) |
| `http://IP:8000/empty.m3u` | Playlist vazia: a fonte mostra um erro, nada mais quebra |
| `http://IP:8000/invalid.xml` | Guia quebrado: "The guide is not valid XMLTV", os canais permanecem |

Para um stream que não sai da sua rede, serve qualquer arquivo HLS ou MPEG-TS servido por http, por exemplo
`ffmpeg -re -f lavfi -i testsrc2=size=1280x720:rate=25 -f lavfi -i sine -c:v libx264 -c:a aac -f hls -hls_time 4 -hls_list_size 6 -hls_flags delete_segments fixtures/out/local.m3u8`.

## Em uma TV

Instale: `adb install -r app/build/outputs/apk/debug/app-debug.apk`. Anote o modelo da TV e a versão do Android em cada rodada.

### 1. Instalação e primeira abertura
- [ ] O TV Hub aparece na fileira de apps (Android TV / Google TV) ou em Apps > Your Apps (Fire TV) com o banner dele.
- [ ] A primeira abertura mostra a página de boas-vindas; **Pular por enquanto** abre o Início com "Nenhuma fonte ainda".
- [ ] Configurações > Refazer a configuração inicial traz a página de boas-vindas de volta.

### 2. Fontes
- [ ] Adicione `demo.m3u`; **Testar** informa "5 canais encontrados (ignorados: 1) e um endereço de guia. Salve para adicionar.".
- [ ] Depois de salvar, Fontes mostra 5 canais, "1 item ignorado (não é http/https ou está criptografado)" e um horário.
- [ ] Um endereço errado (`http://IP:8000/nope.m3u`) mostra "Não há nada nesse endereço (HTTP 404)" em Testar e, se for salvo, em vermelho em Fontes.
- [ ] `empty.m3u` mostra um erro; `invalid.xml` como fonte XMLTV mostra "O guia não é um XMLTV válido"; os canais de demonstração permanecem.
- [ ] Pare o http.server e pressione Atualizar: as fontes mostram erros, os canais da última atualização permanecem.
- [ ] Desative uma fonte: os canais dela saem de TV ao vivo e do Guia. Ative-a: eles voltam.

### 3. Guia e listas
- [ ] Guia: fileiras dos canais 1 a 5; de 1 a 3 têm programação, o 4 diz "Sem informações de programação", a linha do agora está na hora atual.
- [ ] Cima/Baixo alternam entre canais, Esquerda/Direita entre programas; Esquerda no primeiro programa volta ao menu.
- [ ] OK em um programa no ar o reproduz; OK em um posterior abre os detalhes com "Assistir agora" e "Adicionar aos Favoritos".
- [ ] Manter OK pressionado: aparece a estrela; a página Favoritos e o filtro Favoritos o listam.
- [ ] TV ao vivo: categorias (Todos, Favoritos, Demo, Sport, Films), a busca por "spo" encontra Demo Sport, o número "3" também o encontra.
- [ ] Início: "Assistidos recentemente" se preenche depois da reprodução; fileira Favoritos; fileira Apps se houver apps escolhidos.

### 4. Player
- [ ] O canal 1 é reproduzido em poucos segundos, com um indicador de carregamento enquanto carrega; o banner mostra o programa atual e o próximo.
- [ ] Cima/Baixo e Canal +/- mudam de canal; Esquerda volta ao anterior; digitar 4 sintoniza o canal 4.
- [ ] O canal 2 (404) mostra "A transmissão não foi encontrada no servidor." ou "O servidor da transmissão a recusou…"; OK tenta de novo; Cima segue adiante.
- [ ] O canal 5 (inacessível) tenta de novo e depois mostra "Não foi possível acessar o servidor da transmissão".
- [ ] Com `backup.m3u` adicionado e a unificação ativada, o canal 3 mostra "Tentando …backup" e é reproduzido.
- [ ] Menu (ou manter OK pressionado) lista as faixas de áudio e "Legendas: desativadas".
- [ ] Voltar retorna à página de onde você partiu. Botão Início durante a reprodução, depois `adb shell dumpsys media.audio_flinger | grep -i tvhub` ou `top`: nenhuma reprodução do TV Hub continua.

### 5. Provedores que precisam de hardware
- [ ] HDHomeRun: **Procurar na rede** encontra o sintonizador; os canais são reproduzidos (marque H.264 em um EXTEND se houver som mas não imagem).
- [ ] Dispatcharr: endereço do servidor e um perfil de saída; com a rede da TV não permitida, a mensagem de 403 aparece.
- [ ] Apps de streaming: os apps conhecidos instalados vêm marcados; "Mostrar todos os apps de TV" lista os demais; o atalho no Início abre o app; desinstale o app e ele some do Início.

### 6. Cartão de módulo do CleanYourTV
Em uma TV com o CleanYourTV (com.gathin.tvhome) ou um fork que mantenha a categoria de cartão dele:

```bash
adb shell pm dump io.github.maxhayim.tvhub | grep -B2 -A6 DOCK_CARD
adb shell input keyevent KEYCODE_HOME
adb logcat -d -s TvHomeCards
```

- [ ] A pergunta identifica o TV Hub, o pacote dele e os primeiros doze dígitos hexadecimais da chave. **Manter oculto** deixa o bloco comum.
- [ ] Segure OK em Configurações > Cartões de módulo: defina o TV Hub como Visível; o cartão substitui o bloco, mostra "TV Hub · Live channels" quando está em foco e brilha em azul no dock.
- [ ] OK no cartão abre o TV Hub; manter OK pressionado abre Informações do app.
- [ ] `adb logcat -d -s TvHomeCards` não tem nenhuma linha de rejeição para io.github.maxhayim.tvhub.
- [ ] Desinstale: o cartão some; reinstale o mesmo build: nenhuma pergunta nova.

### 7. Plataformas
| Verificação | Android TV | Google TV | Fire TV |
| :- | :- | :- | :- |
| Instala pelo adb | | | |
| Banner na lista de apps | | | |
| Direcional, Voltar e Menu funcionam | | | Menu é o botão ≡ |
| A entrada de texto abre o teclado da TV | | | |
| A demo HLS é reproduzida | | | |
| Saída em 720p e 4K: texto legível, nada cortado | | | |

### 8. Hardware limitado
Em uma TV de 1 GB: adicione uma playlist com alguns milhares de canais e um guia XMLTV completo; cronometre a atualização;
role o guia mantendo Baixo pressionado: ele deve acompanhar sem que a TV trave. `adb shell dumpsys meminfo io.github.maxhayim.tvhub`
depois da rolagem deve ficar bem abaixo de 150 MB de PSS total. Configurações > Animações desativado em TVs lentas.

## Resultados até agora

### 2026-10-22, MOKA R8G (Realtek, Android 14, saída 1080p, 2 GB de RAM), build de debug (Media3 1.5.1, SDK 35; o complemento é compilado com 1.4.1 e SDK 34), launcher: uma tela inicial personalizada sem suporte a cartões de módulo

Passou na TV:
- Instalação por adb; a primeira abertura mostra a página de boas-vindas; formulário M3U com o teclado da TV; Check informa "Found 5 channels, 1 skipped and a guide address".
- Guia do cabeçalho (`x-tvg-url`) lido; grade do Guide com logotipos, linha do agora, programação, fileiras "No guide information"; Esquerda/Direita/Cima/Baixo mantêm o horário do cursor; detalhes de um programa posterior.
- Reprodução de HLS (H.264 + AAC, Media3 READY em cerca de 3 s), canal acima/abaixo, digitação de número, canal anterior, menu de áudio/legendas, Voltar libera o player (`ExoPlayerImpl: Release`).
- Erros: mensagem de stream 404; o host inacessível desiste depois de cerca de 20 s (eram 62 s antes do limite de novas tentativas de carregamento).
- Unificação e alternativa: o stream morto do canal 3 falha e é reproduzido da segunda fonte cerca de 3 s depois.
- Favoritos mantendo OK pressionado no guia; página Favorites e fileiras de Home; busca por nome e número.
- Apps de streaming: seis apps instalados detectados por `<queries>` (Pluto TV, Tubi, Plex, YouTube TV, Sling TV, Philo), mostrados com os próprios banners como "Opens the app".
- Atualização do banco de dados do esquema 1 para o 2 em uma cópia instalada.
- Memória: cerca de 54 MB de PSS durante a navegação.

Corrigido durante esta rodada: guia apagado quando uma fonte falhava em uma atualização; foco trocando a página ao voltar do editor; texto do cartão desenhado atrás dos logotipos; foco ampliado cortado; texto de erro para 404; plurais no status da playlist.

Verificado de novo no mesmo dia com o próprio build do complemento (Media3 1.4.1, SDK 34): primeira abertura, adição da playlist de demonstração, reprodução de HLS (READY em cerca de 3 s), a mensagem HTTP 404 e o player liberado com Voltar.

Ainda não testado: o cartão de módulo (o launcher desta TV não lê cartões), HDHomeRun e Dispatcharr (sem hardware ou servidor à mão), Fire TV, Google TV, modos de saída 720p e 4K, uma playlist e um guia reais e grandes.
