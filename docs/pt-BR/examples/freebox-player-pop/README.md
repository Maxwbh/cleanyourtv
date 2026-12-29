> Tradução para o português do Brasil de [examples/freebox-player-pop/README.md](../../../../examples/freebox-player-pop/README.md). Em caso de divergência, prevalece a página em inglês.

# Freebox Player POP

O box Android TV 10 da Free (`fbx8am`, Amlogic, 2 GB de RAM, build `QTT8.201201.002.v10.5.66`), debloatado e
rodando o launcher deste repositório no lugar do OQEE. Tudo é desativado, nada é desinstalado.
O `debloat.txt` lista cada pacote e por que ele saiu.

Todos os comandos são executados a partir da raiz do repositório, com o IP do Player em `TV_HOST`
(Paramètres > Réseau et Internet o mostra). O ADB precisa estar ligado para qualquer um deles: Developer
options (Opções do desenvolvedor) > USB debugging (Depuração USB), depois aceite o aviso na TV.

## Instale, do zero ou de novo

```bash
TV_HOST=<player-ip> tools/disable.sh examples/freebox-player-pop/debloat.txt
TV_HOST=<player-ip> STOCK_LAUNCHER=net.oqee.launcher launcher/build-and-install.sh
```

O `build-and-install.sh` compila o launcher, inicia-o e só então desativa o OQEE e o torna a tela inicial.
Ele precisa do JDK 17 e do Android SDK (`brew install openjdk@17` e
`brew install --cask android-commandlinetools`). No macOS, crie o venv com um Python gerenciado pelo uv: o
Python das Command Line Tools é bloqueado pela privacidade de Rede Local ("No route to host"). Veja o
cabeçalho do `debloat.txt`.

## Desfaça tudo

```bash
TV_HOST=<player-ip> tools/restore.sh examples/freebox-player-pop/debloat.txt net.oqee.launcher
```

Ele reativa os pacotes da lista e devolve a tela Início ao OQEE. Ele repete o estado registrado antes da primeira
mudança (`~/.cleanyourtv/recovery-*.json`, então guarde esse arquivo).

## Reative um único app

```bash
TV_HOST=<player-ip> tools/venv/bin/python -I tools/tv.py 'pm enable com.google.android.youtube.tv'
```

Depois comente a linha dele no `debloat.txt`, para que uma execução posterior da lista não o desative de novo.
Para desativar outro app: `pm disable-user --user 0 <package>`. Sem computador: Paramètres > Applications >
Afficher toutes les applications > o app > Activer.

## Mude o dock ou a ordem dele

Edite `dock_apps` em `launcher/app/src/main/res/values/config.xml` e execute
`launcher/build-and-install.sh` de novo. O OQEE, o app de TV ao vivo, é `net.oqee.androidtv`; defina-o também
como `live_tv_package`. Não é preciso recompilar se você usar um tema: coloque
`"dock_apps": [...]` no `config.json` de um tema e envie com `tools/theme.sh`. Você também pode reordenar pela
TV: mantenha OK pressionado na pílula Paramètres.

## Mude o papel de parede

Copie um tema, coloque nele um `wallpaper.jpg` escuro de 1920×1080 e envie:

```bash
cp -r themes/aurora themes/mine     # then replace themes/mine/wallpaper.jpg
TV_HOST=<player-ip> tools/theme.sh themes/mine
TV_HOST=<player-ip> tools/theme.sh --reset   # back to plain black
```

`themes/README.md` lista todas as chaves que um tema pode definir.

## DNS com bloqueio de anúncios (desligado, de propósito)

O DNS público da AdGuard bloqueia `pixel.spotify.com`, de que o app Spotify para TV precisa para iniciar, e
isso quebrava o login do Spotify. O DNS privado do Android aceita um único servidor para o box inteiro, sem
exceções por app, então o bloqueio de anúncios que mantém o Spotify funcionando é um perfil pessoal no NextDNS
ou no AdGuard DNS com `pixel.spotify.com` na lista de permissões - as notas do `debloat.txt` registram como
isso foi nesta TV, que ficou com DNS automático.

O extra opcional de DNS, com os dois comandos e o caminho de volta, está em
[docs/faq.md](../../faq.md#também-dá-para-bloquear-anúncios-dentro-dos-aplicativos); ele não bloqueia anúncios do YouTube. Se o
Spotify mostrar "Vérifiez votre connexion réseau" depois dele, volte o DNS e faça login no Spotify de novo.

## Quando terminar: feche o ADB

A porta 5555 é texto puro. Na TV: Developer options > Revoke USB debugging authorisations (Revogar
autorizações de depuração USB), depois desligue a depuração USB. Então confira pelo Mac que o player recusa a
porta:

```bash
tools/venv/bin/python -I tools/adb-closed.py <player-ip>
```

Ele precisa dizer que a porta está fechada (saída 0); só uma conexão recusada prova isso. Um tempo esgotado ou
"No route to host" não prova nada. Use o Python do venv aqui: a privacidade de Rede Local bloqueou o Python das
Command Line Tools neste Mac (veja o `debloat.txt`).

Além disso: uma atualização do sistema Freebox que reative pacotes significa executar `tools/disable.sh` na
lista de novo.
