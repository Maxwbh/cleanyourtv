> Tradução para o português do Brasil de [examples/sharp-aquos-tve19c/README.md](../../../../examples/sharp-aquos-tve19c/README.md). Em caso de divergência, prevalece a página em inglês.

# Sharp AQUOS-TVE19C e TVE19A

Um aparelho Sharp europeu (UMC) em uma placa CVTE com um SoC MStar/MediaTek,
Android TV 11 (firmware RTOB.250721.001), tela inicial original no estilo Google TV em
`com.google.android.tvlauncher`. A lista rodou por mais de uma semana antes deste PR, com o
launcher (tela inicial) de `launcher/` como Início.

## Fazendo o ADB conectar

Só a depuração USB não abre a porta 5555 neste firmware. Ative a opção em Developer options
(Opções do desenvolvedor), depois **reinicie a TV** (Settings → Device Preferences → About → Restart;
Configurações → Preferências do dispositivo → Sobre → Reiniciar); a porta fica aberta após a reinicialização.
Não há uma opção separada de depuração de rede.
Na unidade TVE19A, a porta abriu assim que a depuração USB foi ligada, sem reiniciar.

## Controle remoto

O controle remoto pareia por Bluetooth LE (`TV BLE Remote`). O botão Netflix dele chega como a
tecla global `KEYCODE_STEM_1`, direcionada ao observador da Netflix (desativado), então não faz nada
depois do debloat. Com o assistente de teclas ativado (`HOME_KEY_SERVICE=1` na instalação), ele pode ser
remapeado no `config.json` de um tema:

```json
{ "app_keys": ["KEYCODE_STEM_1:org.jellyfin.androidtv"] }
```

Na unidade TVE19A, o assistente de teclas custa a rampa de volume: uma tecla de volume mantida pressionada
muda o volume um único passo. `consume_volume_keys` não mudou isso. Com o mapeamento original dos botões e o
assistente de teclas desligado, a rampa funciona. Para desligar o assistente de teclas:

```sh
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings delete secure enabled_accessibility_services'
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'settings put secure accessibility_enabled 0'
```

## O que precisa continuar ativado

- `com.mediatek.wwtv.tvcenter` (TV ao vivo, o `live_tv_package` padrão do launcher) e
  `com.mediatek.tvinput` - sintonizador e entradas HDMI
- `com.mediatek.tv.service` e `com.cvte.hotkey.dispatcher` - tratamento de teclas do fabricante
- `com.airoha.android.btd` - o controle remoto BLE

## Segunda unidade: TVE19A

Um Sharp AQUOS-TVE19A comprado na Polônia: mesma placa (`sindang`), família de SoC e firmware
(RTOB.250721.001), produto `tcbrae_a`, SoC m7322, 1,4 GB de RAM. Uma variante desta lista está em uso diário
nele desde 2026-11-04 (vários dias), com o launcher de `launcher/` como Início. Esse proprietário manteve o
Digitalmedia Player, o manual eletrônico, o Assistente, o Smart Connect e a proteção de tela ambiente, e
desativou o Google TV / Play Movies e o Speedtest pré-instalado. Netflix, YouTube, YouTube Music, Play Games,
`com.cltv.fast` e os apps Freeview vieram desativados de fábrica.

Verificado nesta unidade:

- Depois de uma reinicialização, todo pacote desativado continua desativado e o launcher assume o Início.
- Navegação pelo direcional no launcher, os botões Netflix, YouTube e de volume do controle.
- HDMI-CEC e ARC com uma soundbar: o ARC conecta, o modo System Audio fica ligado, o volume da TV e da
  soundbar segue o controle.
- O DNS privado do AdGuard é validado e o SmartTube reproduz.

Controle remoto:

| Botão | Uso HID | Tecla | Tratado por |
|---|---|---|---|
| Netflix | `0x0c018e` | `KEYCODE_STEM_1` (265) | `com.mediatek.tv.service` (NetflixObserver) |
| YouTube | `0x0c0073` | `KEYCODE_TV_INPUT_COMPOSITE_1` (scan 592) | `com.cvte.hotkey.dispatcher` |

- Com a Netflix desativada, cada pressionamento do botão Netflix trava o `com.mediatek.tv.service`. O serviço
  se reinicia sozinho e a TV continua funcionando. Nada mais acontece.
- O botão YouTube não faz nada enquanto o YouTube está desativado.

Áudio:

- Só a HDMI 4 tem ARC. O ARC transporta Dolby Digital e DD+, não TrueHD.
- Um player em uma entrada HDMI da TV que envia TrueHD não produz som via ARC. Conecte esse player
  à entrada HDMI da soundbar e a saída HDMI da soundbar à HDMI 4 da TV.
