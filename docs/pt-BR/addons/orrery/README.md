> Tradução para o português do Brasil de [addons/orrery/README.md](../../../../addons/orrery/README.md). Em caso de divergência, prevalece a página em inglês.

# Orrery

Um planetário mecânico de latão que dá corda em si mesmo até o dia de hoje e, depois, o céu acima de você esta noite. Dois
minutos cada, alternadamente.

![Orrery em uma TV](../../../../addons/orrery/screenshot.jpg)

- **Os planetas estão onde realmente estão.** As posições vêm dos elementos orbitais aproximados do JPL, com precisão de
  uma fração de grau entre 1800 e 2050. As órbitas e os tamanhos não estão em escala. O ponteiro vermelho marca a Terra no
  anel dos meses.
- **O céu** tem as constelações, as estrelas brilhantes, a Lua e os planetas visíveis, olhando para o sul (para o norte no
  hemisfério sul). De dia, ele mostra a noite de hoje às 22:00. As estrelas mais fracas são decoração.
- **O lugar vem do fuso horário da TV**, então ele acerta com margem de algumas centenas de quilômetros na maioria dos
  países, e nada pede a sua localização.

É uma proteção de tela e um cartão de módulo na tela inicial do CleanYourTV que a mostra na hora: Voltar sai. Direita alterna entre o planetário e o céu.
Em alemão em uma TV em alemão, em português em uma TV em português, em inglês em qualquer outra.

Uma imagem em movimento: [o repositório do autor](https://github.com/magicdude4eva/CleanyourTV-TCL-65Q7D-Pro/tree/main/addons/orrery).

- Pacote: `io.github.magicdude4eva.orrery`
- Autor: [@magicdude4eva](https://github.com/magicdude4eva)
- Testado em: TCL 65Q7D Pro (G08_4K_GB), Google TV 14: proteção de tela e cartão, cerca de 30 quadros por segundo

## Permissões

Nenhuma. Sem acesso à rede (sem a permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: ele só roda
enquanto a proteção de tela ou a tela do cartão está sendo exibida.

## Compilar e instalar

JDK 17 e Android SDK 34, como no launcher. Na raiz do repositório:

```bash
cd addons/orrery && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/orrery/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Depois, escolha **Orrery** (em português, **Planetário**) como proteção de tela em Configurações (Preferências do
dispositivo > Proteção de tela, ou Sistema > Modo ambiente no Google TV; o nome do menu depende da TV). Se o menu não o
listar, anote a proteção de tela que você tem agora e defina esta:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings get secure screensaver_components'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.magicdude4eva.orrery/.SaverDream'
```

## Desfazer

Escolha sua proteção de tela anterior em Configurações, ou restaure o valor que você anotou, e depois remova o app:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components <the value you noted>'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.magicdude4eva.orrery'
```
