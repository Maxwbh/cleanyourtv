> Tradução para o português do Brasil de [examples/tcl-65c8l-google-tv/README.md](../../../../examples/tcl-65c8l-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 65" C8L Google TV

Limpa em 24 de outubro de 2026, em uma unidade real, em uma sessão. Placa **G17** (MediaTek tcl9655), produto
`G17_4K_GB`, Android 14, firmware `UTT2.250416.001 AU08`. Uma placa mais nova que a da C7L (G08); esta lista foi
conferida pacote por pacote na unidade com `dumpsys`. Substitua `<tv ip>` abaixo pelo IP da sua TV.

O que mudou:

- **27 apps desativados**, nenhum desinstalado, listados com os motivos em [debloat.txt](../../../../examples/tcl-65c8l-google-tv/debloat.txt):
  rastreamento da TCL (ACR da Samba TV, análise BI, logkit), promoções da TCL / canais FAST / recomendações e a
  central de mensagens, a demonstração de loja e hotel, o e-manual, o guia de reparo e o "cleaner", os
  instaladores automáticos de apps parceiros (gtvpai, partnersetup, smartlink.core), o feedback do Google, a
  ponte T-Cast, o atualizador de soundbar, um serviço "AstroTV" pré-instalado, a proteção de tela promocional
  do Google (dreamx), o assistente de configuração (setupwraith) e o home original do Google TV (launcherx).
- **Home do Google TV substituído** pelo launcher limpo de `launcher/`: uma dock com Netflix, ABC iview, Plex e
  Prime Video, os demais apps em uma grade de 4 colunas e pílulas para Entradas, Wi-Fi e Configurações. A
  proteção de tela de relógio dele substitui a proteção de tela promocional do Google.
- **Botões do controle remapeados** (veja abaixo), já que o home original os atendia.

Mantidos por quem é dono: Google Assistente, Chromecast, AirPlay, Miracast, a barra de jogos, o player de mídia
USB, Play Games, YouTube Music e todo app de streaming instalado.

Conferido depois: a TV ao vivo (sintonizador coaxial) abre, o painel de fontes do botão Input abre, as quatro
entradas HDMI estão registradas (uma chamada "X Box" via CEC), o YouTube transmite e os botões remapeados do
controle funcionam. Os 27 pacotes continuaram desativados após um reinício; nada foi reativado.

Faça um backup completo (listas de pacotes, configurações, `getprop`) na pasta `backup/`, ignorada pelo git,
antes de qualquer mudança.

## Conectando à TV

Este aparelho oferece apenas **Depuração sem fio** (Configurações > Sistema > Opções do desenvolvedor). Não há
porta 5555 comum até você abri-la: pareie com o código na tela, conecte e então mude para TCP:

```
adb pair <tv ip>:<pairing-port> <code>
adb connect <tv ip>:<connect-port>
adb tcpip 5555
adb connect <tv ip>:5555
```

Agora `tools/*` consegue alcançá-la com `TV_HOST=<tv ip>`. Um reinício fecha a 5555; pareie de novo. Cada
script `tools/*.sh` tem um gêmeo em PowerShell (`tools\disable.ps1`, `tools\restore.ps1`, `tools\theme.ps1`,
`launcher\build-and-install.ps1`) que recebe `-TvHost <tv ip>`.

## Primeiro esqueça e reconecte o Wi-Fi (aparelhos só com Wi-Fi)

`dumpsys wifi` mostrou que a rede salva pertencia ao setupwraith (`cname=...setupwraith`). Em uma TV só com
Wi-Fi, desativar o setupwraith apaga essa rede e derruba o Wi-Fi e o ADB. Na TV, **esqueça a rede e conecte-se a
ela de novo** em Configurações > Rede e Internet; a posse passa para `com.android.tv.settings`, e o setupwraith
pode então ser desativado. Os componentes HOME dele não puderam ser desativados separadamente
(`SecurityException` do shell), então o pacote inteiro sai.

## Aplique a lista e instale o launcher

1. Aplique a lista. `tools/disable.sh` pula o setupwraith enquanto ele é dono do Wi-Fi e pula o launcherx
   enquanto ele é dono do Início, então rode, faça o passo 2 e depois rode de novo para concluir os dois:

   ```
   TV_HOST=<tv ip> tools/disable.sh examples/tcl-65c8l-google-tv/debloat.txt
   ```

2. Mude a proteção de tela para o relógio do launcher (o dreamx está na lista):

   ```
   TV_HOST=<tv ip> tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'
   ```

3. Compile o launcher e torne-o o Início (JDK 17, Android SDK 34). Isto desativa o launcherx na ordem
   abre-primeiro e verifica que o Início caiu no novo launcher (ele reverte se o setupwraith o tomar, e é por
   isso que o tratamento de Wi-Fi/setupwraith do passo 1 vem primeiro):

   ```
   TV_HOST=<tv ip> launcher/build-and-install.sh
   ```

4. Envie o [config.json](../../../../examples/tcl-65c8l-google-tv/config.json) desta pasta (dock, colunas, app de TV ao vivo, mapeamentos de botões do
   controle):

   ```
   TV_HOST=<tv ip> tools/theme.sh examples/tcl-65c8l-google-tv
   ```

5. Ligue o assistente de teclas para os botões remapeados funcionarem (veja a troca envolvida abaixo):

   ```
   TV_HOST=<tv ip> INPUT_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1 launcher/build-and-install.sh
   TV_HOST=<tv ip> tools/theme.sh examples/tcl-65c8l-google-tv
   ```

## Botões do controle

Com o launcherx desativado, os botões Settings, guia de TV e atalhos de apps param de funcionar. Neste controle
BT (BT_RC833A_B2) todos compartilham o scancode 240, mas enviam keycodes Android diferentes, então são
mapeados por keycode em `app_keys` do [config.json](../../../../examples/tcl-65c8l-google-tv/config.json):

| Botão | keycode | abre |
|---|---|---|
| Settings | 83 | `com.android.tv.settings` |
| Guia de TV | 4001 | `com.tcl.tv` (TV ao vivo) |
| Netflix | 4062 | `com.netflix.ninja` |
| Prime Video | 4099 | `com.amazon.amazonvideo.livingroom` |
| YouTube | 190 | `com.google.android.youtube.tv` |
| TCL | 4020 | *(não mapeado)* |

**Troca envolvida:** `INPUT_KEY_SERVICE=1` roda um serviço de acessibilidade que filtra teclas, e nesta placa
isso interrompe a repetição contínua do volume (manter Volume anda um passo por toque). É tudo ou nada: deixe o
assistente desligado para manter a rampa ao segurar o volume, ao custo dos botões remapeados. Os botões Início,
Voltar, direcional, OK, Volume, Mudo, Power e Input do controle funcionam de qualquer jeito; o botão físico
Input abre o seletor de fontes do sistema sem assistente.

## Reativar um app

Na TV: **Configurações > Apps > Ver todos os apps > Mostrar apps do sistema**, escolha o app e selecione
**Ativar**. Ou:

```
TV_HOST=<tv ip> tools/tv.py 'pm enable com.tcl.waterfall.overseas'
```

Depois coloque um `#` na frente da linha dele em `debloat.txt`. Deixe `launcherx` e `setupwraith` desativados
enquanto o novo launcher for o Início; use o desfazer completo abaixo.

## Mudar a dock ou o papel de parede

Edite `dock_apps`/`columns` em [config.json](../../../../examples/tcl-65c8l-google-tv/config.json) e envie com o comando do passo 4 (sem recompilar).
Para um papel de parede, coloque `wallpaper.jpg` (1920×1080) nesta pasta e adicione `"wallpaper": true`. Na TV,
mantenha OK pressionado na pílula Configurações para reordenar a dock. Todas as chaves estão em
`themes/README.md`.

Nomes dos pacotes nesta unidade: Netflix `com.netflix.ninja`, ABC iview `au.net.abc.iview`, Plex
`com.plexapp.android`, Prime Video `com.amazon.amazonvideo.livingroom`, Disney+ `com.disney.disneyplus`,
Kayo `au.com.kayosports.tv`, 7plus `com.swm.live`, 9Now `au.com.ninenow.ctv`, 10 `au.com.tenplay`,
SBS `com.sbs.ondemand.tv`, Spotify `com.spotify.tv.android`, YouTube Music
`com.google.android.youtube.tvmusic`, TV ao vivo `com.tcl.tv`.

O DNS privado apontando para um resolvedor que bloqueia anúncios funciona nesta TV (ele não bloqueia anúncios
do YouTube).

## Depois de uma atualização de firmware

```
TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py examples/tcl-65c8l-google-tv/debloat.txt com.gathin.tvhome
```

Adicione `--fix` depois de `check.py` para desativar de novo o que voltou e recolocar o launcher no Home.

## Desfazer tudo

```
TV_HOST=<tv ip> tools/restore.sh examples/tcl-65c8l-google-tv/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv ip> tools/tv.py 'settings delete secure screensaver_components'
```

A primeira linha religa todos os apps desativados e torna o home do Google TV o Início de novo. A segunda
devolve a proteção de tela do Google. Para remover também o novo launcher, rode
`tools/tv.py 'pm uninstall com.gathin.tvhome'`.

## Quando terminar

Desligue a Depuração sem fio/USB e use **Revogar autorizações de depuração USB** nas Opções do desenvolvedor,
reinicie a TV e depois confira que a porta está fechada ("Connection refused" significa que deu certo):

```
tools/adb-closed.py <tv ip>
```
