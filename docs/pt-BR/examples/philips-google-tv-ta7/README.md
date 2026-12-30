> Tradução para o português do Brasil de [examples/philips-google-tv-ta7/README.md](../../../../examples/philips-google-tv-ta7/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips Google TV TA7 (Brasil)

Philips Google TV TA7 (TPV, PH3M_AL_T32, MediaTek), Google TV 14, build UTT1.250308.001, cerca de 1,9 GB de
RAM. Debloat feito e launcher (tela inicial) Clean Your TV instalado em 2026-10-20.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os pacotes que foram desativados, nos lotes em que foram aplicados, com o que é cada um e o que foi mantido de propósito |
| `theme/config.json` | Ordem do dock, saudação, apps ocultos |

Todos os comandos são executados a partir da raiz do repositório e precisam do cliente Python uma vez:
`python3 -m venv tools/venv && tools/venv/bin/pip install -r tools/requirements.txt`.
Eles também precisam do ADB de rede, que é desligado quando você termina (veja a última seção), então
ligue-o de novo antes: Settings > System > About (Configurações > Sistema > Sobre) > pressione Build (número
da versão) 7 vezes, depois Developer options > USB debugging (Opções do desenvolvedor > Depuração USB)
ligado. Aceite o aviso "Allow USB debugging?" na TV na primeira vez que um comando se conectar.

## O que mudou

- **Desativados** (nunca desinstalados): análise de dados da TP Vision (`candeebug`, `gel`), atribuição de
  parceiros e instalações automáticas, apps de operadoras de satélite europeias, os popups de consentimento
  de anúncios e de aviso legal, Play Games, sincronização de calendário, spooler de impressão, Netflix,
  Prime Video, o app de filmes do Google TV, Chromecast, o assistente de configuração e o launcher original
  do Google TV.
- **Reativados**: HBO Max (`com.wbd.stream`) e Google Assistente (`com.google.android.katniss`), que tinham
  sido desativados antes.
- **Mantidos**: tudo o que reproduz HDMI e o sintonizador, o menu de entradas, o pareamento do controle, os
  teclados, a Play Store e o Play Services, as atualizações de firmware e todos os apps de streaming que
  você usa.
- **Launcher**: `com.gathin.tvhome` é a Home. Dock: YouTube, HBO Max, Crunchyroll, CineVS.
- **Botão de engrenagem**: o botão Configurações do controle só funcionava pelo launcher original, então o
  HomeKeyService do launcher (um serviço de acessibilidade) agora o trata. Se o botão parar de funcionar,
  verifique se Configurações > Acessibilidade > "Botão Home" está ligado, ou reinstale o launcher como
  abaixo.
- **Botão de engrenagem ou subida contínua do volume**: em uma terceira unidade (50PUD7408/77, Argentina,
  mesmo firmware), manter o volume + pressionado movia um passo por toque enquanto o HomeKeyService estava
  ligado, e subia continuamente de novo, normalmente, com ele desligado. É a troca descrita em
  [docs/devices/tcl-55p71b-g09-key-repeat.md](../../devices/tcl-55p71b-g09-key-repeat.md):
  escolha um. Para manter a subida contínua, instale sem `HOME_KEY_SERVICE=1`; as Configurações continuam na
  pílula Configurações do launcher.

## Reativar um app

Na TV: Configurações > Apps > Ver todos os apps > Mostrar apps do sistema (ou "Apps desativados"), escolha o
app e Ativar.

Por ADB:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm enable --user 0 com.netflix.ninja'
```

Depois apague ou comente a linha dele em `debloat.txt`, para que uma execução posterior não o desative de
novo. Os nomes dos pacotes e o que cada um faz estão em `debloat.txt`.

## Mudar a ordem do dock

Edite `theme/config.json`. `dock_apps` lista os quatro apps do dock da esquerda para a direita:

```json
"dock_apps": ["com.google.android.youtube.tv", "com.wbd.stream", "com.crunchyroll.crunchyroid", "com.cnvs.apptv"]
```

Outros nomes de pacotes: Globoplay `com.globo.globotv`, Disney+ `com.disney.disneyplus`, Spotify
`com.spotify.tv.android`, YouTube Music `com.google.android.youtube.tvmusic`, Red Bull TV
`com.nousguide.android.rbtv` (todos eles: `tools/tv.py 'pm list packages'`). Depois envie; não precisa
recompilar:

```bash
TV_HOST=<tv ip> tools/theme.sh examples/philips-google-tv-ta7/theme
```

Você também pode reordenar na própria TV: mantenha OK pressionado na pílula Configurações e escolha a opção
de reordenar. `greeting_name` define o nome depois da saudação; `hidden_apps` oculta blocos.

## Mudar o papel de parede

Coloque um JPEG escuro de 1920×1080 com menos de cerca de 300 KB em `theme/wallpaper.jpg`, defina
`"wallpaper": true` em `theme/config.json` e envie o tema com o comando acima. Para um conjunto em rotação,
coloque as imagens em `theme/wallpapers/` e adicione `"wallpaper_rotation_minutes": 30` (e
`"wallpaper_dim": 40` para escurecê-las). `"background_color"` muda o preto liso. Para voltar ao preto liso,
defina `"wallpaper": false` e envie de novo. Todas as chaves estão em
[themes/README.md](../../themes/README.md).

## Desfazer tudo

```bash
TV_HOST=<tv ip> tools/restore.sh examples/philips-google-tv-ta7/debloat.txt com.google.android.apps.tv.launcherx
```

Isso funciona a partir do estado registrado antes da primeira mudança (`~/.cleanyourtv/`). Os apps que já
estavam desativados antes de 2026-10-20 (Aptoide, VS Cine, Viki, a proteção de tela ambiente e os demais
listados no topo de `debloat.txt`) continuam desativados. Reative-os um por um, como acima.

## Reinstalar ou atualizar o launcher

```bash
TV_HOST=<tv ip> STOCK_LAUNCHER=com.google.android.apps.tv.launcherx HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/philips-google-tv-ta7/theme
```

Precisa do JDK 17+ e do Android SDK (plataforma 34, build-tools 34). `HOME_KEY_SERVICE=1` mantém a correção
do botão de engrenagem ligada depois de uma reinstalação. Antes da primeira instalação, verifique se o
assistente de configuração (`com.google.android.tungsten.setupwraith`) não é dono do Wi-Fi em que a TV está
(veja `debloat.txt`).

## Feche o ADB quando terminar

A porta 5555 é em texto puro, então deixe-a desligada: Settings > System > Developer options (Configurações >
Sistema > Opções do desenvolvedor) > desligue a Depuração USB (e a Depuração sem fio, se estiver ligada),
escolha "Revoke USB debugging authorisations" (revogar autorizações de depuração USB) e reinicie a TV.
No PC, `tools/venv/bin/python -I tools/adb-closed.py <tv ip>` deve então informar que a porta está fechada.
Só uma conexão recusada prova isso: com `nc -vz <tv ip> 5555`, só "Connection refused" conta, e um
timeout ou "No route to host" não prova nada.
