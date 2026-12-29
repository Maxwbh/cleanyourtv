> Tradução para o português do Brasil de [examples/xiaomi-fire-tv-aftne4e43f/README.md](../../../../examples/xiaomi-fire-tv-aftne4e43f/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Fire TV (Fire OS 8.1.8.5)

Xiaomi Fire TV, modelo Amazon `AFTNE4E43F`, codinome `ginzaeu`, Fire OS 8.1.8.5 no Android 11 (SDK 30), build
`RS8185.3885N`. Aparelho indiano com entradas HDMI 1-3 e Composite. Feito por Wi-Fi em 2 de novembro de 2026 com adb.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 38 pacotes que continuaram desativados, agrupados e comentados |

Todos os comandos rodam a partir da raiz do repositório, com o IP da TV em `TV_HOST`.

## O que funcionou e o que não funcionou

**Debloat: sim.** O ACR da Amazon (que também lê a entrada HDMI), os envios de métricas, desempenho e logs, o app
de analytics da própria Xiaomi (`com.miui.tv.analytics`), a sincronização de senha do Wi-Fi, o ID de publicidade,
as fileiras patrocinadas e de recomendação, o Fire TV Channels, o Shopping, o miniTV, o hub de jogos e o Luna, os
tutoriais do controle, o Silk e os atalhos dele na tela inicial e os auxiliares de configuração de dispositivos da
Amazon estão desligados. A lista foi aplicada duas vezes, a segunda depois de uma restauração de fábrica, e
continuou totalmente desativada após dois reinícios. Home, YouTube, troca de HDMI, Espelhamento de tela a partir de
um celular Android e Developer options continuaram todos funcionando.

**Mantidos:** voz da Alexa, transmissão (DIAL, Miracast, AirPlay), Prime Video, Amazon Photos, Amazon Kids,
atualizações de firmware, TV ao vivo e a pilha de entradas.

**Recusados:** os seis pacotes do cabeçalho de `debloat.txt` são protegidos neste build e continuam rodando.

**Home: não pelo debloat.** `com.amazon.tv.launcher` é protegido e mantém a HOME; o banner principal e as faixas de
promoção da própria Amazon vêm do feed dele e permanecem.

**ADB:** neste aparelho o ADB por rede para de escutar depois de cada reinício, mesmo com o ADB Debugging ainda
ligado. Desligue e ligue o ADB Debugging em Settings > Device & Software > Developer options para reconectar.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-fire-tv-aftne4e43f/debloat.txt com.amazon.tv.launcher
```
