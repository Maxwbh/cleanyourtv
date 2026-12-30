> Tradução para o português do Brasil de [docs/devices/acer-ar55ar2851udfl.md](../../devices/acer-ar55ar2851udfl.md). Em caso de divergência, prevalece a página em inglês.

# Acer AR55AR2851UDFL 55" (Android TV 14): primeiras notas de uma segunda unidade

Este Acer do mercado indiano informa device SCBC `R4`, Realtek `rtd2851m`, Android TV 14 (SDK 34),
build `UKR1.260308` / incremental `3272`. Ele é próximo do
[exemplo AR55AR2851UDPRO](../../../examples/acer-ar55ar2851udpro/README.md), mas as escolhas de pacotes
do dono e a troca da tela inicial foram diferentes. As mudanças foram feitas em 2026-10-23, e o
dono relata dois dias de testes até 2026-10-24. Esta ainda não é uma lista de debloat de vários
dias. O dono também relata um desligamento completo e reinício, com a tela Início limpa e os apps funcionando.

## Pacotes desativados nesta unidade

O dono aprovou e desativou os 11 pacotes a seguir com `pm disable-user --user 0`.
Nenhum foi desinstalado. Este é um registro desta unidade, não uma lista para aplicar a toda TV R4:

```text
com.apps.function.gdpr
com.apps.eshow
com.android.tv.feedbackconsent
com.google.android.feedback
com.google.android.partnersetup
com.jio.media.stb.ondemand
com.jio.jiogamestv
com.sonyliv
com.google.android.tvrecommendations
com.google.android.tvlauncher
com.offshore.pikachu
```

YouTube, YouTube Music, FastCast, SCast, Play Movies, TalkBack, Assistant, Chromecast, o atualizador
OTA, HDMI/sintonizador/entrada e os serviços do controle foram mantidos. Em especial,
`com.google.android.tungsten.setupwraith` é dono da rede Wi-Fi salva e foi mantido.
O pacote da TV ao vivo é `com.apps.livetv`. O dock do launcher do dono tem Netflix, YouTube,
Prime Video e JioHotstar.

## Home e verificações de funcionamento

O launcher de referência `com.gathin.tvhome` continuou sendo a tela Início em foco depois que
`com.google.android.tvlauncher` foi desativado e depois de dois **reinícios a quente via ADB**. O dono
verificou a tecla Início física, os quatro apps do dock, HDMI, busca por voz e transmissão (cast).
Depois, o dono relatou um desligamento completo e reinício, com a tela inicial limpa e os apps
ainda funcionando. O estado dos pacotes desativados não foi verificado de forma independente depois
desse boot. O exemplo UDPRO manteve o `tvlauncher` original ativado e usou o `HomeKeyService`; as
trocas de Home das duas unidades foram diferentes nessas observações.

A depuração foi desligada, as autorizações foram revogadas e a TV foi reiniciada. A porta ADB foi
verificada como fechada. O dono relata dois dias de testes e a tela Início e os apps funcionando depois de um
desligamento completo. Um acompanhamento mais longo e a confirmação de que os 11 pacotes continuam
desativados depois desse boot estão pendentes antes de publicar uma lista de debloat de exemplo para o
AR55AR2851UDFL.
