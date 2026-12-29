> Tradução para o português do Brasil de [examples/anker-nebula-d2426/README.md](../../../../examples/anker-nebula-d2426/README.md). Em caso de divergência, prevalece a página em inglês.

# Anker Nebula D2426 (Android TV 14): com debloat e uma tela inicial no estilo Apple TV

Modelo D2426 (nome de firmware `D2426_CapsuleIIIPro`, device `baekdu`, placa SDMC, MediaTek m7632, cerca de
1.7 GB de RAM), Android TV 14 / SDK 34, build `UKNV.260603.001`. Feito por ADB de rede em 2026-10-22 e conferido
com capturas de tela depois de cada passo, uma reinicialização e o controle de verdade.

Todos os comandos abaixo são executados a partir da raiz do repositório. Troque o IP pelo endereço do
projetor (Settings > Network no projetor).

```bash
export TV_HOST=192.168.1.50
```

## O que foi mudado

| | |
|---|---|
| **Desativados** (17 pacotes, nunca desinstalados) | Enviador de logs da Nebula, feedback do Google, serviços de anúncios do Privacy Sandbox, canais "Free TV" da Anoki, instalador automático e atribuição de parceiros, demonstração de loja, proteção de tela Ambient, Google Assistente, Play Games, TalkBack, a tela inicial original e suas fileiras de recomendações/parceiros. A lista completa, com os motivos, está em [`debloat.txt`](../../../../examples/anker-nebula-d2426/debloat.txt) |
| **Voltam depois de cada inicialização** | O firmware reativa `com.cltv.fast` (Free TV) e `com.google.android.katniss` (Assistente/voz) a cada inicialização. Nada os mostra sem a tela Início original, então ficam assim |
| **Mantidos** | YouTube, Prime Video, YouTube Music, Nebula Play, Chromecast integrado, AirPin (AirPlay), todos os apps que você instalou e tudo de que o projetor precisa (HDMI, controle, pareamento Bluetooth, imagem, teclado, Play Store, Play Services). O assistente de configuração fica: ele é o dono do Wi-Fi salvo |
| **Proteção de tela** | Trocada de Ambient para a proteção de tela integrada "Colors" antes de o Ambient ser desativado |
| **Home** | `com.gathin.tvhome`, configurado por [`config.json`](../../../../examples/anker-nebula-d2426/config.json): dock YouTube, Netflix, Disney+, Prime Video; saudação "Sedir"; a pílula do Wi-Fi abre o NordVPN |

Um backup do estado antes de qualquer mudança (listas de pacotes, getprop, todas as configurações, Home,
tamanho da tela) está em `backup/nebula-laser-3-20261022-0140/` (não commitado: contém o número de série e os
nomes dos dispositivos).

## Desfazer tudo

```bash
tools/restore.sh examples/anker-nebula-d2426/debloat.txt com.google.android.tvlauncher   # re-enable all 17, stock Home back
tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.google.android.backdrop/.Backdrop'   # Ambient back
tools/venv/bin/python -I tools/tv.py 'pm uninstall com.gathin.tvhome'   # only to remove the new launcher too
```

## Reativar um app

No projetor: Settings > Apps > See all apps > show system apps > escolha o app > Enable.

Ou por ADB (o ADB precisa estar ligado de novo, veja abaixo):

```bash
tools/venv/bin/python tools/tv.py 'pm enable com.google.android.play.games'
```

Para mantê-lo ativo na próxima vez que a lista for aplicada, coloque um `#` na frente da linha dele no
`debloat.txt`.

## Mudar a ordem do dock ou os apps do dock

No projetor: mantenha OK pressionado na pílula de Configurações (canto superior direito) e escolha a opção de
reordenar, ou abra Launcher settings no mesmo menu.

Ou edite `dock_apps` em [`config.json`](../../../../examples/anker-nebula-d2426/config.json), na ordem que você quer da esquerda para a direita, e
envie:

```bash
tools/theme.sh examples/anker-nebula-d2426
```

Nomes de pacotes: YouTube `com.google.android.youtube.tv`, Netflix `com.netflix.mediaclient`,
Disney+ `com.disney.disneyplus`, Prime Video `com.amazon.amazonvideo.livingroom`, Globoplay `com.globo.globotv`,
Crunchyroll `com.crunchyroll.crunchyroid`, Apple TV `com.apple.atve.androidtv.appletv`, Plex `com.plexapp.android`,
Kodi `org.xbmc.kodi`, VLC `org.videolan.vlc`. A lista completa: `tools/venv/bin/python tools/tv.py 'pm list packages'`.

O Netflix neste projetor é o app de celular, que não tem entrada de TV, então o launcher só o mostra depois que
ele é adicionado pela **App library** (a pílula abaixo da última fileira). Se ele sumir do dock (depois de uma
redefinição dos dados do launcher, por exemplo), adicione-o lá de novo.

Enviar o `config.json` também apaga as escolhas de layout feitas no projetor em Launcher settings.

## Mudar o papel de parede

Coloque um JPEG de 1920×1080 chamado `wallpaper.jpg` ao lado do `config.json` nesta pasta e envie a pasta:

```bash
tools/theme.sh examples/anker-nebula-d2426
```

Apague o `wallpaper.jpg` e envie de novo para o fundo preto liso. `themes/` tem visuais prontos
(`tools/theme.sh themes/aurora`), e `tools/theme.sh --reset` volta aos padrões embutidos do launcher (o que
descarta este dock e a saudação).

## Recompilar e reinstalar o launcher

```bash
STOCK_LAUNCHER=none launcher/build-and-install.sh
tools/disable.sh examples/anker-nebula-d2426/debloat.txt
tools/venv/bin/python -I tools/tv.py 'cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity'
tools/theme.sh examples/anker-nebula-d2426
```

A primeira linha compila e instala o launcher e deixa a tela Início original como está. Se ela falhar, pare aí: a
lista desativa a tela Início original, o que só é seguro depois que a nova está instalada. A lista então desativa os 17
pacotes, a terceira linha torna o launcher novo a tela Início e a última envia o `config.json`. Pressione Home no
controle: se não cair no launcher novo, desfaça como acima.

## Observações deste projetor

- A pílula Entradas lista HDMI 1 (a única entrada); ela abre no player passthrough do Google. Capturas de tela
  de HDMI voltam vazias, o que é do projetor, não uma falha.
- A pílula do Wi-Fi mostra um selo vermelho "VPN desligada" enquanto o NordVPN está desligado. O selo em
  português é longo, então o nome da rede fica de fora até a VPN ser ligada (o selo verde "VPN" é mais curto).
  Mantenha a pílula pressionada para as configurações de Wi-Fi.
- O DNS privado do AdGuard (o extra opcional no README principal) funciona neste build; o YouTube ainda toca
  com ele.
- Todos os botões do controle (Home, Voltar, Settings, botões de apps, mic, foco) foram testados no controle de
  verdade depois que a tela Início original foi desativada e continuam funcionando.

### Segunda unidade (França, 2026-10-27, mesmo build)

- Tudo acima valeu em um segundo D2426 no `UKNV.260603.001`, em três reinicializações. Outros sete pacotes
  desativados por escolha estão no `debloat.txt` como linhas comentadas (Play Movies, YouTube Music,
  texto para fala, sincronização do Calendar, Health Connect, Nearby). `com.android.devicelockcontroller` é um
  pacote protegido: o `pm disable-user` o recusa.
- **O que os pacotes da Nebula mantidos enviam.** O `com.oceanwing.nebulalinker` (mantido: desligamento,
  atualizações de firmware) faz POST para `aiot-nebula-api-pr.goroav.com` cerca de dois minutos depois de cada
  inicialização: `/app/news/get_device_exception` e `/app/news/get_popup_from_device` (pop-ups que o fabricante
  pode empurrar para a tela inicial), e depois consulta `display-ota.goroav.com/v1/app/ota/get_rom_version`
  três vezes. O APK também cita `vsaas-api-qa.eufylife.com` como host reserva.
  `com.zhixin.logservice.nebula`, embora desativado pela lista, ainda tem um processo depois da inicialização
  (persistente, uid de sistema) e contata o mesmo host goroav.
  `tools/tv.py 'logcat -d | grep OkHttp'` mostra tudo.
- A pílula do Wi-Fi diz "Wi-Fi" e nunca o nome da rede nesta unidade, com `ACCESS_FINE_LOCATION` e
  `ACCESS_COARSE_LOCATION` concedidas e a localização ligada (`dumpsys wifi` mostra o SSID). Não resolvido.

### Mais duas unidades (Canadá, 2026-11-22, mesmo build)

Mais dois D2426, mesmo build. O `debloat.txt` foi aplicado nos dois sem nenhuma recusa, extras comentados
incluídos, e a tela Início voltou como `com.gathin.tvhome` depois de uma reinicialização de verdade
(`dumpsys activity activities | grep mFocusedApp`). Com os apps do próprio dono também desligados,
`pm list packages -d` conta 36 naquele que foi mais longe.

- `getprop ro.product.cpu.abilist` responde `armeabi-v7a,armeabi` nos dois, então um APK de 64 bits é recusado:
  instale o build `armeabi-v7a` de qualquer coisa que o ofereça. Isso é o espaço de usuário que vem de fábrica,
  não o que `/proc/cpuinfo` mostra: ele imprime "ARMv7 Processor rev 0" para os quatro núcleos, o que não diz
  nada sobre os núcleos em si. A GPU é uma Mali-G52 com OpenGL ES 3.2.
- Não leia o `/proc/loadavg` neste firmware. As duas unidades ficam entre 48 e 63 com 4 núcleos, inclusive a
  deixada ociosa. Use `top` e `dumpsys meminfo`.
- O Assistente que o firmware traz de volta é caro. A reativação deixa um processo `:search` de
  `com.google.android.katniss` com cerca de 138 MB residentes (`top`, coluna RES), um décimo da RAM, em um
  aparelho sem Home original e sem ninguém usando voz. Esses dois custam mais aqui do que nas unidades
  anteriores. Desligue-os de novo depois de cada inicialização:

  ```bash
  tools/venv/bin/python -I tools/tv.py 'pm disable-user --user 0 com.google.android.katniss'
  tools/venv/bin/python -I tools/tv.py 'pm disable-user --user 0 com.cltv.fast'
  ```

  Reaplicar a lista inteira depois de uma inicialização também funciona, mas só enquanto este launcher for a
  Home: o script verifica a tela Início primeiro e para se outra coisa for a dona.

  Desligá-los aumentou o `SwapFree` em 34 MB, para 216 MB, na unidade que tinha menos folga.

## ADB

O ADB foi deixado ligado no fim da configuração, por escolha. A porta 5555 é em texto puro, então feche-a
quando não precisar mais: Settings > Device Preferences > Developer options > revogue as autorizações de
depuração USB, desligue a Depuração sem fio e a Depuração USB, reinicie e depois verifique a partir do
repositório:

```bash
tools/venv/bin/python tools/adb-closed.py 192.168.1.50
```

Só "Connection refused" (saída 0) prova que a porta está fechada; o `nc` no macOS pode ser bloqueado pela
privacidade de Rede Local, e o "No route to host" dele não prova nada.

Para usar qualquer um dos comandos acima depois, ligue de novo a Depuração USB (e a Depuração sem fio), aceite o
aviso "Allow USB debugging?" e, se a porta 5555 estiver fechada, pareie como descrito no README principal.
