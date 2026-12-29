> Tradução para o português do Brasil de [docs/devices/philips-50puf7099-t3.md](../../devices/philips-50puf7099-t3.md). Em caso de divergência, prevalece a página em inglês.

# Philips 50PUF7099/T3 (TPV EBONY_V560, Hisilicon, China): debloat e passagem do Início da BestV

Relato de proprietário sobre um Philips 50PUF7099/T3 do mercado chinês. A lista de debloat desta unidade fica em
[`examples/philips-50puf7099-t3/debloat.txt`](../../../examples/philips-50puf7099-t3/debloat.txt).

É uma imagem chinesa, não a plataforma TP Vision `org.droidtv` que as outras listas Philips deste repositório
cobrem (`examples/philips-50pus8517`, `examples/philips-tpm191e`, `examples/philips-55pus7503`) e
também não a placa TPV `PH0M_EA_T32` (`examples/philips-50pud7406`). Três famílias de pacotes ficam
lado a lado aqui: `tv.fun.*` (BestV / 百视通), `com.newtv.*` mais
`tv.newtv.loginservice` (a plataforma de IPTV NewTV) e `com.tpv.*` (a própria placa). Não há `org.droidtv.xtv`.

## Firmware observado

| Campo | Valor observado |
|---|---|
| `ro.product.model` | `V560V2_CPFC1_0` |
| `ro.product.device` | `EBONY_V560` |
| `ro.product.manufacturer` | `TPV` (fabricado pela TPV, plataforma Hisilicon) |
| Android / SDK | `9` / `28` |
| `ro.build.display.id` | `PPR1.180610.011 release-keys` |
| RAM | 2 GB (2.027.292 kB no total) |
| Armazenamento | 25 GB em `/data`, 7,6 GB usados |
| `ro.adb.secure` | `0` — a porta 5555 entrega um shell sem pedido de pareamento |
| `service.adb.tcp.port` | `5555` |
| Serviços do Google | nenhum: nenhum pacote `com.google.*` está instalado |
| Home original | `com.bestv.ott/.home.HomeActivity` (BestV / 百视通), mais `com.android.settings/.FallbackHome` com prioridade -1000 |
| TV ao vivo / entradas | `com.tpv.tvinput` — o único `TvInputService` do aparelho |
| Proteção de tela | nenhuma: `screensaver_components` apontava para `com.google.android.deskclock`, que não está instalado |

## O launcher original não está em KNOWN_STOCK_LAUNCHERS

`com.bestv.ott` não está na lista `KNOWN_STOCK_LAUNCHERS` do repositório, então `launcher/build-and-install.sh`
precisa que ele seja nomeado explicitamente; caso contrário, recusa a lista e não muda nada na TV:

```bash
STOCK_LAUNCHER=com.bestv.ott TV_HOST=<tv ip> launcher/build-and-install.sh
```

`tools/restore.sh` o recebe do mesmo jeito, como segundo argumento.

## Não desative os atualizadores sem ler isto

Três pacotes no aparelho têm `INSTALL_PACKAGES`: `tv.fun.tvupgrade`, `tv.fun.appstore` e
`com.tpv.xmic.ota`. `tv.fun.tvupgrade` é o `installerPackageName` do próprio `com.bestv.ott`, então,
enquanto ele existir, pode trazer o launcher da BestV de volta e apagar toda a lista de debloat.

A lista compartilhada desativa um dos três, `tv.fun.appstore`, e deixa os dois atualizadores de firmware
comentados, porque uma lista aqui mantém as atualizações de firmware ligadas: como vem, `tv.fun.tvupgrade` continua
ativado e, enquanto existir, o aparelho pode restaurar o próprio launcher por cima da tela inicial do CleanYourTV.
O aparelho testado tinha os dois desligados — descomente `tv.fun.tvupgrade` e `com.tpv.xmic.ota` na
lista para fazer o mesmo. **O preço é o OTA do sistema**: a partir daí, as atualizações de firmware precisam ser instaladas por sideload
manualmente, o que também fecha a reinstalação automática do launcher da BestV.

## A proteção de tela precisou ser apontada para algum lugar

Este aparelho veio **sem nenhuma proteção de tela**. `screensaver_components` apontava para
`com.google.android.deskclock/com.android.deskclock.Screensaver`, esse pacote não está instalado, e

```sh
pm query-services -a android.service.dreams.DreamService
```

responde `No services found`. Depois de instalar o launcher, aponte para o relógio do próprio launcher:

```sh
settings put secure screensaver_components com.gathin.tvhome/.ClockDream
settings put secure screensaver_default_component com.gathin.tvhome/.ClockDream
```

## `org.droidtv.usagelogger` e a proteção TV_INPUT_HARDWARE

`tools/disable.sh` pula qualquer pacote listado que peça `android.permission.TV_INPUT_HARDWARE`,
porque essa permissão geralmente marca a camada de software por baixo das entradas HDMI, AV e de sintonizador
(#321). `org.droidtv.usagelogger` é um falso positivo neste aparelho: ele pede a permissão, mas
não controla nenhuma entrada. O que resolve a questão é quais pacotes de fato atendem o serviço de entrada:

```sh
pm query-services --components -a android.media.tv.TvInputService
```

que lista apenas os seis serviços do `com.tpv.tvinput` (sintonizador, HDMI, VGA, composto, componente, SCART)
e não o usagelogger. Desativá-lo exige `TVINPUT_ALLOW=1`. O mesmo que em `examples/cecotec-shandao`.

Dos pacotes que a lista aplica — 15 como vem, com os dois atualizadores de firmware comentados —
o usagelogger é o único que a proteção pega: os outros pacotes que mencionam a permissão a têm
como permissão *concedida*, não como permissão pedida.

## O que foi desativado

17 pacotes, em três grupos — os quatro que o proprietário escolheu tirar da tela inicial, os serviços em segundo
plano e os atualizadores. A lista aplica 15 deles: `tv.fun.tvupgrade` e
`com.tpv.xmic.ota` estão comentados nela, então quem rodar o arquivo do jeito que está mantém o
OTA do sistema, como diz a [seção acima](#não-desative-os-atualizadores-sem-ler-isto).

| Grupo | Pacotes |
| :--- | :--- |
| Transmissão, câmera, videochamada, casa inteligente | `com.tpv.asc.aiot` (智能连接), `com.hpplay.happyplay.aw` (乐播投屏), `org.droidtv.camera.cn` (相机), `com.tpv.asc.videocall.cn` (视频通话) |
| Telemetria, anúncios, serviços em segundo plano | `tv.fun.bugreporter`, `org.droidtv.usagelogger`, `com.tpv.asc.taadserver`, `com.tianci.ad`, `com.tpv.app.recommendation`, `com.funshion.publicity`, `tv.fun.master`, `tv.fun.ottsecurity`, `tv.newtv.loginservice` |
| Loja e atualizadores | `tv.fun.tvupgrade`\*, `tv.fun.appstore`, `tv.fun.sdkmanager`, `com.tpv.xmic.ota`\* |

\* Comentados na lista publicada. O aparelho testado também tinha os dois desligados, o que dá os 17 acima.

Os apps de conteúdo pré-instalados (芒果TV, 银河奇异果, QQ音乐, 欢视直播, 百视通, 酷开, 云视听小电视,
欢唱K歌, 云视听极光, NewTV音乐, NewTV体育, IPTV运营商点播), o assistente de voz, a transmissão do WeChat e o
Miracast são todos mantidos: o proprietário os usa.

## O que foi verificado

Aplicado com `tools/disable.sh`, depois a passagem para o launcher, depois um reinício:

- `pm list packages -d` leu exatamente os 17 pacotes listados acima — os 15 que a lista aplica,
  mais os dois atualizadores de firmware descomentados para esta sessão —, nada foi reativado pelo
  firmware, e nenhum outro pacote foi desativado por acidente.
- `cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME`
  responde `com.gathin.tvhome/.MainActivity`.
- `pm query-services --components -a android.media.tv.TvInputService` continua respondendo com os
  seis serviços do `com.tpv.tvinput`, e o menu de entradas continua abrindo e listando HDMI 1, HDMI 2,
  HDMI 3 e composto.
- `com.android.systemui` e `com.android.settings` estão rodando, e o logcat não mostra nenhuma
  `FATAL EXCEPTION` de nenhum dos dois.
- Os quatro ícones que o proprietário queria fora sumiram da tela inicial; os apps de conteúdo continuam
  nela.

## Limitações

- **Uma sessão, um reinício.** A lista não foi usada por dias, então esta nota é o
  registro do que foi verificado, não do que se sustentou com o tempo. `CONTRIBUTING.md` pede vários dias
  antes de uma lista ir para `examples/`; a lista está aqui para que possa ser revisada e corrigida.
- **Só foram usadas teclas injetadas** (`deviceId=-1`), nunca o controle físico. A tecla Início, a
  rolagem da lista de apps, a biblioteca de apps e a troca de tema não foram testadas com o controle real
  neste aparelho.
- **A imagem HDMI física não foi verificada.** O menu de entradas lista as fontes e o serviço de entrada
  responde, mas nenhum cabo foi conectado e nenhuma imagem foi vista.
- **Espera e despertar não foram testados.** Não se sabe se o aparelho volta para o launcher depois de uma longa
  espera.
- O launcher instalado é o build do próprio repositório, `com.gathin.tvhome` versão 3.0 (versionCode 9).
  Ele foi compilado a partir de um clone deste repositório, onde o `minSdk` é o literal 26 em
  `launcher/app/build.gradle`. O build lê três propriedades do projeto - `launcherApplicationId`,
  `bootListing` e `launcherProcessName`
  ([a página do launcher](../launcher.md#compile-você-mesmo)) - e nenhuma delas reduz o `minSdk`, então
  `-PlauncherMinSdk` não é uma flag que este repositório atenda. Um aparelho abaixo do Android 8 precisa de um fork que compile
  para menos - [`xiaomi-mitv4-ansm0.md`](xiaomi-mitv4-ansm0.md) mantém um em 23 para a unidade com Android 6.
- Só uma unidade e um build. Nada aqui diz que outro `EBONY_V560` se comporta igual.

## Como voltar atrás

```sh
TV_HOST=<tv ip> tools/restore.sh examples/philips-50puf7099-t3/debloat.txt com.bestv.ott
```

Reativa os 15 pacotes que a lista aplica. Os dois atualizadores de firmware estão comentados nela, então ela
nunca os desativou: se você os descomentou como o aparelho testado, ative-os manualmente. O Início então
precisa ser apontado de volta para o launcher original:

```sh
cmd package set-home-activity --user 0 com.bestv.ott/.home.HomeActivity
```

e a proteção de tela restaurada para o que o firmware tinha (aqui: nada — o aparelho veio sem
nenhuma).

## ADB

`ro.adb.secure=0` significa que a porta 5555 entrega um shell a qualquer aparelho da rede, sem pedido algum.
Desligue o ADB de rede no aparelho quando o trabalho terminar.
