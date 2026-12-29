> Tradução para o português do Brasil de [examples/acer-ar3-r3/README.md](../../../../examples/acer-ar3-r3/README.md). Em caso de divergência, prevalece a página em inglês.

# Acer R3 (Android TV 14): debloat feito, com o launcher no botão Home

Aparelho SCBC `R3`, Realtek `rtd2841a` (placa `rt2841a`), Android TV 14 / SDK 34, build `UKR1.251116`,
incremental `1236`, Índia. Feito por ADB de rede, com uma captura de tela antes e depois do lote de
debloat, depois da passagem para o launcher e de um boot a frio.

Android TV puro, não Google TV: `com.google.android.tungsten.setupwraith` não está instalado nesta
unidade, então não há a armadilha de passagem de Home/Wi-Fi do assistente de configuração (diferente da nota do Google TV R4G em
[`docs/devices/acer-r4g.md`](../../devices/acer-r4g.md)). É a mesma família de plataforma SCBC/Realtek de
[`acer-ar55ar2851udpro/`](../../../../examples/acer-ar55ar2851udpro/) e
[`docs/devices/acer-ar55ar2851udfl.md`](../../devices/acer-ar55ar2851udfl.md) (Realtek `rtd2851m`
lá, `rtd2841a` aqui).

## Conexão

```bash
export TV_HOST=<tv ip>
```

## Debloat

```bash
TV_HOST=<tv ip> tools/disable.sh examples/acer-ar3-r3/debloat.txt
```

(Windows: `tools\disable.ps1 -TvHost <tv ip> examples\acer-ar3-r3\debloat.txt`.) 26 pacotes desativados por padrão, nenhum
desinstalado. O cabeçalho de [`debloat.txt`](../../../../examples/acer-ar3-r3/debloat.txt) diz o que é cada grupo, o que é mantido de
propósito e uma particularidade do firmware com o botão do YouTube no controle (abaixo). Netflix, Prime Video,
YouTube, YouTube Music e Play Games ficam comentados por padrão (escolha pessoal: neste aparelho eles
estão desligados; descomente os que você usa).

Aplicado e verificado em uma unidade, em um lote com uma captura de tela antes e depois, e depois um boot a frio
(cabo de energia retirado): o Início, a listagem HDMI1/HDMI2/AV do menu Inputs (`cmd package query-activities`)
e a dock continuaram funcionando. Todos os pacotes recém-desativados continuavam desativados
(`pm list packages -d`) depois do reinício, confirmando que essa variante do Android TV não reativa
pacotes no boot como a nota do Google TV R4G descreve para uma plataforma relacionada.

## Launcher

`cmd package set-home-activity` funcionou direto aqui (não foi preciso o fallback `stock_home_redirect` /
`HomeKeyService`, diferente da unidade `acer-ar55ar2851udpro`): o launcher original
`com.google.android.tvlauncher` é desativado como parte da passagem e o Início resolve direto para
`com.gathin.tvhome/.MainActivity`, confirmado com `dumpsys activity activities | grep mFocusedApp`
e de novo depois de um boot a frio.

```bash
HOME_KEY_SERVICE=1 launcher/build-and-install.sh
```

(Windows: `launcher\build-and-install.ps1 -TvHost <tv ip> -HomeKeyService`.) O `HomeKeyService` é mantido
ligado para o fallback de pressionamento longo do botão Início e para os ganchos de mapeamento das teclas Settings/Input, embora nenhum
redirecionamento ou remapeamento de teclas seja de fato usado nesta unidade.

[`config.json`](../../../../examples/acer-ar3-r3/config.json) enviado com `tools/theme.sh examples/acer-ar3-r3`: o app Live TV para
o menu Inputs (HDMI1, HDMI2, AV e Live TV são todos listados e trocam corretamente) e `tile_menu` ligado, para que
manter OK pressionado em um bloco ofereça Move / Replace with another app / App info em vez de ir direto para
a página App info do Android. A dock em si (quais apps, quantas colunas) é escolha pessoal e não
faz parte desta lista; defina `dock_apps` e `columns` a seu gosto no seu próprio tema ou em uma recompilação do `config.xml`.

### Rampa de volume com o HomeKeyService vinculado

Com o `HomeKeyService` ativado no `key_filter` padrão (true), manter Volume Up ou Down pressionado no
controle real avança um passo em vez de subir em rampa. Essa é a troca documentada em
[`docs/TROUBLESHOOTING.md`](../../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir):
quando qualquer serviço de acessibilidade pede a filtragem de teclas, o pipeline de entrada deste firmware descarta a
repetição automática antes que qualquer app a veja. Como esta unidade não usa `settings_key_keycodes`/`scancodes`,
`input_key_keycodes` nem `app_keys` que precisariam do filtro, o `config.json` define `"key_filter":
false`: o `HomeKeyService` continua vinculado (para o fallback de pressionamento longo e qualquer mapeamento de tecla futuro), mas
para de filtrar, e a rampa volta. Confirmado no controle real: manter Volume Up/Down pressionado sobe o volume
normalmente, e o Move do `tile_menu` continua funcionando (mantenha OK pressionado, as setas levam o bloco, Voltar o solta).

### Complemento Bluetooth Connect (opcional, escolha pessoal)

O launcher não tem uma pílula de Bluetooth embutida. Na unidade testada, o complemento
[Bluetooth Connect](../../addons/bluetooth-connect/README.md) (`com.gathin.btconnect`) foi instalado
como uma conveniência pessoal, puramente por escolha do próprio proprietário, e não faz parte dos passos de debloat ou de launcher
acima: ele lista os alto-falantes pareados com o estado de conexão, e OK conecta ou desconecta.
Pule esta seção inteira se você não precisa dele; nada mais nesta lista nem no `config.json`
depende dele. Verificado na unidade testada: abrir o bloco mostra o alto-falante pareado com uma linha
Connect funcionando.

```bash
TV_HOST=<tv ip> addons/bluetooth-connect/install.sh
```

(No Windows, sem um shell POSIX: compile com o `gradlew` do próprio `addons/bluetooth-connect`, depois
envie o APK com `tools/b64push.py`, instale com `pm install -r` via `tools/tv.py` e conceda
`BLUETOOTH_CONNECT` com `pm grant com.gathin.btconnect android.permission.BLUETOOTH_CONNECT`.)

### Botão do YouTube no controle: nível de hardware, não pode ser remapeado

O botão dedicado do YouTube no controle envia o keycode 2030, interceptado abaixo da camada de entrada do Android pelo
serviço de sistema persistente `com.realtek.keyinterceptserver`, que inicia
`com.google.android.youtube.tv` por um nome de pacote fixo no próprio código compilado
(`RtkKeyInterceptService.java`). A própria linha de log do `RtkInput` ("`ap decide result is 1`") mostra que o
driver do fabricante já tomou e tratou a tecla antes que o despacho normal do Android, quanto mais um
serviço de acessibilidade, chegue a vê-la, então o remapeamento `app_keys`/`InputKeyService` do launcher não consegue
alcançá-la de forma alguma. Se você descomentar a linha do YouTube em `debloat.txt` para desativar o app, cada toque
nesse botão lança `ActivityNotFoundException` dentro daquele processo persistente, que o Android
reinicia no lugar: inofensivo, mas o botão não faz nada, e o `logcat` mostra um crash/reinício a cada
toque. De qualquer forma, ele não pode ser remapeado para um app diferente (como o SmartTube) neste firmware. Mesma
limitação da lista irmã `examples/acer-ar55ar2851udpro`.

## Controle remoto

Teclas padrão do controle do Android TV: Home, Voltar, volume (sobe em rampa corretamente com `key_filter` desligado, veja
acima), Settings e Input funcionam com o novo launcher. O menu Inputs abriu e listou
HDMI1/HDMI2/AV/Live TV corretamente no controle real; a pílula Configurações abre as Configurações da TV. O menu de
bloco ao manter OK pressionado (Move/Replace/App info) está confirmado funcionando no controle real.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/acer-ar3-r3/debloat.txt
TV_HOST=<tv ip> tools/theme.sh --reset
```

Desinstale o launcher (`pm uninstall com.gathin.tvhome`) para devolver o botão Início ao launcher
original (primeiro `pm enable --user 0 com.google.android.tvlauncher`, já que ele foi desativado como parte da
passagem). Se você instalou o complemento opcional Bluetooth Connect, `pm uninstall
com.gathin.btconnect` também o remove; ele não tem relação com o resto do desfazer.
