> Tradução para o português do Brasil de [docs/devices/dalton-85-cs2560u-noah7.md](../../devices/dalton-85-cs2560u-noah7.md). Em caso de divergência, prevalece a página em inglês.

# DALTON 85" CS2560U / Noah7 (HiSilicon Hi3751V553), Android 14

Nota de aparelho a partir do relato de um dono; isto não é uma lista de debloat. A TV informa o produto
Android como `Smart`, então o tipo de produto de hardware abaixo é mais útil para casar o firmware.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | DALTON 85" |
| Tipo de produto | `CS2560U_CJ_ARG_DALTON_Noah7` |
| Placa / SoC | `CS2560P839` / HiSilicon Hi3751V553 (`bigfish`) |
| Android | 14 (SDK 34) |
| Build | `UP1A.231105.003.A1`, incremental `eng.liuhq.20260511.065158` |

## Tecla Source e o painel de entradas do fabricante

`dumpsys tv_input` não informou nenhum ID de entrada nem entradas de hardware. O painel próprio
Hikeen/Zeasn do firmware lista TV, AV e HDMI 1–3. O dono verificou imagem e som em TV, AV e HDMI 1–3. A
tecla Source do controle físico é informada como Linux `KEY_SOURCE`; no
`InputKeyService` ela chega como keycode Android `2001`, scancode `250`.

Neste firmware, o painel pode ser aberto pelo serviço do fabricante. As configurações de tema do launcher
para este modelo são:

```json
{
  "input_key_keycodes": [2001],
  "handle_view_inputs": true,
  "source_panel_service": "com.hikeen.tvsettings/.menu.HotkeyService",
  "source_panel_action": "com.hikeen.action.hotkeyservice",
  "source_panel_extra": "keyevent_keycode=2001"
}
```

O assistente de teclas precisa ser incluído na build (`-InputKeyService` no Windows, ou
`INPUT_KEY_SERVICE=1` no script de shell). Com o assistente ativado e esta configuração aplicada,
a tecla Source física do dono abre o painel do fabricante a partir da tela inicial do CleanYourTV. A
tecla Voltar do controle o fecha. O dono confirmou que a abertura do painel configurado funciona na TV.
Imagem e som foram confirmados funcionando em TV, AV e HDMI 1–3 no painel.

A correção no launcher é genérica: os keycodes do aparelho e o componente/action/extra do fabricante ficam
na configuração de tema desta TV. O componente do painel e o tratamento da tecla Source foram confirmados
no controle físico da TV; todas as cinco fontes listadas tiveram imagem e som conferidos.
