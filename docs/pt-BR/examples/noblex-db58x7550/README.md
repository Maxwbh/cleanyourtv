> Tradução para o português do Brasil de [examples/noblex-db58x7550/README.md](../../../../examples/noblex-db58x7550/README.md). Em caso de divergência, prevalece a página em inglês.

# Noblex DB58X7550 (AI PONT, ISDB93CH, sindorim)

Uma TV Noblex de 58" para a Argentina (ISDB-T) fabricada pela Changhong: modelo **DB58X7550**, modelo Android
`AI PONT`, produto `ISDB93CH`, placa `sindorim`, MediaTek `m7322`, Android TV 11 (API 30), firmware
`RTO2.231030.002`, cerca de 1,3 GB de RAM. A camada do fabricante é da Homwee, como nas TVs CHiQ e OK. de
`examples/chiq-ai-pont/README.md`, e a lista partiu daquela pasta. É uma TV diferente da
`examples/noblex-shinjuku/`, que é da Skyworth.

## A lista

A lista de debloat desativa 14 pacotes. A TV testada tinha mais cinco desativados (transmissão e dois apps de
streaming, hoje comentados na lista), todos aplicados em quatro lotes com uma captura de tela entre eles e um
reinício depois do último. O limpador TV Manager (`com.homwee.chtvmanager`) roda como system e foi sozinho, no
último lote. Em comparação com a lista da CHiQ, este firmware não tem o ACR da Anoki, nem app de canais FAST,
nem controle pela Alexa, então essas linhas saíram. Nada foi reativado depois.

Mantidos de propósito: o atualizador de firmware `com.homwee.dmt.upgrade`, todos os pacotes `com.mediatek.*`
(TV ao vivo, HDMI, o controle), `com.google.android.leanbacklauncher.partnercustomizer` (a tecla Input depende
dele após um reinício nesta família), a Play Store, o Play Services, o Gboard e o YouTube.

`com.homwee.dmt.upgrade` trava uma vez a cada boot. Isso é do firmware: o mesmo acontece em outras TVs desta
família sem nada desativado.

## Ligar a TV e a tecla de volume

Sem um assistente, a TV abre a TV ao vivo (`com.mediatek.wwtv.tvcenter`) a cada vez que é ligada, mesmo com o
launcher de referência como Home. A correção é o assistente de teclas do launcher, ativado com
`-HomeKeyService` em `launcher/build-and-install.ps1` (`HOME_KEY_SERVICE=1` no equivalente em shell), e estas
opções, que estão no `config.json` desta pasta e podem ser enviadas com `tools/theme.ps1`:

```json
{
  "live_tv_package": "com.mediatek.wwtv.tvcenter",
  "power_on_home": false,
  "power_on_home_always": true,
  "key_filter": false,
  "consume_volume_keys": false
}
```

As opções vêm de `examples/chiq-ai-pont/README.md`, que as documenta para o comportamento ao ligar, não para a
tecla de volume.

A única outra configuração testada nesta TV foi `power_on_home: true` com `key_filter` no padrão: manter
Volume + ou - pressionado no controle então movia o volume apenas um passo. Com as opções acima, a TV liga na
Home e uma tecla de volume mantida pressionada volta a subir progressivamente. Nenhuma outra combinação foi
tentada.

O `config.json` daqui só define o dock com TV ao vivo e YouTube; acrescente seus próprios apps a `dock_apps`.

## Outras notas

- Capturas de tela de HDMI e TV ao vivo saem pretas (camada de vídeo protegida). Isso é normal.
- O Wi-Fi cai na espera: se o ADB não responder, ligue a TV primeiro pelo controle.
- O DNS privado funciona nesta TV.

## Limitações do teste

Tudo aqui foi aplicado e conferido no mesmo dia, 2026-11-02: os quatro lotes, um reinício, a instalação do
launcher, as configurações ao ligar e a tecla de volume mantida pressionada. Este não é um teste de vários dias.
