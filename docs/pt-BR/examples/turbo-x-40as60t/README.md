> Tradução para o português do Brasil de [examples/turbo-x-40as60t/README.md](../../../../examples/turbo-x-40as60t/README.md). Em caso de divergência, prevalece a página em inglês.

# Turbo-X 40AS60T (Vestel menlo, Android TV 14)

Vendido pela Plaisio na Grécia, fabricado pela Vestel na plataforma MediaTek mt5867 `menlo` com firmware do
mercado britânico (`UKNV.260914.002`). A lista de debloat está em [debloat.txt](../../../../examples/turbo-x-40as60t/debloat.txt); esta página trata
do controle.

## Teclas do controle depois que o launcher original some

O `com.google.android.tvlauncher` tratava quatro das teclas do controle. Depois que `launcher/` assume a tela Início,
Netflix e YouTube continuam abrindo os apps, mas Prime Video, Google Play, Menu e a tecla de estrela "1" não
fazem nada. Os scancodes deles, lidos com `tools/tv.py 'timeout 120 getevent -lt > /data/local/tmp/k.txt'`
enquanto eram apertados:

| Tecla | chave `getevent` | Scancode |
|---|---|---|
| Prime Video | `KEY_BRL_DOT8` | 504 |
| Google Play | `KEY_BRL_DOT9` | 505 |
| Menu | `KEY_MENU` | 139 |
| Estrela "1" (app favorito da Vestel) | `KEY_CAMERA` | 212 |

Rode a captura como um único comando em primeiro plano que grava em um arquivo na TV. Com `getevent -lt` em
segundo plano, a captura para quando o shell fecha, e transmitida por `tools/tv.py` ela voltou vazia.

Em `launcher/app/src/main/res/values/config.xml` (os scancodes só são lidos do `config.xml`, não de um tema):

```xml
<integer-array name="settings_key_scancodes">
    <item>139</item>
</integer-array>

<string-array name="app_keys" translatable="false">
    <item>scan:504:com.amazon.amazonvideo.livingroom</item>
    <item>scan:505:com.android.vending</item>
    <item>scan:212:com.cltv.fast</item>
</string-array>
```

Depois instale com `HOME_KEY_SERVICE=1 launcher/build-and-install.sh`. Use o `HomeKeyService`, não o
`InputKeyService`: a tecla Input já funciona através de `fusion.android.tv.demo`, e o `InputKeyService` a
tomaria. A tecla de estrela pode abrir qualquer app; o LiveTV+ (`com.cltv.fast`) foi escolha do dono. Com o
assistente ligado, manter o Volume+ pressionado ainda sobe o volume em rampa neste aparelho.
