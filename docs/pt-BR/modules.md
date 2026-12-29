> Tradução para o português do Brasil de [docs/modules.md](../modules.md). Em caso de divergência, prevalece a página em inglês.

# Como criar um módulo

Um módulo é um app comum de Android TV que declara um cartão para este launcher. Seu repositório, sua
licença, sua chave de assinatura, lançado como APK onde você quiser, por exemplo na página de Releases do seu
GitHub com o SHA-256. O dono da TV faz o sideload dele como de qualquer outro app. O launcher encontra o
cartão e pergunta ao dono uma única vez; se a resposta for Show (Mostrar), seu app passa a aparecer como
cartão dali em diante: seu nome, uma legenda opcional e a sua cor no brilho ambiente, colocado antes da grade
em ordem alfabética.

O contrato é [`docs/specs/card.md`](../specs/card.md). Esta página é a versão curta.

## 1. Declare o cartão

Na activity que já tem o filtro `LEANBACK_LAUNCHER`, adicione um segundo filtro e uma entrada
`meta-data`:

```xml
<activity android:name=".LibraryActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
    </intent-filter>
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="com.gathin.tvhome.category.DOCK_CARD" />
    </intent-filter>
    <meta-data android:name="com.gathin.tvhome.card" android:resource="@xml/module_card" />
</activity>
```

Depois crie `res/xml/module_card.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<card spec="1" label="Retro" caption="NES games" accent="#E8A33D" />
```

- `label`: de 1 a 24 caracteres, letras, dígitos, espaço e `. & + ' -`, sem espaço em nenhuma das pontas e
  com pelo menos uma letra ou dígito. Seja breve; é o
  nome no bloco e na prateleira de cima. Palavras como "verified" ou "official", os nomes da própria interface
  do launcher e nomes de entradas como HDMI são recusados, e também é recusado um cartão novo cujo label (ou
  cujo nome de app) seja o nome de outro app instalado na TV (a lista completa está na especificação). Mudar
  o label em uma atualização faz o dono decidir de novo, então escolha uma vez só.
- `caption`: opcional, até 32 caracteres do mesmo conjunto de `label` — letras, dígitos, espaço e
  `. & + ' -`, então uma `/`, uma vírgula ou dois-pontos não são lidos. Um caractere fora do conjunto descarta o
  cartão inteiro, em vez de mostrá-lo sem a legenda (`logcat -s TvHomeCards` diz `caption has
  characters outside A-Z a-z 0-9 space . & + ' -`), e um espaço em qualquer das pontas também (`caption starts
  or ends with a space`), regra que o label também segue. As
  palavras de endosso recusadas nos labels também são recusadas aqui. A
  linha do nome embaixo do bloco é uma linha só; label e legenda juntos mostram cerca de 26 caracteres em uma
  grade de 4 colunas, então limite a legenda a poucas palavras. `tests/test_addon_module_cards.py` cobra essas
  regras de todos os cartões em `addons/`.
- `accent`: `#RRGGBB` opcional, a cor do brilho atrás do cartão enquanto ele está em foco no dock.
- Escreva os valores como texto literal. Referências `@string` não são resolvidas na spec 1.

O cartão precisa ficar na mesma activity do seu filtro `LEANBACK_LAUNCHER`, e essa activity precisa
estar exportada e ativada. Caso contrário, o cartão é descartado.

## 2. Mantenha leve

O launcher é voltado para TVs com 1 GB de RAM, e os donos confiam no que colocam na tela inicial.

- Nenhum serviço em segundo plano, a menos que o recurso precise de um; nesse caso, diga isso no seu README.
- Nenhuma telemetria sem consentimento prévio (opt-in). Nenhum anúncio.
- Não inclua conteúdo que você não tem o direito de redistribuir.
- Use sua própria arte. Não use logotipos de outras empresas como banner ou ícone.
- Descreva no seu README todas as permissões que você pede.

## 3. Teste em uma TV

Instale via ADB, aperte Home, e a pergunta aparece:

```bash
adb install -r app/build/outputs/apk/release/app-release.apk
adb shell input keyevent KEYCODE_HOME
```

(O `tools/tv.py` deste repositório funciona onde o binário `adb` é bloqueado; veja o README.)

Verificações úteis:

```bash
# O filtro do cartão e o meta-data foram parar na activity certa?
adb shell pm dump io.github.udhaykumarbala.retro | grep -B2 -A6 DOCK_CARD

# Por que um cartão foi rejeitado? Uma linha por motivo.
adb logcat -s TvHomeCards
```

Depois: responda Keep hidden (Manter oculto) e confira se o app mantém o bloco comum; segure OK em Settings
(Configurações), abra a lista Module cards (Cartões de módulo), mude para Shown (Visível) e confira se o cartão
toma o lugar do bloco; aperte OK no cartão e confira se o seu app abre; desinstale e confira se o cartão sumiu.
Tire uma captura de tela do cartão em foco na grade para o seu README.

## 4. Lance e guarde sua chave

A resposta do dono fica vinculada ao seu certificado de assinatura. Publique o digest do certificado em cada
versão, para que as pessoas possam conferir o que instalam:

```bash
apksigner verify -print-certs app-release.apk | grep 'SHA-256'
```

(O `apksigner` aceita as opções tanto com um traço quanto com dois.)

A linha "Signer #1 certificate SHA-256 digest" é o que o launcher calcula na TV. Assine todas as
atualizações com a mesma chave: uma chave diferente faz cada TV perguntar de novo, e o cartão fica oculto
até o dono responder. Assine com um único certificado; o launcher rejeita APKs com vários assinantes.
Mantenha o keystore fora do seu repositório.

Publique também o SHA-256 do próprio APK ao lado dele.

## Módulo de referência

O Retro, uma biblioteca de NES para a TV, declara um cartão exatamente como acima:
<https://github.com/udhaykumarbala/tv-vibehack-retro>.

Um launcher que queira as fileiras de Continue watching (Continuar assistindo) de outros apps pode lê-las, veja
[`docs/watch-next.md`](watch-next.md).

## O próximo jogo de cada time na tela inicial (game_day)

Um app pode entregar à tela inicial uma lista curta de próximos eventos, que o launcher mostra no lugar do painel
da F1, embaixo do relógio, e vai alternando, com o fim de semana de F1 do tema como mais uma vez no rodízio. O
launcher só lê; ele nunca escreve no app e nunca acessa a internet, então quem busca os dados é o app. O dono
habilita o recurso informando o pacote do app na chave `game_day` (`config.xml` ou um tema); não há pergunta de
cartão para isso.

1. Informe um content provider somente leitura em um `meta-data` na sua `<application>`:

   ```xml
   <meta-data android:name="com.gathin.tvhome.games" android:value="com.example.games" />
   <provider android:name=".GamesProvider" android:authorities="com.example.games" android:exported="true" />
   ```

   O provider precisa pertencer ao pacote que o dono informou; o launcher ignora uma authority que seja de outro app.
2. Responda a uma consulta em `content://<authority>/turns` com estas colunas, uma linha por vez no rodízio,
   ordenadas pelo início:

   | Coluna | Tipo | O que é |
   |---|---|---|
   | `top_line` | text | A linha pequena de cima, por exemplo "Minnesota Wild at Dallas Stars". Linhas sem ela são puladas. |
   | `word` | text | A palavra antes da contagem regressiva: "Puck drop" mostra "Puck drop in 2h 18m". Vazia, mostra só a contagem. |
   | `start_ms`, `end_ms` | integer | Milissegundos desde a época (epoch). O início aparece embaixo da linha de cima como dia e hora, na ordem de data do relógio e em 12 ou 24 horas. Entre os dois, o painel diz "Live now"; depois de `end_ms` a linha é descartada. |
   | `colour` | integer | ARGB da barra curta. |
   | `calendar` | text | De onde veio a linha; não é mostrado. |
   | `turn_seconds` | integer | Segundos por vez no rodízio, de 10 a 120; qualquer outro valor significa 30. Lido da primeira linha. |

   Um cursor vazio oculta o painel. Limite-se ao que a tela inicial já mostra de qualquer forma: o provider é
   exportado sem permissão, então não deve conter links, contas nem outros dados privados.
3. Chame `notifyChange` nessa URI quando as linhas mudarem. O launcher consulta quando a tela inicial volta, quando
   se aperta Home já na tela inicial, logo depois que uma linha termina e a cada mudança, e só observa enquanto a
   tela inicial está visível.

O complemento [Game Day](../../addons/README.md) implementa isso a partir de links de calendário que a pessoa adiciona.
