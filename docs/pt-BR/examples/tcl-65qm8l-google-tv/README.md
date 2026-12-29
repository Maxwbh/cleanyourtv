> Tradução para o português do Brasil de [examples/tcl-65qm8l-google-tv/README.md](../../../../examples/tcl-65qm8l-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 65" QM8L Google TV (EUA)

Limpo em 26 de outubro de 2026, em uma unidade real, em uma única sessão. Placa **G17** (MediaTek tcl9655),
produto `G17_4K_US`, Android 14, firmware `UTT2.250416.001 AU27`. A mesma placa do
[65C8L](../tcl-65c8l-google-tv/README.md) (firmware AU08, Austrália); esta lista é aquela sem os três pacotes que o
build americano não tem. Substitua `<tv ip>` abaixo pelo IP da sua TV.

O que mudou:

- **24 apps desativados**, nenhum desinstalado, listados com os motivos em [debloat.txt](../../../../examples/tcl-65qm8l-google-tv/debloat.txt):
  rastreamento do TCL (ACR da Samba TV, análise BI, logkit), promoções do TCL / canais FAST e a central de
  mensagens, a demonstração de loja e de hotel, o manual eletrônico e o guia de reparo, os instaladores
  automáticos de apps parceiros, o feedback do Google, o atualizador da soundbar, um serviço "AstroTV"
  pré-instalado, a proteção de tela promocional do Google (dreamx), o assistente de configuração (setupwraith)
  e a tela inicial original da Google TV (launcherx).
- **Tela inicial da Google TV substituída** pelo launcher (tela inicial) de `launcher/`, com a proteção de tela
  de relógio dele no lugar da do Google.
- **Botões do controle remapeados**, já que o Início original é que os atendia.

Mantidos: Assistente, Chromecast, AirPlay, Miracast e todos os apps de streaming instalados.

Verificado depois: a TV ao vivo inicia, o painel de fontes do botão Input abre, as quatro entradas HDMI
funcionam, o YouTube transmite com o DNS privado do AdGuard, a TV inicia no Início ao ligar, e os botões
remapeados funcionam no controle real. Todos os 24 pacotes continuaram desativados após uma reinicialização;
nada foi reativado.

Faça um backup completo (listas de pacotes, configurações, `getprop`) na pasta `backup/`, ignorada pelo git,
antes de qualquer mudança.

## Conectando à TV

Este aparelho oferece apenas a **Depuração sem fio** (Settings > System > Developer options), e a porta de
conexão muda após cada reinicialização. Pareie com o código na tela, conecte e depois execute as ferramentas
por essa conexão (Windows, com o platform-tools do Google; veja
[tools/native-adb.md](../../tools/native-adb.md)):

```
adb pair <tv ip>:<pairing-port> <code>
adb connect <tv ip>:<connect-port>
set TV_ADB_BINARY=adb          (PowerShell: $env:TV_ADB_BINARY = 'adb')
set TV_HOST=<tv ip>:<connect-port>
```

Se os scripts informarem `device '<ip>:<port>' not found`, execute `adb connect <tv ip>:<connect-port>` mais uma
vez: o aparelho pode estar registrado apenas sob o nome `adb-...._adb-tls-connect._tcp`. Cada script
`tools/*.sh` tem um equivalente em PowerShell que aceita `-TvHost <tv ip>:<connect-port>`.

## Primeiro, esqueça e conecte de novo o Wi-Fi

O `dumpsys wifi` mostra a rede salva pertencendo ao setupwraith (`cname=...setupwraith`). Desativar o
setupwraith a apagaria e derrubaria o Wi-Fi e o ADB. Na TV, **esqueça a rede e conecte-se a ela de novo** em
Settings > Network & Internet; a posse passa para `com.android.tv.settings`. A Depuração sem fio se desliga
quando o Wi-Fi cai e volta em uma porta nova, então reconecte depois.

## Aplicar a lista e instalar o launcher

Aplique em lotes pequenos, com uma captura de tela entre eles (`tools/tv.py --screenshot shots/01.png HOME`):

1. Desative tudo acima do bloco "Launcher handover" com o `tools/disable.sh` (ou `disable.ps1`).
2. Defina a proteção de tela de relógio e execute a lista completa de novo, para que o setupwraith e o dreamx
   saiam: `tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'`.
3. Compile e instale o launcher. Ele desativa o launcherx assim que assume o Início:
   `launcher/build-and-install.sh` (ou `.ps1`).
4. Envie o [config.json](../../../../examples/tcl-65qm8l-google-tv/config.json) desta pasta: `tools/theme.sh examples/tcl-65qm8l-google-tv`.
5. Para os botões remapeados e o Início ao ligar, instale com os dois assistentes:
   `INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1 launcher/build-and-install.sh`
   (`-InputKeyService -HomeKeyService -RestoreKeyServices` no Windows) e depois envie a configuração de novo.

## Botões do controle

Neste controle, os botões de Configurações, guia de TV e atalhos de apps enviam keycodes distintos, mapeados
em `app_keys` no [config.json](../../../../examples/tcl-65qm8l-google-tv/config.json): Configurações 83, guia de TV 4001 (TV ao vivo), Netflix 4062,
Prime Video 4099, YouTube 190. Eles funcionaram no controle real. **Contrapartida:** o assistente de teclas
interrompe a rampa de volume ao manter pressionado (um passo por toque). Adicione
`"volume_pauses_filter": true` à configuração para amenizar: depois de um toque em Volume, manter pressionado
em até 4 segundos volta a subir continuamente (verificado em um 75QM8L). Ou deixe o assistente desligado para
manter a rampa comum, ao custo dos botões remapeados.

## Segunda unidade: TCL 75QM8L

Mesmo produto (`G17_4K_US`) e firmware (AU27), limpo em 14 de novembro de 2026 e usado por dois dias, com duas
reinicializações. Também desativou os grupos opcionais comentados no fim do [debloat.txt](../../../../examples/tcl-65qm8l-google-tv/debloat.txt):
TCLtv+, a barra de jogos, o player de mídia USB, o navegador TCL, o Play Games, o T-Solo, nove apps de
streaming e o Assistente. Descomente os que você não usa.

- **O botão de estrela** envia `KEYCODE_MACRO_1` (313), uma tecla global que vai para o launcherx desativado,
  então não faz nada até ser mapeada em `app_keys`, por exemplo `"313:org.jellyfin.androidtv"` com o
  assistente de teclas ligado.
- **O botão de TV** é o 4001 acima. O firmware do TCL o entrega ao `GlobalKeyService` da TV ao vivo, que não
  faz nada com ele enquanto a TV ao vivo está fechada (o log diz `isTvActivityOnStarted = false`); sem antena,
  não fazia nada de nada. `"4001:com.tcl.tv"` abre a TV ao vivo na última entrada dela.
- **A engrenagem em todos os apps**: `"83:com.gathin.tvhome/.QuickSettingsActivity"` abre o pequeno painel de
  configurações do launcher por cima de qualquer app, em vez das Configurações da TV. Sem o assistente de
  teclas, `"settings_key_keycodes": [83]` com `"settings_key_panel": true` faz a engrenagem funcionar apenas no
  Início, e o Volume mantido continua com a rampa.
- **TCL tv+ no painel Input**: a fileira Apps do painel tinha um atalho do TCL tv+. Abra o painel, vá à
  direita até **+**, desmarque-o e escolha **Done**.
- **Depois de enviar uma configuração**, o Início reinicia e, se a TV ao vivo estava por último no AirPlay, a
  tela de espera do AirPlay pode vir para a frente. Aperte Início.
- **Nenhuma proteção de tela** inicia enquanto a opção **Stay awake** das Opções do desenvolvedor está ligada.

## Nomes das entradas HDMI

Nomes personalizados como "Cable" ou "Blu-ray" são guardados em uma única configuração, como pares
`<input id>,<name>` unidos por `:`:

```
tools/tv.py 'settings get secure tv_input_custom_labels'
```

Edite o nome do par cujo id termina no número `HW` da porta (HDMI 1 é `HW15`, 2 `HW16`, 3 `HW17`, 4 `HW18`) e
grave a string inteira de volta com `settings put secure tv_input_custom_labels '<value>'`. Não ative o
`inputs_connected_only` do launcher aqui: as quatro portas informam estar desconectadas, então ele oculta todas
as entradas.

## Reativar um app

Na TV: **Settings > Apps > See all apps > Show system apps**, escolha o app, escolha **Enable**. Ou
`tools/tv.py 'pm enable <package>'` e depois coloque um `#` na frente da linha dele no `debloat.txt`.

## Desfazer tudo

```
TV_HOST=<tv ip> tools/restore.sh examples/tcl-65qm8l-google-tv/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv ip> tools/tv.py 'settings delete secure screensaver_components'
```

O DNS privado apontado para um resolvedor que bloqueia anúncios funciona nesta TV (não bloqueia os anúncios do
YouTube); desfaça com `settings put global private_dns_mode opportunistic`.

## Quando terminar

Desligue a Depuração sem fio e a Depuração USB e use **Revoke USB debugging authorisations** (revogar
autorizações de depuração USB) nas Opções do desenvolvedor, reinicie a TV e confira se a porta está fechada
("Connection refused" significa que funcionou): `tools/adb-closed.py <tv ip>`.
