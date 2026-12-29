> Tradução para o português do Brasil de [docs/devices/haier-m638-mooka-ud-yunos44.md](../../devices/haier-m638-mooka-ud-yunos44.md). Em caso de divergência, prevalece a página em inglês.

# Haier (M638_MOOKA_UD): nota sobre o estado observado de um YunOS 4.4

Nota sobre o estado observado de um aparelho Haier MOOKA que roda o YunOS da Alibaba sobre o Android 4.4. Isto  
**não** é um `debloat.txt` e a unidade não é candidata a `examples/`: `pm disable-user`,  
`pm disable` e `pm block` são todos engolidos silenciosamente pelo framework neste firmware, então o  
conjunto de ferramentas do projeto, que só desativa (`tools/disable.sh`, `disable.ps1`, `check.py --fix`), não faz nada em  
nenhum pacote. A nota existe para o propósito mais restrito que o mantenedor pediu na discussão da  
issue: registrar ao que este firmware responde e ao que não responde, para que o próximo dono de um YunOS não  
passe uma noite redescobrindo isso.

A parte de debloat desta unidade é, na prática, inalcançável pelo shell no YunOS 4.4. A parte do launcher (tela inicial)  
é inalcançável pelo mesmo motivo que o `PROMPT.md` já explica para aparelhos abaixo do `minSdk 26`:  
este firmware é API 19. Portanto, as duas partes do projeto não se aplicam a este aparelho, e a  
orientação prática é usar as opções de privacidade da própria TV mais o bloqueio de DNS no roteador, como o  
`PROMPT.md` já indica para aparelhos Fire OS 5 com o mesmo modo de falha do `pm disable-user`.

## Identifique o firmware

| Campo                      | Valor                                              |
| -------------------------- | -------------------------------------------------- |
| Nome comercial             | Haier MOOKA U55A5M (55 polegadas)                  |
| `ro.product.model`         | `M638_MOOKA_UD`                                    |
| `ro.product.device`        | `M638_MOOKA_UD`                                    |
| `ro.product.manufacturer`  | `Haier`                                            |
| Família de SoC             | MStar MST6A638 (não é MediaTek/CVTE)               |
| Android / SDK              | 4.4.4 / 19                                         |
| `ro.build.version.release` | `4.4.4-R-20200803.1840`                            |
| `ro.build.display.id`      | `KTU84P test-keys`                                 |
| Firmware                   | `L_MST6A638_MOOKA_U55A5M1P1` (compilado em 2020-08-03) |
| `ro.adb.secure`            | `0`                                                |
| `ro.debuggable`            | `0`                                                |
| ADB pela rede              | porta 5555 aberta; sem Depuração sem fio           |

O `MBOOT` do firmware é `TVOS-3.a.12` (22 jun. 2016). A camada Android é o YunOS, o fork da  
Alibaba — um Android 4.4 profundamente personalizado usado em TVs do mercado chinês, não um  
Android TV ou Google TV certificado pelo Google.

## Unidades relacionadas no repositório

- [`examples/haier-android-tv-dvb2k/`](../../../examples/haier-android-tv-dvb2k/debloat.txt) —  
  HaierATV**T56**DVB, Android TV 11, MediaTek/CVTE `broadway`.
- [`examples/haier-h32s80efx/`](../../../examples/haier-h32s80efx/debloat.txt) — HRT56EU, Google TV  
  14, CVTE `deto`.
- [`examples/haier-hr9216eu/`](../../../examples/haier-hr9216eu/debloat.txt) — MatrixTV GE, Google  
  TV 14.
- [`docs/devices/haier-haieratvt32dvb.md`](haier-haieratvt32dvb.md) — Haier/CVTE `dupont` no  
  Google TV 14.
- [`docs/devices/haier-hra962x2-ali6g-cn.md`](haier-hra962x2-ali6g-cn.md) — Ali6G, mercado chinês.

Os cinco são aparelhos CVTE/MediaTek com Google TV ou Android TV. Nenhum deles é YunOS, então a sobreposição  
de pacotes com esta unidade é parcial — aplique qualquer uma dessas listas somente depois de conferir cada nome com  
`dumpsys package` na unidade específica, e não presuma que a parte de desativação funciona no YunOS.

## Pilha da tela inicial

`dumpsys activity activities` mostra o primeiro plano nesta unidade como  
`com.youku.taitan.tv/com.youku.tv.home.activity.HomeActivity` — o Youku Tatong, o provedor da tela  
inicial do YunOS neste aparelho. `dumpsys package` informa exatamente um candidato  
`android.intent.category.HOME`:

```
android.intent.action.MAIN:
    com.yunos.tv.provision/.DefaultActivity filter 42a37090
      Action: "android.intent.action.MAIN"
      Category: "android.intent.category.HOME"
      Category: "android.intent.category.DEFAULT"
      mPriority=1, mHasPartialTypes=false
```

Portanto, a pilha da tela inicial do YunOS neste build é `com.yunos.tv.provision/.DefaultActivity` como fallback  
de HOME (prioridade 1), que depois passa o primeiro plano para o Youku Tatong. O próprio Youku Tatong  
declara apenas `android.intent.category.DEFAULT`, e não HOME. Desativar o `provision` é a mesma  
classe de risco que desativar o `setupwraith` no Google TV (um fallback de HOME que é dono de algo  
essencial), e neste firmware o `pm disable-user` não funciona nele de qualquer forma.

## O que o YunOS 4.4 recusa silenciosamente

`pm`, `pm disable`, `pm disable-user --user 0` e `pm block` retornam saída 0, não imprimem nada  
e deixam o estado `enabled` do pacote inalterado. Confirmado tanto em um pacote de sistema quanto em um  
pacote de terceiros em `/data/app`:

```
$ pm disable-user --user 0 com.yunos.advert.service
(no output; exit 0)

$ pm disable com.yunos.advert.service
(no output; exit 0)

$ pm block com.yunos.advert.service
(no output; exit 0)

$ dumpsys package com.yunos.advert.service | grep "User 0:"
    User 0:  installed=true blocked=false stopped=false notLaunched=false enabled=1
```

O mesmo sem efeito em `com.cibn.tv` (um pacote de terceiros em `/data/app`, CIBN):

```
$ pm disable-user --user 0 com.cibn.tv
(no output)

$ dumpsys package com.cibn.tv | grep "User 0:"
    User 0:  installed=true blocked=false stopped=false notLaunched=false enabled=1
```

`pm hide` não existe no `pm` deste firmware (o Android 4.4 é anterior a ele). A ajuda completa do `pm`  
imprime a lista padrão de subcomandos do 4.4 (`disable`, `disable-user`, `disable-until-used`,  
`block`, `unblock`, `enable` etc.), e o lançador `/system/bin/pm` é o original:

```
$ cat /system/bin/pm
base=/system
export CLASSPATH=$base/framework/pm.jar
exec app_process $base/bin com.android.commands.pm.Pm "$@"
```

Portanto, o YunOS modifica `PackageManagerService.setEnabledSetting` (e o equivalente do `block`) para  
descartar silenciosamente chamadas originadas no shell. É o mesmo modo de falha que o `PROMPT.md` descreve para o  
Fire OS 5, mas em todos os pacotes — não só nos de sistema, e incluindo pacotes de terceiros em  
`/data/app`.

A identidade do shell é `uid=2000(shell)`. Não há binário `su`, e `adb root` é rejeitado  
porque `ro.debuggable=0`, então não há caminho de escalonamento neste firmware. Um pacote  
(`com.yunos.tv.remoteassistant`) veio de fábrica no estado `enabled=2` (DISABLED), então  
*alguma coisa* no sistema consegue definir essa flag — só não o shell, o que é consistente com uma  
proteção na camada do PMS, e não com um problema de permissão em tempo de execução.

## Ao que o YunOS 4.4 responde

`pm uninstall -k` em pacotes de terceiros em `/data/app` **funciona** — o YunOS modifica  
`setEnabledSetting`, mas não `deletePackageAsUser` para o shell em pacotes de aplicativos de dados. `pm clear`  
em pacotes de telemetria também funciona. Os dois estão intencionalmente fora do escopo deste repositório: a  
posição do mantenedor é apenas desativar, e `pm uninstall -k` não é adicionado ao conjunto de ferramentas. O  
objetivo de registrá-los aqui é para que o próximo dono de um YunOS saiba ao que o sistema responde e ao que não,  
sem precisar passar uma noite redescobrindo.

A alternativa em um aparelho onde a parte de desativação é inalcançável é a que o `PROMPT.md` já  
indica para o Fire OS 5 com a mesma falha do `pm disable-user`: as opções de privacidade da própria TV nas  
Configurações, mais o bloqueio de DNS dos domínios de anúncios/telemetria no roteador. O YunOS 4.4 é anterior ao DNS privado  
do Android 9, então a filtragem de DNS precisa acontecer antes da TV, na rede, e não nela.

## Filesync do adbd quebrado

O módulo de filesync do adbd desta unidade também está quebrado. `tools/tv.py --pull /data/app/<pkg>-N.apk  
local.apk` retorna `No such file or directory` mesmo que o `pm path` informe o caminho e  
`cat /data/app/<pkg>-N.apk > /dev/null` funcione pelo shell. O próprio `ls /data/app` dá  
`Permission denied` (opendir), mas `cat` em um caminho conhecido funciona. `tools/b64push.py` e qualquer  
ferramenta baseada em filesync vão bater na mesma parede neste firmware.

Uma saída que funciona é shell + `busybox base64` (o `busybox` está neste firmware), em blocos com  
`dd` e verificado com `busybox md5sum`. O formato é este, caso um futuro `tools/pull.py`  
o generalize:

```python
# pull an APK from a set whose adbd filesync is broken, via shell + busybox base64
import base64, hashlib
path = run(dev, f"pm path {pkg}").split("package:", 1)[1].strip()
size = int(run(dev, f"busybox stat -c %s '{path}'"))
md5_remote = run(dev, f"busybox md5sum '{path}'").split()[0]
chunk = 4 * 1024 * 1024
h = hashlib.md5()
with open(out, "wb") as f:
    for skip in range(0, size, chunk):
        b64 = run(dev, f"dd if='{path}' bs={chunk} skip={skip//chunk} count=1 2>/dev/null | busybox base64")
        data = base64.b64decode("".join(b64.split()))
        f.write(data); h.update(data)
assert h.hexdigest() == md5_remote
```

Isso puxou cinco APKs de 18–34 MB na unidade a partir da qual esta nota foi escrita, com o MD5 batendo em  
todos. Vale um parágrafo em `TROUBLESHOOTING.md` se um futuro `tools/pull.py` for adicionado; não foi  
incluído nesta nota porque o mantenedor pediu um registro em docs/devices/, não uma ferramenta.

## Armadilha do menu de fábrica

A unidade expõe um menu de fábrica da Haier acessado pela sequência padrão Configurações → Sobre → Número da  
versão. A entrada `ADB 调试开关` ("chave de depuração ADB") do menu é o único controle de ADB pela rede  
neste firmware; não há entrada Developer options (Opções do desenvolvedor) → Depuração de rede ou Depuração sem fio.  
O mesmo menu contém as entradas `工厂初始化` ("inicialização de fábrica"), `EEP初始化` ("inicialização da EEP"), `整机工厂`  
("fábrica do aparelho inteiro"), `OPC调整`, `设置屏参配置` e `设置 MAC 地址`, que são a  
mesma classe de armadilha sobre a qual o `PROMPT.md` alerta para `com.cvte.tv.hkcfac` e `com.at.factory.*` em  
placas CVTE: abri-las pode ativar flags de modo de fábrica que desativam Input, CEC, Play Services ou  
o sintonizador. Não entre nelas neste aparelho; a chave do ADB é a única entrada segura para  
ativar/desativar.

O pacote por trás do menu de fábrica nesta unidade é `mstar.factorymenu.ui` (na lista de  
pacotes). Ele não foi iniciado durante esta nota. `com.yunos.engineermode` também está presente e também  
não foi iniciado.

## Escopo da validação

- Uma unidade, uma sondagem, em 2026-10-26, via ADB na rede local. Nenhuma rodada de reinicializações foi feita; o  
  comportamento de "a reinicialização reativa alguns pacotes" que o `PROMPT.md` descreve para o TCL Android 9 não foi  
  testado, já que, neste firmware, a parte de desativação não tem efeito para começar.
- O estado desativado de fábrica do `com.yunos.tv.remoteassistant` é relatado como veio; se  
  foi definido na fábrica ou por um dono anterior não pôde ser distinguido em um aparelho de segunda mão.
- Os cinco pacotes de terceiros desinstalados durante a sondagem tiveram backup em APKs locais com  
  o contorno busybox-base64 acima antes da desinstalação; nenhum pacote de sistema foi modificado ou  
  removido. `pm clear` foi executado em quatro pacotes de telemetria (`com.haier.activeuser`,  
  `com.yunos.tv.probe`, `com.alira.info`, `com.haier.yushuo`); os dados acumulados deles foram  
  apagados, mas os próprios pacotes continuam instalados e ativados.


- A modificação do PMS pelo YunOS é inferida pelo comportamento (saída 0 silenciosa + estado `enabled` inalterado em  
  todas as variantes de desativação), não pela leitura do código-fonte do framework; o mecanismo exato dentro do  
  `PackageManagerService` não foi confirmado.
- O ADB pela rede neste firmware é `ro.adb.secure=0`, o que significa que a porta 5555 dá um shell a qualquer  
  dispositivo na rede local sem o aviso "Allow". A chave do ADB no menu de fábrica é a única  
  forma de fechá-la; `tools/adb-closed.py <tv ip>` verifica se a porta passa a recusar depois.
