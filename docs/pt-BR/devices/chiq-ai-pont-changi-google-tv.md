> Tradução para o português do Brasil de [docs/devices/chiq-ai-pont-changi-google-tv.md](../../devices/chiq-ai-pont-changi-google-tv.md). Em caso de divergência, prevalece a página em inglês.

# CHiQ AI PONT / Changhong `changi` (Google TV no Android 11): troca de launcher, botão de engrenagem e volume mantido pressionado

Esta é uma nota de observação de um proprietário, **não uma lista de debloat testada ou reutilizável**. Cada
afirmação abaixo foi observada em uma única unidade, em uma única sessão em 2026-12-21, ao longo de duas
reinicializações e uma reinicialização feita pelo proprietário; o aparelho ainda não foi usado pelos vários
dias que uma lista exige. É a versão Google TV da família AI PONT, portanto a lista do Android TV 11 em
`examples/chiq-ai-pont/debloat.txt` (launcher (tela inicial) original `com.google.android.tvlauncher`) não se
aplica como está: confira o build antes de copiar qualquer decisão sobre pacotes.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo / fabricante Android | `AI PONT` / `Changhong` |
| Marca / produto / dispositivo | `CHiQ` / `DVB99CQ` / `changi` |
| Android / API | Google TV no Android `11` / `30` |
| Placa | `m7332` |
| Build display id | `RTMA.250416.195` |
| RAM | `MemTotal: 1770564 kB` |
| Modo de exibição do Android | 1920 x 1080, 320 dpi, sem substituições |
| Rede | Wi-Fi |
| ADB pela rede | A depuração USB sozinha já abre a 5555 (`service.adb.tcp.port=5555`, `ro.adb.secure=1`); a Depuração sem fio estava desativada |
| Início original | `com.google.android.apps.tv.launcherx/.home.HomeActivity` (prioridade 2) |
| Outros que disputam HOME | `com.google.android.tungsten.setupwraith/.RecoveryActivity` (1), `com.android.tv.settings/.system.FallbackHome` (-1000) |
| TV ao vivo / entradas | `com.mediatek.wwtv.tvcenter`, `com.mediatek.tvinput` |
| Usuários | 0 (`Owner`) e 10 (`new_user`); `com.smartdevice.global.service` não instalado |

Já desativados pelo firmware antes da limpeza: `com.cltv.fast` e `com.google.android.marvin.talkback`.
Nenhum pacote Anoki ACR (`tv.anoki.acr.*`) está instalado neste build.

## Mudanças de pacotes na mesma sessão

Desativados com `tools/disable.ps1` em três lotes, com uma captura de tela depois de cada um, depois `sync`,
uma espera de 15 s e uma reinicialização. Todos continuaram desativados depois dessa reinicialização e depois
de uma segunda:

```text
com.google.android.partnersetup
android.autoinstalls.config.google.gtvpai
com.google.android.feedback
com.homwee.store
com.homwee.help
com.google.android.videos
com.google.android.youtube.tvmusic
com.google.android.play.games
miada.tv.webbrowser
com.google.android.syncadapters.calendar
com.google.android.apps.tv.dreamx
com.google.android.tungsten.setupwraith
```

O `com.google.android.apps.tv.launcherx` foi então desativado pelo `launcher/build-and-install.ps1`, depois
que o launcher de referência (3.7) passou a ser o Início. O `com.google.android.apps.mediashell` (Chromecast)
foi desativado por engano e reativado na mesma noite em Configurações > Apps > Mostrar apps do sistema
(Settings > Apps > Show system apps); a transmissão a partir de um celular funcionou depois disso. Mantidos de
propósito: `com.google.android.katniss`, `com.homwee.multiscreenshare`, `com.homwee.mmp.screenshare`,
`com.homwee.dmt.upgrade`, `com.homwee.upgrade`,
`com.mediatek.android.leanbacklauncher.partnercustomizer` e todos os pacotes `com.mediatek.*`.
O `com.homwee.store` é o receptor e serviço de demonstração de loja, não a Play Store, como na lista do
Android TV 11.

## O setupwraith é dono da rede Wi-Fi salva na primeira configuração

`dumpsys wifi | grep -o 'cname=[^ ]*'` exibia `cname=com.google.android.tungsten.setupwraith` antes da
limpeza. O proprietário esqueceu a rede e entrou nela de novo em Configurações > Rede e Internet (Settings >
Network & Internet), depois disso passou a aparecer `cname=com.android.tv.settings`, e desativar o
setupwraith deixou a TV no Wi-Fi com o mesmo endereço. Com o setupwraith desligado, a consulta de HOME listava
apenas `launcherx` e `FallbackHome`, e o `build-and-install.ps1` entregou o Início ao launcher de referência
sem nenhuma etapa adicional.

## Ligar a TV e o Início

Depois das duas reinicializações, `logcat -b events` mostrou `FallbackHome` e depois
`com.gathin.tvhome/.MainActivity`; o firmware não colocou o `com.mediatek.wwtv.tvcenter` na tela por conta
própria, então nem `power_on_home` nem `boot_to_live_tv` foram configurados. Baixo a partir da dock desceu uma
fileira na grade, Cima duas vezes alcançou a barra superior, e o menu Inputs listou HDMI 1 a 4, AV
(composto) e Live TV. Pressionados no controle remoto real pelo proprietário com o launcherx desativado: as
teclas Início, Input/Source e os botões de aplicativos com marca funcionaram.

## O botão de engrenagem e o volume mantido pressionado

O botão de engrenagem do controle remoto é o scancode `0040bf0f` no `MStar Smart TV IR Receiver`,
`KEY_HENKAN` no `getevent -lt`, que o framework entrega como `KEYCODE_SETTINGS` (176): o
`com.mediatek.tv.service` registra `HotKey_SettingsAction: delayAction: keycode 176`. Com o launcherx
desativado, o pressionamento não faz nada na tela.

Com o `HomeKeyService` ativado (`-HomeKeyService`, `key_filter` ligado, sem necessidade de entradas de
keycode), a engrenagem abriu as Configurações, e Início, Input e os botões de aplicativos continuaram
funcionando. O custo foi o mesmo do TCL G09 em
[tcl-55p71b-g09-key-repeat.md](tcl-55p71b-g09-key-repeat.md): manter Volume + pressionado passou a mover um
passo por pressionamento, onde antes subia em rampa. `consume_volume_keys` definido como true em `config.xml`
não trouxe a rampa de volta (um toque único continuou sendo um passo). O `volume_pauses_filter` não foi
testado. O proprietário preferiu a rampa: o assistente foi desligado novamente
(`enabled_accessibility_services` apagado, `accessibility_enabled 0`, os valores do backup), a rampa voltou e
o botão de engrenagem continua sem funcionar.

## Reinstalar com o assistente vinculado reiniciou o system_server

A recompilação com `consume_volume_keys` foi instalada por `build-and-install.ps1 -HomeKeyService` enquanto o
`HomeKeyService` estava vinculado. A substituição do pacote foi seguida de uma exceção fatal no
`system_server` (pid 790), e a interface reiniciou sozinha cerca de 30 s depois com um novo `system_server`:

```text
E AndroidRuntime: *** FATAL EXCEPTION IN SYSTEM PROCESS: main
E AndroidRuntime: java.util.NoSuchElementException: Death link does not exist
E AndroidRuntime:   at android.os.BinderProxy.unlinkToDeath(Native Method)
E AndroidRuntime:   at com.android.server.accessibility.AbstractAccessibilityServiceConnection.resetLocked(AbstractAccessibilityServiceConnection.java:1182)
E AndroidRuntime:   at com.android.server.accessibility.AccessibilityServiceConnection.binderDied(AccessibilityServiceConnection.java:324)
E AndroidRuntime:   at com.android.server.accessibility.AccessibilityServiceConnection.onServiceConnected(AccessibilityServiceConnection.java:164)
```

A verificação de inicialização do próprio script expirou durante a reinicialização e ele parou antes das
etapas de compilação e de permissão, que foram executadas à mão depois (`WRITE_SECURE_SETTINGS` não foi
deixado concedido). A instalação anterior com `-HomeKeyService`, feita enquanto nenhum assistente estava
vinculado, e a instalação posterior com o assistente desvinculado primeiro passaram ambas sem isso. Visto uma
vez; não foi reproduzido de propósito.

## Fechando o ADB

O proprietário revogou as autorizações de depuração USB e desligou a depuração USB; o `tools/adb-closed.py`
informou a 5555 recusada imediatamente e de novo depois que o proprietário reiniciou a TV, e
`adb mdns services` não listou nenhum `_adb-tls-connect._tcp`.

## Não verificado

Imagem HDMI ou do sintonizador com uma fonte conectada, uma busca de canais, espera e despertar, uma soundbar
ou eARC, o segundo perfil de usuário e qualquer coisa ao longo de vários dias.
