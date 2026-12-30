> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mftr0-hyperos3.md](../../devices/xiaomi-mitv-mftr0-hyperos3.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MFTR0 no HyperOS TV 3 (OS3.0.28, Android 14): o que mudou

Do relato de @sxp01001 na #1355. A lista [`xiaomi-mitv-mftr0`](../../../examples/xiaomi-mitv-mftr0/debloat.txt) e
[suas notas sobre o Início](xiaomi-mitv-mftr0-debloat-home.md) foram feitas no HyperOS TV 2
(`OS2.0.23.0.RFTMATV`, Android 11). Este aparelho recebeu uma OTA silenciosa para o HyperOS TV 3
(`persist.os2.upgraded=true`, motivo de boot `reboot,ota`), e a tecla Início se comporta de outro jeito nele.
O debloat continua funcionando; a troca de Início abaixo não funcionou.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Xiaomi TV S55 Mini LED |
| Modelo do sistema / codinome | `MiTV-MFTR0` / `freeguy`, product_id `dl4c` |
| SoC | MediaTek `mt9653`, `armeabi-v7a`, 4 GB |
| Android / API | Android 14 / 34 |
| Build | `OS3.0.28.0.UFTMATV` (HyperOS TV 3, China) |

Quem relatou testou com um launcher (tela inicial) de terceiros (Aerial, `app.orchard.tv`, um app
`MAIN`/`HOME`/`DEFAULT` válido), e não com o launcher deste repositório, para isolar a questão do Início.

## O Início continua no PatchWall

`cmd role add-role-holder --user 0 android.app.role.HOME <pkg>` foi aceito (`get-role-holders` o lista) e
`cmd package set-home-activity` imprimiu `Success`, mas o `resolve-activity` para `MAIN`/`HOME` continuou
respondendo `com.mitv.tvhome/.MainActivityUserMode`, e cada toque em Início ao longo de 8 segundos caiu ali.

O `dumpsys package com.mitv.tvhome` mostra o motivo: uma atividade preferida persistente para `MAIN` + `HOME`
com `mAlways=true`, escolhida entre o PatchWall e `com.xiaomi.mitv.settings/.entry.FallbackHome`. Ela tem
precedência sobre o papel HOME e o `set-home-activity`, e o `query-activities` para HOME nem sequer listava o
launcher de terceiros, apenas o PatchWall (prioridade 0) e o FallbackHome (prioridade -1000). O
`clear-package-preferred-activities` não existe mais no Android 14 (`Unknown command`).

A atividade do Início original também é protegida: iniciar a intent HOME a partir do shell falha com
`Permission Denial ... requires com.mitv.tvhome.permission.HOME_STATE`, uma permissão do fabricante que o shell
e os apps de terceiros não têm.

## Não desative o PatchWall com um launcher comum

`pm disable-user --user 0 com.mitv.tvhome` é aceito, mas a preferência `mAlways` não é limpa: o Início então
deixou a TV com `mCurrentFocus=null` e nenhuma janela utilizável até o PatchWall ser reativado:

```bash
tools/venv/bin/python -I tools/tv.py 'pm enable --user 0 com.mitv.tvhome'
tools/venv/bin/python -I tools/tv.py 'cmd package set-home-activity --user 0 com.mitv.tvhome/.MainActivityUserMode'
```

No HyperOS TV 2 e em outros aparelhos com HyperOS TV 3 (MiTV-ASTR0, MiTV-MFFU0), o caminho que funcionou é a
identidade da lista de permissões, `-PlauncherApplicationId=com.ts.launcher`, instalada **antes** de o
PatchWall ser desativado
([`xiaomi-mitv-astr0-blueplanet.md`](xiaomi-mitv-astr0-blueplanet.md),
[`xiaomi-mitv-mftr0-debloat-home.md`](xiaomi-mitv-mftr0-debloat-home.md)). Ele não foi tentado neste aparelho
com OS3.0.28, então fica em aberto aqui se ele passa pela preferência `mAlways` e pela permissão `HOME_STATE`.
Em uma terceira unidade deste modelo na `OS3.0.103.0.UFTMATV`, ele assumiu o Início e sobreviveu a uma
reinicialização; veja
[a nota do modelo](xiaomi-mitv-mftr0-debloat-home.md#uma-terceira-unidade-no-os30103-a-rota-da-lista-de-permissões-funciona).
Tenha à mão as duas linhas de recuperação acima.

## Outras limitações do OS3.0

- **Não há entrada de Acessibilidade.** 设置 > 通用设置 > 系统 tem apenas 语言, 输入法, 位置信息, 通知管理,
  快应用服务框架, 恢复默认出厂设置 e 无操作自动关机. `android.settings.ACCESSIBILITY_SETTINGS` e as
  atividades `com.android.tv.settings/.oemlink.Accessibility*` são interceptadas; as configurações da Xiaomi
  continuam na frente.
- **A acessibilidade não sobrevive a uma reinicialização.** Os valores gravados por ADB voltam como
  `enabled_accessibility_services=null` e `accessibility_enabled=0` após uma inicialização a frio, então o
  `HomeKeyService` e o `InputKeyService` precisariam ser reativados depois de cada inicialização.
- **`WRITE_SECURE_SETTINGS` é revogada na reinicialização.** Um `pm grant` é relido como `granted=false` após
  reiniciar.
- **Verified boot travado.** `/proc/cmdline` tem `androidboot.vbmeta.device_state=locked` e
  `androidboot.veritymode=enforcing`; há slots de boot A/B, mas não há `bootctl` nem fastboot, então não é
  possível voltar ao OS2.0 pelo shell.
- **O 关机 do menu de energia é espera, não um desligamento.** Na `OS3.0.106.0.UFTMATV`, o middleware do
  fabricante registra `Set enter_standby:1`, o `uptime` não zera e o ADB continua respondendo depois, então um
  sintoma que só some em uma inicialização a frio de verdade precisa de uma reinicialização ou da tomada, não
  do 关机. Observado ao investigar o relato do LED de espera na
  [#2948](https://github.com/Gathin23/cleanyourtv/issues/2948).
- **O LED de espera pode travar em uma piscada rápida, e o pacote dono da máquina de estados do LED está
  identificado.** Dois proprietários relataram isso de novo, três vezes, em 2026-11-21 e 2026-11-22, na
  `OS3.0.101.0.UFTMATV`
  ([#4302](https://github.com/Gathin23/cleanyourtv/issues/4302)) e na `OS3.0.106.0.UFTMATV` (um comentário na
  #2948 de um segundo aparelho, e o proprietário desse aparelho de novo em 2026-11-22, com a leitura do APK
  abaixo), portanto os dois builds têm o problema. O log do kernel deles nomeia a transição:
  `Leds_Breath_Suspend_Noirq`, depois `Leds_Breath_Resume_Noirq` cerca de 20 ms mais tarde,
  `[LED-DFX] [find_transition] INVALID TRANS from NORMAL to RESUMING`, e
  `[LED-DFX] [led_check_callback] [FLICKER] timeout` cerca de 14 s depois disso. Uma vez travado, o LED
  permanece em FLICKER em todas as esperas seguintes até uma reinicialização ou a tomada. Os conjuntos de
  pacotes nos relatos divergem sobre o que importa: o aparelho na 101 trava com `com.xiaomi.miplay`,
  `com.xiaomi.voicecontrol` e os irmãos do `com.mitv.tvhome` ainda ativados, e o proprietário do aparelho na
  106 desativou e reativou o `com.xiaomi.wakeupservice` com a piscada de um jeito ou de outro - depois relatou,
  em 2026-11-22, que a piscada parou quando todos os pacotes que a lista tinha desativado foram reativados,
  embora reativá-los um de cada vez não a tivesse parado antes disso. Esse proprietário então restringiu ao
  único pacote abaixo. O `dumpsys power` tirado logo após um travamento mostra os partial wake locks ainda
  retidos (`LanHostRuntime`, `wakeup_WakelockTag`, `AudioIn`), e um aparelho também registra uma mensagem do
  `MitvPowerManagerService` pendente no looper de energia. A #2948 foi fechada em 2026-11-17; a #4302 é a
  continuação.
- **O `com.mitv.overseaservice`, que estas listas desativam como auxiliar de serviço de anúncios, é o dono em
  espaço de usuário dessa máquina de estados do LED.** Em 2026-11-22, o proprietário da `OS3.0.106.0.UFTMATV`
  leu o `overseaService.apk` e encontrou nele o nó do log do kernel:
  `LED_DFX_SYSTEM_NODE = "/sys/class/led-dfx/device/system_state"`, gravado por
  `writeToLedDfxNode(EnumSystemState, ...)`, e o `ScreenStatusReceiver` dele grava `SYS_NORMAL` ali e limpa o
  LED no `SCREEN_ON`; o serviço dele também define `vendor.mitv.bspserver.enable=true` ao iniciar. Com o pacote
  desativado, nada grava esse estado de volta. Com o LED já piscando, esse proprietário reativou só este pacote
  e alternou a tela, e a piscada parou, com `pm list packages -d` passando de 17 para 16. É um aparelho e um
  pacote, não uma bisseção, e parece necessário mas não suficiente: a terceira unidade deste modelo (a pasta da
  `OS3.0.101.0`) rodou a mesma lista com o pacote desativado por doze dias e não registra nenhuma piscada.
  Portanto, em um aparelho que começar a piscar:

  ```bash
  tools/venv/bin/python -I tools/tv.py 'pm enable --user 0 com.mitv.overseaservice'
  tools/venv/bin/python -I tools/tv.py 'am start-service -n com.mitv.overseaservice/.overseaService'
  tools/venv/bin/python -I tools/tv.py 'input keyevent 26'   # screen off
  tools/venv/bin/python -I tools/tv.py 'input keyevent 26'   # screen on, which writes SYS_NORMAL
  ```

  Uma reinicialização também limpa o travamento e não precisa do pacote. Na lista da `OS3.0.101.0` a linha
  continua ativa, com uma indicação nela e o mesmo parágrafo no cabeçalho da pasta; comente-a ali se a piscada
  aparecer. Antes de fazer isso, observe o que as pastas que mantêm o pacote dizem que ele carrega nas unidades
  delas: `netflixService` (a tecla Netflix do controle, no MOOR0/MOOR2/MOSR4/MOOQ2) e, no MiTV-AXFU0, a
  reconexão do controle Bluetooth após a espera profunda.

## Um segundo aparelho no mesmo build

Do comentário de @csloz na #1355: um L55MA-SPL (4 GB, 64 GB, painel 4K, `mt9653`, `OS3.0.28.0.UFTMATV`). Em uma
segunda tentativa, o Projectivy continuou como Início depois de um ciclo de energia após o agente do
proprietário desativar o Xiaomi TV Home, o launcher da Google TV e o FallbackHome das Configurações da Xiaomi;
o resumo da própria sessão ainda informava o TV Home como o Início atual, e os passos não foram registrados com
detalhe suficiente para repetir. Se isso significou desativar `com.xiaomi.mitv.settings` (o pacote do
FallbackHome), não o copie: a lista do MFTR0 o mantém intocado. Essa sessão também desativou
`com.sohu.inputmethod.sogou.tv`, o único teclado aqui, e `com.xiaomi.mitv.upgrade`; a lista
[`xiaomi-mitv-mftr0`](../../../examples/xiaomi-mitv-mftr0/debloat.txt) mantém o primeiro, e este repositório
mantém os atualizadores de firmware ativados por padrão.
