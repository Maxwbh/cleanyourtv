> Tradução para o português do Brasil de [CONTRIBUTING.md](../../CONTRIBUTING.md). Em caso de divergência, prevalece a página em inglês.

# Como contribuir

Obrigado por ajudar mais TVs a se livrarem dos anúncios. Três tipos de contribuição são especialmente bem-vindos.

Vai trabalhar com um agente de código? Aponte-o para [`AGENTS.md`](../../AGENTS.md): as mesmas regras, escritas para agentes.

Os motivos pelos quais um pull request mais voltou para ajustes ou foi fechado, com um exemplo de cada, estão
em [`docs/DOS-AND-DONTS.md`](DOS-AND-DONTS.md). É a lista curta de erros a evitar e
não substitui as seções abaixo.

## Onde a minha ideia se encaixa?

O launcher é pequeno de propósito, então escolha o menor lugar em que ela caiba:

| Sua ideia | Onde ela entra |
|---|---|
| Um modelo de TV, uma correção, uma tradução, uma pequena opção que vem desligada por padrão | Um pull request aqui (seções 1 a 3 abaixo); uma opção nova com captura de tela em [`docs/switches.md`](switches.md) |
| Um visual novo: cores, papel de parede, dock, colunas | [`themes/`](../../themes/README.md), com uma captura de tela de uma TV real |
| Um widget ou bloco que pode ser um pequeno app próprio | [`addons/`](../../addons/README.md), como cartão de módulo com uma captura de tela de uma TV real; nunca mexe em `launcher/` |
| Uma ferramenta nova que a maioria dos donos não vai executar, como um gravador de tela ou um analisador de heap dump | Um gist ou o seu próprio repositório, não [`tools/`](../../tools/), com link em [`SHOWCASE.md`](../../SHOWCASE.md) ou no PR que ela ajuda ([#4531](https://github.com/Gathin23/cleanyourtv/pull/4531), [#4533](https://github.com/Gathin23/cleanyourtv/pull/4533)) |
| Um launcher inteiro novo, uma reformulação visual pesada, um port para outra plataforma | O seu próprio repositório, mais uma linha em [`SHOWCASE.md`](../../SHOWCASE.md) (seção 4) |

Tudo o que é mesclado em `themes/` e `addons/` aparece em [cleanyour.tv/addons](https://cleanyour.tv/addons).

## 1. Adicione o seu modelo de TV

Cada marca vem com um bloat diferente. Se você rodou o prompt (ou fez à mão) em uma TV que não está em
`examples/`, adicione-a. Os mesmos passos para um agente de código estão em
[`docs/workflows/tv-list.md`](../workflows/tv-list.md).

1. Crie `examples/<brand>-<model>/debloat.txt`. Copie o formato de
   `examples/xiaomi-mi-tv-4a/debloat.txt`: um pacote por linha, agrupados com um comentário que diz
   o que é o grupo, e um comentário no fim da linha em tudo que não for óbvio ("re-enable for firmware
   updates", "needed for HDMI-CEC" etc.).
2. Coloque no cabeçalho o nome exato do modelo, a versão do Android e o build do firmware, para que as pessoas
   saibam se corresponde ao delas. `tools/tv.py --probe` mostra os três.
3. Liste somente pacotes que você realmente desativou e com os quais conviveu por alguns dias. Reinicie a TV uma vez
   com a lista aplicada e escreva no cabeçalho o que se manteve: os pacotes ainda desativados, a Home ainda
   funcionando (no launcher que você instalou, se instalou um) e o Wi-Fi voltando sozinho. A maioria dos cabeçalhos
   aqui registra essa verificação
   (`examples/amazon-fire-tv-stick-4k-max-2021/debloat.txt`: "Rebooted twice after applying: everything
   below stayed disabled"), e em um PR de lista sem ela pedimos a reinicialização antes de mesclar. Anote
   tudo o que quebrou e o que você reativou.
4. Adicione `examples/<brand>-<model>/tv.json`, a linha que as tabelas de TVs mostram para a sua lista. Copie
   `examples/xiaomi-mi-tv-4a/tv.json`: `tv` (o modelo como as tabelas o chamam), `os`, `brand` (escrita como
   na grade de marcas do README; uma marca nova pode) e `notes` (uma linha: o que a lista desativa e
   mantém). Um pacote que essa linha cita entre crases com `kept`, `disabled` ou `refused` logo em seguida é uma
   afirmação, e o passo 4 de [`docs/workflows/tv-list.md`](../workflows/tv-list.md) diz com o que os testes a
   comparam. Uma chave opcional, `readme_os`, é a célula de sistema da tabela curta em `README.nl.md`, para quando
   ela deve ficar mais curta do que `os` fica em `examples/README.md`. Não mude nada fora da sua pasta: a tabela de
   TVs em `examples/README.md`, a grade de marcas nos READMEs e as contagens são geradas a partir do `tv.json` de
   cada pasta depois do merge, então um PR que as edita só colide com as outras listas abertas.
5. Se o app de TV ao vivo ou o launcher original da sua TV tiver outro nome de pacote, diga isso no cabeçalho. Se uma
   linha ativa inclui o launcher original, o cabeçalho também diz o que vem antes: o launcher novo instalado
   e definido como Home, depois a lista. `tools/disable.sh` mantém o pacote com que a TV responde à Home
   enquanto nada mais puder assumir a Home, então uma lista aplicada na outra ordem deixa essa linha ativada e
   desativa um conjunto menor do que o arquivo diz.
   Quando um script precisa do launcher original, `tools/restore.sh` o recebe como segundo argumento
   (`tools/restore.sh <list> <package>`) e `launcher/build-and-install.sh` o recebe no
   ambiente, como `STOCK_LAUNCHER=<package>` (`-StockLauncher` no equivalente em PowerShell, e `none`
   o mantém ativado) - não como argumento. O launcher mostra o seu app de TV ao vivo no menu Inputs (Entradas) a
   partir de `live_tv_package`, em `config.xml` ou em um tema.

Nunca liste pacotes para *desinstalar*. Tudo neste repositório desativa com `pm disable-user`, o que
é reversível nas próprias configurações da TV se as ferramentas não existirem mais.

Os pacotes do próprio Android também não são bloat. Nunca liste o controlador de permissões, o instalador de
pacotes, ext services ou ext shared, os metadados de módulos, um overlay `com.google.android.overlay.modules*`,
systemui, shell, phone, settings, tv.settings, `android`, nem um pacote `com.android.providers.*`
que não seja calendário, contatos, dicionário do usuário e números bloqueados. Uma TV que perde um
deles pode nunca mais ligar ([#884](https://github.com/Gathin23/cleanyourtv/issues/884), e
[o que fazer se já aconteceu](TROUBLESHOOTING.md#trabalhando-na-tv)), então
`tools/disable.sh`, `disable.ps1` e `check.py --fix` recusam uma lista assim por completo, sem opção para
contornar, e um pull request que os cite volta para ser refeito.

## 2. Melhore o launcher

O launcher fica em `launcher/` e é pequeno de propósito: Java puro, AndroidX RecyclerView e
DynamicAnimation, sem Kotlin, sem Compose, sem rede. É voltado para TVs com 1 GB de RAM. Uma opção nova segue
[`docs/workflows/launcher-switch.md`](../workflows/launcher-switch.md), um idioma novo segue
[`docs/workflows/translation.md`](../workflows/translation.md), e um ganho ou perda de velocidade é medido com
[`docs/workflows/perf-ab.md`](../workflows/perf-ab.md). Em toda mudança:

- Sem desfoque, sem vídeo de fundo, sem polling, sem serviços em segundo plano.
- Tudo o que depende de uma TV específica vai em `app/src/main/res/values/config.xml`, não no código.
- Mantenha a navegação pelo D-pad determinística. Teste Cima/Baixo/Esquerda/Direita a partir de cada borda.
- Verifique em uma TV real, não só no emulador. O jeito mais fácil é injetar teclas do controle e fazer uma
  captura de tela: `tools/tv.py --screenshot shots/after.png DPAD_DOWN` aperta a tecla, espera um segundo
  (`--wait` muda isso), captura na TV e puxa o PNG, criando a pasta se ela não existir.
  Inclua uma captura de tela no seu pull request.
- Toques longos (segurar OK em Settings ou em um bloco) nem sempre podem ser injetados: `input keyevent --longpress`
  chega como toque curto em alguns firmwares (o Android TV 8.0 em uma Philips abre o app em vez disso). Escrever
  no dispositivo de entrada do próprio controle funciona, porque aí o próprio Android repete a tecla segurada. Encontre
  o dispositivo e a tecla OK com `tools/tv.py 'getevent -pl'` (um controle que lista `KEY_OK` usa o scancode 352),
  depois segure-a por um segundo:
  `tools/tv.py 'e=/dev/input/event1; sendevent $e 1 352 1; sendevent $e 0 0 0; sleep 1.2; sendevent $e 1 352 0; sendevent $e 0 0 0'`.
  Isso exige o usuário do shell no grupo `input` (`tools/tv.py id`).
  Mesmo assim, o SELinux pode recusar: em uma TCL 55C728 (Google TV 11, enforcing) o shell está em `input`,
  mas `sendevent` falha com `Permission denied` e `logcat` mostra
  `avc: denied { write } ... scontext=u:r:shell:s0 tcontext=u:object_r:input_device:s0`, enquanto
  `--longpress` também chega como toque curto. Em um aparelho assim, teste os toques longos com o controle.

### Verificações automatizadas de navegação e ciclo de vida

- Use eventos de tecla do D-pad em todos os testes de foco, inclusive ao entrar e sair de Reorder (Reordenar).
  Entrada de toque injetada pode entrar no [modo de toque](https://developer.android.com/develop/ui/views/touch-and-input/input-events#TouchMode) do Android, que vale para o sistema todo
  e no qual botões comuns podem não receber foco. Se um teste usa toque, envie uma tecla direcional
  e verifique o bloco em foco antes de continuar com asserções de D-pad.
- Depois de Home, de uma transição de app ou de uma reinicialização, espere, com tempo limite, pela interface do
  launcher e pela janela em foco antes de enviar navegação ou capturar uma hierarquia. Um sleep fixo ou
  uma propriedade de boot concluído, sozinhos, não comprovam que a Home está pronta. A
  [orientação do UI Automator](https://developer.android.com/training/testing/other-components/ui-automator-legacy#wait)
  do Android demonstra como esperar pelo launcher e por condições específicas da interface.
- Em verificações sintéticas de memória, registre o estado do processo, o nível de trim pedido e o resultado do
  comando. O ActivityManager [pode rejeitar níveis de trim de segundo plano para processos em primeiro plano](https://android.googlesource.com/platform/frameworks/base/+/master/services/core/java/com/android/server/am/ActivityManagerService.java).
  Para exercitar a Home oculta, coloque um app opaco na frente e verifique o estado do processo da Home;
  use um nível de trim compatível com a versão de Android de destino. Trate um comando rejeitado como
  falha de preparação do teste. Um callback de trim entregue testa o comportamento de recuperação, não o desempenho
  sob pressão real de memória.

Compile com `TV_HOST=<ip> launcher/build-and-install.sh` (JDK 17, plataforma 34 do Android SDK e
build-tools 34.0.0; no macOS, `brew install openjdk@17 android-commandlinetools` e depois
`sdkmanager "platforms;android-34" "build-tools;34.0.0"`; com as ferramentas de linha de comando mais novas a forma é
`android sdk install platforms/android-34 build-tools/34.0.0`).

Sem TV na rede, ou é um APK para outra pessoa instalar? Compile-o separadamente: a partir de `launcher/`,
`./gradlew --no-daemon assembleRelease` o deixa em
`launcher/app/build/outputs/apk/release/app-release.apk`, que precisa ficar abaixo de 655,360 B (640 KB);
o CI compila com o mesmo comando e recusa um maior. O Gradle também precisa encontrar o SDK, e é
aí que uma compilação manual trava: `launcher/build-and-install.sh` escreve para você o
`launcher/local.properties`, ignorado pelo git; então, à mão, ou execute
`ANDROID_HOME=~/Android/Sdk ./gradlew --no-daemon assembleRelease` ou coloque `sdk.dir=<sdk>` nesse arquivo;
sem um dos dois, o Gradle para em `SDK location not found`. O JDK precisa ser um 17 completo - um JRE
responde a `java -version` como 17, mas não tem o `jlink`, de que o plugin Android do Gradle precisa (#1255) - e
o `openjdk@17` do Homebrew é keg-only, então aponte `JAVA_HOME` para ele
(`export JAVA_HOME=$(brew --prefix openjdk@17)`).

Sem JDK nem SDK neste computador, compile em um contêiner que tem os dois:
`tools/docker-build.sh launcher` (só precisa do Docker; `addons/<name>` compila um complemento, e a tarefa do Gradle
por padrão é `assembleRelease`). Ele grava o APK no mesmo lugar, então
`SKIP_BUILD=1 TV_HOST=<ip> launcher/build-and-install.sh` o instala. A chave de debug dele fica no volume
`cleanyourtv-gradle`, e não em `~/.android`, então instalar por cima de um APK compilado aqui falha com
`INSTALL_FAILED_UPDATE_INCOMPATIBLE`, a menos que os dois usem a mesma chave (`HOST_KEY_DIR=~/.android`);
[`tools/docker-build.md`](../../tools/docker-build.md) tem o resto.

Ideias que combinam com a direção: uma proteção de tela de ociosidade com relógio e cor ambiente, pacotes de ícones
por TV para apps sem banner, uma tela de configurações para editar o dock pela TV, localização.
Ideias que não combinam: fileiras de recomendação, feeds de conteúdo, anúncios, telemetria.

Um tema novo vai em `themes/<name>/` com o seu `config.json` e um `screenshot.jpg` obrigatório da tela inicial em uma
TV real com esse tema; veja [Como adicionar um tema](../../themes/README.md#adding-a-theme).

## 3. Melhore o prompt e as ferramentas

`PROMPT.md` é o que a maioria das pessoas vai usar de fato. Se o seu assistente travou em algum ponto, a correção
geralmente cabe no prompt, como uma frase a mais, não em um script. Mantenha-o neutro em relação a marcas; coloque
conhecimento específico de marca em `examples/`.

`tools/tv.py` e `tools/b64push.py` existem porque o `adb` padrão é bloqueado no macOS recente. Se
você encontrar uma alternativa mais limpa, abra uma issue primeiro.

## 4. Mostre o que você construiu

Construiu seu próprio launcher, um port para outra plataforma ou um complemento grande demais ou pessoal demais
para o launcher compartilhado? Coloque-o em um repositório próprio e adicione uma linha a
[`SHOWCASE.md`](../../SHOWCASE.md). Aquela página é o lugar para launchers alternativos, forks com
outro visual e ferramentas em torno do launcher; este repositório mantém um único launcher de referência, pequeno, e
aponta para todo o resto. As regras para uma linha estão naquela página.

O que fica neste repositório: listas de debloat, correções e recursos pequenos e opcionais (opt-in) para o launcher de
referência, correções do prompt e mudanças nas ferramentas daqui. Um recurso que pode ser um pequeno app próprio vai em [`addons/`](../../addons/README.md),
como cartão de módulo. O que vai no showcase: um segundo launcher, uma
reformulação visual, um port de plataforma, qualquer coisa com seus próprios serviços em segundo plano ou acesso à rede.

## Pull requests

- Um assunto por PR. Pequeno está ótimo.
- Leia [`docs/DOS-AND-DONTS.md`](DOS-AND-DONTS.md) antes de abrir um: é por isso que a maioria dos PRs
  volta para ajustes, com um exemplo de cada motivo.
- Diga em qual TV você testou.
- Nenhuma dependência nova no launcher sem discutir em uma issue.
- Seja gentil nas revisões. A maioria dos colaboradores aqui está fazendo isso pelos pais.

Ao contribuir, você concorda que o seu trabalho seja lançado sob a licença MIT do repositório.
