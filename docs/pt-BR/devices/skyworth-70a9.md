> Tradução para o português do Brasil de [docs/devices/skyworth-70a9.md](../../devices/skyworth-70a9.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 70A9 (Coocaa OS, Android 8) — dois firmwares, dois motivos diferentes para o `stock_home_redirect` nunca armar

Notas sobre o Skyworth 70A9 do mercado chinês. Ele vem com o Coocaa OS, então o Início original é
`com.tianci.movieplatform`, e a tecla Início e o fluxo de inicialização seguem
`persist.service.homepage.pkg` / `.cls` em vez da resolução de HOME do Android. Duas unidades com firmwares
diferentes falham no redirecionamento de Início do launcher (tela inicial) por motivos diferentes, e as duas
falhas são silenciosas. Fonte: [#1351](https://github.com/Gathin23/cleanyourtv/issues/1351),
que dá sequência à [#1339](https://github.com/Gathin23/cleanyourtv/issues/1339); o relato completo do segundo
firmware é o
[skyworth-70a9-cleanup](https://github.com/v2j4b68z5/skyworth-70a9-cleanup), de @v2j4b68z5.

Leia junto com elas [`examples/skyworth-7s60-a5`](../../../examples/skyworth-7s60-a5/README.md), a mesma
placa (`6A658B`) e string de build `022.008.220`, onde um shim de página inicial chega ao Início, e
[`docs/devices/coocaa-14k-8s61.md`](coocaa-14k-8s61.md), o membro mais antigo da família Coocaa, onde o
`pm disable-user` é recusado por completo. Nenhuma das unidades 70A9 tem pasta em `examples/`: os conjuntos
de debloat abaixo são medições dos proprietários e não passaram pelos testes deste repositório.

**Atualização, 2026-12-28:** esta nota foi escrita para a #1351 antes de o launcher conhecer as categorias do
Coocaa. Desde o [#4313](https://github.com/Gathin23/cleanyourtv/pull/4313) (incorporado em 2026-11-29, corrigindo a
#1351), o `HomeKeyService` procura o Início original em `CATEGORY_HOME`, `HOME.CC` e `HOME.CC_MAIN` e acrescenta a
atividade indicada por `persist.service.homepage.cls` quando `persist.service.homepage.pkg` é o pacote original
configurado. As duas primeiras camadas descritas abaixo em "Por que o redirecionamento não faz nada" são, portanto,
tratadas por um build atual; esse PR ainda não tinha uma execução de `logcat -s HomeKeyService` em um aparelho Coocaa,
então quem tem uma `7S70_A9` com um build atual é quem pode confirmar. A `7S86_A9` falha uma camada abaixo de
qualquer forma: nenhum serviço de acessibilidade se vincula nela, então o serviço não tem onde rodar.

## As duas unidades

`7S70_A9`:

| Campo | Valor |
| :--- | :--- |
| Modelo comercial | Skyworth 70A9, mercado interno chinês, painel de 70" |
| Modelo do sistema | `7S70_A9` |
| Placa / dispositivo | `6A658B` |
| SoC | MStar `m7221`, apenas `armeabi-v7a` |
| Android / SDK | 8.0.0 / 26, Coocaa OS 7.0 |
| Build | `021.008.180` / `OPR5.170623.014`, dev-keys, de 2021-08-18 |
| RAM | 1.8 GB |
| Início original | `com.tianci.movieplatform/com.coocaa.homepage.vast.HomePageActivity` |

`7S86_A9`:

| Campo | Valor |
| :--- | :--- |
| Modelo comercial | Skyworth 70A9, mercado interno chinês |
| `ro.product.model` | `7S85_A9` |
| Produto / placa | `full_sky848_7s86_A9` / `6A658B` |
| SoC | MStar `sky848` (família `m7221`), apenas `armeabi-v7a` |
| Android / SDK | 8.0.0 / 26 |
| Build | `022.008.220` |
| RAM | 1.85 GiB utilizáveis (`MemTotal: 1938832 kB`) |
| Início original | `com.tianci.movieplatform/com.coocaa.homepage.vast.HomePageActivity` |

## Por que o redirecionamento não faz nada, em nenhum dos firmwares

Medido em novembro de 2026, antes do #4313; a atualização no início diz o que um build atual faz.

Três camadas, e nenhuma delas registra nada em log:

- **O Início original não declara `android.intent.category.HOME`.** O `HomeKeyService` procura o launcher
  original por essa categoria, então a consulta volta vazia no Coocaa:

  ```
  $ adb shell dumpsys package com.tianci.movieplatform | grep -A4 'android.intent.action.MAIN'
    78d594a com.tianci.movieplatform/com.ccos.cooui.movieplatform.MainActivity filter a827301
      Category: "android.intent.category.HOME.CC"
      Category: "android.intent.category.HOME.CC_MAIN"
  ```

- **A atividade que o fluxo de inicialização de fato coloca na frente não é essa.** É a
  `com.coocaa.homepage.vast.HomePageActivity`, que não declara nenhuma categoria de Início e é indicada
  apenas em uma propriedade do sistema: `getprop persist.service.homepage.cls` a informa.
- **Um serviço que não encontrou Início original se desliga sem dizer nada.** `stockHome` continua vazio,
  então `onAccessibilityEvent` retorna cedo, `KEYCODE_HOME` é ignorado e a assinatura de estado de janela
  nunca é adicionada. A única evidência é a linha do `dumpsys accessibility`, cuja lista de eventos está
  vazia:

  ```
  services:{Service[label=Home button, ..., capabilities=8, eventTypes=, ...]}
                                                      ^^^^^^^^^^^ empty: the redirect is off
  ```

Três comandos respondem com qual desses casos um aparelho está lidando, antes de mudar qualquer coisa:
`dumpsys package com.tianci.movieplatform` (as categorias), `getprop persist.service.homepage.cls` (a
atividade de inicialização) e `dumpsys accessibility` (se o serviço armou).

## `7S70_A9`, build `021.008.180`: o Início funciona, com duas buscas corrigidas

O proprietário resolveu as três falhas silenciosas uma de cada vez. Além da busca acima, o lado da
inicialização também precisa de uma mudança: o `probeAtBoot` abre a `ProbeActivity` uma vez por inicialização,
esperando que a tela atrás dela volte e emita um evento de janela, mas aqui o Início original já está na
frente antes de o serviço se vincular e ele nunca troca de janela, então nada volta — apertar Início nele
também não ajuda, o firmware o mantém ali. A terceira falha era a lista de Inputs (veja a seção sobre o
provider abaixo).

O que foi executado no aparelho: as duas mudanças do lado do Início (pedir as três categorias, adicionar a
atividade indicada por `persist.service.homepage.cls` quando ela pertence ao pacote original e abrir o
launcher uma vez por inicialização em vez de depender da ida e volta da sonda). A tecla Início apertada nas
Configurações chegou ao launcher, e duas inicializações a frio chegaram a ele sem nada ser apertado, com o
launcher original **não** desativado, `persist.service.homepage.pkg` mantido no valor do próprio firmware e
sem root (`ro.debuggable=0`, `ro.secure=1`). A parte `CoocaaSources` foi escrita a partir das consultas ao
provider abaixo e compila, mas o proprietário não substituiu a instalação que funcionava só para reconferir
uma lista cujo conteúdo já tinha lido no provider. O patch em si está na
[#1351](https://github.com/Gathin23/cleanyourtv/issues/1351).

Duas coisas que custaram tempo a esse proprietário:

- **Teste a tecla Início a partir de um terceiro app.** Apertar Início com o Início original na frente não faz
  nada, e apertá-lo com o novo launcher na frente também não faz nada, porque é para esse launcher que a
  intent HOME já é resolvida. Os dois casos parecem “a configuração não fez nada”. Abra as Configurações
  primeiro, depois aperte Início e então leia `dumpsys window | grep mCurrentFocus`.
- **`setprop persist.service.homepage.pkg` / `.cls` funcionam em tempo de execução aqui**, mas o firmware os
  redefine a cada inicialização a partir de `/system/pcfg/7S70_A9/config/general_config.xml`
  (`DEFAULT_HOMEPAGE`), que é somente leitura — serve para uma verificação pontual, é inútil como correção
  permanente. É também por isso que a receita habitual de “editar `DEFAULT_HOMEPAGE`” dos tópicos sobre
  Coocaa não se aplica a esta placa.

Debloat nesta unidade: cinco pacotes, cada um testado com reinicialização, o Início original ainda é
renderizado normalmente após uma reinicialização completa.

```
com.tianci.ad
com.tianci.push
com.tianci.autoinstaller
com.coocaa.guide
com.coocaa.messageprovider
```

## `7S86_A9`, build `022.008.220`: nenhum serviço de acessibilidade chega a se vincular

Cada passo respondeu com sucesso e nada se vinculou:

```
$ settings get secure enabled_accessibility_services
com.coocaa.tvhome/com.gathin.tvhome.HomeKeyService
$ settings get secure accessibility_enabled
1
$ dumpsys accessibility
           services:{}]
$ dumpsys activity services com.coocaa.tvhome
ACTIVITY MANAGER SERVICES (dumpsys activity services)
  (nothing)
```

O componente em si está registrado (`dumpsys package com.coocaa.tvhome | grep HomeKeyService` responde com o
filtro dele), então o problema não é a declaração. Alternar `accessibility_enabled` 0 → 1, e abrir o launcher
antes para que o pacote não ficasse no estado parado, não mudou nada, nem nessa inicialização nem depois de
reiniciar com a configuração persistida. Sem nenhum serviço conectado, nem o assistente de teclas nem o
redirecionamento conseguem rodar: é a falha acima, uma camada abaixo.

O mesmo firmware recusa também os outros caminhos:

- **`persist.service.model.*` é apagado na inicialização aqui.** As duas propriedades foram gravadas, a TV foi
  reiniciada, e `getprop persist.service.model.pkg` não respondeu nada, enquanto
  `persist.service.homepage.pkg` tinha sido reescrito para o Início original. O 7S77_G650P da
  [#1938](https://github.com/Gathin23/cleanyourtv/issues/1938) mantém essa propriedade; este build não.
- **O Início da inicialização está fixo em uma partição somente leitura.**
  `/system/pcfg/7S86_A9/config/general_config.xml` traz `DEFAULT_HOMEPAGE` para o Início original, junto de
  `NEW_BOOT_FLOW` e `BOOT_AD`.
  `settings put global SKY_SYSTEM_ENV_BOOT_START_HOME_PAGE` aceita o componente do launcher, está listada no
  `setting_config.xml` dessa pasta e sobrevive a uma reinicialização, mas o firmware a ignora, e
  `cmd package set-home-activity` imprime `Success` e não muda nada após reiniciar.
- **O `BOOT_COMPLETED` nunca chega a um receptor de terceiros**, então a parte de um shim de página inicial
  que vigia a inicialização não consegue rodar: o diretório de log do shim nunca foi criado. Observe que o
  [`examples/skyworth-7s60-a5`](../../../examples/skyworth-7s60-a5/README.md) relata a mesma placa e string de
  build com um shim que chega ao Início, portanto duas unidades na `022.008.220` divergem aqui — leia os dois
  antes de presumir como um aparelho se comporta.

O que funciona nesta unidade:

- **Debloat**, 14 pacotes, verificado após reinicializações. `com.tianci.ad` volta em algumas inicializações,
  então desative-o de novo se ele reaparecer:

  ```
  com.tianci.ad
  com.tianci.push
  com.coocaa.sysreport
  com.tianci.autoinstaller
  com.baidu.oases
  com.coocaa.screensaver
  com.coocaa.os.thememanager
  com.coocaa.messageprovider
  com.coocaa.teampresent
  com.coocaa.educate
  com.coocaa.lifeassistant
  com.coocaa.tvmanager
  com.skyworth.skymarket
  com.coocaa.guide
  ```

- **O vídeo de inicialização**: `setprop persist.sys.bootvideo.time 1`.
- **Início a partir de fora da TV**: uma máquina na rede local consulta periodicamente
  `dumpsys window | grep mCurrentFocus` e, enquanto o Início original está na frente, envia
  `am start -n com.coocaa.tvhome/com.gathin.tvhome.MainActivity`. O proprietário mediu o launcher aparecendo
  cerca de 25 s depois de ligar, e um app em uso nunca é interrompido, porque o vigia só dispara enquanto o
  Início original está na frente. Isso precisa de uma máquina na rede e não faz parte deste repositório; o
  relato acima traz os detalhes.

Notas de compilação do launcher para este aparelho: compile-o como `com.coocaa.tvhome`, porque o gerenciador
de memória do Coocaa força a parada de apps de terceiros pouco depois que saem da tela e poupa `com.coocaa.*`.
Ative `app_library` — quase nada aqui declara `LEANBACK_LAUNCHER`, então um Início recém-instalado era uma
grade de um único bloco e a dock recorria aos primeiros apps da grade — e defina `coocaa_sources` para o menu
Inputs, que é a lista de fontes do `com.skyworth.tv` descrita abaixo.

## Sideload

Uma instalação por ADB nesta família pode parar na caixa de diálogo de confirmação na tela da TV, do Coocaa
(a página mais recente [`7T634_P3H`](skyworth-7t634-p3h.md) descreve a caixa de diálogo). Deixá-la expirar ou
deixar a recusa selecionada responde `INSTALL_FAILED_USER_RESTRICTED`, o que é uma recusa, não uma instalação.

## O provider de fontes

O `CoocaaSources` consultava uma única authority, que não responde nada nestes aparelhos. A lista está na
authority do SDK ao lado dela, e uma projeção é obrigatória ali — sem ela não é retornado nenhum cursor, e é
por isso que parece que “o provider não tem dados” quando ele tem quatro linhas:

```
$ adb shell content query --uri content://com.skyworth.tv.provider/system/source_list \
    --projection sourceName:sourceIndex:displayName
No result found.
$ adb shell content query --uri content://com.skyworth.tv.sdk.provider/system/source_list
No result found.
$ adb shell content query --uri content://com.skyworth.tv.sdk.provider/system/source_list \
    --projection sourceName:sourceIndex:displayName:signalState
Row: 0 sourceName=VOD,  sourceIndex=-1, displayName=电视,              signalState=1
Row: 1 sourceName=AV,   sourceIndex=-1, displayName=视频,              signalState=1
Row: 2 sourceName=HDMI, sourceIndex=0,  displayName=STB,               signalState=0
Row: 3 sourceName=HDMI, sourceIndex=1,  displayName=4K HDMI2 2.0/ARC,  signalState=1
```

Três detalhes importam para quem lê: o launcher consulta a authority do SDK quando a comum não retorna nada
(adicionado para a #1351); `displayName` é dinâmico, não um rótulo da porta, já que a linha 2 mostrava
`4K HDMI1 2.0` antes de um receptor ser detectado e `STB` depois, portanto um nome em cache estará errado; e o
Coocaa numera o HDMI a partir de 0, enquanto as fontes sem índice próprio (`AV`, `VOD`) são `-1`, então
presumir 1/2 para HDMI 1/2 seleciona a porta errada. A troca de entrada nunca esteve quebrada, só a listagem:
o `METHOD_GOTO_SOURCE` recebe o nome e o índice e responde `ret=true`.

## Questões em aberto

- Se as correções de Início do `7S70_A9` valem em outras compilações do `7S70_A9`, e se as mesmas duas buscas
  bastam no firmware mais recente `7S86_A9`, onde o serviço nunca se vincula.
- O que decide se um build do Coocaa vincula algum serviço de acessibilidade — a configuração permanece e o
  componente está registrado, então a recusa está em algum ponto abaixo do `AccessibilityManagerService`.
- Por que duas unidades na `022.008.220` divergem quanto ao shim que vigia a inicialização.
