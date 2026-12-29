> Tradução para o português do Brasil de [docs/devices/skyworth-8s70-e6200.md](../../devices/skyworth-8s70-e6200.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 55E6200 / 8S70_E6200 (mercado interno da China, Android 5.0.1)

Um aparelho Coocaa/Skyworth da China continental (`com.tianci.*` / `com.coocaa.*`) com Android 5.0.1,
relatado em [#4758](https://github.com/Gathin23/cleanyourtv/issues/4758). É uma nota, e não uma lista de
exemplo, pelo mesmo motivo das outras notas de Android 5 nesta pasta: `pm disable-user` é recusado para o
shell, então `tools/disable.sh` não aplica nada aqui, e o conjunto de pacotes abaixo é um que o dono envia
com `pm hide` à mão.

Todos os comandos e todas as leituras desta página são do próprio autor do relato, executados na unidade
dele. Nada foi reexecutado para esta página.

> **Aviso:** `com.tianci.ipc` precisa ficar. Oculto, várias páginas de Configurações perdem suas entradas e a
> página de Wi-Fi fica em branco; `pm unhide com.tianci.ipc` a traz de volta na hora.

## Dispositivo

| Campo | Valor |
| :--- | :--- |
| Modelo de varejo | Skyworth 55E6200 (创维 55E6200, mercado interno da China) |
| Produto / dispositivo | `8S70_E6200` / `full_sky828_8s70` |
| ABI | `arm64-v8a` |
| Android / SDK | 5.0.1 / 21 |
| Firmware | `017.007.190` |
| RAM | 1.45 GB |
| Configuração do sistema | `/system/pcfg/8S70_E6200/config/` (`bootQueue.xml`, `general_config.xml`) |

Duas notas ao lado desta são da mesma família de firmware e vale ler primeiro:
[skyworth-9r52-g6.md](skyworth-9r52-g6.md) (55G6, Android 5.1.1) para o `coocaa_guard`, as props
`persist.service.homepage.*` e o relay de acessibilidade, e
[skyworth-8r40-k5c.md](skyworth-8r40-k5c.md) (8R40_K5C, Android 8.0) para a dependência da página About na
Armadilha 3.

## Armadilha 1: `pm disable-user` é recusado, `pm hide` é a alavanca

```
$ adb shell pm disable-user --user 0 com.tianci.ad
Error: java.lang.SecurityException: Permission Denial: attempt to change component
state from pid=8138, uid=2000, package uid=1000
```

`pm disable` falha do mesmo jeito: o shell é uid 2000 e um pacote de sistema é uid 1000, e esta build 5.0.1
não deixa o shell mudar o estado de um pacote de sistema.

`pm hide <pkg>` responde `new hidden state: true` e o processo realmente para - `ps` mostrou que
`com.tianci.logcatcher` tinha sumido e continuava sumido 20 s depois - e `pm unhide` reverte. Se um pacote
oculto continua oculto depois de um reinício não foi verificado neste aparelho; o único caso em que não
continua é `com.tianci.ad`, que o firmware inicia de novo pelo nome (Armadilha 4).

`tools/disable.sh` envia apenas `pm disable-user`, e `tools/restore.sh` apenas `pm enable`, que não desfaz um
hide, então nenhum dos dois se aplica a este chassi.
[examples/ffalcon-r34a0-cn](../../../examples/ffalcon-r34a0-cn/debloat.txt) é a lista na árvore construída do
mesmo jeito, e o cabeçalho dela traz o lote de `pm hide`.

## Armadilha 2: `com.tianci.ipc` alimenta o app de Configurações

Ocultá-lo esvazia várias entradas das Configurações e deixa a página de Wi-Fi em branco, porque o app de
Configurações lê os dados dele por meio deste pacote; `pm unhide` restaura a página imediatamente.
[`examples/skyworth-8r40-k5c/debloat.txt`](../../../examples/skyworth-8r40-k5c/debloat.txt) desativa `com.tianci.ipc` naquela placa como um "IPC helper" -
não copie essa linha para um 55E6200.

## Armadilha 3: a chave ADB da página About precisa de três pacotes

`com.tianci.de`, `com.skyworthdigital.stb.dataprovider` e `com.coocaa.sky.ccapi` estão todos presentes aqui,
e o autor do relato confirma a dependência que [8R40_K5C](skyworth-8r40-k5c.md) registra para eles: oculte os
três juntos e a página About - onde esta família guarda a chave de ADB - fica em branco, o que não deixa
nenhum jeito de religar o ADB. Esta página não diz onde o 55E6200 guarda a chave, então encontre-a e abra-a
depois de cada lote antes de ocultar qualquer coisa desse grupo.

## Armadilha 4: `coocaa_guard` inicia de novo um pacote oculto da fila de boot

`/system/pcfg/8S70_E6200/config/bootQueue.xml` inicia, nesta ordem:

```
com.tianci.tv           1 s
com.tianci.system       1.2 s
com.tianci.user         0.8 s
com.tianci.de           1 s
com.tianci.ad           1 s
com.tianci.push         1.2 s
com.tianci.appstore     0.1 s
com.tianci.stbservice   2 s
com.tianci.smartscreen  2 s
```

`com.tianci.ad` é o anúncio de boot. Oculto e depois parado à força, ele voltou em menos de 5 s:
`/system/vendor/bin/coocaa_guard` o inicia pelo nome do componente, o que um estado oculto não bloqueia.
Então, neste chassi, o anúncio de boot não pode ser removido pelo shell, e ocultar um pacote dessa fila não é
um jeito confiável de mantê-lo desligado. Se o guard também reinicia as outras entradas da fila não foi
testado.

## Debloat (ocultado, processo confirmado como encerrado)

```
com.tianci.logcatcher      # log upload (/system/vendor/app/SkyDataService)
com.tianci.autoinstaller   # installs promo APKs at boot (/system/vendor/app/SkyAutoInstaller)
com.tianci.push            # push notifications (/system/vendor/app/SkyPushService)
com.coocaa.mall            # shopping portal
com.tianci.eduplatform     # education promos
com.tianci.weather         # weather
com.skyworth.tv_browser    # browser
com.coocaa.x.app.hall      # app hall (/system/vendor/app/SkyHall)
# com.tianci.ad            # left out on purpose: coocaa_guard restarts it within 5 s (Trap 4)
```

Um `pm hide` por chamada de shell, alguns de cada vez, foi como ele aplicou; a verificação dele depois de cada
lote era `adb shell ps` para o processo do pacote. Mantidos de propósito: `com.tianci.ipc` (Armadilha 2), os
três pacotes da página About (Armadilha 3) e o restante do `bootQueue.xml` - `com.tianci.tv`,
`com.tianci.system`, `com.tianci.user`, `com.tianci.de`, `com.tianci.appstore`, `com.tianci.stbservice` e
`com.tianci.smartscreen`.

## Home

`com.gathin.tvhome` declara `minSdk` 26 e `adb install` neste aparelho responde
`INSTALL_FAILED_OLDER_SDK` (API 21), então um 55E6200 é só debloat.

O autor do relato trocou a tela Início apontando `persist.service.homepage.pkg` e `.cls` para um launcher de
terceiros e diz que funcionou na unidade dele. Dois cuidados vindos dos aparelhos irmãos: no
[9R52_G6](skyworth-9r52-g6.md) essas props são reescritas a partir do pcfg somente leitura a cada boot, e no
[8R40_K5C](skyworth-8r40-k5c.md) definir `persist.service.homepage.switch 0` impediu o adbd de iniciar depois
de um reinício. Nenhum dos dois foi verificado através de um reinício em um 55E6200.

## Medido

Ele relata `MemFree` 100 MB → 199 MB depois dos hides. A mesma frase cobre três pacotes promocionais que
`com.tianci.autoinstaller` tinha puxado para `/data/app` no boot (os carimbos de data deles são o tempo zero
do sistema) e que ele removeu à mão, então o número não se deve só aos hides - e este repositório desativa e
nunca desinstala, por isso apenas os hides estão listados acima. O resumo dele conta sete pacotes ocultos
onde o bloco acima cita oito; o relato não diz qual deles ele devolveu.

## Não testado

- Se algum dos oito hides sobrevive a um reinício; só o retorno de `com.tianci.ad` foi observado, e isso foi o
  guard iniciando-o.
- Onde este chassi guarda a chave de ADB, e se a página About sobrevive a um lote de hides.
- A troca de Home via `persist.service.homepage.*` através de um reinício.
