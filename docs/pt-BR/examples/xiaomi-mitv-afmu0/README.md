> Tradução para o português do Brasil de [examples/xiaomi-mitv-afmu0/README.md](../../../../examples/xiaomi-mitv-afmu0/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi TV Box S 3ª geração (MiTV-AFMU0, twilight), segunda unidade

Testado com `PROMPT.md` e `examples/xiaomi-mitv-afmu0/debloat.txt` em 2026-10-27.
Modelo: `MiTV-AFMU0`, codinome `twilight`, Amlogic, Google TV no Android 14 (SDK 34).
Firmware: `UKG3.250826.001 / V816.0.11.0.UZFAABX` (HyperOS), 2 GB de RAM, `ro.adb.secure=1`.

## O que foi verificado

- **Debloat:** 24 pacotes desativados em lotes (telemetria, PatchWall, promoções, apps de streaming pré-instalados sem uso).
- **Mantidos por escolha:** Google Play Store, Google Assistente e microfone do controle Bluetooth (`com.google.android.katniss`, `com.google.android.tv.remote.service`), Chromecast (`com.google.android.apps.mediashell`), Miracast e Mi share (`com.xiaomi.mitv.smartshare`, `com.xiaomi.wfdsinkhelperservice`, `com.xiaomi.mi_connect_service`), YouTube Music (`com.google.android.youtube.tvmusic`), YouTube (`com.google.android.youtube.tv`), Netflix (`com.netflix.ninja`) e TrueID TV (`com.truedmp.idtv`). A própria lista desativa Miracast e Mi share, YouTube Music e os players de mídia USB da Xiaomi (`com.mitv.gallery`, `com.mitv.videoplayer`, `com.xiaomi.mitv.mediaexplorer`), então comente as linhas de qualquer um destes que você queira manter antes de aplicá-la.
- **Troca do Wi-Fi a partir do setupwraith:** Durante o assistente inicial, o Wi-Fi pertence a `com.google.android.tungsten.setupwraith`. Desativar o setupwraith enquanto ele é dono do Wi-Fi fará o Android 14 apagar a rede e derrubar o ADB. Na TV, esquecer a rede e conectar-se a ela de novo nas Configurações passa a propriedade para `android.uid.system:1000`. Depois que a rede pertence ao sistema, o setupwraith pode ser desativado com segurança.
- **Troca de launcher:** Launcher (tela inicial) de referência (`com.gathin.tvhome`) compilado com platform 34 e minSdk 26. `setupwraith` desativado primeiro, depois `com.google.android.apps.tv.launcherx` desativado, e `com.gathin.tvhome/.MainActivity` definido como a atividade de Início.

## Botões do controle e mapeamento de teclas

O controle Bluetooth ("Xiaomi RC", `Vendor_2717_Product_32b9.kl`) se comporta assim depois que o launcher original é desativado:

- **Início, Voltar, direcional e microfone:** Funcionam sem ajustes (Google Assistente mantido).
- **Netflix:** Envia `BUTTON_6` (scancode 240 / 416) e abre a Netflix diretamente.
- **YouTube:** Envia `BUTTON_3` (scancode 425), ao qual só o launcher original respondia.
- **Prime Video:** Envia `BUTTON_7` (scancode 207), ao qual só o launcher original respondia.
- **Botão Apps (canto inferior direito):** Envia `ALL_APPS` (scancode 216).

Ativar o `HomeKeyService` (`settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService` e `settings put secure accessibility_enabled 1`) restaura os três botões por meio de `examples/xiaomi-mitv-afmu0/theme/config.json`:
- `ALL_APPS` é capturado pelo `HomeKeyService` e abre o Início.
- `app_keys` mapeia `scan:425` e `KEYCODE_BUTTON_3` para `com.google.android.youtube.tv`.
- `app_keys` mapeia `scan:207` e `KEYCODE_BUTTON_7` para `com.truedmp.idtv` (TrueID TV).

A pasta também traz um `config.json` na raiz, de outra unidade com o mesmo firmware: esse aponta o mesmo botão
do Prime Video para o próprio Prime Video, mantém o Prime Video na dock e faz o botão Apps funcionar por uma
entrada `ALL_APPS`. Envie o mapeamento que você quiser - `examples/xiaomi-mitv-afmu0/theme` para o do TrueID TV
acima, `examples/xiaomi-mitv-afmu0` para o do Prime Video.

## Terceira unidade: o Prime Video funciona sem mapeamento

Testado com `PROMPT.md` e o `debloat.txt` desta pasta em 2026-11-27, uma noite e uma reinicialização, no mesmo
firmware (`V816.0.11.0.UZFAABX`). O cabeçalho de `debloat.txt` tem os detalhes; em resumo:

| Botão | Envia | Com o launcherx desligado |
| --- | --- | --- |
| Netflix | `BUTTON_6` (scancode 416) | Abre a Netflix, sem precisar de mapeamento |
| Prime Video | `BUTTON_7` (scancode 207) | Abre o Prime Video, sem precisar de mapeamento (o `partnercustomizer` envia `AMAZON_BUTTON`) |
| YouTube | `BUTTON_3` (scancode 425) | Nada; o HomeKeyService com app_keys `KEYCODE_BUTTON_3` e `scan:425` o traz de volta |
| Apps | `ALL_APPS` (scancode 216) | Nada; o HomeKeyService com `KEYCODE_ALL_APPS:home` faz o botão abrir o Início |

Portanto, nesta unidade só o YouTube e o Apps precisaram de `app_keys`; um mapeamento de `BUTTON_7` não foi
necessário. As teclas direcionais mantidas pressionadas continuaram repetindo com o HomeKeyService ligado. A
porta 5555 continuou respondendo depois que a Depuração sem fio foi desligada, mesmo após uma reinicialização,
enquanto a depuração USB estava ligada: desligue as duas quando terminar.

## DNS privado (AdGuard DoT)
O DNS privado (como o AdGuard DoT) funciona neste aparelho.

## Uso e diagnóstico depois do debloat

Em outra unidade, mesmo firmware (`V816.0.11.0.UZFAABX`), novembro de 2026: a página Settings → Privacy → Usage &
diagnostics (Configurações → Privacidade → Uso e diagnóstico) vem do setupwraith, que esta lista desativa para
a troca de launcher. Com ele desligado, a página mostra um indicador de carregamento que nunca termina, e o
logcat tem `Failed to find provider info for com.google.android.settings.usage`. Mude a opção antes do debloat,
se puder.

Depois ainda dá certo, na ordem que o cabeçalho de [`debloat.txt`](../../../../examples/xiaomi-mitv-afmu0/debloat.txt) indica para parear de novo o
controle: primeiro o launcher original, um pacote por chamada, e nenhuma reinicialização até o fim.

```sh
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm enable com.google.android.apps.tv.launcherx'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm enable com.google.android.tungsten.setupwraith'
# on the TV: Settings → Privacy → Usage & diagnostics → off
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'dumpsys wifi' | grep -o 'cname=[^ ]*'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm disable-user --user 0 com.google.android.tungsten.setupwraith'
TV_HOST=<tv ip> launcher/build-and-install.sh
```

Ativar primeiro o launcher original manda o Início para ele (prioridade 2 de HOME) em vez de para a
RecoveryActivity do setupwraith (prioridade 1) enquanto o assistente está ligado. Só desative o setupwraith de
novo se nenhuma linha `cname=` o citar: uma rede Wi-Fi salva que pertença a ele é apagada junto. Se alguma
citar, primeiro esqueça essa rede e conecte-se a ela de novo nas Configurações. Não devolva o Início enquanto o
setupwraith ainda estiver ativado. O `launcher/build-and-install.sh` então devolve o Início ao novo launcher e
desativa o original; passe a ele os mesmos `HOME_KEY_SERVICE` /
`INPUT_KEY_SERVICE` da primeira vez, e `SKIP_BUILD=1` reaproveita o APK já compilado. Testado uma vez neste
firmware: os pacotes desativados eram os mesmos de antes, e o Início e o Wi-Fi sobreviveram a uma
reinicialização.

## O YouTube continuou tocando com a TV desligada

Em outra unidade, mesmo firmware, testado em novembro de 2026: depois que a TV era desligada, o YouTube
continuava tocando por horas e o box ficava lento na inicialização seguinte. `attentive_timeout` era `-1` depois
de uma redefinição de fábrica, então nada parava a reprodução. `settings put secure attentive_timeout 21600000`
é a configuração "quando inativo" em 6 horas, como rede de segurança: o Android avisa antes de dormir e
qualquer tecla cancela. Com o HDMI-CEC ligado, a tecla de energia do controle colocava a TV e o box para dormir
(`mLastSleepReason=hdmi`). O timer de 6 horas em si foi configurado, mas não foi observado até o fim. Para
desfazer: `settings put secure attentive_timeout -1`.

## Volume e energia não fazem nada em um monitor

Em outra unidade, mesmo firmware (`V816.0.11.0.UZFAABX`), novembro de 2026, em um LG 32UP83AK-W: um monitor 4K,
não uma TV. O monitor não tem receptor infravermelho e não responde ao HDMI-CEC: toda mensagem que o box lhe
enviava ficava sem confirmação (`dumpsys hdmi_control`). O Volume simples do controle não fazia nada enquanto se
assistia, e o proprietário constatou que o Energia também não fazia nada. Manter Início pressionado e apertar
Volume mudava o volume do próprio box.

Aqui o controle enviava o Volume simples por infravermelho: `getevent -lt` no box não mostrava nada em um
pressionamento simples de Volume, e manter Início pressionado fazia o controle enviar `KEY_VOLUMEUP` /
`KEY_VOLUMEDOWN` por Bluetooth. Settings → Remotes & Accessories → Set up remote buttons (Configurações →
Controles e acessórios → Configurar botões do controle) informava o controle como configurado, mas o
proprietário constatou que Volume e Energia continuavam sem fazer nada no monitor.

A correção está no mesmo lugar: Settings → Remotes & Accessories → Set up remote buttons → **Reset** →
**Clear** ("Clear saved remotes?"). Depois disso, `getevent` mostrou os pressionamentos simples de Volume
chegando por Bluetooth, e o box mudava o próprio nível de saída (sua barra de volume, `STREAM_MUSIC` de 0 a 15),
inclusive durante a reprodução. O proprietário confirmou que então Energia põe o box para dormir e o desperta.
Ajuste o nível dos alto-falantes do próprio monitor uma vez pelo menu dele. Executar "Set up remote buttons" de
novo muito provavelmente reprogramaria os códigos infravermelhos (não testado).
