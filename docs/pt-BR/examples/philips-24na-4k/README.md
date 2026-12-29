> Tradução para o português do Brasil de [examples/philips-24na-4k/README.md](../../../../examples/philips-24na-4k/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips 24NA-4K (Skyworth SW10_Philips, eleonas), Google TV 14

Aparelho dos EUA, firmware `UKN7.260716.081`. Debloat feito com [`debloat.txt`](../../../../examples/philips-24na-4k/debloat.txt) e o launcher
(tela inicial) de referência em 2026-11-30, depois reiniciado duas vezes. Em uso diário desde então: até
2026-12-03, nada precisou ser reativado e todos os botões mapeados e apps funcionam.

## O controle depois que launcherx e setupwraith estão desativados

Antes de qualquer assistente de teclas, só o volume fazia alguma coisa a partir da tela inicial. Os botões,
lidos com um `Log.d` temporário em `HomeKeyService.onKeyEvent` (docs/TROUBLESHOOTING.md, o item
"Which keycode"), com os nomes do `getevent -lt` ao lado:

| Botão | keyCode | scanCode | `getevent -lt` |
|---|---|---|---|
| Input | 6 `KEYCODE_ENDCALL` | 636 | `KEY_PREVIOUS_ELEMENT` |
| Configurações (engrenagem) | 83 `KEYCODE_NOTIFICATION` | 204 (o `getevent` uma vez imprimiu `KEY_ALL_APPLICATIONS`, 586) | |
| Netflix | 191 `KEYCODE_BUTTON_4` | 187 | `KEY_F17` |
| Daily | 6 `KEYCODE_ENDCALL` | 635 | `KEY_NEXT_ELEMENT` |
| YouTube | 190 `KEYCODE_BUTTON_3` | 651 | `028b` |
| botão sem rótulo ("app not found") | 6 `KEYCODE_ENDCALL` | 655 | `028f` |
| Tubi | 6 `KEYCODE_ENDCALL` | 609 | |
| Apps | 284 `KEYCODE_ALL_APPS` | 620 | `KEY_NUMERIC_11` |

Quatro botões compartilham `KEYCODE_ENDCALL`, então são diferenciados pelo scancode. Com
`HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1` e este `app_keys`, todos os botões mapeados funcionaram no controle
real:

```xml
<item>scan:636:inputs</item>
<item>83:settings</item>
<item>scan:586:settings</item>
<item>191:com.netflix.ninja</item>
<item>190:com.google.android.youtube.tv</item>
<item>scan:609:com.tubitv</item>
<item>284:library</item>
```

`284:library` precisa de `app_library` ligado; com ele desligado, o botão Apps só traz a tela inicial para a
frente.

**Volume:** com qualquer um dos assistentes vinculado, uma tecla de volume mantida pressionada avançava um
passo em vez de subir continuamente (a troca descrita em
[`docs/devices/tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md)).
`consume_volume_keys` não mudou nada aqui. `volume_pauses_filter` funciona: um toque e depois manter
pressionado sobe e desce continuamente, um toque único move um passo, e os botões mapeados continuam
funcionando.

## O menu Input e Daily precisa do setupwraith

Os botões Input e Daily vão para `com.smartdevice.global.service` (`SkwGlobalKeyReceiver`), que inicia
`com.smartdevice.dailyshortcut/.ui.MainActivity`. Com o setupwraith desativado, essa activity encerra na
hora:

```
E/ActivityThread: Failed to find provider info for com.google.android.tungsten.setupwraith
W/System.err: android.content.pm.PackageManager$NameNotFoundException: com.smartdevice.livetv
```

Reativar o setupwraith traz de volta a `.RecoveryActivity` dele como Início (ela supera o novo launcher), e
`pm disable --user 0 com.google.android.tungsten.setupwraith/.RecoveryActivity` é recusado pelo shell, então
este aparelho não pode ter os dois. Aqui o menu Entradas do launcher o substitui (`scan:636:inputs` acima);
Daily fica sem mapear.

## Ligar

`logcat -b events | grep wm_set_resumed_activity` depois de uma reinicialização mostrou o novo launcher, não
a TV ao vivo, então nem `power_on_home` nem `boot_to_live_tv` foram necessários.
