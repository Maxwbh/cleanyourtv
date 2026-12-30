> Tradução para o português do Brasil de [docs/devices/sharp-aquos-4t-c70cn1.md](../../devices/sharp-aquos-4t-c70cn1.md). Em caso de divergência, prevalece a página em inglês.

# Sharp AQUOS 4T-C70CN1 / AQUOS-TVJ19 (tcmeruj, Android TV 10, Japão): a TV ao vivo é um app da própria Sharp

Nota observada pelo proprietário sobre uma AQUOS de 70 polegadas do mercado japonês que roda a plataforma
MediaTek da própria Sharp (`jp.co.sharp.av.*`, `tcmeruj`), não as placas CVTE das listas AQUOS do Reino
Unido/UE em `examples/` (`sharp-aquos-tve19c` é `sindang`, `sharp-2k-eu` é `martin` — de novo placas de
fabricantes diferentes). Ela roda este launcher (tela inicial) como Início, então a primeira coisa que vale a
pena anotar é a chave que faz o menu Entradas cumprir seu papel aqui: o app de sintonizador desta TV é
`jp.co.sharp.av.android.aquostvapp`, e o `live_tv_package` padrão do repositório
(`com.mediatek.wwtv.tvcenter`) nomeia um app que este firmware não traz.

Esta **não é uma lista de debloat** nem uma lista testada de qualquer tipo. Pacotes foram desativados nesta
unidade, mas não pelo processo que o [fluxo de trabalho de lista de TV](../workflows/tv-list.md) pede, então
nada abaixo é oferecido como lista.

**Procedência do bloco de identidade.** A TV não respondeu nesta passagem: `adb connect` para o endereço dela
na rede local expirou, o ping perdeu 100 % de dois pacotes, e 5555, 6466 e 6467 voltaram filtradas, então ela
é descrita aqui como estando em espera — uma inferência a partir desses três resultados, não uma leitura do
painel. Ela não foi acordada e nenhum comando foi executado nela. Os valores de build e propriedades abaixo
vêm de um despejo completo de `getprop` feito nesta mesma unidade por ADB em **2026-10-30 21:55 JST**,
guardado com o registro de mudanças do proprietário; eles não foram relidos em 2026-11-01. Tudo o que
precisava da tela ou de um shell ao vivo naquele dia está listado em [o que não foi testado](#o-que-não-foi-testado)
em vez de ser adivinhado.

| Campo | Valor observado |
|---|---|
| Modelo comercial / modelo Android | `4T-C70CN1` (registro de mudanças do proprietário) / `ro.product.model=AQUOS-TVJ19` |
| Device / nome / placa do produto | `tcmeruj` / `tcmeruj` / `balto`, `ro.board.platform=mt5893` (MediaTek MT5598) |
| Android / API | `10` / `29` |
| Build | `ro.build.display.id=55200Q QTG3.210505.001`, compilada em `Tue Jul 25 02:30:49 JST 2023` |
| Fingerprint | `SHARP/tcmeruj/tcmeruj:10/QTG3.210505.001/20230725:user/release-keys` (user, release-keys) |
| Características | `nosdcard,tv` — a build não declara slot de cartão SD; isso não diz nada sobre armazenamento USB |
| ABI de aplicativos | apenas `armeabi-v7a` (`abilist32=armeabi-v7a,armeabi`, `abilist64` vazio): sideloads precisam ser de 32 bits |
| RAM | `MemTotal: 3027948 kB` (cerca de 2,9 GB), `MemAvailable: 893844 kB` na captura |
| `/data` | `/dev/block/mmcblk0p37` 9,080,192 KB, 89 % usado antes das mudanças do proprietário |
| Densidade / framebuffer | `ro.sf.lcd_density=320`; capturas desta TV são 1920×1080 |
| Pacotes | 176 na captura (`pm list packages`), 52 deles `jp.co.sharp.*` |
| ADB | `service.adb.tcp.port=5555`, `ro.adb.secure=1` (autorizado por chave, não aberto) |

```text
# adb shell getprop (full dump), 2026-10-30 21:55 JST
[ro.product.model]: [AQUOS-TVJ19]
[ro.product.device]: [tcmeruj]
[ro.product.brand]: [SHARP]
[ro.build.version.release]: [10]
[ro.build.version.sdk]: [29]
[ro.build.display.id]: [55200Q QTG3.210505.001]
[ro.build.fingerprint]: [SHARP/tcmeruj/tcmeruj:10/QTG3.210505.001/20230725:user/release-keys]
[ro.build.characteristics]: [nosdcard,tv]
[ro.product.cpu.abilist]: [armeabi-v7a,armeabi]
[ro.product.cpu.abilist64]: []
[service.adb.tcp.port]: [5555]
[ro.adb.secure]: [1]
```

`abilist64` está vazio: o espaço de usuário é só de 32 bits, então um APK precisa trazer `armeabi-v7a` ou ser
universal. Essa não é a única coisa que decide uma instalação — densidade, `minSdk` e uma assinatura
compatível também decidem.

## O sintonizador é o app da Sharp, e `live_tv_package` precisa dizer isso

O padrão do launcher nomeia o TV center da MediaTek:

```xml
<!-- launcher/app/src/main/res/values/config.xml, this repository -->
<string name="live_tv_package" translatable="false">com.mediatek.wwtv.tvcenter</string>
```

Esse pacote **não está instalado nesta TV**. A captura de `pm list packages` de 2026-10-30 lista as peças da
MediaTek que este firmware mantém — `com.mediatek.tvinput`, `com.mediatek.tunerservice`,
`com.mediatek.wwtv.mediaplayer`, `com.mediatek.tvinputservice.arbitratorservice` — e nenhum
`com.mediatek.wwtv.tvcenter`. O app de sintonizador é da Sharp:

```text
# these ten lines, in this order, out of 176: `pm list packages` on this set, 2026-10-30
package:jp.co.sharp.av.android.uhdtvinputtif
package:com.mediatek.tvinput
package:jp.co.sharp.av.android.aquostvapp
package:com.mediatek.backgrounddetection
package:com.mediatek.wwtv.mediaplayer
package:com.mediatek.tunerservice
package:com.mediatek.tvinputservice.arbitratorservice
package:com.mediatek.network
package:com.mediatek.tv.agent
package:jp.co.sharp.av.android.dtvinputtif
```

`dtvinputtif` e `uhdtvinputtif` são os provedores do framework de entradas de TV por trás das fileiras dos
sintonizadores terrestre e 4K — uma inferência a partir dos nomes dos pacotes, já que `dumpsys tv_input`
nunca foi executado nesta TV — e `aquostvapp` é o app que a fileira TV ao vivo abre.
A build desta unidade define a chave como ele (o checkout a partir do qual o APK desta TV foi compilado):

```xml
<!-- the owner's build checkout, 2026-10-30 -->
<string name="live_tv_package" translatable="false">jp.co.sharp.av.android.aquostvapp</string>
```

A mesma chave é definida no aparelho irmão [4T-C43DL1](../../../examples/sharp-4t-c43dl1/debloat.txt)
(`AQUOS-TVJ21-2`, Android TV 11), da mesma plataforma Sharp, cuja lista de debloat registra que o menu
Entradas então "lists HDMI 1-4 and 入力5 through the TV input framework and switches without extra config".

`live_tv_package` também é uma chave de tema: um `config.json` enviado com `tools/theme.sh` se sobrepõe ao
`config.xml`, então um tema escrito para outra família e que carregue o padrão da MediaTek vence o valor da
própria build e tira a fileira TV ao vivo de novo. Vale a pena conferir em qualquer tema enviado a uma TV
Sharp, já que nada na tela informa a substituição.

**O que o padrão custa.** `liveTvIntent()` é o único caminho para a fileira TV ao vivo, e começa com o nome
do pacote:

```java
// launcher/app/src/main/java/com/gathin/tvhome/MainActivity.java
private Intent liveTvIntent() {
    if (liveTvPkg.isEmpty()) return null;
    Intent i = getPackageManager().getLeanbackLaunchIntentForPackage(liveTvPkg);
    if (i != null || liveTvAction.isEmpty()) return i;
    Intent byAction = new Intent(liveTvAction).setPackage(liveTvPkg);
    return getPackageManager().resolveActivity(byAction, 0) != null ? byAction : null;
}
```

Com um pacote que não está instalado, os dois ramos retornam null, então o menu Entradas simplesmente não tem
fileira TV ao vivo. A pílula Entradas continua visível quando `liveTvIntent() != null`, quando
`sourcePanelService` está definido, quando a lista de fontes da Coocaa não está vazia ou quando qualquer
entrada passthrough não oculta volta do `TvInputManager` (`updateInputsButton()` em `MainActivity.java`);
`live_tv_action` não é uma condição de visibilidade, e esta TV tem portas HDMI, então a falha é silenciosa:
um menu Entradas que abre com as portas HDMI que encontra e a antena configurada, sem o sintonizador. Esse
estado degradado **não** foi visto nesta unidade; a chave já estava corrigida quando o launcher foi compilado
para ela.
Uma TV cujo app de sintonizador também não declara uma entrada `LEANBACK_LAUNCHER` precisa ainda de
`live_tv_action`, como mostra a nota da [Changhong 58D4P](changhong-58d4p.md); se o `aquostvapp` declara uma
não foi conferido aqui, porque a chave funciona e a chamada de resolução não foi executada contra a TV.

## ADB de rede

Esta build define `service.adb.tcp.port=5555` (`ro.adb.secure=1`, então um computador novo precisa do OK na
tela); desligue a depuração de rede quando a sessão terminar.

## Entradas e a lista de fontes

A saída de `dumpsys tv_input` / `cmd tv_input` **não foi capturada** nesta unidade, então esta nota não
publica uma lista de fontes. O que o inventário de pacotes diz é que as entradas vêm dos provedores do
framework de entradas de TV acima (`dtvinputtif`, `uhdtvinputtif`, `com.mediatek.tvinput`), e não de um
serviço de painel de fontes do fabricante, e o launcher lê o `TvInputManager`, então uma TV com o
sintonizador corretamente nomeado não deveria precisar de nenhuma chave `source_panel_*` — plausível para
esta família, não medido nesta TV. O comando para resolver a lista é:

```text
$ adb shell dumpsys tv_input
```

Uma consequência que vale a pena saber antes de testar: a pílula Entradas é ocultada por completo quando a
lista estaria vazia (`updateInputsButton()`), então "sem botão Entradas" em uma TV Sharp é na maioria das
vezes um `live_tv_package` errado sem nenhuma fonte HDMI como alternativa; `show_inputs_pill=false` oculta a
pílula no mesmo lugar e parece idêntico (a primeira verificação em `updateInputsButton()`, padrão `true` em
`show_inputs_pill` no `config.xml`, e personalizável por tema através de `Config.java`), então confira essa
chave antes de culpar o sintonizador.

## Cartões de módulo e o aviso de cartão

Nada sobre cartões de módulo foi observado nesta TV nesta passagem; o mecanismo é do repositório, não da
Sharp. Com `module_cards` ativado (o padrão), um app que declara um meta-data `com.gathin.tvhome.card` em uma
atividade que também carrega um filtro `MAIN` + `DOCK_CARD` é oferecido **uma vez** como cartão, e o
proprietário responde Mostrar cartão ou Manter oculto na TV; um Manter oculto é lembrado. A decisão é vinculada a pacote +
digest do signatário + rótulo normalizado (`Cards.java:312`-`:317`, [`card.md`](../specs/card.md),
"Launcher behaviour" itens 3-5), então ela sobrevive a uma atualização que não muda nenhum deles, e o mesmo
cartão pergunta de novo quando o signatário ou o rótulo muda. A categoria `DOCK_CARD` é o que a descoberta
consulta, então um cartão sem ela nunca é visto (`card.md:24`). Os nomes reservados — os nomes de interface
do próprio launcher e os nomes de entrada `HDMI*` e `AV` — são impostos sobre o **rótulo**, não sobre a
legenda (`Cards.java:325`); as legendas são verificadas apenas quanto a comprimento, caracteres, referências
de recursos e as palavras `verified`/`official` (`Cards.java:452`-`:459`), e `logcat -s TvHomeCards` imprime
uma linha por rejeição. O contrato é o [`docs/specs/card.md`](../specs/card.md) e a versão curta é o
[`docs/modules.md`](../modules.md).

## O que não foi testado

- **O shell ao vivo em 2026-11-01.** A TV estava em espera; `adb connect` expirou e ela não foi acordada.
  Todo valor de estado atual nesta nota (contagens de pacotes, conjunto desativado, armazenamento, IP) pode
  ter mudado desde a captura de 2026-10-30.
- **A lista de Entradas, a abertura da TV ao vivo e 入力切替.** `dumpsys tv_input` não foi capturado e o menu
  Entradas não foi aberto para esta nota, então a correspondência entre os provedores de sintonizador e as
  fileiras que o espectador vê não está escrita aqui.
- **O controle remoto físico.** Nenhuma tecla foi levantada, então esta nota não afirma nada sobre quais
  teclas podem ou não ser remapeadas pelo mapeamento `app_keys` do launcher. As teclas próprias da Sharp
  (入力切替, 番組表, データ, ネット動画, 録画リスト) são as com que um remapeamento teria de disputar; o
  levantamento de códigos de tecla que responderia a isso estava previsto para 2026-10-31 e o resultado não
  está registrado em nenhum lugar que esta nota possa citar.
- **Qualquer lista de debloat e os pacotes desativados.** O conjunto desativado não foi lido em 2026-11-01,
  portanto não é reproduzido aqui; publicar um conjunto que nunca foi conferido de novo após reiniciar é o
  que o fluxo de trabalho deste repositório existe para evitar.
- **Se o ADB sobrevive a um boot a frio**, voz/Assistant, transmissão, HDMI-CEC, o sintonizador 4K, gravação
  e HDR. A transmissão já está ausente nesta unidade na origem, então nada aqui deve ser lido como afirmação
  sobre o Cast neste modelo.

O número de série, o endereço MAC e o endereço de rede local da TV foram omitidos de propósito; o endereço de
rede local acima é `<tv ip>` porque foi renumerado pelo menos uma vez desde o primeiro acesso à TV.
