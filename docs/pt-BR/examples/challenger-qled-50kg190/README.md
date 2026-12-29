> Tradução para o português do Brasil de [examples/challenger-qled-50kg190/README.md](../../../../examples/challenger-qled-50kg190/README.md). Em caso de divergência, prevalece a página em inglês.

# Challenger QLED 50KG190 BT T2 (KTC `elliniko`, MediaTek MT5896)

Notas de hardware e de debloat do aparelho QLED de 50 polegadas que a Challenger vende na Colômbia, fabricado
pela KTC.

| Campo | Valor observado |
|---|---|
| Marca de varejo / fabricante ODM | `Challenger` (Colômbia) / `KTC` |
| String do modelo | `4K SMART TV` (`ro.product.model`); vendido como QLED 50KG190 BT T2 |
| Identificador do produto | `KTC_CHALLENGER_4K_COL_24GV1` |
| Placa / codinome | MediaTek MT5896 (`ro.board.platform=merak`, device `elliniko`) |
| Sistema operacional | Google TV sobre Android 14 (API 34) |
| Build do firmware | `UKN6.260116.009` |
| Arquitetura | `armeabi-v7a` (runtime de 32 bits) |
| TV ao vivo | `com.mediatek.tv.oneworld.tvcenter` |

## Notas

- **Um terceiro aparelho `elliniko`.** Mesma placa KTC de `examples/siragon-4k-smart-tv-elliniko` e
  `examples/jvc-4k-smart-tv-elliniko`, com um build de firmware próprio, então as três listas diferem: quem é
  dono deste mantém a transmissão (casting) e o assistente de voz, e desliga as ferramentas de fábrica do OEM.
- **Ferramentas de fábrica desligadas, controle ainda inteiro.** `com.ktc.serialport`, `com.ktc.tv.factory`,
  `ktc.factorymenu.ui` e `mediatek.factorymenu.ui` nunca foram iniciados, só desativados, e volume,
  entrada/TV e Configurações continuaram respondendo. A lista Siragon, na mesma placa, os mantém por causa das
  teclas de atalho de hardware, então comente antes essas quatro linhas se uma tecla parar de responder.
- **Wi-Fi e o assistente de configuração.** Confira o `cname=` da rede salva em `dumpsys wifi` antes de
  desativar `com.google.android.tungsten.setupwraith`: em alguns builds do Google TV a rede pertence a ele.
  Aqui a TV continuou online durante a desativação e o reinício. Religar o setupwraith devolve o Início a ele,
  então rode `cmd package set-home-activity` para o launcher depois.
- **Tecla Configurações.** Nesta unidade o botão Settings do controle chega como scancode 240; o painel do
  próprio launcher abre quando `HOME_KEY_SERVICE=1` e esse scancode está em `settings_key_scancodes` antes de
  `launcher/build-and-install.sh` instalá-lo. O plano está em `docs/launcher.md`.
- **O launcher.** Instalado com `launcher/build-and-install.sh`; o
  `com.google.android.apps.tv.launcherx` original continuou desativado após o reinício.

`debloat.txt` é a lista: 9 pacotes. A linha Undo dela é o caminho de volta:

```sh
TV_HOST=<tv ip> tools/restore.sh examples/challenger-qled-50kg190/debloat.txt com.google.android.apps.tv.launcherx
```
