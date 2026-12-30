> Tradução para o português do Brasil de [examples/skyworth-8n05-q30/README.md](../../../../examples/skyworth-8n05-q30/README.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 8N05 Q30 / 65Q30 (Coocaa CCOS, Android 8.0)

Um aparelho Coocaa do mercado chinês cuja Home não pode ser substituída e cujo debloat não sobrevive a um boot. A
lista vale a pena mesmo assim: o dono desta unidade percorreu o relato da
[#2337](https://github.com/Gathin23/cleanyourtv/issues/2337), e tudo o que ela desativa é conteúdo pré-carregado
do fornecedor que nenhuma tela do CCOS precisa.

O `debloat.txt` desativa 17 pacotes. O `com.tianci.appstore` está no arquivo comentado: o botão My Apps da
tela inicial abre o `AppStoreHomeActivityV3` dele, então, com ele desligado, o botão não faz nada.
Descomente a linha se você não usa o My Apps.

## O que este aparelho não consegue fazer

- **A tela Início continua sendo a da Coocaa.** `set-home-activity` responde `cannot be home on user 0`, o
  `DEFAULT_HOMEPAGE` somente leitura recoloca `persist.service.homepage.pkg` a cada boot, e o build não vincula nenhum
  serviço de acessibilidade de terceiros, então nem o redirecionamento da tecla Início nem um shim de página inicial colocam o
  launcher (tela inicial) de referência na frente. Não desative o `com.tianci.movieplatform`: um dono com a mesma
  família de firmware teve tela preta no boot por causa disso.
- **O debloat não sobrevive a uma reinicialização.** 17 dos 18 pacotes voltaram ligados sozinhos no
  boot seguinte, e só a loja de apps continuou desligada. Aplique a lista de novo depois de um boot, ou aceite-a como uma
  limpeza que dura uma sessão.
- **O anúncio de boot é um arquivo, não um pacote.** `persist.sys.bootvideo.time` volta a 15 sozinho e
  `/data/local/bootvideo.ts` não pode ser removido sem root.

Aplique e desfaça com as duas linhas da própria lista:

```bash
TV_HOST=<tv ip> tools/disable.sh examples/skyworth-8n05-q30/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/skyworth-8n05-q30/debloat.txt
```

O aparelho, as três rotas de Home fechadas e o que precisa continuar no aparelho estão registrados em
[docs/devices/skyworth-8n05-q30.md](../../devices/skyworth-8n05-q30.md). A lista é
a sessão de @linzhijie30618 nesta unidade, lida antes da primeira reinicialização; é uma única sessão, e não uma
execução de vários dias, e nada aqui foi retestado em um segundo build do CCOS.
