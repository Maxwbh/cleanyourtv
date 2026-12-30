> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mosr4.md](../../devices/xiaomi-mitv-mosr4.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MOSR4 (irobot): segunda unidade, firmware da UE

Google TV / Android 11, build `RTM5.220609.003/1585` (a mesma da primeira unidade), 1,4 GB de RAM.
Lista: [`examples/xiaomi-mitv-mosr4/debloat.txt`](../../../examples/xiaomi-mitv-mosr4/debloat.txt).
Relato do primeiro dia, duas reinicializações.

## Ordem de tomada do controle

Desativar o launcherx enquanto o setupwraith ainda estava ativado deixou a tela Início em
`setupwraith/.RecoveryActivity`. O ADB foi perdido enquanto o Wi-Fi era salvo de novo, a TV foi reiniciada
nesse estado, a configuração inicial rodou de novo e a TV sofreu uma **redefinição de fábrica**.

Se `mFocusedApp` mostrar `.RecoveryActivity`, reative o launcherx primeiro. Não reinicie nesse estado.

O que funcionou, conferido após reiniciar:

1. Salve o Wi-Fi de novo (abaixo) e ligue a depuração USB outra vez.
2. Desative o setupwraith enquanto o launcherx ainda está ativado.
3. Desative o launcherx, `set-home-activity`, pressione a tecla Início, confira o `mFocusedApp`.

## Wi-Fi

A rede salva durante a configuração inicial pertence ao setupwraith (`dumpsys wifi`, `cname=`). Reconectar
mantém esse dono (mesmo ID de rede). Esqueça a rede e conecte-se de novo; ela passa então a pertencer ao
`com.android.tv.settings`. Esquecê-la desligou a depuração USB nesta TV.

## Teclas do controle

| Tecla | Scancode | Código de tecla |
| --- | --- | --- |
| Input | `000c00b2` | 178 `TV_INPUT` |
| Settings | `000c018f` | 176 `SETTINGS` |
| YouTube | `000c0188` | 190 `BUTTON_3` |
| Netflix | `000c008e` | 193 `BUTTON_6` |
| Prime Video | `000c00b0` | 194 `BUTTON_7` |

Com o launcherx desativado, todas as cinco não fazem nada nesta build (`1585`). São teclas globais para o
`com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver`, que inicia atividades do launcherx e
falha. Depois de algumas falhas, o Android para de iniciá-lo:

```
Unable to launch app com.xiaomi.android.tvsetup.partnercustomizer/1000 for broadcast
  Intent { act=android.intent.action.GLOBAL_BUTTON ... }: process is bad
```

Quais delas morrem é uma diferença de build, então leia o logcat antes de instalar qualquer coisa. Na build
`RTM5.220609.003.1493` (launcher (tela inicial) 3.0,
[#1983](https://github.com/Gathin23/cleanyourtv/issues/1983)), só a tecla YouTube estava morta: as teclas
Netflix e Prime Video ainda abriam os apps sem nenhum assistente instalado. O toque em YouTube parava no
próprio tratador de teclas do firmware - `WindowManager: interceptKeyTq keycode=190` e
`MiTVWindowPolicyInjector: mKeyHandlerManager.handleAction190`, sem linha `GLOBAL_BUTTON` e sem início de
atividade - enquanto a Netflix registrava uma linha `GlobalKey` (`start netflix by key`). Uma linha
`GLOBAL_BUTTON` significa que a tecla chegou ao receptor da Xiaomi e morreu com o launcherx; um toque que
para em `handleAction<N>` é um que os assistentes de teclas precisam capturar, e 190 é a tecla que o
`app_keys` carrega abaixo. Naquela unidade, os assistentes não foram testados para o 190, porque custam a
repetição ao vivo do volume (abaixo).

Capture as teclas antes que cheguem lá:

```sh
INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/xiaomi-mitv-mosr4
```

O `config.json` mapeia 190/193/194. Uma tecla mapeada cujo app está desativado é engolida. Conferido com o
controle de verdade (sem linhas `GLOBAL_BUTTON`, sem falhas), usando um filtro de teclas equivalente em um
launcher independente; ainda não com o `com.gathin.tvhome`. A tecla Netflix foi para este receptor, não para
o overseaservice. A tecla de microfone continua funcionando.

Os dois assistentes custam a repetição ao vivo de teclas do controle nesta TV: manter pressionado aumentar
ou diminuir volume move um passo por toque, tanto só com o `InputKeyService` quanto com ambos, e
`dumpsys accessibility` mostra o serviço vinculado com `capabilities=8`
(`CAPABILITY_CAN_FILTER_KEY_EVENTS`) - [#944](https://github.com/Gathin23/cleanyourtv/issues/944).
A bisseção, as formas de voltar a qualquer um dos comportamentos e o modo como a repetição se perde estão na
[nota da G09](tcl-55p71b-g09-key-repeat.md). O controle com a lista vazia não foi tentado aqui: limpar a
lista desconecta as teclas para as quais esta seção instala os assistentes, então "a rampa volta sem nada
vinculado" é a medição daquela nota, não a desta TV.

## Outros

- O `com.mitv.tvhome.mitvplus` é reativado a cada boot.
- O `com.xiaomi.mitv.manualhelp` existe aqui (`/system/customer-app`).
- Troca de HDMI: `ACTION_VIEW` em uma URI de passthrough abre `com.mitv.livetv/.tv.MainActivity`.
- `screencap -p` imprime um banner antes do PNG; capture para `/sdcard` e faça pull.
- O nome do Wi-Fi na barra superior precisa da Localização ligada.
