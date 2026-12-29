> Tradução para o português do Brasil de [examples/panasonic-4ktv-3mup/README.md](../../../../examples/panasonic-4ktv-3mup/README.md). Em caso de divergência, prevalece a página em inglês.

# Panasonic 4KTV-3MUP (Google TV 14): com debloat, e o launcher no botão Home

Device MOKA `R4_GTV`, Realtek `rtd2851m`, Google TV 14 / SDK 34, build `UKR1.260308`, Taiwan. Feito por ADB de
rede em 2026-10-25, com uma captura de tela depois de cada lote, uma reinicialização e o controle de verdade.

Esta é a plataforma em [`docs/devices/acer-r4g.md`](../../devices/acer-r4g.md): o `FallbackHome` de
`com.android.tv.settings` reativa uma lista fixa de pacotes a cada inicialização. Depois de uma reinicialização,
4 dos 24 pacotes desativados primeiro estavam ligados de novo (Prime Video, YouTube Music, `partnersetup`,
sincronização do calendário), então não estão na lista; os outros 20 continuaram desativados.

## Debloat

```bash
TV_HOST=<tv ip> tools/disable.sh examples/panasonic-4ktv-3mup/debloat.txt
```

20 pacotes, todos desativados, nenhum desinstalado; outros 14 de uma segunda unidade (abaixo) estão na lista, comentados até as entradas HDMI serem verificadas. O cabeçalho do [`debloat.txt`](../../../../examples/panasonic-4ktv-3mup/debloat.txt) diz o que é cada grupo,
o que o firmware reativa e o que foi mantido de propósito.

Não desative `com.google.android.apps.tv.launcherx` nem `com.google.android.tungsten.setupwraith`
aqui: o firmware reativa o setupwraith na inicialização e a `RecoveryActivity` dele toma a tela Início, e o
setupwraith também é o dono da rede Wi-Fi salva (`dumpsys wifi | grep -o 'cname=[^ ]*'`).

## Launcher

O `set-home-activity` não se mantém, então o launcherx continua sendo a tela Início e o launcher assume o botão Início
por meio do `HomeKeyService` com `stock_home_redirect` ([`config.json`](../../../../examples/panasonic-4ktv-3mup/config.json)).

1. `TV_HOST=<tv ip> STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh`.
   O script para na verificação "Home resolves to launcherx" e sugere desativar o setupwraith:
   não faça isso neste aparelho. Em vez disso, ligue o `HomeKeyService` (Settings > Accessibility, ou as linhas
   `enabled_accessibility_services` no script).
2. `TV_HOST=<tv ip> tools/theme.sh examples/panasonic-4ktv-3mup`.

Depois de uma reinicialização, o launcher novo estava de volta na tela em cerca de 6 segundos, sem
`RecoveryActivity`, e o aparelho não abriu a TV ao vivo ao ligar, então `power_on_home` não é necessário. O
D-pad, o botão Início e o menu Entradas (HDMI 1-3, AV, TV ao vivo por `com.realtek.tv`) funcionam.

Custo conhecido: com o `HomeKeyService` ligado, manter um botão de volume pressionado move só um passo
([`docs/devices/tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md)).

[`config.json`](../../../../examples/panasonic-4ktv-3mup/config.json): dock YouTube, Netflix, Hami Video, Animad, 4 colunas, TV ao vivo `com.realtek.tv`
para o menu Entradas; os apps que o firmware reativa (Prime Video, YouTube Music) e outras entradas originais
ocultos.

## Segunda unidade: TH-65MX660DX (Índia)

Panasonic TH-65MX660DX 65" comercial, que se identifica como `4KTV-3MUP` (`PANASONIC_NFF`, `R4_GTV`) no build
mais antigo `UKR1.250803`, 2 GB. Feito por ADB de rede em 2026-10-26 em seis lotes com uma captura de tela
depois de cada um, depois uma inicialização a frio, e usado no dia a dia por 6 dias.

- Os 14 pacotes do último grupo da lista continuaram desativados depois da inicialização a frio e desde então.
  Dos 20 da primeira unidade, dez foram desativados aqui também e continuaram assim, e o `feedbackconsent` já
  estava desligado de fábrica. Os serviços de anúncios do Android, o Health Connect e o `backupconfirm` estão
  instalados, mas não foram testados neste aparelho, e os quatro apps de Taiwan não estão instalados.
- Voltaram na inicialização mais pacotes do que a nota do R4G lista: além da lista de inicialização dele,
  `onetimeinitializer`, `presetup.bluetoothpair`, `initsetup`, `talkback`, `partnersetup`, sincronização do
  calendário, `mediashell` (Chromecast) e `com.apps.biz.ds` foram reativados, então nenhum deles está na lista.
- A mesma configuração de launcher funciona: launcherx e setupwraith ativos, `HomeKeyService` com
  `stock_home_redirect`. O botão Início no controle de verdade volta ao launcher, também de dentro de apps. As
  entradas HDMI não foram verificadas nesta unidade com esses pacotes desligados.
- Vários dos apps que o firmware reativa têm blocos na Home: AudioLink, FastCast, Meeting Mode, System
  Upgrade, TV Manager, World Clock, Play Games e Play Movies. O `hidden_apps` os deixa fora da grade
  (`com.apps.function.audiolink`, `com.creative.fastscreen.tv`, `com.apps.biz.mt`, `com.apps.ota`,
  `com.apps.tvmanager`, `com.mk.tv.timeclock`, `com.google.android.play.games`, `com.google.android.videos`).
- O botão Settings (engrenagem) do controle envia o keycode 83 (`KEYCODE_NOTIFICATION`, scancode 501 no
  controle `IR_panasonic`), ao qual só a tela Início original do Google TV respondia.
  `"settings_key_keycodes": [83]` (o `config.json` de um tema ou o `config.xml`) faz o `HomeKeyService` abrir
  as configurações de TV com ele; verificado com o controle de verdade.
- Uma parada forçada ou Clear data do launcher desliga o `HomeKeyService`, e a tela Início vai para o launcherx até
  ele ser religado; `restore_key_services` com `WRITE_SECURE_SETTINGS` concedida o religa quando a tela Início inicia.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/panasonic-4ktv-3mup/debloat.txt
TV_HOST=<tv ip> tools/theme.sh --reset
```

Desinstale o launcher (`pm uninstall com.gathin.tvhome`) para devolver o botão Início ao launcherx.
