> Tradução para o português do Brasil de [docs/devices/hdplus-ip-tv-stick-sei900hdplus.md](../../devices/hdplus-ip-tv-stick-sei900hdplus.md). Em caso de divergência, prevalece a página em inglês.

# HD+ IP TV-Stick (SEI Robotics `SEI900HDPLUS`, Android TV 14): sem perfil no app, e a troca de Home bloqueada

Lido do próprio relatório Clean Your TV do proprietário em 2026-11-16 (app 0.4.8, completo),
[registrado como #4056](https://github.com/Gathin23/cleanyourtv/issues/4056). O app não encontrou perfil para
o aparelho e não executou a etapa da tela Início, e nada no relatório é uma tentativa de desativação: esta é uma
nota de estado observado, não uma lista, e não existe pasta `examples/` para o box.

## Identifique o aparelho

| Campo | Valor observado |
|---|---|
| Modelo comercial | `HD+ IP TV-Stick`, marca `HD_PLUS` |
| Fabricante | SEI Robotics, device `SEI900HDPLUS` |
| Plataforma | Amlogic / Droidlogic (`com.droidlogic.*`, `com.amlogic.tv.overlay.matchcontent`), com o middleware NES da SEI (`com.nes.*`) |
| Android / SDK | 14 / 34, build `HD_PLUS/SEI900HDPLUS/SEI900HDPLUS:14/UKG3.250826.001/6974:user/release-keys` |
| Google Play services | presente, segundo o relatório |
| Home de fábrica | Android TV (Leanback) |
| Apps de sistema lidos | 128 |
| Relatório lido em | 2026-11-16 |

## O que o app fez neste aparelho

- `Profile: none` - a resposta dele para um aparelho no qual não tem nada a desativar. Nenhum pacote está
  registrado como desativado pelo app nesta leitura.
- `Home switch: blocked WIZARD_STAYS_ON`, portanto a etapa de troca não foi executada.
- A tela Início foi resolvida para `com.google.android.tvlauncher/.MainActivity` com prioridade 2. O único outro
  pretendente na leitura é `com.android.tv.settings/.system.FallbackHome` em -1000, que é a atividade de
  recuperação e não uma tela inicial.
- `com.google.android.tungsten.setupwraith` - o assistente de configuração - está instalado e seu estado é
  `default`, mas não responde a nenhuma atividade HOME nesta leitura. O token do app cita o assistente; o
  motivo pelo qual o app o protege é uma regra do próprio app, e o relatório não imprime esse motivo, então
  esta página não tenta adivinhar.

## O que isso significa para uma lista aqui

- Nada nesta página diz quais pacotes o box pode perder. Não há lista, e o relatório não contém nenhuma
  tentativa de `pm disable-user` da qual se possa ler uma recusa.
- Os serviços `com.nes.*` colocam o box na família do [eSTREAM4K SEI500L](estream4k-sei500l.md) e dos
  [boxes waipu.tv](waipu-tv-stick.md), onde todo `pm disable-user` responde `This command is illegal!` e os
  pacotes são suspensos em vez disso. Essa é a primeira coisa a tentar nesta build também, um pacote por vez,
  antes que uma lista seja escrita a partir dela.
- A tela Início original responde com prioridade 2 sem nada utilizável atrás, que é o estado em que
  `tools/disable.sh` pula uma linha que desativa o launcher original até que o substituto seja a Home. Uma
  lista para este box precisa ser aplicada depois do launcher, não antes.

## O que o aparelho informa sobre si mesmo

- Já desativado quando o relatório foi lido: `com.amazon.amazonvideo.livingroom` (`disabled-user`). O
  relatório não diz quem o desativou.
- A configuração de pré-instalação é da SEI (`android.autoinstalls.config.sei`), e o box traz aplicativos da
  própria SEI: `com.nes.blerc`, `com.nes.bugreportsender`, `com.nes.coreservice`,
  `com.nes.leanbacklauncher.partnercustomizer`, `com.nes.remoteota.one`, `com.nes.remoteota.six`,
  `com.nes.remoteota.two` e `com.nes.tvglobalkeyhandler`.
- O aplicativo da própria operadora é `de.hdplus.iptvapp.androidtv`; HDMI e IR são atendidos por
  `com.sei.hdmi.services` e `com.standard.irtvcontrol`.
- A pilha do próprio Android TV está lá, como de costume: Play Store (`com.android.vending` no estado
  `enabled`), Play services, `com.google.android.katniss`, `com.google.android.tvrecommendations` (também
  `enabled`), `com.google.android.tvsetup.partnercustomizer`, Netflix e seu gerenciador de tokens, Play
  Games, o spooler de impressão e `com.google.android.feedback`.

## O que esta nota não é

A leitura do box feita pelo próprio relatório, uma vez, sem nenhum pacote desativado e sem launcher
instalado. Ela não nomeia os outros dez apps que o relatório deixou sem nome, não executa nada de novo para
esta página e não é uma recomendação para este firmware.
