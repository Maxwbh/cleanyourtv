> Tradução para o português do Brasil de [examples/xiaomi-mitv-mssp3/README.md](../../../../examples/xiaomi-mitv-mssp3/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MSSP3 (machuca): uma segunda unidade no firmware do Android 11

O `debloat.txt` desta pasta foi escrito neste firmware. Esta página é uma segunda unidade no mesmo build:
`tools/tv.py --probe` informa `ro.product.model = MiTV-MSSP3`, `ro.product.device = machuca`, Android 11
(SDK 30), `ro.build.display.id = RTT2.211214.001.1065 release-keys`, `ro.adb.secure = 1`, 1,8 GB de RAM, na
Ethernet.

**Status:** o launcher foi instalado em 2026-11-03 com o gêmeo para Windows de `launcher/build-and-install.sh`
e depois conferido no mesmo dia: Home após um reinício, a pílula de Entradas abrindo o HDMI 1, um app e um vídeo
iniciados a partir do Início, e as teclas Input e Settings abaixo, enviadas por ADB. Ainda não foram vários dias
de uso diário.

## O botão Input do controle precisa de `handle_view_inputs`

Depois que o launcher original é desativado, o botão Input não faz nada até `handle_view_inputs` estar ligado.

- `dumpsys window policy` (`mKeyMapping`) encaminha `KEYCODE_TV_INPUT` (178) e `KEYCODE_SETTINGS` para
  `com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver`.
- Neste build o receptor responde ao 178 com um `com.android.tv.action.VIEW_INPUTS` implícito: o logcat mostra
  `GlobalKey: receive KEYCODE_TV_INPUT start activity` e depois `START u0 {act=com.android.tv.action.VIEW_INPUTS}`.
  O build PI.7524 do Android 9 abre em vez disso o painel de entradas do launcher original; veja a seção do botão
  Input em `examples/xiaomi-mitv-mssp3-android9/debloat.txt`.
- Com `com.google.android.tvlauncher` desativado, nada mais neste firmware atende à ação:
  `cmd package query-activities -a com.android.tv.action.VIEW_INPUTS` imprime `No activities found`.
- Com `handle_view_inputs` definido como `true` em `launcher/app/src/main/res/values/config.xml` (ou em um tema),
  a `InputsRequestActivity` do launcher assume a ação e o menu de Entradas abre de qualquer app.
  `INPUT_KEY_SERVICE` não é necessário neste build, então a troca envolvendo o Volume + mantido descrita para o
  PI.7524 não se aplica.
- Conferido enviando `input keyevent 178` enquanto outro app estava em primeiro plano: o `GlobalKeyReceiver`
  registrou a tecla e o Início subiu com o menu de Entradas aberto. O botão físico Input não foi pressionado nesta
  unidade.
- O botão Settings não precisa de nada: `input keyevent 176` (`KEYCODE_SETTINGS`) ainda abre as Configurações da
  TV com o novo Home.

## Outras notas desta unidade

- Depois de um reinício, a TV mostra `FallbackHome` e depois o app de TV ao vivo, não o Início (`logcat -b events`,
  `wm_set_resumed_activity`: `com.mediatek.wwtv.tvcenter/com.mitv.livetv.nav.TurnkeyUiMainActivity`). O Início
  está a um toque. `boot_to_live_tv` e `power_on_home` foram deixados desligados.
- Diferente do que o cabeçalho de `debloat.txt` relata, Netflix e Prime Video não voltaram aqui: com
  `com.mstar.netflixobserver`, `com.netflix.ninja` e `com.amazon.amazonvideo.livingroom` todos desativados, os
  três continuavam em `pm list packages -d` depois de um reinício. Um reinício foi conferido.

## Uma terceira unidade: o que os botões de apps do controle enviam

Outra MiTV-MSSP3 (`machuca`) no mesmo build, `RTT2.211214.001.1065`, com um controle Bluetooth que
`getevent -pl` lista como `Xiaomi RC`. Os scancodes foram lidos com `getevent -lt` enquanto se apertava o
controle real em 2026-12-22, e os keycodes das linhas `MiTVWindowPolicyInjector` e `GlobalKey` do próprio
firmware no logcat.

| Botão | Scancodes, em ordem | Keycodes | Sem assistente de teclas |
|---|---|---|---|
| Netflix | 393, depois 416 | 190, depois 193 | o app de TV ao vivo abre, depois a Netflix |
| Prime Video | 400, depois 207 | 191, depois 194 | o app de TV ao vivo abre, depois o Prime Video |
| Live TV | 580 | 192 | o app de TV ao vivo |

Um toque em Netflix ou Prime Video são duas teclas: a primeira é solta antes de a segunda ser pressionada. Com o
PatchWall desativado, o `GlobalKeyReceiver` responde à primeira com o app de TV ao vivo. Para dar outro app a
um botão desses, mapeie o segundo scancode e engula o primeiro, senão a TV ao vivo ainda abre por baixo. No
`config.json` de um tema, com `HOME_KEY_SERVICE=1` ou `INPUT_KEY_SERVICE=1` na instalação:

```json
{
  "key_filter": true,
  "app_keys": [
    "scan:393:ignore",
    "scan:416:org.videolan.vlc",
    "scan:400:ignore",
    "scan:207:org.videolan.vlc",
    "scan:580:org.videolan.vlc"
  ]
}
```

Conferido com o controle real e o `HomeKeyService`: com entradas desse formato para um player instalado, os três
botões o abriram, e o logcat não mostrou TV ao vivo, Netflix ou Prime Video iniciando por trás. O assistente
recebe essas teclas antes do `GlobalKeyReceiver`. Se um botão mapeado ainda fizer o trabalho antigo, olhe
`dumpsys input | grep InputFilterEnabled`: `false` significa que nenhum assistente está filtrando teclas.

Diferente da segunda unidade acima, esta estava no Início, não no app de TV ao vivo, depois de cada um de dois
reinícios. A primeira olhada foi 68 segundos depois do início, então o que apareceu antes disso não foi visto.

**Não conferido:** volume mantido com `key_filter` ligado, ligar a partir da espera e o launcher no `main`
atual: estas execuções usaram um build pessoal dele.
