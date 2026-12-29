> Tradução para o português do Brasil de [examples/xiaomi-f2-fire-tv-aftma2857f/README.md](../../../../examples/xiaomi-f2-fire-tv-aftma2857f/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi F2 Fire TV (Fire OS 7.7.1.7)

Xiaomi F2 Fire TV Edition, modelo Amazon `AFTMA2857F`, codinome `shine` (Amlogic), Fire OS 7.7.1.7 sobre
Android 9 (SDK 28), build `PS7717.5741N.0036408028416` - a mesma plataforma e build de
`tcl-32sf560-fire-tv/` e `toshiba-fire-tv-aftha004/`. TV do Reino Unido com sintonizador DVB (Freely). Feito
por Wi-Fi em 20 de outubro de 2026 com adb, em lotes com uma captura de tela depois de cada um e um reinício no
final.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 36 pacotes que continuaram desativados, agrupados e comentados, e 6 apps de streaming pré-instalados como linhas opcionais |

Todos os comandos são executados a partir da raiz do repositório, com o IP da TV em `TV_HOST`.

## O que funcionou e o que não

**Debloat: sim.** O ACR da Amazon (que também lê a entrada HDMI), os envios de métricas e logs, o app de
análise da própria Xiaomi (`com.miui.tv.analytics`, Firebase), o ID de publicidade e as fileiras patrocinadas,
os canais Fire TV, o Shopping, o conteúdo de demonstração, os tutoriais do controle, o Amazon Kids, o Silk e
seus atalhos e os auxiliares de configuração de aparelhos da Amazon estão desligados.
Depois de cada lote e depois do reinício: a tela inicial carrega, a página Inputs ainda lista HDMI1, HDMI2,
Cable/Antenna, Satellite, Freely, Composite e Media Player, o HDMI1 troca, a TV ao vivo mantém seus 182 canais
e o YouTube toca. Oito dias depois, todos os pacotes da lista continuavam desativados.

**Recusados:** seis pacotes são protegidos neste build (listados no cabeçalho do `debloat.txt`) e continuam
rodando.

**Apps de streaming:** BBC iPlayer, NOW, Sky News, Red Bull TV, Disney+ e Pluto TV vêm pré-instalados. Eles
foram desativados aqui porque não eram assistidos, depois Disney+ e Pluto TV foram religados; eles são
comentários na lista, então aplicá-la os deixa em paz a menos que você os descomente.

**Home: não por debloat.** `com.amazon.tv.launcher` é protegido e mantém a HOME. Uma tela inicial no estilo
Apple TV roda nesta TV sobre ele com a abordagem de observador de acessibilidade do SHOWCASE.md ("Fire TV →
Apple TV front end"); as configurações da própria TV (`MainSettingsActivity`), Inputs e a TV ao vivo continuam
acessíveis dessa forma.

## Desfaça

```bash
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-f2-fire-tv-aftma2857f/debloat.txt com.amazon.tv.launcher
```

## Segunda unidade: Xiaomi TV F Pro 32 (2026) (`L32MB-FPEU`)

Unidade comercial espanhola (`ro.product.oemmodel=Xiaomi_L32MB-FPEU`, vendida como
**Xiaomi TV F Pro 32 (2026)**) na mesma plataforma `AFTMA2857F` / `shine` (Amlogic), Fire OS 7.7.1.7 / Android 9
(SDK 28), build `PS7717.5741N.0036408028416` (`incremental 0036408028548`). Testada em vários reinícios
(2026-11-07 a 2026-11-15); TDT (`com.amazon.tv.livetv`), HDMI1, HDMI2, Composite, Settings, a transmissão
(Miracast, Fling, DIAL, AirPlay), o Xiaomi TV+ e os apps de streaming continuam funcionando.

### Diferenças nesta unidade

- **Mantidos ativados na unidade ES:** `com.amazon.livedeviceservice`, `com.amazon.franktvinput` (com
  `com.droidlogic.tvinput` para TDT / TV ao vivo) e `com.amazon.cloud9` (Silk) foram mantidos ativados na TV;
  comente essas linhas antes de aplicar o `debloat.txt` se quiser o mesmo comportamento.
- **Pacotes adicionais verificados (comentados no `debloat.txt`):** serviços extras de telemetria/diagnóstico
  da Amazon, fileiras de recomendações, stubs vazios sem uso, auxiliares de voz da Alexa, Amazon Photos/Luna,
  seletor de perfil, proteção de tela, impressão, NFC e `com.amazon.tv.forcedotaupdater.v2` também foram
  testados desativados em vários reinícios nesta TV e estão incluídos sob
  `# This set has these off; uncomment if you don't use them`
  (mantenha `com.amazon.tv.forcedotaupdater.v2` comentado se quiser as atualizações de firmware via OTA).
