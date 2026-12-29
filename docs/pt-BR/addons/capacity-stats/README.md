> Tradução para o português do Brasil de [addons/capacity-stats/README.md](../../../../addons/capacity-stats/README.md). Em caso de divergência, prevalece a página em inglês.

# Capacity Stats

Cartão de módulo opcional e independente para Android TV (Estatísticas de capacidade), mantido por [lionlev21](https://github.com/lionlev21).
Compile com o JDK 17 e o Android SDK 34: `./gradlew testReleaseUnitTest lintRelease assembleRelease`.
Os pequenos scripts gradlew reutilizam o wrapper do Gradle fixado no repositório, com esta pasta como projeto;
nenhum JAR do wrapper é copiado para o complemento e nenhum código-fonte do launcher é incluído. Mantenha esta
pasta dentro do repositório ao compilar. Instale o APK que você compilou com o ADB ou com o instalador de sua
preferência. Nenhum binário ou APK pré-compilado entra no repositório.

O launcher descobre o cartão de módulo estático e pergunta se deve mostrá-lo. Abrir o cartão mostra
leituras ao vivo neste app. A especificação 1 dos módulos tem legendas estáticas: ela não consegue mostrar
contadores ao vivo na tela inicial. Não é preciso mudar o launcher. Interface em inglês, hebraico, italiano,
espanhol e português do Brasil. As leituras são atualizadas a cada dez segundos só enquanto esta tela está em primeiro plano; nenhum
serviço em segundo plano sobrevive à saída dela.

## Monitor

Um painel em estilo de terminal mostra a identidade do processador informada pelo firmware, as ABIs de app
disponíveis e o número de núcleos, barras de RAM/armazenamento, e os processos do Android ordenados pela última
amostra de proportional set size (PSS). A coluna TEMPO mostra há quanto tempo o Android fez a medição, o, que pode ter minutos
mesmo quando o painel acabou de ser atualizado. PSS não é RSS nem uma contagem de toda a RAM, e os processos
nativos fora do ActivityManager não são incluídos. Cima/Baixo rola a lista de processos; Voltar sai do monitor.
Processos que ainda não têm uma amostra PSS positiva, principalmente logo depois de ligar, aparecem com um traço
em PSS, porcentagem e idade, depois das linhas medidas. Eles não são apresentados como uso zero de RAM.

A identidade de hardware da CPU é separada da utilização: na TCL testada aqui o Android bloqueia os
contadores globais de CPU para apps comuns, então o monitor não exibe uma porcentagem inventada.

## Fechar apps em segundo plano

Ao selecionar **Fechar apps**, o complemento atualiza o diagnóstico e lista os aplicativos de TV habilitados que
possuem processos em memória, incluindo a tela inicial e apps pré-instalados como o YouTube. Processos em cache contam
como residentes; isso não significa que um app esteja reproduzindo algo ou visível. Apps sem processo, apps
desativados e apps com parada forçada são omitidos. A tabela de processos também inclui serviços ativos sem
ícone na TV. No Android 8–13, selecione os apps elegíveis, revise
os nomes e confirme para solicitar `ActivityManager.killBackgroundProcesses` para esses pacotes.
Nada vem selecionado por padrão. O Android decide quais processos em segundo plano podem ser encerrados e pode
reiniciá-los; a API não informa o sucesso por app. O resultado mostra a contagem de solicitações/recusas e
retratos da RAM disponível antes/depois, não uma afirmação de memória economizada. Uma contagem zero de erros de
permissão não prova o fechamento: o firmware pode rejeitar a solicitação em silêncio. **Configurações do app**
está disponível nas caixas de diálogo de revisão e de resultado: escolha um app selecionado para abrir a página
de detalhes dele no Android e depois use **Forçar parada** com o controle. Essa é uma ação manual nas
Configurações, nunca uma parada forçada privilegiada feita pelo Capacity Stats. Amostras PSS antigas podem
continuar no monitor até o Android coletar novas.

**Exceções** lista os apps de TV residentes no momento e guarda localmente os apps marcados. As exceções
existentes continuam salvas quando o app delas é encerrado. Apps em exceção continuam visíveis com um rótulo de
exceção, mas não podem ser selecionados para fechamento. Isso não impede o Android de recuperar a memória deles.
A tela inicial, o próprio monitor, a infraestrutura do Android/TCL/launcher/Cast e o Tatami continuam visíveis
com um rótulo de protegido e não podem ser selecionados. Apps de streaming pré-instalados, como o YouTube, podem
usar o caminho manual pelas Configurações; as solicitações diretas continuam restritas a apps que não são do
sistema. Um novo retrato também é verificado antes de solicitar o fechamento ou abrir os detalhes de um app. A
limpeza é bloqueada enquanto se detecta reprodução de áudio; essa verificação não consegue identificar
toda sessão de reprodução silenciosa. Não há limpador automático, parada forçada, exclusão de dados nem limpeza
de cache em disco. O Android 14+ leva a seleção direto às configurações do app, porque a API pública não consegue
fechar outros apps. Alguns firmwares mais antigos trazem a mesma restrição: a TCL 65QM751G testada aqui
registra `Invalid packageName` no log e mantém vivo o PID de destino, apesar de informar Android 12. Use o
caminho manual pelas Configurações nesse firmware; as solicitações diretas não têm efeito ali.

A partir de qualquer um dos botões de ação, Baixo entra na primeira linha de processo. Cima na primeira linha
volta às ações, e Baixo na última chega a Voltar. Cima em Voltar entra de novo na primeira linha.
Atualizar a tabela preserva o PID em foco quando possível.
Os botões e as linhas de processo usam um foco verde vivo com texto escuro; as listas das caixas de diálogo usam
um contorno verde que desaparece quando o foco vai para um botão da caixa. As exceções marcadas independem do foco.

## Permissões

Sem rede, telemetria, anúncios ou serviço em segundo plano. Lê o
/proc/meminfo local e a capacidade do sistema de arquivos de dados. A RAM disponível/total e a usada/total têm
rótulos separados; "usada" é o total menos a disponível, não o RSS dos processos. Em kernels antigos, a
disponível é estimada como MemFree + Buffers + Cached, limitada por MemTotal. Valores ausentes/inválidos são
omitidos.

| Permissão | Por quê |
|---|---|
| `DUMP` | Ler as amostras de diagnóstico de processos/PSS do ActivityManager. |
| `PACKAGE_USAGE_STATS` | O Android também exige acesso às estatísticas de uso para esse dump de diagnóstico. |
| `KILL_BACKGROUND_PROCESSES` | Solicitações manuais para fechar apps selecionados em segundo plano no Android 8–13; uma permissão normal, concedida na instalação. |

Os totais de RAM e armazenamento funcionam sem essas concessões; a classificação de processos precisa das duas.
Conceda uma vez a partir da raiz do repositório enquanto o ADB está autorizado e depois feche a depuração de
novo; não é preciso root nem uma conexão ADB permanente. O firmware pode restringir o diagnóstico mesmo com
essas permissões.

```powershell
$env:TV_HOST = '<tv ip>'
.\tools\venv\Scripts\python.exe -I tools\tv.py 'pm grant com.lionlev.tv.capacity android.permission.DUMP'
.\tools\venv\Scripts\python.exe -I tools\tv.py 'pm grant com.lionlev.tv.capacity android.permission.PACKAGE_USAGE_STATS'
```

Desfaça o acesso de diagnóstico com `pm revoke com.lionlev.tv.capacity android.permission.DUMP`
e `pm revoke com.lionlev.tv.capacity android.permission.PACKAGE_USAGE_STATS` pela mesma ferramenta.

## Validação

Testado em uma **Sony KD-50X85J com Android TV 12**.

6 testes de JVM, lintRelease e o build de release passaram. Em hardware real foram verificadas as duas proporções de RAM, o armazenamento, a direção do texto em hebraico, o reconhecimento do cartão de módulo e a parada do worker ao apertar Voltar.

O monitor em estilo de terminal também foi testado em uma **TCL 65QM751G, Android 12**, firmware
`STT2.230203.001 release-keys`: identidade do processador, classificação por PSS e idade da amostra, concessões
de diagnóstico que persistem depois de reiniciar. 11 testes de JVM e o build de release passam; o lint informa
zero erros.

Versão 1.2: 14 testes de JVM, lintRelease (zero erros) e assembleRelease passam. Na mesma TCL,
foram verificados Baixo entrando na linha 1, a persistência das exceções ao reabrir, o filtro de exceções e
a abertura dos detalhes do app selecionado. Uma parada forçada manual do Weather pelas Configurações removeu o
PID dele; reabrir o Weather funcionou. A solicitação pela API pública foi rejeitada por esse firmware, como
observado acima.

Versão 1.3: 16 testes de JVM, lintRelease (zero erros) e assembleRelease passam. Na TCL foram verificados
o foco de botões/processos/listas, a entrada na linha 1, a tela inicial mostrada como protegida, e o YouTube
mostrado depois de aberto e omitido depois de uma parada forçada manual pelas Configurações. O seletor usa um
novo retrato dos processos em execução.
