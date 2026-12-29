> Tradução para o português do Brasil de [docs/devices/xiaomi-nemo-laser-cinema2.md](../../devices/xiaomi-nemo-laser-cinema2.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Laser Cinema 2 4K (`nemo`): o launcher instala, a tela Início continua com o PatchWall

Relato para a [#2415](https://github.com/Gathin23/cleanyourtv/issues/2415), uma unidade, verificações no
mesmo dia mais uma reinicialização. Esta é uma nota de aparelho, não uma lista de debloat que alguém deva
copiar: os pacotes abaixo são escolhas de um proprietário em uma build de firmware. A metade de debloat de
uma execução funciona aqui; substituir a tela Início não funciona, e o motivo está no firmware, não no launcher
(tela inicial).

## Aparelho

| Campo | Valor observado |
|---|---|
| Modelo comercial | Xiaomi Laser Cinema 2 4K / `XMJGYY01FM` (mercado chinês, Formovie) |
| `ro.product.manufacturer` / `ro.product.device` | `Formovie` / `nemo` |
| Modelo no Mi Home | `fengmi.projector.l206j` |
| `ro.board.platform` (conforme informado) | `m7642` |
| Android / SDK | 9 / 28 |
| Firmware | `2.1.3.4134` |
| Fingerprint da build | `Formovie/nemo/nemo:9/PPR2.180905.006.A1/2.1.3.4134:user/release-keys` |
| Home original | `com.mitv.tvhome.pub/com.mitv.tvhome.MainActivityUserMode` (PatchWall) |
| Launcher testado | versionName 3.1, versionCode 10, de `095b71ad93d99ea28d94d97b06385709d354b795`, compilado localmente com `-PlauncherApplicationId=com.ts.launcher` |

## O firmware descarta candidatos a HOME que não são de sistema

O launcher instala, abre e roda. Ele declara `MAIN` / `HOME` / `DEFAULT`, o `pm list packages` o mostra
instalado e ativado, e as flags de aplicação dele leem `[ HAS_CODE ALLOW_CLEAR_USER_DATA ]`, sem o bit
`SYSTEM`. O gerenciador de pacotes então se recusa a tratá-lo como app de Home:

```text
$ adb shell cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
2 activities found:
  Activity #0:
    priority=0 preferredOrder=0 match=0x108000 specificIndex=-1 isDefault=true
    com.mitv.tvhome.pub/com.mitv.tvhome.MainActivityUserMode
  Activity #1:
    priority=-1000 preferredOrder=0 match=0x108000 specificIndex=-1 isDefault=true
    com.android.tv.settings/.system.FallbackHome

$ adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME -n com.ts.launcher/com.gathin.tvhome.MainActivity
No activity found

$ adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -n com.ts.launcher/com.gathin.tvhome.MainActivity
priority=0 preferredOrder=0 match=0x0 specificIndex=-1 isDefault=false
com.ts.launcher/com.gathin.tvhome.MainActivity

$ adb shell getprop ro.formovie.launcher_type
Patchwall
```

A leitura do `services.jar` desta TV (dexdump e JADX) encontrou o equivalente ao seguinte em
`PackageManagerService.applyPostResolutionFilter()`, com os desvios e verificações de null que não importam
aqui deixados de fora:

```text
static final boolean LAUNCHER_IS_ANDROIDTV =
    SystemProperties.get("ro.formovie.launcher_type", "AndroidTV")
        .equals("AndroidTV");

if (intent.hasCategory("android.intent.category.HOME")
        && !LAUNCHER_IS_ANDROIDTV
        && !info.activityInfo.applicationInfo.isSystemApp()) {
    resolveInfos.remove(i);
}
```

O `framework.jar` confirma que `isSystemApp()` testa `ApplicationInfo.FLAG_SYSTEM`. Este ramo específico de
HOME não consulta nem uma lista de permissão de nomes de pacote nem uma chave de Settings, e a flag é lida
uma única vez, quando a classe é carregada; nesta unidade a propriedade é `Patchwall`, e até um `setprop`
pelo shell com o mesmo valor é recusado. A resposta `cannot be home on user 0` de
`cmd package set-home-activity` vem depois, em `setHomeActivity()`, quando o componente pedido já foi
descartado dos candidatos a HOME.

SHA-256 do `services.jar`, para identificar exatamente este artefato de firmware:
`70e9cf977f2e9f7608ad0a646953ae1d13825981b9b5241a8bc1bc7db4c3d292`.

O que isso significa para uma execução nesta TV:

- Mantenha o `com.mitv.tvhome.pub` ativado. Com o PatchWall fora do conjunto de candidatos, só resta o
  `com.android.tv.settings/.system.FallbackHome`, e a proteção da tela Início em `tools/disable.sh` nomeia o dono da
  Home exatamente por esse motivo.
- Esta **não** é a lista de permissão por nome de pacote registrada para a MiTV-AETP0 em
  [`xiaomi-mitv-aetp0-dofus.md`](xiaomi-mitv-aetp0-dofus.md) e na
  [página de solução de problemas](../TROUBLESHOOTING.md#trabalhando-na-tv): um filtro sobre `FLAG_SYSTEM`
  não é um filtro sobre um nome de pacote, então o ID de aplicação alternativo usado acima
  (`com.ts.launcher`, a identidade que aquela lista aceitava) também não é candidato a HOME nesta build. A
  mesma saída sem `-c android.intent.category.HOME` é o que torna a diferença visível.
- Nada aqui é falha do launcher: o APK declara HOME e o pedido é recusado antes que a escolha chegue ao
  launcher.

## O que foi tentado localmente, e por que não é um relato de regressão

A configuração do launcher foi personalizada para esta TV, e o proprietário depois modificou o
`HomeKeyService` em uma build local do aparelho (`stockHomeStays()` permitido no Android 9, e o intent
explícito usado enquanto a HOME original continuava ativa omitia `CATEGORY_HOME`). Isso evitou a abertura de
HOME com falha, mas o redirecionamento ainda não era reativado de forma confiável quando o PatchWall voltava
para o primeiro plano, e o assistente de acessibilidade está desativado de novo.

Esses experimentos com o assistente não são uma regressão do projeto original nem uma correção para este
firmware: a constatação central acima se sustenta apenas nas consultas ao gerenciador de pacotes e no
próprio código do firmware. Nenhum root, nenhuma modificação de framework e nenhuma instalação como app de
sistema foram usados, e não há solução alternativa verificada a recomendar a partir destes testes.

## Debloat na mesma unidade

Vinte pacotes foram desativados com `pm disable-user --user 0`, nunca desinstalados, com o
`com.mitv.tvhome.pub` deixado ativado. As flags de desativação persistiram após reiniciar;

```text
com.miui.analytics
com.formovie.devicestat
com.mstar.android.media.tests
com.xm.webcontent
com.duokan.videodaily
com.xiaomi.mitv.shoppub
com.xiaomi.smarthome.tv
cn.formovie.fengos.iot
com.xiaomi.mitv.appstore.common
com.xiaomi.mitv.pay
com.xiaomi.mitv.payment
com.xiaomi.mibox.gamecenter
com.xiaomi.gamecenter.sdk.service.mibox
com.xiaomi.tv.common.gallery
cn.formovie.fengos.fdp.browser
cn.formovie.fengos.usermanual
com.formovie.userguide
com.mitv.mivideoplayer
com.android.printspooler
com.fengmi.testsuite
```

Alcance dessa lista: verificações no mesmo dia mais uma reinicialização, e o `com.formovie.devicestat` ainda
rodava como processo de sistema persistente depois. Não é uma lista validada por vários dias, e só o
proprietário da TV pode dizer quais destes ainda quer desativados depois de conviver com ela.

## Limitações dos testes

- O `main` mais recente não foi testado nesta TV; a build acima é de `095b71ad`.
- As telas de configurações, a troca de entrada/fonte e o sideload foram relatados como funcionando
  normalmente; as teclas do controle remoto físico não foram conferidas contra o launcher.
- Nenhuma OTA foi observada, então não se sabe se uma atualização muda o `ro.formovie.launcher_type` (e com
  ele o filtro de HOME).
- Os registros Formovie existentes são outros produtos em outras plataformas — `MiProjM05` (`eva`, Amlogic,
  [#928](https://github.com/Gathin23/cleanyourtv/pull/928)) e `Theater`/`hanlla` (Android TV 14,
  [#1932](https://github.com/Gathin23/cleanyourtv/pull/1932)) — e nenhum deles valida esta build
  `nemo`/PatchWall.
