> Tradução para o português do Brasil de [examples/motorola-mt4310/README.md](../../../../examples/motorola-mt4310/README.md). Em caso de divergência, prevalece a página em inglês.

# Motorola MT4310 (43", Newsan / Hisense hayward, Android TV 11)

O que foi feito nesta TV em 2026-10-21 e como mudar ou desfazer. Os comandos são executados na raiz do
repositório, no Windows; substitua `<tv ip>` pelo endereço da sua TV.

## O que mudou

- **Desativados, não desinstalados:** todos os pacotes em [debloat.txt](../../../../examples/motorola-mt4310/debloat.txt) (demonstração de loja,
  instalações silenciosas da Hisense, telemetria, fileiras de promoções de parceiros, calendário e impressão,
  Play Movies, Play Games, TalkBack/TTS, Arkiv), mais o launcher original `com.google.android.tvlauncher`.
- **Fora da lista:** a busca por voz `com.google.android.katniss` e o `com.google.android.tvrecommendations`.
  O gerenciador de fábrica da TV os liga de novo a cada boot, então desativá-los não se mantém (veja as notas
  abaixo).
- **Novo Início:** o launcher (tela inicial) em `launcher/` (`com.gathin.tvhome`), com o dock desta TV em
  [theme/config.json](../../../../examples/motorola-mt4310/theme/config.json): Netflix, YouTube, Disney+, Magis TV.
- **Deixados em paz:** Netflix, Prime Video, YouTube, YouTube Music, Chromecast integrado, BrowseHere, a proteção
  de tela ambiente, seus próprios aplicativos e tudo que a TV precisa (TV ao vivo, HDMI, teclas do controle,
  Bluetooth, teclado, Play Store, serviços do Google Play).

## Conectando de novo

Ligue a Depuração USB (Configurações > Preferências do dispositivo > Sobre > aperte Versão (Build) 7 vezes, depois
Opções do desenvolvedor). Esta TV abre o ADB de rede na porta 5555 sozinha. Então:

```powershell
$env:TV_HOST = '<tv ip>'
tools\venv\Scripts\python.exe -I tools\tv.py --probe
```

## Reativar um aplicativo

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py 'pm enable --user 0 com.google.android.videos'
```

Troque pelo nome do pacote em `debloat.txt`. Para manter um aplicativo ligado de vez, coloque `#` na frente da
linha dele em `debloat.txt`.

`katniss` é a busca por voz; o botão do microfone também precisa do controle pareado por Bluetooth (a tela de
pareamento que o botão do microfone abre).

## Desfazer tudo

```sh
TV_HOST=<tv ip> tools/restore.sh examples/motorola-mt4310/debloat.txt com.google.android.tvlauncher
```

(`tools\restore.ps1` no Windows.) Isso reativa tudo que a lista desativou e devolve o Início ao launcher
original.

## Mudar a ordem do dock

Edite `dock_apps` em [theme/config.json](../../../../examples/motorola-mt4310/theme/config.json) (nomes de pacotes, da esquerda para a direita; cabem
quatro) e envie, sem precisar recompilar:

```powershell
tools\theme.ps1 -TvHost <tv ip> examples\motorola-mt4310\theme
```

Nomes de pacotes: `tools\venv\Scripts\python.exe -I tools\tv.py 'pm list packages -3'`. Netflix
`com.netflix.ninja`, YouTube `com.google.android.youtube.tv`, Disney+ `com.disney.disneyplus`, Magis
TV `com.android.mgstv`, Prime Video `com.amazon.amazonvideo.livingroom`, Spotify
`com.spotify.tv.android`. A reordenação também funciona na TV: mantenha pressionada a pílula Settings.

## Mudar o papel de parede

Coloque um `wallpaper.jpg` (1280x720 basta para esta TV) ao lado de `theme/config.json`, defina
`"wallpaper": true` ali e envie o tema com o comando acima. `"wallpaper_dim": 40` o escurece
para que os blocos continuem legíveis. Voltar ao preto liso: `"wallpaper": false` e envie de novo. Todas as
chaves de tema: [themes/README.md](../../themes/README.md).

## Recompilar / reinstalar o launcher

```sh
TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/motorola-mt4310/theme
```

O primeiro compila o APK (JDK 17 e o Android SDK), instala-o como Início e desativa o launcher original; o
segundo envia o tema do dock. No Windows: `launcher\build-and-install.ps1` e
`tools\theme.ps1`.

## Notas sobre esta TV

- A cada boot, o `com.at.factory.factorymanager` reativa o `katniss` e o `tvrecommendations` (e o TalkBack
  também volta, mas nunca roda). Desativá-los, limpar as configurações de voz e de escuta de notificações e
  restrições de segundo plano foi tudo desfeito no boot, então a lista deixa os dois ligados. Juntos, eles ocupam
  cerca de 63 MB de RAM (cerca de 315 MB disponíveis depois de uma reinicialização com eles rodando, cerca de
  349 MB sem, de 934 MB). Nunca abra nem desative o próprio gerenciador de fábrica.
- A tela entra em suspensão depois de 5 minutos sem nenhuma tecla (o ajuste de fábrica) e o Wi-Fi cai junto. Se a
  TV ficar inacessível alguns minutos depois de uma reinicialização, ela está dormindo: aperte Power.

- Os botões Input, Netflix, YouTube, Prime Video e Disney+ do controle são tratados pelos próprios serviços de
  teclas MediaTek/CVTE da TV, não pelo launcher original, então continuam funcionando com o novo Início.
- O menu Inputs lista HDMI 1, HDMI 2 e Live TV. A TV não registra nenhuma entrada composta (AV).
- O botão do microfone abre o pareamento Bluetooth: o controle fala por IR até ser pareado, e a busca por voz está
  desligada.
- Desativar o `partnercustomizer` remove os ícones Inputs e Wi-Fi da barra superior do launcher *original*,
  o que só importa se você voltar a ele.
- O `com.google.android.tungsten.setupwraith` fica ligado: ele não disputa o Início neste firmware e era dono de
  uma rede Wi-Fi salva durante a configuração, que o Android apagaria se ele fosse desativado.
