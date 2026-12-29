> Tradução para o português do Brasil de [examples/sber-salute-tv-pb766/README.md](../../../../examples/sber-salute-tv-pb766/README.md). Em caso de divergência, prevalece a página em inglês.

# Sber Salute TV 32" (StarOS sobre Android 11, MediaTek)

Placa CVTE `TPD.MT9216.PB766` (MediaTek MT9256, plataforma `mt5867`), 1 GB de RAM, eMMC de 8 GB com uma
partição de dados de 2,7 GB, painel `ST3151A07-2` (1280×720), `ro.cvte.customer=Sber`. Firmware StarOS
1.103.76 sobre Android 11, build `RP1A.200720.011` de 11 de junho de 2026. Sem serviços do Google. É uma
placa diferente da [`sber-salute-tv-at30a6`](../../../../examples/sber-salute-tv-at30a6/) (Amlogic, Android 13), com
basicamente os mesmos apps da Sber.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 27 pacotes a desativar, agrupados e comentados |
| `config.json` | Dock, apps ocultos (apps de fábrica e os que a Sber reativa no boot), sem entrada de TV ao vivo, nomes em russo para três apps da Sber; envie com `tools/theme.sh` |

## Ligar o ADB

Settings → Device Preferences → About (Configurações → Preferências do dispositivo → Sobre), OK no número da
build sete vezes, depois Developer options (Opções do desenvolvedor) → USB debugging (Depuração USB). O ADB
de rede responde na porta 5555 de imediato. `ro.adb.secure=0`: não há aviso "Allow USB debugging?" e qualquer
aparelho na rede obtém um shell, portanto desligue a depuração quando terminar.

## Instalar

```bash
TV_HOST=<tv-ip> tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream'
TV_HOST=<tv-ip> tools/disable.sh examples/sber-salute-tv-pb766/debloat.txt
TV_HOST=<tv-ip> STOCK_LAUNCHER=none launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/sber-salute-tv-pb766
```

Execute a linha da proteção de tela depois de o launcher (tela inicial) estar instalado (o dream é do
launcher), ou antes da lista, se o launcher já estiver lá. A unidade testada também desligou as proteções de
tela com `settings put secure screensaver_enabled 0`. Para desfazer:
`settings put secure screensaver_components ru.sberdevices.starscreensaver/ru.sberdevices.starscreensaver.StarScreenSaverService`
e `screensaver_enabled 1`.

O launcher original continua ativado: esta é uma placa CVTE. `set-home-activity` tornou o novo launcher a
Home, e a tela Início e o ADB voltaram após uma reinicialização. O menu Entradas lista HDMI 1–3 e Composto por meio
do `com.mediatek.tvinput`.

## O que a Sber recoloca

O `ru.sberdevices.services` instala e reativa os apps que considera obrigatórios. Durante a sessão, ele
instalou `openbeta`, `starkidsroom.prod`, `parentcontrol` e `startube`, reinstalou o Okko e, após uma
reinicialização, `ru.more.play`, `subscriptions`, `smarthome.promo`, `ru.sberdevices.tv` e `rcfupdater`
estavam ativados de novo. O `config.json` os oculta. Confira `pm list packages -d` após reiniciar, em vez de
rodar a lista repetidamente.

## Espaço

`/data` tinha 472 MB livres, perto dos ~355 MB em que o StarOS começa a remover ("rotacionar") apps (veja as
[notas da at30a6](../sber-salute-tv-at30a6/README.md)). `pm clear` nos pacotes desativados e
`pm uninstall-system-updates` em `starscreensaver`, `starlivetv`, `starbrowser` e `ru.sberdevices.tv`
levaram o espaço a 739 MB. Reverter as atualizações reativou esses quatro, então rode a lista de novo depois.
`smarthome.promo` e `rcfupdater` recusaram a reversão.

## Apps

Os apps são instalados e atualizados apenas pelo serviço de plataforma da Sber e seu catálogo
(`ru.sberdevices.starmarket`, "Мои приложения" exige um Sber ID). VK Video e Rutube foram atualizados em
poucos minutos depois de a TV ficar online; Wink (`1.48.8_SALUTTV`) e Kinopoisk ainda estavam nas versões de
setembro de 2024, e o Wink mostrava "Плохое соединение с Интернетом" enquanto a rede era validada e os
servidores dele respondiam. Reativar os pacotes da Sber desta lista não mudou isso, portanto a causa não é a
lista.

`ru.sberdevices.startube` é o cliente de YouTube da Sber. Ele só tem uma entrada `STAR_LAUNCHER`, por isso
outros launchers não o mostram, e na unidade testada ele respondia "Нет доступа к сервису YouTube". O app
oficial do YouTube precisa do Google Play services, que este firmware não tem.
