> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv4-ansm0.md](../../devices/xiaomi-mitv4-ansm0.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi TV 4S 75" (L75M5-4S, MiTV4-ANSM0), Android 6.0.1

Testado em uma 小米电视4S 75寸, modelo comercial L75M5-4S, `MiTV4-ANSM0` / `xmen`, placa `gxbaby`,
Android 6.0.1 (API 23), `armeabi-v7a`, firmware `20.3.6.2057`, 1920×1080 a 320 dpi.
Build PatchWall da China. Esta placa não tem imagem oficial de Android 8, 9 ou 11.

Isto não é uma lista de desativação. `pm disable-user` e `pm hide` são recusados para o usuário shell
(`SecurityException`, `MANAGE_USERS`). Não execute `tools/disable.sh` aqui, e não execute um
`tools/restore.sh` completo. Nada nesta nota desinstala pacotes.

## Launcher

O launcher usado nesta TV é o [小米电视4S 75寸 L75M5-4S（MiTV4-ANSM0），Android 6.0.1](https://github.com/qqwersde/my-tv-signal-android6)
(`qqwersde/my-tv-signal-android6`). É o launcher deste repositório em `bc4e1094` mais um build para API 23 que
vive naquele fork. Em um clone do fork, passe `-PlauncherMinSdk=23`; o launcher deste repositório não tem essa
opção e precisa do Android 8 (API 26). Sem permissão de internet. A fonte Outfit é usada apenas a partir da
API 26; o Android 6 usa os estilos sans-serif do sistema.

```bash
cd launcher && ./gradlew assembleRelease -PlauncherMinSdk=23
adb install -r --user 0 launcher/app/build/outputs/apk/release/app-release.apk
```

A prioridade do intent filter de HOME é 999. A tela Início original é `com.mitv.tvhome`
(`.MainActivityUserMode`, prioridade 100). É um app de sistema atualizado e pode voltar no boot e tomar a
tecla Home. Deixe-o instalado; esta nota não o remove.

A activity também é um `LAUNCHER`, então a lista de apps da Xiaomi no Android 6 consegue mostrá-la.
O botão Entradas abre `com.xiaomi.mitv.tvplayer/.ExternalSourceActivity` com o extra inteiro
`input`: HDMI 1 é 23, HDMI 2 é 24, HDMI 3 é 25, AV é 2. O URI padrão de entrada de TV não tem manipulador
nesta TV.

O dock fixa 米家 (`com.xiaomi.smarthome.tv`) e 云视听小电视 (`com.xiaodianshi.tv.yst`).
Manter OK pressionado em um bloco abre um menu: 卸载 para um app baixado que não é de sistema, e 应用信息 para
todos os apps. Um OK curto continua abrindo o app. A reordenação continua no menu de toque longo do botão de
configurações. Este app de configurações não trata o intent padrão de detalhes do aplicativo, então 应用信息
pode não abrir.

## Fora da grade, ainda instalados

`com.mediatek.wwtv.tvcenter`, `com.mitv.gallery`, `com.xiaomi.mitv.appstore` (应用中心),
`com.xiaomi.mitv.tvmanager` (电视管家), `com.mitv.alarmcenter` (定时提醒),
`com.xiaomi.mitv.smartshare` (无线投屏), `com.duokan.airkan.tvbox`,
`com.mi.miplay.mitvupnpsink`, `com.xiaomi.upnp`, `com.xiaomi.miplay`.

A voz no controle, 米家, 云视听小电视, a atualização do sistema, o limpador, o reprodutor HDMI, as
configurações, o IME Sogou e a conta Xiaomi foram mantidos.

## Uma segunda TV: Mi TV 4A 50" (MiTV4-ANSM0, build 3390)

Do relato de @xialeizhou77 na #1185: uma 小米电视4A 50英寸, também `MiTV4-ANSM0` / `xmen`, Android 6.0.1
(API 23), build `3390`, PatchWall original do firmware 1.3.130. As mesmas recusas acima, portanto também não há
lista aqui.

O que o usuário shell (uid 2000, grupos `shell input log adb sdcard_rw sdcard_r net_bt_admin net_bt inet
net_bw_stats`) não pode fazer neste build:

| Comando | Resultado |
|---|---|
| `pm disable-user --user 0 <pkg>`, `pm disable`, `pm disable-until-used` | `SecurityException: Permission Denial: attempt to change component state` |
| `pm hide <pkg>` | `SecurityException: Neither user 2000 nor current process has android.permission.MANAGE_USERS.` |
| `pm trim-caches` | `SecurityException: ... has no android.permission.CLEAR_APP_CACHE.` |

Portanto, `tools/disable.sh` não pode ser executado (ele precisa de `pm disable-user`), e `tools/restore.sh`
(`pm enable`) também não. O Android 6 também não tem o binário `cmd`, então `cmd package set-home-activity` e
`cmd notification allow_listener` não existem. Este repositório continua só desativando, portanto não há uma
rota de debloat suportada nesta geração.

**Mantenha estes, não importa o que mais você tente neste firmware:**

- `com.sohu.inputmethod.sogou.tv`: o único teclado; sem ele não é possível digitar em nenhum campo de busca.
- `com.xiaomi.mitv.tvpush.tvpushservice`: fornece `GetInstallerWhiteList`, e o firmware tem uma lista de
  bloqueio de instalação (`pi_config`), então sem ele APKs podem deixar de instalar.
- `com.xiaomi.mitv.settings`, `com.xiaomi.mitv.systemui`, `com.xiaomi.mitv.providers.settings`: o firmware não
  registra nenhuma das ações padrão `android.settings.*`, então eles carregam toda a interface de
  configurações.
- `mitv.service`, `com.mi.miplay.mitvupnpsink`, `com.xiaomi.miplay`, `com.duokan.airkan.tvbox`: controle
  remoto e transmissão.
- `com.xiaomi.mitv.tvplayer`, `com.mitv.mivideoplayer`, `com.mitv.videoplayer`, `com.mitv.codec.update`:
  reprodução.

**O anúncio no boot.** `boot_ad_switch` não estava definido (`boot_ad=0`, `boot_ad_switch_show=0`). Depois de
`settings put system boot_ad_switch 0` e de desligar e ligar completamente, o vídeo de boot patrocinado de
15 segundos sumiu e o logotipo da Xiaomi (cerca de 10 s) permaneceu; o valor sobreviveu a um reinício. A mesma
chave funciona em outros builds Xiaomi da China
([`xiaomi-l43m7-ea-antl0.md`](xiaomi-l43m7-ea-antl0.md)). Para desfazer:
`settings delete system boot_ad_switch`.

**O SDK de anúncios.** `com.miui.systemAdSolution`, o SDK de anúncios de sistema desta geração, fica em
`/data/app` neste build; nenhuma das listas Xiaomi em `examples/` o cita. No Android 4.4, `pm block` o
alcança ([`xiaomi-mitv3s-48-hancock-follow-up.md`](xiaomi-mitv3s-48-hancock-follow-up.md)); neste build com
Android 6, o shell não consegue desativá-lo, ocultá-lo nem bloqueá-lo.

**HOME sem a lista de permissões.** Com a tela Início original removida para o usuário 0 (uma rota que este
repositório não usa, por isso não é descrita aqui), HOME foi resolvida sozinha para um launcher de terceiros
instalado por sideload, e a tecla Início chegou a ele 3 vezes em 3 sem nenhum assistente de acessibilidade. A
lista de permissões de HOME por nome de pacote que o firmware chinês posterior aplica
([`docs/TROUBLESHOOTING.md`](../TROUBLESHOOTING.md)) não apareceu neste build com Android 6. O launcher deste
repositório ainda precisa do Android 8, então isto só importa para o fork acima.

### Contraprova: Mi TV 4A (MiTV4A, matrix)

Do comentário de @QiKe-007 na #1185: `ro.product.model=MiTV4A`, `ro.product.device=matrix`, MIUI TV
`8.8.20.1275`, Android 6.0.1, zh-CN, PatchWall como única HOME. As recusas são exatamente as mesmas, tanto
para pacotes com uid de sistema quanto com uid de app; `pm suspend` e `pm block` não existem, e `adb root`
responde `adbd cannot run as root in production builds`. Portanto, a recusa pertence à geração, não a um único
build.

- `com.miui.systemAdSolution` também está em `/data/app` aqui.
- `com.mitv.screensaver` (`/system/priv-app/TVSmartScreenSaver/`), `com.xiaomi.statistic`
  (`/system/vendor/app/MiTVStat/`) e `com.xiaomi.devicereport` (`/system/vendor/app/DeviceReport/`) estão em
  partições somente leitura. O dream do AOSP já está desligado (`screensaver_enabled=0`); a proteção de tela
  da Mi roda por conta própria.
- **O `appops` funciona pelo shell e persiste.** As notificações push de marketing silenciam enquanto o
  serviço de push (e sua lista de permissões de instaladores) continua ativado:

  ```bash
  tools/venv/bin/python -I tools/tv.py 'appops set com.xiaomi.mitv.tvpush.tvpushservice POST_NOTIFICATION deny'
  # check: appops get com.xiaomi.mitv.tvpush.tvpushservice    undo: ... POST_NOTIFICATION allow
  ```

- **O adbd aceita um cliente por vez.** `tools/tv.py` estourou o tempo limite (`TcpTimeoutException: Reading
  from <tv ip>:5555 timed out`) enquanto o servidor `adb` da plataforma mantinha uma conexão na mesma porta.
  Rode `adb kill-server` primeiro.

## Uma terceira TV: Mi TV 4S 32" (MiTV4S, build 757)

Do relato de @Cerega23rus na #2562: uma Xiaomi Mi TV 4S 32", `MiTV4S` / `vforvendetta`, placa `mainz` (MStar),
Android 6.0 (API 23), build `9.1.23.757`, `persist.sys.locale=en-US`. Uma quarta identidade para as recusas
de toda a geração acima: `pm disable-user --user 0 com.xiaomi.devicereport` responde
`SecurityException: Permission Denial: attempt to change component state` para o usuário shell,
`pm list packages -d` continua vazio, `pm hide` não foi tentado nesta TV, e `adb root` responde
"adbd cannot run as root". Portanto, também não há rota de debloat nesta TV. O ADB de rede fecha a cada
reinício; reative em Settings -> Account & security -> ADB debugging (设置 -> 账号与安全 -> ADB调试).

O que persiste neste build:

- **O anúncio no boot.** O proprietário já tinha desativado o vídeo de boot patrocinado antes deste relato,
  então a TV não isola a chave. `boot_ad_switch` e `boot_ad_switch_show` não estavam definidos antes da
  mudança; `settings put system boot_ad_switch 0` foi aplicado e nenhum vídeo de boot patrocinado aparece
  nesta TV. A mesma chave da nota da de 75" acima.
- **Notificações push de marketing.** `appops set com.xiaomi.mitv.tvpush.tvpushservice POST_NOTIFICATION deny`
  persiste (`appops get com.xiaomi.mitv.tvpush.tvpushservice` -> `POST_NOTIFICATION: deny`) enquanto o serviço
  de push e sua lista de permissões de instaladores continuam ativados.
- Os apps da própria Xiaomi mostram uma interface misturada em chinês e inglês: os apps da China vêm apenas em
  chinês e inglês parcial, e as strings sem tradução caem para o chinês independentemente de
  `persist.sys.locale`.


## MiTV4 / pulpfiction (Android 6.0.1, build 9.1.8.2318)

Do [relato de @hankzty na #2646](https://github.com/Gathin23/cleanyourtv/issues/2646):
Xiaomi MiTV4 do mercado chinês, device e board `pulpfiction`, Amlogic, Android 6.0.1
(API 23), firmware `9.1.8.2318`. É uma plataforma diferente da `xmen` acima.
O launcher do CleanYourTV não foi testado; o launcher deste repositório exige API 26.

### Recusa e escopo

`adb shell pm disable-user --user 0 com.miui.systemAdSolution` retornou:

```text
java.lang.SecurityException:
Permission Denial: attempt to change component state
from uid=2000
```

Em vez disso, o proprietário fez backup de cada APK no computador e usou `pm uninstall --user 0`.
**Este é um contorno relatado neste firmware Xiaomi com Android 6, fora do fluxo normal do projeto, que só
desativa.** Não é uma lista de debloat suportada nem uma mudança nas ferramentas. Interrompa o fluxo normal
quando a desativação for recusada; não coloque esses comandos em `tools/disable.sh` nem espere que
`tools/restore.sh` os desfaça. O mantenedor pediu este procedimento histórico e a nota de recuperação na
#2646.

### Backup antes da remoção (procedimento relatado)

Trabalhe em um pacote explicitamente identificado por vez. Mantenha o teclado, as configurações, a SystemUI,
o instalador de pacotes, os serviços de TV/entrada e de reprodução, o controle/Bluetooth, a transmissão, a
Home original e o atualizador de firmware. Neste relato, a tela Início original
(`com.mitv.tvhome`), o Mi Home (`com.xiaomi.smarthome.tv`), o serviço do controle
(`com.xiaomi.mitv.remotecontroller.service`) e o serviço de push/lista de permissões de instaladores
(`com.xiaomi.mitv.tvpush.tvpushservice`) foram deliberadamente mantidos.

O exemplo abaixo usa o SDK de anúncios efetivamente relatado na #2646. Execute cada comando separadamente a
partir do computador; substitua o caminho do APK pelo caminho exato retornado por `pm path` (omita o prefixo
`package:`). O espaço reservado do caminho não é um caminho literal.

```sh
adb shell pm path com.miui.systemAdSolution
adb shell cp "<apk-path-from-pm-path>" /sdcard/Download/com.miui.systemAdSolution.apk
adb pull /sdcard/Download/com.miui.systemAdSolution.apk ./com.miui.systemAdSolution.apk
```

Antes de qualquer remoção, confirme que a cópia e o pull deram certo e que o APK local não está vazio e é
legível; guarde o nome do pacote, o caminho original e a versão em particular. Se `pm path` retornar vários
APKs, guarde todos; este exemplo de APK único não basta. Não prossiga com backups ausentes ou ilegíveis, nem
sem uma rota de recuperação compreendida. Um backup de APK contém o código, **não os dados do app, contas ou
configurações**. A remoção pode fazer você perdê-los mesmo quando a reinstalação dá certo.

Somente depois do backup, o proprietário executou:

```sh
adb shell pm uninstall --user 0 com.miui.systemAdSolution
```

Alguns pacotes relatados estavam em `/data/app`, outros em `/system/vendor/app`. Não presuma que a remoção
deixa para trás uma cópia reinstalável de todo pacote. As remoções bem-sucedidas da #2646 são observações em
uma única TV, não uma lista geral de itens seguros para remover.

### Recolocando um pacote

**A recuperação não foi demonstrada na #2646.** Não leia estas opções de recuperação como uma verificação no
aparelho nem como garantia de reversibilidade. Reinstalar o código não restaura dados de usuário apagados.

Para um único APK com backup feito nesta mesma TV, o comando de recuperação a tentar é:

```sh
adb install -r --user 0 ./com.miui.systemAdSolution.apk
adb shell pm list packages --user 0 com.miui.systemAdSolution
adb shell pm path com.miui.systemAdSolution
```

Use o backup local correspondente ao pacote que está sendo restaurado. Para split APKs, é preciso um conjunto
completo correspondente e `adb install-multiple -r --user 0`.
Exija um `Success` na instalação, confirme que o pacote exato está presente para o usuário 0, depois teste a
função afetada e confira de novo após o reinício.

Não conte com instruções modernas de `cmd package install-existing`: esta geração com Android 6 não tem o
binário `cmd`, e não se deve presumir que `pm install-existing` esteja disponível. `pm enable` sozinho não
reinstala um pacote removido.
Se a instalação falhar (conflito de assinatura/versão, verificação do firmware ou backup ausente), pare e
preserve o erro; não desinstale mais pacotes, não apague arquivos de sistema, não use root, não faça downgrade
às cegas nem contorne a proteção do instalador.
Uma restauração de fábrica pode apagar dados do usuário e não se pode contar com ela para recuperar apps que
existiam apenas em `/data/app`.

Mantenha APKs, logs de backup e identificadores do aparelho em particular; não os anexe a um PR.
Depois das verificações, desligue a depuração e confirme que o ADB de rede está fechado, como descrito no
procedimento normal de segurança do projeto.
