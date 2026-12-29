> Tradução para o português do Brasil de [docs/devices/jmgo-n5s-pro.md](../../devices/jmgo-n5s-pro.md). Em caso de divergência, prevalece a página em inglês.

# JMGO N5s Pro: um projetor chinês com LunaOS, ADB sem aviso e uma sessão só de launcher

O JMGO N5s Pro (坚果 N5s Pro) é um projetor LED do mercado chinês que roda o LunaOS da própria JMGO, não o
Google TV. O Android o chama de `K990CN`, em uma placa MediaTek. O parente mais próximo em
[`examples/`](../../../examples/) é o [N1S `holan`](../../../examples/jmgo-n1s-holan/debloat.txt), mas aquela
unidade roda Google TV 14 na Austrália, então a lista dele não vale para este firmware. O launcher (tela
inicial) de referência foi instalado e removido de novo em uma única sessão (o proprietário preferiu a área
de trabalho original); nenhum pacote foi desativado e ainda não há lista de debloat.

## Identifique o firmware

`tools/tv.py --probe` na unidade:

| Campo | Valor observado |
|---|---|
| Modelo comercial | JMGO N5s Pro (坚果 N5s Pro), China |
| `ro.product.model` / `ro.product.device` | `K990CN` / `K990CN` |
| `ro.product.manufacturer` | `MediaTek` |
| Android / SDK | 11 / 30, JMGO LunaOS |
| `ro.build.display.id` | `K990CN-userdebug 11 RP1A.200720.011 1.1.31.7 dev-keys` |
| `ro.adb.secure` | `0` |

A string da build diz `userdebug ... dev-keys`, o que é incomum em uma unidade de varejo.

## Como abrir o ADB neste firmware

A receita usual do Android TV não faz nada aqui: não há um item de número da build visível que desbloqueie
uma tela de Developer options (Opções do desenvolvedor) depois de sete toques. O que funciona é a convenção
antiga da JMGO:

1. Settings (Configurações) → About (关于本机) → System version (系统版本).
2. Pressione OK nessa linha repetidamente, até uma dúzia de vezes, até que uma notificação confirme o ADB.
3. Há uma opção de "console debugging" (console 调试) abaixo da opção de ADB; ela não é necessária para o ADB
   de rede.

Como `ro.adb.secure` é `0`, a porta 5555 abre **sem o aviso "Allow USB debugging?" no projetor**: qualquer
aparelho na rede local obtém um shell assim que a opção é ligada. Desligue o ADB quando o trabalho terminar e
confira a porta com `tools/adb-closed.py <ip>`. O cliente Python em `tools/tv.py` se conecta sem nenhuma etapa
de autorização nesta unidade.

## Panorama de pacotes (observado, nada desativado)

O conjunto de pré-instalados chinês difere da lista do N1S. Pacotes presentes nesta build, todos deixados
ativados:

```text
# JMGO tracker and preloads
com.jmgo.spider                        # tracker, same package the N1S list disables
com.jmgo.appstore                      # JMGO app store
com.jmgo.os.gamecenter
com.jmgo.browser
com.jmgo.helpcenter
com.jmgo.music
com.jmgo.arwen                         # music splash activity, starts with no visible trigger
com.jmgo.miiot                         # Mi Home / IoT link
com.jmgo.mtc

# China video preloads
com.xiaodianshi.tv.yst                 # 云视听小电视, Bilibili TV
com.ktcp.video                         # 云视听极光, Tencent Video TV
com.bajintech.assistant

# Cast, retail demo, phone remote
com.jmgo.holacast.x                    # screen cast receiver (HolaCast)
fusion.android.tv.demo
com.softwinner.tvremoteserver          # phone-remote server, despite the MediaTek board
```

O launcher original é `com.jmgo.launcher`, atividade Home
`com.jmgo.launcher/com.jmgo.os.home.HomeActivity`. O projetor não tem sintonizador nem app de TV ao vivo.
Presume-se que a ótica e o controle remoto dependam dos pacotes que a lista do N1S mantém: `com.jmgo.hippo`,
`com.jmgo.autofocus`, `com.jmgo.tofautofocus`, `com.jmgo.autokeystone`, `com.jmgo.dewarping`,
`com.jmgo.ptz`, `com.jmgo.autobrightness`, `com.jmgo.autocolortemp`, `com.jmgo.aieyeprotector`,
`com.jmgo.a2dpsinkservice`, `com.jmgo.remotecontrolota`, `com.jmgo.accessory` — nenhum deles foi tocado
aqui.

## Sessão do launcher: instalação, troca da tela Início, reversão completa

O launcher de referência deste repositório foi compilado (AGP 8.5.2 / Gradle 8.9 / JDK 17,
`assembleRelease`, 470 KB) e instalado por ADB com `tools/b64push.py` mais `pm install -r`. No Android 11,
tudo em `launcher/build-and-install.ps1` funcionou como escrito, com `-StockLauncher com.jmgo.launcher`:

1. `cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity` teve sucesso.
2. O launcher iniciou a frio em 652 ms (`am start -W`).
3. `pm disable-user --user 0 com.jmgo.launcher`, depois `set-home-activity` de novo, depois
   `cmd package resolve-activity` confirmou que a tela Início era resolvida para `com.gathin.tvhome`.
4. `dumpsys activity activities` mostrou `mFocusedApp` como o novo launcher.

O caminho de reversão foi verificado na mesma sessão e é do que outro proprietário precisa:

```sh
pm enable --user 0 com.jmgo.launcher
cmd package set-home-activity --user 0 com.jmgo.launcher/com.jmgo.os.home.HomeActivity
pm uninstall com.gathin.tvhome
```

seguido de `input keyevent KEYCODE_HOME` e da verificação de `mFocusedApp`. O proprietário ficou na área de
trabalho LunaOS original por preferência; esta é uma nota de procedimento, não uma recomendação para trocar.

No [JMGO G9S](jmgo-g9s.md), um parente próximo, o `com.jmgo.tv` (o app de entrada HDMI) também responde a
HOME, e aquele proprietário deixou deliberadamente o `com.jmgo.launcher` ativado. Esta sessão do N5s Pro
passou a tela Início sem problemas com o projetor ligado, mas não reiniciou com o launcher original desativado,
então a mesma ressalva não foi testada aqui.

## Limitações

- Uma unidade, uma sessão, nenhum teste de reinicialização enquanto o launcher substituto era a Home.
- Nenhum pacote foi desativado, então nada aqui é uma lista de debloat; os grupos de pacotes acima são
  observações, não recomendações.
- O comportamento das atualizações de firmware é desconhecido; uma atualização futura pode mudar o gatilho do
  ADB ou os pré-instalados.
- Promova isto a `examples/jmgo-n5s-pro/` quando alguém tiver aplicado uma lista, convivido com ela por alguns
  dias e puder dizer o que uma reinicialização e uma atualização de firmware trazem de volta.
