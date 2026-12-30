> Tradução para o português do Brasil de [examples/hisense-hismart-2k-atv4-hamamatsucho/README.md](../../../../examples/hisense-hismart-2k-atv4-hamamatsucho/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense HiSmart 2K ATV4 (hamamatsucho), Android TV 11, Índia

| Campo | Valor |
|---|---|
| `ro.product.model` / device | `HiSmart 2K ATV4` / `hamamatsucho` (placa CVTE) |
| Android / SDK | Android TV 11 / 30 |
| Firmware | `RTO6.250817.001` |
| RAM | 924 MB |
| App de TV ao vivo / launcher original | `com.mediatek.wwtv.tvcenter` / `com.google.android.tvlauncher` |

Mesmo device e firmware de [`docs/devices/hisense-hismart-2k-atv4-hamamatsucho.md`](../../devices/hisense-hismart-2k-atv4-hamamatsucho.md),
que tem as notas sobre a passagem da tela inicial. O status e o que foi verificado estão no cabeçalho do
`debloat.txt`.

- `debloat.txt`: telemetria (o rastreador ACR), fileiras de recomendações, lojas de parceiros da CVTE,
  demonstração de loja e alguns pré-instalados. Os apps de streaming e o Google Assistente estão comentados:
  descomente os que você não usa.
- `config.json`: o **bloco Set-top box** abaixo, mais o app de TV ao vivo para o menu Inputs.

```bash
TV_HOST=<tv ip> tools/disable.sh examples/hisense-hismart-2k-atv4-hamamatsucho/debloat.txt
TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/hisense-hismart-2k-atv4-hamamatsucho
```

## O bloco Set-top box: um toque para pais mais velhos

*Ideia de Samarth Jaiswal.* Na Índia, a maioria das TVs é assistida por um decodificador de TV a cabo ou DTH
(Airtel, Tata Play, Jio e outros) em uma porta HDMI. Para muitas pessoas mais velhas, a parte difícil é
chegar lá: ligar, achar o botão Input, escolher o HDMI certo em uma lista. O mesmo acontece com
espectadores mais velhos em qualquer lugar onde uma TV fica atrás de um decodificador.

`config.json` coloca um bloco grande **Set-top box** em primeiro na dock. A tela inicial abre com ele já em
foco, então toda a rotina é: ligar a TV, pressionar **OK**. O bloco troca direto para a porta HDMI pelo
framework de entradas da TV, sem nenhum menu no meio; **Início** traz os apps de volta.

![The Set-top box tile, first in the dock and focused](../../../../examples/hisense-hismart-2k-atv4-hamamatsucho/set-top-box-tile.jpg)

Ele usa chaves que o launcher (tela inicial) já tem, então não precisa recompilar:

| Chave | Valor | O que faz |
|---|---|---|
| `dock_apps` | `com.mediatek.wwtv.tvcenter` primeiro | o app de TV vira o primeiro bloco |
| `launch_actions` | `com.mediatek.wwtv.tvcenter=input:com.mediatek.tvinput/.hdmi.HDMIInputService/HW6` | o bloco sintoniza HDMI 2 em vez de abrir a TV ao vivo |
| `app_labels` | `com.mediatek.wwtv.tvcenter=Set-top box` | o nome sob o bloco e acima da dock |
| `app_banners` | `com.mediatek.wwtv.tvcenter=banner_tv` | a arte de TV ao vivo incluída |
| `hidden_apps` | `[]` | o app de TV fica oculto por padrão; isto o mostra |

**Seu decodificador em outra porta:** `HW6` é HDMI 2 neste aparelho e `HW5` é HDMI 1. Confira a sua com
`tools/tv.py 'dumpsys tv_input'` (`hdmi_port=N` ao lado de `id=` em `TvInputHardwareInfo`), mude o número e
envie a pasta de novo com `tools/theme.sh`. Em outras TVs o serviço de entrada tem outro nome; o formato
`input:` é descrito em `launch_actions` no `launcher/app/src/main/res/values/config.xml`.

Verificado neste aparelho em 2026-10-30, enviado com `tools/theme.sh`: o bloco enviou
`content://android.media.tv/passthrough/com.mediatek.tvinput/.hdmi.HDMIInputService/HW6`, a TV sintonizou
`HDMI20000B` (HDMI 2, endereço físico CEC 2.0.0.0, onde o decodificador responde), e a tela inicial voltou
com a tecla Início. A pílula de Entradas ainda lista HDMI 1, HDMI 2 e Live TV como antes. `tools/theme.sh --reset`
o remove.
