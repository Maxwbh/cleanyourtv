> Tradução para o português do Brasil de [examples/dangbei-atom/README.md](../../../../examples/dangbei-atom/README.md). Em caso de divergência, prevalece a página em inglês.

# Dangbei Atom (DBOD02)

Projetor a laser, Google TV no Android 11, placa SDMC (`himalaya`, MediaTek m7332), a mesma placa do
[BenQ GV32](../../../../examples/benq-gv32/debloat.txt). O `debloat.txt` tem a lista e tudo o que foi encontrado nesta unidade;
o `config.json` tem a dock e os botões do controle do proprietário.

Os comandos abaixo são para o Windows PowerShell a partir da raiz do repositório; no Linux ou macOS use os
equivalentes `.sh` com `TV_HOST=<projector ip>` na frente. Todos precisam do ADB, que é desligado depois da
configuração: primeiro ligue a Depuração USB (e a Depuração de rede/ADB) nas Opções do desenvolvedor e aceite
o aviso "Allow USB debugging?". Desligue-as de novo depois.

## O que foi mantido de propósito

Foco automático e correção trapezoidal (`com.sdmc.kt`), os botões de menu do projetor e de foco do controle
(`com.sdmc.service`), o pareamento Bluetooth, os serviços de entrada HDMI, o menu do projetor dentro de
`com.android.tv.settings`, a Play Store e o Play Services. Depois de cada mudança nas listas, acione o foco
automático e a correção trapezoidal uma vez pelo controle ou pelo botão lateral.

## Aplicar, compilar, desfazer

```powershell
tools\disable.ps1 -TvHost <projector ip> examples\dangbei-atom\debloat.txt
launcher\build-and-install.ps1 -TvHost <projector ip> -InputKeyService -RestoreKeyServices
tools\restore.ps1 -TvHost <projector ip> examples\dangbei-atom\debloat.txt -Stock com.google.android.apps.tv.launcherx
```

O `build-and-install.ps1` precisa do JDK 17 e do Android SDK (platform 34, build-tools 34.0.0). Ele para na
verificação do Início enquanto o setupwraith está ativado; aplique a lista antes (veja o cabeçalho sobre quem é
dono do Wi-Fi salvo). Passe as duas opções em toda instalação. `-InputKeyService` liga o assistente por trás
dos botões YouTube, Netflix e Prime remapeados; `-RestoreKeyServices` permite que o Início o ligue de novo
depois que o limpador de memória da Dangbei (`com.sdmc.service`) força a parada de todos os apps de terceiros,
o que ele faz sem avisar. Sem isso, os botões param de funcionar depois da primeira varredura. A restauração
traz de volta o início original da Google TV; o launcher (tela inicial) continua instalado.

O tema christmas é enviado por cima com `tools\theme.ps1 -TvHost <projector ip> themes\christmas`; a dock, os
rótulos e os botões acima permanecem, já que o tema não define nenhum deles.

## Reativar um app

Netflix, Prime Video, YouTube, YouTube Music, o app Google TV e o Play Games estão comentados na lista, então
continuam instalados. Para trazer de volta uma das entradas que ainda estão ativas — o player de vídeo da
Dangbei, por exemplo — ative-a e comente a linha dela, para que a próxima aplicação ou `check.py --fix` a
deixe em paz:

```powershell
$env:TV_HOST = '<projector ip>'
tools\venv\Scripts\python.exe tools\tv.py "pm enable com.dangbei.lerad.videoposter"
```

## Mudar a ordem da dock ou o papel de parede

- No projetor: mantenha OK pressionado na pílula Configurações para abrir o menu do launcher, que tem
  Reorder.
- Em definitivo: edite `dock_apps` (e `columns`, para 5 a 7 posições) em
  `launcher/app/src/main/res/values/config.xml` e execute `build-and-install.ps1` de novo, ou coloque as mesmas
  chaves no `config.json` de um tema.
- Papel de parede: crie uma pasta com este `config.json` e um `wallpaper.jpg` ao lado, depois
  `tools\theme.ps1 -TvHost <projector ip> <folder>`. `tools\theme.ps1 -TvHost <projector ip> -Reset` volta ao
  fundo simples. As chaves estão listadas em [themes/README.md](../../themes/README.md).

## Depois de uma atualização de firmware

```powershell
$env:TV_HOST = '<projector ip>'
tools\venv\Scripts\python.exe tools\check.py examples\dangbei-atom\debloat.txt com.gathin.tvhome
tools\venv\Scripts\python.exe tools\check.py --fix examples\dangbei-atom\debloat.txt com.gathin.tvhome
```

O primeiro informa o que a atualização reativou e se o Início ainda é o launcher (saída 1 se houver
divergência); `--fix` desativa esses pacotes de novo e coloca o launcher de volta no Início, com as mesmas
verificações de segurança de Wi-Fi e HDMI da primeira execução. Se o botão YouTube, Netflix ou Prime do
controle parar de funcionar depois, execute `build-and-install.ps1` com `-InputKeyService -RestoreKeyServices`
de novo. O TalkBack e o serviço de controle remoto pelo celular voltam em toda inicialização neste firmware;
eles estão comentados na lista, então não são informados como divergência.

## Ajustes de velocidade nesta unidade

Aplicados em 15 de novembro de 2026 e ainda em vigor após uma reinicialização. A carga média de 60-70 que o
`uptime` mostra não é carga de CPU: ela conta cerca de 67 threads de kernel da MediaTek (`GPIO poll Task`,
`mtk_stall_det/0-3` e outras) em sono ininterruptível, enquanto o `top` mostra a CPU cerca de 85% ociosa. O que
valia a pena mudar era memória e movimento:

```powershell
$env:TV_HOST = '<projector ip>'
# animations at half length (undo: 1.0, or tools\restore.ps1 puts the recorded values back)
tools\venv\Scripts\python.exe tools\tv.py "settings put global window_animation_scale 0.5; settings put global transition_animation_scale 0.5; settings put global animator_duration_scale 0.5"
# keep at most 8 cached apps instead of 32, so free memory dips less and com.sdmc.service sweeps less often
# (undo: device_config delete activity_manager max_cached_processes)
tools\venv\Scripts\python.exe tools\tv.py "device_config put activity_manager max_cached_processes 8"
# no background jobs or alarms for apps only used on screen (undo: the same with allow)
tools\venv\Scripts\python.exe tools\tv.py "cmd appops set be.vrt.vrtnu RUN_ANY_IN_BACKGROUND ignore"
```

A última linha foi executada para Telenet TV, GoPlay, VTM GO, VRT MAX, F1 TV, Twitch, Stremio, Jellyfin,
Downloader e TCL Browser. Descartados aqui: o congelador de apps em cache (o kernel não tem `freezer.killable`
nem cgroup v2), a compactação de apps (sem `/proc/self/reclaim`) e uma interface em 720p (texto mais suave em
um projetor). `cmd package compile -m speed` não mudou nada no TizenTube: a maior parte dele é uma biblioteca
nativa de 60 MB, e o ART deixou sua pequena parte em Java em `quicken`.
