> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-astr0-blueplanet.md](../../devices/xiaomi-mitv-astr0-blueplanet.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-ASTR0: anúncios na proteção de tela do HyperOS 3 e Início via trampolim da lista de permissão

Testado em uma Redmi Smart TV A Pro 55" 2025 Energy-saving Edition (MiTV-ASTR0, codinome `blueplanet`,
`ro.miot.model=xiaomi.tv.rmh1`, Amlogic `AMLT963D4`/T5M, 3 GB de RAM, somente armeabi-v7a), Android 14
(SDK 34), firmware chinês `OS3.0.106.0.USTAATV` (HyperOS TV 3), build `UD2A.240505.001.W1`, patch de
segurança 2025-06-05. Parceiro de conteúdo GITV (`ro.mitv.product.customer=gitv`). Bootloader bloqueado,
verified boot verde, SELinux em modo enforcing; tudo abaixo é só via shell, sem root.

Launcher original: `com.mitv.tvhome/.MainActivityUserMode` (PatchWall).

## O pacote de anúncios de espera/proteção de tela no HyperOS TV 3

`com.xiaomi.mitv.hyper.screensaver` — a proteção de tela do HyperOS. É uma **Activity comum**
(`.MainActivity`), não um DreamService, então `settings put secure screensaver_enabled 0` não a afeta; ela
dispara no tempo limite de inatividade `settings put system screen_saver_timeout` (480000 ms de fábrica). Ela
baixa e armazena em cache o próprio carrossel em
`/storage/emulated/0/Android/data/com.xiaomi.mitv.hyper.screensaver/cache/images/` e o reproduz com um SDK de
música ambiente — desativar as fontes de conteúdo de sempre (`com.xiaomi.tv.gallery`,
`com.xm.webcontent`, `com.duokan.videodaily`) não a para.

Técnica para obter evidência, útil em qualquer TV: enquanto o anúncio está na tela, execute
`dumpsys activity activities | grep ResumedActivity` — ele nomeia o culpado diretamente — mais
`logcat -d | grep -iE 'screensaver'` para os caminhos de cache. Depois,
`pm disable-user --user 0 com.xiaomi.mitv.hyper.screensaver`.

Os pacotes clássicos de anúncios da MiTV `com.mitv.screensaver` e `com.xiaomi.mitv.advertise` não existem
neste firmware; o anúncio de boot já está desligado aqui (`boot_ad=0`).

## Home: a lista de permissão ainda funciona nesta build do HyperOS 3

- As atividades HOME de apps comuns (não de sistema) são descartadas da resolução, como documentado para a
  MiTV-MFFU0: com o PatchWall desativado, um launcher (tela inicial) de terceiros instalado
  (`com.oversea.aslauncher`, Emotn UI) nunca é escolhido — a tela Início cai em
  `com.xiaomi.mitv.settings/.entry.FallbackHome` (preta).
- `cmd package set-home-activity --user 0 <ordinary app>` imprime `Success` e não muda nada. A própria
  gravação da tela Início preferida é recusada/sobrescrita.
- **Mas a lista de permissão por nome de pacote das descobertas da AETP0 ainda controla esta build.** Um app
  minúsculo instalado por sideload com a identidade permitida `com.ts.launcher` (uma atividade HOME cujo
  `onResume` imediatamente encaminha para o launcher que o usuário de fato quer) foi aceito: com o PatchWall
  desativado, `cmd package resolve-activity -c HOME` retorna `com.ts.launcher/.HomeActivity`, e isso sobrevive
  a reinicializações e ciclos de energia. Isso foi verificado com um trampolim que encaminha para
  `com.oversea.aslauncher`; o launcher do próprio repositório, compilado com
  `-PlauncherApplicationId=com.ts.launcher`, deve se comportar do mesmo jeito.
- Procedimento: instale primeiro a tela Início com identidade da lista de permissão, pressione a tecla Início uma vez
  para confirmar que ela responde, e só então `pm disable-user --user 0 com.mitv.tvhome`. A recuperação é
  `pm enable com.mitv.tvhome` mais uma reinicialização. Mantenha o PatchWall ativado se pular isso.
- A MiTV-MFFU0 (OS3.0.115) relatou primeiro que nenhum launcher instalado por sideload conseguia ser o dono da
  Home no HyperOS 3, mas isso foi com o nome de pacote padrão. O launcher dela compilado como
  `com.thunderstone.idun.dev`, um nome permitido lá, é a tela Início dela desde 2026-10-20, inclusive após uma
  reinicialização completa (`examples/xiaomi-mitv-mffu0/debloat.txt`), então as duas builds do HyperOS 3
  respeitam a lista de permissão. A própria lista pode diferir entre aparelhos: confira o nome de pacote no
  seu.

## Não é possível substituir a proteção de tela nesta TV (sem root)

O pipeline de dream do AOSP nunca renderiza: com `screen_off_timeout` definido em 60 s, a TV foi direto para
desligamento total do painel/suspensão no fim do tempo (adbd congelado, `mCurrentDream` null o tempo todo), o
que o usuário percebe como desligamento. `screensaver_enabled=1` mais `screensaver_components` apontando para
um DreamService limpo não teve caminho de disparo; o subsistema AOD do fabricante (`aod_id`,
`mitv.settings.db.aod.settings.state`) é privado e está desligado. Mantenha `screen_off_timeout` em
2147483647 (nunca); qualquer valor finito faz a TV "desligar" após ficar ociosa.

## Não desative estes

- `com.xiaomi.mitv.smartpanel` — o painel rápido da tecla Menu (seletor de fontes + blocos sem fio). Parece
  um componente do Mi Home, mas é o próprio menu; desativá-lo mata a tecla Menu. (Desativado por engano,
  reativado, listado aqui para que ninguém repita.)
- `com.xiaomi.mitv.tvplayer`, `com.xiaomi.mitv.settings`, `com.xiaomi.mitv.systemui`, `mitv.service`, o IME
  Sogou (`com.sohu.inputmethod.sogou.tv`, o único teclado) — o mesmo que nas outras listas da Xiaomi chinesa.
- `com.xiaomi.mitv.tvmanager` está desativado na lista de exemplo; se o comando `open <app>` do XiaoAI parar
  de responder, reative-o (veja a nota da MFFU0 sobre `com.xiaomi.aicr.action.provider`).

## Outras notas de firmware

- O ADB por TCP (`persist.adb.tcp.port=5555`) é fechado pelo firmware a cada boot: reative em Settings →
  账号与安全 (Account & Security, Conta e segurança) → ADB 调试. Qualquer suspensão real ou ciclo de energia
  também congela o adbd enquanto a TV está apagada (o ICMP responde, a porta 5555 não) — só o toque em uma
  tecla do controle o revive.
- `set-home-activity` informar `Success` sem fazer nada é algo que vale a pena saber ao ler de volta
  resultados de teste em firmware chinês: sempre verifique com `resolve-activity` e um toque real na tecla
  HOME.
- Pequenos apps auxiliares que guardam pontos de entrada com ícone para apps de sistema ocultos (loja de apps,
  gerenciador de arquivos, WPS, configurações) funcionam bem como atividades LEANBACK_LAUNCHER; no Android 14,
  um auxiliar de inicialização automática no boot não deve usar `setExactAndAllowWhileIdle` sem a concessão
  `SCHEDULE_EXACT_ALARM` (a SecurityException é fácil de engolir silenciosamente), e precisa de
  `appops set <pkg> SYSTEM_ALERT_WINDOW allow` para iniciar atividades em segundo plano. Um manifesto feito à
  mão sem `<uses-sdk>` falha ao instalar com `INSTALL_FAILED_DEPRECATED_SDK_VERSION`.

## Firmware `OS3.0.119.0.USTAATV`: o limpador periódico e os broadcasts de boot

A mesma TV, depois de uma OTA da `.106` para `OS3.0.119.0.USTAATV`. Tudo acima continua valendo. Vale a pena
documentar mais dois comportamentos.

### O `PeriodicCleaner` reativa pacotes desativados e mata apps em segundo plano

`pm disable-user --user 0` em `com.xiaomi.wakeupservice` e `com.xiaomi.voicecontrol` não sobrevive a uma
reinicialização nesta build, e os serviços em segundo plano são mortos quando a TV está ociosa. A causa é o
limpador periódico do firmware:

    adb shell cmd periodic enable false      # -> periodic cleaner enabled: false

Essa configuração sobrevive a reinicializações. Ela também reduziu o `com.xiaomi.wakeupservice` de ~50% de
CPU no `top` para ~12%; o pacote ainda inicia e não pode ser desativado sem root.

### O `BOOT_COMPLETED` de terceiros não é entregue nesta build

Um receptor registrado para `BOOT_COMPLETED` e `LOCKED_BOOT_COMPLETED` nunca é invocado, e
`adb shell am broadcast -a android.intent.action.BOOT_COMPLETED` é recusado. Como o firmware também zera o
`adb_enabled` a cada boot, o ADB não pode ser restaurado a partir de um receptor de broadcast — e é por isso
que uma abordagem que funciona em outros lugares não faz nada aqui. De todo modo, o ADB ficar desligado após
reiniciar é o que este repositório quer: ligue a depuração de rede à mão quando precisar.

### Nota sobre a lista de debloat

Deixe `com.xiaomi.mitv.shop` ativado se a loja de apps da própria TV for desejada: a lista em
`examples/xiaomi-mitv-astr0/debloat.txt` o desativa, e sem uma loja as únicas formas de instalar apps são
`adb install` e um pendrive.

## Firmware `OS4.0.1.0.USTAATV`: as teclas de volume derrubam o SystemUI, e como a proteção da tela Início sobrevive à espera

A mesma placa após uma OTA para o HyperOS 4, `UD2A.240505.001.W1.OS4.0.1.0.USTAATV`, Android 14 (SDK 34),
patch de segurança 2025-06-05. O trampolim da lista de permissão ainda funciona e a tela Início continua sendo
decisão da Xiaomi, mas dois comportamentos custaram uma longa noite e vale a pena anotá-los.

### As teclas de volume apagam a tela quando o PatchWall está desativado

Com `com.mitv.tvhome` desativado e um launcher de terceiros como Início, cada toque em uma tecla de volume no
controle físico apaga a tela por alguns segundos. Não é o painel: `logcat -b crash` mostra o próprio SystemUI
morrendo.

```
FATAL EXCEPTION: main
Process: com.android.systemui
java.lang.NullPointerException: Attempt to invoke virtual method
  'void android.widget.ImageView.setImageResource(int)' on a null object reference
  at com.xiaomi.mitv.systemui.statusbar.StatusbarManager.updateMuteState
  at com.xiaomi.mitv.systemui.volume.VolumeUIMananger.onVolumeChange
  at com.android.systemui.volume.VolumeDialogControllerImpl$$ExternalSyntheticLambda0.run
```

`com.android.systemui` aqui é o `/system_ext/priv-app/MiTvSystemUI/MiTvSystemUI.apk` da própria Xiaomi, então
os quadros `com.xiaomi.mitv.systemui.*` são código do fabricante dentro do processo do SystemUI. O ícone de
mudo dele é null enquanto o pacote do PatchWall está desativado; o OSD de volume lança a exceção, o SystemUI
morre, o Android o reinicia, o próximo toque de volume derruba também o processo reiniciado, e depois de
alguns desses
`ActivityManager: Process com.android.systemui has crashed too many times, killing!` mantém o loop. Teclas
injetadas (`input keyevent KEYCODE_VOLUME_UP`) chegam ao mesmo código, então também reproduzem o problema.

A verificação em uma linha: enquanto está quebrado, `pm enable --user 0 com.mitv.tvhome`. O próximo toque de
volume funciona no processo do SystemUI que já está rodando (`[VolumeUIMananger]---show value:` no `logcat`,
sem NPE), e desativá-lo de novo traz a falha de volta na hora. Nada mais importou: a mesma lista de pacotes
com o PatchWall desativado e ativado decidiu a questão, assim como reativar todos os outros pacotes
desativados.

**Portanto, nesta build o PatchWall precisa continuar ativado.** Nenhuma entrada de debloat remove essa
dependência.

### A proteção da Home: o PatchWall continua como Início, e o launcher é trazido para a frente

Com o PatchWall ativado, a tela Início não pode ser entregue ao launcher por nenhum dos caminhos usuais:
`cmd package set-home-activity` imprime `Success`, mas HOME é resolvida para o seletor de launcher ou de
volta para o PatchWall; `cmd package role add-role-holder android.app.role.HOME ...` é registrado e ignorado;
e um `priority="1000"` no filtro de intent HOME do launcher sobrevive no APK (`aapt2 dump xmltree` o mostra),
enquanto `cmd package query-activities` ainda informa `priority=0`, então o fabricante o limita. Fixar o
launcher com o PatchWall desativado e reativar o PatchWall depois descarta a preferência de novo.

A configuração que funciona é a proteção do próprio launcher: `stock_home_redirect = "com.mitv.tvhome"` no
`config.xml`, o `HomeKeyService` do launcher em `enabled_accessibility_services`, e
`cmd notification allow_listener com.gathin.tvhome/com.gathin.tvhome.GuardRevival`. O PatchWall mantém o
papel HOME e o OSD de volume; a proteção manda a TV de volta para o launcher sempre que a tela inicial do
PatchWall aparece, então a tecla Início, um boot a frio e um despertar da espera caem todos nele.

### Um boot a frio mostra primeiro a tela inicial original, por um ou dois segundos

A proteção só consegue corrigir depois do fato. O PatchWall é a HOME registrada, então o Android o inicia e
ele desenha sua janela antes de o serviço de acessibilidade ser vinculado; nesta TV, um boot a frio mostra o
PatchWall por cerca de 1-2 s e depois o launcher. Um despertar da espera é mais rápido, porque a proteção já
está vinculada e só precisa recolocar o serviço. `docs/devices/skyworth-9r52-g6.md` registra os mesmos 1-2 s
para a tecla Início em outra TV que usa essa proteção.

Abrir o launcher diretamente quando o serviço é vinculado pela primeira vez após o boot, em vez de esperar o
evento de janela da `ProbeActivity`, encurta esse tempo, mas não o elimina: a tela inicial original é a que o
Android inicia. Só tirar o papel HOME do PatchWall o eliminaria, e é exatamente isso que traz de volta a
falha do volume.

### A proteção morre na espera a menos que `guard_off_in_standby` esteja ligado, e o broadcast é descartado

Esta foi a parte que mais demorou. A proteção funciona, e então um ciclo de espera/despertar deixa o
PatchWall como Início de novo: `settings get secure enabled_accessibility_services` lê `null`, o `logcat`
mostra o processo do launcher reciclado (`Force removing ActivityRecord{...}: app died, no saved state`), e o
Android não recoloca sozinho um serviço de acessibilidade morto.

O caminho de reparo do launcher é `GuardKeep.ensureHomeKey`, que o `GuardRevival` chama toda vez que o
sistema o vincula de novo, e que retorna imediatamente a menos que a opção de espera esteja ativada:

```java
static void ensureHomeKey(Context context) {
    HomeKeyService.applyStandbyOptIn();
    if (!offInStandby(context)) return;   // no repair at all until this is on
```

Essa opção é um broadcast (`com.gathin.tvhome.GUARD` com o extra booleano `guard_off_in_standby`), e nesta
build o broadcast nunca chega ao receptor:

```
reason: skipped by policy at enqueue: Background execution not allowed:
  receiving Intent { act=com.gathin.tvhome.GUARD } to com.gathin.tvhome/...GuardConfig
```

Trazer o launcher para o primeiro plano e incluir `FLAG_RECEIVER_INCLUDE_BACKGROUND` faz a entrega:

```sh
am start -W -n com.gathin.tvhome/com.gathin.tvhome.MainActivity
am broadcast -a com.gathin.tvhome.GUARD -f 0x01000000 --ez guard_off_in_standby true
# Broadcast completed: result=0, data="guard_off_in_standby=true"
```

Com a opção ligada, o `HomeKeyService` sai sozinho da lista de ativados em `ACTION_SCREEN_OFF` (para que o
sistema não o marque como um serviço que falhou), e o `ensureHomeKey` o recoloca em `ACTION_SCREEN_ON`, ou
quando o `GuardRevival` é vinculado de novo depois de o processo ter sido morto. Verificado nesta TV: espera
por 12 segundos e despertar, então `enabled_accessibility_services` está de volta, a tecla Início cai no
launcher, e uma tecla de volume não gera NPE; um boot a frio se comporta do mesmo jeito.

Para recuperar uma TV em que a proteção está desligada: `pm enable --user 0 com.mitv.tvhome`,
`cmd package set-home-activity --user 0 com.mitv.tvhome/.MainActivityUserMode`, e depois os dois comandos
acima. Desativar o PatchWall de novo é o que traz de volta a tela preta, então é a correção errada para um
problema de Home neste firmware.
