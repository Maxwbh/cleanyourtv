> Tradução para o português do Brasil de [examples/sony-kd-49x8000g-hk/README.md](../../../../examples/sony-kd-49x8000g-hk/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KD-49X8000G (Hong Kong)

- **Modelo:** Sony BRAVIA KD-49X8000G (região de Hong Kong, `BRAVIA_ATV3_4K_HK`)
- **Placa / SoC:** MediaTek quad-core (família MT5891 / MT5893), a mesma plataforma de `examples/sony-kd-43x8000g`
- **Build do firmware:** `BRAVIA_ATV3_4K_HK-user 9 PTT1.190515.001.S54 672201 release-keys`
- **Versão do Android:** Android TV 9 (API 28, Pie)
- **Testado em:** o próprio aparelho da casa, debloat e launcher de referência ambos conferidos após reinicialização

## Notas

- **Launcher (tela inicial) original:** `com.google.android.tvlauncher`, desativado somente depois que o launcher
  de referência foi confirmado como Início.
- **Conjunto de aplicativos da região:** o firmware de HK vem com mais pré-instalados que a lista irmã da região
  APAC (`examples/sony-kd-43x8000g`): Amazon Prime Video, Mango TV, um aplicativo de anime de Taiwan e três
  aplicativos separados de espelhamento de tela, além dos mesmos pacotes da Sony/Samba/B2B/MediaTek. Veja o
  cabeçalho do `debloat.txt` para saber exatamente o que foi desativado e o que foi mantido de propósito.
- **Entradas da TV e HDMI:** HDMI 1-4, ARC e o sintonizador são tratados por `com.sony.dtv.tvx` e
  `com.sony.dtv.tvinput.*`, deixados intocados. A pílula Inputs do launcher de referência lê essa lista
  diretamente, com a TV ao vivo ligada a `com.sony.dtv.tvx` no `live_tv_package` do `config.xml`.
- **Posse do Wi-Fi:** `dumpsys wifi` mostra o Wi-Fi pertencente ao sistema Android, não ao assistente de
  configuração, então a limpeza e a desativação do launcher original não afetaram a conectividade.
- **Mantidos de propósito:** Netflix, YouTube, Chromecast integrado (mediashell), Spotify, Disney+, Google
  Assistant (`com.google.android.katniss`, para o botão de microfone do controle), Play Store/Services, TalkBack,
  o teclado na tela e o serviço de atualização de sistema da Sony.

## Reativando um aplicativo desativado

Tudo foi desativado com `pm disable-user`, nunca desinstalado, então qualquer pacote pode voltar:

```bash
# One package:
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --batch <<< "pm enable --user 0 <package>"

# The whole list this TV got:
TV_HOST=<tv ip> tools/restore.sh examples/sony-kd-49x8000g-hk/debloat.txt
```

O `restore.sh` reativa todos os pacotes do arquivo, inclusive os que você comentar depois, então ele é um
desfazer para esta lista exata. Para trazer de volta apenas um ou dois aplicativos, comente as linhas deles em
`debloat.txt` e rode o `restore.sh` de novo no arquivo inteiro, ou ative-os diretamente com `pm enable` como
acima e deixe o arquivo como um registro do que você mudou.

## Mudando a ordem do dock

O dock tem 5 vagas: `com.netflix.ninja`, `com.google.android.youtube.tv`, `com.disney.disneyplus` e
`com.spotify.tv.android` estão fixados, e a 5ª vaga é preenchida automaticamente com o próximo aplicativo da grade
(`fill_dock: true`), atualmente a Google Play Store.

Para mudar a ordem ou trocar um aplicativo, edite a lista `dock_apps` de `~/my-theme/config.json` (nomes de
pacotes, na ordem desejada) e envie de novo:

```bash
TV_HOST=<tv ip> tools/theme.sh ~/my-theme
```

Para fixar um 5º aplicativo em vez de deixá-lo ser preenchido automaticamente, adicione o nome do pacote dele como
a 4ª entrada de `dock_apps`. Para ocultar totalmente um aplicativo da grade (como foi feito aqui com o navegador
original, `com.vewd.core.integration.dia`), adicione o nome do pacote a `hidden_apps`.

Os nomes dos pacotes de tudo que está instalado podem ser listados com:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --batch <<< "pm list packages -3"
```

## Mudando o papel de parede

O fundo é uma sobreposição de tema, não faz parte do build do launcher, então pode ser mudado sem recompilar nem
reinstalar nada:

```bash
# Replace the picture:
cp /path/to/your/image.jpg ~/my-theme/wallpaper.jpg
TV_HOST=<tv ip> tools/theme.sh ~/my-theme

# Back to plain black, no picture:
TV_HOST=<tv ip> tools/theme.sh --reset
```

O `~/my-theme/config.json` atualmente define:

```json
{
  "dock_apps": ["com.netflix.ninja", "com.google.android.youtube.tv", "com.disney.disneyplus", "com.spotify.tv.android"],
  "hidden_apps": ["com.sony.dtv.tvx", "com.sony.dtv.tvxlauncher.programguide", "com.vewd.core.integration.dia"],
  "columns": 5,
  "wallpaper": true,
  "wallpaper_dim": 35
}
```

`wallpaper_dim` (0-90) escurece a imagem para que o relógio, as pílulas e o dock continuem legíveis; aumente ou
diminua a gosto. A lista completa de chaves que um tema pode definir, incluindo papéis de parede rotativos e
fundos conforme a hora do dia, está em `themes/README.md`.

## Recompilando o launcher a partir do código-fonte

Só é necessário depois de uma mudança no código, não para ajustes de configuração ou papel de parede:

```bash
cd launcher
TV_HOST=<tv ip> ./build-and-install.sh
```

O script primeiro confere o nível de SDK do Android da TV contra o `minSdk` do launcher, compila o APK de
release, envia e instala, inicia-o e confirma que o Início é resolvido para ele antes de desativar o launcher
original, e reverte automaticamente se algum passo falhar.

## Fechando o ADB depois

Este aparelho só expõe a Depuração USB com uma porta fixa de ADB de rede (5555), não a Depuração sem fio
(`adb_wifi_enabled` ficou `null` o tempo todo). Quando terminar:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --batch <<< "settings put global adb_enabled 0"
# power-cycle the TV, then:
tools/venv/bin/python -I tools/adb-closed.py <tv ip>
```

Só conta o `adb-closed.py` informar a porta fechada; a chave da Depuração USB aparecer desligada na tela não é
prova por si só.
