> Tradução para o português do Brasil de [docs/devices/xiaomi-l55mb-fpeu.md](../../devices/xiaomi-l55mb-fpeu.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi F Pro L55MB-FPEU — relato inicial do aparelho

Testado em 6 de novembro de 2026 em uma única sessão; ainda sem testes de vários dias.

- Modelo comercial: L55MB-FPEU (Xiaomi F Pro).
- Modelo no ADB: AFTBR92D74; device: ginzaeu.
- Fire OS 8.1.8.5, Android 11 / SDK 30; build RS8185.3885N.
- Conectada por Wi-Fi; sintonizador de satélite usado ocasionalmente.

## Pacotes confirmados como desativados após o reinício

```text
com.amazon.tv.acr
com.miui.tv.analytics
com.amazon.client.metrics.api
com.amazon.wirelessmetrics.service
com.amazon.perfcollection
com.amazon.perfc
com.amazon.dp.logger
com.amazon.ceviche
com.amazon.tv.developer.dataservice
com.amazon.neo.minerva.logcat
com.amazon.device.telemetry.emitter
com.amazon.wifilocker
com.amazon.tmm.tutorial
com.amazon.storm.lightning.tutorial
com.amazon.spiderpork
com.amazon.gamehub
com.amazon.hedwig
com.amazon.minitv.android.app
com.amazon.cloud9
com.amazon.tv.website_launcher
```

Os 20 pacotes acima continuaram desativados após o reinício. Foi usado apenas `pm disable-user --user 0`; nada foi desinstalado, rooteado ou gravado. Os apps opcionais foram desativados por escolha do proprietário.

O proprietário relatou que o uso normal parecia funcionar após o último reinício. Os dez pacotes listados originalmente como apps de terceiros continuaram ativados, incluindo Plex, ARD, ZDF, RTL+, YouTube e Audible. Prime Video, Amazon Music, `com.amazon.mediatek.livetv`, as atualizações de firmware e o launcher original continuaram ativados. Alexa e a transmissão foram mantidas. Testes específicos de HDMI, transmissão e satélite não foram registrados individualmente.

## Pacotes que voltaram

Estes aceitaram o disable-user no início, mas estavam ativados de novo após o reinício nesta unidade:

- `com.amazon.kso.blackbird`
- `com.amazon.sneakpeek`
- `com.amazon.hybridadidservice`
- `com.amazon.media.recommendations`
- `com.amazon.shoptv.client`

O grande anúncio em destaque continuou na tela inicial original. Nenhum launcher de terceiros foi instalado nem definido como Home.

## ADB e recuperação

O ADB de rede parou de escutar após o reinício. Desligar e ligar a depuração ADB restaurou o acesso. Ao final, a depuração foi desligada e uma verificação de conexão recusada confirmou a porta 5555 fechada.

Use as ferramentas originais de desativação/restauração do CleanYourTV com uma lista dos pacotes acima e guarde o registro de recuperação. A tela Início original é `com.amazon.tv.launcher`; veja no README do repositório os comandos de aplicação e restauração.

Este relato registra uma sessão, não vários dias de confiabilidade. Ele fica em `docs/devices` até que haja testes mais longos disponíveis. Nenhum backup privado, endereço de rede, dado de conta ou captura de tela está incluído.
