> Tradução para o português do Brasil de [addons/night-train/README.md](../../../../addons/night-train/README.md). Em caso de divergência, prevalece a página em inglês.

# Night Train

A vista de um vagão-leito (Night Train = Trem noturno) dando a volta na Áustria, pelo tempo que você o deixar ligado.

![Night Train em uma TV](../../../../addons/night-train/screenshot.jpg)

- **O relógio comanda tudo.** A luz segue o nascer e o pôr do sol reais da estação a cerca de 47,5° norte, e o inverno
  traz neve ao chão. A Lua tem a sua fase real.
- **Na hora cheia o trem está parado em uma estação** cujo relógio da plataforma mostra a hora, com os marcos do lugar
  na janela. A placa de latão traz a hora, a próxima parada e a província dela.
- **26 paradas, uma por hora, no sentido horário em volta do país** e pelas nove províncias: Viena, Neusiedl am See,
  Eisenstadt, Forchtenstein, Semmering, Riegersburg, Graz, Hochosterwitz, Klagenfurt, Maria Wörth, Heiligenblut, Lienz,
  St. Johann im Pongau, Krimml, Innsbruck, St. Anton am Arlberg, Feldkirch, Bregenz, Reutte, Kufstein, Salzburgo,
  Hallstatt, Linz, Melk, Dürnstein, St. Pölten. Os lugares são reais; a linha e a tabela de horários são inventadas.
- **O túnel de Koralm**, entre Graz e Hochosterwitz, leva quatro minutos, com os quilômetros na placa de latão. Olhe
  pela janela: morcegos, um mineiro, Santa Bárbara e alguns outros que não estão na tabela de horários.
- **A paisagem no caminho também muda:** plana em volta do lago Neusiedl, ondulada na Estíria, picos altos e túneis no
  Tirol.

É uma proteção de tela e um cartão de módulo na tela inicial do CleanYourTV que a mostra na hora: Voltar sai. Direita
vai para a próxima chegada e, depois de Graz, primeiro para o túnel de Koralm, então 27 toques dão uma volta completa.
Em alemão em uma TV em alemão, em português em uma TV em português, em inglês em qualquer outra.

Todas as 26 paradas e uma imagem em movimento: [o repositório do autor](https://github.com/magicdude4eva/CleanyourTV-TCL-65Q7D-Pro/tree/main/addons/night-train).

- Pacote: `io.github.magicdude4eva.nighttrain`
- Autor: [@magicdude4eva](https://github.com/magicdude4eva)
- Testado em: TCL 65Q7D Pro (G08_4K_GB), Google TV 14: proteção de tela e cartão, cerca de 30 quadros por segundo

## Permissões

Nenhuma. Sem acesso à rede (sem a permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: só roda enquanto
a proteção de tela ou a tela do cartão está sendo mostrada.

## Compilar e instalar

JDK 17 e Android SDK 34, como para o launcher. A partir da raiz do repositório:

```bash
cd addons/night-train && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/night-train/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Depois escolha **Trem noturno** como proteção de tela em Configurações (Preferências do dispositivo > Proteção de tela,
ou Sistema > Modo ambiente no Google TV; o nome do menu depende da TV). Se o menu não o listar, anote a proteção de tela
que você tem agora e defina esta:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings get secure screensaver_components'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.magicdude4eva.nighttrain/.SaverDream'
```

## Desfazer

Escolha a sua proteção de tela anterior em Configurações, ou recoloque o valor que você anotou, e depois remova o app:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components <the value you noted>'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.magicdude4eva.nighttrain'
```
