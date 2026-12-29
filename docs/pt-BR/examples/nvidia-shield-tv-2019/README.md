> Tradução para o português do Brasil de [examples/nvidia-shield-tv-2019/README.md](../../../../examples/nvidia-shield-tv-2019/README.md). Em caso de divergência, prevalece a página em inglês.

# NVIDIA SHIELD Android TV (2019) — codinome `sif`

| | |
|---|---|
| SO | Android TV 11 / SDK 30 (não é Google TV) |
| Firmware | `RQ1A.210105.003.7825199_4387.0822` |
| Hardware | ~1,9 GB de RAM (`MemTotal`), `/data` de 5 GB — o modelo tubo de 2 GB / 8 GB, não o Pro de 3 GB / 16 GB |
| Launcher original | `com.google.android.tvlauncher` (Android TV) |
| Pacotes | 139 instalados, só `com.nvidia.benchmarkblocker` desativado de fábrica |

`config.json` é o dock que esta unidade usa — Plex, VidHub, Hami Video, YouTube, com
`com.google.android.tv` (Live Channels) como o item de TV ao vivo. Envie-o sem recompilar o launcher:

```bash
TV_HOST=<tv ip> tools/theme.sh examples/nvidia-shield-tv-2019
```

O `debloat.txt` desta pasta lista `com.google.android.tv` (Live Channels), mas o `tools/disable.sh` o mantém
ativado: ele responde ao intent `VIEW` de canal, então a proteção de manipuladores pula a linha, e um item da
lista nem sempre é o que uma execução aplica. Nada precisa ser comentado para este dock — o `config.json` o
define como o item de TV ao vivo, e aplicar a lista o deixa ligado. Para abrir mão do Live Channels mesmo
assim, execute `pm disable-user --user 0 com.google.android.tv` depois que o resto da lista tiver sido
aplicado, que é o que o próprio cabeçalho da lista diz.

## Trocar a tecla Início é um único passo aqui

O `launcher/build-and-install.sh` faz isso: ele instala o launcher e depois desativa o original, que é tudo o
que a troca precisa neste box:

```bash
pm disable-user --user 0 com.google.android.tvlauncher
```

`com.google.android.tungsten.setupwraith` **está** instalado neste firmware, mas não declara
`CATEGORY_HOME`, então — ao contrário do TCL G08 — ele nunca disputa a tecla Início e não precisa ser
desativado. Depois que o launcher original é desativado, o launcher personalizado é o único candidato a HOME e
vence imediatamente. `cmd package set-home-activity` também não faz nada aqui: imprime `Success` e não muda
nada, então `pm disable-user` é o mecanismo que de fato funciona.

## Notas

- **O nome do pacote do VidHub não revela nada: é `com.oumi.utility.media.hub`.** Nada no nome do pacote,
  no caminho do APK ou no `dumpsys` diz "VidHub" — ele foi identificado abrindo a activity e olhando a tela.
  Não saia procurando um pacote `*vidhub*`; não existe.
- **A pílula de Wi-Fi mostra `Ethernet`** quando o box está em uma conexão com fio — o launcher informa o tipo
  de conexão ativa, nem sempre o nome de uma rede.
- **O menu Entradas fica quase vazio** — o SHIELD não tem entradas HDMI, então só aparece o Live Channels
  (`com.google.android.tv`, definido como `live_tv_package`).
- Os pacotes `com.nvidia.*` que a lista não toca são os que estão por trás do hardware — pareamento do
  controle, localizador do controle, áudio, CEC. Deixe-os em paz e não os desative à mão. A lista desativa 17
  pacotes `com.nvidia.*` no `debloat.txt`: telemetria e `diagtools`, registro do produto, os testes de fábrica,
  os programas de boas-vindas e beta, `com.nvidia.tegrazone3` (a fileira NVIDIA Games) e o trio de
  compartilhamento de rede (`com.nvidia.shield.nas`, `...smbserver`, `...smbauth`), então "Transfer files over
  local network" sai junto com eles; comente esses três se você usa isso. O trio de atualização de firmware
  está comentado, então as atualizações continuam ligadas.

## Ajustes aplicados

- **Escalas de animação definidas como `0.5`** — `window_animation_scale`, `transition_animation_scale` e
  `animator_duration_scale`. A interface e o controle ficam visivelmente mais ágeis:

  ```bash
  settings put global window_animation_scale 0.5
  settings put global transition_animation_scale 0.5
  settings put global animator_duration_scale 0.5
  ```

  O `tools/restore.sh` devolve esses valores a `1.0` (fábrica), então reaplique depois de uma restauração.

- **Deliberadamente não feito — `match_content_frame_rate`.** O SHIELD expõe isso em
  Settings → Display & Sound, e gravar a configuração segura diretamente pode ser sobrescrito pela interface da
  própria NVIDIA. Mude lá se o judder em 24p incomodar você.
- **Deliberadamente não feito — escala da tela.** `wm size` já informa
  `Physical size: 3840x2160 / Override size: 1920x1080`, que é o design normal da NVIDIA: uma interface em
  1080p que muda a saída para 4K no conteúdo. Forçar uma interface 4K deixa tudo mais lento e menor, então
  predefinições que fazem isso são um retrocesso, não um ajuste.

## Restaure

```bash
TV_HOST=<tv ip> tools/restore.sh examples/nvidia-shield-tv-2019/debloat.txt com.google.android.tvlauncher
```

Depois aperte Home — o launcher original do Android TV volta.
