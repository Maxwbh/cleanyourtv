> Tradução para o português do Brasil de [examples/tcl-55s450g/README.md](../../../../examples/tcl-55s450g/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55S450G

Google TV 11, incremental AR24 (`G03_4K_US_NF_DB`, BeyondTV4). A lista é
[debloat.txt](../../../../examples/tcl-55s450g/debloat.txt). As notas mais longas estão na
[nota do aparelho](../../devices/tcl-55s450g.md).

## Terceira unidade: TCL 43S450G (EUA)

Testada em um TCL 43S450G dos EUA rodando a mesma build Google TV 11 `G03_4K_US_NF_DB` / `BeyondTV4` (`RTD2851M`) (`RP1A.200622.001` incremental `AR24`, patch `2023-03-05`) de 2026-11-28 a 2026-11-29:

- **Posse do Wi-Fi antes de desativar o `setupwraith`:** Diferentemente das duas primeiras unidades, o Wi-Fi salvo na configuração deste 43S450G pertencia a `com.google.android.tungsten.setupwraith`. Esquecer e reconectar a rede Wi-Fi nas Configurações da TV passou a posse para `com.android.tv.settings` (`android.uid.system`), e depois disso desativar o `setupwraith` manteve o Wi-Fi entre reinicializações.
- **Debloat e persistência:** Todos os 25 pacotes ativos em [debloat.txt](../../../../examples/tcl-55s450g/debloat.txt) estavam presentes e continuaram desativados após reiniciar; os apps opcionais desativados por escolha nesta unidade (`com.tcl.channelplus`, `com.google.android.youtube.tvmusic`, `com.sling`, `com.espn.score_center`, `com.hulu.livingroomplus`, mais `com.tcl.ui_mediaCenter`) estão anotados em `debloat.txt`.
- **Launcher e controle:** Instalado o `launcher/build-and-install.sh` com `HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1` e o mapa de teclas G03 de `examples/tcl-g03-google-tv/config.json`. No controle físico, Home, engrenagem, Input, botões de apps e a subida de volume ao segurar funcionaram todos após reiniciar.
- **DNS privado e fechamento do ADB:** O DNS privado funcionou. Depois, a depuração USB foi desligada nas Developer options, as autorizações de depuração USB foram revogadas, a TV foi reiniciada, e a porta 5555 foi confirmada como fechada com `tools/adb-closed.py <tv ip>`.
