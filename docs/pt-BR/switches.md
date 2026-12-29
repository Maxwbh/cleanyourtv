> Tradução para o português do Brasil de [docs/switches.md](../switches.md). Em caso de divergência, prevalece a página em inglês.

# Opções em uma TV

Cada nova chave que um tema pode definir (a tabela de chaves em [`themes/README.md`](../../themes/README.md)) ganha uma
captura de tela do que ela faz em uma TV real, e é nesta tabela que elas são listadas: o repositório e
[cleanyour.tv/addons#switches](https://cleanyour.tv/addons#switches) as mostram a partir daqui. A maioria das
chaves anteriores a esta regra ainda não tem nenhuma; uma captura de tela de qualquer uma delas é bem-vinda.

## Adicionando uma chave

Uma chave nova precisa de uma captura de tela. Coloque-a em `docs/switches/<key>.jpg` (uma captura já existente no
repositório que mostre a chave em ação também vale) e adicione uma linha abaixo:

- De uma TV real, com a chave definida, em JPEG ou PNG, 16:9 e com no máximo 1920 px de largura (1280×720 é
  suficiente), abaixo de 300 KB.
- Mostre onde a chave muda algo visível. Para uma chave que mapeia um botão do controle, mostre a
  tela que o botão abre; para uma que só muda o comportamento, mostre o efeito da configuração, como
  o painel, o menu ou o aplicativo que aparece.
- Desfoque tudo o que for pessoal: nomes de Wi-Fi, pessoas, endereços.

`tests/test_switches.py` verifica se cada chave nova tem uma linha aqui com uma imagem que existe e
segue as regras. Uma linha pode mostrar mais de uma imagem - `vpn_pill` traz a pílula ativa e a pílula em
repouso -, e todas as imagens de uma linha seguem essas regras, não só a última. As chaves anteriores à
regra ficam na lista de desejadas do teste até chegar uma captura de tela.

## Capturas de tela

| Chave | Captura de tela |
|---|---|
| `columns` | <img src="../../themes/six-columns/screenshot.jpg" width="320" alt="columns em uma TV"> |
| `glass_style` | <img src="../switches/glass_style.jpg" width="320" alt="halo de glass_style em uma TV"> |
| `sky_intensity` | <img src="../sky-sunset.jpg" width="320" alt="sky_intensity em uma TV"> |
| `wallpaper_rotation_minutes` | <img src="../../themes/scenes/screenshot.jpg" width="320" alt="wallpaper_rotation_minutes em uma TV"> |
| `festival` | <img src="../../themes/dussehra/screenshot.jpg" width="320" alt="festival em uma TV"> |
| `seasonal_skin` | <img src="../../themes/halloween/screenshot.jpg" width="320" alt="seasonal_skin em uma TV"> |
| `settings_key_panel` | <img src="../quick-settings-panel.jpg" width="320" alt="settings_key_panel em uma TV"> |
| `home_idle_clock_minutes` | <img src="../clock-screensaver.png" width="320" alt="home_idle_clock_minutes em uma TV"> |
| `back_opens_clock` | <img src="../switches/back_opens_clock.jpg" width="320" alt="back_opens_clock em uma TV"> |
| `gamepad_passthrough` | <img src="../switches/gamepad_passthrough.jpg" width="320" alt="gamepad_passthrough em uma TV"> |
| `home_ignore_channel_keys` | <img src="../switches/home_ignore_channel_keys.png" width="320" alt="home_ignore_channel_keys em uma TV"> |
| `consume_volume_keys` | <img src="../switches/consume_volume_keys.jpg" width="320" alt="consume_volume_keys em uma TV"> |
| `volume_pauses_filter` | <img src="../switches/volume_pauses_filter.jpg" width="320" alt="volume_pauses_filter em uma TV"> |
| `wifi_status_warnings` | <img src="../switches/wifi_status_warnings.jpg" width="320" alt="wifi_status_warnings em uma TV"> |
| `top_bar_apps` | <img src="../switches/top_bar_apps.jpg" width="320" alt="top_bar_apps em uma TV"> |
| `show_greeting` | <img src="../switches/show_greeting.jpg" width="320" alt="show_greeting em uma TV"> |
| `header_white` | <img src="../switches/header_white.jpg" width="320" alt="header_white em uma TV"> |
| `clock_wallpaper` | <img src="../switches/clock_wallpaper.jpg" width="320" alt="clock_wallpaper em uma TV"> |
| `clock_wallpaper_dim` | <img src="../switches/clock_wallpaper.jpg" width="320" alt="clock_wallpaper_dim em uma TV"> |
| `clock_glow` | <img src="../switches/clock_glow.jpg" width="320" alt="clock_glow em uma TV"> |
| `open_on_start_choice` | <img src="../switches/open_on_start_choice.jpg" width="320" alt="open_on_start_choice em uma TV"> |
| `open_on_start_network_wait` | <img src="../switches/open_on_start_network_wait.jpg" width="320" alt="open_on_start_network_wait em uma TV"> |
| `open_on_start_on_wake` | <img src="../switches/open_on_start_on_wake.jpg" width="320" alt="open_on_start_on_wake em uma TV"> |
| `single_row` | <img src="../switches/single_row.jpg" width="320" alt="single_row em uma TV"> |
| `dock_band_all` | <img src="../switches/single_row.jpg" width="320" alt="dock_band_all em uma TV"> |
| `uniform_tiles` | <img src="../switches/uniform_tiles.jpg" width="320" alt="uniform_tiles em uma TV"> |
| `lunar_date` | <img src="../switches/lunar_date.jpg" width="320" alt="lunar_date em uma TV"> |
| `dock_band` | <img src="../switches/dock_band.jpg" width="320" alt="dock_band em uma TV"> |
| `show_library_pill` | <img src="../switches/show_library_pill.jpg" width="320" alt="show_library_pill em uma TV"> |
| `library_ok_opens` | <img src="../switches/library_ok_opens.jpg" width="320" alt="library_ok_opens em uma TV"> |
| `library_excluded_apps` | <img src="../switches/library_excluded_apps.png" width="320" alt="library_excluded_apps em uma TV: o catálogo da biblioteca de aplicativos de uma CANDY Android TV DVB2K, sem os pacotes do menu de fábrica"> |
| `date_below_clock` | <img src="../switches/date_below_clock.jpg" width="320" alt="date_below_clock em uma TV"> |
| `locale` | <img src="../switches/locale.jpg" width="320" alt="locale definido como en em uma TV cujo idioma do sistema é o vietnamita"> |
| `power_on_home` | <img src="../switches/power_on_home.jpg" width="320" alt="power_on_home em uma TV"> |
| `home_long_press_home` | <img src="../switches/home_long_press_home.jpg" width="320" alt="home_long_press_home em uma TV"> |
| `vpn_pill` | <img src="../switches/vpn_pill.jpg" width="320" alt="vpn_pill em uma TV"> <img src="../switches/vpn_pill_rest.jpg" width="320" alt="vpn_pill em repouso: a pílula com contorno vermelho, foco em um bloco"> |
| `icon_only_vpn` | <img src="../switches/icon_only_vpn.jpg" width="320" alt="icon_only_vpn sem VPN ativa: um cadeado aberto no botão redondo simples, entre Wi-Fi e Configurações"> <img src="../switches/icon_only_vpn_on.jpg" width="320" alt="icon_only_vpn com uma VPN ativa: o cadeado fechado com contorno verde, foco em um bloco"> |
| `power_on_home_always` | <img src="../switches/power_on_home_always.jpg" width="320" alt="power_on_home_always em uma TV"> |
| `inputs_connected_only` | <img src="../switches/inputs_connected_only.jpg" width="320" alt="inputs_connected_only em uma TV"> |
| `inputs_cec_state_only` | <img src="../switches/inputs_cec_state_only.jpg" width="320" alt="inputs_cec_state_only: Steam Deck · HDMI 1 Conectado, a HDMI 2 vazia sem estado, em uma TV"> |
| `icon_tiles` | <img src="../switches/icon_tiles.jpg" width="320" alt="icon_tiles: um aplicativo desenhado a partir do ícone na grade em uma TV"> |
| `game_day` | <img src="../switches/game_day.jpg" width="320" alt="game_day: Minnesota Vikings contra Detroit Lions, início em 5d 13h, com quatro pontos, sob o relógio em uma TV"> |
| `clock_format` | <img src="../switches/clock_format.jpg" width="320" alt="clock_format em uma TV"> |
| `glow_snap` | <img src="../switches/glow_snap.jpg" width="320" alt="glow_snap em uma TV: o brilho no vermelho da Netflix atrás do dock"> |
| `settings_key_clear_task` | <img src="../switches/settings_key_clear_task.jpg" width="320" alt="settings_key_clear_task em uma TV: a tela de Configurações da TV que a engrenagem abre"> |
| `settings_button_panel` | <img src="../switches/settings_button_panel.jpg" width="320" alt="settings_button_panel em uma TV: o painel de configurações rápidas aberto pelo botão Configurações da tela"> |

`icon_tiles` é uma chave do `config.xml`, e não de tema, como diz a célula de tipo dela na tabela de chaves: o
launcher lê a lista de pacotes do array embutido (`AppAdapter.java` lê
`R.array.icon_tiles`) e nunca de um tema, então um `config.json` que a cite é ignorado como qualquer
outra chave desconhecida. Escreva a lista em `launcher/app/src/main/res/values/config.xml` antes de compilar.
A linha dela está aqui mesmo assim, porque a opção fica na TV de qualquer forma.
