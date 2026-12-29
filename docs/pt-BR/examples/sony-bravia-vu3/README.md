> Tradução para o português do Brasil de [examples/sony-bravia-vu3/README.md](../../../../examples/sony-bravia-vu3/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA VU3 (Google TV 14, Realtek rtd2885m)

Produto Android `BRAVIA_VU3` / `BRAVIA_VU3_4K`, build `UKR1.240726.001`. A lista em `debloat.txt` veio de uma
KD-55X75K. Uma segunda unidade com o mesmo produto e build, no Wi-Fi na Índia, foi configurada em 25 de outubro
de 2026 e é sobre ela que são as notas abaixo: os botões de apps do controle dela.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | A lista testada; desativa o launcherx por último, depois que o novo launcher (tela inicial) assumiu a tela inicial |

**Quanto teste há por trás:** uma sessão na segunda unidade. Os pacotes da lista foram desativados em três lotes
mais o setupwraith, e o novo launcher foi instalado. Depois de um reinício com a configuração final, o dono
verificou a tecla Início, os quatro botões de apps e a subida do volume no controle real.

## Os botões de apps do controle precisam do launcherx

Com o launcherx desativado como a lista faz, os botões Netflix, YouTube, Prime Video e YouTube Music do controle
Bluetooth (`SONY TV VRC 001`) não fazem nada. Eles são teclas globais encaminhadas ao app de configurações da
Realtek:

| Botão | Scancode | Keycode | Receptor de tecla global |
|---|---|---|---|
| Netflix | 758 | `BUTTON_4` | `com.realtek.advancesetting/.GlobalKeyReceiver` |
| YouTube | 569 | `BUTTON_14` | o mesmo |
| Prime Video | 652 | `BUTTON_2` | o mesmo |
| YouTube Music | 653 | `BUTTON_15` | o mesmo |

`dumpsys window policy | grep -A30 GlobalKey` mostra a tabela. O receptor registra `handlerGlobalkey` e
`Starting packageName = ...` a cada toque e não inicia nada. O `Utils.startApp` dele verifica o recurso de
sistema `com.google.android.feature.AMATI_EXPERIENCE`, que este Google TV tem, e então passa a abertura para o
launcherx com um broadcast `com.google.global_button.ACTION_LAUNCH_APP` para
`launcherx/.globalbutton.GlobalButtonLaunch_Receiver`. Ele só envia esse broadcast quando o receptor pode ser
resolvido, então, com o launcherx desativado, o toque é descartado e nada é registrado como falha.

Responder os botões no novo launcher, em vez disso, precisa de um assistente que filtre teclas. `app_keys` com os
scancodes 758, 569, 652 e 653 e `INPUT_KEY_SERVICE=1` abriram os quatro apps, mas o volume mantido pressionado
passou a avançar um passo por toque. Neste aparelho a tecla de volume nunca chega ao assistente (uma linha de log
em `VolumeKeys.handle` viu o botão Netflix e não o Volume), então `consume_volume_keys` também não consegue
repeti-la.

## Instalar mantendo o launcherx

Mantenha o launcherx ativado e deixe o `HomeKeyService` mandar a tela inicial dele para o novo launcher, com a
filtragem de teclas desligada. Os botões então passam pelo launcherx como faziam antes da limpeza, e a subida do
volume continua.

1. Aplique a lista sem a última linha (launcherx), ou reative o launcherx depois:
   `TV_HOST=<tv-ip> tools/tv.py 'pm enable --user 0 com.google.android.apps.tv.launcherx'`.
2. Instale o launcher sem desativar o original:
   `TV_HOST=<tv-ip> STOCK_LAUNCHER=none RESTORE_KEY_SERVICES=1 launcher/build-and-install.sh`.
   A verificação de tela inicial dele então informa launcherx e sai com 1, o que é esperado com o launcherx
   mantido.
3. Antes do passo 2, defina estes valores em `launcher/app/src/main/res/values/config.xml`:
   `stock_home_redirect` como `com.google.android.apps.tv.launcherx`, `key_filter` como false e
   `restore_key_services` como true.
4. Ative o assistente:
   `tools/tv.py 'settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService'` e
   `tools/tv.py 'settings put secure accessibility_enabled 1'`.

A tecla Início de dentro de um app cai em `com.gathin.tvhome/.MainActivity` (`mFocusedApp`); a tela inicial do
Google TV pisca por um instante antes. Depois de um reinício, a TV iniciou no novo launcher. Não force a parada
do launcher pelas Configurações: isso desvincula o assistente até a tela inicial ser iniciada de novo, e
`restore_key_services` o recoloca nesse momento.

## Outras notas da segunda unidade

- A TV ao vivo é `com.android.tv`; as entradas são `com.realtek.tv.passthrough`, e o botão Entrada vai para
  `com.sony.dtv.smartui`, que continua ativado.
- A tela tinha um tamanho sobreposto de 1920x1080 em um painel 3840x2160 antes de qualquer mudança; deixe assim.
- A depuração de rede só era oferecida como Depuração sem fio. Ela se desligava a cada reinício, e a porta 5555
  abriu apenas com a depuração USB ligada.
- O setupwraith não era dono da rede Wi-Fi (`cname=android.uid.system`), então desativá-lo manteve a TV online.
- Desativar o setupwraith custa a transmissão pelo celular (cast) depois do próximo reinício, como diz o
  comentário da lista.

## Variante 2K: KD-32W830K (apenas inventário)

Uma KD-32W830K de 32 polegadas informa o device `BRAVIA_VU3_2K` no mesmo produto e build (`UKR1.240726.001` /
`386-60842`). O Android a nomeia `BRAVIA VU3`, como o aparelho de 55 polegadas; é o nome do device que as
diferencia. Ela foi lida via ADB com comandos somente de leitura em uma sessão em 13 de novembro de 2026. **Nada
foi desativado e nenhum launcher foi instalado**, então nada disto diz como a lista se comporta neste aparelho.

- Realtek `RTD2873A` (`rtd2885m`), 1.5 GB de RAM (`MemTotal` 1572864 kB) e um swap zram de 900 MB. O painel é
  1920x1080 com uma sobreposição de 1280x720 de fábrica.
- Todos os 21 pacotes de `debloat.txt` e todos os pacotes que o cabeçalho manda manter estão instalados. Apenas
  `com.sony.dtv.b2b.vendorprotocol` veio desativado de fábrica, como na segunda unidade.
- Os candidatos a tela Início e o roteamento das teclas globais batem com os do aparelho de 55 polegadas: launcherx na
  prioridade 2, `RecoveryActivity` do setupwraith na 1. `HELP` vai para `com.sony.dtv.smarthelp` e
  `BUTTON_6` / `BUTTON_12` para `com.sony.dtv.multiscreendemo`, ambos na lista; não se verificou quais botões
  enviam essas teclas.
- A porta 5555 respondeu a `adb connect` com a depuração USB ligada e a Depuração sem fio desligada. Não
  verificado após um reinício.
- Cerca de 15 minutos depois do boot, cerca de 500 MB estavam no swap zram. O maior residente opcional era
  `com.google.android.tts` (PSS médio de 72 MB em 24 horas), que a lista `sony-bravia-vu31` desativa e esta
  lista não cita. Dos pacotes desta lista, apenas `com.sony.dtv.sonyselect` e `com.sony.dtv.multiscreendemo`
  tinham um processo rodando.
