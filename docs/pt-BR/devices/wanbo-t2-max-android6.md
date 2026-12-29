> Tradução para o português do Brasil de [docs/devices/wanbo-t2-max-android6.md](../../devices/wanbo-t2-max-android6.md). Em caso de divergência, prevalece a página em inglês.

# Wanbo T2 Max, versão Android 6 (MStar, `T2 M+`)

Observado em um projetor, na França, em uma única sessão. Este é um relato de aparelho, **não uma lista de debloat**:
o usuário shell não consegue desativar nada neste firmware, então nada foi desativado. Ele também registra o que o
launcher deste repositório precisou para rodar no Android 6; esse build é uma cópia local, não algo que este
repositório distribua.

O T2 Max foi vendido em duas versões. Esta nota é sobre a de **Android 6**. O T2 Max de Android 9 tem outra
placa-mãe; donos no XDA relatam que o firmware dele não grava na unidade de Android 6, e não há ROM customizada
para esta placa MStar, então não dá para subir a versão do Android.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Wanbo T2 Max; `ro.product.model` é `T2 M+` |
| Fabricante / device | `MStar Semiconductor, Inc.`, device e board `bennet`, plataforma `mainz`, `armeabi-v7a` |
| Android / SDK | `6.0` / `23` |
| Build | `aosp_bennet-userdebug 6.0 MRA58K W073_DC.1080T2.Zeasn.21041417 test-keys` |
| RAM | 862 MB (`MemTotal: 882704 kB`), cerca de 315 MB livres na tela inicial original |
| Tela | 1920x1080 a 240 dpi |
| Home original | `cn.zeasn.launcher.vstoresubclient.mstar358` ("Zeasn Launcher") |

## Conectando

Configurações → Sobre → toque sete vezes no número do build, depois Opções do desenvolvedor → **USB debugging**
(Depuração USB). O ADB de rede então responde na **5555**, com o aviso habitual "Allow USB debugging?"
(`ro.adb.secure=1`).

Depois de um reinício, a 5555 volta a recusar conexões, embora as Opções do desenvolvedor continuem ligadas:
desligue e ligue a Depuração USB para recuperá-la. Então um reinício basta para fechá-la.

## Nada pode ser desativado

```
$ pm disable-user --user 0 com.android.galaxy4
Error: java.lang.SecurityException: Permission Denial: attempt to change component state from pid=4700, uid=2000, package uid=10025
$ pm hide com.android.galaxy4
Error: java.lang.SecurityException: Neither user 2000 nor current process has android.permission.MANAGE_USERS.
```

O mesmo que no [Xiaomi Mi TV 4S](xiaomi-mitv4-ansm0.md), o outro aparelho com Android 6 daqui. O `cmd` ainda
não existe no Android 6, e `pm query-activities` é desconhecido. O build é `userdebug` com `ro.debuggable=1`,
então `adb root` provavelmente funcionaria, mas não foi tentado: há pouco a ganhar. O projetor tem 76 pacotes,
nenhum instalado pelo usuário, e os processos não de sistema mais pesados são o Google Play services (cerca de
44 MB e 21 MB PSS), o launcher da Zeasn (27 MB) e `com.zeasn.services.general` (11 MB).

Dois pacotes vêm desativados de fábrica: `com.ecloud.eairplay` e `com.google.android.youtube.tv`. Os menus de
fábrica `mstar.factorymenu.ui` e `com.toptech.factorytools` estão instalados; eles não foram abertos.

## Os apps do próprio projetor

Só a Play Store tem uma entrada leanback. Todo o resto declara uma activity `LAUNCHER` comum:

| App | Pacote |
|---|---|
| LocalMM (player de mídia USB) | `com.jrm.localmm` |
| EShareServer (espelhamento de tela) | `com.ecloud.eshare.server` |
| Mcast (receptor Miracast) | `com.toptech.mitv.wfd` |
| MTvPlayer (a entrada HDMI) | `com.mstar.tv.tvplayer.ui`, abre `.channel.SourceInfoActivity` |
| ZoomSettings (tamanho da imagem) | `com.example.zoomsettings` |
| TV magasin (loja da Zeasn) | `cn.zeasn.toptech.projector.msd358.vstoresubclient` |
| Navegador, Configurações, Downloads | `com.android.browser`, `com.android.settings`, `com.android.providers.downloads.ui` |

Os blocos da Netflix, do Prime Video e do Facebook na tela inicial original são atalhos para a loja da Zeasn, não
apps instalados.

## Rodando o launcher no Android 6

O launcher deste repositório tem `minSdk 26`, então `pm install` falha com `INSTALL_FAILED_OLDER_SDK`
([TROUBLESHOOTING](../TROUBLESHOOTING.md)). Uma cópia compilada com `minSdk 23` roda neste projetor depois
destas mudanças, todas encontradas com `lintRelease` (66 erros `NewApi`) ou no aparelho:

- `coreLibraryDesugaring` (`com.android.tools:desugar_jdk_libs`) para `java.time` e `java.util.function`.
- Chamadas da API 24 atrás de uma verificação de versão: `registerDefaultNetworkCallback` (no lugar, um
  `registerNetworkCallback` com `NET_CAPABILITY_INTERNET`), `forceHasOverlappingRendering`,
  `TvInputInfo.isHidden` e `loadCustomLabel`.
- **Travamento no primeiro `onResume`**: `getSystemService(TV_INPUT_SERVICE)` retorna um manager, mas o serviço
  dele não existe, e `getTvInputList()` lança um `NullPointerException` a partir de `ITvInputManager`. A cópia
  verifica isso uma vez e trata o aparelho como se não tivesse `TvInputManager`.
- **Só o bloco da Play Store aparecia**, já que os apps do projetor não têm entrada leanback: a cópia também
  lista os apps `LAUNCHER` como blocos, e `hidden_apps` os enxuga.
- `live_tv_package` é resolvido só por `getLeanbackLaunchIntentForPackage`; o MTvPlayer precisa de um
  fallback `getLaunchIntentForPackage` para a pílula Inputs aparecer.
- **Roboto em todo lugar**: `android:fontFamily="@font/..."` é ignorado antes do Android 8, e a fonte variável
  Outfit carregaria no peso padrão (100). A cópia traz quatro instâncias estáticas (200, 300, 400, 500, geradas
  com fontTools) e uma inflater factory que as define por meio de `ResourcesCompat.getFont` em `TextView` e
  `TextClock`.
- `wifi_status_color`: `setCompoundDrawableTintList` não alcança o ícone vetorial no Android 6; tingir o
  próprio drawable alcança.

Com essas mudanças, o seguinte funcionou a partir de teclas injetadas:
- **Home**: a tela inicial original não pode ser desativada, mas o primeiro toque em Home oferece um seletor
  ("Zeasn Launcher" ou o novo), e **Always** manteve o novo launcher depois de um reinício.
- **Blocos e pílulas**: os blocos abrem os apps e o Voltar retorna, a pílula Inputs abre o MTvPlayer, e a
  engrenagem abre as Configurações.
- **Relógio ocioso**: ele aparece sobre um papel de parede (`clock_wallpaper`).

Não testado: um controle físico, vários dias de uso, o `ClockDream` como proteção de tela do sistema e o login
na Play Store.

## Fuso horário

A unidade veio configurada em `America/Sao_Paulo` com o fuso automático ligado, então todos os relógios estavam
5 horas fora na França. Configurações → Data e hora corrige isso, e o shell também, sem root:

```
settings put global auto_time_zone 0
service call alarm 3 s16 Europe/Paris
```

A hora em si continua vindo da rede (`auto_time` continua em 1).
