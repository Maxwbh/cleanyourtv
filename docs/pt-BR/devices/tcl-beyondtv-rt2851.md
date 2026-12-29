> Tradução para o português do Brasil de [docs/devices/tcl-beyondtv-rt2851.md](../../devices/tcl-beyondtv-rt2851.md). Em caso de divergência, prevalece a página em inglês.

# TCL BeyondTV (RT2851, Android TV 9): os botões Netflix e T chegam apenas à janela em foco

Medido em uma unidade em 2026-10-26. Esta é uma nota sobre como os botões do fabricante no controle e as
entradas HDMI se comportam neste firmware, não uma lista de debloat: a lista para este firmware é
[`examples/tcl-beyondtv-rt2851/`](../../../examples/tcl-beyondtv-rt2851/debloat.txt). O
[relato da BeyondTV AP08](tcl-beyondtv-ap08.md) é da mesma placa em um build diferente, então confira o
firmware abaixo antes de confiar em qualquer coisa daqui.

## Identifique o firmware

| Campo | Valor observado |
|---|---|
| Modelo | TCL BeyondTV |
| Placa | `RTD2851` |
| Android | Android TV 9 |
| Software | `V8-R851T02-LF1V606` |
| Painel | 1920x1080, 60 Hz |

## Os botões Netflix (4062) e T (4020) nunca chegam a um filtro de teclas de acessibilidade

Nas TCLs com Google TV das outras notas, um serviço de acessibilidade que filtra eventos de tecla (o
`InputKeyService` do launcher (tela inicial)) recebe esses dois botões e pode responder a eles por meio de
`app_keys`. Neste firmware, não: eles chegam apenas à janela em foco. O `logcat` mostra, para cada toque,

```
WindowManager: Unhandled key: win=... keyCode=4062
```

seguido de "No fallback." Portanto, as entradas de `app_keys` para 4062 e 4020 não fazem nada de dentro de
outro app, nem a partir de uma entrada HDMI, não importa como o assistente esteja configurado.

## O que o serviço de teclas da TCL faz em vez disso

O próprio `com.tcl.keycustomfunctionservice` trata os dois botões.

- **T (4020).** A cada toque real, ele envia o broadcast não protegido `tcl.sys.intent.action.TKey` e, a
  partir do uid 1000, inicia a ação `com.tcl.partnercustomizer.tkey`, que `TKeyActivity` e
  `TKeyGalaActivity` em `com.tcl.partnercustomizer` respondem. Uma injeção `input keyevent 4020` **não**
  o dispara: só um toque no controle real dispara, então um teste com `tools/tv.py` não prova nada aqui (a
  mesma cautela da regra "An injected key is not proof" em [AGENTS.md](../AGENTS.pt-BR.md)).
- **Netflix (4062).** Ele envia o broadcast `com.netflix.ninja.intent.action.NETFLIX_KEY`, protegido pela
  permissão `com.netflix.ninja.permission.NETFLIX_KEY`, então nenhum app de terceiros pode recebê-lo. Com a
  Netflix desativada, o botão não faz nada dentro dos apps.

## O gerenciador de janelas vê todas as teclas

O `WindowManager` registra `interceptKeyTi keyCode=N down=true` e `down=false` para cada tecla, seja o que
for que esteja em foco, teclas injetadas incluídas. Isso o torna o único lugar neste firmware em que os dois
botões são visíveis para algo além da janela em foco. Lê-lo exige a permissão `READ_LOGS`, e
`pm grant <package> android.permission.READ_LOGS` via ADB é suficiente para isso no Android 9.

## Entradas HDMI

O HDMI passa por `com.tcl.tvpassthrough/.TvPassThroughService`:

| Porta | Id da entrada |
|---|---|
| HDMI 1 | `com.tcl.tvpassthrough/.TvPassThroughService/HW1413744128` |
| HDMI 2 | `com.tcl.tvpassthrough/.TvPassThroughService/HW1413744384` |
| HDMI 3 | `com.tcl.tvpassthrough/.TvPassThroughService/HW1413744640` |
| HDMI 4 | `com.tcl.tvpassthrough/.TvPassThroughService/HW1413745664` |

Um `VIEW` da URI de passthrough de uma delas é resolvido para `com.tcl.tv/.TVActivity`, então `com.tcl.tv`
é essencial: a lista de exemplo o mantém, e qualquer coisa construída sobre ela também deve mantê-lo.

O `dumpsys tv_input` informou uma porta HDMI vazia (HDMI 1 e HDMI 3 aqui) como estado 1,
`INPUT_STATE_CONNECTED_STANDBY`, e a HDMI 2 com um Chromecast como estado 0, `INPUT_STATE_CONNECTED`. Uma
porta vazia, portanto, não é lida como desconectada neste firmware, e um dispositivo adormecido em espera
informa o mesmo estado 1 de uma porta vazia, então não dá para distinguir os dois apenas pelo estado.

## O atualizador de firmware

`com.tcl.versionUpdateApp` é o atualizador de sistema da TCL. Ele está desativado nesta unidade e na lista de
exemplo (o firmware fica no build instalado); reative-o para atualizações de firmware.

## Outro build, V237: as setas e o OK ficam travados até a Live TV iniciar

Visto em uma TCL 50P8M (Austrália, `ro.product.model` BeyondTV, Android TV 9, software
`V8-R851T02-LF1V237`, patch de segurança 2019-07-05) em 2026-10-26; a propriedade vazia abaixo voltou depois
de um reinício em 2026-11-03. A unidade V606 acima não mostrou isso.

Com o launcher de referência como Início e o launcher original desativado, as setas e o OK do controle não
faziam nada depois de um boot a frio, enquanto volume, Entrada e Configurações ainda funcionavam. Cada
toque no direcional ou em OK injetado via ADB registrava

```
WindowManager: disable all key except volume and power
```

e `getprop sys.enable_key` estava vazia. Iniciar o app Live TV a define como `true`, e as teclas voltam até o
próximo boot:

```
tools/tv.py 'am start -n com.tcl.tv/.TVActivity'
```

`tools/tv.py 'setprop sys.enable_key true'` também liberou a trava. Antes de o launcher original ser
desativado, as teclas funcionavam, mas não se rastreou qual parte da configuração original iniciava a Live TV
ou definia a propriedade.

A solução duradoura é `boot_to_live_tv` (`config.xml` ou um tema) com `live_tv_package` definido como
`com.tcl.tv`: o primeiro Início depois do boot abre a Live TV, o que libera a trava, e a tecla Início
funciona dali em diante. O custo é que um boot a frio cai na Live TV, ou na última entrada HDMI, que é o que
`com.tcl.tv` retoma; pressione Início uma vez.
