> Tradução para o português do Brasil de [examples/panasonic-atv-r2/README.md](../../../../examples/panasonic-atv-r2/README.md). Em caso de divergência, prevalece a página em inglês.

# Panasonic ATV R2 (SCBC R2, Android TV 11)

Notas sobre a substituição da tela inicial original neste aparelho pelo launcher (tela inicial) de referência, depois de aplicar
`examples/panasonic-atv-r2/debloat.txt`.

## Ao ligar, a TV volta à última entrada

Depois que o launcher virou Home, a TV abria o `com.android.tv` na vez seguinte em que era ligada, porque estava na
HDMI 1 antes de reiniciar. O log de boot mostrou isso:

```
logcat -b events -d | grep wm_set_resumed_activity
  ... com.realtek.tv.settings/.FallbackHome
  ... com.android.tv/.TvActivity
  ... com.android.tv/.MainActivity
```

O HDMI e o sintonizador são reproduzidos dentro do `com.android.tv`, então o `power_on_home` cobre isso. Defina `power_on_home` como
`true` em `launcher/app/src/main/res/values/config.xml` (ou no `config.json` de um tema) e instale com o
assistente do botão Início:

```bash
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
```

Com isso, o boot seguinte mostrou a TV ao vivo por cerca de quatro segundos antes de a tela inicial voltar, e o assistente continuava
vinculado após a reinicialização. Deixe os dois desligados se você preferir cair na última entrada.

## O custo do assistente: o volume mantido pressionado muda um passo

Com o HomeKeyService vinculado, manter Volume + pressionado no controle real moveu o volume um passo em vez de subir em rampa.
Sem o assistente, havia rampa. É a mesma troca de `docs/devices/tcl-55p71b-g09-key-repeat.md`; o dono
manteve o assistente.

## Botões do controle

Com o launcher original desativado, os botões Início, Input/Source e de apps (Netflix, YouTube) do controle continuaram
funcionando no controle real sem nenhum assistente de teclas: neste build do Android TV, quem os trata é o firmware, não o
launcher original.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/panasonic-atv-r2/debloat.txt
```

Antes disso, coloque de volta a proteção de tela Ambient se quiser (`settings put secure screensaver_components
com.google.android.backdrop/.Backdrop`, e o mesmo para `screensaver_default_component`).
