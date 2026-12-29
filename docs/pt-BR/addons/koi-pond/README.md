> Tradução para o português do Brasil de [addons/koi-pond/README.md](../../../../addons/koi-pond/README.md). Em caso de divergência, prevalece a página em inglês.

# Koi Pond

(Lago de carpas) Um lago de carpas tranquilo visto de cima, em pixel art, como proteção de tela da TV e como cartão na
tela inicial. As carpas nadam em pares e sozinhas, com as sombras deslizando pelo fundo do lago; filhotes pequenos
disparam em cardumes; vitórias-régias, flores de lótus e lentilhas-d'água flutuam nas margens, e a luz ondula pelo fundo.

- **Água que se mexe.** Uma simulação de ondulação de verdade: gotas de chuva, carpas subindo à superfície e pedrinhas
  soltam anéis que curvam a luz no fundo.
- **A hora do dia, pelo relógio da TV.** Amanhecer, dia, hora dourada, anoitecer e noite, passando devagar de um para o
  outro; vaga-lumes piscam sobre o lago depois de escurecer.
- **Chuva de vez em quando.** A cada 20 a 40 minutos, uma pancada de alguns minutos: gotas caem na água, a luz
  escurece um pouco e os peixes vão mais para o fundo.
- **Um guia de respiração** (no cartão): aperte OK e um anel suave cresce enquanto você inspira (4 s) e encolhe enquanto você
  expira (6 s), com as carpas se reunindo em volta dele. Cada vez que a respiração muda, um anel de ondas se espalha pela
  água, para que você possa acompanhar sem ler o texto. OK de novo encerra.

O lago é desenhado em 480x270 e ampliado com pixels nítidos, em uma única thread de renderização a cerca de 30 quadros por segundo, então
continua leve em uma TV de 1 GB. Os peixes, as folhas, as flores, o ícone e o banner são desenhados em código para este complemento.

Na tela inicial do cleanyourtv ele é um cartão de módulo, **Koi Pond**:

| Tecla | O que faz |
|---|---|
| OK | Inicia ou encerra o guia de respiração |
| Setas | Jogam uma pedrinha: uma ondulação, e os peixes se espalham |
| Voltar | Sai |

Como proteção de tela, qualquer tecla acorda a TV, como de costume.

- Pacote: `io.github.nottoobright.koipond`
- Autor: [@nottoobright](https://github.com/nottoobright)
- Testado em: TCL Smart TV Pro G08 (G08_4K_GB), Google TV 14, firmware UTT2.250416.001, 7 de novembro de 2026: cartão e proteção de tela, as cinco horas do dia, chuva, pedrinhas e o guia de respiração; cerca de 10 ms por quadro (percentil 99 de 12 ms, 16 ms na chuva) para um limite de 33 ms; qualquer tecla acorda a proteção de tela de volta à tela inicial. `am start com.android.systemui/.Somnambulator` não inicia uma proteção de tela nesta TV; um `screen_off_timeout` curto inicia

## Permissões

Nenhuma. Nenhum acesso à rede (sem a permissão `INTERNET`): nada sai da TV. Nenhum serviço em segundo plano: ele só roda
enquanto a proteção de tela ou a tela do cartão está sendo exibida.

## Compilar e instalar

JDK 17 e Android SDK 34, como para o launcher. A partir da raiz do repositório, compile, instale e torne-o a proteção de tela de
uma vez só:

```bash
TV_HOST=<tv ip> addons/koi-pond/build-and-install.sh
```

No Windows: `addons\koi-pond\build-and-install.ps1 -TvHost <tv ip>`. Adicione `START=1` (ou `-Start`) para vê-lo agora.
Não tem JDK? Compile no Docker com `tools/docker-build.sh addons/koi-pond` e depois instale com `SKIP_BUILD=1` (ou
`-SkipBuild`). O script guarda a proteção de tela que a TV tinha antes, em `/data/local/tmp/cyt-koipond-before`.

Ou à mão, como em qualquer complemento:

```bash
cd addons/koi-pond && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/koi-pond/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

depois escolha **Lago de carpas** (Koi Pond) como proteção de tela nas Configurações (Preferências do dispositivo > Proteção de tela, ou Sistema > Modo ambiente no
Google TV; o nome do menu depende da TV). Se o menu não o listar, o script acima o define com
`settings put secure screensaver_components`.

## Desfazer

```bash
TV_HOST=<tv ip> addons/koi-pond/build-and-install.sh --uninstall
```

restaura a proteção de tela anterior e remove o app. Sem o script: escolha outra proteção de tela nas Configurações e
depois `TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.nottoobright.koipond'`.

## Ver uma hora do dia ou a chuva agora

A tela do cartão aceita três extras, úteis para uma captura de tela:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'am start -n io.github.nottoobright.koipond/.PondActivity --ei minute 1260 --ez rain true'
```

`minute` fixa o relógio (minutos depois da meia-noite: 360 amanhecer, 720 dia, 1050 hora dourada, 1140 anoitecer, 1260 noite),
`rain` inicia uma pancada de chuva na hora e `breathe` inicia o guia de respiração.

## Mudar o visual

- Cores de cada hora do dia: as cinco paletas em `TimeOfDay.java`, e quando cada uma começa nas âncoras do mesmo arquivo.
- Com que frequência chove e por quanto tempo: a programação da chuva em `PondModel.java`.
- Os peixes: variedades, tamanhos e velocidades em `PondModel.java`; as cores e formas deles em `PondRenderer.java`.
- O ritmo da respiração: `IN_MS` e `OUT_MS` em `Breath.java`.
