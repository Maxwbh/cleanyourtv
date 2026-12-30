> Tradução para o português do Brasil de [docs/devices/hisense-55e5s-pro.md](../../devices/hisense-55e5s-pro.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 55E5S-PRO (China, VIDAA sobre Android 14): tela de boot de busca de sinal e JuUI antes da Home

Relato de proprietário para uma Hisense 55E5S-PRO do mercado chinês. **Não existe lista de debloat testada**
para esta unidade ainda: nada além de experimentos temporários de ativar/desativar foi deixado desativado. O
que há aqui é o caminho do boot a frio que mostra uma tela chinesa "信号搜索中" (procurando sinal), depois a
Home JuUI original (`com.jamdeo.tv.vod`), antes que um launcher (tela inicial) de terceiros possa assumir — e
as props e o formato de launcher que pulam as duas.

Mesma família de SoC que [`hisense-85e7q`](hisense-85e7q.md) e
[`examples/vidda-vl7r-pro/`](../../../examples/vidda-vl7r-pro/) (MT9655 / `VIDAA_TV` / Android 14). O nome
comercial e a placa são diferentes; distinga-os por `ro.build.description` / fingerprint. Diferentemente de
[`examples/vidda-vl7r-pro/`](../../../examples/vidda-vl7r-pro/), esta TV precisa manter `com.jamdeo.tv.vod`
ativado (desativá-lo deixou a tela preta quando nenhuma Home com direct boot estava disponível). A lista
conservadora [`examples/hisense-e5q-pro/`](../../../examples/hisense-e5q-pro/), no MT9653 / Android 11, também
mantém o vod e o livetv.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo comercial | Hisense 55E5S-PRO (`Product.Name` / `ro.product.hisense.model`) |
| Fabricante / marca | `Hisense` |
| `ro.product.model` / `.name` / `.device` | `VIDAA_TV` / `VIDAA_TV` / `MT9655` |
| Placa | `E5SPROSPH` / `mt5877` (MediaTek MT9655; `ro.hardware` `mt9952`) |
| Android / API | `14` / `34` |
| Build display id | `UQ1A.240105.004.A1 release-keys` |
| Fingerprint da build | `Hisense/VIDAA_TV/MT9655:14/UQ1A.240105.004.A1/07.02.70.202610280911:user/release-keys` |
| Descrição da build | `E5SPROSPH-user 14 UQ1A.240105.004.A1 07.02.70.202610280911 release-keys` |
| Patch de segurança | `2024-08-05` |
| ABI | `arm64-v8a` |
| Observações | ROM modificada nesta unidade: as Configurações não conseguem abrir Developer options (Opções do desenvolvedor) / ADB diretamente; não há interface de Device Assistant / autoinicialização; não há o pacote `com.hisense.tv.protector` |

`ro.product.model` é apenas `VIDAA_TV` nesta família; o nome comercial sobrevive em `Product.Name` /
`ro.product.hisense.model` e em `ro.build.description`.

## Acesso ADB nesta ROM modificada

As Configurações originais do Android nesta unidade são **modificadas**: não há caminho utilizável até as
Opções do desenvolvedor nem até a depuração USB / sem fio pelos menus da própria TV. Guias que funcionam em
outros aparelhos Hisense / VIDAA — inclusive abrir um menu de fábrica e alternar o **ToFac** (como em
[`examples/hisense-e5q-pro/`](../../../examples/hisense-e5q-pro/README.md)) — **não se aplicam** a este firmware:
os passos de modo de fábrica tentados aqui também não expuseram o ADB.

**Não inicie pacotes de fábrica ou de teste** (`com.cvte.tv.hkcfac`, `mediatek.factorymenu.ui` e
semelhantes) pelo shell para procurar uma chave. Em algumas placas isso ativa uma flag de modo de fábrica que
o shell não consegue desfazer ([PROMPT.md](../PROMPT.md)).

### O LM Ultimate **não** liga o ADB

Uma suposição inicial nesta unidade era que o app de terceiros **LM Ultimate** (`com.wolf.lmu`, verificado
como **v1.0.1**) abria o ADB quando o botão **Enable Stock Launcher** dele era usado. Descompilar esse APK
mostra o contrário:

- O botão inicia `AdbShell`, que é um **cliente ADB local**: ele se conecta a `127.0.0.1:5555` pelo protocolo
  ADB e abre um fluxo `shell:`.
- Enquanto conecta, ele mostra *"Please make sure USB Debugging is turned on"*. Se a conexão falha, ele
  oferece **"Open ADB Settings"** (`android.settings.APPLICATION_DEVELOPMENT_SETTINGS`) e a string
  *"Try re-enabling ADB Debugging in Settings…"*.
- As permissões do manifesto são apenas `INTERNET` e `PACKAGE_USAGE_STATS` — nada que possa gravar
  `adb_enabled` ou abrir a porta de depuração por conta própria.
- Depois de uma conexão bem-sucedida, **Enable Stock Launcher** executa comandos de shell equivalentes a
  `pm enable <pkg>` para os pacotes de HOME registrados antes, quando **Disable Stock Launcher** executou
  `pm disable-user --user 0 <pkg>` (as strings de comando estão embrulhadas em Base64 no APK). A desativação
  também concede o vínculo de appwidget a `com.wolf.firelauncher` / `com.wolf.gtvlauncher`.

Portanto, o LM Ultimate **exige que o ADB (porta 5555) já esteja escutando**; ele só usa esse shell para
ativar ou desativar os pacotes de Home originais. Isso não explica como a depuração ficou disponível pela
primeira vez nesta build modificada. Como o ADB foi aberto aqui continua desconhecido; feche-o quando o
trabalho terminar (`tools/adb-closed.py <tv ip>` depois de desativar a depuração e reiniciar).

## Não faça isto

- **Não desative `com.jamdeo.tv.vod`.** Sem um candidato a tela Início com direct boot vindo do novo launcher, um
  boot a frio não tinha nenhuma Home utilizável e ficava preto. Mantenha o 聚好看 ativado como reserva.
- **Não desative `com.jamdeo.tv.livetv` para remover o "信号搜索中".** Essa tela não é a interface de busca de
  canais da TV ao vivo. Reative o livetv se ele tiver sido desativado por esse motivo.
- **Não marque `MainActivity` com `android:directBootAware="true"`.** Nesta build,
  `attachBaseContext` → `LauncherLocale.wrap` → `Config.load` lê SharedPreferences criptografadas por
  credencial enquanto o usuário ainda está bloqueado, e a TV mostra um loop de falhas "Home keeps stopping".
  Uma entrada Home separada, com direct boot, que não toca no armazenamento é o formato seguro (veja a nota
  irmã sobre o [`hisense-85e7q`](hisense-85e7q.md), que colocou a flag na atividade principal naquela unidade
  — verifique antes de copiar isso para a `MainActivity` atual).

`pm disable-user` pelo shell em componentes individuais dentro de `com.jamdeo.tv.service` / livetv é recusado
(`SecurityException: Shell cannot change component state`). `settings put global systemstate …` também é
recusado. O `logd` costuma estar parado na build de usuário, então o diagnóstico de boot a frio é
principalmente `dumpsys` mais a cronometragem com `screencap`.

## "信号搜索中" é a animação de boot do fabricante, não um app

A imagem chinesa de "procurando sinal" em tela cheia é desenhada pela animação de boot do fabricante
`/system/bin/bootad` (serviço init `bootanim`), recurso `bootanim_assets_phy.png`, quando a fonte de boot
escolhida não é uma fonte do tipo Home. Não é o `com.jamdeo.tv.livetv`.

Props relevantes (ids de fonte no estilo TileTransition / SiloConstants nesta placa):

| `persist.sys.start_source` | Significado observado nesta unidade |
|---|---|
| `0` | Última fonte — a phy "信号搜索中" ainda aparece |
| `1` | Inválido — a tela phy ainda aparece |
| `2561` | TV ao vivo |
| `2562` | Tipo APP / Home — a tela phy sumiu, mas o boot a frio muitas vezes ficava na JuUI |
| `2304` | Tipo Home — a tela phy sumiu; com uma entrada Home de direct boot, o boot a frio chegou ao novo launcher |

```sh
tools/tv.py 'getprop persist.sys.start_source'
tools/tv.py 'setprop persist.sys.start_source 2304'
tools/tv.py 'setprop persist.vt.user_set_startsource 1'
```

Os ids de fonte são específicos da placa; confirme com um boot a frio (`dumpsys activity starter` / capturas
de tela) antes de tratar `2304` como universal. Os backups de fábrica nesta unidade tinham
`persist.sys.start_source` em `0`.

## `persist.vt.use_home_pkg` não escolhe a primeira Home no boot

```sh
tools/tv.py 'setprop persist.vt.use_home_pkg com.gathin.tvhome'
```

A Hisense respeita essa prop em `ResolveIntentHelper.chooseBestActivity` **depois** que o usuário é
desbloqueado. O caminho inicial `ActivityTaskManagerService` /
`RootWindowContainer.startHomeOnTaskDisplayArea("systemReady")` roda enquanto o usuário 0 ainda está
bloqueado, então apenas atividades HOME **com direct boot** são candidatas. A aplicação de
`com.jamdeo.tv.vod` é `directBootAware`; a `MainActivity` deste repositório não é. Definir `use_home_pkg`
como outro pacote e reiniciar ainda iniciou o vod primeiro nesta unidade.

## Caminho de boot a frio que funcionou aqui

1. `persist.sys.start_source=2304` para que o `bootad` não desenhe o recurso phy "信号搜索中".
2. Mantenha `com.jamdeo.tv.vod` e `com.jamdeo.tv.livetv` ativados.
3. Instale uma build do launcher que exponha uma atividade HOME **com direct boot**, que não leia o
   armazenamento CE e depois encaminhe para a `MainActivity` após o desbloqueio (veja a chave
   `boot_direct_home` do launcher quando ela for incorporada; até lá, o formato local é uma
   `BootHomeActivity` separada).
4. `cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity`.
5. Confirme depois de um boot a frio:

```sh
tools/tv.py 'dumpsys activity starter | grep -A2 mLastHomeActivityStartRecord'
tools/tv.py 'getprop persist.sys.start_source'
```

Nesta unidade, a animação de boot então terminou por volta dos 17–18 s no novo launcher, sem tela phy e sem
janela da JuUI por cima.

## Substituições de configuração usadas nesta TV (não são os padrões)

Dock, pacote de TV ao vivo, painel de Entradas da Hisense, `handle_view_inputs`, `stock_home_redirect` para
`com.jamdeo.tv.vod` e `power_on_home` / `power_on_home_always` foram definidos apenas para esta placa —
envie-os com um tema ou um futuro `config.json` em `examples/`, nunca alterando o `config.xml` padrão do
repositório. Fragmento de exemplo:

```xml
<string name="live_tv_package" translatable="false">com.jamdeo.tv.livetv</string>
<string name="source_panel_service" translatable="false">com.hisense.tv.inputs/com.hisense.tv.InputsUIService</string>
<string name="source_panel_action" translatable="false">com.hisense.tv.start_inputs</string>
<bool name="handle_view_inputs">true</bool>
<string name="stock_home_redirect" translatable="false">com.jamdeo.tv.vod</string>
<bool name="power_on_home">true</bool>
<bool name="power_on_home_always">true</bool>
```

## Lista de permissão de autoinicialização em uma ROM modificada

Esta unidade não tem `com.hisense.tv.protector` nem tela de autoinicialização "Device Assistant" na TV.
`settings put global allowed_self_launch_3rd_packages com.gathin.tvhome` sobreviveu a uma reinicialização
aqui. Isso **entra em conflito** com a observação da 55A53FUA / Android 11 em
[`docs/TROUBLESHOOTING.md`](../TROUBLESHOOTING.md) (#3304), em que o protector reescreve a lista a cada boot —
trate isto como um contraexemplo de ROM modificada, não como substituto daquela entrada.

Compile com `BOOT_LISTING=1` / `-PbootListing=true` quando a TV ainda listar apps de terceiros para
inicialização automática.
