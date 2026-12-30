> Tradução para o português do Brasil de [examples/xgimi-z9x-china/README.md](../../../../examples/xgimi-z9x-china/README.md). Em caso de divergência, prevalece a página em inglês.

# Projetor XGIMI Z9X (Android 12, GMUI 6, China)

Testado em um 极米 Z9X da China continental (`ro.product.model=XGIMI TV`, `ro.product.name=Product_raptor`,
`ro.product.device=snake_deep`, fábrica `G0074`) na placa HiSilicon Hi3751V660 (`huanglong`),
Android 12 / SDK 31, firmware `v6.13.113`, fingerprint
`XGIMI/Product_raptor/snake_deep:12/SP1A.210812.016/v6.13.113:user/dev-keys`, GMUI 6.0
(`persist.sys.misckey.version`). Userspace de 32 bits (`armeabi-v7a,armeabi`). Esta é a contraparte
da China continental do Elfin Flip 4K internacional.

**Quanto teste há por trás:** aplicado em 2026-11-11, com uma captura de tela depois de cada lote de debloat
e depois da troca de launcher, seguido de dois dias de uso diário (2026-11-11 a 2026-11-13)
sem problemas. O projetor foi reiniciado nesse período e o novo Início voltou por conta
própria, então o `HomeKeyService` sobrevive a uma inicialização neste firmware (ao contrário do GMUI 6 do
RS10 Ultra, que o derruba a cada inicialização). Uma fonte HDMI ao vivo foi usada e funcionou.

**Não é esta placa.** A XGIMI vende um Z9X 4K (旗舰版) com o mesmo nome comercial no Android 14, que
informa `ro.product.model=XGIMI TV DOHKO`, `ro.product.name=Product_dapeng`,
`ro.product.device=horse_popular`, build `v6.15.62`. Naquela unidade, `com.xgimi.home` é
`DIRECT_BOOT_AWARE` e é o único Início que sobe antes de a inicialização terminar, então o comando de instalação
desta página (que o desativa) deixa o projetor em `BOOTING` atrás de uma tela preta a cada inicialização
a frio, sem Wi-Fi e, portanto, sem ADB pela rede. Deixe o Início original no lugar ali. O fingerprint, o
sintoma e o caminho de volta estão em
[`docs/devices/xgimi-z9x-dohko-android14.md`](../../devices/xgimi-z9x-dohko-android14.md)
(#4478). Confira `ro.product.name` antes de aplicar qualquer coisa desta pasta.

## O que esta pasta contém

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 16 pacotes que foram desativados, agrupados e comentados; `com.xgimi.duertts`, `com.google.android.katniss` e `com.xgimi.upgrade` estão comentados para que a lista padrão mantenha a voz e as atualizações OTA |
| `config.json` | Dock (Bilibili, YouTube, a loja de apps da XGIMI, 极米投屏), 4 colunas, `stock_home_redirect`, `key_filter` true, a ação de entrada HDMI e sementes só de LAUNCHER |
| `tv.json` | Entrada no índice de TVs compatíveis |
| `README.md` | Notas sobre este firmware: ADB, o seletor de Início, Configurações, dock |

## Notas críticas sobre esta TV

1. **Sem opção de ADB nas opções do desenvolvedor.** Este build não tem uma chave para o ADB. Desligue o ADB
   pela rede de novo depois de cada sessão. A espera profunda derruba a conexão TCP depois de cerca de 70
   segundos; execute `adb connect` de novo.
2. **`set-home-activity` não basta.** Com `com.xgimi.home` ainda ativado,
   `cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity` exibe `Success`, mas
   grava uma atividade preferida com `mAlways=false`. O HOME então abre
   `com.xgimi.xgimiframeworkui/.resolver.ResolverActivity` (打开方式: 极米桌面 / 主屏幕). Escolher
   始终 nessa caixa de diálogo não fixou. A correção é o script de instalação com
   `STOCK_LAUNCHER=com.xgimi.home` (veja Launcher e Início abaixo). `com.xgimi.xrmservice` pode
   reativar o launcher (tela inicial) original nas teclas do controle; `stock_home_redirect=com.xgimi.home` com
   `HOME_KEY_SERVICE=1` e `key_filter` true envia essa tela de volta ao novo launcher.
3. **Settings é uma janela de serviço, não uma Activity.** `android.settings.SETTINGS` não resolve para
   nada. A pílula Settings do launcher precisa de uma entrada `settings_fallback_components`; essa chave existe
   apenas em `config.xml`, então o envio de um tema não consegue levá-la.
4. **HDMI:** `input_action=com.xgimi.action.hdmiPlayer` abre
   `com.xgimi.xhplayer/.InputActivity`. O `xhplayer` fica oculto da tela inicial em `config.json`, mas o
   menu Inputs (输入源) ainda o oferece.
5. **Apps só de LAUNCHER:** 极米投屏, File Manager, a loja de apps da XGIMI e Settings têm uma
   entrada LAUNCHER, mas nenhuma entrada LEANBACK; `library_apps` os semeia, ou o launcher não os lista.
6. **Voz e OTA** estão comentados na lista padrão. A unidade do autor os desativa por
   escolha (descomente para fazer igual).
7. **`cmd package compile -m speed -f com.gathin.tvhome`** falha neste firmware durante o
   `launcher/build-and-install.sh`. A instalação e a troca do Início mesmo assim têm sucesso; a falha é
   inofensiva.

## Aplicar

```sh
TV_HOST=<tv ip> tools/disable.sh examples/xgimi-z9x-china/debloat.txt
```

Windows:

```powershell
tools\disable.ps1 -TvHost <tv ip> examples\xgimi-z9x-china\debloat.txt
```

## Launcher e Início

Instale o launcher depois da lista. A tela inicial original é desativada pelo script de instalação, não pela lista.
`SKIP_BUILD=1` pode ser adicionado quando o APK já estiver compilado.

```sh
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1 STOCK_LAUNCHER=com.xgimi.home launcher/build-and-install.sh
```

Depois envie a configuração desta pasta:

```sh
TV_HOST=<tv ip> tools/theme.sh examples/xgimi-z9x-china
```

`stock_home_redirect=com.xgimi.home` em `config.json` e `HOME_KEY_SERVICE=1` seguram o Início caso o
`com.xgimi.xrmservice` traga o launcher original de volta. A tela inicial original é
`com.xgimi.home/com.xgimi.module.cellview.home.ui.HomeActivity`.

Não execute o script de instalação com `STOCK_LAUNCHER=none` esperando que a tecla HOME se fixe: esse é
o caso do seletor acima.

## ADB neste firmware

Este build não tem chave de ADB em Developer options. Desligue o ADB pela rede de novo depois de cada
sessão. A espera profunda derruba a conexão depois de cerca de 70 segundos.

## Settings é uma janela de serviço

`com.android.newsettings` não tem uma atividade `android.settings.SETTINGS`. A interface de Settings dele é uma
janela de serviço flutuante. O pacote traz, sim, uma atividade LAUNCHER,
`com.android.newsettings/com.xgimi.newsettings.mock.MockActivity`. Antes de compilar o launcher,
adicione esse componente a `settings_fallback_components` em
`launcher/app/src/main/res/values/config.xml` e uma linha `<package android:name="com.android.newsettings" />`
em `<queries>` no `launcher/app/src/main/AndroidManifest.xml`. Essas chaves não são lidas
de um tema. A biblioteca de apps ainda lista Settings quando ele está em `library_apps`.

## Entradas e a dock

- O controle 输入源 da barra superior abre o menu Inputs do launcher;
  `input_action=com.xgimi.action.hdmiPlayer`.
- `config.json` fixa Bilibili (`com.xiaodianshi.tv.yst`), YouTube, a loja de apps da XGIMI e
  极米投屏; `fill_dock=false`.
- `library_apps` semeia 极米投屏 (`com.xgimi.wirelessscreen`), File Manager
  (`com.xgimi.filemanager`), a loja de apps (`com.xgimi.newappmarket`) e Settings
  (`com.android.newsettings`). `com.xgimi.smartconnect` e
  `com.google.android.apps.mediashell` continuam ativados para a transmissão, mas não têm entrada
  LAUNCHER/LEANBACK própria.
- `com.google.android.tvrecommendations` foi deixado ativado.

## Voz e OTA

`com.xgimi.duertts`, `com.google.android.katniss` e `com.xgimi.upgrade` estão comentados em
`debloat.txt` para que a lista padrão mantenha a voz e as atualizações de firmware. A unidade do autor os
desativa por escolha; descomente as linhas e execute `tools/disable.sh` de novo para o mesmo. Nesta unidade,
desativar o `duertts` (o único serviço de acessibilidade, uid de sistema, receptor de inicialização) não quebrou
as teclas do controle, o trapézio/foco nem Settings, e a entrada HDMI continuou funcionando com uma fonte ao
vivo: `com.xgimi.xrmservice` é o tratador de teclas. O
botão de voz em si para de funcionar, que é o objetivo.

## Restaurar

```sh
TV_HOST=<tv ip> tools/restore.sh examples/xgimi-z9x-china/debloat.txt com.xgimi.home
```

Windows:

```powershell
tools\restore.ps1 -TvHost <tv ip> examples\xgimi-z9x-china\debloat.txt -Stock com.xgimi.home
```

A linha Undo em `debloat.txt` passa o mesmo `com.xgimi.home`. Depois de restaurar, `stock_home_redirect`
e `HomeKeyService` ainda podem enviar a tela inicial original de volta ao novo launcher; retire
`com.gathin.tvhome/.HomeKeyService` de `enabled_accessibility_services`, ou desinstale o
launcher, se você quiser que a tela inicial original permaneça à frente.
