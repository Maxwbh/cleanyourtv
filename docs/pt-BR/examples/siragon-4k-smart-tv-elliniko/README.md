> Tradução para o português do Brasil de [examples/siragon-4k-smart-tv-elliniko/README.md](../../../../examples/siragon-4k-smart-tv-elliniko/README.md). Em caso de divergência, prevalece a página em inglês.

# Síragon 4K Smart TV (KTC `elliniko`, MediaTek MT9676)

Notas de hardware e debloat para a Síragon 4K Smart TV vendida na Venezuela, fabricada pela KTC.

| Campo | Valor observado |
|---|---|
| Marca comercial / fabricante ODM | `Síragon` (Venezuela) / `KTC` |
| String do modelo | `SIRAGON 4K SMART TV` |
| Identificador do produto | `KTC_SIRAGON_4K_24GV1` |
| Placa / codinome | MediaTek MT9676 (`ro.board.platform=merak`, device `elliniko`) |
| Sistema operacional | Google TV sobre Android 14 (API 34) |
| Build do firmware | `UKN6.260116.117` |
| Arquitetura / memória | `armeabi-v7a` (runtime de 32 bits), 1,8 GB de RAM utilizável |
| Controle remoto | Modelo Bluetooth / IR `RC39 Consumer Control` |

## Notas sobre debloat e troca da tela Início

- **Dono da rede Wi-Fi:** as credenciais de Wi-Fi em `dumpsys wifi` pertencem a `cname=android.uid.system:1000`. Desativar o `com.google.android.tungsten.setupwraith` não corta as conexões Wi-Fi ativas nesta build.
- **Teclas físicas de Configurações e Entrada no controle:** `dumpsys window policy` encaminha `KEYCODE_SETTINGS` e `KEYCODE_TV_INPUT` pelo `com.mediatek.tv.agent` (`GlobalKeyReceiver`). Preservar o `com.mediatek.tv.agent` mantém as teclas do controle físico funcionando.
- **Teclas de atalho de hardware da KTC:** os pacotes `ktc.factorymenu.ui`, `com.ktc.tv.factory` e `com.ktc.serialport` são mantidos ativados porque tratam as teclas de atalho de hardware e o mapeamento de entradas.
- **TV ao vivo e sintonizador:** a TV ao vivo é tratada pelo `com.mediatek.tv.oneworld.tvcenter` e pelo serviço do sintonizador ISDB-Tb `com.mediatek.dtv.tvinput.isdbtuner`. Ambos são mantidos.
- **Brilho de destaque dinâmico:** funciona nativamente com `ambient_glow: true` e `app_glow: true` do CleanYourTV, iluminando dinamicamente a prateleira superior de acordo com o app ativo. Datas longas em espanhol cabem sob o relógio configurando `"date_below_clock": true`.
