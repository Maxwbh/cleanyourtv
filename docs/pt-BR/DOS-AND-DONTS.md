> Tradução para o português do Brasil de [docs/DOS-AND-DONTS.md](../DOS-AND-DONTS.md). Em caso de divergência, prevalece a página em inglês.

# O que fazer e o que não fazer

Estes são os motivos pelos quais os pull requests mais voltaram para ajustes ou foram fechados. Eles vêm das
revisões do mantenedor, e cada linha traz o link de um exemplo. Nada disto substitui o [CONTRIBUTING.md](CONTRIBUTING.md):
é a lista curta de erros a evitar. Na dúvida, pergunte em uma issue antes de construir. "Thanks for asking
first" (obrigado por perguntar antes) é uma resposta comum.

## Antes de começar: escolha o lugar certo

| Faça | Não faça |
|---|---|
| Coloque um widget ou bloco que pode ser um app próprio em `addons/`, como cartão de módulo ([#704](https://github.com/Gathin23/cleanyourtv/pull/704), [#1086](https://github.com/Gathin23/cleanyourtv/pull/1086), [#1226](https://github.com/Gathin23/cleanyourtv/pull/1226)) | Embuti-lo em `launcher/`, que continua pequeno, offline e dentro de um limite de tamanho para TVs de 1 GB ([#173](https://github.com/Gathin23/cleanyourtv/pull/173), [#309](https://github.com/Gathin23/cleanyourtv/pull/309)) |
| Coloque um launcher inteiro, uma reformulação visual, um port ou um recurso grande no seu próprio repositório, mais uma linha em [SHOWCASE.md](SHOWCASE.md) ([#773](https://github.com/Gathin23/cleanyourtv/pull/773), [#1229](https://github.com/Gathin23/cleanyourtv/pull/1229)) | Mandar um PR de 2.000 linhas para o núcleo e torcer para caber ([#1109](https://github.com/Gathin23/cleanyourtv/pull/1109), [#1138](https://github.com/Gathin23/cleanyourtv/pull/1138)) |
| Procure primeiro nos PRs abertos e mesclados e construa sobre o que já existe ([#972](https://github.com/Gathin23/cleanyourtv/pull/972), [#1279](https://github.com/Gathin23/cleanyourtv/pull/1279)) | Adicionar uma segunda chave, um segundo mapa ou complemento para algo que a main já faz: os dois brigariam ([#864](https://github.com/Gathin23/cleanyourtv/pull/864), [#1173](https://github.com/Gathin23/cleanyourtv/pull/1173), [#1288](https://github.com/Gathin23/cleanyourtv/pull/1288), [#271](https://github.com/Gathin23/cleanyourtv/pull/271)) |
| Mande uma ideia por PR e separe o resto ([#326](https://github.com/Gathin23/cleanyourtv/pull/326), [#488](https://github.com/Gathin23/cleanyourtv/pull/488), [#1235](https://github.com/Gathin23/cleanyourtv/pull/1235)) | Misturar uma lista de TV, uma mudança no launcher e um tema em um só PR ([#268](https://github.com/Gathin23/cleanyourtv/pull/268), [#325](https://github.com/Gathin23/cleanyourtv/pull/325)) |

## Nunca, em lugar nenhum

- **Nada de desinstalar, root ou burlar bloqueios.** Tudo aqui desativa com `pm disable-user`, então `tools/restore.sh`
  desfaz. Nada de `pm uninstall`, nada de `pm hide` sem o comando que o desfaz, nada de root e nenhuma forma de
  contornar o bloqueio de instalação de um fabricante ([#706](https://github.com/Gathin23/cleanyourtv/pull/706), [#472](https://github.com/Gathin23/cleanyourtv/pull/472),
  [#678](https://github.com/Gathin23/cleanyourtv/pull/678), [#830](https://github.com/Gathin23/cleanyourtv/pull/830),
  [#347](https://github.com/Gathin23/cleanyourtv/pull/347)).
- **Nada de binários pré-compilados.** Nada de APKs (nem mesmo como artefatos de workflow), arquivos `.so` ou envios em
  zip: todo mundo compila a partir do código-fonte ([#761](https://github.com/Gathin23/cleanyourtv/pull/761), [#398](https://github.com/Gathin23/cleanyourtv/pull/398),
  [#637](https://github.com/Gathin23/cleanyourtv/issues/637), [#1298](https://github.com/Gathin23/cleanyourtv/pull/1298)).
- **Nada de autoatualizadores nem assinatura de release** ([#143](https://github.com/Gathin23/cleanyourtv/pull/143), [#978](https://github.com/Gathin23/cleanyourtv/pull/978)).
- **Nada de dados pessoais.** Nada de IPs da rede local, nomes de Wi-Fi, a sua cidade ou o seu dock em arquivos
  compartilhados ([#25](https://github.com/Gathin23/cleanyourtv/pull/25), [#268](https://github.com/Gathin23/cleanyourtv/pull/268),
  [#1212](https://github.com/Gathin23/cleanyourtv/pull/1212), [#312](https://github.com/Gathin23/cleanyourtv/issues/312)). Desfoque-os nas capturas de tela.
- **Nada de edições de CI ou workflow** que venham de carona com um recurso. Um workflow inválido interrompe todos os builds
  ([#1265](https://github.com/Gathin23/cleanyourtv/pull/1265), [#1298](https://github.com/Gathin23/cleanyourtv/pull/1298), [#513](https://github.com/Gathin23/cleanyourtv/pull/513)).
- **Nada de configuração de agente ou ferramenta.** Não faça commit de `.claude/`, `.codex/`, hooks de `.cursor/` ou
  similares: eles executam comandos para qualquer pessoa que abra o repositório ([#286](https://github.com/Gathin23/cleanyourtv/pull/286)).
- **Nada de registrar teclas pressionadas em log.** Isso transforma o logcat em um registro de digitação ([#176](https://github.com/Gathin23/cleanyourtv/pull/176)).
- **Nada de deixar o ADB aberto.** Nada deve manter o ADB de rede escutando depois de uma reinicialização ([#877](https://github.com/Gathin23/cleanyourtv/pull/877)).

## Listas de debloat (`examples/`)

| Faça | Não faça |
|---|---|
| Liste só os pacotes que você desativou e com os quais conviveu por alguns dias, com o modelo, a versão do Android, o firmware e uma linha `Status:` com data ([#228](https://github.com/Gathin23/cleanyourtv/pull/228), [#286](https://github.com/Gathin23/cleanyourtv/pull/286)) | Deixar a linha de rascunho do modelo de arquivo, ou citar no cabeçalho uma TV diferente da que você testou ([#228](https://github.com/Gathin23/cleanyourtv/pull/228)) |
| Junte uma TV com o mesmo firmware à pasta existente, como segunda unidade ([#1085](https://github.com/Gathin23/cleanyourtv/pull/1085), [#1148](https://github.com/Gathin23/cleanyourtv/pull/1148), [#1210](https://github.com/Gathin23/cleanyourtv/pull/1210)) | Abrir uma pasta nova para o mesmo build, ou renomear uma existente ([#228](https://github.com/Gathin23/cleanyourtv/pull/228), [#800](https://github.com/Gathin23/cleanyourtv/pull/800)) |
| Deixe comentados os atualizadores de firmware, com uma nota de que os donos podem desligá-los ([#1306](https://github.com/Gathin23/cleanyourtv/pull/1306), [#858](https://github.com/Gathin23/cleanyourtv/pull/858)) | Desativar as atualizações para todo mundo porque você quis assim |
| Mantenha o teclado, os pacotes de entrada (input/source), os menus de fábrica e a única Home ([#686](https://github.com/Gathin23/cleanyourtv/pull/686), [#934](https://github.com/Gathin23/cleanyourtv/pull/934), [#1210](https://github.com/Gathin23/cleanyourtv/pull/1210)) | Listar os pacotes centrais do Android: as ferramentas os recusam, porque uma TV pode parar de ligar ([#884](https://github.com/Gathin23/cleanyourtv/issues/884)) |
| Diga na linha do setupwraith que ele pode ser o dono do Wi-Fi salvo e que, no Google TV, a transmissão (casting) para de funcionar sem ele ([#1146](https://github.com/Gathin23/cleanyourtv/pull/1146), [#1257](https://github.com/Gathin23/cleanyourtv/pull/1257), [#1088](https://github.com/Gathin23/cleanyourtv/pull/1088)) | Mandar as pessoas desativarem a tela Início ou o setupwraith à mão; `launcher/build-and-install.sh` faz a transferência |
| Use `tools/restore.sh`, `tools/disable.sh` e `launcher/build-and-install.sh` ([#806](https://github.com/Gathin23/cleanyourtv/pull/806), [#813](https://github.com/Gathin23/cleanyourtv/pull/813)) | Enviar scripts próprios de instalação ou restauração na pasta, uma pasta de backup, ou passos de DNS privado ou AdGuard: listas só mudam pacotes ([#518](https://github.com/Gathin23/cleanyourtv/pull/518), [#656](https://github.com/Gathin23/cleanyourtv/pull/656), [#775](https://github.com/Gathin23/cleanyourtv/pull/775)) |
| Coloque os pacotes na própria lista, como linhas comentadas se preciso ([#1259](https://github.com/Gathin23/cleanyourtv/pull/1259)) | Linkar uma lista em outro repositório, ou um número de PR que pode ser fechado, em vez de uma página daqui ([#1175](https://github.com/Gathin23/cleanyourtv/pull/1175)) |
| Escreva descobertas que descrevem um firmware como uma nota em `docs/devices/` ([#1106](https://github.com/Gathin23/cleanyourtv/issues/1106), [#1185](https://github.com/Gathin23/cleanyourtv/issues/1185)) | Colocar passos de desinstalação em uma nota, mesmo como último recurso ([#1135](https://github.com/Gathin23/cleanyourtv/pull/1135), [#1355](https://github.com/Gathin23/cleanyourtv/issues/1355)) |

## Opções do launcher (`launcher/`)

| Faça | Não faça |
|---|---|
| Mantenha uma opção nova desligada por padrão, com o comportamento de hoje inalterado quando ela está desligada, byte a byte ([#464](https://github.com/Gathin23/cleanyourtv/pull/464), [#327](https://github.com/Gathin23/cleanyourtv/pull/327), [#146](https://github.com/Gathin23/cleanyourtv/pull/146)) | Mudar um padrão, o dock, as colunas ou um clique para todas as TVs ([#1104](https://github.com/Gathin23/cleanyourtv/pull/1104), [#261](https://github.com/Gathin23/cleanyourtv/pull/261), [#221](https://github.com/Gathin23/cleanyourtv/pull/221)) |
| Faça dela uma chave de `config.xml` que um tema possa definir ([#167](https://github.com/Gathin23/cleanyourtv/pull/167), [#401](https://github.com/Gathin23/cleanyourtv/pull/401)) | Guardar opções ajustadas na TV em SharedPreferences que se sobrepõem a um tema enviado ([#167](https://github.com/Gathin23/cleanyourtv/pull/167), [#189](https://github.com/Gathin23/cleanyourtv/pull/189)) |
| Adicione as strings em todos os idiomas, ou deixe a opção só na configuração ([#836](https://github.com/Gathin23/cleanyourtv/pull/836), [#1218](https://github.com/Gathin23/cleanyourtv/pull/1218)) | Lançar linhas só em inglês nas configurações do launcher |
| Adicione uma captura de tela de uma TV real com a linha dela em `docs/switches.md` ([#1132](https://github.com/Gathin23/cleanyourtv/pull/1132), [#1246](https://github.com/Gathin23/cleanyourtv/pull/1246)) | Colocar uma chave nova em `SCREENSHOT_WANTED`: essa lista é para chaves anteriores à regra ([#1117](https://github.com/Gathin23/cleanyourtv/pull/1117)) |
| Conte os bytes: o APK tem um limite de tamanho, e strings curtas ajudam ([#908](https://github.com/Gathin23/cleanyourtv/pull/908), [#173](https://github.com/Gathin23/cleanyourtv/pull/173)) | Adicionar uma biblioteca ou um minSdk menor; o launcher continua no Android 8.0 ([#608](https://github.com/Gathin23/cleanyourtv/pull/608), [#857](https://github.com/Gathin23/cleanyourtv/pull/857)) |
| Rode em uma TV real, principalmente tudo o que mexe na tela Início ou no caminho de instalação ([#891](https://github.com/Gathin23/cleanyourtv/pull/891), [#566](https://github.com/Gathin23/cleanyourtv/pull/566), [#1024](https://github.com/Gathin23/cleanyourtv/pull/1024)) | Adicionar ao launcher concessões de INTERNET, Bluetooth, armazenamento, leitura de notificações ou configurações seguras (secure settings), mesmo atrás de uma opção ([#149](https://github.com/Gathin23/cleanyourtv/pull/149), [#311](https://github.com/Gathin23/cleanyourtv/pull/311), [#173](https://github.com/Gathin23/cleanyourtv/pull/173), [#670](https://github.com/Gathin23/cleanyourtv/pull/670)) |
| Mantenha trabalho pesado (hashing, decodificação) fora da thread principal e limite os bitmaps a 1920 px ([#378](https://github.com/Gathin23/cleanyourtv/pull/378), [#174](https://github.com/Gathin23/cleanyourtv/pull/174)) | Engolir as teclas de volume, mudo ou mídia, ou a Record (Gravar), em todos os apps ([#257](https://github.com/Gathin23/cleanyourtv/pull/257), [#244](https://github.com/Gathin23/cleanyourtv/pull/244)) |
| Use APIs públicas e chame um controle pelo que ele faz ([#1337](https://github.com/Gathin23/cleanyourtv/pull/1337)) | Ler campos ocultos, ou verificar um componente com um teste que sempre passa ([#407](https://github.com/Gathin23/cleanyourtv/pull/407), [#891](https://github.com/Gathin23/cleanyourtv/pull/891)) |

## Temas (`themes/`)

| Faça | Não faça |
|---|---|
| Adicione `screenshot.jpg` da tela inicial em uma TV real com o tema, 1280×720 e menos de 300 KB, com o foco no dock ([#484](https://github.com/Gathin23/cleanyourtv/pull/484)) | Usar uma montagem, um emulador ou um quadro de um anúncio ([#450](https://github.com/Gathin23/cleanyourtv/pull/450)) |
| Use suas próprias imagens, ou imagens com licença livre declarada (CC0, CC BY), creditadas em `CREDITS.md` ([#1114](https://github.com/Gathin23/cleanyourtv/pull/1114), [#1260](https://github.com/Gathin23/cleanyourtv/issues/1260)) | Usar sites de papel de parede sem licença, logotipos de marcas ou arte de fabricantes. Só o crédito não é permissão ([#511](https://github.com/Gathin23/cleanyourtv/pull/511), [#1114](https://github.com/Gathin23/cleanyourtv/pull/1114)) |
| Mantenha o dock genérico: os grandes apps de streaming ([themes/README](themes/README.md#como-acrescentar-um-tema)) | Mostrar apps próximos da pirataria no dock ou na captura de tela ([#1113](https://github.com/Gathin23/cleanyourtv/pull/1113), [#1114](https://github.com/Gathin23/cleanyourtv/pull/1114)) |
| Use só chaves que existem na main, e espere o PR próprio de uma chave antes de um tema que precise dela ([#1257](https://github.com/Gathin23/cleanyourtv/pull/1257), [#1114](https://github.com/Gathin23/cleanyourtv/pull/1114)) | Contar com uma chave que o launcher não tem: ela é ignorada em silêncio |
| Torne explicitamente opaco um tema para um launcher compilado por conta própria ([#1385](https://github.com/Gathin23/cleanyourtv/issues/1385)) | Reformular o visual de todas as telas para todo mundo; isso é um fork ([#937](https://github.com/Gathin23/cleanyourtv/pull/937)) |

## Complementos (`addons/`)

| Faça | Não faça |
|---|---|
| Faça dele um projeto Gradle próprio com um cartão de módulo, as permissões no README dele e nenhuma mudança em `launcher/` ([addons/README](addons/README.md), [#1329](https://github.com/Gathin23/cleanyourtv/issues/1329)) | Fazer commit de um APK ou de saída de build |
| Adicione `screenshot.jpg` de uma TV real, 16:9, menos de 300 KB, mais a célula dele na tabela de complementos ([#1358](https://github.com/Gathin23/cleanyourtv/pull/1358)) | Deixar de dizer em qual TV você testou ([#823](https://github.com/Gathin23/cleanyourtv/pull/823)) |
| Se ele usa a rede, diga no README exatamente o que ele envia e para onde, e mantenha o backend auto-hospedado ([#1329](https://github.com/Gathin23/cleanyourtv/issues/1329), [#1221](https://github.com/Gathin23/cleanyourtv/pull/1221)) | Entrar em uma conta ou guardar uma chave de sessão na TV ([#1221](https://github.com/Gathin23/cleanyourtv/pull/1221)) |
| Use APIs oficiais e documentadas | Depender de APIs de catálogo não oficiais, que podem quebrar sem aviso ([#1269](https://github.com/Gathin23/cleanyourtv/pull/1269)) |
| Mantenha as permissões restritas: um serviço de acessibilidade sem conteúdo da janela, quando possível ([#1072](https://github.com/Gathin23/cleanyourtv/pull/1072)) | Dar a um celular controle total da TV (captura de tela sem pedir, digitação em qualquer janela, um interruptor de ADB) ([#1349](https://github.com/Gathin23/cleanyourtv/pull/1349)) |
| Deixe a memória com o Android | Lançar um limpador de RAM ou um encerrador de apps: as listas desligam esses, porque eles deixam as TVs mais lentas ([#1356](https://github.com/Gathin23/cleanyourtv/pull/1356)) |
| Peça só as permissões de que o recurso precisa | Pedir localização precisa só para mostrar o nome do Wi-Fi ([#1356](https://github.com/Gathin23/cleanyourtv/pull/1356)) |
| Limite-se às suas próprias câmeras e streams | Reproduzir playlists M3U/IPTV por cima de todos os apps, mesmo que o complemento em si seja neutro: fica parecendo próximo de questões de pirataria ([#1196](https://github.com/Gathin23/cleanyourtv/pull/1196)) |
| Use um ícone neutro | Usar o logotipo de outro projeto ou marca, o que significaria carregar uma licença de marca ([#1279](https://github.com/Gathin23/cleanyourtv/pull/1279)) |
| Estenda o complemento que já existe para o mesmo serviço, junto com quem o mantém ([#972](https://github.com/Gathin23/cleanyourtv/pull/972), [#1279](https://github.com/Gathin23/cleanyourtv/pull/1279)) | Trocar um padrão compartilhado (uma cidade, um servidor) pelo seu ([#1212](https://github.com/Gathin23/cleanyourtv/pull/1212)) |
| Mostre o que acontece com a tela Início se o complemento se registra como app de Home: uma reinicialização a frio com ele desligado, a desinstalação dele e os dois ativados ([#1215](https://github.com/Gathin23/cleanyourtv/pull/1215)) | Supor que a transferência da tela Início simplesmente funciona |

## Ferramentas (`tools/`)

| Faça | Não faça |
|---|---|
| Passe por `tools/tv.py`, já que o adb padrão é bloqueado em muitos Macs ([#437](https://github.com/Gathin23/cleanyourtv/pull/437)) | Fixar no código as activities de uma TV, um caminho de JAVA_HOME ou um IP reserva ([#36](https://github.com/Gathin23/cleanyourtv/pull/36), [#286](https://github.com/Gathin23/cleanyourtv/pull/286)) |
| Rode as mesmas verificações de segurança do `disable.sh` antes de qualquer coisa que desative ([#434](https://github.com/Gathin23/cleanyourtv/pull/434)) | Adicionar um segundo caminho de instalação ou atualização para o launcher; `launcher/build-and-install.sh` é o único caminho ([#1170](https://github.com/Gathin23/cleanyourtv/pull/1170)) |
| Limite as ferramentas ao que o caminho principal de instalação precisa, e deixe tudo que for opcional fora de `tools/requirements.txt` ([#564](https://github.com/Gathin23/cleanyourtv/issues/564), [#1206](https://github.com/Gathin23/cleanyourtv/pull/1206)) | Escrever testes que fixam a redação exata de um texto, ou que são sempre verdadeiros ([#745](https://github.com/Gathin23/cleanyourtv/pull/745), [#858](https://github.com/Gathin23/cleanyourtv/pull/858), [#891](https://github.com/Gathin23/cleanyourtv/pull/891)) |

## Linhas do showcase (`SHOWCASE.md`)

- **Faça:** rode em uma TV real primeiro, limite a linha a uma frase curta no fim da seção dela e diga a que
  ele se conecta e quais são as permissões ([#338](https://github.com/Gathin23/cleanyourtv/pull/338), [#1349](https://github.com/Gathin23/cleanyourtv/pull/1349)).
- **Faça:** adicione um arquivo LICENSE ao seu repositório: o showcase pede código aberto ([#222](https://github.com/Gathin23/cleanyourtv/issues/222)).
- **Faça:** avise seus usuários quando um recurso envia dados a terceiros, como um serviço de localização por IP ([#365](https://github.com/Gathin23/cleanyourtv/pull/365)).
- **Não** reescreva a linha de outra pessoa ([#856](https://github.com/Gathin23/cleanyourtv/pull/856)).
- **Não** espere uma linha para algo baseado em root ou que contorne a proteção de lojas de apps ([#347](https://github.com/Gathin23/cleanyourtv/pull/347)).

## Como manter um PR pronto para merge

- **Faça rebase quando pedirem.** A main anda rápido. PRs que entram em conflito e ficam sem resposta por cerca de três
  dias são fechados, e você pode reabri-los ([#311](https://github.com/Gathin23/cleanyourtv/pull/311), [#244](https://github.com/Gathin23/cleanyourtv/pull/244)).
- **Escreva uma descrição.** Diga o que muda e por quê, e em qual TV. Um PR vazio ou de teste é fechado
  ([#803](https://github.com/Gathin23/cleanyourtv/pull/803), [#1199](https://github.com/Gathin23/cleanyourtv/pull/1199)).
- **Deixe de fora arquivos sem link.** Nada de capturas de tela ou relatórios em `docs/` para os quais nada aponta, e
  nada de mexidas à toa no `.gitignore` ([#640](https://github.com/Gathin23/cleanyourtv/pull/640), [#1148](https://github.com/Gathin23/cleanyourtv/pull/1148)).
- **Escreva os comentários do código em inglês** ([#402](https://github.com/Gathin23/cleanyourtv/pull/402)).
- **Não edite tabelas ou contagens geradas** no README; elas vêm do `tv.json` de cada pasta
  ([CONTRIBUTING](CONTRIBUTING.md#1-adicione-o-seu-modelo-de-tv)).
