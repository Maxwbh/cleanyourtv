> Tradução para o português do Brasil de [examples/sber-salute-tv-at30a6/README.md](../../../../examples/sber-salute-tv-at30a6/README.md). Em caso de divergência, prevalece a página em inglês.

# Sber Salute TV 43" (StarOS no Android 13)

Placa CVTE `TP.T962D4.PC756` (Amlogic T962D4, plataforma `t5w`, Mali-G31), 2 GB de RAM, eMMC de 8 GB com uma
partição de dados de 3 GB, painel `LE43VA_V430DJ1_Q01`, codinome `at30a6`, `ro.cvte.customer=SBER`. Firmware
StarOS 1.101.84-B28350 sobre Android 13, build `TP1A.220905.004.A2` de 15 de fevereiro de 2026. Sem serviços do
Google.

As duas metades funcionam: a lista de debloat e o launcher do Clean Your TV como Home. Testado de 19 a 23 de
outubro de 2026: os apps de conteúdo e o compartilhamento de tela desde o dia 19, o resto da lista desde o dia
21, com vários reinícios. Os passos foram feitos à mão via `adb`, com os mesmos comandos que os scripts abaixo
executam.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 26 pacotes a desativar, agrupados e comentados; os dois pacotes de atualização de firmware que a unidade testada também desativou ficam como comentários |
| `config.json` | Apps ocultos, sem item de TV ao vivo, a biblioteca de apps ligada, nomes em russo para três apps da Sber; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP da TV em `TV_HOST`.

## Ligando o ADB

As opções do desenvolvedor são bloqueadas: apertar OK sete vezes no número da versão não faz nada.

A Sber documenta a própria chave ([Подключаем ADB](https://developers.sber.ru/docs/ru/va/native/testing/adb)):
faça login no Studio em developers.sber.ru com o mesmo Sber ID da TV, abra Settings → Service settings →
SmartApp → My devices, adicione a TV pelo número de série que aparece em About e ligue o ADB. A seção SmartApp
só aparece quando o espaço pessoal tem um projeto SmartApp, então crie um vazio primeiro. Nesta unidade a chave
ligou, mas a porta 5555 continuou fechada em vários reinícios e nenhum aviso apareceu na TV.

O que funcionou foi o menu de fábrica da CVTE, que tem sua própria chave de ADB:

1. Instale o atalho `FactoryMenu` (`com.stb.factorymenu` 1.2, 16 KB) da
   [publicação no 4PDA](https://4pda.to/forum/index.php?showtopic=1042253&view=findpost&p=114157954) que o
   tópico do CV9632 cita em "Сервисное меню / Меню разработчика / Активация ADB". O StarOS instala APKs de um
   pen drive pelo gerenciador de arquivos, ou de um envio seu em apps.sber.ru/my. O atalho apenas abre o menu
   de fábrica do próprio firmware (`com.cvte.fac.menu`, através do `TvMenuWindowManagerService` dele com o
   comando `factory_menu`); ele não tem permissões.
2. Abra-o, vá em **Debug** e ligue **ADB Enable**. A porta 5555 abriu em segundos; aceite "Allow USB
   debugging?" com "Always allow".
3. Deixe todo o resto desse menu em paz: ele também tem configurações de painel, imagem e ferramentas de teste
   (`/system/etc/menu_config_xml/fac_menu_tree.xml` as lista).

Depois disso, `adb_enabled=1`, `persist.sys.usb.config=adb` e `service.adb.tcp.port=5555`, então o ADB escuta
no Wi-Fi. A porta TCP não é persistente; para mantê-la entre reinícios enquanto você trabalha:

```bash
TV_HOST=<tv-ip> tools/tv.py 'setprop persist.adb.tcp.port 5555'
```

Limpe com `setprop persist.adb.tcp.port ""` e desligue a depuração quando terminar.

O menu de fábrica em placas CVTE é arriscado ([Solução de problemas](../../TROUBLESHOOTING.md), a tecla
Input e o CEC). Nesta unidade, depois de ter sido aberto para ligar o ADB, `sys.factorymenu` continuou não
definido, `hdmi_control_enabled` continuou 1 e o HDMI e o controle seguiram funcionando. Não abra os outros
apps `com.cvte.*`.

## Instale

```bash
TV_HOST=<tv-ip> tools/disable.sh examples/sber-salute-tv-at30a6/debloat.txt
TV_HOST=<tv-ip> STOCK_LAUNCHER=ru.sberdevices.starlauncher launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/sber-salute-tv-at30a6
TV_HOST=<tv-ip> tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'
```

A última linha importa: enquanto `screensaver_default_component` apontava para a proteção de tela da Sber, o
StarOS reativou `ru.sberdevices.starscreensaver` no boot uma vez. Com o relógio do launcher como proteção de
tela, ele continuou desativado.

Desativar não libera o espaço que um app de sistema atualizado ocupa em `/data`: só a atualização do Zvuk tem
cerca de 100 MB, e a proteção de tela guarda cerca de 220 MB de imagens em cache. Na unidade testada, a lista,
com essas atualizações removidas e os dados da proteção de tela limpos, levou o espaço livre em `/data` de
406 MB para 968 MB.

## "Rotação" de apps: por que apps somem sozinhos

O StarOS desinstala ("rotaciona") apps, mantendo o card deles, sempre que o espaço livre em `/data` cai abaixo
de um limite. A verificação roda a cada 10 minutos:

```
SPS/SmartApp.SmartAppWidgetManagerV2: availableSpace 407 Mb more then freeSpaceLimit = 355 Mb
```

O limite é o limiar de pouco armazenamento do Android (`sys_storage_threshold_percentage`, 5 % por padrão) mais
200 MB da configuração remota da Sber, 355 MB nesta partição. Na unidade testada, três apps instalados por
sideload já tinham sido rotacionados antes do debloat. Baixar a parte do Android para 1 % leva o limite a
231 MB após o próximo reinício (a linha `SystemLimits` no logcat mostra isso):

```bash
TV_HOST=<tv-ip> tools/tv.py 'settings put global sys_storage_threshold_percentage 1'
```

Desfaça com `settings delete global sys_storage_threshold_percentage`.

## O serviço da plataforma Sber

`ru.sberdevices.services` roda com o uid de sistema. Ele contém o assistente de voz Salute (`AssistantService`
e o processo `:assistant_bar`), o login do Sber ID, a rotação acima e a reinstalação dos apps "obrigatórios" da
Sber. Ele não pode ser desmontado pelo ADB:

- `pm disable-user` no pacote é desfeito em um segundo por `ru.sberdevices.services.core`
  (`SPS_CORE/WatchdogManagerImpl`), e os processos voltam na hora.
- Desativar componentes isolados é recusado ao shell no Android 13:
  `Shell cannot change component state for ComponentInfo{ru.sberdevices.services/...}`.

Por isso ele fica, e com ele o assistente de voz, que continua funcionando com tudo da lista desativado. O
controle é um dispositivo HID Bluetooth LE; o microfone dele aparece para o Android como
`AUDIO_DEVICE_IN_BUILTIN_MIC` chamado `RC In`.

## Notas sobre o launcher

- **Entradas** funciona sem configuração extra: `ru.sberdevices.tvinputs` trata `VIEW` em URIs passthrough
  `content://android.media.tv`, então a pílula lista HDMI1, HDMI2, HDMI3 e AV1 e troca para elas. A TV ao vivo
  da Sber não tem item leanback, então `live_tv_package` fica vazio.
- **Configurações** abre o painel lateral de configurações do Android TV (rede, imagem, som, controles).
- Os apps da própria Sber não têm item leanback. A biblioteca de apps que o `config.json` liga é onde
  adicionar a antiga tela inicial da Sber ("Салют ТВ") ou o catálogo de apps se você os mantiver ativados.
- A tela Início continua com o launcher entre reinícios. A tecla Início do controle também vai para ele.

## Desfaça tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/sber-salute-tv-at30a6/debloat.txt ru.sberdevices.starlauncher
TV_HOST=<tv-ip> tools/tv.py 'settings delete global sys_storage_threshold_percentage'
TV_HOST=<tv-ip> tools/tv.py 'settings delete secure screensaver_components'
```

Atualizações removidas de apps de sistema voltam pelo catálogo de apps da Sber. O launcher continua instalado,
mas deixa de ser a Home.

## O que fica

O serviço da plataforma e o assistente (acima), `ru.sberdevices.tvinputs` (reprodução de HDMI e AV),
`ru.sberdevices.app.starkeyboard` (o único teclado), `ru.sberdevices.webview` (o provedor de WebView), as duas
system UIs, `SberDevicesServiceSystem`, o provedor de localização, o app de configuração, as configurações da
Sber, os overlays e recursos, todos os pacotes `com.droidlogic.*` (sintonizador, HDMI, imagem) e todos os
pacotes `com.cvte.*` (API de TV, central de mídia, apps de fábrica).
