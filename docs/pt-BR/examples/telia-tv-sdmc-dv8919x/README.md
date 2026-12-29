> Tradução para o português do Brasil de [examples/telia-tv-sdmc-dv8919x/README.md](../../../../examples/telia-tv-sdmc-dv8919x/README.md). Em caso de divergência, prevalece a página em inglês.

# Box Telia TV (SDMC DV8919X-LT)

A box de TV lituana da Telia (mostrada como "Telia TV 984"): SDMC DV8919X-LT (`Telia-LT-STB`, placa `ohm`,
Amlogic S905X4, 4 GB de RAM, userspace `armeabi-v7a` de 32 bits), 25 GB de dados, Google TV sobre Android 14
(SDK 34), build `20260909 release-keys`. Wi-Fi. Usada com debloat por cerca de um mês, ao longo de dezembro de
2026.

## O que faz

A [lista de debloat](../../../../examples/telia-tv-sdmc-dv8919x/debloat.txt) desativa 20 pacotes: feedback e telemetria do Google, configuração de
parceiros, o inicializador de primeira vez, a sincronização do calendário, os pacotes do Privacy Sandbox e do
Health Connect do Android 14, impressão, os provedores de calendário/contatos/dicionário do usuário, as
fileiras de recomendações originais, Play Games, e a exportação de dados do dispositivo, o rastreador de bugs,
o personalizador de parceiro do launcher original e o stub de instalação automática da Play, todos da SDMC.

Ficam comentados na lista, porque cada dono decide (todos estavam desligados nesta unidade): Google TV / Play
Filmes, YouTube, YouTube Music, Disney+, Max/WBD, Netflix e o gerenciador de tokens dele, Assistente, TTS e
TalkBack, o renderizador DLNA, o receiver de informações de hardware da SDMC e o atualizador de firmware
ABUpdater. `com.sdmc.autorunapp` também está comentado e foi mantido ativado aqui: ele inicia o Telia TV ao
ligar. A linha do launcher original também está comentada; o script de instalação o desativa depois que a nova
Home é verificada.

## Aplicar

```sh
TV_HOST=<tv ip> tools/disable.sh examples/telia-tv-sdmc-dv8919x/debloat.txt
```

Desfazer:

```sh
TV_HOST=<tv ip> tools/restore.sh examples/telia-tv-sdmc-dv8919x/debloat.txt com.google.android.tvlauncher
```

Tudo é desativado, nunca desinstalado.

## Launcher e configuração

`config.json` é uma dock de exemplo genérica para esta box (Telia TV) com um `live_tv_package` vazio; os
espaços livres se preenchem a partir da grade, então troque pelos seus próprios apps. Envie-o com
`TV_HOST=<tv ip> tools/theme.sh examples/telia-tv-sdmc-dv8919x`, ou edite
`launcher/app/src/main/res/values/config.xml` antes de compilar. A box não tem sintonizador nem entradas HDMI.
`launcher/build-and-install.sh` parou na verificação da tela Início neste firmware:
`cmd package set-home-activity` imprimiu `Success` enquanto `com.google.android.tvlauncher` ainda estava
ativado (prioridade 2), então o script reverteu para o launcher original. A troca se completou depois que o
tvlauncher foi desativado, com `HOME_KEY_SERVICE=1` como na instalação anterior 3.7
(Home = `com.gathin.tvhome/.MainActivity`, HomeKeyService ativado, WRITE_SECURE_SETTINGS revogada).
`com.google.android.apps.tv.launcherx` não está instalado, o setupwraith não reivindica a tela Início, e o Wi-Fi
salvo pertence a `com.google.uid.shared`, não ao setupwraith. Isso se parece com a peculiaridade de
prioridade anotada para outros aparelhos em `docs/TROUBLESHOOTING.md`; vale uma issue para que o script
consiga lidar com isso.

## Notas desta unidade

- **ADB**: Opções do desenvolvedor > Depuração USB abre a porta 5555 diretamente pelo Wi-Fi
  (`ro.adb.secure=1`, aceite o aviso na tela). Para fechá-la, desligue a Depuração USB e a Depuração de
  rede/ADB; depois de um reinício, tanto `adb_enabled` quanto `adb_wifi_enabled` liam 1. Defina os dois como 0 e
  `tools/adb-closed.py <tv ip>` informa a 5555 recusada.
- **Conferido após reinício**: as 20 linhas ativas continuaram desativadas, a tela Início voltou no launcher do
  CleanYourTV, o Wi-Fi reconectou, e o log de boot foi FallbackHome -> `com.gathin.tvhome` -> `lt.telia.tv`
  (autorunapp) -> Home; buffer de crash vazio. A Play Store atualizou o Play Games durante a sessão e o
  reativou uma vez; desativá-lo de novo se manteve através do reinício.
- **Chromecast mantido**: `com.google.android.apps.mediashell` rodou, o setupwraith ficou (o
  `CastInfoProvider` dele guarda as credenciais do receptor), a box se anunciou como receptor Cast na
  porta 8009. A transmissão pelo celular não foi testada de novo.
- **Controle**: `com.google.android.tv.remote.service` é a ponte física de controle/microfone/IME no Google TV
  14 e foi mantido. Os botões de apps passam por `com.sdmc.GlobalKey`; com o YouTube desativado, o GlobalKey
  pode lançar uma exceção e matar todos os botões de apps até um reinício em boxes SDMC (veja
  `examples/turkcell-tv-plus-4k-box-dv6069y/debloat.txt`). Só as teclas Início e D-pad injetadas foram
  verificadas; os botões físicos do controle não foram.
- **Middleware da SDMC mantido**: `com.sdmc.tms` e `com.sdmc.tms.daemon` (uid de sistema, TR-069,
  UpgradeService, atualização DTV, receiver GLOBAL_BUTTON), todo serviço de hardware e de controle
  `com.sdmc.*` / `com.ref.*`, e `com.droidlogic.*`. `com.sdmc.autorunapp` fica para que o Telia TV abra ao
  ligar. `com.sdmc.hwinfo` (um `.FactoryReceiver`) é uma escolha comentada e nunca foi aberto.
- `wm size` mostrava uma sobrescrita de 1920x1080 em um painel 3840x2160; deixado como foi encontrado.
- `com.ref.devicedataexport` e `com.sdmc.bugtracker` não tinham precedente nas outras listas daqui; os dois
  foram desativados nesta unidade como coleta de dados. `com.sdmc.leakbackcustomer` já aparece em outras listas
  SDMC; `com.sdmc.media.dlna` é uma escolha do dono, comentada.
