> Tradução para o português do Brasil de [examples/haier-s4-50/README.md](../../../../examples/haier-s4-50/README.md). Em caso de divergência, prevalece a página em inglês.

# Haier Smart TV S4 50" (Android TV 14)

Uma Haier de 50 polegadas vendida na Rússia como Smart TV S4. Ela se identifica como
`Haier Android TV FF Pro`, produto `HaierATVT31FFM`, device `daan`, em uma placa Haier/CVTE com um
MediaTek m7632, Android TV 14, firmware `UKNV.260410.001`, cerca de 1.8 GB de RAM. Anúncios mais antigos da
S4 falam em Android TV 11; esta unidade veio com o 14, então confira a sua antes de aplicar a lista. O
conjunto mais parecido neste repositório é a [Haier H75S5UG](../haier-h75s5ug/README.md), que compartilha a
maioria dos pacotes da Haier e da CVTE em outra placa (`dupont`, `HaierATVT32DVB`).

A lista desativa 20 pacotes. Ela foi aplicada a partir do estado de fábrica, em pequenos lotes com uma
captura de tela depois de cada um; o dono pressionou Início, Entrada/Fonte, volume e Voltar no controle real
depois dos lotes da Haier, depois dos lotes do Google e depois do launcher (tela inicial), e o aparelho foi
reiniciado depois de cada um desses três passos.

## O que era diferente neste aparelho

- **O gerenciador de fábrica reativa a Netflix e o Assistente em todo boot.**
  `com.at.factory.factorymanager` vem para a frente por menos de um segundo enquanto a TV inicia, e depois
  disso `com.netflix.ninja` e `com.google.android.katniss` estão ativados de novo: o `pm dump` o nomeia como
  `lastDisabledCaller` dos dois. O modo de fábrica está desligado (`customer_factory_mode= false` em
  `/vendor/tvcertificate/fdata.ini`, `ro.boot.vendor.factorymode` 0), então este é um passo de boot do próprio
  firmware, e as duas linhas estão comentadas na lista. Com o launcher CleanYourTV, `hidden_apps` mantém a
  Netflix fora da tela inicial em vez disso.
- **hOn e Gaming Bar continuam rodando.** `com.haierubic.usmartdevice` e `com.haier.gamingbar` são apps
  persistentes com uid de sistema, e o firmware inicia os processos deles no boot mesmo enquanto estão
  desativados (cerca de 5 MB de PSS cada). As activities e receivers deles continuam desligados.
- **Botões do controle:** Início, Entrada/Fonte, volume, Voltar e o botão de configurações continuaram
  funcionando depois de cada lote. Os botões EVO, Kinopoisk e Gaming Bar não foram pressionados neste
  aparelho (o dono não usa nenhum deles); espere que não façam nada, já que `com.haier.apps.evoSmart` contém o
  receptor da tecla EVO, `com.haier.apps` contém `KinopoiskActivity` e `com.haier.gamingbar` a Gaming Bar.
  `ru.haier.evo` traz um serviço de acessibilidade do botão Início, mas ele não estava ativado neste aparelho,
  então a tecla Início não dependia dele.
- **Na tela inicial original, os pacotes de recomendação carregam os ícones da barra superior.** Quando o lote
  de `com.google.android.tvrecommendations`, `com.mediatek.android.leanbacklauncher.partnercustomizer` e
  `com.google.android.partnersetup` foi aplicado, os ícones Entradas e Wi-Fi saíram da barra superior da tela
  inicial original, então esse lote foi desfeito enquanto a tela inicial original estava em uso; os três estão
  comentados na lista. A fileira patrocinada do RUTUBE e o canal promocional do Google Play foram desligados
  no próprio "Customize channels" da tela inicial original em vez disso.
- **A aba "Shop" é do próprio launcher original.** Desativar `com.google.android.videos` não a remove; ela só
  sai junto com `com.google.android.tvlauncher`.
- **Fechando o ADB:** as Opções do desenvolvedor não têm um interruptor separado de Depuração de rede; desligar
  a depuração USB foi o que fechou o ADB pela rede neste aparelho. Revogar as autorizações derruba a sessão
  ADB na hora, então faça isso por último e desligue a depuração USB com o controle; o
  `tools/adb-closed.py <tv ip>` então informou que estava fechado, também depois de um reinício.
- **Espera:** logo depois de desligado, o aparelho continua acessível na rede (Low Power Standby), e o
  protocolo de controle pelo celular (`com.google.android.tv.remote.service`) consegue ligá-lo de novo. Depois
  de algumas horas ele cai em uma espera mais profunda, em que o chip Wi-Fi responde apenas ARP; um magic
  packet Wake-on-LAN para o MAC do Wi-Fi traz a rede de volta em um segundo (a tela continua desligada),
  depois do que o protocolo do controle volta a funcionar. Por esse protocolo, este firmware obedece apenas
  `KEYCODE_POWER` para energia, não `KEYCODE_WAKEUP` nem `KEYCODE_SLEEP`.
- **`com.google.android.tungsten.setupwraith` é o dono da rede Wi-Fi salva** neste aparelho
  (`dumpsys wifi | grep -o 'cname=[^ ]*'`). Ele não reivindica a tela inicial aqui, mas não o desative.

## O launcher

`launcher/build-and-install.sh` instalou o launcher, confirmou-o como Início e então desativou
`com.google.android.tvlauncher`; a tela inicial mudou na hora e assim ficou depois de um reinício. Antes
disso, HOME era reivindicado apenas pelo launcher original e por
`com.android.tv.settings/.system.FallbackHome`.

As portas HDMI são `com.mediatek.tvinput/.hdmi.HDMIInputService/HW5` a `HW8` para HDMI 1 a 4. Para um
aparelho usado principalmente como monitor de computador, `boot_to_live_tv` com um alvo de entrada em
`launch_actions` abre essa porta depois de cada boot (o flash do gerenciador de fábrica vem depois, e a
entrada continua na frente):

```xml
<string-array name="dock_apps">
    <item>com.mediatek.wwtv.tvcenter</item>
    ...
</string-array>
<bool name="boot_to_live_tv">true</bool>
<string-array name="launch_actions">
    <item>com.mediatek.wwtv.tvcenter=input:com.mediatek.tvinput/.hdmi.HDMIInputService/HW6</item>
</string-array>
```

Remova `com.mediatek.wwtv.tvcenter` de `hidden_apps` quando ele estiver na dock; `app_labels` pode renomear o
bloco.

## Desfazer

`TV_HOST=<tv ip> tools/restore.sh examples/haier-s4-50/debloat.txt com.google.android.tvlauncher`
