> Tradução para o português do Brasil de [examples/thomson-65qg7c14/README.md](../../../../examples/thomson-65qg7c14/README.md). Em caso de divergência, prevalece a página em inglês.

# Thomson 65QG7C14 e 65MG7C15

Duas TVs Thomson com a mesma placa e o mesmo build. `debloat.txt` é a lista; o cabeçalho dela diz como as
unidades diferem. As notas abaixo são da 65MG7C15, que usa o launcher deste repositório como Home. A 65QG7C14
mantém a tela inicial do Google TV e não precisa de nada disso.

## Botões do controle com o launcher como Home

Com a tela inicial do Google TV desativada, estes botões não faziam nada:

| Botão | Keycode |
|---|---|
| Input | 178 `KEYCODE_TV_INPUT` |
| Configurações / painel | 83 `KEYCODE_NOTIFICATION` (scancode 240, compartilhado com outros botões) |
| YouTube | 190 `KEYCODE_BUTTON_3` |
| Netflix | 191 `KEYCODE_BUTTON_4` |
| Prime Video | 195 `KEYCODE_BUTTON_8` |
| Disney+ | 193 `KEYCODE_BUTTON_6` |

O `config.json` os mapeia e define o app de TV ao vivo para o menu Entradas. Input não precisa de entrada: o
assistente sempre responde a ele. Instale o launcher com os dois assistentes de teclas, depois envie a
configuração:

```sh
INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1 TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/thomson-65qg7c14
```

Os botões foram conferidos com o controle real; o Disney+ foi conferido com outro app, já que o Disney+ não está instalado ali.

## Volume

Com os dois assistentes ligados, um botão de volume mantido pressionado anda um passo. `consume_volume_keys`
não mudou isso. `volume_pauses_filter`, definido no `config.json`, ajuda: aperte o volume uma vez, depois
mantenha-o pressionado dentro de 4 segundos e ele sobe progressivamente.
