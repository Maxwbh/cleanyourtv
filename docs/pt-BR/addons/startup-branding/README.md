> Tradução para o português do Brasil de [addons/startup-branding/README.md](../../../../addons/startup-branding/README.md). Em caso de divergência, prevalece a página em inglês.

# Startup & Branding

O Startup & Branding (Inicialização e marca) é uma tela de boas-vindas só sua para a TV: a sua imagem (um logo, uma foto
da família, o nome de um cômodo), uma cor de fundo e uma linha de texto como "Bem-vindo à sala", em tela cheia por alguns
segundos ou até Voltar ou OK. Escolha a imagem, como ela é dimensionada (Ajustar, Preencher, Esticar ou Original) e onde fica, veja o resultado em uma prévia ao vivo em 16:9 ao lado das configurações e
veja a prévia em tela cheia. Uma tela Compatibilidade diz com clareza o que esta TV permite sem root e o
que não permite. Para o launcher [Clean Your TV](../../../../README.pt-BR.md) ele declara um [cartão de módulo](../../modules.md):
depois que você responde **Mostrar cartão**, o bloco dele mostra "Startup & Branding" com um brilho âmbar. Em qualquer
outra tela inicial de Android TV ele é um app comum.

![Startup & Branding em uma TV: a tela Imagem personalizada com a prévia ao vivo](../../../../addons/startup-branding/screenshot.jpg)

Ele **não** altera o logo de inicialização do fabricante nem a animação de inicialização, e não abre sozinho depois que a
TV reinicia: veja [Limitações](#limitações). Ele nunca finge ser parte da inicialização da TV.

## O que há nele

- **Tela de boas-vindas**: Personalizada (imagem, cor, texto), Preta (uma tela preta simples) ou Desativada.
- **Pré-visualização**: a tela de boas-vindas em tela cheia, exatamente como vai aparecer.
- **Imagem personalizada**: a imagem, Escala, Posição, uma prévia ao vivo e a prévia
  em tela cheia. PNG, JPEG ou WebP de até 15 MB; as imagens são verificadas pelos primeiros bytes, e as grandes são
  decodificadas só no tamanho de que a tela precisa.
- **Texto de boas-vindas** (até 60 caracteres, uma linha), **Posição do texto** (Inferior,
  Centro, Superior), **Cor de fundo** (seis), **Tempo de exibição** (de 3 a 30 s, ou
  Até Voltar ou OK).
- **Nome do dispositivo**: o nome real da TV, como os celulares e a transmissão o veem, e OK abre a
  configuração da própria TV para mudá-lo. **Apelido** é uma segunda linha embaixo do texto de boas-vindas e
  existe só neste módulo; ele nunca renomeia a TV.
- **Compatibilidade**: o fabricante, o modelo, a versão do Android e a tela da TV, e cada recurso como Funciona,
  Aqui não, Requer launcher, Requer sistema ou Impossível.
- **Restaurar padrões**: desativa a tela de boas-vindas (mantendo as suas configurações), devolve todas
  as configurações ao padrão ou apaga as imagens. As duas últimas pedem OK duas vezes.

## Permissões

Nenhuma. Sem internet: nada sai da TV. Sem permissão de armazenamento: as imagens ficam na pasta do próprio app
(`Android/data/io.github.maxhayim.startupbranding/files/pictures`). Sem sobreposição, acessibilidade, serviço em primeiro
plano, início com o sistema, contas, telemetria, anúncios ou bibliotecas.

- A visibilidade de pacotes se limita ao seletor de arquivos e às telas de configuração do nome e das informações do
  dispositivo, para oferecê-los só quando existem (muitas Android TVs têm só um seletor de fachada que não faz nada).
- Um provedor de conteúdo, protegido por `WRITE_SECURE_SETTINGS`, que o shell do ADB tem e os apps comuns não:
  o `push-image.sh` grava as imagens por ele para que o app seja o dono delas. Ele grava e apaga somente nomes de imagem.
- `.Welcome` é exportada para que um botão do controle ou um gancho do launcher possa abrir a tela de boas-vindas (abaixo).
  Ela não lê nada do intent e só aparece enquanto a tela de boas-vindas está ativada.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como para o launcher. Da raiz do repositório, com o ADB ativado:

```bash
TV_HOST=<tv ip> addons/startup-branding/install.sh
TV_HOST=<tv ip> addons/startup-branding/push-image.sh logo.png family.jpg   # imagens de um computador
TV_HOST=<tv ip> addons/startup-branding/push-image.sh --delete logo.png
TV_HOST=<tv ip> addons/startup-branding/install.sh --uninstall              # remove app, configurações e imagens
```

Depois escolha a imagem na TV, em Imagem personalizada. Onde a TV tem um seletor de arquivos de verdade, **Escolher um arquivo** copia uma imagem de lá. Só para compilar: `cd addons/startup-branding && ./gradlew assembleRelease`; os testes
de JVM rodam com `./gradlew testReleaseUnitTest`.

## Limitações

- **O logo de inicialização do fabricante** é mostrado pelo bootloader antes de o Android iniciar. Só o firmware do
  fabricante o altera.
- **A animação de inicialização** é um arquivo em uma partição de sistema somente leitura. Substituí-la exige root ou uma
  mudança de firmware; este módulo nunca toca nela, e Compatibilidade só diz se o arquivo está lá.
- **Abrir sozinho depois de reiniciar.** A partir do Android 10, um app não pode abrir uma tela em segundo plano, então um
  receptor de inicialização não consegue mostrar a tela de boas-vindas. As formas de contornar isso (desenhar sobre outros
  apps, acessibilidade, um serviço em primeiro plano) ficaram de fora de propósito. Hoje a tela de boas-vindas abre por
  Pré-visualização ou por qualquer coisa que inicie `.Welcome`.
- **Renomear a TV** exige `WRITE_SECURE_SETTINGS`, então este módulo abre a configuração da própria TV em vez de definir
  o nome ele mesmo.
- **Imagens.** GIFs animados, SVG e HEIC não são aceitos, e imagens com mais de 8192 px em um dos lados são recusadas.
  O tamanho Original é relativo a uma tela de 1080p.

## Abrir depois da inicialização: um gancho no launcher (proposta)

O app de tela inicial está na frente depois de cada inicialização, então ele pode fazer o que um complemento não pode. Uma
possível opção para o launcher, **que não faz parte deste complemento e fica desativada por padrão**:

- Uma configuração do launcher como "Open after boot" (abrir depois da inicialização), desativada a menos que o dono a
  ative, que indica uma activity (para este complemento, `io.github.maxhayim.startupbranding/.Welcome`).
- Uma vez por inicialização, quando a tela inicial aparece pela primeira vez, o launcher a inicia. Se a tela de
  boas-vindas estiver desativada, `.Welcome` fecha na hora, então nada aparece.
- Nada mais muda: nenhuma permissão para o launcher, nenhuma mudança no comportamento da tela inicial enquanto a
  configuração está desativada.

Isso precisa do aval do mantenedor e de um pull request próprio. Mapear um botão do controle para `.Welcome` pelas teclas
de apps do launcher funciona do mesmo jeito, quando elas puderem apontar para uma activity.

## Testado em

MOKA M1G (Android TV 11, Realtek RTD2851F, 1920×1080) com a tela inicial original do Google TV, via ADB:

- `install.sh` a partir do código-fonte, e `push-image.sh` enviando uma imagem pelo provedor; ela apareceu em Imagem personalizada
  e na prévia ao vivo.
- A prévia em tela cheia, fechada com OK; Pré-visualização continua abrindo enquanto Tela de boas-vindas está em Desativada.
- `.Welcome` aberta de fora, como fariam um botão do controle ou um gancho do launcher: ela apareceu, fechou sozinha
  depois de 5 s e voltou para a tela inicial do Google TV. Em Desativada, ela fechou na hora e a tela inicial continuou na frente.
- Compatibilidade leu a TV corretamente e encontrou nela um seletor de arquivos de verdade.

Ainda não testado: copiar uma imagem por Escolher um arquivo, Nome do dispositivo abrindo a configuração da própria TV e Restaurar
padrões. Os testes de JVM cobrem as configurações e seus limites, a escala e o posicionamento, os tipos de imagem, o
tamanho de decodificação, a limpeza do texto, os nomes de arquivo e as respostas de compatibilidade.

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
