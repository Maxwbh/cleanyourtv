> Tradução para o português do Brasil de [examples/noblex-shinjuku/README.md](../../../../examples/noblex-shinjuku/README.md). Em caso de divergência, prevalece a página em inglês.

# Noblex NoblexTV (shinjuku): saída óptica e volume

Notas de uma segunda NoblexTV (Skyworth, codinome `shinjuku`, MediaTek m5621, Android TV 11, build
`RTO9.230812.001`), que passou por debloat com [`debloat.txt`](../../../../examples/noblex-shinjuku/debloat.txt) e usa o `launcher/` como Home. Elas tratam do som
pela saída óptica (S/PDIF), medido via ADB em 2026-11-13.

## A saída óptica ignora o volume da TV

Com caixas de som ou um DAC na saída óptica, as teclas de volume do controle não mudam nada ali:

- O Android vê um único dispositivo de saída, `speaker`. As teclas de volume só movem `STREAM_MUSIC`, e o HAL de áudio o aplica
  apenas aos alto-falantes da TV; o S/PDIF sai em um nível fixo (`dumpsys media.audio_flinger` mostra volume mestre
  1.0 e nenhuma atenuação no mix).
- Nas configurações de som, **Speakers: External audio system** apenas define esse volume como 0. O próximo Vol+ traz os
  alto-falantes da TV de volta. A única outra opção são os alto-falantes da TV.
- **Digital output** precisa ser **PCM** para qualquer uma das opções abaixo: um fluxo codificado (passthrough) não pode ser atenuado na
  TV.
- As teclas de volume nunca chegam aos apps nem a um filtro de teclas de acessibilidade: `adjustStreamVolume() - always send ... to CEC`
  no logcat, o sistema as encaminha direto ao AudioService.

## O que chega ao mix do Android

| Fonte | Caminho | Um app consegue mudar o nível? |
|---|---|---|
| Netflix, YouTube | thread do mixer `AudioOut_D`, PCM | Sim |
| Disney+ (E-AC3 5.1) | thread `OFFLOAD`, `DIRECT\|COMPRESS_OFFLOAD`, formato `0x0A000001`: decodificado no chip | Não assim que começa; veja abaixo |
| HDMI, AV, TV ao vivo | `AudioPatch device:hdmi-in -> device:speaker`, "No software bridge" | Não: é um patch de hardware |

Definir os formatos de som surround como None (`settings put global encoded_surround_output 1`; `settings put global encoded_surround_output 0` volta para Auto) ou desligar o Dolby Atmos
no Disney+ não o tirou da saída offload, e manter as saídas diretas ocupadas com outro app só fez
ele parar com `AudioTrack init failed`. O que funciona: ativar um efeito não offloadable no mix de saída enquanto a faixa
toca. O Android invalida a faixa em offload (`AudioTrack write failed: -6` no app) e o media3 se recupera
reabrindo-a como PCM 5.1 na thread do mixer `AudioOut_D`, depois de uma breve pausa para buffering.

## Outras notas

- Este aparelho veio com o `com.google.android.tungsten.setupwraith` instalado, mas ele não reivindica a Home: depois que
  o `launcher/` foi instalado, só o `com.android.tv.settings/.system.FallbackHome` restou além dele. A rede Wi-Fi
  salva pertence ao uid compartilhado do Google, não ao setupwraith.
- A interface roda em 1280x720 (`wm size` sem override); o vídeo dos apps, do HDMI e da TV ao vivo é desenhado no
  plano de vídeo separado.
