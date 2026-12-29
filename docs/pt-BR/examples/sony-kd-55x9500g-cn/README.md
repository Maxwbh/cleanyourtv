> Tradução para o português do Brasil de [examples/sony-kd-55x9500g-cn/README.md](../../../../examples/sony-kd-55x9500g-cn/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KD-55X9500G — firmware da China

Testado na KD-55X9500G de varejo, informada pelo Android como `BRAVIA 4K UR2`,
produto `BRAVIA_UR2_4K_CN`, Android 10 / API 29,
firmware `QTG3.200305.006.S97 662301`.

Esta é uma lista conservadora específica para a China. O
[exemplo UR2](../../../../examples/sony-bravia-4k-ur2/debloat.txt) existente descreve o firmware UC/EU;
a unidade chinesa tem um launcher original e um conjunto de aplicativos diferentes.

- As sete entradas em `debloat.txt` foram desativadas em 2026-10-21. O dono
  confirmou uso normal no dia a dia em 2026-10-26, sem que nenhuma dessas entradas
  precisasse ser reativada.
- O launcher personalizado testado foi o v2.5, definido como Início padrão. O reinício
  preservou a tela Início padrão e os estados dos pacotes desativados. Confirmados funcionando: botões físicos
  Home, D-pad, OK, Voltar, Settings e Input, verificações de reprodução de áudio e vídeo, e manter
  pressionado OK no botão Settings do launcher.
- A tela Início original é `com.dangbei.TVHomeLauncher`, mantida ativada como alternativa.
  Use `STOCK_LAUNCHER=none` ao compilar/instalar para preservar essa escolha.
- Defina `live_tv_package` como `com.sony.dtv.tvx`. Mantenha-o, assim como os serviços de entrada de TV:
  o TVX cuida do HDMI, além da reprodução de televisão.
- A lista preserva atualizações de firmware, rede, teclados, controle/Bluetooth,
  apps de streaming, voz e pacotes de transmissão embutidos. A transmissão embutida e
  a voz não foram validadas como parte desta lista.

Apps adicionais removidos depois por preferência pessoal não fazem parte desta
lista de desativação compartilhada. Nenhum pacote central do Android está listado.

Contexto e relato de instalação: [discussão #589](https://github.com/Gathin23/cleanyourtv/discussions/589).
