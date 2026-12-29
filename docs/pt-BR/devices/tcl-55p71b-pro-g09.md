> Tradução para o português do Brasil de [docs/devices/tcl-55p71b-pro-g09.md](../../devices/tcl-55p71b-pro-g09.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55P71B Pro: segunda unidade G09, a filtragem de teclas acaba com a repetição das teclas do controle

Verificado em uma TV real em uma sessão em 2026-10-22 (Índia, no Wi-Fi), depois de um reset de fábrica,
e verificado de novo no dia seguinte. Lista complementar: [`examples/tcl-g09-google-tv/`](../../../examples/tcl-g09-google-tv),
cujos pacotes e tabela de botões do controle bateram com esta unidade.

## Identifique o firmware, não só o nome genérico do modelo

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `55P71B Pro`, informado pelo dono; não exposto por `ro.product.model` |
| `ro.product.manufacturer` / `brand` | `TCL` |
| `ro.product.model` | `Smart TV Pro` |
| `ro.product.name` (produto) | `G09_4K_GB` |
| `ro.product.device` | `G09` |
| `ro.hardware` / `ro.board.platform` | `amlogic` / `t5m` |
| `ro.product.board` | `TC8000` |
| Android / SDK | `12` / `31` |
| `ro.build.display.id` / firmware | `STT2.230203.001.AS23 release-keys` |
| Patch de segurança | `2025-09-05` |
| `ro.product.cpu.abilist` | somente `armeabi-v7a,armeabi` (32 bits; sem `arm64`, sem `x86`) |
| `ro.adb.secure` | `1` |

A unidade brasileira em `examples/tcl-g09-google-tv/` informa o mesmo nome de produto no firmware
`STT2.230203.001 AS24`, então é a mesma família de firmware, uma build antes. `Smart TV Pro` e
`G09` sozinhos não determinam o modelo de varejo — várias linhas da TCL os compartilham.

## Segurar o volume não repete enquanto algum serviço que filtra teclas estiver vinculado

A descoberta que justifica esta nota, e o motivo do `key_filter` em `launcher/` (issue #763):

- `HomeKeyService` + `InputKeyService` ativados → segurar volume +/- no controle dá um passo por
  toque.
- Qualquer um dos dois sozinho → continua quebrado.
- Todos os serviços de acessibilidade desligados (`enabled_accessibility_services` vazio,
  `accessibility_enabled 0`) → a repetição volta a funcionar.

Nesta build o caminho do `AccessibilityInputFilter` descarta a repetição automática de teclas para qualquer
serviço que peça `FLAG_REQUEST_FILTER_KEY_EVENTS`; é tudo ou nada. `RemoteKeys.applyKeyFilter` permite que os
serviços continuem vinculados com a flag removida (`"key_filter": false` em um tema), que é a configuração em
que esta unidade ficou — o preço é que os botões do controle abaixo continuam mortos, escolha do usuário.

## O bipe de volume some junto com o launcher original

O bipe que a TV tocava a cada toque de volume desapareceu quando o launcherx foi desativado, e nada o trouxe
de volta: todo pacote removido pelo debloat foi reativado em lotes (`pm enable`), a TV foi reiniciada, e
nenhuma linha do logcat sequer tentou um som ao apertar (`com.tcl.systemui.shared` ainda desenha a barra de
volume). `STREAM_SYSTEM` informa `streamVolume:1` nesta build independentemente de `volume_system`, mas isso é
um beco sem saída de diagnóstico, não o mecanismo — o bipe parece ter sido produzido pela tela inicial
original, não por um pacote específico.

## Botões do controle

| Botão | Keycode | Scancode | Nota |
|---|---|---|---|
| Engrenagem (Settings) | 83 (`KEYCODE_NOTIFICATION`) | 561 | morto sem um assistente; a tela inicial original abria o painel dela |
| Netflix | 4062 | 472 | IR; o `KeyDownBehaviorReceiver` do `com.tcl.ttvs` registra `keyDown：keyString=4062 type=IR` mas não abre nada |
| Prime Video | 4099 | 473 | mesmo caminho (da tabela do exemplo G09) |
| YouTube | 4065 | 569 | mesmo caminho |

Capturado com `tools/tv.py 'logcat -d | grep handleKeyBeforeQueueing'` enquanto se apertava o controle real —
teclas injetadas nunca chegam à filtragem de acessibilidade. As teclas de volume chegam como
`source=0x301, deviceId=6`, scanCode 115.

## Transferência da Home

Igual ao exemplo G09: o `launcherx` é o dono da tela Início (prioridade 2), a `setupwraith/.RecoveryActivity` a
reivindica no momento em que o launcherx é desativado, e a rede Wi-Fi salva pertencia ao setupwraith após o
reset — `dumpsys wifi | grep -o 'cname=[^ ]*'` mostrou `cname=com.google.android.tungsten.setupwraith` até a
rede ser esquecida e reconectada, e depois disso passou a ler `cname=com.android.tv.settings`. Só então o
setupwraith foi desativado e o `build-and-install.sh` executado de novo; a própria checagem de recuperação
dele pegou a transferência que falhou e devolveu o launcherx na primeira vez, exatamente como projetado.

## O que foi mantido e o exemplo desativa

Escolha do dono, verificado funcionando: `com.google.android.apps.mediashell` (Chromecast), `com.tcl.miracast`
+ `com.tcl.magiconnectfree` (espelhamento), `com.tcl.airplay2` + `com.amlogic.airplay` (AirPlay),
`com.google.android.katniss` (Assistente), `com.tcl.hearaid`, `com.tcl.ttvs` (atualizações de firmware; também
é dono do `KeyDownBehaviorReceiver`), `com.google.android.tv.remote.service`, `com.google.android.feedback`.
O conjunto desativado do próprio exemplo também se aplicou sem problemas aqui.

## Limitações

- Uma unidade, dois dias; a lista de mantidos acima é preferência, não uma recomendação em nenhum sentido.
- O bipe não foi recuperado; o mecanismo é desconhecido, então não presuma que os mesmos pacotes sejam
  responsáveis em outras builds do G09.
- O `key_filter` foi verificado na própria build do launcher a partir da `main` mais o patch sob #763;
  ele não existe em builds antigas — a alternativa manual é desativar os dois serviços.
