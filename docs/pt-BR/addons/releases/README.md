> Tradução para o português do Brasil de [addons/releases/README.md](../../../../addons/releases/README.md). Em caso de divergência, prevalece a página em inglês.

# Releases

O Releases (Lançamentos) mostra o que o seu Sonarr e o seu Radarr lançam hoje, o que vem nos próximos 7 dias e o que foi
adicionado por último, em uma única tela na TV. Para o launcher [Clean Your TV](../../../../README.pt-BR.md) ele declara um
[cartão de módulo](../../modules.md) ("Releases"). Em qualquer outra tela inicial de Android TV ele é um app comum.

| Coluna | Mostra |
|---|---|
| Recently added (adicionados recentemente) | As últimas importações, da mais nova para a mais antiga, um cartão por importação: um filme, um episódio ("3x05") ou um pacote de temporada ("Season 1"). |
| Today (hoje) | Os filmes, depois os episódios por horário de exibição, cada um com o pôster e "Downloaded" (baixado), "Downloading" (baixando), "Blocked" (bloqueado), "Missing" (faltando), "Not aired yet" (ainda não exibido) ou "Not monitored" (não monitorado). Today é o painel iluminado no meio. |
| Coming up (em breve) | Os próximos 7 dias como uma agenda. Os dias sem lançamento ficam de fora. |

<img src="../../../../addons/releases/screenshot-downloads.jpg" width="640" alt="A visão Downloads do Releases em uma TV">

Um título ou um detalhe que não cabe na linha rola enquanto essa linha tem o foco.

No pé de Today fica o link Downloads, com quantos downloads estão na fila e quantas importações estão
bloqueadas. OK nele abre Downloads: cada download com o progresso, o tamanho, o tempo restante e o cliente, do que termina
antes para o que termina depois, e cada importação bloqueada com o motivo que o Sonarr ou o Radarr informa. Um pacote de
temporada é um único download.
Voltar retorna. A fila é lida de novo uma vez por minuto enquanto a tela aparece: os servidores consultam seus clientes de
download mais ou menos com essa frequência.

- "Today" é o dia no relógio da TV. Um episódio conta pelo horário de exibição no fuso horário da TV.
- Um filme conta quando uma das datas de lançamento dele cai nesse dia.
- Um servidor que não responde aparece como uma linha de erro, nunca como uma coluna vazia.

## Configurar

Copie `servers.example.json` para `servers.json` (ignorado pelo git: ele guarda chaves de API) e edite-o.

| Chave | Significado |
|---|---|
| `url` | O endereço do servidor, com a URL base se ele tiver uma. |
| `key` | A chave de API, em Settings > General (Configurações > Geral) no Sonarr ou no Radarr. |
| `unmonitored` | `true` também lista os títulos que não são monitorados. |
| `types` | Só no Radarr. As datas de lançamento que contam: `digitalRelease`, `physicalRelease`, `inCinemas`, separadas por vírgulas. Deixe de fora para usar as três. |

Deixe de fora `sonarr` ou `radarr` se você tiver só um deles.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como para o launcher, ou `tools/docker-build.sh addons/releases`:

```bash
cd addons/releases && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/releases/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
TV_HOST=<tv ip> addons/releases/setup.sh
```

Pressione Home: o launcher pergunta uma vez se deve mostrar o cartão.

## Reproduzir um título

OK em um título não faz nada: o Releases mostra o que há, e você reproduz no seu próprio player. Um link para um player
foi testado e deixado de fora. O que se descobriu, para quem quiser adicionar um:

| Player | Resultado |
|---|---|
| [Plezy](https://github.com/edde746/plezy) 2.25.0 | Testado, funciona: `plezy://play?type=movie&tmdb=<id>` e `type=show&tvdb=<id>` reproduzem um título pelos ids que o Radarr e o Sonarr informam. Deixado de fora porque pouca gente usa o Plezy. |
| Plex for Android TV 2026.22.0 | Testado, não funciona: o app aceita um link `plex://`, vem para a frente e fica na própria tela inicial. Foram testados `plex://server://<server id>/com.plexapp.plugins.library/library/metadata/<item>`, `plex://play/` e `plex://preplay/` com `metadataKey` e `server`, com e sem o extra `START_PLAYBACK`. Um link também precisaria de um token do Plex, para encontrar o item pelo id do TMDB ou do TVDB. |
| Jellyfin for Android TV 0.20.0 | Não testado, sem servidor à mão. O app não declara nenhum link para um título, só a abertura dele e uma busca. |
| Emby for Android TV 2.5.05g | Não testado, sem servidor à mão. O app declara links `embyatv://tv.emby.embyatv/play` e `/displayitem`; como eles identificam um item não está declarado. |

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | Só para ler o Sonarr e o Radarr que estão em `servers.json`. Nada mais acessa a rede. |

Sem conta, sem telemetria, sem anúncios, sem serviço em segundo plano. Cada vez que a tela dele abre, o app pede a cada
servidor o calendário, o histórico de importações e a fila (6 requisições), e o pôster de cada título que ainda não
viu. Enquanto a tela aparece, ele pede a fila de novo uma vez por minuto (2 requisições), e para quando a
tela sai. Os pôsteres vêm do repositório de imagens dos próprios servidores e ficam na pasta de cache do app. As chaves de
API ficam no armazenamento do próprio app, que não entra em backup. A porta de acesso que o `setup.sh` usa exige
`WRITE_SECURE_SETTINGS`, que só o shell do ADB tem.

## Testado em

Sony XR-55X90J (BRAVIA_VH2_EU), Google TV 12.
