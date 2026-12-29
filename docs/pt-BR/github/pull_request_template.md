> Tradução para o português do Brasil de [.github/pull_request_template.md](../../../.github/pull_request_template.md). Em caso de divergência, prevalece a página em inglês.

<!-- Obrigado. Uma ou duas frases sobre o que isto muda e em qual TV foi testado são suficientes. -->

**Testado em:** <!-- modelo, versão do Android e a string de build que a TV informa (Settings > About, ou o
valor de `getprop ro.build.display.id`); escreva "no TV - unit tests only" quando nenhum aparelho foi usado -->

### Se isto adiciona ou muda uma lista de TV
- [ ] `examples/<brand>-<model>/debloat.txt`, com cabeçalho informando modelo, versão do Android e build do firmware
- [ ] Somente pacotes que eu realmente desativei e com os quais convivi; tudo o que precisei reativar está anotado
- [ ] `examples/<brand>-<model>/tv.json` com a TV, o sistema, a marca e as notas; nada alterado fora da minha pasta (as tabelas do README são geradas a partir dele)
- [ ] Nada na lista desinstala

### Se isto mexe no launcher
- [ ] Verificado em uma TV de verdade, captura de tela anexada
- [ ] Direcional testado a partir de cada borda (Cima, Baixo, Esquerda, Direita)
- [ ] Nenhuma rede, nenhum serviço em segundo plano, nenhuma permissão nova
- [ ] Strings novas em `values/strings.xml` e nas outras pastas `values-*`
- [ ] Tudo o que é específico da TV está em `config.xml` ou em um tema, não no código

### Se isto adiciona ou muda um tema
- [ ] `themes/<name>/config.json` e `themes/<name>/screenshot.jpg`: a tela inicial em uma TV de verdade com o tema, JPEG 1280×720 com menos de 300 KB
- [ ] Uma linha em `themes/README.md` mostrando a captura de tela

### Se isto adiciona uma chave de tema (uma opção)
- [ ] Uma captura de tela da chave em uma TV de verdade e a linha dela em `docs/switches.md`

### Se isto adiciona um complemento
- [ ] `addons/<name>/screenshot.jpg`: o complemento em uma TV de verdade, JPEG 16:9 com menos de 300 KB, exibido na linha dele em `addons/README.md`
