> Tradução para o português do Brasil de [examples/nobel-plus-cvte-m7332/README.md](../../../../examples/nobel-plus-cvte-m7332/README.md). Em caso de divergência, prevalece a página em inglês.

# NOBEL+ (placa CVTE, MediaTek m7332)

Uma Android TV de entrada que o firmware identifica apenas como `m7332_eu` (`ro.product.model` é `SMART_TV`, fabricante
`MediaTek`) — nada no `getprop` diz o nome comercial "NOBEL+". **Android 9** (SDK 28), firmware
`m7332_eu-userdebug 9 PPR2.180905.006.A1 TVOS-04.16.031.01.12 dev-keys`, um build **userdebug / test-keys**,
1920×1080 @ 240 dpi, ~1,3 GB de RAM. Uma placa CVTE (a família `com.cvte.*`), da mesma família de software de
`examples/xvision-50xyu765`; launcher original `com.cvte.tv.launcher.drift`.

## ADB

O ADB de rede responde na porta 5555. `ro.adb.secure` fica **sem valor** neste build userdebug, então, enquanto a
depuração está ligada, qualquer aparelho na rede local consegue abrir um shell sem nenhuma confirmação. Desligue a
depuração USB ao terminar e confira com `tools/adb-closed.py <tv ip>`.

## Home (CVTE)

O launcher original continua **ativado** (a regra CVTE). Na raiz do repositório:

```sh
TV_HOST=<tv ip> STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/nobel-plus-cvte-m7332
```

O `set-home-activity` cobre só a intent HOME simples; a tecla Home desta placa também envia `MAIN + HOME +
COMMON_HOME`, então aperte Home no controle real uma vez e escolha **Home → Sempre** (um OK injetado é interceptado
pelo tratamento de teclas da CVTE). O aparelho inicia no launcher original; o `stock_home_redirect` (no `config.json`)
com `HOME_KEY_SERVICE=1` devolve a inicialização ao novo launcher. `key_filter` continua false para que o Volume +
mantido ainda suba continuamente.

## Configurações

`android.settings.SETTINGS` resolve para o `com.cvte.settings` do fabricante (Wi-Fi, imagem, som). O pacote de
configurações de TV do AOSP não tem tela principal — só activities folha —, então segurar OK em Configurações →
"Native settings" abre as Opções do desenvolvedor. Isso precisa de uma chave que só existe no `config.xml`: acrescente
esta linha dentro de `settings_fallback_components` em `launcher/app/src/main/res/values/config.xml` antes de compilar.

```xml
<item>com.android.tv.settings/com.android.tv.settings.system.development.DevelopmentActivity</item>
```

## Entradas

HDMI 1–3 (`HW6`–`HW8`), AV e o sintonizador estão registrados no TvInputManager, mas nada no aparelho responde à URI do
canal de passthrough, então o `config.json` aponta `source_panel_service` para o seletor de fontes da própria CVTE
(`com.cvte.tv.globalui/.InputSourceActivity`).

## A lista

O `debloat.txt` desativa a proteção de tela com anúncios da CVTE, o limpador TV-Assistant, a demonstração de loja e os
pacotes de feedback, telemetria de tempos e gravação de tela do atendimento ao cliente. Os pacotes de transmissão,
streaming, busca por voz e atualização de firmware ficam comentados (escolha de cada dono). Aplicar e desfazer:

```sh
TV_HOST=<tv ip> tools/disable.sh examples/nobel-plus-cvte-m7332/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/nobel-plus-cvte-m7332/debloat.txt
```
