> Tradução para o português do Brasil de [docs/devices/skyworth-9r52-g6.md](../../devices/skyworth-9r52-g6.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 55G6 / 9R52_G6 (mercado interno da China, Android 5.1.1)

Relato de um aparelho Coocaa/Skyworth da China continental (`com.tianci.*` / `com.coocaa.*`) em uma placa Realtek RTD299x. Todos os comandos foram executados na própria unidade; não há identificadores de dispositivo, endereços de rede nem capturas de tela.

> **Aviso:** ocultar `com.tianci.movieplatform` trava o boot no logo da Skyworth — o fluxo de boot espera pela tela Início original. A recuperação é `pm unhide` + reinício. Leia as armadilhas antes de fazer o debloat.

## Dispositivo

| Campo | Valor |
| :--- | :--- |
| Modelo de varejo | Skyworth 55G6 (mercado interno da China) |
| Produto / dispositivo | `9R52_G6` / `rtd299o_tv001` |
| SoC / placa | Realtek RTD299x, somente `armeabi-v7a` (sem arm64) |
| Kernel | Linux 3.10.19-mag2+, compilado em 2018-05-18 |
| Android / SDK | 5.1.1 / 22 |
| Build | `LMY47V`, tipo `user`, `test-keys`, `ro.debuggable=0` (adb root recusado) |
| SELinux | Desativado |
| RAM | 1.27 GB (`MemTotal` 1331356 kB) + 128 MB de swap |
| Firmware | Coocaa 6.20.80515-805180 (sem GMS) |
| Pacotes | 77 no total, 56 visíveis depois do debloat |
| Configuração do sistema | `/system/pcfg/9R52_G6/config/general_config.xml` (root:root 644) |

Diretórios pcfg irmãos na mesma imagem: `9R51_F6/G6`, `9R52_V9E`, `9R53_E810S/F6/G6`, `9R58_G6`, `9R59_G7/G910M/V9/V9S`, `9R67_F6`, `9R68_F6` — 9R5x parece ser uma geração inteira de produtos, mas apenas o 9R52_G6 foi testado aqui.

Um chassi irmão com Android 5.0.1 está descrito ao lado desta nota: [`8S70_E6200` (55E6200)](skyworth-8s70-e6200.md) tem a mesma recusa de `pm disable-user` e a mesma alavanca `pm hide`, além de um pacote cujo hide deixa a página de Wi-Fi em branco e um `coocaa_guard` que inicia de novo um pacote oculto da fila de boot em menos de 5 s.

## Resultado

21 pacotes ocultados com `pm hide`, sobrevivendo ao reinício. A RAM livre foi de 129 MB para mais de 300 MB (pico de 443 MB logo após a limpeza). O ADB continua utilizável, e um launcher de terceiros (Quiet TV) assume a HOME e pula o anúncio de boot de 15 s.

Lista de debloat e comandos de reversão: veja a seção "Debloat" abaixo.

## Armadilhas

### Armadilha 1: `pm disable-user` é bloqueado; `pm hide` é a única alavanca confiável

- `pm disable-user --user 0 <pkg>` falha com `SecurityException: attempt to change component state ... from uid=2000`.
- `pm uninstall -k --user 0 <pkg>` retorna `Success`, mas o daemon root `coocaa_guard` (`/system/vendor/bin/coocaa_guard`) o reinstala; o pacote reaparece (às vezes com uma entrada de estado de usuário duplicada).
- `pm hide <pkg>` funciona e persiste após o reinício; a reversão é `pm unhide <pkg>`.
- `pm enable/disable <component>` é recusado do mesmo jeito que `disable-user`, então não dá para alternar componentes individuais (por exemplo, não dá para ativar o `VendorBootActivity` que um app traz desativado).

### Armadilha 2: a HOME pertence a `com.tianci.system`, não à resolução de intents

- A tecla Início e o fluxo de boot usam `persist.service.homepage.pkg` / `.cls`, não `android.intent.category.HOME`.
- Essas props aceitam um novo valor em tempo de execução (`setprop` funciona), mas são reescritas a cada boot a partir do `DEFAULT_HOMEPAGE` somente leitura no arquivo pcfg (`com.tianci.movieplatform/com.coocaa.homepage.vast.HomePageActivity`). Mudar isso exige root.
- **O que quebra o boot:** `pm hide com.tianci.movieplatform` → a unidade fica no logo da Skyworth atrás de um `KeyguardScrim`, indefinidamente. Recuperação: `pm unhide com.tianci.movieplatform` (ainda alcançável por ADB, o adbd inicia antes da tela Início) e depois reiniciar.
- O que *não* funciona: apontar `persist.service.homepage.*` para um launcher de terceiros. Isso só sobrevive até o próximo reinício.
- Assumir a HOME com um app de terceiros neste firmware precisa, portanto, passar por um relay baseado em acessibilidade (veja abaixo), não pela reivindicação padrão de HOME.

### Armadilha 3: o adbd atende um único transporte TCP; o launcher pode ocupá-lo

- Nesta build do Android 5.1, o adbd aceita um transporte TCP. Um segundo host vê a porta aberta, mas não recebe resposta — `adb devices` informa `offline`, não `unauthorized`.
- A página de gerenciamento de aplicativos do Quiet TV abre a própria sessão ADB local ao carregar e tenta de novo a cada 30 s; quando o app vira a HOME no boot, a conexão do lado do PC fica permanentemente sem vez. Desinstalar o app a restaura na hora. Acompanhado no upstream como `BeatsAD/quiet-tv#113`.
- Implicação prática: qualquer ferramenta no aparelho que use ADB local pode deixar o PC do lado de fora nesta geração. Vale verificar isso antes de culpar o firmware.

### Armadilha 4: o anúncio de boot é do nível do firmware

- `BOOT_AD=true` no arquivo pcfg; a sequência de vídeo/anúncio de 15 s roda antes de a tela Início aparecer.
- Sem root → não dá para virar a chave. O que funcionou: um relay de acessibilidade que abre a tela Início substituta durante a etapa "正在为您准备主页", o que pula visualmente o anúncio.
- Não testado nesta unidade: `persist.sys.bootvideo.time` / `persist.sys.ad.startboot` (relatado para o 8R40_K5C em `skyworth-8r40-k5c.md`). Vale tentar se você quiser o anúncio eliminado no nível do firmware.

### Armadilha 5: caminhos de recuperação por ADB que não existem aqui

- `adb backup` nunca mostra o diálogo de confirmação neste firmware e produz um arquivo de 0 byte; o caminho de "modificar dados de app via backup/restore" está fechado.
- `bu backup` retorna exit 0, mas não grava arquivo nenhum — é, na prática, um stub.
- A chave do ADB fica no menu de fábrica: Settings → 本机信息 → pressione cima cima baixo baixo esquerda direita esquerda direita → 通用设置 → ADB 开关 (confirmado nesta unidade; já estava ativada). Não toque em mais nada nesse menu — os parâmetros de painel e gang ficam lá.

## Debloat

Ocultados com `pm hide` (21, verificados após reinício):

```
com.coocaa.ad.onekeybuy          com.coocaa.ad.webview
com.tianci.push                  com.coocaa.guide
com.tianci.logcatcher            com.tianci.fix_active_id
com.coocaa.mall                  com.coocaa.educate
com.coocaa.educate.theme.child   com.coocaa.theme.child
com.coocaa.game.fox              com.coocaa.tvpitv
com.coocaa.teampresent           com.dbappstore.lite
com.skyworth.lafite.srtnj.speechserver
com.skyworth.smarthome_tv        swaiotos.channel.iot
com.skyworth.tv_browser          com.bajintech.karaok
com.baidu.duer.tv.video          com.coocaa.messageprovider
```

Já desativados antes de começarmos: `com.kuyun.smarttv.coocaatv`, `com.coocaa.activecenter`, `com.android.system.network.server.helper`.

Mantidos de propósito: `com.tianci.system`, `com.tianci.movieplatform`, `com.tianci.setting`, `com.tianci.tv`, `com.skyworth.dtvLoader`, `com.skyworth.iSwitchDtvService`, `com.tianci.taskmanager`, `com.sohu.inputmethod.sogou.tv`, `com.skyworth.polymerize.player`, `com.skyworth.skywebviewapp.webview`, `com.coocaa.factory`, `com.skyworth.factory`.

```bash
# back up first
adb shell "pm list packages" > packages_before.txt
adb shell "pm list packages -u -f" > packages_paths.txt
adb shell "cat /system/pcfg/9R52_G6/config/general_config.xml" > general_config.xml

# hide in batches of 3-5, then reboot and check
for p in com.coocaa.ad.onekeybuy com.coocaa.ad.webview com.tianci.push; do
  adb shell "pm hide $p"
done

# rollback
adb shell "pm unhide com.coocaa.ad.onekeybuy"
```

## Assumindo o launcher

`coocaa-home-shim` **não** se aplica: ele depende do framework multimodel do Android 8 (`com.coocaa.os.multimodel.MODEL_REGISTER`) e é inerte no 5.1.1.

O que funcionou: o guard de acessibilidade do Quiet TV (`HomeGuardService`) mais `WRITE_SECURE_SETTINGS` e `GET_USAGE_STATS`:

- o boot cai na tela Início substituta durante a etapa "preparando a tela inicial", pulando o anúncio de boot;
- a tecla Início mostra de relance a tela Início original por 1–2 s antes de ser redirecionada;
- neste adbd, o uso de ADB do próprio guard precisa ser desativado, ou o PC fica do lado de fora (veja a Armadilha 3).

## Verificado

Boot a frio (energia removida por 10 s e depois reconectada) três vezes em 2026-10-31: as três caíram na tela Início substituta com `boot_completed=1` e sem a tela Início original em primeiro plano. O adbd responde cerca de 90-100 s depois de a energia voltar, então isso verifica onde o boot termina, não os quadros intermediários. O anúncio de boot ainda apareceu uma vez em três boots a frio - alguns segundos no logo, antes de o relay rodar - então o relay esconde a tela Início original, mas não remove o anúncio do firmware.

A tecla liga/desliga deste aparelho não o suspende: a tela reinicia a partir do logo e `/proc/uptime` zera, então um teste de despertar da espera não se aplica aqui. Três ciclos com a tecla liga/desliga foram observados na tela e todos caíram na tela Início substituta; o ADB confirmou o reinício e o destino no primeiro deles. O primeiro aperto de Home depois de cada reinício mostrou de relance a tela Início original por 1-2 s antes de o relay voltar; os apertos seguintes foram diretos.

## Não testado

- Outros chassis 9R5x (o conjunto de pacotes provavelmente é o mesmo; o comportamento do `coocaa_guard` pode ser diferente)
- Variantes com Android 4.4 da mesma geração
- `persist.sys.bootvideo.time` no 9R52
