> Tradução para o português do Brasil de [examples/acer-ar55ar2851udpro/README.md](../../../../examples/acer-ar55ar2851udpro/README.md). Em caso de divergência, prevalece a página em inglês.

# Acer AR55AR2851UDPRO 55" (Android TV 14): com debloat, e o launcher no botão Home

Device SCBC `R4`, Realtek `rtd2851m`, Android TV 14 / SDK 34, build `UKR1.260308`, Índia. Feito por ADB de rede
em 2026-10-24, com uma captura de tela depois de cada lote, três inicializações a frio (cabo de energia fora por
30 s) e o controle de verdade.

Esta é a variante Android TV da plataforma em [`docs/devices/acer-r4g.md`](../../devices/acer-r4g.md)
(o Google TV `R4_GTV`). Aqui o firmware **não** reativa os pacotes desativados na inicialização, então uma lista
normal funciona.

## Conectar

O aparelho oferece Depuração sem fio. Pareie uma vez com o `adb` padrão (Developer options > Wireless
debugging > Pair device with pairing code, ou seja, Opções do desenvolvedor > Depuração sem fio > parear com
código) e depois abra a porta 5555 para o `tools/tv.py`:

```bash
adb pair <tv ip>:<pairing port> <code>
adb connect <tv ip>:<connect port>
adb tcpip 5555
export TV_HOST=<tv ip>
```

Neste aparelho a porta 5555 continuou aberta depois de inicializações a frio, então feche-a quando terminar:
Depuração USB e Depuração sem fio desligadas, o notebook removido de Paired devices (dispositivos pareados) e
depois `tools/adb-closed.py <tv ip>`.

## Debloat

```bash
tools/disable.sh examples/acer-ar55ar2851udpro/debloat.txt
```

28 pacotes, todos desativados, nenhum desinstalado. O cabeçalho do [`debloat.txt`](../../../../examples/acer-ar55ar2851udpro/debloat.txt) diz o que é
cada grupo e o que foi mantido de propósito.

## Launcher

O `set-home-activity` não se mantém aqui: o Android descarta a preferência ("Result set changed, dropping
preferred activity") e a tela Início continua em `com.google.android.tvlauncher`. Por isso o launcher original
continuou ativo, e o launcher assume o botão Início por meio do `HomeKeyService` com `stock_home_redirect`
([`config.json`](../../../../examples/acer-ar55ar2851udpro/config.json)). Depois de cada inicialização a frio, o botão Início abriu o launcher novo, e a
tela de cobertura na inicialização do #1121 rodou.

1. Compile e instale mantendo o launcher original:
   `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh`
   (Windows: `launcher\build-and-install.ps1 -TvHost <tv ip> -StockLauncher none -HomeKeyService`).
   O script instala e inicia o launcher e então para na verificação "Home resolves to tvlauncher" antes de
   ligar o `HomeKeyService`. Ligue-o como o script faria: Settings > Accessibility > Home button, ou as linhas
   `enabled_accessibility_services` no script.
2. Envie as configurações: `tools/theme.sh examples/acer-ar55ar2851udpro`.

[`config.json`](../../../../examples/acer-ar55ar2851udpro/config.json): dock Prime Video, JioHotstar, Amazon Music, Netflix, 6 colunas, o app de TV ao
vivo `com.apps.livetv` para o menu Entradas, o nome da rede na pílula do Wi-Fi (`icon_only_buttons` com
`wifi_label_width` 300, o mais largo que o launcher mantém: ele corta um nome mais longo com reticências, e 0 é
somente ícone), e manter OK pressionado em um bloco para Mover e Informações do app (`tile_menu`).

## Controle (RC710)

| Botão | O que envia | Observações |
|---|---|---|
| Home, Voltar, volume, Settings, Input, mic | teclas padrão | Todos funcionam com o launcher. Manter o volume pressionado ainda sobe em rampa com o `HomeKeyService` ligado |
| YouTube | keycode 2030, capturado por `com.realtek.keyinterceptserver` | Abre `com.google.android.youtube.tv` por pacote; o `app_keys` nunca o vê. Com o YouTube desativado, cada toque derruba esse serviço, que o Android reinicia na hora |
| ☰ Menu | `KEYCODE_MENU` (82) | Para apps; as telas iniciais o ignoram |
| Marcador | `KEYCODE_BOOKMARK` (174) | Nada neste aparelho responde a ele |
| TV | `KEYCODE_GUIDE` (172) | Somente o guia de programação dentro da TV ao vivo |

## Desfazer

```bash
tools/restore.sh examples/acer-ar55ar2851udpro/debloat.txt
tools/theme.sh --reset
```

Desinstale o launcher (`pm uninstall com.gathin.tvhome`) para devolver o botão Início à tela Início original.
