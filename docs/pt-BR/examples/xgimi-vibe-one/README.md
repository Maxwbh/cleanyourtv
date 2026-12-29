> Tradução para o português do Brasil de [examples/xgimi-vibe-one/README.md](../../../../examples/xgimi-vibe-one/README.md). Em caso de divergência, prevalece a página em inglês.

# XGIMI Vibe One (projetor portátil Google TV / Android 11)

Modelo WM03H, device altai (mesma placa do MoGo 3 Pro e do MoGo 4), MediaTek m7332, Android 11
(SDK 30), build RTMA.250416.186.13970001, unidade canadense. 2 GB de RAM. Aplicado e verificado em uma
unidade real em 2026-11-04, incluindo reinicializações, em uma sessão de poucas horas, e não de vários dias.

## Ligar o ADB

As Developer options (Opções do desenvolvedor) oferecem depuração USB e um menu de configuração USB (o RNDIS
nunca apareceu como adaptador de rede no computador Windows). O projetor se enumera como um dispositivo
Google ADB comum por USB, então o caminho mais simples é:

```bash
adb devices                      # accept "Allow USB debugging?" on the projector
adb tcpip 5555
adb connect <projector-ip>:5555
export TV_ADB_BINARY=/absolute/path/to/adb
export TV_HOST=<projector-ip>:5555
tools/venv/bin/python -I tools/tv.py --probe
```

`TV_HOST` precisa do endereço de rede: se receberem o número de série USB puro, as ferramentas pedem ao adb
`<serial>:5555` e param com `device not found`.

**Feche a porta quando terminar.** A porta 5555 é em texto puro, e nesta unidade ela **continuou aberta após
reinicializações**, diferentemente da nota do MoGo 4, então ela não some sozinha. Desligar a depuração USB e
reiniciar a fechou aqui. Confira com `tools/adb-closed.py`:

```bash
python3 -I tools/adb-closed.py <projector-ip>
```

Só a resposta "closed" dele conta. O dispositivo USB não se reenumerou após uma reinicialização, mas a conexão
de rede continuou funcionando até a depuração USB ser desligada.

## Debloat

```bash
TV_ADB_BINARY=<adb> TV_HOST=<ip>:5555 tools/disable.sh examples/xgimi-vibe-one/debloat.txt
```

Com `TV_ADB_BINARY` apontando para um `adb.exe` do Windows a partir do WSL2, cada execução do `disable.sh`
desativou apenas o primeiro pacote da lista e informou os demais como ainda ativados; a causa não foi
determinada. Chamadas individuais de `pm disable-user --user 0 <package>` por `tools/tv.py` funcionaram, cinco
de cada vez, com uma pausa. O `restore.sh` não foi tentado nesta configuração, então confira o resultado dele
do mesmo jeito.

`com.google.android.tungsten.setupwraith` é o dono da rede Wi-Fi salva nesta unidade
(`dumpsys wifi` mostra `cname=com.google.android.tungsten.setupwraith` na entrada conectada), então ele é
mantido. O launcher (tela inicial) original também é mantido: veja abaixo.

Resultado: o Bell Fibe TV (`com.quickplay.android.bellmediaplayer`), o maior processo residente antes do
debloat, com 153 MB e um receptor de boot, não roda mais. Todas as 19 entradas que o proprietário aplicou
continuaram desativadas após uma reinicialização. Seis delas são os streamings pré-instalados - Bell Fibe TV,
Crave, CTV, Haystack, Tubi e Apple TV - que o `debloat.txt` deixa comentados, porque uma lista compartilhada
mantém os apps de streaming ativados: ela desativa 13 pacotes, e descomentar esses seis dá os 19 que esta
unidade usou.

## Launcher

Compilado com `tools/docker-build.sh`, e depois:

```bash
SKIP_BUILD=1 HOME_KEY_SERVICE=1 TV_ADB_BINARY=<adb> TV_HOST=<ip>:5555 launcher/build-and-install.sh
TV_ADB_BINARY=<adb> TV_HOST=<ip>:5555 tools/theme.sh examples/xgimi-vibe-one
```

O `build-and-install.sh` para com "Home resolves to launcherx" porque o `set-home-activity` não se mantém
neste firmware, e sai antes de ativar o assistente. Essa verificação é um falso negativo aqui: ative o
assistente à mão e o redirecionamento do `config.json` faz o resto.

```bash
tools/tv.py "settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService; settings put secure accessibility_enabled 1"
```

O que se manteve nesta unidade, com `com.google.android.apps.tv.launcherx` deixado **ativado** e
`stock_home_redirect` definido:

- Um toque real na tecla Início do controle cai no novo launcher. Um `input keyevent KEYCODE_HOME` injetado
  não, então só um toque no controle conta como prova.
- Após uma reinicialização, o projetor inicia direto no novo launcher sem nenhum toque de tecla.
- As teclas Netflix, YouTube e Prime Video (`KEYCODE_F9`, `F4`, `F8`, os códigos do MoGo 3 Pro / MoGo 4)
  e a tecla de engrenagem (`KEYCODE_NOTIFICATION` 83) funcionaram todas no controle de verdade.
- Manter aumentar ou diminuir volume pressionado não faz nada: cada toque move um passo, a mesma perda de
  repetição automática da nota do MoGo 4 (o assistente é vinculado com `capabilities=8`). Confirmado no
  controle de verdade.
- O autofoco e as outras teclas do projetor foram conferidos à mão e funcionam.

O custo de manter o launcherx ativado é que ele continua residente em segundo plano (cerca de 80 MB em dois
processos). Desativá-lo é possível, mas nesta unidade não foi necessário, e exigiria desativar primeiro o
setupwraith, o que apagaria a rede Wi-Fi.

## Notas sobre o `config.json`

Dock: Netflix, YouTube, Prime Video, Disney+, com `columns` 5 para que o quinto espaço se preencha a partir
da grade. `hidden_apps` mantém Settings (Configurações) fora dos blocos (a pílula Configurações e a tecla de
engrenagem não dependem do bloco), então a Play Store ocupa esse espaço. A chave substitui a lista embutida,
por isso repete essas entradas. Sem sintonizador (`"live_tv_package": ""`), o HDMI abre pela pílula Entradas.
