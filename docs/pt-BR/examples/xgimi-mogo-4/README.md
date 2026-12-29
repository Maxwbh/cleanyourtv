> Tradução para o português do Brasil de [examples/xgimi-mogo-4/README.md](../../../../examples/xgimi-mogo-4/README.md). Em caso de divergência, prevalece a página em inglês.

# XGIMI MoGo 4 (projetor portátil Google TV 14)

Modelo `WK08K`, device `altai`, MediaTek, 1,8 GB de RAM, firmware `UKNV.260612.001.15630599`, unidade
francesa. As duas metades funcionam: a lista de debloat e o launcher Clean Your TV como Home.

**Testado em 24 de outubro de 2026, uma sessão de algumas horas incluindo uma reinicialização** — não os vários
dias que o [CONTRIBUTING](../../CONTRIBUTING.md) pede. Cada entrada abaixo foi aplicada e verificada na
unidade real; o que não está provado é que nada apareça depois de dias de uso.

Mesma placa do [`xgimi-mogo-3-pro`](../../../../examples/xgimi-mogo-3-pro/), uma build de firmware mais antiga, então aquela lista
se aplica de perto. Diferenças nesta unidade: `com.nbcast.wirelessscreen` (MagiCast) é substituído por
`com.xgimi.starmirror`, `com.xgimi.screensaver` e `com.google.android.videos` não estão presentes, e nada veio
desativado de fábrica (`com.google.android.youtube.tvmusic` está ativado aqui).

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 22 pacotes que foram desativados, agrupados e comentados, com o que manter e por quê |
| `config.json` | Ordem do dock, 5 colunas, sem sintonizador, os botões da engrenagem e de apps e `stock_home_redirect`; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP do projetor em `TV_HOST`.

## Ligando o ADB

Settings → System → About → aperte OK em **Build** 7 vezes, depois Developer options. Este firmware
oferece **somente "Wireless debugging"** (Depuração sem fio) — não há uma chave separada de ADB pela rede, e a
depuração USB sozinha não abre a porta 5555. Ligar a Depuração sem fio também reabre a 5555, que é o que o
`tools/tv.py` usa:

```bash
TV_HOST=<projector-ip> tools/tv.py --probe
```

O `adb` do próprio Google recebe `unauthorized` como resposta, a menos que você o pareie; o `tools/tv.py` se
autentica com a própria chave e não precisa de pareamento depois do primeiro aviso "Allow USB debugging?".

**O ADB pela rede não sobrevive a uma reinicialização aqui.** Depois de cada reinício, a Depuração sem fio fica
desligada de novo e a porta fechada. Planeje o trabalho em uma só sentada, ou conte em ter que ir até o
projetor.

## Instalação

1. **Verifique quem é dono da rede Wi-Fi em que você está de fato**, antes de confiar na mensagem de pulo do
   `disable.sh`. Ele recusa o setupwraith sempre que *alguma* rede salva pertence a ele, que nesta unidade era
   um hotspot de telefone, não a rede em uso:

   ```bash
   TV_HOST=<projector-ip> tools/tv.py "dumpsys wifi | grep -E '^(\*? ?ID: [0-9])'"
   ```

   A entrada marcada `Currently Connected: true` é a que importa. Se o `cname` dela for
   `android.uid.system`, desativar o setupwraith é seguro e `FORCE_SETUPWRAITH=1` é o override
   correto. Se for `com.google.android.tungsten.setupwraith`, esqueça a rede e conecte-se a ela de novo
   no projetor antes.

2. Rode:

```bash
TV_HOST=<projector-ip> FORCE_SETUPWRAITH=1 tools/disable.sh examples/xgimi-mogo-4/debloat.txt
TV_HOST=<projector-ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<projector-ip> tools/theme.sh examples/xgimi-mogo-4
```

`HOME_KEY_SERVICE=1` não é opcional neste projetor — veja abaixo. Passe-o em toda reinstalação;
o Android derruba o serviço a cada vez.

## O launcher original não continua desativado

`com.google.android.apps.tv.launcherx` se reativou **ao longo da reinicialização e de novo poucos
minutos depois de ser desativado durante o uso**. O `com.xgimi.xrmservice` da XGIMI faz isso nas teclas do
controle dele, como o cabeçalho do MoGo 3 Pro já observa.

Não o desative de novo após cada inicialização. O `stock_home_redirect` (em `config.json`, precisando de
`HOME_KEY_SERVICE=1`) manda a tela Início direto de volta para o novo launcher sempre que o launcherx aparece, e é
isso que de fato segura a tela inicial. Medido: com o `HomeKeyService` desvinculado, um toque em
Home caiu no launcher original do Google TV.

Desativar só a activity de tela inicial, para que o pacote pudesse continuar ativado e deixar o `xrmservice`
satisfeito, não funciona neste firmware:

```bash
pm disable --user 0 com.google.android.apps.tv.launcherx/.home.HomeActivity   # SecurityException
```

A mesma recusa do aparelho Hisense em
[`docs/devices/tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md).

## O assistente custa a repetição automática das teclas de volume

Com o `HomeKeyService` vinculado, **segurar o volume para cima ou para baixo anda um passo em vez de ir
subindo/descendo**. O serviço se vincula com `CAPABILITY_CAN_FILTER_KEY_EVENTS` (`capabilities=8` em
`dumpsys accessibility`), e este firmware então descarta as repetições de tecla — o mesmo mecanismo dos aparelhos
TCL, Xiaomi e Hisense em
[`docs/devices/tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md).

O que o teste A/B nesta unidade mostrou:

| `enabled_accessibility_services` | Segurar volume | Segurar D-pad | Toque em Home mantém o novo launcher |
| --- | --- | --- | --- |
| `com.gathin.tvhome/.HomeKeyService` | um passo por toque | repete normalmente | sim |
| `""`, com `accessibility_enabled 0` | sobe continuamente | repete normalmente | **não**, o launcher original assume |

Duas coisas diferem daquela nota. Só as teclas de **volume** perderam a repetição; uma direção do D-pad segurada
ainda repete, então a navegação na grade não é afetada. E a escolha não é a que aquela nota descreve: naqueles
aparelhos, abrir mão do assistente custa os botões da engrenagem e de apps, enquanto aqui custa o próprio
launcher, por causa do `xrmservice` acima. O dono manteve o assistente e convive com o volume passo a passo.

Para trocar, são duas gravações com `settings` em qualquer dos sentidos:

```bash
# helper off: volume ramps, the stock launcher will take Home back
tools/tv.py "settings put secure enabled_accessibility_services ''; settings put secure accessibility_enabled 0"
# helper on
tools/tv.py "settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService; settings put secure accessibility_enabled 1"
```

`am force-stop com.gathin.tvhome`, um app de limpeza e o `tools/theme.sh` derrubam todos o assistente; o
`theme.sh` o coloca de volta.

## Botões do controle

Todos estes foram verificados apertando o controle real, não injetando keycodes.

| Botão | Chega como | Precisa de |
| --- | --- | --- |
| Engrenagem / Settings | `KEYCODE_NOTIFICATION` 83 | `settings_key_keycodes`, `HOME_KEY_SERVICE=1` |
| YouTube | `KEYCODE_F4` | `app_keys` |
| Netflix | `KEYCODE_F9` | `app_keys` |
| Prime Video | `KEYCODE_F8` | `app_keys` |
| Input / Source | — | funciona sem assistente |
| Home | — | funciona; `stock_home_redirect` a mantém no novo launcher |

Os keycodes são os do MoGo 3 Pro e foram confirmados funcionando sem mudanças neste controle.

## Entradas e hardware

Só existe o HDMI 1, e ele abre por `com.google.android.tv.inputplayer` direto do menu Inputs,
então nenhum `input_action` é necessário (diferentemente do Horizon S Pro). Sem sintonizador, daí
`"live_tv_package": ""`.

Autofoco, correção trapezoidal e o controle foram conferidos à mão depois de cada lote e não foram
afetados em nenhum momento. Os pacotes da XGIMI por trás deles estão listados em "DO NOT DISABLE" no
`debloat.txt`.

## Notas sobre o `config.json`

O dock aqui é Netflix, YouTube, Prime Video e Apple TV. A unidade testada tinha um quinto app no dock
(um cliente de IPTV) que é pessoal demais para distribuir; com `columns` 5, a posição livre se preenche
sozinha a partir da grade, então o dock não fica com buraco. Reordene pelo projetor com um toque longo na pílula
Settings.
