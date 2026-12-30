> Tradução para o português do Brasil de [addons/scoreboard/README.md](../../../../addons/scoreboard/README.md). Em caso de divergência, prevalece a página em inglês.

# Streaming App Usage Scoreboard

Um ranking de uso de apps para Android TV que acompanha a contagem de aberturas e o tempo assistido em primeiro plano de apps de streaming e mídia (YouTube, Netflix, Disney+, Prime Video, Max, Plex, Peacock, Paramount+, Spotify, Twitch, Tubi, Pluto TV etc.).

Para o launcher [Clean Your TV](../../../../README.pt-BR.md), ele declara um [cartão de módulo](../../modules.md); assim, depois que você responde **Mostrar cartão**, seu bloco mostra "Scoreboard" com um brilho âmbar; em qualquer outra tela inicial de Android TV, ele funciona como um aplicativo Leanback independente.

## Recursos
- **Filtro estrito de streaming:** exclui serviços de sistema em segundo plano, configurações e instaladores de pacotes para focar apenas em entretenimento e mídia de streaming.
- **Navegação pelo direcional do controle:** destaque a linha de qualquer app e pressione **OK / Centro** no controle da TV para abrir imediatamente aquele serviço de streaming.
- **Ranking dos 10 primeiros:** mostra as posições com medalhas de ouro (🥇), prata (🥈) e bronze (🥉), junto com o total de aberturas.

## Permissões
- `PACKAGE_USAGE_STATS` (permissão AppOps do sistema, concedida via ADB):
  ```bash
  adb shell appops set com.poppy.scoreboard GET_USAGE_STATS allow
  ```

## Compilar e instalar
```bash
cd addons/scoreboard && ./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
adb shell appops set com.poppy.scoreboard GET_USAGE_STATS allow
```

## Testado em

Um TiVo Stream 4K (Android TV 12), o aparelho que a [tabela de complementos](../README.md) indica para este e a
TV em que a captura de tela dele foi feita.
