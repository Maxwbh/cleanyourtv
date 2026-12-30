> Tradução para o português do Brasil de [docs/devices/hq-hqs32nkh.md](../../devices/hq-hqs32nkh.md). Em caso de divergência, prevalece a página em inglês.

# HQ HQS32NKH 32": Android 14, placa Toptech, HiSilicon Hi3751V553

Uma unidade, vendida no Brasil sob a marca HQ ("HQ screen" na tela Início original), testada durante uma sessão em
2026-11-04 com dois reinícios feitos a pedido do dono. Isto registra observações, não uma lista de debloat
testada por vários dias.
A etiqueta traseira diz `Modelo: HQS32NKH`, "TELA smart 32"", fabricada pela Bel Micro Tecnologia S/A. O
Android não traz o código do modelo: ele informa `ro.product.model=SmartTV`, Android 14 / SDK 34,
firmware `HISI352U`, fingerprint `HiDPT/Hi3751V553_32_DMO_2layer_1024M/Hi3751V553:14/HISI352U/:user/`,
plataforma `bigfish`, cerca de 1 GB de RAM. Conectada por Wi-Fi, com armazenamento USB conectado.

A placa é Toptech com uma Home TitanOS da Zeasn, a mesma família de software da
[RCA RC50A21S-4KSM](../../../examples/rca-rc50a21s-4ksm/README.md) e da
[Seleco TV39020HDA9SMART](../../../examples/seleco-tv39020hda9smart/README.md), mas com um SoC HiSilicon e Android 14 em
vez de Realtek e Android 9, e vários nomes de componentes diferem (veja Entradas abaixo). Não aplique
nenhuma das duas listas só porque os nomes dos fornecedores coincidem.

A sessão usou a revisão do código-fonte `04aec4b7`, sem mudanças no código do launcher: o launcher foi
compilado com `tools/docker-build.sh` e configurado com um `config.json` enviado à TV.

## ADB

Com a depuração ativada nas Opções do desenvolvedor, o ADB de rede respondeu na porta 5555. `ro.adb.secure`
está vazio, então a TV aceitou a conexão sem nenhum aviso "Allow USB debugging?": enquanto a depuração
está ativada, qualquer dispositivo na rede obtém um shell. `tools/disable.sh` imprime o aviso dele para
isso. Depois do primeiro reinício, a depuração de rede estava desativada de novo e precisou ser reativada
nas Opções do desenvolvedor.

No final, `settings put global adb_wifi_enabled 0` derrubou a conexão ADB, e
`tools/adb-closed.py <tv ip>` respondeu que a 5555 recusou a conexão. Depois de mais um reinício ela ainda
recusava.

A TV pegou um novo endereço IPv4 depois de cada reinício, e o MAC do Wi-Fi também mudou, então procure o
endereço de novo antes de reconectar.

## Pacotes desativados durante esta sessão

Quatro pacotes, todos ainda desativados depois do primeiro reinício. Nada foi desinstalado. Este é um
registro das escolhas do dono, não uma lista pronta para aplicar.

| Pacote | Função / escolha do dono |
|---|---|
| `com.zeasn.deviceportal.asdprovider.toptech` | Provedor de anúncios/portal da Zeasn: receiver de boot, `INSTALL_PACKAGES`. Ele também responde a `com.zeasn.deviceportal.action.OTA_PULL_CHECK`, então com ele desligado a TV não avisa mais sozinha sobre atualizações de firmware; o dono o manteve desligado e procura atualizações manualmente |
| `com.zeasn.services.general` | Serviço de busca e "weekly" da Zeasn: receiver de boot, `READ_LOGS`, `INSTALL_PACKAGES` |
| `com.hisilicon.dlna.dmr` | Renderizador DLNA (anuncia-se como `SmartTV_DMR`), não usado pelo dono |
| `com.zeasn.ru_toptech` | Home original (`M043_BRAZIL_TitanOS1_Launcher`), desativada por `launcher/build-and-install.sh` com `STOCK_LAUNCHER=com.zeasn.ru_toptech` |

Mantidos por escolha do dono: Miracast (`com.hisilicon.miracast`), o assistente de voz do Google
(`com.google.android.katniss`), a loja da Zeasn (`cn.zeasn.overseas.tv.toptech.rtk2851.ru`) e o atualizador
de firmware (`com.toptech.systemupdate`). Deixados como parte da própria TV: todos os outros pacotes
`com.toptech.*` (serviço de TV, `tvmenu`, `quickmenu`, `mkeyeventservice`, teclado, assistente de
configuração e as ferramentas de fábrica, que não foram abertas) e todos os outros pacotes
`com.hisilicon.*`.

## Troca da Home

Os pacotes que reivindicavam a HOME eram o launcher da Zeasn e o `FallbackHome` das Configurações; não há
`setupwraith`. A rede Wi-Fi salva pertence a `android.uid.system`, então nada na troca mexeu nela.
`launcher/build-and-install.sh` iniciou o launcher de referência, desativou a tela Início da Zeasn e definiu a
Home; HOME resolvia para `com.gathin.tvhome/.MainActivity` antes e depois do primeiro reinício, e o dono
confirmou a tecla Início física. O launcher com `minSdk` 26 foi instalado com `pm install` sem falha de
verificação.

## Entradas

`dumpsys tv_input` não lista nenhuma entrada de hardware ou HDMI, então as fileiras de entradas do próprio
launcher não têm o que mostrar. O painel de fontes da Toptech funciona no lugar, com um nome diferente das
builds da RCA e da Seleco: `com.toptech.tvmenu/.ui.InputsActivity`, ação `com.toptech.tv.action.TV_INPUTS`.
Aberto pela pílula Inputs, ele listou AV, HDMI1 (ARC), HDMI2 e HDMI3. Nenhuma imagem HDMI, CEC ou recepção
do sintonizador foi testada.

## A tecla Menu

O botão Menu do controle chega como `KEYCODE_MENU` (82), scancode 139. Com a tela Início da Zeasn desativada, Menu
na tela inicial não fazia nada para o dono: no launcher de referência ela abre o menu do bloco em foco, e com
o foco fora de um bloco ela não faz nada. `settings_key_keycodes: [82]` no `config.json` faz o launcher abrir
as Configurações com Menu enquanto a tela inicial está na frente, sem nenhum assistente de acessibilidade
(`HomeKeyService` não foi ativado), então Menu dentro de outros apps não é interceptado. O dono confirmou com
o controle real na tela inicial; Menu dentro do player de TV ao vivo não foi verificado. O menu do bloco
continua no OK mantido pressionado.

O `config.json` enviado com `tools/theme.sh`:

```json
{
  "dock_apps": [
    "com.google.android.youtube.tv",
    "org.videolan.vlc"
  ],
  "live_tv_package": "",
  "source_panel_service": "com.toptech.tvmenu/.ui.InputsActivity",
  "source_panel_action": "com.toptech.tv.action.TV_INPUTS",
  "app_labels": [
    "com.toptech.tvmenu=TV"
  ],
  "settings_key_keycodes": [82],
  "columns": 4
}
```

## Settings → Network → IP settings trava

Abrir as configurações de IP da rede Wi-Fi conectada fecha as Configurações e volta para a tela inicial.
`com.android.tv.settings/.connectivity.EditIpSettingsActivity` morre com:

```text
java.lang.NullPointerException: Attempt to invoke virtual method
'android.net.IpConfiguration$IpAssignment android.net.IpConfiguration.getIpAssignment()' on a null object reference
    at com.android.tv.settings.connectivity.setup.IpSettingsState$IpSettingsFragment.onViewCreated(IpSettingsState.java:127)
```

`cmd wifi list-networks` mostra a rede salva duas vezes sob o mesmo ID de rede, como `wpa2-psk` e
`wpa3-sae` (o roteador usa o modo de transição WPA2/WPA3), e `dumpsys wifi` informa `IP assignment: DHCP`,
então a configuração em si está lá. Nenhum dos pacotes desativados aparece no trace, mas a tela não foi
testada com eles reativados, então esta sessão não prova que a falha seja independente deles. O restante da
tela Network abre normalmente. Um endereço fixo é melhor reservado no roteador.

## DNS privado

`private_dns_mode hostname` com `dns.adguard-dns.com` foi validado neste aparelho, um domínio de anúncios
conhecido resolveu para um endereço bloqueado, e o YouTube carregou a tela inicial dele (os anúncios do
próprio YouTube continuam, como o README diz).

## Não testado

Vários dias de uso, um corte de energia a frio, `tools/restore.sh`, imagem HDMI e do sintonizador, CEC,
Miracast depois das mudanças (funcionava a partir de um notebook Linux antes delas) e os outros botões do
controle além de Home, Menu e a pílula Inputs.
