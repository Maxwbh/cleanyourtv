> Tradução para o português do Brasil de [addons/haunted/README.md](../../../../addons/haunted/README.md). Em caso de divergência, prevalece a página em inglês.

# Haunted (Mal-assombrada)

Uma proteção de tela de Halloween para a TV: as fotos noturnas do tema de Halloween em transição lenta (14 s cada),
com alguns morcegos atravessando a tela de vez em quando, um fantasma que surge e sobe flutuando mais ou menos a cada
meio minuto, um brilho de abóbora iluminada tremulando no canto inferior direito e um pequeno relógio. As fotos estão
no app (sete, 1280x720, cerca de 1 MB no total) e tudo é desenhado em um único Canvas a cerca de 20 quadros por
segundo, então é leve o bastante para uma TV de 1 GB.

Na tela Início do cleanyourtv também é um cartão de módulo, **Mal-assombrada**: pressione OK nele para iniciar na hora e
Voltar para sair.

- Pacote: `com.gathin.haunted`
- Autor: colaboradores do CleanYourTV
- Testado em: Xiaomi Mi TV 4A (MiTV-MOOQ1), Android 10, 29 de out. de 2026: transição, morcegos, fantasma, brilho e relógio aparecem; 3.021 quadros, 0,4% com engasgos, percentil 99 de 5 ms; qualquer tecla a acorda

## Permissões

Nenhuma. Sem acesso à rede (sem permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: só é executada
enquanto a proteção de tela ou a tela do cartão está sendo exibida.

## Compilar e instalar

JDK 17 e Android SDK 34, como no launcher. Na raiz do repositório, compile, instale e torne-a a proteção de tela
de uma só vez:

```bash
TV_HOST=<tv ip> addons/haunted/build-and-install.sh
```

No Windows: `addons\haunted\build-and-install.ps1 -TvHost <tv ip>`. Acrescente `START=1` (ou `-Start`) para vê-la
agora. O script guarda a proteção de tela que a TV tinha antes em `/data/local/tmp/cyt-haunted-before`.

Ou manualmente, como em qualquer complemento:

```bash
cd addons/haunted && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/haunted/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

depois Configurações > Preferências do dispositivo > Proteção de tela > **Mal-assombrada** (o nome do menu depende da TV).

## Desfazer

```bash
TV_HOST=<tv ip> addons/haunted/build-and-install.sh --uninstall
```

restaura a proteção de tela anterior e remove o app. Sem o script: escolha outra proteção de tela em Configurações e depois
`TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall com.gathin.haunted'`.

## Mudar a aparência

As constantes no início de `HauntedView.java`: `PHOTO_MS` e `FADE_MS` para quanto tempo uma foto fica e quão lenta é a
transição, `FRAME_MS` para a taxa de quadros, e os números em `drawBats` e `drawGhost` para a frequência com que eles
aparecem (`nextBat`, `nextGhost`).

## Créditos das fotos

As fotos são os papéis de parede do tema de Halloween (`themes/halloween/`), cortadas, com as cores ajustadas para um
clima noturno e escurecidas nas bordas (veja o [CREDITS.md](../../themes/halloween/CREDITS.md) do tema), aqui
redimensionadas para 1280x720. Cada uma mantém sua própria licença, não a licença MIT do repositório; a proteção de
tela não mostra texto de crédito, então os créditos abaixo são a atribuição. Adaptações das fotos CC BY-SA continuam sob CC BY-SA.

- "Jack-O-Lantern at night.jpg", de Alabama Extension, CC0 1.0
  https://commons.wikimedia.org/wiki/File:Jack-O-Lantern_at_night.jpg
- "Lit by the Moon SQF A1 -1619-Edit (52321356482).jpg", do USDA Forest Service, Pacific Southwest Region, domínio
  público (uma obra do governo federal dos EUA)
  https://commons.wikimedia.org/wiki/File:Lit_by_the_Moon_SQF_A1_-1619-Edit_(52321356482).jpg
- "Chorzów St Hedwig cemetery chapel in fog 2021.jpg", de Adrian Tync, CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Chorz%C3%B3w_St_Hedwig_cemetery_chapel_in_fog_2021.jpg
- "Jack-o-lantern 2.jpg", de Douglaspperkins, CC BY 4.0
  https://commons.wikimedia.org/wiki/File:Jack-o-lantern_2.jpg
- "Horizonte lunar.jpg", de Halleyuncometafotografo, CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Horizonte_lunar.jpg
- "Great Cemetery in the fog 03.jpg", de Андрей Романенко (Andrey Romanenko), CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Great_Cemetery_in_the_fog_03.jpg
- "Full moon over Gullmarn fjord at Holma Marina 2.jpg", de W.carter, CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Full_moon_over_Gullmarn_fjord_at_Holma_Marina_2.jpg

Licenças: CC0 1.0 https://creativecommons.org/publicdomain/zero/1.0/ · CC BY 4.0
https://creativecommons.org/licenses/by/4.0/ · CC BY-SA 4.0 https://creativecommons.org/licenses/by-sa/4.0/

Os morcegos, o fantasma, o ícone e o banner foram desenhados para este complemento.
