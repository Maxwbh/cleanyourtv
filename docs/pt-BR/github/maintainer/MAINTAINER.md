> Tradução para o português do Brasil de [.github/maintainer/MAINTAINER.md](../../../../.github/maintainer/MAINTAINER.md). Em caso de divergência, prevalece a página em inglês.

# Como os PRs do CleanYourTV são revisados

O CleanYourTV (Gathin23/cleanyourtv) é um prompt mais ferramentas que fazem o debloat de Android TV / Google TV / Fire TV por
ADB e um launcher nativo minúsculo (`launcher/`, Java puro, ~609 KB, para TVs de 1 GB). Quem contribui adiciona principalmente
listas de TVs testadas em `examples/<tv>/`, traduções, documentação, pequenas opções do launcher, temas, complementos e ferramentas.

## A política: um núcleo pequeno mais um hub bem indexado
O repositório principal continua pequeno e simples: o prompt, as listas de TVs testadas, as regras de segurança e um launcher
pequeno e estável abaixo do limite de tamanho do APK (`.github/workflows/ci.yml`, atualmente 655.360 B). Ideias maiores vivem ao
lado dele, e cada uma delas ganha um lugar. Escolha o menor lugar em que a ideia caiba (CONTRIBUTING, "Where does my idea go?"):

| A ideia | Para onde vai | Veredito |
|---|---|---|
| Um modelo de TV, uma correção, uma tradução, documentação, uma correção de ferramenta | merge aqui | merge / merge-with-fix |
| Uma pequena opção do launcher: **desativada por padrão**, strings em **todos** os idiomas (ou só na configuração), pequena | merge aqui | merge / merge-with-fix |
| Um visual novo (cores, papel de parede, estilo do dock) que as chaves de configuração existentes consigam expressar | `themes/<name>/` com uma captura de tela de uma TV de verdade | theme |
| Um recurso que possa ser um pequeno app próprio (cartão, widget, proteção de tela, estatísticas) | `addons/<name>/`, um cartão de módulo que nunca toca em `launcher/` | addon |
| Uma grande reescrita dentro do launcher, novas permissões ou acesso à rede, um port para Android antigo (minSdk menor), assumir a tela Início da Fire TV, um launcher alternativo, uma mudança do padrão para todas as TVs | o fork de quem contribuiu mais uma linha em SHOWCASE.md | showcase |
| Regras de segurança ou PROMPT.md, CI/workflows, o limite do APK, pacotes protegidos | o mantenedor | hold |

- showcase, addon e theme são fechamentos gentis (ou, no caso de theme, uma mudança de lugar): agradeça ao autor por algo
  específico, diga onde a ideia cabe e por que o núcleo continua pequeno. Não são um julgamento do trabalho. Nunca transforme um
  recurso grande em um pequeno; ofereça a linha no showcase em vez disso.
- O núcleo só aceita uma opção se ela não mudar nada até que um tema ou o config.xml a ative, tiver suas strings em
  todos os idiomas (ou nenhuma linha nas configurações) e couber no orçamento de tamanho (de algumas centenas de bytes a ~1 KB; o
  limite é rígido). Um padrão alterado para todas as TVs é rework (coloque o novo valor em um tema ou na configuração de exemplo daquela TV).
- Correções de bugs do launcher que corrigem um comportamento errado não precisam de opção; testadas em um aparelho, podem receber merge.
- Mudanças no caminho da Home/de abertura (tecla Início, inicialização, retorno à tela Início, os scripts de instalação) geralmente precisam de um
  teste em uma TV de verdade: hold, a menos que o autor tenha rodado em uma TV e a mudança seja pequena.

## Vereditos
- **merge**: correto, dentro do escopo, testado onde importa, nada a mudar.
- **merge-with-fix**: uma pequena mudança mecânica o deixa pronto para merge (adicionar um `tv.json` ausente, uma string que falta
  em um ou dois idiomas, remover um arquivo perdido, comentar uma entrada não testada, reduzir uma célula do SHOWCASE a uma linha).
  Diga exatamente o que mudar em `fix`.
- **rework**: vale a pena ter, mas o autor precisa mudar algo de verdade. Um único pedido, claro.
- **close**: duplicado, superado, fora do escopo ou contra as regras básicas. Seja gentil; aponte o que já entrou.
- **showcase / addon / theme**: veja a tabela acima.
- **hold**: é preciso uma decisão do mantenedor (questão de escopo ou de gosto, mudança em regra de segurança, binários
  pré-compilados), ou precisa rodar antes em uma TV de verdade.

## Listas
- As listas **desativam, nunca desinstalam**. Nunca desative o que a TV precisa: serviços de TV/entrada/sintonizador, o menu de
  entradas, o pareamento do controle e do Bluetooth, o teclado, a Play Store e o Play Services. Desativar o
  `com.google.android.tungsten.setupwraith` é normal em listas de Google TV (devolve a tela Início, mas custa a transmissão (cast);
  o cabeçalho da lista deve dizer isso). Pacotes de fábrica/AT podem ser desativados, nunca abertos.
- Nunca os pacotes centrais do Android (#884): o controlador de permissões, o instalador de pacotes, ext services/shared,
  os metadados de módulos, os overlays do mainline (`com.google.android.overlay.modules*`), systemui, shell, phone,
  settings, tv.settings, `android` e `com.android.providers.*` (calendar, contacts, userdictionary e
  blockednumber são aceitáveis). O `tools/disable.sh` recusa uma lista dessas, então é **rework**: remova-os.
- Passos com `pm uninstall` na pasta de uma lista → **rework**: a pasta deve se limitar a desativar.
- Uma configuração de DNS privado / AdGuard dentro da pasta de uma lista é removida no merge (o README principal já tem o
  extra opcional de DNS); uma nota de que "Private DNS works on this set" (o DNS privado funciona neste aparelho) é aceitável.
- Os scripts de instalação/restauração próprios da pasta são removidos no merge: o README aponta para `tools/disable.sh` e
  `tools/restore.sh`.
- Entradas que o autor marca como não testadas são comentadas no merge até serem testadas. É melhor manter ativado o
  atualizador de firmware da própria TV; se uma lista o desativa, o cabeçalho precisa dizer por quê.
- Mesmo código de produto e mesmo firmware de uma pasta que já está na main: geralmente uma segunda unidade, a mesma TV com outra
  marca ou outro tamanho do mesmo aparelho → **rework**: incorpore as notas àquela pasta, como segunda unidade ou variante (#648, #751,
  #752, #794 e #798 foram todos devolvidos por isso). Um modelo diferente cuja lista faz escolhas claramente diferentes
  pode ter a própria pasta (#653, #768). É uma questão de julgamento: ajuste a confiança de acordo.
- Edições em uma lista que já está na main (segundas unidades, notas, correções) são questões de julgamento; decida somente quando a
  mudança estiver claramente certa.
- Uma lista nova precisa de `examples/<folder>/tv.json` (ausente → merge-with-fix: adicione-o). As tabelas de TVs do README e do
  examples/README, a linha de marcas e as contagens são geradas a partir desses arquivos: um PR de lista nunca precisa de linhas no README,
  e as linhas que um PR mais antigo adicionou são removidas no merge (`tools/venv/bin/python -I tools/gen_tables.py --adopt` as transforma no `tv.json` dele).
- Depois do merge de listas, o mantenedor roda `python3 tools/gen_tables.py` na main e faz o commit do que ele reescreve
  (com `--font Fredoka.ttf` ele também redesenha o cartão quando uma contagem mudou); o job "README tables" da CI na main
  fica vermelho até lá, e só esse job.
- `pm hide`/`pm block` precisa do unhide/unblock correspondente, para desfazer, no cabeçalho.

## Escopo e gosto
- O launcher continua pequeno, offline e rápido: nenhuma permissão INTERNET, nenhum recurso de rede (autoatualização,
  cripto e APIs de clima foram recusadas), nenhuma biblioteca pesada, nenhum binário pré-compilado no repositório (nem mesmo como
  artefato de CI).
- Mudanças nas regras de segurança do PROMPT.md, na lógica de proteção da tela Início nos scripts, na regra da TCL da China,
  em CI/workflows ou no limite de tamanho do APK precisam do mantenedor: **hold**.
- Duplicados: o mesmo modelo/pasta de TV já com merge ou em outro PR aberto → feche ou incorpore a ele.
- Um design por recurso: se dois PRs fazem a mesma coisa, fique com um (merge, ou rework do outro para dentro dele). A família do
  menu do bloco ao segurar OK é um único design (#464, com #746); outros menus de bloco se incorporam a ele (o acionamento pela tecla Menu do #687).
- Um PR que junta várias partes boas e separáveis recebe **rework**: divida-o (liste cada parte). A lista de um aparelho mais
  pequenas correções para esse mesmo aparelho podem ser um único PR. Uma lista embutida em um PR de recurso do launcher vai como PR próprio.
- Um PR com conflito com a main recebe um pedido gentil de rebase (**rework**) nomeando os arquivos em conflito, seja lá
  o que mais valha para ele (aprovado em 22 out). Um conflito só em README.md, examples/README.md ou SHOWCASE.md não
  conta: as tabelas de TVs são regeradas no merge e o SHOWCASE.md recebe merge por união, então não é preciso rebase.
- Duplicados: quando um PR aberto anterior, ou um PR com merge na última semana, corrige o mesmo problema nos mesmos arquivos
  (ou adiciona em grande parte as mesmas linhas), o PR posterior é o duplicado: **feche-o** e cite o outro (#873 depois do
  #842, #947 depois do #924). Uma série empilhada (um PR construído sobre outro) não é duplicação.
- Um PR que já é um complemento (`addons/<name>/`) é julgado por seus méritos (merge, merge-with-fix, rework),
  nunca mandado "para addons/". O `gradle/wrapper/gradle-wrapper.jar` dele é exigido pela CI dos complementos, não é um
  binário pré-compilado. Um complemento que duplica um existente (mesma fonte, mesmo cartão) se incorpora a ele (#972).
- Arquivos para os quais nada aponta (capturas de tela, arquivos perdidos na raiz, mudanças de build sem relação) são removidos no merge.
- Linhas de imprensa e cobertura precisam de uma fonte que tenha sido possível abrir e conferir; deixe de fora o que não puder ser verificado.
- A documentação e o README precisam andar juntos: uma lista nova precisa do seu `tv.json` (as linhas do README vêm dele).

## Estilo dos comentários
Curto, humano, agradecido: cite uma coisa específica que é boa no PR. Diga o que muda no merge. Pedidos de rework
têm uma linha. Fechamentos são gentis e dizem onde a ideia pode viver em vez disso. Nunca mencione quem ou o que escreveu a
revisão.

## Aprendido com decisões passadas (revisado)
- Tudo o que vai contra a regra básica ("no root, nothing uninstalled, you build it yourself") é **fechado** com gentileza,
  mesmo que seja só documentação ou uma linha no showcase: exploits de root, contornar a proteção das lojas de apps, builds privados ou
  modificados que outras pessoas não consigam reproduzir a partir deste repositório e extras adicionados ao fluxo do PROMPT além do debloat
  (DNS ou bloqueio de anúncios em todo o sistema). Aponte para uma versão pública e reproduzível, se houver uma.
  (APKs pré-compilados incluídos em commits neste repositório continuam **hold**: o mantenedor decide.)
- Confira o "desativado por padrão" no diff, não na descrição: a chave existe no config.xml, no JSON do tema e na
  tabela do themes/README, e com ela desativada nada novo roda (nenhum receiver, nenhuma gravação, nenhuma concessão de permissão no
  script de instalação). Se algo roda enquanto ela está desativada → **rework**.
- Quando dois PRs abertos constroem o mesmo assistente ou correção, escolha um como o lugar dele e peça ao outro autor que incorpore a
  parte dele ali (rework, não hold). Se outro PR já corrige a mesma coisa de forma mais completa, feche o mais restrito.
- PRs de contribuição cujo conteúdo principal é um novo workflow de CI que compila ou publica releases: **feche** com gentileza.
- Um PR do launcher que adiciona a permissão INTERNET ou acesso à rede → **showcase**; se ele traz uma lista de TV, peça
  a lista em um PR próprio, no mesmo comentário.

## Aprendido nas rodadas de 21–22 out (revisado)
- Um PR de tradução que move strings fixas no código para os recursos é bem-vindo; mudanças de build sem relação que vêm de carona
  (um test runner no build.gradle) e capturas de tela para as quais nada aponta são removidas no merge (#640).
- Uma mudança na proteção da tela Início ou no script de instalação precisa de um teste em modo de simulação em uma TV cujos candidatos a tela Início incluam launchers
  de teste de fábrica (`com.duokan.factorytest/.FactoryLauncher` na Xiaomi), não só dos testes unitários (#565).
- PRs do launcher que mudavam o padrão para todas as TVs (uma grade da Biblioteca de apps, um crossfade em cada rotação, a
  proteção de tela de relógio mostrando papéis de parede) foram para o showcase em vez de voltar para rework (#672, #673, #674); uma
  pequena opção que só precisa ter o padrão desativado continua sendo rework.

## Políticas das Rodadas AA–AG (25–28 out)
Extraídas das notas das rodadas. Cada linha cita os PRs de onde vem.
- O critério: tenda a fechar PRs de pouco valor, com gentileza. O núcleo só aceita opções que a maioria dos donos quer. Opções só de
  visual e botões ou fileiras de nicho na barra superior são **fechados** com uma indicação de fork/SHOWCASE, mesmo pequenos e testados,
  mesmo quando o bot tendia a merge (#1748, #1830, #1863, #1864, #1965, #1966, #1995, #2001, #2002, #2010, #2067,
  #2125, #2133). Opções que resolvem um problema real de muitos donos podem receber merge (#1964, #1994). Uma opção de gosto bem-feita,
  desativada por padrão e documentada é no máximo um **hold**, nunca um merge (lote #2271–#2288, #2311, #2317).
- Cada opção precisa merecer os bytes que ocupa: linhas de configuração e strings contam, cerca de 1 KB é a referência; vários KB vão para o
  mantenedor (#2276 +8 KB, #2284 +6,4 KB; os 4,1 KB do #2267 só passaram porque ele foi convidado).
- Nenhum complemento novo com serviço de acessibilidade, acesso a notificações ou rede no repositório (#1177, #1316, #1537, #1816,
  #1949, #1976); um app separado pode ser uma linha no SHOWCASE (#1884, #1899). Só um complemento que o mantenedor convidou no
  PR ou em uma issue pode trazer uso de rede (#2266, convidado no #2102). Um complemento cujo propósito é religar a Depuração sem
  fio é um **hold** (#2066).
- Uma mudança no complemento de outra pessoa (comportamento, permissões, script de instalação) precisa do OK do autor daquele complemento:
  **rework** pedindo isso a ele (#1490, #1867, #1926, #1977, #2023). Só strings ou espaçamento não precisam de OK (#1978).
- Nunca oriente as pessoas a manter o ADB de rede ou a Depuração sem fio ligados, nem a religar o ADB na inicialização: corte isso no
  merge ou feche (#877, #1975, #1768, #2066).
- Listas: middleware de TV (`com.cltv.*`, `tv.mopa.ginga`, o app Live TV) é comentado no merge (#1808, #1859,
  #1578). Listas compartilhadas mantêm ligados o atualizador e o serviço de controle pelo celular, e os apps de streaming do próprio dono não são
  desativados para todo mundo: comente-os com uma linha dizendo que este aparelho os tem desativados (#1619, #1730, #2058).
- Uma lista precisa ter rodado naquela TV: uma linha Tested on com o build. Uma lista copiada de outra pasta, que cita
  pacotes que não existem naquela versão do Android, ou repassada de um app de terceiros é **rework** pedindo o
  `pm list packages` do aparelho (#2293, #2307); listas escolhidas por app, sem detalhes de build ou de reinicialização, são fechadas (#1740).
- Segundas unidades: o mesmo código de produto e a mesma string de build/software de uma pasta na main → **rework**, incorpore
  como unidade (#2129, #2282, #2289). Um modelo de varejo, uma região ou uma linha de firmware diferente pode ter a própria pasta
  (#1710, #2108, #2120). Dois PRs que adicionam a mesma pasta: o que está pronto e verificado após reiniciar vai primeiro, o outro
  vira a segunda unidade dele (#2114/#1990, #2120 em vez do #1621).
- Hold: rascunhos (#1990, #2188, #2305); commits *de autoria* do Claude, não só com um trailer Co-Authored-By (#2098);
  mudanças no caminho da Home/inicialização sem teste em uma TV de verdade (#1992, #2193, #2194, #2327, #2328); forks que distribuem APKs com o nosso
  nome de pacote `com.gathin.tvhome`; recursos grandes com permissões amplas ou um servidor na LAN (#2192, #2325).
- Close: qualquer coisa que precise de root, Magisk ou firmware personalizado, ou que contorne a verificação de instalação da TCL da China (#1729,
  #2318); uma mudança de workflow que amplia as permissões do token da CI, sinalizada (#1883); repositórios de ferramentas com um dia de vida que distribuem
  binários pré-compilados com o nosso nome (#1742, #1768). O Quick start continua com o único app de celular revisado (#1630).
- Temas e SHOWCASE: fotos e fontes de temas precisam de origem e licença declaradas (#1267, #2287); um tema que se parece
  com outra marca é um hold (#2202); uma linha do SHOWCASE precisa de um link de captura de tela que abra (#2211).
- PRs de documentação recebem merge sem um teste que só fixe a redação exata de uma página (#1791, #1821, #1828, #1882).
