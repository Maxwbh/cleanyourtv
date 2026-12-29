> Tradução para o português do Brasil de [examples/tcl-65mqled80-google-tv/README.md](../../../../examples/tcl-65mqled80-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 65MQLED80 Google TV

Limpo em 30 de outubro de 2026. Placa G08 (MediaTek tcl9618), Android 14, firmware UTT2.250416.001 AU02, o
mesmo build das listas [65C7L](../tcl-65c7l-google-tv/README.md) e [C755](../../../../examples/tcl-c755-google-tv/debloat.txt).
Comprado na Noruega, em Ethernet embutida. Substitua 192.168.1.50 abaixo pelo endereço IP da sua TV.

O que mudou:

- **23 pacotes desativados**, nenhum desinstalado. Eles estão listados com os motivos em
  [debloat.txt](../../../../examples/tcl-65mqled80-google-tv/debloat.txt):
  rastreamento da TCL (Samba TV, análises da TCL, logs), promoções e canais FAST da TCL, a demonstração de loja, o
  limpador da TCL, o instalador automático de apps de parceiros e a Alexa. O que este dono também desligou (Google
  Assistant, Chromecast, Miracast e T-Cast, o player de mídia USB e a galeria, YouTube Music, o app da loja Google
  TV e o Rakuten TV) está comentado na lista: descomente os que você não usa.
- **Tela inicial do Google TV substituída** pelo launcher de `launcher/`: um dock de vidro fosco com YouTube,
  Netflix, HBO Max, Prime Video e Disney+, cinco colunas e o relógio do launcher como proteção de tela.

Verificado na TV depois: as quatro entradas HDMI, AV e o sintonizador continuam registrados, a TV ao vivo abre
pelo menu Inputs, o YouTube carrega com o DNS privado do AdGuard, ligar a TV cai na nova tela Início, e todos os 32
pacotes que o dono desativou continuaram desligados ao longo de dois reinícios. Uma sessão até agora, ainda sem
dias de convivência.

## Diferenças em relação ao 65C7L

- **Quatro teclas do controle precisam do assistente de teclas.** Com o launcherx desativado, as teclas de
  engrenagem (keycode 83), YouTube (190), Netflix (4062) e Prime Video (4099) não faziam nada nesta unidade,
  enquanto no 65C7L todas continuaram funcionando. Input e volume não foram afetados. O
  [config.json](../../../../examples/tcl-65mqled80-google-tv/config.json) mapeia as quatro de novo, lido pelo HomeKeyService do launcher.
- **O assistente custa a rampa do volume.** Com o HomeKeyService vinculado, o Volume + mantido pressionado moveu
  cerca de dois passos em vez de subir em rampa (aqui ele vai por CEC para uma soundbar). Este dono manteve as
  teclas. O contexto está em `docs/devices/tcl-55p71b-g09-key-repeat.md`.
- **O setupwraith era dono da rede Wi-Fi salva, mesmo com a TV rodando em Ethernet.** Desativá-lo apaga essa
  rede. Em Ethernet isso é inofensivo (`FORCE_SETUPWRAITH=1`); no Wi-Fi, esqueça a rede e conecte-se a ela de
  novo nas Configurações antes de aplicar a lista.
- `com.tcl.hotelmenu`, na lista do 65C7L, não está instalado neste modelo.

## Aplique a lista e instale o launcher

1. Aplique a lista. Ela pula a tela inicial original (launcherx), que ainda é dona da tela Início, e o assistente de
   configuração enquanto ele for dono da rede Wi-Fi:

   ```sh
   TV_HOST=192.168.1.50 tools/disable.sh examples/tcl-65mqled80-google-tv/debloat.txt
   ```

2. Compile o launcher e torne-o a tela Início com o assistente de teclas; isso também desativa o launcherx. Precisa do
   JDK 17 e do Android SDK 34 (veja o README principal):

   ```sh
   TV_HOST=192.168.1.50 HOME_KEY_SERVICE=1 launcher/build-and-install.sh
   ```

3. Envie o [config.json](../../../../examples/tcl-65mqled80-google-tv/config.json) desta pasta (dock, colunas, dock de vidro, app de TV ao vivo, teclas do
   controle):

   ```sh
   TV_HOST=192.168.1.50 tools/theme.sh examples/tcl-65mqled80-google-tv
   ```

4. Troque a proteção de tela para o relógio do launcher antes que a proteção de tela promocional do Google
   (dreamx) saia, depois rode o passo 1 de novo para desativar o dreamx e o launcherx:

   ```sh
   TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'
   ```

Depois aperte as teclas de engrenagem, YouTube, Netflix e Prime Video no controle real: uma tecla injetada não
prova que o assistente funciona.

## Desfazer tudo

```sh
TV_HOST=192.168.1.50 tools/restore.sh examples/tcl-65mqled80-google-tv/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/tv.py 'settings delete secure screensaver_components'
```

A primeira linha religa todos os apps desativados e faz da tela inicial do Google TV a tela Início de novo. A segunda
devolve a proteção de tela do Google.
