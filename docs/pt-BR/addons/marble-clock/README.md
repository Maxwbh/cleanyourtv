> Tradução para o português do Brasil de [addons/marble-clock/README.md](../../../../addons/marble-clock/README.md). Em caso de divergência, prevalece a página em inglês.

# Marble Clock (Relógio de bolinhas)

Um relógio de bolinhas rolantes que solta uma bolinha a cada minuto.

![Relógio de bolinhas em uma TV](../../../../addons/marble-clock/screenshot.jpg)

- A roda gira uma vez por minuto e leva uma bolinha até o topo, pelo loop e até os **minutos**.
- A quinta bolinha derruba as outras quatro e rola até os **cincos**; a décima segunda dessas rola até as **horas**.
- Leia somando: horas, mais cincos, mais minutos. A hora também aparece escrita acima.
- Tudo é calculado a partir do relógio, então está certo desde o primeiro quadro.

É uma proteção de tela, e um cartão de módulo na tela Início do CleanYourTV que o mostra na hora: Voltar sai. Direita vai para pouco antes dos próximos cinco minutos e, depois, para a hora, quando caem mais bolinhas.
Em alemão em uma TV em alemão, em português em uma TV em português, em inglês em qualquer outra.

Uma imagem em movimento: [o repositório do autor](https://github.com/magicdude4eva/CleanyourTV-TCL-65Q7D-Pro/tree/main/addons/marble-clock).

- Pacote: `io.github.magicdude4eva.marbleclock`
- Autor: [@magicdude4eva](https://github.com/magicdude4eva)
- Testado em: TCL 65Q7D Pro (G08_4K_GB), Google TV 14: proteção de tela e cartão, cerca de 30 quadros por segundo

## Permissões

Nenhuma. Sem acesso à rede (sem permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: só é executado
enquanto a proteção de tela ou a tela do cartão está sendo exibida.

## Compilar e instalar

JDK 17 e Android SDK 34, como no launcher. Na raiz do repositório:

```bash
cd addons/marble-clock && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/marble-clock/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Depois escolha **Relógio de bolinhas** como proteção de tela em Configurações (Preferências do dispositivo > Proteção de
tela, ou Sistema > Modo ambiente no Google TV; o nome do menu depende da TV). Se o menu não o listar, anote a proteção de
tela que você tem agora e defina esta:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings get secure screensaver_components'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.magicdude4eva.marbleclock/.SaverDream'
```

## Desfazer

Escolha sua proteção de tela anterior em Configurações, ou restaure o valor que você anotou, e depois remova o app:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components <the value you noted>'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.magicdude4eva.marbleclock'
```
