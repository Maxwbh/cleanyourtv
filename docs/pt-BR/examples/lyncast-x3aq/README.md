> Tradução para o português do Brasil de [examples/lyncast-x3aq/README.md](../../../../examples/lyncast-x3aq/README.md). Em caso de divergência, prevalece a página em inglês.

# LYNCAST X3AQ (Allwinner H726, Android TV 14)

Projetor Android TV com LuminaOS em um SoC Allwinner H726 (`sun50iw15p1`).

A especificação de hardware, o comportamento do ADB do fornecedor e as notas de debloat seguro estão na [nota do aparelho](../../devices/lyncast-x3aq-allwinner-h726.md).

- **Launcher**: o CleanYourTV substitui o LuminaOS (`com.htc.luminaos`) como Início padrão via `cmd package set-home-activity com.gathin.tvhome/.MainActivity`. O LuminaOS precisa continuar ativado para preservar a correção trapezoidal, o pareamento do controle e os manipuladores de hardware de fábrica.
- **Foco automático**: gerenciado pelo `com.hysd.vafocus` (motor de foco por câmera ChuangFei Vision). Precisa ser mantido.
- **Entrada HDMI**: gerenciada pelo `com.softwinner.awsource`. Precisa ser mantida.
- **Loja de apps**: o Droid-ify (`com.looker.droidify`) funciona com navegação completa pelo direcional (D-pad) no Android TV Leanback.
- **Comportamento do ADB**: o firmware original força ativamente `adb_enabled = 0` no SettingsProvider; contornar essa restrição do fornecedor exige o provisionamento externo de chaves, fora do escopo sem root deste projeto.
