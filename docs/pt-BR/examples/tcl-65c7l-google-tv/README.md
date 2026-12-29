> Tradução para o português do Brasil de [examples/tcl-65c7l-google-tv/README.md](../../../../examples/tcl-65c7l-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 65" C7L Google TV

Limpa em 22 de outubro de 2026. Placa G08 (MediaTek tcl9618), Android 14, firmware UTT2.250416.001 AU02,
2,4 GB de RAM. Substitua 192.168.1.50 abaixo pelo endereço IP da sua TV.

O que mudou:

- **27 apps desativados**, nenhum desinstalado. Eles estão listados com os motivos em [debloat.txt](../../../../examples/tcl-65c7l-google-tv/debloat.txt):
  rastreamento da TCL (Samba TV, analytics da TCL, logs), promoções e canais FAST da TCL, a demonstração de loja,
  Alexa, o "limpador" da TCL, o instalador automático de apps parceiros, Stan, T-Cast e o atualizador de
  soundbar da TCL.
- **Tela inicial do Google TV substituída** pelo launcher limpo de `launcher/`: um dock com Plex, Netflix,
  YouTube e Prime Video, os outros apps em uma grade abaixo, e pílulas para Inputs, Wi-Fi e Settings.
  A proteção de tela de relógio dele substitui a proteção de tela promocional do Google.

Verificado na TV depois: as quatro entradas HDMI continuam registradas, a TV ao vivo abre, o painel de fontes do
botão Input abre, todos os botões do controle funcionam (engrenagem, botões de apps, Input, microfone), o YouTube
carrega, as atualizações da Play Store instalam, e o Chromecast continua anunciado na rede. AirPlay, Miracast e a
barra de jogo foram mantidos ativados, mas não testados. Nada voltou após reiniciar.

Faça um backup completo antes de qualquer mudança (listas de pacotes, configurações, getprop) na pasta `backup/`,
ignorada pelo git; nesta unidade nada estava desativado antes.

Uma segunda unidade, um TCL 55C7L na Itália na mesma build, manteve a tela inicial do Google TV e tem a própria
lista: [Segunda unidade: TCL 55C7L, Itália](#segunda-unidade-tcl-55c7l-itália).

## Conectando à TV

Todo comando abaixo precisa da depuração pela rede na TV:
**Settings > System > Developer options > Wireless debugging** ligada. Se a TV mostrar
"Allow USB debugging?", marque "Always allow" e aceite. Desligue de novo quando terminar, como em
[Quando terminar](#quando-terminar).

Os comandos são executados a partir da pasta do repositório. Cada script `tools/*.sh` tem um gêmeo em PowerShell na
mesma pasta (`tools\disable.ps1`, `tools\restore.ps1`, `tools\theme.ps1`, `launcher\build-and-install.ps1`) que
recebe `-TvHost 192.168.1.50` em vez de `TV_HOST=`.

## Aplique a lista e instale o launcher

1. Aplique a lista. Ela desativa tudo, exceto a tela inicial original (launcherx), que ainda é dona da tela Início, e
   pula o assistente de configuração enquanto ele for dono da rede Wi-Fi:

   ```sh
   TV_HOST=192.168.1.50 tools/disable.sh examples/tcl-65c7l-google-tv/debloat.txt
   ```

2. Se ele disser que a rede Wi-Fi pertence ao setupwraith, esqueça a rede, conecte-se a ela de novo nas
   Configurações e rode o passo 1 outra vez.
3. Compile o launcher e torne-o a tela Início; isso também desativa o launcherx. É preciso JDK 17 e Android SDK 34
   (veja o README principal). Nenhum assistente de teclas é necessário neste aparelho, porque todos os botões do
   controle ainda funcionavam com o launcherx desativado:

   ```sh
   TV_HOST=192.168.1.50 launcher/build-and-install.sh
   ```

4. Envie o [config.json](../../../../examples/tcl-65c7l-google-tv/config.json) desta pasta (ordem do dock, colunas, app de TV ao vivo):

   ```sh
   TV_HOST=192.168.1.50 tools/theme.sh examples/tcl-65c7l-google-tv
   ```

5. Troque a proteção de tela para o relógio do launcher, já que a proteção de tela promocional do Google (dreamx)
   está na lista:

   ```sh
   TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'
   ```

## Reative um app

Na TV: **Settings > Apps > See all apps > Show system apps**, escolha o app e selecione **Enable**.

Ou pelo PC, por exemplo para trazer o Stan de volta:

```sh
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/tv.py 'pm enable au.com.stan.and'
```

Depois coloque um `#` na frente da linha dele em `debloat.txt`, para que ele fique ligado se a lista for aplicada
de novo.

Deixe `com.google.android.tungsten.setupwraith` e `com.google.android.apps.tv.launcherx` em paz enquanto o novo
launcher for a Home. Qualquer um dos dois pode retomar a Home. Em vez disso, use o desfazer completo abaixo.

## Mude a ordem do dock

O jeito mais rápido: na TV, **mantenha OK pressionado na pílula Configurações** e escolha **reorder**.

Para manter a mudança após uma reinstalação, edite `dock_apps` em [config.json](../../../../examples/tcl-65c7l-google-tv/config.json). Os apps entram no
dock da esquerda para a direita, e `columns` (4 a 7) define quantos cabem:

```json
"dock_apps": ["com.plexapp.android", "com.netflix.ninja", "com.google.android.youtube.tv", "com.amazon.amazonvideo.livingroom"],
```

Depois envie com o comando `tools/theme.sh` do passo 4. Não é preciso recompilar.

Nomes de pacotes dos apps nesta unidade:

| App | Pacote |
|---|---|
| Plex | `com.plexapp.android` |
| Netflix | `com.netflix.ninja` |
| YouTube | `com.google.android.youtube.tv` |
| Prime Video | `com.amazon.amazonvideo.livingroom` |
| Disney+ | `com.disney.disneyplus` |
| ABC iview | `au.net.abc.iview` |
| SBS On Demand | `com.sbs.ondemand.tv` |
| 7plus | `com.swm.live` |
| 9Now | `au.com.ninenow.ctv` |
| 10 | `au.com.tenplay` |
| Kodi | `org.xbmc.kodi` |
| YouTube Music | `com.google.android.youtube.tvmusic` |
| Live TV | `com.tcl.tv` |

## Mude o papel de parede

1. Coloque uma imagem chamada `wallpaper.jpg` nesta pasta. Use 1920×1080, porque a TV desenha a interface em 1080p.
2. Adicione `"wallpaper": true,` ao [config.json](../../../../examples/tcl-65c7l-google-tv/config.json). Opcionalmente, adicione `"wallpaper_dim": 30` para
   escurecê-la e manter os nomes dos blocos legíveis.
3. Envie com o mesmo comando `tools/theme.sh`.

Para um conjunto em rodízio, veja `themes/scenes`, ou experimente um visual pronto com
`TV_HOST=192.168.1.50 tools/theme.sh themes/aurora`.
`TV_HOST=192.168.1.50 tools/theme.sh --reset` volta ao preto liso. Cada chave está descrita em `themes/README.md`.

## Depois de uma atualização de firmware

As atualizações da TCL podem religar apps ou devolver a tela Início ao Google TV. Para ver o que mudou:

```sh
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/tcl-65c7l-google-tv/debloat.txt com.gathin.tvhome
```

Adicione `--fix` depois de `check.py` para desativar de novo o que voltou e colocar o launcher de volta na Home.

## Desfazer tudo

```sh
TV_HOST=192.168.1.50 tools/restore.sh examples/tcl-65c7l-google-tv/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/tv.py 'settings delete secure screensaver_components'
```

A primeira linha religa todos os apps desativados e faz a tela inicial do Google TV voltar a ser a Home. A segunda
devolve a proteção de tela do Google. Para remover também o novo launcher, rode
`tools/tv.py 'pm uninstall com.gathin.tvhome'` do mesmo jeito.

## Quando terminar

A depuração pela rede permite que qualquer pessoa na sua rede que seja aceita no aviso controle a TV. A porta 5555
não é criptografada. Feche-a quando terminar:

1. **Developer options**: desligue Wireless debugging e USB debugging, e escolha
   **Revoke USB debugging authorisations**.
2. Reinicie a TV.
3. Confira que a porta está fechada. "Connection refused" significa que funcionou:

```sh
tools/venv/bin/python -I tools/adb-closed.py 192.168.1.50
```

## Segunda unidade: TCL 55C7L, Itália

Um C7L de 55" comprado na Itália em novembro de 2026: mesmo produto (G08_4K_GB) e build de firmware
(UTT2.250416.001 AU02) do aparelho de 65" acima, firmware da UE (MediaTek MT9653, versão TCL
V8-0012T01-LF1V643), configurado no modo TV básica do Google TV sem conta do Google. O dono manteve a tela
inicial original do Google TV, então sem launcher, sem `config.json` e sem mudança de proteção de tela: a proteção
de tela foi simplesmente desligada nas Configurações.

[debloat-55c7l.txt](../../../../examples/tcl-65c7l-google-tv/debloat-55c7l.txt) é a lista para ele. Ela desativa 21 pacotes: a demonstração de loja, os
apps de ajuda, os logs e o feedback do Google da TCL, as promoções e o instalador automático de parceiros da TCL,
o TCL Live, o app de telefone do T-Cast, o atualizador de soundbar, o teste de audição, a camada do botão de
microfone, a conversão de texto em voz do Google, a sincronização de calendário e os serviços de anúncios do
Android 14. A Netflix e o Prime Video também estavam desligados neste aparelho; estão comentados na lista, porque
os apps de streaming são escolha de cada dono.

Diferentemente do debloat.txt, ela mantém `com.tcl.ttvs` (que também carrega o atualizador de firmware e as telas
de atualização do sistema), `com.tcl.partnercustomizer`, `com.tcl.interactive`, `com.tcl.guard` e
`com.google.android.partnersetup`; o cabeçalho da lista diz o porquê de cada um.

Aplicar e desfazer:

```sh
TV_HOST=192.168.1.50 tools/disable.sh examples/tcl-65c7l-google-tv/debloat-55c7l.txt
TV_HOST=192.168.1.50 tools/restore.sh examples/tcl-65c7l-google-tv/debloat-55c7l.txt
```

Feche o ADB depois, como em [Quando terminar](#quando-terminar).
