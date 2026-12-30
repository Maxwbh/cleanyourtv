> Tradução para o português do Brasil de [examples/skyworth-7s60-a5/README.md](../../../../examples/skyworth-7s60-a5/README.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 7S60_A5 (Coocaa OS, mercado chinês, Android 8)

Skyworth 7S60_A5, placa 6A658B (`sky8S34`, armeabi-v7a, cerca de 1,9 GB de RAM), Coocaa OS no Android 8.0,
build `OPR5.170623.014` / `022.008.220`. As duas metades funcionam: a lista de debloat e o launcher (tela
inicial) Clean Your TV como Início. O Coocaa OS é o que a Skyworth entrega nos aparelhos do mercado chinês, e
ele não entrega o Início do jeito que o Android TV entrega, então o launcher precisa de três passos extras,
explicados abaixo.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Anúncios, push, relatórios de uso, instalador automático e pré-instalados do Coocaa; agrupados e comentados |
| `config.json` | Menu Inputs a partir da lista de fontes do próprio Coocaa, o painel de fontes como alternativa, uma dock |

Todos os comandos são executados a partir da raiz do repositório. O ADB por rede na porta 5555 já estava
ligado; aceite o aviso de autorização na TV na primeira vez.

```bash
export TV_HOST=<tv-ip>
PY=tools/venv/bin/python
```

## Por que o Coocaa OS precisa de mais do que o build-and-install.sh

- **O Início é uma propriedade, não uma intent.** A tecla Início e o fluxo de inicialização abrem o que
  `persist.service.homepage.pkg` / `.cls` indicar (o `com.tianci.system` as lê), e não a resolução de HOME do
  Android; o Início original (`com.tianci.movieplatform`) não declara nenhuma atividade HOME. O shell consegue
  fazer `setprop` delas.
- **O `com.tianci.system` as redefine em toda inicialização**: para `com.ccos.tv.homepage/.LaunchActivity`
  quando há um pacote com esse nome instalado (um pacote de página inicial do Coocaa), senão para o Início
  original. Então o Início passa por um pequeno app shim com esse nome de pacote, cuja única tela abre o
  launcher: [coocaa-home-shim](https://github.com/VincentYe123/coocaa-home-shim).
- **O gerenciador de memória do Coocaa força a parada de apps de terceiros** cerca de dois segundos depois que
  saem da tela. Ele poupa pacotes cuja segunda parte é `coocaa`, `skyworth`, `tianci` ou `android`. Um
  launcher instalado como `com.gathin.tvhome` é morto assim que um app abre, e o Voltar desse app então cai no
  Início original. Compile-o como `com.coocaa.tvhome` com a propriedade existente
  `launcherApplicationId`; o namespace Java continua `com.gathin.tvhome`.
- **O fluxo de inicialização do Coocaa abre o próprio Início original** assim que o vídeo de inicialização
  termina, digam o que disserem as propriedades. O shim vigia isso durante os primeiros dois minutos após a
  inicialização e pede ao `com.tianci.system` para ir ao Início (o Coocaa bloqueia inícios de atividade a
  partir de apps em segundo plano). Com o Início original desativado, que é o último passo, isso não acontece
  mais.
- **O framework pode sobrescrever as propriedades de página inicial na inicialização** com as strings literais
  `home[0]` / `home[1]`. A tecla Início então não faz nada. O Shim 2.1 grava este pacote de volta nas
  propriedades na inicialização, antes de pedir ao sistema para ir ao Início. O Coocaa também desativa os
  receptores de inicialização de terceiros; abrir o shim reativa o dele.

## Instalar

1. Faça o debloat e depois compile e instale o launcher com o nome de pacote aceito pelo Coocaa:

   ```bash
   tools/disable.sh examples/skyworth-7s60-a5/debloat.txt
   (cd launcher && ./gradlew assembleRelease -PlauncherApplicationId=com.coocaa.tvhome)
   "$PY" -I tools/b64push.py launcher/app/build/outputs/apk/release/app-release.apk /data/local/tmp/tvhome.apk
   "$PY" -I tools/tv.py 'pm install -r /data/local/tmp/tvhome.apk; rm -f /data/local/tmp/tvhome.apk'
   "$PY" -I tools/tv.py 'am start -W -n com.coocaa.tvhome/com.gathin.tvhome.MainActivity'
   ```

2. Envie o `config.json` (o `tools/theme.sh` presume `com.gathin.tvhome`, então envie à mão) e
   reinicie o launcher:

   ```bash
   "$PY" -I tools/b64push.py examples/skyworth-7s60-a5/config.json /sdcard/Android/data/com.coocaa.tvhome/files/config.json
   "$PY" -I tools/tv.py 'am force-stop com.coocaa.tvhome; am start -n com.coocaa.tvhome/com.gathin.tvhome.MainActivity'
   ```

3. Instale o shim (APK das [releases](https://github.com/VincentYe123/coocaa-home-shim/releases) dele,
   ou compile-o), aponte o Início para ele e pressione Início:

   ```bash
   "$PY" -I tools/b64push.py coocaa-home-shim.apk /data/local/tmp/shim.apk
   "$PY" -I tools/tv.py 'pm install -r /data/local/tmp/shim.apk; rm -f /data/local/tmp/shim.apk'
   "$PY" -I tools/tv.py 'setprop persist.service.homepage.pkg com.ccos.tv.homepage; setprop persist.service.homepage.cls com.ccos.tv.homepage.LaunchActivity; input keyevent KEYCODE_HOME'
   ```

   Agora o Início deve abrir o novo launcher, a partir de qualquer app. Reinicie a TV uma vez e confira se ela
   também sobe no novo launcher (o Início original pode aparecer por alguns segundos antes).

4. Depois desative o Início original. Sem ele, o fluxo de inicialização não tem mais o que abrir:

   ```bash
   "$PY" -I tools/tv.py 'pm disable-user --user 0 com.tianci.movieplatform'
   ```

   Depois disso, a TV subiu no novo launcher cerca de 26 segundos após ligar, sem nenhum Início original
   no meio.

Opcional: `com.coocaa.screensaver` (SDK de anúncios) está na lista; a proteção de tela de relógio do
launcher pode assumir o lugar dela:

```bash
"$PY" -I tools/tv.py 'settings put secure screensaver_components com.coocaa.tvhome/com.gathin.tvhome.ClockDream; settings put secure screensaver_enabled 1'
```

## Entradas

O Coocaa OS não registra nada no `TvInputManager`. Com `coocaa_sources` ligado, o menu Inputs lista as
fontes que o `com.skyworth.tv` informa (HDMI 1, HDMI 2, AV, o sintonizador), com os nomes que a TV lhes dá,
e a troca passa pelo `com.skyworth.tv` do mesmo jeito que o painel Source dele faz. Se essa lista
não puder ser lida, a pílula Inputs abre a central de controle do Coocaa na fileira de fontes
(`source_panel_*`, com `control_center_command=100`), que é o que o botão Source do controle mostra.

## Problemas conhecidos

- O framework grava `home[0]` / `home[1]` nas propriedades de página inicial em algumas inicializações. O
  Shim 2.1 se recoloca. Com um shim mais antigo, execute de novo a linha do `setprop` do passo 3.
- A TV não tem bateria de relógio e começa em 1970-01-01 08:00 até a hora da rede chegar, alguns segundos
  após a inicialização, então o relógio do launcher pode mostrar 08:00 por um instante.
- `com.coocaa.sky.ccapi` e `com.tianci.user` são os apps de pagamento e de conta do Coocaa: a compra de
  assinaturas do Coocaa e o login na conta param de funcionar enquanto estiverem desativados.

## Desfazer

```bash
"$PY" -I tools/tv.py 'pm enable com.tianci.movieplatform; pm uninstall com.ccos.tv.homepage'
"$PY" -I tools/tv.py 'setprop persist.service.homepage.pkg com.tianci.movieplatform; setprop persist.service.homepage.cls com.coocaa.homepage.vast.HomePageActivity; input keyevent KEYCODE_HOME'
tools/restore.sh examples/skyworth-7s60-a5/debloat.txt com.tianci.movieplatform
```

O shim precisa sair primeiro: enquanto estiver instalado, o `com.tianci.system` aponta o Início de volta para
ele em toda inicialização. Depois remova o launcher com `pm uninstall com.coocaa.tvhome`, se quiser.
