> Tradução para o português do Brasil de [docs/devices/haier-haieratvt32dvb.md](../../devices/haier-haieratvt32dvb.md). Em caso de divergência, prevalece a página em inglês.

# Haier (HaierATVT32DVB, dupont): nota sobre o estado observado em um Google TV 14

Nota sobre o estado observado em uma TV Haier que compartilha a plataforma Haier/CVTE `dupont` documentada no
[relato de proprietário do Durabrand DURAT32ISDB](durabrand-durat32isdb.md) (Android TV 11), mas vem com
Google TV 14 e um firmware mais novo. Isto **não** é um `debloat.txt`: a unidade já tinha sido modificada
antes da sondagem, então não é possível capturar um estado "antes", e o critério do CONTRIBUTING de "usada
por alguns dias" não é atendido. O objetivo da nota é mais restrito:

- Registrar como é o conjunto de fábrica da plataforma `dupont` no build `UKNV.260408.001` do Google TV 14,
  para que a armadilha do Durabrand e as entradas Haier em `examples/` possam ser lidas no contexto certo.
- Apontar `com.cvte.tv.fac.menu` como um pacote do conjunto de fábrica observado nesta unidade que a lista
  atual do `PROMPT.md` não escreve literalmente.

## Identifique o firmware

| Campo | Valor |
|---|---|
| Nome comercial | Haier (32 polegadas, variante HaierATVT32DVB) |
| `ro.product.model` | `Haier Android TV DVB` |
| `ro.product.name` | `HaierATVT32DVB` |
| `ro.product.device` | `dupont` |
| `ro.product.board` | `dupont` |
| Família do SoC | MediaTek (placa Haier/CVTE) |
| Android / SDK | Google TV 14 / 34 |
| `ro.build.display.id` | `UKNV.260408.001` |
| `primaryCpuAbi` | `armeabi-v7a` |
| Painel | 3840x2160 físico, override de `wm size` 1920x1080, 320 dpi |
| RAM | cerca de 1,4 GB (`MemTotal: 1399312 kB`) |

## Unidades relacionadas no repositório

- [`examples/haier-android-tv-dvb2k/`](../../../examples/haier-android-tv-dvb2k/debloat.txt) —
  HaierATV**T56**DVB, device `broadway`, Android TV 11.
- [`examples/haier-h32s80efx/`](../../../examples/haier-h32s80efx/debloat.txt) — HRT56EU, device
  `deto`, Google TV 14, placa CVTE, Tailândia.
- [`docs/devices/durabrand-durat32isdb.md`](durabrand-durat32isdb.md) — mesma plataforma `dupont`,
  Android TV 11.
- [`examples/haier-h75s5ug/`](../../../examples/haier-h75s5ug/debloat.txt) — o mesmo produto `HaierATVT32DVB`
  e build `UKNV.260408.001` em uma TV de 75 polegadas, com uma lista testada a partir de um estado de
  fábrica e duas verificações após reinício.

Os nomes de pacotes coincidem em parte com esses, mas o conjunto não é idêntico, então aplique qualquer uma
dessas listas somente depois de conferir cada nome com `dumpsys package` na unidade específica.

## O conjunto de fábrica `dupont` no Google TV 14, como observado

Tudo o que segue foi lido com `pm list packages -a` e `dumpsys package <name>`. Nenhum destes pacotes foi
iniciado: abrir um deles é a armadilha documentada na nota do Durabrand.

| Pacote | `codePath` | estado no usuário 0 |
|---|---|---|
| `com.cvte.tv.hkcfac` | `/product/app/HKCFacAT` | `installed=false, enabled=3` |
| `com.cvte.tv.fac.menu` | `/product/app/CVTE_fac_settings` | `installed=true, enabled=1` |
| `com.cvte.r_agent_overlay` | `/vendor/overlay/R_Agent_overlay` | `installed=true, enabled=0` |
| `com.at.factory.androidtvaidlservice` | `/system_ext/app/Service_haier` | `installed=true, enabled=1` |
| `com.mediatek.wwtv.setupwizard` | `/system_ext/app/CvteLiveTVSetupWizard` | `installed=true, enabled=1` |
| `com.mediatek.wwtv.tvcenter` | `/system_ext/priv-app/LiveTV` | `installed=true, enabled=0` |
| `mediatek.factorymenu.ui` | `/system_ext/app/HFactory` | `installed=false, enabled=3` |
| `com.haier.tv.hmagicboard` | `/product/app/HMagicBoard` | `installed=true, enabled=1` |

- `com.cvte.tv.hkcfac` já é citado pelo [`PROMPT.md`](../PROMPT.md) e pela nota do Durabrand; nesta
  unidade ele não está instalado para o usuário 0.
- `mediatek.factorymenu.ui` já é citado pelo `PROMPT.md`; nesta unidade ele também não está instalado para o
  usuário 0.
- `com.at.factory.androidtvaidlservice` é coberto pelo padrão `com.at.factory.*` do `PROMPT.md`.
- `com.mediatek.wwtv.tvcenter` corresponde à entrada de TV ao vivo nos dois `examples/` Haier existentes.

## `com.cvte.tv.fac.menu` é um pacote diferente de `com.cvte.fac.menu`

O repositório já cita `com.cvte.fac.menu` (sem `.tv.`) em
[`examples/vision-2024vision43stv/`](../../../examples/vision-2024vision43stv/debloat.txt),
[`examples/artel-cvte-mt5863/`](../../../examples/artel-cvte-mt5863/debloat.txt) e
[`examples/challenger-32t22bt/`](../../../examples/challenger-32t22bt/debloat.txt).

O pacote observado nesta unidade é `com.cvte.tv.fac.menu` (com `.tv.` no meio), em
`/product/app/CVTE_fac_settings`. Ele está ativado por padrão e declara uma activity `MAIN` + `DEFAULT`. Só
pelo nome, parece uma tela de configurações de fábrica da mesma família de `com.cvte.tv.hkcfac`, e a
expressão "fac menu" do aviso do `PROMPT.md` já o cobre em espírito, mas nenhuma entrada literal daquela
lista é escrita com `.tv.` entre `cvte` e `fac.menu`.

O que esta nota **não** afirma:

- Se abrir `com.cvte.tv.fac.menu` define `customer_factory_mode=true` ou
  `vendor.mtk.factory.disable.input=1` como `com.cvte.tv.hkcfac` faz na unidade Durabrand. Não testado.
- Se a sequência de saída com o keycode 218 da nota do Durabrand se aplica a ele. Não testado.

## Escopo da validação

- A unidade foi modificada antes de esta nota ser escrita: `com.google.android.tvlauncher` e
  `com.google.android.tungsten.setupwraith` já estavam com `pm disable-user --user 0`, e um launcher de
  terceiros detém o papel `android.app.role.HOME`. Não há um estado de fábrica de referência, e esta nota não
  pode ser promovida para `examples/`.
- O estado `installed=false, enabled=3` de `com.cvte.tv.hkcfac` e `mediatek.factorymenu.ui` no usuário 0
  pode ser o padrão de fábrica deste build ou o resultado de um `pm disable-user` anterior feito pelo
  proprietário; esta nota não consegue distinguir entre os dois.
- Não foi feita uma rodada de reinícios. O comportamento de reativação de `com.at.factory.factorymanager` no
  boot relatado na nota do Durabrand não foi reproduzido aqui, porque os pacotes relevantes já estavam no
  estado atual quando a sondagem começou.
- Os metadados foram lidos em 2026-10-21 via ADB na rede local; nenhuma activity foi iniciada.
