> Tradução para o português do Brasil de [examples/haier-hra962x2/README.md](../../../../examples/haier-hra962x2/README.md). Em caso de divergência, prevalece a página em inglês.

# Haier HRA962X2 (HRA962X2_2G_ALI6G_A)

Um aparelho Haier do mercado chinês na pilha Aliyun YunOS (placa Ali6G), Android 9, 2 GB de RAM,
firmware PPR1.180610.011.20220314. A tela Início original é o launcher da Youku; a lista de debloat
desativa 38 pacotes: serviços de anúncios e telemetria do YunOS, a pilha de voz Aligenie, receptores
AirPlay e Miracast, os apps IoT Haier U+ e conteúdo pré-instalado; as linhas da tela Início da Youku ficam
comentadas até a sua build do launcher responder à intent de Home do firmware (abaixo). O relatório completo
de adaptação está em
[docs/devices/haier-hra962x2-ali6g-cn.md](../../devices/haier-hra962x2-ali6g-cn.md).

## Leia isto antes de instalar o launcher

**Este firmware intercepta a tecla Início do controle.** `YunOSTVPolicy` (no system server)
não envia o broadcast HOME padrão; ele lê `settings system currenthome` e inicia o app daquele
modo diretamente, enviando `yunostv_homeshell://start_home` para o modo 3 (a tela Início da
Youku). Por isso, uma execução padrão de `launcher/build-and-install.sh` instala e assume a tela Início sem
problemas, mas a tecla Início do controle passa a não fazer nada, porque nenhum launcher instalado responde
a essa URI.

Os valores de modo neste aparelho: 1 e 4 `com.yunos.tv.homeshell`, 2 uma tela Início infantil, 3 a tela Início da
Youku, 5 uma tela Início educacional (não instalada). Mantenha a configuração em 3.

A saída, neste firmware, é um intent filter para essa URI na `MainActivity` do
launcher:

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="yunostv_homeshell" android:host="start_home" />
</intent-filter>
```

Isso é uma mudança no código-fonte de `launcher/app/src/main/AndroidManifest.xml`, então não é entregue
aqui: compile o launcher a partir de um checkout com esse filtro adicionado, e a tecla Início o abre.
`cmd package set-home-activity` sozinho não ajuda: ele informa `Success` enquanto
`resolve-activity` ainda nomeia o app de provisionamento da Haier, e só um launcher iniciado explicitamente
mantém a Home.

## Outras coisas que este aparelho faz

- **A tela ociosa é um anúncio.** A proteção de tela do YunOS (`com.android.dreams.phototable`,
  "Yun Huabao") alterna imagens patrocinadas sem nenhuma opção nos menus da TV para desligá-la.
  `settings put secure screensaver_enabled 0` a interrompe; a proteção de tela de relógio do próprio launcher
  (`home_idle_clock_minutes` em `config.xml` ou em um tema) a substitui.
- **Sideloads precisam de uma confirmação na TV.** Instalar um APK por ADB abre um
  `AliAlertDialog` de aviso "安全风险" (risco de segurança) que as teclas enviadas por ADB conseguem
  responder: o botão "continuar" fica um DPAD para cima do foco padrão. `pm install` também leva minutos
  neste aparelho e muitas vezes estoura o tempo da conexão ADB mesmo tendo sucesso - confira
  `dumpsys package <pkg> | grep lastUpdateTime` antes de tentar de novo.
- **O atualizador empurra apps pré-instalados.** Com `com.yunos.osupdate` ativado, ele instalou
  `com.haier.aitv` (um app de conteúdo Aligenie) por conta própria, e por isso a lista o desativa.
  Os apps que ele tinha empurrado nesta unidade (`com.haier.tv.hm`, `com.haier.haiertv.ims`,
  `com.haier.aitv`, `com.yunos.tv.bluray`) foram desativados primeiro e estão na lista.
- **Quase nada declara um ponto de entrada leanback.** Saído da caixa, só a Youku e a
  Home original respondem a `LEANBACK_LAUNCHER`, então uma nova tela Início aparece quase vazia: ative
  `app_library` e preencha `library_apps` em `launcher/app/src/main/res/values/config.xml` com os
  apps do próprio aparelho (`com.hrtvbic.usb.mm` é o player de mídia local, `com.xiaobaifile.tv`
  o gerenciador de arquivos) antes de compilar.
- **Sem sinal no boot.** Depois de um reinício o firmware abre a sobreposição "sem sinal" dele
  (`com.haier.tv.menusetting/.RootActivity`) sobre a última entrada; um aperto de Home vai para
  o launcher. Esse é o comportamento original, não um efeito colateral do debloat.

A dock com que este aparelho foi configurado está em `config.json` ao lado deste arquivo: o player de mídia
local e o gerenciador de arquivos, ambos instalados no aparelho.
