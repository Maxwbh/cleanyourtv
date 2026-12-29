> Tradução para o português do Brasil de [examples/verizon-stream-tv-gen2/README.md](../../../../examples/verizon-stream-tv-gen2/README.md). Em caso de divergência, prevalece a página em inglês.

# Verizon Stream TV, 2ª geração (ARRIS VIP7802W, f354)

Android TV 14 (Google TV), build `UTT1.250115.001`, Broadcom BCM72174. Um box de streaming sem entradas HDMI.
A lista é o `debloat.txt`; os comandos para aplicar e desfazer estão no cabeçalho.

## Despertar da espera mostra uma página "Item unavailable" da Play Store

Com o launcher (tela inicial) original (`com.verizon.qlv.launcher`) desativado, o `com.verizon.qlv.services` ainda
tenta abri-lo quando o box desperta. O launcher não está na Play Store pública, então o recurso alternativo mostra
"Item unavailable". Impeça o serviço de desenhar sobre a nova tela inicial. Execute isto depois que o launcher
original estiver desligado (executar antes não causa problema):

```
TV_HOST=<tv ip> tools/tv.py "appops set com.verizon.qlv.services SYSTEM_ALERT_WINDOW ignore"
```

Confira se pegou:

```
TV_HOST=<tv ip> tools/tv.py "appops get com.verizon.qlv.services SYSTEM_ALERT_WINDOW"
```

Ele imprime `SYSTEM_ALERT_WINDOW: ignore`. A configuração é por pacote e sobrevive a reinicializações, e reativar o
launcher original não a muda. Depois disso, o box desperta direto no novo launcher. Para desfazer:

```
TV_HOST=<tv ip> tools/tv.py "appops set com.verizon.qlv.services SYSTEM_ALERT_WINDOW default"
```

## Mantidos

O `com.verizon.qlv.content` é o Fios Guide e a TV ao vivo, e funciona como um bloco do dock. Os serviços do
controle (`com.arris.remoteservice`, `com.arris.globalkeyactions`, `com.arris.quickactions`), os serviços de Wi-Fi,
os atualizadores de firmware, o Assistant e a proteção de tela Backdrop continuam ligados. Os botões Guide e
Início do controle de verdade funcionam.

## Testado em

Verizon Stream TV 2ª geração, Android TV 14, build 14.06.15.08.17. O DNS privado do AdGuard funciona.
