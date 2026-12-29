> Tradução para o português do Brasil de [addons/photo-prints/README.md](../../../../addons/photo-prints/README.md). Em caso de divergência, prevalece a página em inglês.

# Photo Prints

Suas próprias fotos como proteção de tela: três fotos impressas sobre um céu que acompanha a hora do dia, cada uma com a
foto inteira (nunca cortada), cantos arredondados e o mês e o ano em que foi tirada. A cada 15 segundos, elas deslizam para
a esquerda uma após a outra, e três novas são distribuídas a partir da direita, cada uma levemente inclinada. Uma linha na
parte de baixo mostra a hora e a data, e se move um pouco a cada troca para não marcar a tela.

Na tela inicial do cleanyourtv, ele também é um cartão de módulo, **Photo Prints** (Fotos impressas): pressione OK nele
para iniciar a mesma apresentação de slides na hora, e Voltar para sair.

- Pacote: `io.github.shivamsingh262.photoprints`
- Autor: [@shivamsingh262](https://github.com/shivamsingh262)
- Testado em: Sony BRAVIA KD-65X82L (Google TV 12)

## Permissões

Nenhuma. O app lê as fotos da própria pasta na TV, o que não exige permissão, e não tem acesso à rede
(sem a permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: ele só roda enquanto a proteção de tela ou
a apresentação de slides está na tela.

## Compilar e instalar

JDK 17 e Android SDK 34, como no launcher. Na raiz do repositório:

```bash
cd addons/photo-prints && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/photo-prints/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Pressione Home: o launcher pergunta uma vez se deve mostrar o cartão.

## Adicionar suas fotos

As fotos ficam na pasta do próprio app na TV:
`/sdcard/Android/data/io.github.shivamsingh262.photoprints/files/photos`. Em um Mac, o `photos.sh` a preenche a partir de
uma pasta, redimensionando antes cada foto para 1280 px (HEIC incluído) e gravando no nome a data em que foi tirada:

```bash
TV_HOST=<tv ip> addons/photo-prints/photos.sh ~/Pictures/TV
TV_HOST=<tv ip> addons/photo-prints/photos.sh --clear     # remove todas
```

Qualquer `jpg`, `jpeg`, `png` ou `webp` copiado para essa pasta por outros meios também funciona. Um nome que termina com a
data, `something-20231202.jpg`, dá à foto impressa a sua data; caso contrário, é usada a data da própria câmera quando a
foto tem uma, e a foto impressa não mostra data quando não há nenhuma das duas. Fotos adicionadas com a TV ligada aparecem
na próxima troca. Sem fotos, a tela mostra a pasta para onde copiá-las.

`photos.sh` e `adb push` foram testados na Sony acima, onde o app lê os arquivos que o shell copia para a sua
pasta. Alguns firmwares não permitem isso (a #921 constatou que arquivos copiados assim ficam ilegíveis em uma TCL G10);
nesses, as fotos impressas ficam vazias e a tela continua mostrando a pasta.

## Usar como proteção de tela

Configurações > Sistema > Modo ambiente ou Proteção de tela > **Photo Prints** (o nome do menu depende da TV), ou:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.shivamsingh262.photoprints/.PrintsDream'
```

## Remover

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.shivamsingh262.photoprints'
```

Isso remove junto a pasta de fotos. Se ele era a proteção de tela, escolha outra em Configurações.
