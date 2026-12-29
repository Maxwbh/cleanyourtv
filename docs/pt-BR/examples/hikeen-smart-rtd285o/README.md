> Tradução para o português do Brasil de [examples/hikeen-smart-rtd285o/README.md](../../../../examples/hikeen-smart-rtd285o/README.md). Em caso de divergência, prevalece a página em inglês.

# Smart TV Hikeen (Realtek RTD285O, Android TV 9)

Uma smart TV de marca branca: o próprio aparelho informa apenas "Smart" / "SmartTV"; "Hikeen" é o fabricante (OEM) cujos
pacotes (`com.hikeen.*`, `cn.zeasn.overseas.tv.hikeen.orion`) o firmware traz. O launcher "orion" da
Zeasn é o Início original. A lista de debloat desativa 12 pacotes; outros 14 - os apps pré-instalados
deste proprietário, a transmissão e a voz - estão comentados para o leitor escolher.

## Particularidades desta placa

- **Sem capturas de tela**: o `screencap` grava um arquivo de 0 byte em todos os apps deste firmware (TV ao vivo, Home,
  diálogos do sistema). Verifique uma mudança com `tools/tv.py 'dumpsys window | grep mCurrentFocus'` em vez disso.
- **O ADB está aberto para qualquer um**: build userdebug, `ro.adb.secure` não definido — a porta 5555 responde sem
  pedido "Allow" enquanto a depuração está ligada. Feche a depuração quando a sessão terminar.
- **Configurações** é `com.hikeen.settings`; `com.android.tv.settings` não tem entrada de launcher neste
  build. O config.json da pasta coloca o app de configurações da Hikeen na biblioteca do launcher
  (`library_apps`) e o fixa na dock.
- **Uma linha precisa de ajuda**: `tools/disable.sh` pula
  `com.google.android.leanbacklauncher.recommendations` neste firmware, porque o dumpsys dele não imprime
  o bloco de permissões para a verificação de driver de entrada. Depois de um reinício com as entradas verificadas, rode a
  lista de novo com `TVINPUT_ALLOW=1` para pegar essa linha.
- Os dois overlays RRO da Zeasn não são listados: desativar os apps base deles os deixa inertes.
- Nunca inicie `com.hikeen.factorymenu` nem os pacotes `com.factory.*` nesta placa.

Desfazer:

    TV_HOST=<tv ip> tools/restore.sh examples/hikeen-smart-rtd285o/debloat.txt com.zeasn.oriontv.open.launcher

## JVC LT-58N785 (segunda lista)

O mesmo firmware (`PTT1.190222.001`, Realtek `rtd285o`), vendido como JVC LT-58N785 (`SmartTV-D58A212`).
A lista dele é `examples/hikeen-smart-rtd285o/debloat-jvc-lt-58n785.txt`: as linhas da primeira lista que se aplicam,
mais dez sobras do Android, mantendo a proteção de tela de fotos. Ela foi aplicada em uma sessão e depois usada
por um dia (Netflix, YouTube e Prime Video, sem nada reativado), com reinícios e vários ciclos de energia a frio.

- **As capturas de tela funcionam** nesta unidade em apps e no novo launcher; só o Início original da Zeasn voltava vazio.
- **Developer options fica oculto** mesmo com o ADB ligado de fábrica, e se oculta de novo depois de um ciclo de energia
  a frio. Nas Configurações do Android TV (a pílula Configurações do launcher), Device Preferences → About → pressione
  Build 7 vezes traz a opção de volta em Device Preferences; o app SettingCenter da Hikeen não tem essa entrada.
  `tools/tv.py 'settings put global development_settings_enabled 1'` também a mostra, até a próxima partida a frio.
  Depuração USB desligada ali mais um ciclo de energia a frio fechou a porta 5555.
- **Um ciclo de energia a frio começa na última entrada de TV** (AV1 na unidade testada), não na tela inicial: cerca de 1,4 s
  depois que o Início está de pé, o firmware inicia `com.android.tv/.MainActivity` na última entrada. Um reinício por ADB
  não faz isso. Nenhuma opção de menu muda. Só `power_on_home_always` dispara cedo demais, e o
  `HomeKeyService` com `key_filter` ligado impede que uma tecla de volume mantida pressionada repita. O que funcionou nesta unidade:
  `power_on_home` e `power_on_home_always` true, `key_filter` false e `HOME_KEY_SERVICE=1`, com a
  correção do launcher na #4176 (sem ela, toda entrada escolhida no menu Inputs nos primeiros 3 minutos voltava
  para a tela inicial).

Desfazer:

    TV_HOST=<tv ip> tools/restore.sh examples/hikeen-smart-rtd285o/debloat-jvc-lt-58n785.txt com.zeasn.oriontv.open.launcher
