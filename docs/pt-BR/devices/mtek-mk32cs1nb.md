> Tradução para o português do Brasil de [docs/devices/mtek-mk32cs1nb.md](../../devices/mtek-mk32cs1nb.md). Em caso de divergência, prevalece a página em inglês.

# Mtek MK32CS1NB 32" (CVTE TP.MT5510I.PB801, MT5863)

Veja também o [relato do Sankey CLED40SID3 PB805](sankey-cled40sid3.md).

Android 7.0 (SDK 24), firmware `20171230_042214`, 1 GB de RAM e 8 GB de flash, launcher (tela inicial) original
`com.cvte.tv.launcher`. A placa é a `TP.MT5510I.PB801` da CVTE com um MediaTek MT5863.

Esta é uma sessão em um único aparelho: o launcher rodou nele a partir de um build local, e nenhuma lista de
debloat foi guardada. O launcher do repositório continua no Android 8.0 (`minSdk 26` em
`launcher/app/build.gradle`), então um aparelho com Android 7 responde `INSTALL_FAILED_OLDER_SDK`, e o `PROMPT.md`
manda oferecer a parte do debloat e avisar que o launcher não pode ser instalado. O que vem a seguir é o fork que o
dono compilou no lugar, mantido aqui porque é a parte que outro dono desta placa teria de refazer.

## ADB, sem Opções do desenvolvedor

Este firmware não tem a tela de Opções do desenvolvedor. O ADB fica no menu de fábrica da CVTE, o caminho que
[`examples/super-general-cvte-t972`](../../../examples/super-general-cvte-t972/README.md) registra para a mesma placa
MT5863: com uma fonte na frente (TV ou HDMI, não o launcher), aperte MENU e depois 1 1 4 7 no controle, e
configure DEBUG > ADB ENABLE.

O aviso "Allow USB debugging?" só apareceu depois de tirar o aparelho da tomada e ligá-lo de novo; o modo de
espera não foi suficiente.

A regra do AGENTS.md vale como em qualquer outro lugar: o menu de fábrica é aberto com o controle para obter o ADB
e desligado do mesmo jeito quando a sessão termina, e nenhum pacote de teste nele é iniciado, nem pelo shell nem à
mão. Encerre a sessão como de costume; depois, `tools/adb-closed.py <tv ip>` precisa informar a porta fechada.

## A porta USB pertence ao adb enquanto a depuração está ligada

Com ADB ENABLE ligado nesse menu, `sys.usb.config` e `sys.usb.state` ficam em `adb`, então a porta serve apenas à
depuração: um receptor Logitech K400 Plus nunca foi listado (`/proc/bus/input/devices` mostrava o controle e um
dispositivo interno, `dumpsys usb` apenas o módulo Wi-Fi da MediaTek), e o mesmo receptor funciona em um
computador. Desligar DEBUG > ADB ENABLE e depois tirar o aparelho da tomada antes de ligá-lo traz o teclado de
volta. Faça a sessão inteira com o ADB ligado e conecte os periféricos depois.

## Um build local para Android 7

Só o `minSdk 24` instala e depois quebra na inicialização com `NoClassDefFoundError: java.time.LocalDate`: o
launcher usa `java.time` em `MainActivity.java`, `Sun.java`, `Festival.java`, `SkyView.java` e
`ClockScene.java`. Duas mudanças fizeram o fork rodar neste aparelho:

- desugaring da biblioteca principal: `coreLibraryDesugaringEnabled true` em `compileOptions` e uma dependência
  `coreLibraryDesugaring` de `com.android.tools:desugar_jdk_libs`;
- as quatro chamadas de API 26+ que o `lintRelease` aponta, cada uma substituída:

| em | chamada | substituída por |
|---|---|---|
| `MainActivity.java` | `PackageManager.getChangedPackages` | comparar a contagem de pacotes instalados |
| `UiFont.java` | `Resources.getFont` | `ResourcesCompat.getFont` |
| `WallpaperCaptions.java` | `Files.readAllLines(file.toPath())` | um `BufferedReader` simples |
| `WallpaperPlayer.java` | `Bitmap.Config.HARDWARE` | o mesmo bitmap sem isso, pois `HARDWARE` é do Android 8 em diante |

O `lintRelease` então não aponta nenhum erro NewApi no fork. O Início, o dock, o menu do bloco, a biblioteca de
aplicativos e os botões de Configurações e de rede funcionam, uma reinicialização volta ao launcher, e ele ocupa
cerca de 28 MB de heap.

## Início e a regra da CVTE

O launcher original é `com.cvte.tv.launcher`. Em uma placa `com.cvte.*`, o AGENTS.md mantém esse launcher
ativado: o novo é definido como Início, o aparelho é reiniciado uma vez, e o Início e o ADB são confirmados antes
de qualquer outra coisa. A sessão terminou com o Início no novo launcher e o original ainda instalado, e o relato
não registra qual comando fez a mudança, então considere essa etapa como não verificada aqui e confira no aparelho
com `dumpsys activity activities | grep mFocusedApp`.

## As entradas HDMI precisam da activity e do extra próprios da CVTE

O aplicativo de TV da CVTE ignora o `ACTION_VIEW` de passthrough padrão em uma URI de canal, então o menu Inputs
lista portas cujas linhas não fazem nada. Ele troca de entrada quando o intent nomeia
`com.cvte.tv.androidsetting/.TvSettingActivity` e leva o id da entrada como o extra int `MTK_EXTRA_INPUT_ID`.

A rota própria do launcher para fabricantes (`input_sources` em [`themes/README.md`](../themes/README.md))
envia o `input_action` configurado com o número da fonte como um extra int chamado `input`
(`MainActivity.openInput`), que não é o que este aplicativo atende, então essa rota precisa da mudança do fork
neste aparelho. Com ela, o menu Inputs lista HDMI 1 a 3 como `HW4` a `HW6`, e as três trocam com um dispositivo
conectado.

## Limitações

- A tecla SOURCE do controle pertence ao serviço de teclas da CVTE e só funciona enquanto a própria tela de TV
  dele está na frente, então não faz nada a partir do Início do launcher.
- AV, YPbPr e VGA não estão no menu Inputs. A linha Live TV abre a tela de TV, cuja tecla SOURCE as lista.

Registrado a partir de [#1664](https://github.com/Gathin23/cleanyourtv/issues/1664).
