> Tradução para o português do Brasil de [docs/devices/skyworth-8r40-k5c.md](../../devices/skyworth-8r40-k5c.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth / Coocaa 8R40_K5C (China continental, Android 8.0)

Relato sobre o firmware Coocaa/Skyworth da China continental (`com.tianci.*` / `com.coocaa.*`) em um aparelho Realtek RTD285x. Fonte: issue #692. Relato relacionado de um irmão mais velho da família: #417 (8R145_P3DM / K3 Pro, Android 11), cujas notas **não** se transferem diretamente.

> **Aviso:** desativar o pacote errado faz a página "About this TV" travar, e ela é o único lugar onde o ADB pode ser ligado. A recuperação é uma redefinição de fábrica. Leia as armadilhas antes de executar qualquer lista de debloat.

## Aparelho

| Campo | Valor |
| :--- | :--- |
| Modelo comercial | Skyworth / Coocaa K5C (China continental) |
| Produto / dispositivo | `8R40_K5C` |
| SoC / placa | Realtek `rtd285x` |
| Kernel | Linux 4.4.3, armv7l (userspace de 32 bits, só armeabi-v7a) |
| Android / SDK | 8.0.0 / 26 |
| Build | `OPR6.170623.012 dev-keys`, tipo `user`, `ro.debuggable=0` (adb root recusado) |
| Patch de segurança | 2017-08-05 |
| SELinux | Permissive |
| RAM | 1 GB |
| Pacotes | 56 no total |

## Resultado

16 pacotes desativados, RAM liberada, anúncio de boot removido. Verificado ao longo de uma reinicialização, com o ADB reconectando sozinho e a tela inicial original intacta. Lista: `examples/skyworth-8r40-k5c/debloat.txt`.

Tudo abaixo é feito via ADB como `shell`; nada aqui escreve em `/system`.

## Armadilhas

### Armadilha 1: o debloat pode destruir a única entrada para o ADB

- Não há `com.android.settings` nem página de Developer options (Opções do desenvolvedor). O `com.tianci.setting` não tem activities de desenvolvimento/depuração.
- A chave do ADB fica no `com.coocaa.factory`, acessado por Settings → 基本设置 → 设备信息 → 更多信息 → cima cima baixo baixo esquerda direita esquerda direita.
- Essa página depende do `com.tianci.de` (processo `com.tianci.de:TianciDaemons`) e do `com.skyworthdigital.stb.dataprovider`. Desativar qualquer um deles trava o About instantaneamente. O ADB por Wi-Fi e a porta 5555 ficam então inacessíveis, e a redefinição de fábrica é a única recuperação (quem relatou precisou de duas).
- Na segunda tentativa, `com.coocaa.sky.ccapi` e/ou `com.tianci.user` causaram o mesmo travamento. Trate o `ccapi` como obrigatório manter. O `com.tianci.user` estava na lista final verificada como segura, então a evidência é inconclusiva; desative-o por último e verifique o About de novo.
- **Saída de emergência (sem root):** `com.tianci.setting/.factorysetting.FactorySetting` declara a ação pública sem proteção `coocaa.intent.action.TIANCI_FACTORY`, então qualquer app pode abrir o menu de fábrica. Instale o Activity Launcher (`de.szalkowski.activitylauncher.oss`, tem uma entrada leanback, então aparece no launcher (tela inicial) da TV) **antes** de fazer o debloat e teste-o.
- **Fluxo recomendado:** aplique em lotes pequenos, reabrindo o About depois de cada lote.
- Acompanhamento (2026-10-22): com o `com.tianci.de` desativado sozinho, `AboutTvSetting`, `EquipInfoActivity` e
  `FactorySetting` são todos renderizados normalmente — aquela unidade funcionou assim por dias. O travamento precisa de `de` **mais**
  `dataprovider` ou `ccapi` no mesmo lote. Desativar só o `de` economiza ~70 MB (dois processos), mas mantenha a
  regra de combinação acima e verifique o About de novo depois do lote.

### Armadilha 2: o HOME é fixo no código — nunca desative o launcher original

- `cmd package resolve-activity -c android.intent.category.HOME` retorna "No activity found" no firmware original. Nenhum pacote, inclusive o launcher original, declara HOME.
- O `com.tianci.system` (SkySystemService) inicia a página inicial a partir de `persist.service.homepage.pkg` / `.cls`, e a tecla Início do controle passa pelo `HotKeyHandler` para o mesmo par.
- As props aceitam um launcher de terceiros em tempo de execução, mas são reescritas no boot a partir do arquivo somente leitura `/system/pcfg/8R40_K5C/config/general_config.xml` (`DEFAULT_HOMEPAGE` = `com.tianci.movieplatform/com.coocaa.homepage.vast.HomePageActivity`), então uma mudança em tempo de execução não sobrevive a uma reinicialização. Qual tela inicial é de fato aberta é decidido pela tabela de regras `/system/etc/bootintent.xml`, que o sky_launcher do firmware percorre em ordem e cujo primeiro `<home>` que combinar vence. Os dois arquivos estão em `/system`: mudá-los exige root, o que está fora do escopo deste repositório.
- O que quebra o boot:
  - `cmd package set-home-activity ...` é recusado: `cannot be home on user 0` (funcionou na unidade com Android 11 da #417).
  - `pm disable-user com.tianci.movieplatform` dá tela preta; `sys.boot_completed` nunca é definido.
  - `pm disable-user app.orchard.tv` (launcher Aerial em algumas unidades) também dá tela preta. Nunca desative o launcher atual.
  - `setprop persist.service.homepage.switch 0` e apontar pkg/cls para um launcher de terceiros: após reiniciar, o `adbd` não iniciou e o About travou. Deixe essa prop sem definir.
- Resposta prática sem root: mantenha o launcher original instalado e ativado, e abra outros launchers por My Apps.

### Armadilha 3: anúncio em vídeo no boot e fila de inicialização automática

- Anúncio: vídeo de 15 s em `/data/local/bootvideo.ts` (pertence ao sistema), reproduzido pelo `com.skyworth.tv`, SDK de anúncios em `com.coocaa.adsdk`.
- Correção (sobrevive à reinicialização, sem root):
  ```
  tools/tv.py 'setprop persist.sys.bootvideo.time 1'
  ```
- O `bootQueue.xml` na mesma pasta pcfg inicia o `com.tianci.push` em 1,2 s e o `com.tianci.ad` em 5,0 s. Há também `persist.sys.ad.startboot = com.tianci.ad/ui.BootViewActivity`.
- Outras chaves pcfg que existem, mas precisam de acesso de escrita a `/system`: `CURRENT_AD_SERVER` (`hoisin.coocaatv.com`), `HIDE_LAUNCHER`.

### Armadilha 4: peculiaridades de entrada que quebram a automação

- Players baseados no TVBox (ex.: 影视仓 `com.tencent.qqlivehuawei`) engolem `KEYCODE_HOME` / `KEYCODE_BACK` injetados. O Início do controle físico continua funcionando.
- A tela inicial original ignora `input tap` e só responde a `KEYCODE_DPAD_*`. Clicar guiado por captura de tela falha: os limites do uiautomator são 1280x720, mas o screencap é escalado.
- O `KEYCODE_HOME` injetado também é ignorado pelo `com.tianci.movieplatform` e pelo Aerial (`app.orchard.tv`) neste
  firmware, com ou sem um assistente de acessibilidade. `am start -a android.intent.action.MAIN -c
  android.intent.category.HOME` ainda resolve e traz o launcher para a frente, então os scripts devem enviar o
  intent, e não a tecla.

### Armadilha 5: sem serviço de área de transferência — um campo de texto pode matar o app em que está

`service list | grep clipboard` está vazio e `dumpsys clipboard` informa `Can't find service: clipboard`, então
`getSystemService(CLIPBOARD_SERVICE)` retorna null neste firmware.

O `TextView.canPaste()` do Android 8 não verifica null (AOSP `TextView.java:11104`). Enquanto um serviço de
acessibilidade está ativo, uma mudança de foco percorre
`View.onFocusChanged` → `sendAccessibilityEventInternal` → `TextView.onInitializeAccessibilityNodeInfoInternal`
→ `canPaste()` → `NullPointerException`, e o processo morre.

Visto no 影视仓 (`com.tencent.qqlivehuawei`): abrir a página de busca dele parece "o app recarrega a tela inicial",
porque o processo é morto no foco e reiniciado, uma vez a cada 20-30 s enquanto a página continua aberta.

```
am_crash: java.lang.NullPointerException
  Attempt to invoke virtual method 'boolean android.content.ClipboardManager.hasPrimaryClip()'
  on a null object reference
  at android.widget.TextView.canPaste(TextView.java:11104)
  at android.widget.TextView.onInitializeAccessibilityNodeInfoInternal(TextView.java)
  at android.view.View.onFocusChanged(View.java)
```

Teste A/B na mesma unidade: `settings put secure accessibility_enabled 0` → a página de busca abre, ganha o foco e
sobrevive; `settings put secure accessibility_enabled 1` → travamento segundos depois de mover o foco para o campo.

Duas saídas, em ordem de preferência:

1. Desligue a ajuda de acessibilidade enquanto usa apps com caixas de busca.
2. Se um launcher a religa a cada inicialização (o `HomeGuardService` do Aerial faz isso, e reescrever a preferência
   `home_in_front` dele não o impede), esse único componente precisa ser desativado em vez da
   chave global. `pm disable` nele é recusado para o `shell`, então isso precisa de root e está fora do escopo aqui.

Isso não é específico do Aerial: qualquer assistente de acessibilidade neste firmware pode provocar isso, e qualquer app com um
`EditText` é candidato.

### Armadilha 6: o sintonizador segura o plano de vídeo — players de terceiros mostram chuvisco, o áudio continua

A opção 单键开关 (chave de tecla única) do menu de fábrica vem ligada, e `ro.boot.singleKeyMode=1` vem da linha
de comando do kernel, então não dá para apagá-la com uma propriedade. Enquanto está ligada, o pipeline de TV continua vivo: o `tvserver`
ressintoniza mais ou menos uma vez por minuto (`TvTunerControl: SetFrontend freq=826000000`) e o canal de TV mantém o
plano de vídeo VFE, então um player de terceiros não recebe pixels em sua superfície. A tela mostra chuvisco do sintonizador enquanto o áudio
funciona — parece um problema de decodificador ou de player, mas não é.

Desligar 单键开关 no menu de fábrica tem efeito imediato, sem reiniciar:

| Propriedade | Antes | Depois |
| :--- | :--- | :--- |
| `persist.sys.facSingleKey` | `1` | `0` |
| `third.get.facSingleKeyEnable` | `true` | `false` |

Isso para a entrada automática na TV ao vivo no boot, mas não o próprio sintonizador: o sistema reinicia o `com.skyworth.tv`
em segundos, e o `com.skyworth.tv.provider` mantém o `tvserver` sintonizando. O `com.skyworth.tv` continua ativado: ele é o dono
da TV ao vivo e do sintonizador, e as configurações de imagem e a chave de acessibilidade também ficam nele, então esta lista nunca
o desativa.

### Armadilha 7 (omitida)

Um banner de segurança da Baidu aparece por cerca de três segundos no canto inferior direito após o boot, desenhado pelo
`com.tianci.launcher.bootcompleted.BootCompletedService` dentro do `com.tianci.system`. A única correção é desativar
esse componente, o que é recusado ao `shell`; precisa de root, então está fora do escopo aqui. É cosmético e não custa
nada se for deixado como está.

### Armadilha 8: o ADB parece "cair" após cada reinicialização — ele nunca ligava sozinho

O `adbd` é declarado em `/init.usb.rc` (não em `/init.rc`) como `class core` e **`disabled`**, então nada o inicia
no boot. `persist.sys.openadb` só faz o `getprop` retornar 1; não inicia o daemon.

Portanto, neste firmware, o ADB pela rede precisa ser religado após cada reinicialização. Isso é o firmware funcionando
como projetado, não um canal sendo perdido — o que importa, porque "o ADB sumiu" costuma levar as pessoas a procurar
uma vítima do debloat. Evidência: o mtime do arquivo `persist.sys.openadb` coincide com o momento em que a chave foi
acionada à mão, minutos depois de o `uptime` recomeçar.

Para diagnosticar, `getprop init.svc.adbd` é a resposta honesta. Neste firmware, o `netstat -tln` do toybox continua
mostrando `:::5555 LISTEN` depois que o `adbd` se foi, então uma checagem de porta pode informar um listener que não está lá; use
`busybox pidof adbd` em vez disso.

## Precisam continuar ativados

| Pacote | Por quê |
| :--- | :--- |
| `com.tianci.de` | About / informações do aparelho (caminho do ADB) — seguro sozinho, trava quando vai no mesmo lote que os dois abaixo |
| `com.skyworthdigital.stb.dataprovider` | About / informações do aparelho (caminho do ADB) |
| `com.coocaa.sky.ccapi` | API central; o About travou após desativá-lo |
| `com.tianci.movieplatform` | Launcher original, travamento no boot se desativado |
| `com.coocaa.factory` | Menu de fábrica, contém a chave do ADB |
| `com.tianci.localmedia` | Instalação de APK por USB — também o único gerenciador de arquivos para sideload sem ADB |
| `com.skyworth.tv` | Menu de fábrica, configurações de imagem, acessibilidade; também o app de TV ao vivo e o dono do sintonizador |
| `com.coocaa.tvmanager` | Gerenciamento da TV |
| `com.coocaa.guide`, `com.coocaa.miracast` | Guia do sistema e transmissão |

## Verificados como seguros para desativar (16)

`com.tianci.ad`, `com.tianci.appstore`, `com.tianci.push`, `com.tianci.user`, `com.tianci.ipc`, `com.tianci.autoinstaller`, `com.baidu.oases`, `com.coocaa.mall`, `com.coocaa.activecenter`, `com.coocaa.app_browser`, `com.coocaa.messageprovider`, `com.coocaa.tvpitv`, `com.coocaa.theme.child`, `com.icoolme.tv.weather`, `com.skyworth.blockchain`, `com.skyworth.smarthome_tv`.

Os seis primeiros (`ad`, `push`, `appstore`, `user`, `ipc`, `autoinstaller`) já vêm desativados de fábrica nesta unidade, então são os de menor risco.

Duas adições opcionais, ambas verificadas com reinicialização, com os custos declarados:

- `com.tianci.de` — ~70 MB em dois processos. Seguro **sozinho**; veja a Armadilha 1 para a regra de lote.
- O `com.coocaa.tvmanager` não tem entrada própria no launcher (ele resolve para o seletor do sistema), então é um bloco
  morto se colocado em uma tela inicial, mas desativá-lo é inofensivo.

## Relato relacionado: Coocaa 8R145 / K3 Pro (#417)

Mesma família de fornecedor (`com.tianci.*` / `com.coocaa.*`), mas firmware diferente: Realtek RTD2885N, Android 11, placa `8R145_P3DM`. As notas e a lista de pacotes dele **não** se transferem para esta TV, e esta não se transfere para aquela.

| | 8R145 (#417, Android 11) | 8R40_K5C (este guia, Android 8.0) |
| :--- | :--- | :--- |
| `cmd package set-home-activity` | aceito | recusado: `cannot be home on user 0` |
| Pacote que declara `android.intent.category.HOME` | o launcher da Coocaa | nenhum no firmware original; um launcher instalado por sideload pode declará-lo |
| Desativar `com.tianci.movieplatform` | boot travado, redefinição de fábrica | tela preta no boot, redefinição de fábrica |
| `com.coocaa.guide` | desativado na lista da #417 | **precisa continuar ativado** aqui |
| Página About / bloqueio do ADB (Armadilha 1) | não relatado | o principal perigo neste firmware |
| Serviço de área de transferência no firmware | não relatado | ausente, o que trava campos de texto com acessibilidade (Armadilha 5) |

Pacotes que aparecem nos dois relatos como desativados sem problemas: `com.tianci.ad`, `com.tianci.push`, `com.tianci.autoinstaller`, `com.coocaa.app_browser`, `com.coocaa.messageprovider`.

Não copie nenhuma das listas para a outra TV. Os pacotes que aparecem só na lista da #417 (por exemplo `com.skyworth.aisense`, `com.coocaa.sysreport`, `com.coocaa.tvpi`) não foram testados no 8R40_K5C e não estão nesta.

## Questões em aberto

1. O launcher pode ser trocado **sem** root, por `HIDE_LAUNCHER`, pelo broadcast
   `com.skyworth.broadcast.homepage.switch` ou pelo modo hotel `persist.sky.hotel_switch`? Não testado — as props são
   reescritas e o `/system/etc/bootintent.xml` é relido no boot, ambos a partir do `/system` somente leitura, então parece
   improvável.
2. Qual componente do `com.skyworth.tv.provider` mantém o `tvserver` ressintonizando (Armadilha 6) ainda não foi identificado;
   não se tentou desativar o provider, já que o app de TV está na lista dos obrigatórios.
3. Se o serviço de área de transferência ausente pode ser trazido de volta instalando um provider de terceiros, em vez de
   abrir mão da acessibilidade. Não tentado.
