> Tradução para o português do Brasil de [examples/hisense-40e2f/README.md](../../../../examples/hisense-40e2f/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 40E2F (VIDAA_TV / MTK9255), China, Android 9

Aparelho Vidaa/WASU do mercado chinês, Android 9 (SDK 28), build `PPR2.180905.006.A1` / `02.02.60.01`, sem
serviços do Google. A [lista de debloat](../../../../examples/hisense-40e2f/debloat.txt) desativa 22 pacotes: anúncios e telemetria da Hisense, toda a
pilha de voz, o menu de hotel e um aplicativo de demonstração. Ela deixa o atualizador OTA ligado; neste aparelho
ele estava desligado por escolha do próprio dono.

O que continua ativado, e por quê:

- `com.jamdeo.tv.vod`, o Início original do VIDAA. Nesta placa ele também atende a passagem da fonte de entrada,
  então continua ativado mesmo com um launcher (tela inicial) substituto definido como Início. Em um boot a frio,
  o próprio firmware o inicia a partir do `uid 0`, alguns segundos antes de o Início substituto aparecer na
  frente; o botão liga/desliga do controle é modo de espera e não mostra esse flash. Veja a nota abaixo.
- `com.jamdeo.tv.livetv` e `com.jamdeo.tv.service`. O `dumpsys tv_input` não lista nenhuma entrada neste build,
  então o painel de fontes do próprio aplicativo de TV ao vivo é o caminho para HDMI 1 e 2.
- `com.hisense.tv.tiletransition`. Desativá-lo faz a troca HDMI 1/HDMI 2 parar de funcionar: o
  `AppTransitionManager` se vincula ao `TileAnimationService` dele. Testado nesta unidade, e reativado.
- Toda a parte de transmissão (`com.multiscreen.airplay`, `com.hisense.wifidisplay`,
  `com.hisense.multiscreen.screenhelper`, `com.ms.weshare`). A transmissão precisa de uma configuração na própria
  TV; a nota abaixo diz qual e por que um aplicativo não pode defini-la.

As observações sobre HDMI/entrada, transmissão e Início deste build estão em
[docs/devices/hisense-40e2f.md](../../devices/hisense-40e2f.md).

Aplicada em 2026-11-28 em pequenos lotes, com uma captura de tela depois de cada um, conferida após
reinicialização quatro vezes; as verificações de HDMI, TV ao vivo, transmissão e controle do dono passaram depois.
Ela ainda não foi usada por uma semana.
