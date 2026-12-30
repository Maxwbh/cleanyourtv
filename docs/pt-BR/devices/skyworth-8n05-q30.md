> Tradução para o português do Brasil de [docs/devices/skyworth-8n05-q30.md](../../devices/skyworth-8n05-q30.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 8N05 Q30 / 65Q30 (Coocaa CCOS, Android 8.0): a tela Início não pode ser substituída, e um debloat não sobrevive a um reinício

Da sessão de @linzhijie30618 na [#2337](https://github.com/Gathin23/cleanyourtv/issues/2337) em 2026-11-04. O dono
pediu que o aparelho fosse colocado de volta como estava, e o relato não nomeava nenhum pacote na época, então esta
página é um registro do que o firmware faz. Os 18 pacotes chegaram em 2026-11-26 e são distribuídos como
[`examples/skyworth-8n05-q30/`](../../../examples/skyworth-8n05-q30/), com a ressalva do reinício abaixo escrita no
cabeçalho dessa lista e no README dela.

## Dispositivo

| Campo | Valor |
| :--- | :--- |
| Modelo de varejo | Skyworth 8N05 Q30, vendida como 65Q30 |
| `ro.product.model` / dispositivo | `8N05_Q30` / `nt72671_a32`, fabricante Skyworth |
| SoC | Novatek NT72671, 2 GB de RAM |
| Android / SDK | 8.0.0 / 26 |
| Build | `Skyworth/sky8N05/nt72671_a32:8.0.0/OPR6.170623.012/022.007.270:user/dev-keys` |
| Firmware | Coocaa CCOS (`com.tianci.*`, `com.coocaa.*`), sem Google Play services |
| Home original | `com.tianci.movieplatform` |

O `minSdk` do launcher é 26, então o APK é instalado neste build; o que está fechado aqui é a tela Início, não o nível de API.

## A tela Início não pode ser substituída neste firmware

| Tentativa | Resultado |
| :--- | :--- |
| `cmd package set-home-activity` | Recusado: `cannot be home on user 0` |
| Apontar `persist.service.homepage.pkg` para outro launcher | Sem efeito em execução; revertido no boot para `com.tianci.movieplatform` a partir de `DEFAULT_HOMEPAGE` em `/system/pcfg/8N05_Q30/config/general_config.xml`, que é somente leitura |
| Desativar `com.tianci.movieplatform` | Não tentado: um dono com a mesma família de firmware teve tela preta no boot com `sys.boot_completed` nunca definido |

O relatório do próprio app Clean Your TV concorda com a primeira via: `Home switch: blocked UNKNOWN_HOME`, `Resolves to:
nothing (or the chooser)`, `Claimants: none`.

## Este build CCOS não vincula nenhum serviço de acessibilidade de terceiros

A via de redirecionamento (a metade `stock_home_redirect` da [#1455](https://github.com/Gathin23/cleanyourtv/pull/1455),
com `HOME_KEY_SERVICE=1`) para no sistema, e não no assistente:

- `settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService` é gravado com sucesso.
- `dumpsys accessibility` informa `services:{}` tanto depois da gravação quanto depois de um reinício.
- O firmware não tem tela de configurações de acessibilidade alguma: `resolve-activity -a android.settings.ACCESSIBILITY_SETTINGS`
  responde "No activity found".
- O pacote não estava parado, a declaração `BIND_ACCESSIBILITY_SERVICE` estava no lugar e o processo estava rodando.

É também por isso que `tools/tv.py 'logcat -d -s HomeKeyService'` não imprime nada: o `HomeKeyService.java` não tem
chamadas `Log.*`, e o serviço nunca foi iniciado. Um log vazio aqui significa que o sistema nunca o vinculou, não que
ele iniciou e falhou.

## Duas coisas em que um debloat esbarra

- **Desativar `com.tianci.appstore` quebra o My Apps.** A entrada My Apps da tela inicial do CCOS abre o
  `AppStoreHomeActivityV3` desse pacote, então o botão não faz nada enquanto ele está desligado. Foi a única
  desativação da sessão que tirou um recurso que o dono usa.
- **O firmware reativa pacotes por conta própria.** Depois de dois reinícios, 17 dos 18 pacotes desativados estavam
  ativados de novo; só `com.tianci.appstore` continuava desativado. Um debloat neste aparelho não sobrevive a um
  ciclo de energia, o que vale saber antes de planejar um.

O anúncio de boot é um arquivo, não um pacote: `persist.sys.bootvideo.time` foi definido como 1 e o próprio firmware
gravou 15 de volta, e `/data/local/bootvideo.ts` (6.8 MB, pertencente a system) não pode ser removido sem root.

## O que precisa ficar

A página de informações do dispositivo / de fábrica é o único lugar onde o ADB pode ser ligado, e ela continuou
utilizável o tempo todo: `am start -a coocaa.intent.action.TIANCI_FACTORY` a abre normalmente. Estes a sustentam ou
sustentam a tela inicial:

`com.tianci.de`, `com.skyworthdigital.stb.dataprovider`, `com.coocaa.sky.ccapi` (estes três sustentam a página de
informações do dispositivo), `com.coocaa.factory`, `com.tianci.movieplatform`, `com.skyworth.tv`,
`com.tianci.localmedia`.

## Limites

- Uma sessão em um aparelho, revertida depois: `pm list packages -d` está vazio, a tela Início original está intocada e o
  launcher foi desinstalado.
- Os 18 pacotes foram anotados em 2026-11-26 e são a lista em
  [`examples/skyworth-8n05-q30/`](../../../examples/skyworth-8n05-q30/): uma sessão, e não um uso de vários dias, e 17
  dos 18 voltaram no boot seguinte.
- Nada acima foi retestado após a reversão, e nenhum outro build do CCOS foi verificado: a constatação sobre
  acessibilidade é deste firmware, e o jeito de saber é gravar `enabled_accessibility_services` e ler de volta
  `dumpsys accessibility`.
