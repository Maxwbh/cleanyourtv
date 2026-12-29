> Tradução para o português do Brasil de [examples/seleco-tv39020hda9smart/README.md](../../../../examples/seleco-tv39020hda9smart/README.md). Em caso de divergência, prevalece a página em inglês.

# Seleco TV39020HDA9SMART 39" (Android TV 9)

Placa Toptech + Zeasn com um Realtek RTK2842P (`rtd285o`). O Android informa o modelo como `AT_SmartScreen`,
painel `13AT204V10_PAS`, firmware `AT_SmartScreen-userdebug 9 RTK2842P eng.arge.20220324.112716`. Testada na
Itália em outubro de 2026: a lista de debloat e o launcher do Clean Your TV como Home.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 14 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Dock, painel Entradas, rótulo e arte do bloco de TV ao vivo, Biblioteca de apps; envie com `tools/theme.sh` |

## Notas sobre esta TV

- **Entradas.** A pílula Entradas abre a barra de fontes da própria TV (`com.toptech.tvmenu/.input.InputActivity`),
  que lista HDMI 1-3, AV e o sintonizador. O bloco de TV ao vivo (`com.toptech.tvmenu`) abre a última fonte
  usada.
- **A tecla Input/Source do controle não faz nada na nova Home.** O firmware a envia ao launcher da Zeasn.
  O assistente InputKeyService do launcher pode assumi-la, mas nesta TV ele fez o Volume + mantido pressionado
  parar de subir progressivamente, então ficou desligado.
- **TV ao vivo e Configurações não são apps leanback aqui**, então só aparecem na tela inicial depois de
  adicionados pela Biblioteca de apps (`app_library` está ligado no `config.json`).
- **Prime Video:** a TV veio com a versão de celular do Prime Video (`com.amazon.avod.thirdpartyclient`,
  instalada em `/data/app`, não faz parte do firmware) em vez do app para TV. A versão de celular é difícil de
  usar com um controle remoto, e a Play não oferece botão de instalar para a versão de TV
  (`com.amazon.amazonvideo.livingroom`) neste firmware. A versão de TV foi instalada à mão no lugar dela e faz
  login com um código em primevideo.com/mytv.
- **O IP da TV mudou depois de um reinício**, então confira antes de reconectar o ADB.
