> Tradução para o português do Brasil de [examples/tcl-c845x2-google-tv/README.md](../../../../examples/tcl-c845x2-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 75C845X2 (Reino Unido/Europa), Google TV 14

- **TV:** TCL 75C845X2, build do Reino Unido/Europa. String do modelo "Smart TV Pro", produto `G08_4K_GB`, MediaTek `tcl9618`, Android TV OS 14 (Google TV).
- **Firmware:** `V8-0012T01-LF1V667`, fingerprint `TCL/G08_4K_GB/G08:14/UTT2.250416.001/AU04:user/release-keys`.
- **Baseado em:** [`tcl-c755-google-tv`](../../../../examples/tcl-c755-google-tv/debloat.txt), mesma placa G08 e mesmo conjunto de pacotes.
- **Testado:** aplicado em um 75C845X2 real em 2026-10-20. Home, o launcher e os apps da dock dele funcionaram depois.

## Diferenças em relação à lista do C755

- YouTube (`com.google.android.youtube.tv`) e Google Play Filmes e TV (`com.google.android.videos`) estão desativados, porque o SmartTube é usado no lugar.
- Chromecast, AirPlay (três pacotes) e a barra de jogos são mantidos (comentados).
- `com.tcl.hotelmenu` e `au.com.stan.and` não estão neste build do Reino Unido. Os erros "Unknown package" deles são inofensivos.

## Problema conhecido: Settings > Accounts & profiles fica vazio

Desativar o launcher original (`com.google.android.apps.tv.launcherx`) esvazia essa página, porque neste
firmware é o launcherx que a serve. As contas não são apagadas. Como trocar de perfil mesmo assim (ativar o launcherx
por um momento, depois desativá-lo e definir o Início de novo) está em [TROUBLESHOOTING](../../TROUBLESHOOTING.md),
em "Accounts & profiles is empty after the stock launcher is disabled". A maior parte das trocas de conta também pode ser
feita dentro de cada app (YouTube, Plex, SmartTube).

Não confirmado: `pm list users` também mostra `configured_user` (10) e `new_user` (11). Se outros perfis do Google rodam como usuários separados do Android não foi testado (`am get-current-user` em cada perfil mostraria).

## Segunda unidade: 55C845X2, os botões do controle e o custo deles

- **TV:** TCL 55C845X2, mesmo produto (`G08_4K_GB`) e firmware (`V8-0012T01-LF1V667`, AU04) acima. Controle `BT_RC833_U1`.
- **Testado:** 2026-10-27 e 28, um proprietário, com o launcher CleanYourTV como Início e `HOME_KEY_SERVICE=1`.
- **Desativados:** um subconjunto desta lista em três lotes, mais o launcherx. Os lotes foram rastreamento e anúncios (`com.tcl.ttvs`,
  `com.tcl.interactive`, `com.tcl.partnercustomizer`, `com.tcl.tv.tclhome_passive`), pré-instalados não usados (Play Games,
  YouTube Music, Play Filmes e TV, os apps de feedback, `com.google.android.partnersetup`,
  `android.autoinstalls.config.google.gtvpai`, `com.tcl.guard`, `com.tcl.UpdatePeripheral`), depois `dreamx` e
  `setupwraith`. O YouTube ficou, por causa do YouTube Premium. Chromecast, AirPlay, o Assistente, o controle pelo celular e a
  barra de jogos também foram mantidos.
- **Já desativados na primeira leitura:** 16 pacotes da TCL, incluindo `com.tcl.browser`, `com.tcl.miracast`,
  `com.tcl.gallery` e `com.tcl.inputmethod.international`. `tools/restore.sh` os deixa desativados.

### A rede Wi-Fi que o setupwraith possuía

A primeira execução de `launcher/build-and-install.sh` parou e fez o rollback: o Início resolvia para
`com.google.android.tungsten.setupwraith/.RecoveryActivity`. `dumpsys wifi | grep -o 'cname=[^ ]*'` mostrou que uma
rede salva tinha sido criada pelo setupwraith durante a configuração inicial. A TV estava conectada por outra rede salva, então
aquela foi esquecida (`cmd wifi forget-network <id>`). Depois disso, desativar o setupwraith manteve o Wi-Fi e o ADB, e
a segunda instalação tornou o launcher o Home.

### Keycodes do controle

Eles foram lidos de `InputReader: TIDD: keyCode=...` no logcat enquanto o proprietário pressionava cada botão. Os scan
codes são os códigos de uso `0x000c....` no nó consumer-control do controle.

| Botão | Keycode | Uso | Com o launcherx desativado e sem assistente |
|---|---|---|---|
| Settings (engrenagem) | 83 | `0x0c0055` | nada |
| Netflix | 4062 | `0x0c0051` | nada |
| Prime Video | 4099 | `0x0c005f` | nada |
| YouTube | 190 | `0x0c0057` | nada |
| TCL Home | 4137 | `0x0c003a` | um painel da TCL |
| TCL Channel | 4020 | `0x0c0053` | nada |
| Web | 4159 | `0x0c029c` | nada |
| Input | `KEYCODE_TV_INPUT` | | o painel de fontes da TCL, antes que qualquer assistente o veja |

[`config.json`](../../../../examples/tcl-c845x2-google-tv/config.json) traz de volta os quatro primeiros com `HOME_KEY_SERVICE=1`. As mesmas entradas, compiladas no
`config.xml` em vez de enviadas como tema, funcionaram quando o proprietário pressionou cada botão no controle real. Para fazer o TCL Home não fazer nada, adicione `"4137:ignore"` a `app_keys`. TCL Channel e Web podem abrir
qualquer app do mesmo jeito (`"4159:<package>"`).

### O que o assistente custa: teclas mantidas pressionadas param de repetir

Com o `HomeKeyService` vinculado, manter D-pad Down pressionado por 5 segundos no Início registrou um `handleKeyBeforeQueueing ...
KEYCODE_DPAD_DOWN ... repeatCount=0`, um `inputFilter host injectInputEvent` com o mesmo evento e o
`ACTION_UP` 5 segundos depois, sem repetições no meio, então o foco só podia se mover uma vez. Antes de o assistente ser vinculado,
manter Channel up pressionado nas Configurações da TV chegava a `repeatCount=32`. É a troca descrita na
[nota sobre repetição de tecla do G09](../../devices/tcl-55p71b-g09-key-repeat.md), e aqui ela inclui o D-pad, então
manter uma direção pressionada para rolar ou avançar dentro de apps também anda um passo por toque. Só D-pad Down e Channel up
mantidos pressionados foram medidos; o volume foi pressionado, não mantido. O proprietário manteve o assistente por causa dos botões. A soundbar (HDMI ARC) tem
o próprio controle, que continua subindo o volume em rampa.

### Também verificado nesta unidade

- DNS privado do AdGuard (`dns.adguard-dns.com`) validado.
- Depois de um reinício, todos os pacotes desativados continuaram desativados e a TV subiu no novo Home, sem `power_on_home`.
- A porta 5555 fecha a cada reinício neste firmware. `tools/adb-closed.py` informou que ela recusava depois que a depuração foi
  desligada e a TV reiniciada.
