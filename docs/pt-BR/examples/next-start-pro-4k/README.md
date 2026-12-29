> Tradução para o português do Brasil de [examples/next-start-pro-4k/README.md](../../../../examples/next-start-pro-4k/README.md). Em caso de divergência, prevalece a página em inglês.

# Next Start Pro 4K: notas

Box com Google TV 14 vendido na Turquia (Realtek RTD1325, 2 GB). A cadeia na unidade de teste: box → soundbar
Samsung HW-Q990C (entrada HDMI) → projetor Epson LS300 (HDMI ARC). A lista e o cabeçalho dela estão em
[`debloat.txt`](../../../../examples/next-start-pro-4k/debloat.txt).

## Áudio Dolby: engasgos com passthrough, estéreo sem ele

O firmware decodifica Dolby por meio da pilha MS12 da Realtek. Duas configurações do Android e uma configuração
oculta da Realtek decidem o que chega à soundbar.

| Som surround (`encoded_surround_output`) | Saída preferida do MS12 | O que a Q990C recebeu |
|---|---|---|
| Sempre (`2`) | como veio | Dolby Atmos, mas o som engasga cerca de uma vez por segundo no Stremio e no Nuvio |
| Nunca (`1`) | como veio | Sem engasgos, mas PCM de 2 canais ("stereo" na soundbar) |
| Nunca (`1`) | Dolby Digital Plus/Dolby Atmos | **Sem engasgos, Dolby Atmos** |

O que o box registrou no caso com engasgos, enquanto o Stremio reproduzia um stream E-AC3 5.1 Atmos:

- `dumpsys media.audio_flinger`: uma thread de saída `DIRECT` em `AUDIO_FORMAT_E_AC3`, com
  `Timestamp stats ... rate=0.618 jitterMs(... min=-56.8 max=55.2)`. Depois da correção, o mesmo stream mostra
  `rate=1.000 jitterMs(... min=-6.7 max=6.5)`.
- `audio_hw_primary_v5.12.20ms: out_get_presentation_position 5432 out->mRefClock null`, cerca de 260 vezes em
  meio minuto.
- `AudioFlinger: pause because of UNDERRUN, framesReady = 110592, ... mFormat = 0xa000000`.
- `ExoPlaybackException: MediaCodecAudioRenderer error ... audio/eac3 ... format_supported=YES`.

As páginas ocultas são slices servidos por `com.realtek.slices` e mostrados pela slice activity das
Configurações da TV. Elas não aparecem nos menus normais:

```sh
adb shell am start -n com.android.tv.settings/.slice.SliceActivity \
  -d content://com.realtek.slices.sliceprovider/ms12 \
  --es slice_uri content://com.realtek.slices.sliceprovider/ms12
```

`ms12` é "Preferred MS12 output": MAT, Dolby Digital Plus/Dolby Atmos, PCM, DD/AC3. Escolha a segunda entrada
com o controle ou com `input keyevent DPAD_DOWN` e depois `DPAD_CENTER`; o logcat confirma com
`GetAudioMs12OutputMode ... mode=2`. A configuração sobreviveu a dois reinícios na unidade de teste.

Outros caminhos no mesmo provider, encontrados no `RtkSlicesUtils` do APK: `output` (saída HDMI: Auto, Stereo
LPCM 2Ch, bitstream S/PDIF), `hdmi_pcm` (saída HDMI PCM: Stereo, Multichannel), `ddp`, `output_channel_config`,
`audio`, `video`, `display`, `hdr`, `resolution`. Definir `hdmi_pcm` como Multichannel não mudou o aviso de
estéreo na Q990C e não sobreviveu a um reinício, então a lista não depende disso.

## Vídeo

O Epson LS300 é um projetor 1080p que aceita 4K. O EDID do box mostra modos até 2160p60 com HDR10 e
HLG através da soundbar, e com a resolução em Automático ele escolhe 1080p59.94, o modo preferido do projetor.
Corresponder à taxa de quadros do conteúdo vem em Sempre de fábrica.
