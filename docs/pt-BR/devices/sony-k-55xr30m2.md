> Tradução para o português do Brasil de [docs/devices/sony-k-55xr30m2.md](../../devices/sony-k-55xr30m2.md). Em caso de divergência, prevalece a página em inglês.

# Sony K-55XR30M2 (`BRAVIA CT1`): um aparelho só com HDMI, uma sessão

Uma sessão em 2026-12-17. Isto não é uma entrada de `examples/` nem uma lista para aplicar: os pacotes abaixo
foram desativados no mesmo dia e não foram usados por vários dias. O aparelho usa a mesma placa do
[K-55XR35M2](sony-k-55xr35m2.md) e começou na mesma build, então leia aquela nota também.

O dono usa a TV como tela para uma box de streaming, com uma soundbar no eARC: sem conta do Google e sem
apps de streaming. Vários pacotes abaixo estão desligados por esse motivo, não porque a placa exija.

## Firmware

| Campo | Valor observado |
|---|---|
| Modelo no anúncio AirPlay | K-55XR30M2 |
| Modelo / dispositivo / produto Android | `BRAVIA CT1` / `BRAVIA_CT1` / `BRAVIA_CT1_BR23_M_A` |
| SoC | MediaTek MT9690, `armeabi-v7a` |
| Android / API | 14 / 34 |
| Build no início | `UKN5.250921.001`, incremental `614020073`, patch de segurança 2026-04-05 |
| Build depois do primeiro reinício | `UKN5.250921.001`, incremental `614040041`, patch de segurança 2026-10-05 |

## O primeiro reinício instalou uma atualização de firmware

A atualização já estava preparada. Desativar `com.mediatek.tv.systemupdater` logo antes do reinício não a
impediu, e `sys.boot.reason` passou a ler `reboot,ota` depois. Todos os pacotes desativados antes dele
continuavam desativados, o novo launcher continuava sendo a tela Início, e a rede Wi-Fi salva voltou.

A nova build acrescentou `com.audiocn.karaoke.global.micmanager`, `com.loostone.tuning`,
`com.netflix.partner.ncm`, `com.mediatek.tv.hbbtviappservice`, `com.cltv.mal` e `com.cltv.hybrid`. Os
dois últimos foram desativados pelo próprio firmware (`lastDisabledCaller: com.mediatek.tv.agent`) e foram
deixados assim. HDMI e eARC funcionam com eles desligados neste aparelho. `com.cltv.mal` continua na lista
de pacotes que não se deve desativar à mão.

A tela da política de privacidade da Sony (`com.mediatek.tv.oneworld.wizardkt`) abriu depois desse boot. O
assistente travou uma vez quando a tela foi fechada, e a tela inicial voltou.

## Modo TV básica

O Google TV nunca tinha sido configurado. A tela Início era o `VanillaModeHomeActivity` do `launcherx`, que mostrava
"Set up Google TV" enquanto a TV estava online. Netflix, YouTube, YouTube Music, Prime Video, Play Games, o
receptor Cast, `com.google.android.katniss`, `com.sony.dtv.promos`, `com.sony.dtv.sonyselect` e
`com.sonypicturescore` estavam na partição de sistema, mas não instalados para o usuário 0, então não havia
nada para desativar.

## Conexão

A Depuração USB deixou a porta 5555 fechada. A entrada Depuração sem fio não pôde ser usada enquanto a TV
estava em Ethernet e funcionou quando ela passou para o Wi-Fi. A conexão criptografada com `TV_ADB_BINARY`
([tools/native-adb.md](../tools/native-adb.md)) bastou para a sessão inteira, então a 5555 nunca foi
aberta. A Depuração sem fio estava desligada depois do reinício e pegou uma nova porta quando foi ligada de
novo.

No final, a Depuração sem fio e a Depuração USB foram desligadas. `tools/adb-closed.py` informou as duas
portas fechadas, e a 5555 continuava fechada depois de outro reinício.

## Home e entradas

`com.google.android.tungsten.setupwraith` foi desativado enquanto `launcherx` era dono da tela Início, depois
`launcher/build-and-install.sh` fez do novo launcher a tela Início e desativou o `launcherx`. Terminou na primeira
execução nessa ordem. A rede Wi-Fi salva pertencia a `android.uid.system`, então sobreviveu.

O menu de entradas listava HDMI 1 a 4, que são `HW2` a `HW5` de `com.mediatek.external/.HdmiInputService`.
Um bloco da dock pode abrir uma porta diretamente. Isto abre a HDMI 4:

```json
"launch_actions": ["com.mediatek.tv.oneworld.tvcenter=input:com.mediatek.external/.HdmiInputService/HW5"]
```

O dono apertou Home, Input, Settings e Volume no controle real e relatou que os quatro funcionam sem nenhum
assistente de teclas ativado. Os botões de apps do controle não foram testados. O som pela soundbar eARC foi
confirmado pelo dono depois que a TV foi tirada da rede.

## O que foi desativado

Trinta e seis pacotes, todos com `pm disable-user --user 0`. Um deles, `com.loostone.tuning`, foi ativado e
desativado de novo para conferir o desfazer. Já desligados no início: `com.mediatek.dtv.tvinput.isdbtuner`,
`com.mediatek.dtv.tvinput.dvbtuner`, `com.mediatek.opapp` e `com.sony.dtv.b2b.vendorprotocol`.

- **Rastreamento e anúncios:** `tv.samba.ssm`, `tv.samba.ssm.ui`, `com.sony.dtv.sambacontrol`,
  `com.google.android.feedback`, `com.android.tv.feedbackconsent`, `com.android.adservices.api`,
  `com.android.federatedcompute.services`, `com.android.ondevicepersonalization.services`,
  `com.google.android.partnersetup`
- **Coletor de logs da Sony:** `com.sony.dtv.interactivetvutil`. Ele tem serviços de log de ações, voz e
  aplicativos, e o `.logservice.upload.LogService` dele estava rodando.
- **Demonstração, promoções e ajuda:** `com.mediatek.tv.retaildemo`, `com.sony.dtv.demosupport`,
  `com.sony.dtv.demosystemsupport`, `com.sony.dtv.multiscreendemo`, `com.sony.dtv.sonytab`,
  `android.autoinstalls.config.google.gtvpai`, `com.sony.dtv.smarthelp`, `com.sony.dtv.helpguidecontents`
- **Home:** `com.google.android.tungsten.setupwraith`, `com.google.android.apps.tv.launcherx`,
  `com.mediatek.tv.launcher.partner`
- **Sem uso neste aparelho:** `com.google.android.syncadapters.calendar`, `com.android.printspooler`,
  `com.android.hotwordenrollment.okgoogle`, `com.android.hotwordenrollment.xgoogle`,
  `com.android.healthconnect.controller`, `com.android.health.connect.backuprestore`,
  `com.netflix.tokenmanager`, `com.netflix.partner.ncm`, `com.sony.dtv.voicesearch`,
  `com.mediatek.dialservice`, `com.audiocn.karaoke.global.micmanager`, `com.loostone.tuning`
- **Proteção de tela:** `com.google.android.apps.tv.dreamx`, depois que `screensaver_components` foi definido
  como `com.android.dreams.basic/.Colors`
- **Atualizações de firmware, desligadas por escolha do dono:** `com.mediatek.tv.systemupdater`,
  `com.sony.gaus.updatecenter`. Deixá-las ligadas é o melhor padrão, pois trazem correções de segurança.

Os três pacotes da nova build foram desativados depois do primeiro reinício. O aparelho foi reiniciado desde
então, mas a lista de desativados não foi lida de novo porque a depuração já estava desligada.

## Não verificado

Os botões de apps do controle, a reprodução por AirPlay, o sintonizador e o uso diário além do primeiro dia.
