> Tradução para o português do Brasil de [addons/cuckoo-clock/README.md](../../../../addons/cuckoo-clock/README.md). Em caso de divergência, prevalece a página em inglês.

# Cuckoo Clock

Um relógio cuco em forma de chalé na parede de uma sala de estar.

![Cuckoo Clock em uma TV](../../../../addons/cuckoo-clock/screenshot.jpg)

- **Na hora cheia**, a porta se abre, o cuco canta as horas e os dançarinos giram; na meia hora, ele canta uma vez.
- O pêndulo balança, a roda d'água gira, o lenhador corta lenha, e os pesos em forma de pinha descem de meia-noite a
  meia-noite.
- **No inverno**, há neve no telhado e as flores dão lugar a frutinhas. O calendário mostra o dia de hoje.
- **Ele canta como um cuco na floresta**, depois que você liga o som, e nunca entre 22:00 e 8:00 nem por cima de música.

É uma proteção de tela e um cartão de módulo na tela inicial do CleanYourTV que a mostra na hora: Voltar sai. Direita vai para a próxima hora. OK liga ou desliga o som.
Em alemão em uma TV em alemão, em português em uma TV em português, em inglês em qualquer outra.

Uma imagem em movimento: [o repositório do autor](https://github.com/magicdude4eva/CleanyourTV-TCL-65Q7D-Pro/tree/main/addons/cuckoo-clock).

- Pacote: `io.github.magicdude4eva.cuckooclock`
- Autor: [@magicdude4eva](https://github.com/magicdude4eva)
- Testado em: TCL 65Q7D Pro (G08_4K_GB), Google TV 14: proteção de tela e cartão, cerca de 30 quadros por segundo

## Permissões

Nenhuma. Sem acesso à rede (sem a permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: ele só roda
enquanto a proteção de tela ou a tela do cartão está sendo exibida.

## Compilar e instalar

JDK 17 e Android SDK 34, como no launcher. Na raiz do repositório:

```bash
cd addons/cuckoo-clock && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/cuckoo-clock/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Depois, escolha **Cuckoo Clock** (em português, **Relógio cuco**) como proteção de tela em Configurações (Preferências do
dispositivo > Proteção de tela, ou Sistema > Modo ambiente no Google TV; o nome do menu depende da TV). Se o menu não o
listar, anote a proteção de tela que você tem agora e defina esta:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings get secure screensaver_components'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.magicdude4eva.cuckooclock/.SaverDream'
```

## Desfazer

Escolha sua proteção de tela anterior em Configurações, ou restaure o valor que você anotou, e depois remova o app:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components <the value you noted>'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.magicdude4eva.cuckooclock'
```
