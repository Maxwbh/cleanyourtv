> Tradução para o português do Brasil de [AGENTS.md](../../AGENTS.md). Em caso de divergência, prevalece a página em inglês.

# AGENTS.md

Instruções para agentes de programação (Claude Code, Codex, Gemini CLI, Cursor, Copilot, DeepSeek Harness e
outros) que trabalham neste repositório. Pessoas devem começar por [README.md](../../README.pt-BR.md) e
[CONTRIBUTING.md](CONTRIBUTING.md); este arquivo repete as regras deles na forma de que um agente precisa e
aponta para eles nos detalhes.

## Primeiro: qual é o seu trabalho?

| Pediram para você | Faça isto |
|---|---|
| Limpar uma TV: fazer o debloat, instalar o launcher, aplicar um tema | Leia o [PROMPT.md](PROMPT.md) e siga-o à risca, na TV de verdade. Use as ferramentas de `tools/` e o launcher de `launcher/` em vez de escrever novos; o único arquivo que você precisa mudar é `launcher/app/src/main/res/values/config.xml`, ou o `config.json` de um tema, para esta TV. Não edite a documentação, os testes nem outro código do repositório, e não abra issues nem pull requests, a menos que a pessoa peça. |
| Mudar este repositório: uma lista de TV, uma correção, uma tradução, um tema, documentação | Pule a próxima seção e continue a leitura em [Mapa do repositório](#mapa-do-repositório). |

### Limpar uma TV: as regras que não são negociáveis

O [PROMPT.md](PROMPT.md) é o procedimento. As regras de segurança dele, em resumo:

- **Desative, nunca desinstale.** `pm disable-user --user 0`, um pacote por chamada de shell. Nada de
  `pm uninstall`, nada de root, nada gravado na flash. Todo passo precisa poder ser desfeito pelo `tools/restore.sh`.
- **Faça backup primeiro.** Lista de pacotes, lista de desativados, `getprop` e configurações em `backup/` antes da
  primeira mudança. O `tools/disable.sh` também grava o próprio registro em `~/.cleanyourtv/`; guarde a lista que você aplicou.
- **Não mexa no que a TV precisa para funcionar:** o app de TV e os serviços de entrada por trás do HDMI e do
  sintonizador, o menu de entradas, o pareamento do controle e do Bluetooth, o teclado na tela, a Play Store e o Play
  Services. Quando o nome de um pacote não disser nada, leia `dumpsys package <name>` e depois pergunte.
- **Nunca desative os pacotes centrais do Android:** o controlador de permissões, o instalador de pacotes, ext
  services/shared e os metadados de módulos (`com.android.*` e `com.google.android.*`; ext services/shared
  também na forma simples `android.ext.services` e `android.ext.shared`),
  `com.google.android.overlay.modules*`, `com.android.providers.*` (exceto calendário, contatos, dicionário do
  usuário e números bloqueados), `com.android.systemui`, `com.android.shell`, `com.android.phone`,
  `com.android.settings`, `com.android.tv.settings`, `android`. Sem eles, o Android pode não inicializar (#884);
  `tools/disable.sh`, `disable.ps1` e `check.py --fix` recusam uma lista dessas, sem opção de forçar.
- **Nunca abra um pacote de fábrica ou de teste** (`com.cvte.tv.hkcfac`, `mediatek.factorymenu.ui` e parecidos),
  nem só para olhar. Em algumas placas, isso liga um indicador de modo de fábrica que o shell não consegue desfazer.
- **Mantenha a proteção da Home.** O launcher original só é desativado depois que o novo launcher está instalado e
  confirmado como Início (`dumpsys activity activities | grep mFocusedApp`). No Google TV, confira
  `dumpsys wifi | grep -o 'cname=[^ ]*'` antes de desativar o setupwraith: se ele for o dono da rede Wi-Fi
  salva, desativá-lo tira a TV do Wi-Fi e do ADB. `tools/disable.sh` e
  `launcher/build-and-install.sh` já impõem isso. Use `FORCE_HOME=1` ou `FORCE_SETUPWRAITH=1` somente
  na situação que a própria mensagem do script descreve, e somente com a concordância da pessoa.
  - Em uma placa CVTE (qualquer pacote `com.cvte.*`), deixe o launcher original dela (`com.cvte.tv.launcher.*`) ativado,
    a menos que a pasta de `examples/` daquela placa exata o desative. Torne o novo launcher a tela Início com
    `cmd package set-home-activity`, reinicie uma vez e confirme que a tela Início e o ADB voltam antes de qualquer outra coisa.
    Não ative um assistente de teclas do controle na mesma passada: um aparelho JVC travou na animação de inicialização,
    sem ADB, depois que as duas coisas foram feitas antes de uma única reinicialização (#741).
- **Pergunte antes de mexer em qualquer coisa que a família usa.** Apps de streaming, o assistente de voz, Chromecast,
  Miracast e o atualizador de firmware vão em uma única pergunta com lista de seleção; desative só o que a pessoa não marcar.
- **Desative em lotes pequenos** e faça capturas de tela entre eles (`tools/tv.py --screenshot shots/01.png`).
  TV ao vivo, HDMI e alguns apps de streaming dão capturas vazias; é a TV, não um dano.
- **Uma tecla injetada não é prova** para um botão do controle que passa por um assistente de acessibilidade: peça à
  pessoa que pressione o botão de verdade. `am force-stop com.gathin.tvhome` desliga esses assistentes.
- **Feche o ADB depois.** Depuração sem fio e Depuração de rede/ADB desligadas, e a Depuração USB também, a menos que
  a pessoa peça para mantê-la; autorizações revogadas. A Depuração sem fio tem a própria porta
  (`adb mdns services` a lista como `_adb-tls-connect._tcp`): confira-a com
  `tools/adb-closed.py <tv ip> <port>` logo depois de desligá-la, antes de reiniciar, porque ela usa
  uma porta nova a cada início. Depois reinicie: `tools/adb-closed.py <tv ip>` precisa informar a 5555 fechada, com
  a Depuração sem fio ainda desligada. Se a 5555 ainda responder com a Depuração USB mantida ligada, desligue-a também.
  Só o "closed" da ferramenta conta. A porta 5555 trafega em texto puro.
- **Pare e avise** quando a TV recusar: `pm disable-user` recusado para todos os pacotes, um sideload que
  falha na verificação ou um SDK abaixo do `minSdk` 26 do launcher. Não fique tentando em loop, não reduza o
  `minSdk` nem entregue um APK compilado em outro lugar.
- **Não é uma Android TV?** Nenhuma porta ADB, ou o aparelho se identifica como Tizen, webOS, Roku OS, VIDAA ou
  SmartCast: pare, nada daqui se aplica. Encaminhe a pessoa para https://cleanyour.tv/not-android, que desliga
  o rastreamento usando o controle remoto.

Os backups da pessoa (`backup/`), as capturas de tela (`shots/`), as anotações (`work/`) e a chave do ADB
(`tools/adbkey/`) estão listados no `.gitignore` e nunca devem entrar em um commit. Se a pessoa quiser
compartilhar a lista da TV dela depois, siga [`docs/workflows/tv-list.md`](workflows/tv-list.md).

## Mapa do repositório

| Caminho | O que é |
|---|---|
| `PROMPT.md` | O prompt que as pessoas colam no agente. Neutro quanto à marca; as regras de segurança ficam aqui. |
| `README.md` | Página inicial, com a grade de marcas (gerada a partir de `examples/*/tv.json` por `tools/gen_tables.py`) e a tabela de ferramentas. Os guias mais longos a que ele aponta ficam em `docs/`: `launcher.md`, `restore.md`, `firmware-updates.md`, `privacy.md` e `faq.md`. `README.<lang>.md` são as traduções dele (`he`, `zh-CN`, `zh-TW`, `vi`, `ja`, `it`, `pt-BR`, `nl`, `de`, `uk`, `tr`, `uz`, `fr`, `es`, `el`, `th`). |
| `CONTRIBUTING.md` | O guia de contribuição para pessoas. "Where does my idea go?" (para onde vai a minha ideia?) é a tabela de encaminhamento. |
| `SECURITY.md` | Relato privado de vulnerabilidades. |
| `SHOWCASE.md` | Projetos construídos sobre este repositório que vivem em repositórios próprios. |
| `CODE_OF_CONDUCT.md` | Inclui a regra contra publicar identificadores de aparelhos, nomes de Wi-Fi e IPs. |
| `examples/` | Uma pasta por modelo de TV testado: `debloat.txt`, `tv.json` (a linha dela nas tabelas de TVs), às vezes um `README.md` e um `config.json`. Indexada em `examples/README.md`, cuja tabela também é gerada. |
| `docs/` | `docs/TROUBLESHOOTING.md`, o contrato do cartão de módulo (`docs/modules.md`), `docs/devices/` para modelos com anotações mas sem lista testada, e os [fluxos de trabalho](#fluxos-de-trabalho). |
| `launcher/` | O launcher de referência, pacote `com.gathin.tvhome`: Java puro, AndroidX RecyclerView e DynamicAnimation, `minSdk` 26, sem permissão `INTERNET`. |
| `themes/` | Uma pasta por tema: `config.json`, um `screenshot.jpg` obrigatório, papéis de parede opcionais. As chaves estão documentadas em `themes/README.md`. |
| `addons/` | Apps opcionais com cartão de módulo, cada um com seu próprio projeto Gradle, nunca compilados dentro do launcher. |
| `tools/` | O cliente ADB (`tv.py`) e os scripts, listados na tabela de ferramentas do README. Os scripts de shell têm equivalentes em PowerShell. O uso de cada script está nas primeiras linhas dele, e os maiores têm um guia ao lado (`tools/*.md`): leia-o antes de rodar o script. |
| `tests/` | Suíte `unittest` em Python: formato das listas, tabelas do README, contagens da imprensa, temas, complementos, a proteção da tela Início e as ferramentas contra TVs simuladas. |
| `.github/workflows/` | `ci.yml` (testes, compilação do launcher, limite de tamanho do APK), `addons.yml`, `maintainer-bot.yml`. |
| `.github/maintainer/MAINTAINER.md` | A política de revisão que o mantenedor e o bot de PRs aplicam. |
| `.github/pull_request_template.md` | A lista de verificação do PR. Preencha-a. |

## Para onde vai uma mudança

O núcleo é pequeno de propósito. Escolha o menor lugar em que a mudança caiba (CONTRIBUTING, "Where does my idea go?"):

| A mudança | Para onde vai |
|---|---|
| Uma lista de TV, uma correção, uma tradução, documentação, uma correção de ferramenta | Um pull request aqui |
| Uma pequena opção do launcher, desativada por padrão | Um pull request aqui: veja [`docs/workflows/launcher-switch.md`](workflows/launcher-switch.md) |
| Um visual novo: cores, papel de parede, dock, colunas, que as chaves de configuração existentes consigam expressar | `themes/<name>/` |
| Um widget ou bloco que possa ser um pequeno app próprio | `addons/<name>/`, como um cartão de módulo que nunca toca em `launcher/` |
| Um launcher inteiro novo, uma reformulação visual pesada, um port para outra plataforma, um `minSdk` menor, novas permissões ou acesso à rede, assumir a tela Início da Fire TV, um padrão alterado para todas as TVs | O seu próprio repositório, mais uma linha em `SHOWCASE.md` |
| Regras de segurança do `PROMPT.md`, a lógica de proteção da tela Início nos scripts, pacotes protegidos, CI e workflows, o limite de tamanho do APK | Abra uma issue para o mantenedor; não mude isso em um PR |

Todo PR é revisado pelo mantenedor e por um bot, que aplicam o `.github/maintainer/MAINTAINER.md`: leia os
vereditos dele antes de um PR que não seja trivial. Mudanças no caminho da tela Início ou de abertura (tecla Início,
inicialização, retorno à tela Início, os scripts de instalação) geralmente ficam retidas até um teste em uma TV de verdade.

## Fluxos de trabalho

Métodos passo a passo em `docs/workflows/`. Leia o que se aplica antes de começar; cada um abre dizendo quando
usá-lo e termina com a verificação a rodar.

- [`tv-list.md`](workflows/tv-list.md): adicionar a lista de debloat de uma TV testada com o `tv.json` dela, ou atualizar uma.
- [`launcher-switch.md`](workflows/launcher-switch.md): adicionar uma opção do launcher desativada por padrão, dentro do limite de tamanho.
- [`translation.md`](workflows/translation.md): adicionar um idioma ao launcher ou preencher strings que faltam em um deles.
- [`theme.md`](workflows/theme.md): adicionar um tema a partir de chaves existentes, com a captura de tela feita em uma TV de verdade.
- [`addon.md`](workflows/addon.md): adicionar um app com cartão de módulo que nunca toca em `launcher/`.
- [`showcase.md`](workflows/showcase.md): listar um projeto que vive em repositório próprio.
- [`press.md`](workflows/press.md): adicionar uma matéria e atualizar as quatro contagens da imprensa.
- [`docs-notes.md`](workflows/docs-notes.md): adicionar uma entrada de solução de problemas ou uma correção do `PROMPT.md`, preservando os fatos fixados.
- [`input-sources.md`](workflows/input-sources.md): diagnosticar ou mudar a troca de entradas HDMI/AV, com a lista de verificação a rodar todas as vezes.
- [`perf-ab.md`](workflows/perf-ab.md): uma verificação opcional de regressões de desempenho em uma mudança do launcher com
  `tools/bench.py`, e como medir uma melhoria ou uma verificação que falhou com traces, um relatório e flame charts.

## Antes de abrir um PR

| Verificação | Comando ou regra |
|---|---|
| Testes, como a CI os roda | `tools/venv/bin/python -m unittest discover -s tests -v` depois de `python3 -m venv tools/venv` e `tools/venv/bin/pip install -r tools/requirements.txt`. Na `main`, a CI define `CLEANYOURTV_STRICT=1`, e o job "README tables" dela confere se as tabelas de TVs e as contagens são o que `tools/gen_tables.py` escreve. No Windows, as suítes que acionam `tools/*.sh` aparecem como ignoradas: elas precisam de um shell POSIX, e a CI as roda. |
| Launcher, se você mexeu em `launcher/` | JDK 17, Android SDK platform 34, build-tools 34.0.0. Em `launcher/`: `./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease`. O lint precisa continuar com zero erros. |
| Limite de tamanho do APK | `launcher/app/build/outputs/apk/release/app-release.apk` precisa ficar abaixo de 655.360 B (640 KB). Linux: `stat -c %s`, macOS: `stat -f %z`. |
| Linhas do README | Uma lista nova adiciona só a própria pasta, com um `tv.json`: as tabelas de TVs, a grade de marcas e as contagens são geradas depois do merge, então não mexa nelas. Um tema tem sua linha em `themes/README.md`; um complemento, em `addons/README.md`. |
| Um assunto por PR | Uma lista de TV nunca pega carona em um PR de recurso do launcher. A lista de um aparelho mais pequenas correções para esse mesmo aparelho podem ser um único PR. |
| Testado em | Diga em qual TV, versão do Android e firmware você testou, na linha "Tested on" do template de PR. |
| TV de verdade | Mudanças no launcher são verificadas em uma TV de verdade, não só no emulador: `tools/tv.py --screenshot shots/after.png DPAD_DOWN`. Direcional a partir de cada borda (Cima, Baixo, Esquerda, Direita). Um botão tratado por um assistente de acessibilidade precisa ser pressionado no controle de verdade, e um force-stop do launcher desliga os assistentes (`docs/TROUBLESHOOTING.md`). |
| Capturas de tela | Toda mudança visual tem uma captura de tela da TV na descrição do PR. |
| Desempenho | Uma afirmação sobre desempenho mostra o `tools/bench.py` antes e depois, mais os números dos traces. Para qualquer outra mudança no launcher, a verificação de regressão de [`docs/workflows/perf-ab.md`](workflows/perf-ab.md) é opcional, mas bem-vinda. |
| Arquivos perdidos | Nenhum arquivo para o qual nada aponta: capturas de tela vão na descrição do PR, não na árvore. |

## Regras rígidas

Nunca faça isto em um PR:

- **Nenhum APK ou binário pré-compilado** no repositório, nem mesmo como artefato de CI. As pessoas compilam a partir do código-fonte.
- **Nada de desinstalar.** Nenhum `pm uninstall` em uma lista ou script. `pm hide` ou `pm block` somente com o
  comando correspondente para desfazer escrito no cabeçalho da lista.
- **Nada de rede no launcher:** nenhuma permissão `INTERNET`, nenhum recurso de rede, nenhuma análise de uso ou telemetria,
  nenhum serviço em segundo plano ou polling, nenhum desfoque ou vídeo. Ele é feito para TVs com 1 GB de RAM.
- **Nenhuma dependência nova no launcher** sem discuti-la antes em uma issue.
- **Nenhuma mudança nas regras de segurança** do `PROMPT.md`, na proteção da tela Início e nas outras verificações de segurança de
  `tools/disable.sh`, `tools/check.py` e `launcher/build-and-install.sh`, nem na lista de pacotes de que a TV
  precisa, sem o mantenedor.
- **Nada de mudar um padrão para todas as TVs.** Um comportamento novo fica desativado até que um tema ou o `config.xml` o ative.
- **É melhor deixar os atualizadores de firmware ativados** (comentados na lista); uma lista que desativa um deles diz
  o motivo no cabeçalho.
- **Nenhuma configuração de DNS privado ou AdGuard, e nenhum script de instalação ou restauração, dentro da pasta de uma lista.** O README
  já tem o extra opcional de DNS; uma nota de que o DNS privado funciona naquela TV é aceitável.
- **Nenhum segredo ou identificador** em commits, listas ou capturas de tela: nada de endereços IP, nomes de Wi-Fi, e-mails de contas,
  números de série, Android IDs, endereços MAC ou chaves do ADB. Use `<tv ip>` ou `192.168.1.50` na documentação.
- **Não edite `.github/workflows/`** nem o limite de tamanho do APK em um PR normal. Um PR cujo conteúdo principal é um novo
  workflow de CI que compila ou publica releases é fechado.
- **Nada de root, nada de contornar a proteção das lojas de apps, nada de builds privados** que outras pessoas não consigam reproduzir a partir deste repositório.
- **Nenhum extra adicionado ao fluxo do PROMPT** além do debloat e do launcher.
- **Não afrouxe o `minSdk`** (26) nem as permissões do launcher; isso é assunto de forks para o `SHOWCASE.md`.
- **Desfoque ou recorte** nomes de Wi-Fi, nomes de pessoas e cidades (a barra superior, o `greeting_name` de um tema) antes que uma
  captura de tela vá para qualquer lugar público. Nenhuma captura das Configurações da TV que mostre contas, e-mails ou nomes de aparelhos.
  De `tools/tv.py --probe`, `getprop` e backups, cite somente o modelo, a versão do Android e o build do firmware.
- **Problemas de segurança são relatados em particular**, como o [SECURITY.md](SECURITY.md) descreve, nunca em uma issue pública.

## Estilo de commits e PRs

- Os títulos são `area: what changed`, em palavras simples, com a issue entre parênteses quando houver uma:
  `examples: add Epson LS800 laser projector (Askey HA90, Amlogic), Android TV 14`,
  `docs: an HDMI row opens any app that claims the channel MIME type (#805)`,
  `Launcher: show_inputs_pill, to hide the Inputs pill`. A área é a pasta ou o arquivo em que a mudança está:
  `examples`, `Launcher`, `docs`, `tools`, `tests`, `themes`, `addons`, `SHOWCASE`, `README`, `Press`.
- O corpo é uma ou duas frases sobre o que mudou e a TV em que foi testado, seguidas da lista de verificação do template.
  `Fixes #N` ou `Closes #N` quando resolver uma issue.
- Um assunto por PR. Pequeno está ótimo. Seja gentil nas revisões.
- As contribuições são publicadas sob a licença MIT do repositório.

## Onde perguntar

Perguntas vão para o [GitHub Discussions](https://github.com/Gathin23/cleanyourtv/discussions); bugs, listas de TV e
ideias que precisam de uma mudança no launcher ou de uma nova dependência vão primeiro para uma issue, com os templates de
`.github/ISSUE_TEMPLATE/`.
