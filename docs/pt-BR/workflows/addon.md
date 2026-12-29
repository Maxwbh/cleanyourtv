> Tradução para o português do Brasil de [docs/workflows/addon.md](../../workflows/addon.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Adicionar um complemento

**Quando usar:** um widget ou bloco que pode ser um pequeno app próprio, exibido por um cartão de módulo.

Uma mudança em um complemento que já está aqui precisa do OK do autor quando é uma grande reformulação, uma
nova permissão ou um script de instalação alterado: diga o que você quer mudar e peça o OK em um comentário no
pull request, já que é isso que a revisão de um PR desses pede. Uma correção pequena, ou uma mudança pedida em
uma issue, não precisa de OK.

1. Crie `addons/<name>/` como um projeto Gradle próprio (`settings.gradle`, ou `settings.gradle.kts` como o
   `addons/tv-hub` traz - `tests/test_addons.py` aceita qualquer um dos dois -, seus próprios wrappers
   `gradlew` e `gradlew.bat` e um módulo `app`), com nome de pacote próprio. Copie os dois wrappers de um
   complemento que já está aqui: a compilação dos complementos usa `./gradlew` no macOS e no Linux e
   `gradlew.bat` em um Prompt de Comando, e `tests/test_addons.py` recusa uma pasta em que falte qualquer um
   deles. Os scripts não são o wrapper inteiro: `gradlew` executa `gradle-wrapper.jar` e lê
   `gradle-wrapper.properties` da pasta gradle ao lado dele, então só os dois arquivos param em uma classe
   ausente - copie esses dois também, ou use os `gradlew` e `gradlew.bat` de quatro linhas que vários
   complementos trazem, que entregam a compilação ao `launcher/gradlew` com `-p` e não precisam de jar. Copie
   também o `build.gradle` da raiz: o `plugins { id 'com.android.application' }` do módulo `app` não traz
   versão, e é nesse arquivo que a versão do plugin é declarada, com `apply false`.
2. Copie também para a pasta o `.gitignore` de um complemento vizinho, para que uma compilação não deixe nada
   para commitar: ele mantém fora do git a saída do Gradle e o arquivo local.properties que o Android Studio
   grava com o caminho do seu próprio SDK. `tests/test_addon_local_properties_ignored.py` pergunta ao git sobre
   cada um deles.
3. Ele conversa com o launcher apenas pelo contrato de cartões de módulo (`docs/modules.md`,
   `docs/specs/card.md`). Nada em `launcher/` muda, e `launcher/` nunca menciona `addons/`. Se a ideia precisa
   de uma mudança no launcher, não é um complemento: abra uma issue.
4. O `README.md` dele tem uma seção Permissions (Permissões) que lista cada permissão e o motivo, com os nomes
   que o `AndroidManifest.xml` usa (`RECEIVE_BOOT_COMPLETED`, `SYSTEM_ALERT_WINDOW`), além de qualquer acesso à
   rede ou serviço em segundo plano. Nada de telemetria sem opt-in, nada de anúncios, arte de sua autoria.
5. Adicione `addons/<name>/screenshot.jpg`: o complemento em uma TV real, o cartão dele na grade ou a própria
   tela, um JPEG, 16:9 (1280x720 é mais que suficiente) e com menos de 300 KB, com nomes de Wi-Fi e qualquer
   coisa pessoal desfocados. `tests/test_addons.py` falha sem ele.
6. Adicione uma linha à tabela em `addons/README.md` com link para `<name>/`, com a TV em que ele foi testado,
   as permissões que o manifesto pede na coluna Permissions (com as palavras que a tabela já usa:
   "start at boot", "overlay") e a captura de tela na coluna Screenshot da linha. `tests/test_addons.py`
   confere a linha e a pasta, e `tests/test_addon_permissions_index.py` cobra que a página do próprio
   complemento e essa coluna batam com o manifesto.
7. Nada de APKs no repositório. `tests/test_addons.py` confere tudo isso; `.github/workflows/addons.yml`
   compila os complementos que mudaram com `./gradlew --no-daemon assembleRelease`.

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
