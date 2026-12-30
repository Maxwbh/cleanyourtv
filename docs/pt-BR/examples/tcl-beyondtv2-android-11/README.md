> Tradução para o português do Brasil de [examples/tcl-beyondtv2-android-11/README.md](../../../../examples/tcl-beyondtv2-android-11/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL BeyondTV2, Android 11 (AR05): notas de uma segunda unidade real

Notas de quem é dono de uma segunda unidade real deste exato perfil — mesmo modelo, placa
(`BeyondTV2` / `BeyondTV` / `rtd285o`), mesmo fingerprint
`TCL/BeyondTV2/BeyondTV:11/PPR1.180610.011/AR05:user/release-keys` — registradas em 2026-10-26.
Rastreado durante a issue #1869.

## O botão de voz do controle é roteado pelo OEM, não pelo VoiceInteractionService

`getevent -t -l` mostra o botão de microfone como `KEYCODE_SEARCH` (84) no dispositivo de entrada
`virtual-search` do controle. A cadeia, com cada salto visível nos logs: a TCL traz o app de Home para a
frente (`TclActivityManager`), o `TclWinInjector` faz um **clique sintético no botão de voz do próprio
Home**, o Início dispara `ACTION_ASSIST` e o katniss recebe o fluxo de áudio. Um início do assistente a partir
do segundo plano (um serviço, um `am start` pelo shell, um remapeamento por acessibilidade) é rejeitado no R:

```
W katniss_interactor: Recording audio is not allowed for this invocation on R.
E AudioPolicyIntefaceImpl: getInputForAttr permission denied: recording not allowed for uid 10024
```

Consequência de projeto: um Home que esconde (ou não tem) o próprio botão de voz perde o microfone do
controle neste firmware.

## `com.tcl.guard` está na lista de debloat, e a listagem não é o canal de voz

A lista desta pasta desativa `com.tcl.guard` (TGuard). Medido nesta unidade em 2026-11-17: o pacote informa
`enabled=3` e `pm list packages -d` o lista, mas o processo dele está rodando como uid
`system` (`ps -A | grep com.tcl.guard`) e o botão de voz do controle funciona. Então, depois do debloat,
confira o processo em vez da listagem de desativados antes de concluir que a cadeia de voz acima está
quebrada. Se o processo realmente sumiu na sua unidade, rode `pm enable --user 0 com.tcl.guard` e reinicie
antes de depurar o microfone mais a fundo.

## Reinstalar o pacote do Início quebra a cadeia de voz até o próximo reinício

Reproduzido duas vezes: depois de `adb uninstall` + `adb install` do pacote que é dono do HOME (a
recompilação tinha uma chave de assinatura diferente), todo toque falha com a negação acima, embora a cadeia
do OEM visivelmente rode. `cmd package set-home-activity` **não** a quebra — testado nos dois sentidos,
0 negações. Um único reinício ressincroniza: 3/3 gravações, 0 negações.

Linha de solução de problemas para donos: depois de **instalar, atualizar ou substituir** o pacote que é
dono do Início neste firmware, reinicie uma vez antes de avaliar o botão de voz. Não "depois de mudar o Home".

## O microfone que capta é o do controle, não o da TV

Toda sessão bem-sucedida mostra `AUDIO_DEVICE_IN_BLUETOOTH_BLE` como dispositivo de entrada (16 kHz mono,
`AUDIO_SOURCE_VOICE_RECOGNITION`): o microfone dentro do controle Bluetooth (TCL_RC802VEU2).
Coerente com o fato de a palavra de ativação por voz à distância da TV estar desligada nesta unidade
(`mic_status=0` de `content://atv.hotwordmic/togglestate`) enquanto o botão funciona: são microfones
diferentes.

## O debloat pode voltar depois de um reinício

`com.tcl.bi` e `com.tcl.tv.tclhome_passive` foram desativados e verificados, e foram encontrados **ativados
de novo** no dia seguinte, depois de um reinício (`enabled=0` == DEFAULT). A lista deste perfil já traz
`com.tcl.overseasappshow` como o ativador de boot da família dele; confira esta lista de novo depois de
reinícios. Se desativar `overseasappshow` interrompe o retorno do par de análise de dados ainda não foi
verificado nesta unidade.

## O Início do fabricante volta depois de todo reinício: `com.tcl.overseasappshow`

Registrado em 2026-11-11 nesta unidade, rastreado durante a issue #3478.

Não importa o que defina o Início substituto — `cmd package set-home-activity --user 0` ou o seletor de apps
padrão da própria TV — um boot pode trazer o Início do fabricante de volta. Antes do reinício o Início resolve
para o launcher substituto com `isDefault=true`; depois dele a mesma consulta retorna
`android/com.android.internal.app.ResolverActivity` com `isDefault=false`, e a activity em primeiro plano é o
Home do fabricante. O Início do fabricante continuou **ativado** o tempo todo.

Causa raiz, visível nos logs de boot: o `BootReceiver` de `com.tcl.overseasappshow` roda em
`BOOT_COMPLETED` e reaplica o Início aprovado pelo fabricante. `com.tcl.tv.util.WhiteListUtil` registra
`needBlockThirdPart = true` e procura `/data/whitelist_ui/whitelist` (só root, ausente); o caminho da lista
de permissões persistente fica no armazenamento privado de `com.tcl.versionUpdateApp`, nomeado por
`persist.tcl.whitelistpath`, ilegível sem root. O appop `AUTO_START` que outros firmwares TCL expõem para
colocar um launcher na lista de permissões não existe neste build.

Correção, verificada em dois reinícios completos consecutivos:

1. `adb shell pm disable-user --user 0 com.tcl.overseasappshow`
2. Escolha o launcher substituto no seletor de apps padrão **da própria** TV, não com `set-home-activity`.
3. Dois reinícios completos, depois leia `dumpsys activity activities | grep mResumedActivity`.

É reversível: `pm enable-user --user 0 com.tcl.overseasappshow` mais um reinício trazem de volta o
reabilitador do fabricante. Este é o mesmo pacote que a lista de debloat acima já desativa por outro motivo,
então uma unidade que seguiu aquela lista já tem essa correção.

Conferido de novo em 2026-11-17: o boot naquele dia subiu no launcher substituto com `isDefault=true`,
e `com.tcl.overseasappshow` não tinha processo em execução em `ps -A`.

Armadilha ao conferir quem venceu: `cmd package resolve-activity` imprime o namespace da *activity*, não o
applicationId, e vários builds de launcher compartilham a activity `com.gathin.tvhome`. O applicationId é a
parte antes da barra — `ar.TCL.cleanLauncher/com.gathin.tvhome.MainActivity` nesta unidade — então, com dois
builds instalados, confirme com `dumpsys activity activities | grep mResumedActivity`.

## Armadilhas de medição nesta placa

- `loadavg` não serve para nada aqui: fica em ~19-31 com a CPU 92% ociosa, porque ~12 threads de kernel do
  fabricante ficam em estado `D` (`hw_watchdog`, `rtk_monitor_thr`, `hdmi_detect_tsk`,
  `localDimmingDem`, ...). Julgue a ociosidade pela CPU (`top`) e pelos quadros renderizados
  (`dumpsys gfxinfo`), nunca pela média de carga.
- Uma inicialização a frio do pacote que **é dono** do Início não pode ser medida com `am start -W`
  (`LaunchState UNKNOWN`, `WaitTime` 7-20 ms): em vez disso, leia o
  `Displayed <pkg>/<activity>: +NNNms` do sistema no logcat.
- O TTS do assistente toca no `STREAM_ASSISTANT` (stream 20), que veio em **4/15** nesta unidade sem
  controle para o usuário, e as teclas de volume do controle só mexem no `STREAM_MUSIC`. Aumentar o stream 20
  uma vez na inicialização (`setStreamVolume(20, 10, 0)`, idempotente) é a solução barata.

## Uma segunda unidade: a Hitachi CDH-LE554KSMART22 rebatizada

Uma **Hitachi CDH-LE554KSMART22** de 55" vendida na Argentina informa o mesmo fingerprint da unidade
acima, `TCL/BeyondTV2/BeyondTV:11/PPR1.180610.011/AR05:user/release-keys`, a mesma placa
(`ro.board.platform rtd285o`) e o mesmo conjunto de pacotes pré-instalados. A lista desta pasta se aplica a
ela sem mudanças. Registrado em 2026-10-27, em uma sessão com dois reinícios completos - não dias de uso.

Hardware que vale saber, já que o emblema sugere o contrário: 2 GB de RAM com
`ro.config.low_ram=false` e um `/data` de 10 GB que estava 1% cheio. Nenhuma das pressões de instalação que o
aparelho Hitachi MT9221 de 1 GB sofre (`examples/hitachi-cdh-le32smart21`) se aplica aqui - o APK do launcher
instalou de primeira, sem `pm trim-caches` e sem interferência do TGuard.

### Desativando o overseasappshow primeiro: sem retorno em uma sessão

A nota acima deixa em aberto que "Se desativar `overseasappshow` interrompe o retorno do par de análise de
dados ainda não foi verificado nesta unidade". Nesta, interrompeu. `com.tcl.overseasappshow` foi no
**primeiro** lote, antes de qualquer outra coisa; `com.tcl.bi` e `com.tcl.tv.tclhome_passive` vieram nos
lotes um e dois. Depois de dois reinícios completos, `pm list packages -d` ainda continha todos os 13 pacotes
desativados, sem nada reativado.

Essa é uma evidência mais fraca que o retorno ao qual responde: o par acima voltou **no dia seguinte** a um
reinício, e esta verificação abrange uma sessão. Ela mostra que o ativador de boot não é a única coisa a
descartar, não que o retorno está resolvido. Vale repetir em uma unidade que já tenha rodado por uma semana.

### Duas pequenas diferenças em relação à primeira unidade

- **A rede Wi-Fi salva pertence a `com.android.tv.settings`** aqui, não a `android.uid.system`
  / `com.google.uid.shared`. De qualquer modo ela não é do setupwraith, então o "setupwraith safe" do
  cabeçalho vale - mas é uma terceira string de dono, então leia
  `dumpsys wifi | grep -o 'cname=[^ ]*'` no seu próprio aparelho em vez de comparar com uma das duas já
  anotadas.
- **`tools/disable.sh` recusa `android.autoinstalls.config.tcl.device`** neste firmware, com
  "the TV's dumpsys shows neither a requested nor a granted permission block". O pacote é uma configuração de
  instalação automática de parceiro, sem nenhum caminho de código após o primeiro boot, então foi deixado
  ativado. Ele não está nesta lista, e esta é uma nota para quem o adicionar e se perguntar por que o script
  o pula.

## Uma terceira unidade: a TCL 65P615 (produto `BeyondTV`, firmware ME)

Uma **TCL 65P615** de 65" informa `ro.product.model BeyondTV` - não `BeyondTV2` - mas o mesmo build,
`TCL/BeyondTV/BeyondTV:11/PPR1.180610.011/AR05:user/release-keys`, tipo de cliente `TCL-ME-RT2851-S1`,
software `V8-R851T02-LF1V715`. O conjunto de pacotes pré-instalados dela coincide com esta pasta, então a
lista se aplica sem mudanças. Este firmware também não é o de `examples/tcl-beyondtv-rt2851`: aquela unidade
tem o mesmo nome de produto, mas roda Android 9 (`AP06`). Registrado em 2026-10-28, em uma sessão com um
reinício completo - não dias de uso.

- **Aplicada em quatro lotes** (primeiro o overseasappshow e o grupo de análise/promoções da TCL, depois
  tclhome_master/notereminder e o par de atribuição do Google, depois voz, depois espelhamento, controle pelo
  celular e backdrop), com uma captura de tela após cada um. O Wi-Fi e o Início original continuaram ativos o
  tempo todo.
- **O estado de fábrica difere de novo:** `com.tcl.smartalexa`, `smartconnect.tv` e a Netflix
  (`com.netflix.ninja`) vieram desativados de fábrica nesta unidade, assim como Stan, Rakuten,
  `com.tcl.gallery` e 15 apps `uk.co.freeview.*`. `pm list packages -d` continha 41 pacotes ao todo depois
  da lista.
- **Launcher:** instalado com `launcher/build-and-install.sh`; `com.google.android.tvlauncher` era o único
  Home original, e o Início resolveu para o novo launcher na primeira tentativa. O menu de Entradas listou
  HDMI 1-3, AV e TV ao vivo sem `source_panel_service`.
- **Depois de um reinício** (com `sync` e a espera de 15 s antes): todos os 41 continuavam desativados, nada
  reativado, Home no launcher substituto, o `mediashell` do Chromecast rodando, Wi-Fi ativo. Um teste mais
  longo ainda valeria a pena por causa do retorno do par de análise de dados citado acima.
