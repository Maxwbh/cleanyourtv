> Tradução para o português do Brasil de [docs/devices/zte-zbox-1-b866v2k.md](../../devices/zte-zbox-1-b866v2k.md). Em caso de divergência, prevalece a página em inglês.

# ZTE zBox 1 (`B866V2K` / `YXE`), Android TV 14: relato de limpeza de launcher e apps feito no mesmo dia

Esta é uma nota de sessão única relatada por proprietário em 2026-11-04, não uma lista de debloat reutilizável. Ela registra um zBox 1 e não comprova que outros boxes ZTE ou builds de firmware se comportem da mesma forma.

## Identifique a unidade

| Campo | Valor observado |
|---|---|
| Modelo comercial | ZTE zBox 1 |
| `ro.product.model` / `ro.product.device` | `B866V2K` / `YXE` |
| Android / SDK | 14 / 34 |
| ID do build | `UKG3.250115.001` |
| Fingerprint do build | `ZTE/B866V2K/YXE:14/UKG3.250115.001/V86611396.0020:user/release-keys` |
| Patch de segurança | 2025-12-01 |

## O que foi tentado e observado

- O launcher de referência foi instalado e configurado. O usuário relatou que ele parecia mais rápido e confirmou que a tecla Início física o abria depois de um reinício.
- O `com.google.android.tvlauncher` original continuou ativado. O resolvedor de Home após o reinício ainda listava o Google TV e o `FallbackHome`; a substituição dependia do serviço de acessibilidade `HomeKeyService` do launcher para redirecionar o comportamento da Home. Mantenha o launcher original ativado nesta unidade. A tecla Menu abriu a superfície antiga do Google TV em um momento, então Home e Menu devem ser verificadas separadamente em qualquer configuração parecida.
- Nenhum pacote foi desinstalado. O registro final de pacotes desativados após o reinício continha estes sete pacotes alterados durante a sessão:

  ```text
  com.google.android.play.games
  com.google.android.youtube.tvmusic
  tunein.player
  com.netflix.ninja
  com.google.android.tvrecommendations
  com.android.printspooler
  com.amazon.amazonvideo.livingroom
  ```

- `com.android.ondevicepersonalization.services`, `com.android.adservices.api`, `com.android.federatedcompute.services`, `com.android.tv.feedbackconsent` e `com.google.android.feedback` já estavam desativados no registro inicial; eles não fazem parte das mudanças acima.
- O Activity Launcher, a Google Play Store, o Google Play Services, o Google Assistente, os componentes do Chromecast, os serviços do atualizador de firmware, os serviços de HDMI/sintonizador e os serviços do controle Bluetooth continuaram ativados. Os apps de streaming e utilitários do proprietário foram mantidos; nenhum pacote foi desinstalado.
- Veja também o [ZTE ZXV10 B866F](zte-b866f.md): nunca desative os dois launchers de sistema nesses boxes ZTE.
- O atualizador integrado informou que o software estava atualizado; nenhum firmware foi instalado durante a sessão.

## Limitações do relato

O proprietário notou uma melhora subjetiva de velocidade, mas a sessão não guardou uma medição de RAM ou armazenamento antes e depois. Tentativas de medição posteriores não conseguiram iniciar o servidor ADB local do computador, portanto este relato não afirma nada sobre RAM ou armazenamento liberados. Desativar pacotes com `pm disable-user` mantém os APKs e os dados dos apps instalados.

O backup local e as capturas de tela incluem detalhes do aparelho e da rede e intencionalmente não têm link aqui. Não os publique junto com esta nota.
