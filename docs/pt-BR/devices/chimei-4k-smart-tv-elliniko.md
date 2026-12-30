> Tradução para o português do Brasil de [docs/devices/chimei-4k-smart-tv-elliniko.md](../../devices/chimei-4k-smart-tv-elliniko.md). Em caso de divergência, prevalece a página em inglês.

# CHIMEI 4K Smart TV (KTC, elliniko), Google TV 14: conexão e a tecla de engrenagem

O aparelho de um dono em Taiwan, configurado em 2026-12-28 com o launcher CleanYourTV como Home. Mesma placa KTC dos
aparelhos [JVC](../../../examples/jvc-4k-smart-tv-elliniko/README.md),
[Síragon](../../../examples/siragon-4k-smart-tv-elliniko/README.md) e
[Challenger](../../../examples/challenger-qled-50kg190/README.md). São notas sobre duas coisas, não uma lista de debloat
testada.

| Campo | Valor observado |
|---|---|
| Marca / fabricante | `CHIMEI` / `KTC` |
| Modelo | `4K SMART TV` (`ro.product.model`) |
| Produto / dispositivo | `KTC_CHIMEI_4K_EU_24GV1` / `elliniko` (`merak`) |
| Android / API | `14` / `34` |
| Build do firmware | `UKN4.250714.142` |
| Controle | `RC-39` (Bluetooth) |

## Conexão

A porta 5555 nunca abriu, com a depuração USB ligada; a Depuração sem fio é o caminho. Nas Opções do desenvolvedor,
ligue a Depuração USB e a Depuração sem fio e depois escolha a opção de código de pareamento dentro da Depuração sem
fio:

```sh
adb pair <tv ip>:<pairing port> <code>
adb connect <tv ip>:<connection port>
```

As duas portas são diferentes: a de pareamento está na caixa do código de pareamento, e a de conexão na própria tela de
Depuração sem fio. As ferramentas então rodam pelo backend nativo, com `TV_ADB_BINARY` apontando para esse `adb` e
`TV_HOST=<tv ip>:<connection port>` ([tools/native-adb.md](../tools/native-adb.md)). A Depuração sem fio estava
desligada de novo após cada reinício e voltava em uma porta nova quando era ligada.

## A tecla de engrenagem

Com o `com.google.android.apps.tv.launcherx` desativado, a engrenagem do controle não fazia nada. O `getevent -lt`
mostra um toque para o qual o Android não tem nome:

```text
EV_MSC       MSC_SCAN             000c009f
EV_KEY       KEY_UNKNOWN          DOWN
```

`000c009f` não é o número a usar. O que funciona é o scancode **240**, em
`launcher/app/src/main/res/values/config.xml`, instalado com `HOME_KEY_SERVICE=1`:

```xml
<integer-array name="settings_key_scancodes">
    <item>240</item>
</integer-array>
```

Tentados antes, sem efeito: o scancode 397, que é a engrenagem da JVC na mesma placa e build de firmware, e o keycode
83 em `settings_key_keycodes`. A engrenagem da Challenger também é 240, então em um aparelho `elliniko` tente 240 e 397.

O dono apertou o controle real: a engrenagem abre as Configurações e Home abre o launcher, também depois de um reinício
com os dois tipos de depuração desligados.
