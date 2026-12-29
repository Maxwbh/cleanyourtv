> Tradução para o português do Brasil de [docs/devices/tcl-beyondtv4-uk-ar05.md](../../devices/tcl-beyondtv4-uk-ar05.md). Em caso de divergência, prevalece a página em inglês.

# TCL Smart TV Pro, Freeview Play do Reino Unido (BeyondTV4 / BeyondTV6, AR05), Android TV 11

A partir do relato de @seancondev na #1110: uma sessão em um aparelho, um debloat de 11 pacotes em quatro
lotes com uma captura de tela depois de cada um, e então uma reinicialização. Os pacotes estão em
[`examples/tcl-beyondtv4-uk/debloat.txt`](../../../examples/tcl-beyondtv4-uk/debloat.txt).
Esta nota registra o que difere neste firmware em relação à lista
[`tcl-50c725k`](../../../examples/tcl-50c725k/debloat.txt), que é a mesma plataforma em uma build posterior.

| Campo | Valor observado |
|---|---|
| `ro.product.model` / device / product | `Smart TV Pro` / `BeyondTV4` / `BeyondTV6` |
| Placa | `rtd288o`, 2 GB |
| Android / API | Android TV 11 / 30 |
| Build | `RP1A.200622.001` / `AR05` (`TCL/BeyondTV6/BeyondTV4:11/RP1A.200622.001/AR05:user/release-keys`) |
| Região | Reino Unido, Freeview Play |
| Launcher original | `com.google.android.tvlauncher` |
| TV ao vivo / entradas | `com.tcl.tv` / `com.tcl.tvinput` |

Os 15 pacotes `uk.co.freeview.*` e `tv.wuaki.apptv` já vinham desativados de fábrica.

## O que difere da lista AR10

- **Os apps de mídia pedem `TV_INPUT_HARDWARE`.** No AR05, `com.tcl.gallery`, `com.tcl.imageplayer`,
  `com.tcl.audioplayer`, `com.tcl.videoplayer`, `com.tcl.ui_mediaCenter` e `com.tcl.t_solo` a pedem, e o
  script de desativação em PowerShell os pulou por causa dessa verificação. A lista AR10 desativa
  `com.tcl.gallery`; nesta build ele foi mantido ativado.
- **`com.tcl.system.server` reativa pacotes a cada inicialização.** Ele tem
  `CHANGE_COMPONENT_ENABLED_STATE` e um `BootReceiver`, e reativou o Play Movies, o YouTube Music, o Play
  Games, o backdrop, o Mensagens, a Câmera e o spooler de impressão depois de cada reinicialização.
  Mantenha `com.tcl.system.server` ativado mesmo assim: ele está na linha de nunca desativar da lista AR10.
  Esses sete foram reativados e, em vez disso, impedidos de rodar em segundo plano:

  ```bash
  tools/venv/bin/python -I tools/tv.py 'cmd appops set <package> RUN_ANY_IN_BACKGROUND ignore'
  # undo: cmd appops set <package> RUN_ANY_IN_BACKGROUND allow
  ```

- **A palavra de ativação do Assistente segura o caminho do microfone.** `dumpsys audio` mostrou
  `src:HOTWORD` e `ECHO_REFERENCE` mantidos permanentemente por `com.google.android.katniss`, com cerca de
  28% de um núcleo, embora `pm list features` não tenha `android.hardware.microphone` neste aparelho.
  Transmitir `HOTWORD_DISABLE` não faz nada aqui (uma Activity trata isso), e nem
  `HotwordSilentToggleActivity --ez enable false`, `am force-stop` ou
  `cmd appops set ... RECORD_AUDIO ignore` o pararam. Revogar a permissão parou (de 28% para 0,4% de um
  núcleo):

  ```bash
  tools/venv/bin/python -I tools/tv.py 'pm revoke com.google.android.katniss android.permission.RECORD_AUDIO'
  # undo: pm grant com.google.android.katniss android.permission.RECORD_AUDIO
  ```

  A busca por voz pelo controle precisa dessa permissão, então deixe-a se você usa o botão do microfone.

## Launcher

Compilado com `launcher/build-and-install.ps1`, com a tela Início passada depois da verificação. Dock: Netflix,
Prime Video, YouTube, Play Store; `live_tv_package` `com.tcl.tv`; um tema com `reduced_motion: true` e
`focus_overshoot: false`.

## Verificado e não verificado

Depois da reinicialização, todos os 11 pacotes continuavam desativados, a tela Início era o launcher substituto, o
Wi-Fi estava ativo, o buffer de falhas estava vazio, quatro entradas HDMI estavam listadas, a TV ao vivo
abriu pelo menu Entradas e a Play Store abriu e voltou para a Início. O proprietário confirmou Início,
Input/Source, a engrenagem, Netflix e YouTube no controle real, e que manter o Volume + pressionado ainda
sobe continuamente.

Não verificado: imagem e som por HDMI com uma fonte ao vivo e recepção do sintonizador.
