> Tradução para o português do Brasil de [addons/preview-rows/README.md](../../../../addons/preview-rows/README.md). Em caso de divergência, prevalece a página em inglês.

# Preview rows

O Preview rows (Fileiras de pré-visualizações) mostra as fileiras que outros apps publicam como canais de pré-visualização do Android TV (`TvContract.PreviewPrograms`, como YouTube, Prime Video, Netflix, DAZN ou Jellyfin) em fileiras de cartões estáticos. Pressionar **OK** em um cartão abre aquele item usando o `intent_uri` dele (ou, na falta, o `app_link_intent_uri` do canal ou o próprio app). Ele nunca reproduz vídeo automaticamente, não roda nenhum serviço em segundo plano e nunca faz consultas periódicas: lê o `TvProvider` somente quando a tela é mostrada ou atualizada.

Para o launcher [Clean Your TV](../../../../README.pt-BR.md) ele declara um [cartão de módulo](../../modules.md): depois que você responde **Mostrar cartão**, o bloco dele mostra "Preview rows · Channel picks" com um brilho azul. Em qualquer outra tela inicial de Android TV ele funciona como um app Leanback independente.

Testado em uma Xiaomi Mi TV 4A (MiTV-MOOQ1), Android TV 10, firmware 5283: 14 canais e 248 itens, OK em um cartão do JioCinema o abriu. Também em uma Xiaomi Mi Box 4 (MIBOX4), Android TV 9, firmware PI.3933: 4 canais e 61 itens, OK em um cartão do Prime Video o abriu.

![Preview rows em uma TV](../../../../addons/preview-rows/screenshot.jpg)

## Permissões

| Permissão | Por quê |
|---|---|
| `android.permission.READ_TV_LISTINGS` (`READ_TV_LISTINGS`) | Permissão de tempo de execução para consultar `TvContract.Channels` e `TvContract.PreviewPrograms` em busca de linhas marcadas como `searchable`. Conceda na pergunta ou com `pm grant`. |

Sem permissão `INTERNET` na v1: nada sai da TV. Se a URI do pôster de um cartão for `https://` ou `http://`, o cartão mostra o banner ou o ícone do app que o publicou mais o texto do título. Pôsteres locais `content://` e `android.resource://` são decodificados offline. Sem serviço em segundo plano, sem consultas periódicas, sem contas, telemetria ou anúncios.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como para o launcher (ou compile no Docker com `tools/docker-build.sh` / `tools\docker-build.ps1`; veja [`tools/docker-build.md`](../../../../tools/docker-build.md)).

**macOS / Linux:**

```bash
cd addons/preview-rows && ./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease && cd ../..
```

**Windows (Docker, sem precisar de JDK local):**

```powershell
tools\docker-build.ps1 -Project addons\preview-rows -Tasks testReleaseUnitTest,lintRelease,assembleRelease
```

**Instale e conceda `READ_TV_LISTINGS` via ADB** (ou usando [`tools/tv.py`](../../../../tools/tv.py)):

```bash
adb install -r addons/preview-rows/app/build/outputs/apk/release/app-release.apk
adb shell pm grant io.github.jain05vaibhav.previewrows android.permission.READ_TV_LISTINGS
```

## Limitações

De [`docs/watch-next.md`](../../watch-next.md):

- **`ACCESS_ALL_EPG_DATA` é `signature|privileged`.** Um app instalado por sideload não pode tê-la, então, só com `READ_TV_LISTINGS`, a consulta retorna apenas as linhas do próprio app mais as linhas que outros apps marcam como `searchable`. Apps que não publicam nada ou só linhas não searchable não aparecem.
- **Sem permissão `INTERNET` na v1.** A maioria dos apps de streaming (YouTube, Prime Video, Netflix, DAZN) publica URIs de pôster `https://`; esses cartões mostram o banner ou o ícone do app mais o texto do título em vez de buscar imagens remotas. Somente pôsteres `content://` e `android.resource://` são exibidos diretamente.
- **`browsable` pode ser `0`.** Quando o launcher original está desativado, nada marca os canais como browsable para a tela inicial, então este complemento não exige `browsable = 1` e descarta os canais que têm zero programas de prévia (como canais ao vivo vazios).
- **Peculiaridades de fabricantes e apps.** Alguns apps publicam linhas promocionais ou desatualizadas, ou colocam um slogan em `title` em vez do nome do programa; alguns firmwares de TV omitem colunas opcionais do `TvProvider`. As consultas sempre passam uma projection explícita com nomes (nunca `null`) e nenhuma selection (`null`), e lidam bem com colunas ausentes, `SecurityException` ou tabelas vazias.
