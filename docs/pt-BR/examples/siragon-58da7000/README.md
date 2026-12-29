> Tradução para o português do Brasil de [examples/siragon-58da7000/README.md](../../../../examples/siragon-58da7000/README.md). Em caso de divergência, prevalece a página em inglês.

# Síragon 58DA7000 (KTC `zhongshan`, MediaTek MT7632)

Notas de hardware e debloat da Síragon 4K de 58" vendida na Venezuela, fabricada pela KTC.

| Campo | Valor observado |
|---|---|
| Marca comercial / fabricante ODM | `Síragon` (Venezuela) / `KTC` |
| String do modelo | `SMART TV` (`ro.product.model`); product `KTC_SIRAGON_4K_SA_21V2` |
| Placa / codinome | MediaTek MT7632 (`ro.board.platform=m7632`), device `zhongshan` |
| Sistema operacional | Android TV 11 (API 30) |
| Build do firmware | `RTM3.211215.203` (2022-05-10), patch de segurança 2022-04-01 |
| Arquitetura / memória | `armeabi-v7a` (runtime de 32 bits), 1.75 GB de RAM visível, eMMC de 8 GB |
| Controle remoto | receptor IR MStar, `/dev/input/event1` |

## Debloat

A [lista de debloat](../../../../examples/siragon-58da7000/debloat.txt) desativa 16 pacotes: as fileiras patrocinadas do Google, os pré-instalados
de feedback e de parceiros, as entradas Play Filmes/Música/Games, o Prime Video pré-instalado, a demonstração
do fabricante, o Freeview Play, o assistente de configuração e o launcher (tela inicial) original. Os pacotes
de menu de fábrica e de console serial da KTC continuam ativados, porque outras placas Siragon passam teclas
de atalho de hardware por eles.

Aplique com `tools/disable.sh` e desfaça com a linha Undo no cabeçalho da lista, que passa
`com.google.android.tvlauncher` (a tela inicial do Android TV neste build, não
`com.google.android.apps.tv.launcherx`).

## Notas sobre debloat e passagem da tela inicial

- **Assistente de configuração:** `com.google.android.tungsten.setupwraith` pode assumir a tela inicial depois
  que o launcher original é desativado, e é o dono do Wi-Fi salvo em builds Google TV. Neste build Android TV
  11, o Wi-Fi sobreviveu a vários reinícios com ele desativado; instale o novo launcher primeiro e depois o
  desative.
- **TV ao vivo e HDMI:** a TV ao vivo é `com.mediatek.wwtv.tvcenter`; a camada de sintonizador/HDMI é
  `com.mediatek.tvinput` mais `com.mediatek.tv.service`. HDMI 1-3, Composite e "TV en vivo" funcionam no
  menu Inputs do launcher com esta lista aplicada.
- **Botões do controle:** o botão YouTube e os coloridos são scancodes IR brutos em `/dev/input/event1`:
  YouTube `379`, vermelho `398`, verde `399`, amarelo `400`, azul `401`. Eles continuam funcionando com os
  serviços de fábrica ativados e podem ser mapeados com `app_keys` no launcher
  (`scan:379:org.smarttube.beta`).
- **Sem atualizador OTA:** este build não tem pacote nem serviço de atualização de firmware. A Play Store e o
  Play Services continuam ativados, então os apps ainda se atualizam.
- **Memória:** 2 GB nominais; cerca de 890 MB de `MemAvailable` em repouso depois da lista, o suficiente para
  um launcher de 4 colunas e um app de streaming.
- **Mantidos de propósito:** Play Store/Services, Google Assistente, Chromecast, Netflix, Bluetooth e
  pareamento do controle, o IME Latin, TalkBack e TTS. Nenhum pacote é desinstalado.
