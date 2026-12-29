> Tradução para o português do Brasil de [examples/sony-kd-43x8200e/README.md](../../../../examples/sony-kd-43x8200e/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KD-43X8200E

- **Modelo:** Sony BRAVIA KD-43X8200E (2017), região APAC
- **Placa / SoC:** MediaTek MT5891
- **Dispositivo / produto:** `BRAVIA_ATV2` / `BRAVIA_ATV2_PA` (informa o modelo `BRAVIA_4K_GB`)
- **Build do firmware:** `Sony/BRAVIA_ATV2_PA/BRAVIA_ATV2:9/PTT1.190515.001.S54/672201:user/release-keys`
- **Versão do Android:** Android TV 9 (API 28, Pie)

## Status

**Aplicado em 2026-12-06 e reiniciado duas vezes nesta unidade.** As 23 linhas abaixo foram aplicadas em
dois lotes com uma captura de tela entre eles, depois `launcher/build-and-install.ps1` instalou o
CleanYourTV 3.6 e desativou o launcher (tela inicial) original por último. Depois das duas reinicializações,
o conjunto desativado estava inalterado (26 pacotes desligados na TV: estes 23, os dois que já vinham
desativados de fábrica e `com.google.android.tvlauncher`), a tela Início voltou em `com.gathin.tvhome`, o Wi-Fi
reconectou sozinho, e o menu Entradas, o Action Menu e as Configurações continuaram funcionando. Nada foi
reativado.

O conjunto de pacotes é o `BRAVIA_ATV2` de 2017 de [`sony-bravia-4k-gb`](../../../../examples/sony-bravia-4k-gb/),
[`sony-bravia-4k-gb-us`](../../../../examples/sony-bravia-4k-gb-us/) e [`sony-xbr-x900e`](../../../../examples/sony-xbr-x900e/), que
informam a mesma build `S54`, conferido nome por nome com `pm list packages` neste aparelho. Ainda não houve
semanas de convivência: acrescente aqui qualquer coisa que se descubra fazer falta.

## O que coincide com as listas existentes

A união das seis pastas Sony Android TV 9 em `examples/` cita 59 pacotes. Todos estão instalados neste
aparelho, exceto `com.sony.dtv.promos` (promoções "My BRAVIA", ausente no firmware PA),
`com.google.android.music` e `com.google.android.inputmethod.japanese`. Portanto, o conjunto de pacotes é o
mesmo que os aparelhos europeus, dos EUA e brasileiros de 2017 informam; só os extras regionais diferem.

## Notas desta unidade

- **Launcher original:** `com.google.android.tvlauncher`, filtro `HOME` com prioridade 2.
- **Fallback:** `com.sony.dtv.settings.system.FallbackHome` em `com.android.tv.settings`, prioridade -1000.
  Um launcher de terceiros que não consegue iniciar cai nas configurações da Sony, não em um loop de
  inicialização.
- **Ordem da troca da Home:** `cmd package set-home-activity` informa sucesso enquanto o launcher original
  ainda vence por prioridade, então ele só é desativado depois que o novo launcher foi aberto e visto na
  tela. `launcher/build-and-install.ps1` faz isso por último. Esta lista nunca cita o launcher original,
  então nada precisa ser reaplicado depois da troca.
- **Dono do Wi-Fi:** `dumpsys wifi` mostra `cname=android.uid.system:1000`, então nenhum pacote listado é
  dono da rede salva, e desativar um não pode tirar a TV do Wi-Fi.
- **Entradas da TV:** `android.permission.TV_INPUT_HARDWARE` é detida por `com.sony.dtv.tvinput.external`,
  `com.sony.dtv.tvinput.tuner` e `com.sony.dtv.smarthomesettings`. O último é o falso positivo conhecido
  (o app de configuração "Works with Alexa"), que `tools/disable.sh` pula só por causa dessa permissão.
- **TV ao vivo / HDMI:** `com.sony.dtv.tvx` abre todas as entradas, então `live_tv_package` aponta para ele
  e ele continua ativado. Oculte `com.sony.dtv.tvx` e `com.sony.dtv.tvxlauncher.programguide` no
  `config.xml` se você não tem antena.
- **Já desativados de fábrica:** `com.sony.dtv.kenhchonloc`, `com.sony.dtv.notifybravia`. Nenhum dos dois
  está na lista, então `tools/restore.sh` os deixa desligados.
- **Armazenamento:** 5,8 GB livres de 8,2 GB em `/data`, então `pm trim-caches` não é necessário antes da
  compilação.
- **Capturas de tela:** 1920x1080 por projeto, e vazias enquanto uma entrada HDMI ou a TV ao vivo está na
  tela. Aperte Início antes do `screencap`.
- **Controle:** `com.sony.dtv.scrums.action` trata o botão físico ACTION MENU e continua ativado.
  Desativar `com.google.android.tv.remote.service` custa o botão do microfone do controle, além do controle
  pelo app do celular, então essa linha fica desligada por padrão aqui.

## Launcher nesta unidade

CleanYourTV 3.6 (`com.gathin.tvhome`) compilado a partir de `launcher/`, instalado com
`launcher\build-and-install.ps1` e verificado como Início ao longo de duas reinicializações. O `config.json`
da pasta traz o layout desta unidade e pode ser enviado sem recompilar:

```powershell
powershell -ExecutionPolicy Bypass -File tools\theme.ps1 -TvHost <tv ip> examples\sony-kd-43x8200e
```

- `dock_apps`: YouTube, Netflix, Prime Video, JioHotstar, nessa ordem.
- `app_library`: `true`, então todos os apps instalados continuam acessíveis (VLC, File Manager, Send Files
  to TV, o scanner Bluetooth e os pré-instalados estão todos na biblioteca).
- `hidden_apps`: `com.sony.dtv.tvx` e `com.sony.dtv.tvxlauncher.programguide` ficam fora da grade da tela
  inicial, mas continuam na biblioteca.
- `live_tv_package`: `com.sony.dtv.tvx`.

A tecla Início, o menu Entradas, o botão Action Menu e as Configurações foram verificados no controle real
depois da troca.

## Como aplicar

```powershell
powershell -ExecutionPolicy Bypass -File tools\disable.ps1 -TvHost <tv ip> examples\sony-kd-43x8200e\debloat.txt
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost <tv ip>
```

Para desfazer:

```powershell
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost <tv ip> examples\sony-kd-43x8200e\debloat.txt
```

Quando terminar, feche o ADB de rede na TV: **Developer options → ADB debugging off** (Opções do
desenvolvedor → Depuração ADB desligada), revogue as autorizações de depuração USB, reinicie e confirme que
a porta recusa conexões:

```powershell
tools\venv\Scripts\python.exe -I tools\adb-closed.py <tv ip>
```

Só conta quando a ferramenta diz "closed". A porta 5555 é em texto puro; `docs/DOS-AND-DONTS.md` exige que
ela esteja fechada quando o trabalho terminar.

## Espelho público

A mesma pasta, mais as notas de configuração deste aparelho, está espelhada em
<https://github.com/nrv-96/cleanyourtv-sony-kd-43x8200e>.
