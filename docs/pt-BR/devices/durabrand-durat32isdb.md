> Tradução para o português do Brasil de [docs/devices/durabrand-durat32isdb.md](../../devices/durabrand-durat32isdb.md). Em caso de divergência, prevalece a página em inglês.

# Durabrand DB Android TV 4K (`DURAT32ISDB`, dupont): dois relatos de donos

A lista testada para este aparelho é [`examples/durabrand-durat32isdb/`](../../../examples/durabrand-durat32isdb/debloat.txt),
da segunda unidade abaixo, usada por vários dias com troca de launcher (tela inicial). Esta nota guarda o que o
cabeçalho da lista não tem espaço para conter: o relato do primeiro dono, os pacotes que o firmware reativa e
a armadilha do menu de fábrica.

O primeiro relato veio da
[#470](https://github.com/Gathin23/cleanyourtv/issues/470): uma sessão e um dia de uso, sem
launcher instalado. Sozinho, ele **não** era uma lista testada no sentido de `examples/` — o CONTRIBUTING
pede vários dias convivendo com uma lista antes de ela ir para lá —, então os pacotes dele e as duas armadilhas
que vieram com eles foram registrados aqui primeiro.

## Identifique o firmware

| Campo | Valor relatado |
|---|---|
| Modelo comercial | Durabrand DB Android TV 4K |
| Produto | `DURAT32ISDB` |
| Dispositivo | `dupont` |
| SoC | `m7332` (placa Haier / CVTE) |
| Android / SDK | Android TV 11 / 30 |
| `ro.build.display.id` | `RTM6.230109.232` |
| Patch de segurança | 2023-08-01 |

A placa é da mesma família Haier/CVTE que
[`examples/haier-android-tv-dvb2k/`](../../../examples/haier-android-tv-dvb2k/debloat.txt) e
[`examples/haier-h32s80efx/`](../../../examples/haier-h32s80efx/debloat.txt), mas o conjunto de pacotes
é diferente: esta unidade tem um app de aviso legal da mstar, um painel de entradas da MediaTek e um launcher
de conteúdo do sistema que o firmware reinicia a cada boot. Aplique essas listas aqui somente depois de conferir cada
nome com `dumpsys package`.

## O que o dono desativou

Dez pacotes, `pm disable-user --user 0`, um dia sem nenhuma quebra relatada.

| Pacote | O que é |
|---|---|
| `fusion.android.tv.demo` | Demonstração de loja (`HRetailDisplay_2K`) |
| `com.haier.apps` | Atalhos de loja |
| `com.haier.apps.evoSmart` | Promoção de loja / parceiros |
| `com.mstar.android.tv.disclaimercustomization` | Tela de aviso legal de loja |
| `com.google.android.feedback` | Feedback do Google |
| `com.google.android.videos` | Play Filmes |
| `com.google.android.play.games` | Play Games |
| `com.google.android.youtube.tvmusic` | YouTube Music |
| `com.android.printspooler` | Impressão (não há impressora em uma TV) |
| `com.google.android.syncadapters.calendar` | Sincronização de agenda para uma conta com a qual ninguém faz login |

O dono também definiu as três escalas de animação como `0.5` e relata que a RAM livre passou de 495 MB para
550-651 MB de 1,34 GB, além de nenhuma demonstração de loja, aviso legal de loja ou promoções da Haier/Okko no boot.
Netflix, YouTube, Disney+, Max, Prime Video, Jellyfin, HDMI, CEC e transmissão (casting) ainda funcionavam no
fim dessa sessão.

## Deixados como estavam, e por quê

- `com.google.android.tvrecommendations` e `com.haier.launcher.haiermatrix` voltam a cada
  boot: `com.at.factory.factorymanager` chama `enableApp` para os dois, e o segundo é um app de sistema
  reativado durante a varredura de pacotes do boot. Desativá-los parece ter funcionado até a próxima
  reinicialização. O `tools/check.py` ([#434](https://github.com/Gathin23/cleanyourtv/pull/434)) relata esse
  desvio para uma lista — saída 1 nomeando o que uma atualização de firmware reativou, `--fix` para desativar
  de novo —, então, depois de uma atualização, execute
  `TV_HOST=<tv ip> tools/venv/bin/python -I tools/check.py examples/durabrand-durat32isdb/debloat.txt`.
  Os dois são citados no cabeçalho dessa lista, em "Comes back at every boot, so it is not listed",
  e não em uma linha dela, então nem o `check.py` nem o `--fix` mexem neles: verifique-os manualmente
  depois de uma reinicialização com
  `tools/tv.py 'pm list packages -d | grep -E "tvrecommendations|haiermatrix"'`.
- `com.haier.tv.hmagicboard` recebe as teclas de atalho do controle, e `com.cvte.tv.hkcfac` é o
  app de fábrica que também as recebe — veja a armadilha abaixo antes de mexer em qualquer um deles.
- `com.google.android.tungsten.setupwraith` é o dono de uma rede Wi-Fi salva neste firmware. Esqueça e
  reconecte essa rede antes de desativá-lo, ou a TV fica offline de vez:
  veja [a entrada sobre o Wi-Fi do setupwraith](../TROUBLESHOOTING.md).
- `*partnercustomizer` e `com.android.location.fused` foram mantidos.

## A tecla de entrada pertence ao app de TV da MediaTek, não ao `tvlauncher`

O painel por trás do botão Input do controle é fornecido por `com.mediatek.wwtv.tvcenter`, e não por
`com.google.android.tvlauncher`. Depois de uma troca de launcher, o botão Input portanto continua funcionando
mesmo com o `tvlauncher` desativado, mas o painel é a própria sobreposição do app de TV: o
`InputKeyService` do launcher de referência não é necessário, e `INPUT_KEY_SERVICE=1` não deve ser definido nesta unidade
com base em outra lista da Haier.

## O menu de produção escondido é a armadilha cara

Abrir o `com.cvte.tv.hkcfac` (um app de "produção" com um ícone de launcher que ninguém usa) define
`customer_factory_mode=true` em `/vendor/tvcertificate/fdata.ini` e
`vendor.mtk.factory.disable.input=1`. Três coisas acontecem:

- a tecla de entrada para de funcionar e o CEC é desligado;
- no próximo boot, o `factorymanager` desativa o Play Services, a Netflix, o `com.google.android.katniss`
  e o `com.google.android.apps.mediashell`, e o shell não consegue reativar esses pacotes;
- a transmissão e a loja continuam mortas até o modo de fábrica ser desligado.

A saída sem root, conforme relatado: inicie o app, envie o keycode de saída de fábrica 218 duas vezes **enquanto ele
estiver na frente**, reinicie e depois religue o CEC:

```sh
tools/tv.py 'am start -n com.cvte.tv.hkcfac/.MainActivity'
tools/tv.py 'input keyevent 218; input keyevent 218'
tools/tv.py --reboot               # returns once ADB accepts it; wait for the TV to come back
tools/tv.py 'settings put global hdmi_control_enabled 1'
```

O keycode de saída só funciona com o app em primeiro plano, então os dois eventos de tecla não podem ser enviados
antes de ele ter sido desenhado. A mesma armadilha em texto corrido, junto às outras entradas de "comandos que quebram coisas",
está em [TROUBLESHOOTING.md](../TROUBLESHOOTING.md).

## Escopo da validação

- Um dia de uso, um dono, sem teste prolongado de vários dias e sem rodada de reinicializações além da saída do modo de fábrica.
- Nenhum launcher personalizado foi instalado: o Projectivy funcionou, e o dono voltou ao launcher original por
  preferência. A passagem da tela inicial, os assistentes de entrada/Início do launcher e o `restore.sh` não foram exercitados
  nesta unidade.
- A lista de pacotes é a do dono, reproduzida aqui como relatada; ela não foi relida da TV pelo
  autor desta nota, e nenhuma captura de tela do `dumpsys package` a acompanhou.
- Os números de RAM são do dono, medidos antes e depois em uma única sessão.

## Uma segunda unidade, com troca de launcher

O aparelho de um segundo dono, com o mesmo produto, dispositivo, placa, firmware e patch de segurança acima, lidos
da TV com `getprop`. Ele acrescenta o que o primeiro relato não podia cobrir: a passagem da tela inicial, as
reinicializações depois dela e um terceiro pacote que o firmware reativa. A lista dele, após quatro dias de uso,
é [`examples/durabrand-durat32isdb/`](../../../examples/durabrand-durat32isdb/debloat.txt).

Desativados com `tools/disable.ps1` em cinco lotes pequenos, cada um conferido com `dumpsys package` primeiro,
e depois uma reinicialização:

- os nove do primeiro relato, exceto o aviso legal de loja: `fusion.android.tv.demo`,
  `com.haier.apps`, `com.haier.apps.evoSmart`, `com.google.android.feedback`,
  `com.google.android.videos`, `com.google.android.play.games`,
  `com.google.android.youtube.tvmusic`, `com.android.printspooler` e
  `com.google.android.syncadapters.calendar`;
- `com.haier.tvhousekeeper`, o limpador "TV Assistant" da Haier (`/product/app/TV_Assistant`), que
  as listas da Haier em `examples/` também desativam;
- `com.google.android.tvlauncher`, na passagem da tela inicial abaixo.

`com.mstar.android.tv.disclaimercustomization` não estava nos lotes desta unidade e continua ativado;
nada aqui diz se ele é necessário. Dois apps instalados em `/data/app`, e não embarcados no
firmware, também foram desativados e não fazem parte desta nota.

O que aconteceu:

- `com.google.android.katniss` (o Assistente) foi desativado e estava ativado de novo no boot seguinte,
  como o `tvrecommendations` e o `haiermatrix` acima. A causa não foi rastreada nesta unidade; desativá-lo
  de novo só dura até a próxima reinicialização, então ele foi deixado ativado.
- A passagem da tela inicial exigiu desativar a tela inicial original: com o launcher de referência com a
  função HOME, o botão Início ainda abria o `com.google.android.tvlauncher` até ele ser desativado, que é
  o que o `launcher/build-and-install.sh` faz por padrão. Após uma reinicialização, a tela inicial voltou para o novo
  launcher, e continua lá desde então. O launcher neste aparelho é um fork do deste repositório (a
  linha [CleanYourTV Editorial](../SHOWCASE.md)), com o mesmo pacote e a mesma passagem da tela inicial.
- O botão Input continuou abrindo o painel da MediaTek depois da troca, como descrito acima.
- Reinstalar apenas o `base.apk` de um app distribuído como quatro APKs divididos (split) falhou com
  `INSTALL_FAILED_VERIFICATION_FAILURE`; instalar os quatro juntos com `adb install-multiple`
  funcionou com o Play Protect ainda ativado. A falha foi a instalação incompleta, não um bloqueio à
  instalação de apps pelo ADB.
- `com.google.android.tungsten.setupwraith`, `com.haier.tv.hmagicboard` e `com.cvte.tv.hkcfac`
  foram deixados como estavam e os menus de fábrica nunca foram abertos.

Escopo da validação desta unidade: um dono, quatro dias, duas reinicializações (uma após a
limpeza, uma após o launcher). O dono confirmou a reprodução no YouTube, no Stremio e em um app de IPTV,
e as teclas Início, Voltar e de volume do controle depois da troca. HDMI-CEC, uma sessão real
do Chromecast e uma atualização de firmware não foram testados.
