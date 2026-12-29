> Tradução para o português do Brasil de [examples/kivi-65u710kb/README.md](../../../../examples/kivi-65u710kb/README.md). Em caso de divergência, prevalece a página em inglês.

# KIVI 65U710KB

- **Modelo:** KIVI 65U710KB, vendido como "KIVI 4K Android TV"; `MTCMSD6886EU_KIVI`, dispositivo
  `bangbae`, MediaTek m7322, 1,3 GB de RAM.
- **Sistema:** Android TV 11 (SDK 30), firmware `RTO8.260427.001`, patch de segurança 2025-11-01.
- **Testado:** debloat por ADB em 2026-10-26 e usado por várias semanas, incluindo
  reinicializações. A lista desativa 48 pacotes; nada é desinstalado. O launcher (tela inicial) substituto
  foi confirmado como Início antes de `com.google.android.tvlauncher` ser desativado.
- **Irmão:** o mesmo fingerprint e build do
  [KIVI 43U740NB](../../../../examples/kivi-43u740nb/debloat.txt), a lista conservadora para este firmware. Esta
  unidade vai além e também desliga o YouTube, o Prime Video, o Play Games e os stubs de manutenção,
  então tem pasta própria. Os seis pacotes que a lista da de 43 polegadas mantém para a tecla Input, o
  pareamento Bluetooth e os ajustes de imagem estão desligados aqui também, e o controle **KIVI RC20** deste
  aparelho continuou funcionando: Input, um controle Bluetooth após um ciclo completo de energia, os ajustes
  de imagem após uma reinicialização e um pendrive USB. O aparelho de 43 polegadas vem com um controle
  diferente, então o conselho de manter os pacotes vale para aquele controle.
- **Controle remoto:** KIVI RC20. A tecla Netflix é tratada dentro de `com.mediatek.tv.service`; com o Netflix
  desligado, ela trava o serviço de TV e os controles deslizantes de imagem e som param de ter efeito até
  uma reinicialização, por isso a lista deixa o Netflix ativado. Detalhes e como voltar:
  [docs/devices/kivi-65u710kb.md](../../devices/kivi-65u710kb.md).
- **Gêmeo de placa:** a mesma placa `bangbae` do
  [Hitachi 65QLEDSM20](../../../../examples/hitachi-65qledsm20/debloat.txt); aquela lista mantém
  `fusion.android.tv.demo` e `com.mediatek.testpq`, e nenhum dos dois foi necessário aqui.

A lista mantém o HDMI, o sintonizador e a TV ao vivo, o Assistente e o microfone do controle, o Chromecast,
o Bluetooth, o teclado na tela, o GMS/WebView, o armazenamento USB, a Play Store e o Netflix.
O YouTube, o Prime Video, o Play Games e o player USB da MediaTek estão desligados por escolha.
