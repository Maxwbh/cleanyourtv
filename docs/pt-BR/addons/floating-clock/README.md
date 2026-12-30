> Tradução para o português do Brasil de [addons/floating-clock/README.md](../../../../addons/floating-clock/README.md). Em caso de divergência, prevalece a página em inglês.

# Floating Clock

O Floating Clock (Relógio flutuante) é uma proteção de tela minimalista com um relógio `HH:mm.ss` flutuando sobre um
brilho ambiente sutil que muda devagar: os cinco primeiros dígitos e os separadores flutuam suavemente no lugar, com
deslocamentos defasados e uma leve inclinação, e só sobem devagar durante a virada de um dígito (±1.6 s), enquanto o
último dígito dos segundos flui continuamente para cima como uma corrente vertical ondulante que se apaga nas bordas.
O relógio inteiro se desloca imperceptivelmente pela tela para protegê-la contra burn-in, desenhado ao vivo na TV, sem rede.

Na tela inicial do cleanyourtv ele também é um cartão de módulo, **Floating Clock**: pressione OK nele para iniciar o
relógio na hora, e qualquer tecla para voltar.

- Pacote: `io.github.shiruiliu.floatingclock`
- Autor: [@shirui-liu](https://github.com/shirui-liu)
- Testado em: TCL Google TV (`TCL C02_2K_GLB`, Android 9)

## Permissões

Nenhuma. Sem acesso à rede (sem permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: ele roda somente
enquanto a proteção de tela ou a tela do cartão está aparecendo.

## Licença da fonte

A fonte `Outfit` incluída (`app/src/main/res/font/outfit.ttf`) tem copyright de The Outfit Project Authors
([Outfit-Fonts](https://github.com/Outfitio/Outfit-Fonts)) e é licenciada sob a SIL Open Font License 1.1; veja
[`FONT-LICENSE-OFL.txt`](../../../../addons/floating-clock/FONT-LICENSE-OFL.txt).

## Compilar e instalar

JDK 17 e Android SDK 34, como para o launcher. Da raiz do repositório:

```bash
cd addons/floating-clock && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/floating-clock/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Pressione Home: o launcher pergunta uma vez se deve mostrar o cartão.

## Usar como proteção de tela

Configurações > Preferências do dispositivo > Proteção de tela > **Relógio flutuante** (o nome do menu depende da TV), ou:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.shiruiliu.floatingclock/.FloatingClockDream'
```

Para vê-lo sem esperar, inicie a proteção de tela agora:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'am start -n com.android.systemui/.Somnambulator'
```

## Remover

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.shiruiliu.floatingclock'
```

Se ele era a proteção de tela, escolha outra nas Configurações.
