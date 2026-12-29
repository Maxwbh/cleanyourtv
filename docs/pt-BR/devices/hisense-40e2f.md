> Tradução para o português do Brasil de [docs/devices/hisense-40e2f.md](../../devices/hisense-40e2f.md). Em caso de divergência, prevalece a página em inglês.

# Hisense VIDAA_TV / MTK9255 (China, Android 9): HDMI e transmissão

Notas observadas pelo proprietário sobre a TV Vidaa do mercado chinês cuja lista de debloat é distribuída como
[`examples/hisense-40e2f/debloat.txt`](../../../examples/hisense-40e2f/debloat.txt): os 22 pacotes dessa lista
aplicados em 2026-11-28 (23 com o atualizador OTA, que este proprietário havia desativado na própria TV),
conferidos após reiniciar quatro vezes, com as verificações de HDMI, TV ao vivo, transmissão e controle remoto
do proprietário passando depois. Tudo abaixo foi lido da TV com o ADB, exceto os dois passos feitos com o
controle remoto.

| Campo | Valor observado |
|---|---|
| Modelo / device Android | `VIDAA_TV` / `MTK9255` (placa `mt5862`, MediaTek MStar) |
| Modelo comercial | `40E2F` (`E2FWASU`) |
| Android / API | `9` / `28` |
| Fingerprint da build | `Hisense/VIDAA_TV/MTK9255:9/PPR2.180905.006.A1/02.02.60.01:user/release-keys` |
| Versão do software da TV | `02.02.60.01`, compilada em 2021-06-04 |
| ABIs de aplicativos | `armeabi-v7a` (somente 32 bits) |
| ADB | `ro.adb.secure=1`; Depuração de rede, a TV não tem porta USB ligada ao ADB |

## HDMI: `com.hisense.tv.tiletransition` não é só animação

`dumpsys tv_input` nesta build não lista **nenhuma entrada** — `mInputMap`, `mHwInputIdMap` e
`mHdmiDeviceList` estão vazios — então não há lista de HDMI para um menu de Entradas ler. O painel de fontes
do próprio app de TV ao vivo original é a forma de trocar, e é para ele que o `source_panel_service` do
launcher aponta.

Desativar `com.hisense.tv.tiletransition` parece, portanto, inofensivo, e não é: com ele desativado, HDMI 1 e
HDMI 2 pararam de alternar (`AppTransitionManager.startSourceFromLauncher` se vincula ao
`TileAnimationService` dele, em código de fabricante no estilo `DuraSpeed`). Reativá-lo trouxe as duas portas
de volta, no mesmo boot, sem nenhuma outra mudança. Ele é mantido ativado na lista e isso também está anotado
lá.

## Transmissão: `MultiScreen_Switch` é derivado de `persist.sys.tofac_mode`

Sintoma: a tela de Cast/AirPlay do celular não encontra a TV, e o `logcat` diz por quê:

```text
hiservice: <BootReceiver>multiscreen switch is down,not start service!
AirPlayReceiver: multiscreen switch is down,not start LeboService!
```

A chave é `Settings.System.MultiScreen_Switch`, e nesta build ela é **0**. O valor não é armazenado de forma
independente: o `DatabaseHelper.loadMultiscreenSwitchSetting()` do `SettingsProvider` o grava a partir de uma
propriedade,

```text
MultiScreen_Switch = (persist.sys.tofac_mode == "U") ? "1" : "0"
```

e a TV vem com `persist.sys.tofac_mode` = **`M`**, então a chave é 0 e a pilha de transmissão nunca inicia.
Coloque a flag no modo de usuário **pelas Configurações da própria TV, com o controle remoto** (M → U). Após
reiniciar, a chave lê 1 e a transmissão sobe sozinha, sem nenhum ADB envolvido:

```text
adb shell getprop persist.sys.tofac_mode            # U
adb shell settings get system MultiScreen_Switch    # 1
adb shell dumpsys activity services | grep -i hpplay
```

Duas coisas **não** funcionam, e vale a pena conhecer ambas antes de tentar:

- `adb shell setprop persist.sys.tofac_mode U` é aceito enquanto a TV está ligada, e o firmware grava `M` por
  cima no boot seguinte. O caminho do próprio controle remoto é o que ele mantém.
- Um app também não consegue gravar a configuração. O
  `enforceRestrictedSystemSettingsMutationForCallingPackage` do `SettingsProvider` isenta apenas os uid 0,
  1000 e 2000 (e os priv-apps por meio de `privateFlags & 8`): qualquer outro pacote só pode gravar os nomes
  em `Settings.System.PUBLIC_SETTINGS`, e todo o resto lança
  `IllegalArgumentException: You cannot keep your settings in the secure settings.` Portanto, um app auxiliar
  executado no boot não substitui o passo com o controle remoto.

## Home: o firmware inicia o launcher original no boot a frio, não ao despertar

`com.jamdeo.tv.vod` permanece ativado aqui, e o launcher substituto é definido como Home. Em um **boot a
frio**, o firmware inicia ele mesmo o launcher original, a partir de `uid 0`, antes de qualquer outra coisa
aparecer na tela:

```text
ActivityManager: initAppWhiteList, App first white list for booting: com.jamdeo.tv.vod
ActivityManager: START {act=android.intent.action.MAIN cat=[HOME] cmp=com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity} from uid 0
```

A tela Início substituta então vem para a frente alguns segundos depois, de modo que o 聚好看 fica visível por um
instante em um boot a frio e em uma queda de energia. A tecla liga/desliga do controle é **espera**, não uma
reinicialização: o painel se apaga com o Android ainda rodando, e ligá-lo de volta envia `ACTION_PANEL_ON`,
que inicia a tela Início diretamente. Nada inicia o launcher original nesse momento, portanto não se vê nenhum flash
em um ciclo normal de ligar/desligar. Desativar `com.jamdeo.tv.vod` removeria o flash, mas ele é o recurso de
reserva da TV para as fontes de entrada, e a lista não mexe nele.
