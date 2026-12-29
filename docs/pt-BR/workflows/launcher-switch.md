> Tradução para o português do Brasil de [docs/workflows/launcher-switch.md](../../workflows/launcher-switch.md). Em caso de divergência, prevalece a página em inglês.

# Workflow: Adicionar uma opção do launcher desligada por padrão

**Quando usar:** um comportamento ou visual do launcher que as chaves de configuração existentes não conseguem
expressar.

O núcleo só aceita uma opção se ela não mudar nada até que um tema ou o `config.xml` a ligue:

1. Adicione a chave a `launcher/app/src/main/res/values/config.xml` com um comentário que diga o que ela faz e
   que um tema pode defini-la, com o padrão desligado (`false`, `0` ou o comportamento atual).
2. Leia-a em `launcher/app/src/main/java/com/gathin/tvhome/Config.java`, do recurso e do JSON do tema, do jeito
   que chaves existentes como `show_stats` são lidas.
3. Adicione uma linha à tabela Keys em `themes/README.md`, e a linha da captura de tela da chave em
   `docs/switches.md` (`docs/switches/<key>.jpg`, de uma TV real com a chave ligada: 16:9, menos de 300 KB,
   coisas pessoais desfocadas); `tests/test_switches.py` recusa uma linha em Keys sem essa outra, então as duas
   vão no mesmo pull request e a aba Switches do site a pega dali.
4. Se ela acrescenta uma linha às Configurações do launcher, ponha os textos dela em
   `launcher/app/src/main/res/values/strings.xml` e em todas as pastas `values-*`, e cite a linha na lista de
   `docs/launcher.md` com as linhas que a página mostra (em **Launcher settings and the default home**), com o
   rótulo que a TV exibe: `tests/test_launcher_settings_rows.py` lê o layout e os textos, então uma linha que ele
   não encontra nessa lista falha com `[('demoSwitch', 'Demo switch')] != []`.
5. Com a chave desligada, nada novo é executado: nenhum receiver, nenhum serviço, nenhuma gravação, nenhuma
   concessão de permissão no script de instalação. O bot confere isso no diff, não na descrição.
6. Adicione um teste unitário de JVM em `launcher/app/src/test/java/com/gathin/tvhome/` para qualquer lógica que
   possa ser testada sem uma TV.
7. Mantenha-a pequena e meça o espaço antes de projetá-la: o teto do limite está em
   `.github/workflows/ci.yml`, e sobra pouco abaixo dele, então compile o launcher e subtraia desse teto o tamanho
   do APK, em vez de partir do número arredondado que as páginas principais mostram. Uma opção precisa ser
   minúscula, e pode nem caber - o espaço que resta vai primeiro para correções de comportamento errado, então
   uma preferência que não cabe pertence a um fork com uma linha no `SHOWCASE.md`. Diga no pull request quanto
   ela custa em bytes. O tamanho também aparece nas páginas principais, então uma opção que o altere atualiza
   `STATS` em `tools/readme_stats.py` - o número com que `docs/card.jpg` é desenhado e que o texto alternativo de
   cada página descreve - e o `about N KB` em cada `README*.md` que mostra esse cartão: o texto alternativo dele,
   a linha `launcher/build-and-install.sh` da tabela Tools e a primeira frase da seção Launcher, com as palavras
   de cada página.
8. Verifique em uma TV real com a opção ligada e desligada, com o direcional a partir de cada borda, e anexe
   capturas de tela.
9. Se puder, rode a verificação de regressão de [`perf-ab.md`](perf-ab.md) com a opção ligada: uma medição de
   base antes de começar, a sua build depois, e os números no PR. É opcional, mas bem-vinda.

Qualquer coisa específica de uma TV vai no `config.xml` ou em um tema, não no código. Uma correção de bug que
conserta um comportamento errado não precisa de opção. Uma opção também não traz uma permissão nova: o launcher
compartilhado tem as de que seus recursos precisam, e uma que peça outra no manifesto pertence a um fork com uma
linha no `SHOWCASE.md`, do mesmo modo que o passo 7 trata uma opção grande demais para o limite de tamanho - estar
desligada por padrão não faz com que ela caiba. Nenhuma dependência nova em `launcher/app/build.gradle` sem uma
issue antes.

Depois, rode os testes com o venv do checkout: `tools/venv/bin/python -m unittest discover -s tests -v`.
[O bloco "by hand" (manual) do `README.md`](../../../README.pt-BR.md) o cria, e é nele que `tools/requirements.txt` põe o
`adb_shell` que a suíte importa - com o `python3` do sistema essas verificações são puladas e a execução ainda diz
OK. As verificações de imagens, cartão e papéis de parede também precisam do Pillow:
`tools/requirements-perf.txt` o acrescenta e, sem ele, elas aparecem como puladas, não como falhas.
