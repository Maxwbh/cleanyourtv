> Tradução para o português do Brasil de [examples/xiaomi-mitv-mssp2-android11/README.md](../../../../examples/xiaomi-mitv-mssp2-android11/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MSSP2 (volver) no firmware Android 11

`tools/tv.py --probe` informa `ro.product.model = MiTV-MSSP2`, `ro.product.device = volver`, Android 11
(SDK 30), `ro.build.display.id = RTT2.211214.001.933 release-keys`, `ro.adb.secure = 1`, um build de pouca RAM,
no Wi-Fi. A lista do mesmo modelo no Android 9 está em `examples/xiaomi-mitv-mssp2/debloat.txt`; este firmware
tem um conjunto diferente de pacotes da Xiaomi, por isso tem pasta própria.

**Situação:** aplicada em 2026-11-05 em três lotes (telemetria; PatchWall e fileiras de conteúdo; apps
pré-instalados), com uma captura de tela do Início depois de cada um, e depois `launcher/build-and-install.sh`
com a dock definida como Netflix, Prime Video, YouTube e Disney+. Duas reinicializações: o Início subiu como
`com.gathin.tvhome` logo após a tela de inicialização, sem TV ao vivo no meio. No controle real: Início, o
botão Netflix, Input e uma porta HDMI, Configurações e a busca por voz do Google Assistente funcionaram com o
launcher (tela inicial) original desativado, sem nenhum assistente de teclas ligado.
Atualizado em 2026-11-12: uma semana de uso diário sem problemas relatados pelo proprietário. O ADB foi
fechado depois do primeiro dia, então a lista não foi verificada de novo por ADB.

Teclas de canal da TV ao vivo neste firmware: veja as notas em `examples/xiaomi-mitv-mssp2/README.md`, de outra
unidade no mesmo build `RTT2.211214.001.933`.

A lista de debloat desativa 21 pacotes. Prime Video e YouTube Music estão comentados porque este proprietário
os usa.

## Uma segunda unidade: o botão Input precisa de `handle_view_inputs`

Um segundo MiTV-MSSP2 no mesmo build `RTT2.211214.001.933`, configurado em 2026-11-20 por Wi-Fi, sem nada nas
portas USB. Ele teve estes pacotes da lista desativados: as seções de telemetria e de fileiras de conteúdo
como estão, mais TV Manager, o spooler de impressão, Play Games e Play Movies. Mi Music, Mi Gallery e o
player de vídeo Mi foram mantidos porque este proprietário os usa, e o DocuBay não estava instalado. O
launcher de referência foi então instalado com `launcher/build-and-install.sh`, que desativou
`com.google.android.tvlauncher`.

Nesta unidade, o botão Input do controle não fazia nada em lugar nenhum: no Início, dentro de apps e na TV ao
vivo. O `dumpsys window policy` encaminha `KEYCODE_TV_INPUT` para
`com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver`, e o `logcat` mostrava cada toque como:

```
MiTVWindowPolicyInjector: mKeyHandlerManager.handleAction178
GlobalKey: receive KEYCODE_TV_INPUT start activity
ActivityTaskManager: START u0 {act=com.android.tv.action.VIEW_INPUTS flg=0x10000000} from uid 1000
GlobalKey: ActivityNotFound
```

O receptor inicia uma intent `VIEW_INPUTS` sem componente, e nada a atendia depois que o `tvlauncher` foi
desativado. `handle_view_inputs` definido como `true` no `config.xml` (ou no `config.json` de um tema)
resolve, sem assistente de teclas: `cmd package query-activities -a
com.android.tv.action.VIEW_INPUTS` então lista `com.gathin.tvhome/.InputsRequestActivity`. Verificado no
controle real: o botão Input abriu o menu Inputs do launcher no Início e dentro de um app, escolher uma porta
HDMI trocou para ela, e manter Volume + pressionado continuou subindo.

Este relato não explica por que o botão Input funcionava na primeira unidade sem essa opção.
Estas são observações de uma sessão de configuração, não de vários dias de uso.

## O atualizador reativa o PatchWall e o Mi TV+

O atualizador da Xiaomi (`com.xiaomi.mitv.updateservice`) foi mantido para atualizações de firmware. Na
primeira hora, ele instalou um novo PatchWall (09:12) e um novo Mi TV+ (09:20), e cada atualização devolveu o
pacote ao estado ativado: `dumpsys package com.mitv.tvhome.atv` mostrava um `lastUpdateTime` recente e o
atualizador como `lastDisabledCaller`. Os dois continuaram desativados depois de uma verificação com `--fix` e
uma reinicialização. Execute a verificação de vez em quando:

```
TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py --fix examples/xiaomi-mitv-mssp2-android11/debloat.txt com.gathin.tvhome
```

## Desfazer

```
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-mitv-mssp2-android11/debloat.txt
```
