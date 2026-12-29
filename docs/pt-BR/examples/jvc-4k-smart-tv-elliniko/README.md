> Tradução para o português do Brasil de [examples/jvc-4k-smart-tv-elliniko/README.md](../../../../examples/jvc-4k-smart-tv-elliniko/README.md). Em caso de divergência, prevalece a página em inglês.

# JVC 4K Smart TV (KTC, elliniko), Google TV 14

Testada na build `UKN4.250714.142` por uma semana com o `debloat.txt` aplicado e o launcher do CleanYourTV como
Home.

## Teclas do controle

Com o `com.google.android.apps.tv.launcherx` desativado, nada mais responde ao botão da engrenagem. Ele envia
`KEY_CALENDAR`, scancode 397 (`getevent -lt` mostra `MSC_SCAN 00a16c12`, que não é o número a usar).
Defina isto em `launcher/app/src/main/res/values/config.xml` antes de compilar - `settings_key_scancodes` é
lido só de `config.xml`, um tema não consegue defini-lo - e instale com `HOME_KEY_SERVICE=1`
(`-HomeKeyService` no Windows):

```xml
<integer-array name="settings_key_scancodes">
    <item>397</item>
</integer-array>
```

Os botões vermelho e azul enviam os padrões `KEYCODE_PROG_RED` / `KEYCODE_PROG_BLUE` (testado com entradas
`app_keys` como `KEYCODE_PROG_RED:<package>`; verde e amarelo não foram tentados).

**Contrapartida:** com o assistente de teclas vinculado, segurar o Volume anda um passo por toque em vez de ir
subindo. O mesmo aconteceu com o serviço de acessibilidade do Button Mapper nesta TV, então é o filtro de teclas,
não o launcher. Sem nenhum serviço filtrando teclas, segurar o Volume repete normalmente.

## ADB

A porta 5555 nunca abre; só é oferecida a Depuração sem fio, e só por Wi-Fi (na Ethernet o Android a desliga).
Pareie uma vez, depois use o backend nativo de `tools/native-adb.md`. O pareamento foi perdido uma vez depois de
uma reinicialização e teve de ser repetido.
