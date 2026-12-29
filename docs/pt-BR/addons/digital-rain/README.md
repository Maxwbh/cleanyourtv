> Tradução para o português do Brasil de [addons/digital-rain/README.md](../../../../addons/digital-rain/README.md). Em caso de divergência, prevalece a página em inglês.

# Digital Rain

O Digital Rain (Chuva digital) é uma proteção de tela no estilo da chuva digital do filme: colunas de katakana de meia
largura espelhado e dígitos caem por uma tela preta, cada uma com uma ponta clara e um rastro verde que se apaga atrás
dela, enquanto alguns glifos dos rastros mudam durante a queda. Ela é desenhada na TV a cerca de 20 quadros por segundo,
sem imagens nem fontes para baixar.

Na tela inicial do cleanyourtv ela também é um cartão de módulo, **Digital Rain**: pressione OK nele para iniciar a chuva
na hora, e Voltar para sair.

- Pacote: `io.github.dennisoleary.digitalrain`
- Autor: [@dennis-oleary](https://github.com/dennis-oleary)
- Testado em: NVIDIA SHIELD Android TV Pro 2019 (Android TV 11)

## Permissões

Nenhuma. Sem acesso à rede (sem permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: ela roda somente
enquanto a proteção de tela ou a tela do cartão está aparecendo.

## Compilar e instalar

JDK 17 e Android SDK 34, como para o launcher. Da raiz do repositório:

```bash
cd addons/digital-rain && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/digital-rain/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Pressione Home: o launcher pergunta uma vez se deve mostrar o cartão.

## Usar como proteção de tela

Configurações > Preferências do dispositivo > Proteção de tela > **Chuva digital** (o nome do menu depende da TV), ou:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.dennisoleary.digitalrain/.RainDream'
```

Para vê-la sem esperar, inicie a proteção de tela agora:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'am start -n com.android.systemui/.Somnambulator'
```

## Mudar o visual

As constantes no início de `RainView.java`: `FRAME_NS` para a velocidade, `DROPS_PER_COLUMN` para a densidade da chuva,
`TRAIL` e `HEAD` para as cores. O tamanho dos glifos é o `12` em `onSizeChanged` (em dp), e a cor de esmaecimento
no construtor define quanto tempo os rastros permanecem.

## Remover

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.dennisoleary.digitalrain'
```

Se ela era a proteção de tela, escolha outra nas Configurações.
