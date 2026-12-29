> Tradução para o português do Brasil de [docs/devices/tcl-tc8000-ay30a2.md](../../devices/tcl-tc8000-ay30a2.md). Em caso de divergência, prevalece a página em inglês.

# TCL tc8000_ay30a2 (China, Android 11): debloat e depois devolva a Home

Verificado em um aparelho real em 2026-10-24. A lista de debloat e a configuração de Inputs ficam em
[`examples/tcl-tc8000-ay30a2/`](../../../examples/tcl-tc8000-ay30a2/debloat.txt).

Verificado de novo em 2026-10-31 no build `RQ3A.210705.001.2026042801`: a metade do debloat ainda funciona,
mas a metade do launcher não — o verificador mais novo recusa todo pacote HOME
([O firmware mais novo bloqueia o launcher](#o-firmware-mais-novo-2026042801-bloqueia-o-launcher)).

## Identifique o firmware

| Campo | Valor observado |
|---|---|
| `ro.product.model` / `name` / `device` | `tc8000_ay30a2` |
| `ro.product.board` / `ro.board.platform` | `ohm` / `TC8000` |
| `ro.hardware` | `amlogic` |
| Android / SDK | `11` / `30` |
| `ro.build.display.id` | `RQ3A.210705.001.2024101221 release-keys` (2026-10-24); `RQ3A.210705.001.2026042801 release-keys` (2026-10-31) |
| Patch de segurança | `2022-09-05` |
| ABI | `armeabi-v7a`, `armeabi` (sem arm64) |
| RAM | 3,8 GB (3.933.552 K) |
| Home original | `com.tcl.cyberui` 7.6.08 (灵控桌面), a única activity HOME até outra ser instalada |

Esta é uma imagem da China mais antiga que [`tcl-mt9655-cn-android14`](tcl-mt9655-cn-android14.md).
No build `2024101221`, o `adb install` de um APK que declara HOME deu certo: a mesma linha
`InstallConfig` estava presente (`launcherStrategy` ativada, packages vazio), mas o verificador
daquele build não a aplicava. O build `2026042801` aplica — veja abaixo. O ADB de rede na porta 5555
sobreviveu a um reinício nos dois builds enquanto a chave de ADB do aparelho ficou ligada.

## O firmware mais novo (2026042801) bloqueia o launcher

No aparelho de 2026-10-31, `pm install -r` do launcher compilado do código-fonte (SDK 30 ≥ `minSdk` 26,
APK de 585.805 bytes) falhou antes de qualquer mudança na TV:

```
Failure [INSTALL_FAILED_VERIFICATION_FAILURE]
```

O log do sistema dá o nome do bloqueio — é a assinatura do launcher original, não um erro de leitura do APK:

```
D OverseasAppConfig: pkgName = com.gathin.tvhome
I ActivityManager: Start proc ... com.android.packageinstaller/.verifier.VerifierReciver
W verifier: fetch signature info from: com.tcl.cyberui
W verifier: signature does not match for tcl com.gathin.tvhome, will not be installed!
```

`content query --uri content://com.tcl.providers.config/all` mostra a mesma linha do build mais antigo
(`launcherStrategy` ativada, `packages` vazio), então neste build um pacote HOME só é aceito se
for assinado com a chave do `com.tcl.cyberui`. A loja de apps da TCL (e o instalador USB do 电视卫士, se
ficar ativado) talvez ainda instalem apps comuns; nenhum dos dois foi testado com um pacote HOME aqui, e as
notas do MT9655 mostram o instalador USB terminando na mesma recusa de assinatura lá
([`tcl-mt9655-cn-android14`](tcl-mt9655-cn-android14.md#o-launcher-não-pode-ser-substituído)).

Uma restauração de fábrica no mesmo aparelho (2026-10-31) deixou a linha `InstallConfig` e a recusa exatamente
como estavam, então resetar a TV também não desbloqueia o launcher; a linha fica na partição do
sistema. Depois do reset, as pré-cargas mudaram um pouco (`com.quark.yun.tv`, `com.tcl.qiyiguo`,
`com.newtv.cboxtv` e `com.gitv.dvb.live` sumiram; `com.tcl.ffeducation`, `com.tcl.gamecenter`
e `com.tcl.tshop` apareceram), e a lista continuou se aplicando sem problemas.

Então, no `2026042801`, o resumo honesto é **só debloat**: não gaste a sessão repetindo
`adb install`, e não desative o `com.tcl.cyberui`. Só um build assinado pela TCL poderia substituir a tela Início
aqui, então o CleanYourTV não consegue neste build.

O que foi verificado depois do debloat nesse build: 26 pacotes desativados com `pm disable-user`
(27 depois da restauração de fábrica, com as três pré-cargas acima), a mesma lista continuava desativada depois
de um reinício completo (`pm list packages -d`), nenhuma entrada no buffer de crash,
Wi-Fi e DNS funcionando, e `com.tcl.tv`, `com.tcl.settings`, `com.tcl.systemserver`,
`com.sohu.inputmethod.sogou.tv`, `com.tcl.autopair`, `com.droidlogic.tvinput` (12 serviços de
entrada de TV vinculados) e `com.tcl.cyberui` todos mantidos ativados.

## Não desative o launcher original

`pm disable-user com.tcl.cyberui` deixa o boot sem nenhuma activity que possa ser HOME. O
`systemReady` inicia especificamente o cyberui, e sem ele a animação de boot não termina
e a tecla Início não faz nada. Reative o pacote por adb; não é preciso um segundo reinício
para ele voltar. Deixe-o instalado e deixe que os passos abaixo tirem a tela dele.

## O boot a frio ainda abre o cyberui primeiro

O `TclBootAppManager` registra `start home ... reason is systemReady` com `com.tcl.cyberui` mesmo
depois que `cmd package set-home-activity` aponta para este launcher. O `HomeKeyService` com
`stock_home_redirect` então abre este launcher. No aparelho verificado aqui, essa passagem levou cerca de
9 segundos depois do `systemReady`, e a janela em foco era a `MainActivity` deste launcher.

Duas app ops da TCL precisam permitir que o processo inicie. Sem elas o `TclAppBootManagerImpl` registra
`forbid bind service` / pula o `BOOT_COMPLETED` com `callee_does't_have_OP_AUTO_START_permission`,
e o aparelho fica no cyberui:

```
adb shell appops set com.gathin.tvhome APP_AUTO_START allow
adb shell appops set com.gathin.tvhome APP_ASSOC_START allow
```

O `config.json` define `stock_home_redirect` como `com.tcl.cyberui`. Ative o `HomeKeyService`
(`HOME_KEY_SERVICE=1` em `launcher/build-and-install.sh`, ou as linhas `settings` abaixo) e mantenha
o que mais já estiver na lista (小T, `com.tcl.walleve`, se você não o desativou):

```
adb shell settings put secure enabled_accessibility_services \
  '<existing>:com.gathin.tvhome/com.gathin.tvhome.HomeKeyService'
adb shell settings put secure accessibility_enabled 1
```

## O controle pode não acordar o aparelho enquanto o assistente continuar vinculado

Nesta placa, há relatos de que um serviço de acessibilidade que filtra teclas e continua vinculado com a tela
desligada engole a tecla de energia, de modo que o aparelho só volta depois de tirar o cabo de
energia. O `HomeKeyService` filtra teclas. Esta sessão verificou só um boot a frio, não um despertar da espera.

## Entradas

O `com.droidlogic.tvinput` registra HDMI, AV e um sintonizador, mas o seletor útil é o painel de
fontes da própria TCL. O `config.json` aponta a pílula Inputs para ele. Verificado: a pílula abre o painel
信号源 (HDMI com estado de conexão, TV, AV, transmissão). Mantenha o `com.tcl.settings`. A tecla de fonte do
controle continua sendo tratada pelo firmware e não precisa da pílula.

## O que o debloat não remove

O anúncio de boot é um arquivo que o firmware reproduz de `/data/system/ad/bootvideo/` antes
de qualquer app rodar. Desativar `com.tcl.bootadservice` para esse serviço; o shell não consegue apagar o
arquivo. A proteção de tela artística (`com.tcl.appreciate.art`) é o dream original e traz uma oferta de
assinatura. Aponte `screensaver_components` para `com.android.dreams.basic/.Colors`, ou para o
dream de relógio deste launcher, depois que o pacote de arte for desativado.
