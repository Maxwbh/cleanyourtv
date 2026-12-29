> Tradução para o português do Brasil de [docs/devices/tcl-mt9655-cn-android14.md](../../devices/tcl-mt9655-cn-android14.md). Em caso de divergência, prevalece a página em inglês.

# TCL / FFalcon MT9655 China (Android 14): o debloat funciona; o launcher e o sideload não

Verificado em uma TV real em uma sessão em 2026-10-21, usando o upstream
`Gathin23/cleanyourtv` no commit clonado naquele dia (launcher (tela inicial) 2.4 compilado do código-fonte).
A lista de debloat está em [`examples/tcl-mt9655-cn-android14/`](../../../examples/tcl-mt9655-cn-android14/debloat.txt).

## Identifique o firmware, não a marca

| Campo | Valor observado |
|---|---|
| Marca comercial | IFFALCON (雷鸟) / TCL, informada nas Configurações como `TCL Smart TV Pro` |
| `ro.product.manufacturer` | `TCL` |
| `ro.product.model` | `Smart TV Pro` (genérico, compartilhado com outros aparelhos TCL) |
| `ro.product.name` | `MT9655_4K_CN` |
| `ro.product.device` | `MT9655` |
| `ro.board.platform` / `ro.hardware` | `merak` / `mtktv` |
| Android / SDK | `14` / `34` |
| `ro.build.display.id` | `tcl9655_cn_an64-user 14 UTT2.250416.001 AU01 release-keys` |
| `ro.build.version.incremental` | `AU01` |
| Patch de segurança | `2025-09-05` |
| `ro.product.cpu.abilist` | `arm64-v8a,armeabi-v7a,armeabi` |
| RAM | 3.7 GB (3,704,512 K) |
| `ro.adb.secure` | `1` |

Esta é a geração seguinte aos aparelhos MT9653 já cobertos por
[`ffalcon-65s585c-pro`](../../../examples/ffalcon-65s585c-pro/debloat.txt) e
[`tcl-q10g-pro`](../../../examples/tcl-q10g-pro/debloat.txt). A lista de pacotes é próxima dessas, mas
**o método de acesso ao ADB é completamente diferente**, então o procedimento "Device info + CIMA/BAIXO/ESQUERDA/DIREITA"
daquelas notas não se aplica.

## ADB: TLS em porta aleatória, sem interface de pareamento, o USB é a única entrada

A única chave é `通用设置 → 更多 → ADB`. Não há tela de Developer options (Opções do desenvolvedor) nenhuma: o pacote
de configurações do AOSP não está instalado (`com.android.settings` está ausente, o app de configurações original é o
`com.tcl.setting` e declara apenas `MainActivity`, `SceneActivity`, `StartOtherAppActivity` e
`SlicePermissionActivity`), e `android.settings.APPLICATION_DEVELOPMENT_SETTINGS` não tem manipulador.

Com a chave ligada:

- o adbd escuta em uma **porta alta aleatória que muda a cada ativação** (40769, 35879, 41629 e
  46493 foram vistas na mesma unidade em uma sessão);
- a porta responde a um `CNXN` do ADB com `STLS` e nunca fala em texto puro, então o upgrade para
  ADB sobre TLS é obrigatório;
- `adb connect <ip>:<port>` falha e o trace do daemon mostra
  `Post-handshake SSL_peek failed [SSLV3_ALERT_CERTIFICATE_UNKNOWN]`, ou seja, a TV não conhece a
  chave do host;
- o mDNS anuncia `_adb-tls-connect._tcp` (`adb-<serial>-xxxx`), mas **nunca**
  `_adb-tls-pairing._tcp`, então o `adb pair` não tem serviço de pareamento com o qual falar;
- a 5555 está fechada, e uma varredura completa de 1–65535 não encontra um segundo listener do ADB.

Ligar o Wi-Fi faz aparecer o diálogo padrão do Android `要允许通过此网络进行无线调试吗`, com o SSID e o
BSSID e uma caixa de seleção "sempre permitir nesta rede". Permitir não muda o comportamento do
TLS, mas mostra que a estrutura de depuração sem fio está presente, com a interface de pareamento removida.

**O caminho que funciona é o USB**, e a escolha da porta importa:

1. cabo USB-A macho-macho, no lado do PC em uma porta **USB 3.0**, no lado da TV em uma porta **USB 2.0**;
2. ligue a chave do ADB e depois `adb devices`: o Windows enumera `USB\VID_18D1&PID_4EE7` vinculado ao WinUSB
   (`Class_FF / SubClass_42 / Prot_01`, a interface ADB) com um número de série igual à instância mDNS;
3. a TV mostra o aviso padrão "Allow USB debugging" (Permitir depuração USB); aceite (marque "always allow");
4. `adb tcpip 5555` e depois `adb connect <ip>:5555` para trabalhar sem fio.

Ressalvas: o caminho USB só existe enquanto a chave do ADB estiver ligada, e o `adb tcpip 5555` não
sobrevive a uma reinicialização — conecte o cabo e execute de novo. Um cabo só de carga, ou uma porta do lado da TV
que não seja a USB 2.0, faz a TV não enumerar absolutamente nada, o que é fácil de confundir
com "este firmware não tem ADB por USB".

## O sideload está fechado, e a verificação está no gerenciador de pacotes

Todo APK é recusado via adb, inclusive apps que não declaram HOME:

```
adb install / pm install / cmd package install
  -> INSTALL_FAILED_VERIFICATION_FAILURE: Install not allowed for file:///data/app/vmdl*.tmp
```

Falsificar o pacote instalador (`-i com.tcl.guard`, `com.tcl.appmarket2`,
`com.android.packageinstaller`) não faz diferença. A linha `PackageManager: Install not allowed`
é registrada pelo `system_server`, então isto não é apenas o verificador do `com.android.packageinstaller`
(`verifier: signature not match ...`), que pode ser contornado controlando a interface do instalador.

O único canal que instala APKs comuns é um pendrive pelo 电视卫士 (`com.tcl.guard`).
Um activity launcher instalado assim (`de.szalkowski.activitylauncher`, instalado por sideload via USB)
foi usado para confirmar que não há tela de desenvolvimento escondida.

## O launcher não pode ser substituído

Compilar o `launcher/` a partir do código-fonte funciona (`./gradlew assembleRelease` com JDK 17 e SDK 34,
APK de 394 KB), mas a instalação falha no verificador:

```
verifier: signature not match for tcl com.gathin.tvhome, will not be installed !
```

Controlar a interface do instalador via adb vai mais longe que o `adb install` — URIs `file://` são recusadas no
Android 14, mas uma URI de conteúdo do MediaStore abre o diálogo "应用未被认证，是否继续安装":

```
am start -a android.intent.action.VIEW -t application/vnd.android.package-archive \
  -d content://media/external/file/<id> --grant-read-uri-permission \
  -n com.android.packageinstaller/.InstallStart
```

Pressionar 继续 então falha com o mesmo erro de assinatura. A regra é legível:

```
content query --uri content://com.tcl.providers.config/all | grep InstallConfig
{"enable":"true","strategies":[
  {"name":"safeStrategy","enable":"true","priority":"0"},
  {"name":"blackListStrategy","enable":"true","packages":[],"priority":"1"},
  {"name":"thridStrategy","enable":"false","packages":["com.dangbeimarket","com.shafa.market","com.ant.store.appstore"],"priority":"2"},
  {"name":"launcherStrategy","enable":"true","packages":[],"priority":"3"},
  {"name":"overDueStrategy","enable":"true","packages":[],"priority":"4"},
  {"name":"pmStrategy","enable":"true","priority":"5"}]}
```

`launcherStrategy` está ativada com uma **lista de permissões vazia**, então um pacote HOME só é aceito se
estiver assinado com a chave do `com.tcl.cyberui`. A linha é somente leitura pelo shell:

- `content update` nela retorna 0 e ignora a escrita silenciosamente (verificado reescrevendo a linha
  `Version` e lendo o valor antigo de volta);
- a CLI `content` divide o `--bind` em cada `:`, então não dá para passar um valor JSON de jeito nenhum;
- `/data/user_de/0/com.tcl.providers.config/databases/` não é legível como `shell`.

Portanto, nesta geração o resumo honesto é: **só debloat**. Substituir a tela inicial exige um build assinado pela TCL,
root ou um downgrade de firmware.

O launcher original (`com.tcl.cyberui`) também renderiza os próprios cartões da tela inicial e o banner promocional de
dentro do app, então eles também não podem ser removidos desativando pacotes — o fato de o `com.tcl.atomic.servicecenter`
estar desativado não interrompe o feed do próprio launcher.

## O que o debloat de fato muda

27 pacotes desativados com `pm disable-user` — o aparelho testado também tinha o `com.tcl.t_solo` desligado, 28 ao
todo, e aqui ele é opcional porque é o app de música por Bluetooth —, com uma reinicialização completa depois: a tela inicial,
o painel de fontes, as Configurações, a loja de apps, o 电视卫士, o Media Center e o Multi-screen continuavam funcionando, o
buffer de travamentos estava vazio e a RAM livre passou de 1,97 GB para 1,15 GB de 3,7 GB. O anúncio de boot, o envio
de telemetria, a conexão de push, o serviço de recomendações da tela inicial, a loja, o OTA e as entradas de conteúdo incluídas continuam
desligados após a reinicialização.
