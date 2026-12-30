> Tradução para o português do Brasil de [examples/jvc-lt-43km348/README.md](../../../../examples/jvc-lt-43km348/README.md). Em caso de divergência, prevalece a página em inglês.

# JVC LT-43KM348 (KTC, jagalchi), Google TV 14

JVC fabricada pela KTC com MediaTek mt5867 / T56, cerca de 0,96 GB de RAM, firmware `UKN7.260716.013`. A lista
está em [`debloat.txt`](../../../../examples/jvc-lt-43km348/debloat.txt); [`config.json`](../../../../examples/jvc-lt-43km348/config.json) tem uma dock, a ação de TV ao vivo e os botões
do YouTube e da Netflix (precisa de `INPUT_KEY_SERVICE=1`).
Tudo abaixo foi verificado em uma única TV entre 2026-10-22 e 2026-10-25.

## Conectando

- A porta 5555 estava fechada no início. A Depuração sem fio (código de pareamento) funcionou; depois de
  `adb tcpip 5555`, as ferramentas em `tools/` conectam normalmente. A porta 5555 fecha de novo a cada
  reinicialização.
- Depois de uma reinicialização, com a Depuração sem fio ainda ligada, o `adb` reconectou via mDNS sem um novo
  código de pareamento.
- O `screencap` funciona no Início e nos apps; HDMI e o sintonizador voltam como arquivos de 0 byte, como na
  maioria dos aparelhos.

## Anoki ACR: quem fala com quem

- `tv.anoki.acr.anokiacroptin` (priv-app, v3.2.7) é o cliente de ACR. O código dele busca a configuração em
  `acr-config.aistrm.net` e tem estados de opt-in (`ACR_STATE_SHOW_OPTIN`, `ACR_DECLINED`). O proprietário não
  se lembra de ter visto nenhum aviso sobre dados de visualização durante a configuração.
- `com.cltv.hybrid` (canais gratuitos CLTV da Anoki / iWedia, atualizado pela Play Store) traz uma flag
  `F_ACR_SUPPORT`, uma longa lista de fornecedores de publicidade no SDK de consentimento e transmite a partir de
  `stream.aistrm.net`.
- `vendor.anoki.acrservice@1.0-service` é um HAL do fabricante (`vendor.anoki.acrservice@1.0::IAnokiAcr`). Ele
  continua rodando depois que os dois apps são desativados e não pode ser desativado sem root, mas não mantinha
  nenhuma conexão de rede própria quando verificado (`/proc/net/tcp*` para o uid dele mostrou apenas o adbd).
- **O DNS privado do AdGuard (`dns.adguard-dns.com`) não bloqueia esses hosts**: em 2026-10-25 a TV resolveu
  `acr-config.aistrm.net`, `stream.aistrm.net` e `stream-stage.aistrm.net` para endereços reais com o AdGuard
  ligado. O que interrompe isso é desativar os dois pacotes, não o extra de DNS.
- A TV tem um segundo usuário, nunca iniciado (10, `new_user`), onde os dois pacotes ainda estavam ativados:
  `tools/tv.py 'pm disable-user --user 10 tv.anoki.acr.anokiacroptin'`, o mesmo para `com.cltv.hybrid`.
  `tools/restore.sh` só trata o usuário 0, então desfaça essas com `pm enable --user 10 <package>`.

## Troca de launcher

- A primeira execução de `launcher/build-and-install.sh` terminou com o Início em `setupwraith/.RecoveryActivity`;
  o script voltou para o launcherx, como projetado. O setupwraith era dono da rede salva na configuração
  (`dumpsys wifi | grep -o 'cname=[^ ]*'`), então a rede foi esquecida e conectada de novo nas Configurações
  antes. Depois de desativar o setupwraith, a segunda execução moveu o Início para o novo launcher (tela inicial).
- `dumpsys package providers` lista o `CastInfoProvider` do setupwraith neste build, então espera-se que o
  Chromecast perca as credenciais quando o setupwraith for desligado (veja docs/TROUBLESHOOTING.md). O
  proprietário depois desativou também o `com.google.android.apps.mediashell`; a transmissão não foi testada de
  novo. O controle remoto do app Google TV no celular (`_androidtvremote2._tcp`,
  `com.google.android.tv.remote.service`) continua funcionando.

## Botões do controle (controle Bluetooth RM-C3293)

Verificado com um `Log.d` temporário em `InputKeyService.onKeyEvent`, na HDMI 1:

| Botão | Uso HID | O que os serviços de teclas do launcher veem |
|---|---|---|
| TV | `0x0c008d` | `KEYCODE_GUIDE` (172), scancode 362. Só o launcherx respondia a ele; com ele desativado, não faz nada até ser mapeado |
| Vermelho / Verde / Amarelo / Azul | `0x0c0069`, `0x0c006a`, `0x0c006c`, `0x0c006b` | `KEYCODE_PROG_RED`..`PROG_BLUE` (183-186), scancodes 398-401 |
| Settings (engrenagem) | `0x0c009f` (`KEY_UNKNOWN`) | Nunca chega a eles. `com.mediatek.tv.service` (`HotKey_SettingsAction`) o captura e pede ao `TvNotificationPanel` do SystemUI a ação `android.app.action.TOGGLE_NOTIFICATION_HANDLER_PANEL` |
| Direcional para baixo, OK | `0x0c0043`, `0x0c0041` | Também não são entregues a eles neste firmware |

- **O painel lateral do botão Settings fica no launcherx** (`.dashboard.DashboardHandler`, o único que trata
  essa ação). Com o launcherx desativado, o logcat mostra `TvNotificationPanel: Not launching notification handler
  activity` a cada pressionamento e nada abre. Reativar o launcherx traz o painel de volta, mas o launcherx então
  retoma o Início (`set-home-activity` não muda nada) e custa cerca de 190 MB aqui (cerca de 130 MB do app, 58 MB
  do `:coreservices`, que continua no ar). `stock_home_redirect: "com.google.android.apps.tv.launcherx"` com
  `HOME_KEY_SERVICE=1` devolveu o Início ao novo launcher em menos de um segundo nos testes; o proprietário
  preferiu a RAM.
- Com `INPUT_KEY_SERVICE=1` (todos os testes foram feitos com ele ligado), Input, TV, YouTube e Netflix funcionam,
  e manter volume + pressionado ainda repete. Não testado com o serviço desligado.
- `dumpsys window` direciona `KEYCODE_BUTTON_4` (191, Netflix) para
  `com.mediatek.tv.service/com.mstar.netflixobserver.NetflixKeyReceiver`, e `KEYCODE_BUTTON_3` (190, YouTube)
  e `KEYCODE_GUIDE` para o launcherx; o `config.json` mapeia 190 e 191 mesmo assim.
- Mapear o botão TV para a TV ao vivo exige uma mudança no launcher: `app_keys` abre a entrada de lançamento de
  um pacote, e o tvcenter não tem nenhuma (ele só inicia por `live_tv_action`).

## Imagem e TV ao vivo

- `android.settings.DISPLAY_SETTINGS` abre `com.android.tv.settings/.partnercustomizer.picture.PictureActivity`
  como um painel lateral sobre o HDMI, com modo de imagem, **luz de fundo**, brilho, contraste, saturação,
  matiz e nitidez. É o que mais se aproxima do painel que falta no botão Settings.
- O brilho de tela do Android não faz nada aqui: `cmd display set-brightness 0.02` chega à LightsHAL, mas o
  painel não muda. A luz de fundo é a configuração de sistema `picture_backlight`, que os apps não podem gravar.
- `com.mediatek.wwtv.tvcenter` não tem entrada no launcher. `android.mtk.intent.action.ACTION_REQUEST_TOP_RESUME`
  o abre (`live_tv_action` em `config.json`). `com.mediatek.wwtv.tvcenter.nav.TurnkeyUiMainActivity.Menu` só
  traz o sintonizador para a frente ("no signal" sem antena), e a URI de passthrough do sintonizador abre o
  player de entrada genérico do Google, então nenhum dos dois ajuda.
- O timer de desligamento é `com.android.tv.settings/.partnercustomizer.timer.TimerActivity`, que compartilha
  `android.settings.DATE_SETTINGS` com Date & time: informe o componente para evitar um seletor.

## Memória

Medido com `dumpsys meminfo` depois da lista, do novo launcher e com a HDMI 1 à frente: cerca de 250 MB livres
(22 MB realmente livres mais caches recuperáveis), ZRAM guardando cerca de 345 MB em 56 MB. O novo launcher
ocupava 27 MB em segundo plano e cerca de 90 MB na tela.
