> Tradução para o português do Brasil de [examples/chiq-gtvu65/README.md](../../../../examples/chiq-gtvu65/README.md). Em caso de divergência, prevalece a página em inglês.

# Segunda unidade: CHiQ L32FM10V

Uma CHiQ de 32 polegadas na mesma plataforma Changhong da lista ao lado desta nota, em uma linha de firmware mais nova.
Estas são observações do mesmo dia, de 2026-11-04, verificadas após reinícios, não um período de uso de vários dias.

| Campo | Valor observado |
|---|---|
| Modelo comercial | CHiQ L32FM10V, Itália |
| Modelo / produto / dispositivo no Android | `AI PONT` / `GTVU65` / `dangni`, MediaTek `mt5867` |
| Android / API | Google TV 14 / 34 |
| Firmware | `UKN6.260116.139` (a unidade do cabeçalho da lista roda `UKN2.241219.138.A1`) |
| RAM | `MemTotal: 952692 kB` |
| Tela | 1920x1080 físicos, override 1280x720, 213 dpi (o mesmo da unidade do cabeçalho) |
| Rede | Wi-Fi |
| Home original | `com.google.android.apps.tv.launcherx` |
| App de TV ao vivo | `com.cltv.hybrid` ("Canali TV", `com.iwedia.cltv.CanaliTvActivity`) |

## O que difere da unidade do cabeçalho

- **Só Depuração sem fio.** Com a Depuração USB ligada, nada escutava na porta 5555. O aparelho anunciava
  `_adb-tls-connect._tcp` e precisava de `adb pair` com o código de Developer options > Wireless debugging.
  `tools/tv.py` funcionou por esse transporte com `TV_ADB_BINARY` (`tools/native-adb.md`).
- **O setupwraith era dono da rede Wi-Fi salva** (`dumpsys wifi` mostrava
  `cname=com.google.android.tungsten.setupwraith`). O proprietário esqueceu a rede em Configurações e conectou
  de novo, depois do que passou a ler `cname=android.uid.system:1000`, e só então o setupwraith foi desativado. A
  TV continuou no Wi-Fi. `tools/disable.sh` recusa o setupwraith enquanto ele é dono da rede.
- **O setupwraith retoma o Início aqui também.** O componente `RecoveryActivity` dele lia `enabled=false` antes de
  qualquer mudança. Ainda assim, com só o launcherx desativado, o Início resolvia para `.RecoveryActivity` e o
  `launcher/build-and-install.sh` fez o rollback, como o cabeçalho descreve. Com o setupwraith desativado, a instalação passou.
- **TV ao vivo.** `com.mediatek.wwtv.tvcenter.plus` já vinha desativado de fábrica, e `com.cltv.hybrid`
  estava ativado e é o bloco "Canali TV" da TV, o inverso da unidade do cabeçalho. Defina `live_tv_package` como
  `com.cltv.hybrid` em `launcher/app/src/main/res/values/config.xml`. Deixe os dois pacotes como o firmware os entrega.
- **`tv.anoki.acr.anokiacroptin`** (opt-in de reconhecimento de conteúdo da Anoki, `/system/priv-app/AnokiAcrOptin`)
  está instalado neste firmware e não no UKN2; a lista agora o inclui.
- Não instalados nesta unidade: `android.autoinstalls.config.google.gtvpai`, `com.android.printspooler`,
  `com.iqiyi.i18n.tv`. `tools/disable.sh` os informa como ausentes e segue.
- O menu Inputs listou HDMI 1, HDMI 2, AV e Live TV.

## Aplicado nesta unidade

Da lista: os serviços de telemetria e anúncios (adservices, feedback, consentimento de feedback e o opt-in da Anoki), a
loja e a ajuda da Homwee, Play Games, TalkBack, setupwraith e launcherx (o último através do
`launcher/build-and-install.sh`). `com.mediatek.android.leanbacklauncher.partnercustomizer` **não** foi testado
nesta unidade. O proprietário também desligou, por preferência, apps de streaming, o Assistente, o Chromecast, os apps de compartilhamento de tela
da Homwee e a proteção de tela Ambient; esses ficam fora da lista compartilhada. Os atualizadores de firmware foram
deixados ligados.

Depois de um reinício (gravado em disco antes com `sync` e uma espera), `pm list packages -d` estava igual a antes.
O Início era o launcher de referência. O boot foi de `FallbackHome` direto para ele, sem TV ao vivo na frente
e sem nenhum assistente ativado. `com.mediatek.tv.service` estava rodando e o buffer de crash estava vazio.

## Controle remoto: o botão de engrenagem e o volume ao manter pressionado

Com o launcherx desativado, o botão de engrenagem do controle não fazia nada. Home, Input, os botões do YouTube e da Netflix
e o volume ao manter pressionado continuaram funcionando. A engrenagem chega do `MStar Smart TV IR Receiver` como `KEY_BRL_DOT2`
(`MSC_SCAN 0040bf72`), que o `HomeKeyService` vê como scan code 498. Então `settings_key_scancodes` 498 (uma
chave só do `config.xml`) com `HOME_KEY_SERVICE=1` abriu o painel rápido no controle real.

Com esse assistente vinculado, manter Volume Up ou Down avançava **um** passo por toque, a mesma troca de
`docs/devices/tcl-55p71b-g09-key-repeat.md`. `consume_volume_keys` true não trouxe a rampa de volta, o
mesmo resultado do G08 daquela nota. O proprietário escolheu a rampa e roda sem assistente. Desfazer o assistente
(`settings delete secure enabled_accessibility_services`, `accessibility_enabled 0`) trouxe a rampa de volta.

## Desfazer

```sh
TV_HOST=<tv ip> tools/restore.sh examples/chiq-gtvu65/debloat.txt com.google.android.apps.tv.launcherx
```

## Limitações dos testes

Verificado na TV no mesmo dia: reprodução no YouTube e na Netflix, o bloco Canali TV, HDMI 1 pelo menu
Inputs do launcher, navegação com D-pad e, no controle real, Home, Input, botões de apps, engrenagem e volume ao manter pressionado. Não
verificado: uma busca de canais, pareamento Bluetooth de um controle novo ou vários dias de uso. A Depuração sem fio e a Depuração
USB foram desligadas com as autorizações revogadas, e depois de um reinício `tools/adb-closed.py` informou
a porta 5555 e a porta da Depuração sem fio fechadas.
