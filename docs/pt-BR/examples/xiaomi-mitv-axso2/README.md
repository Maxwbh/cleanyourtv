> Tradução para o português do Brasil de [examples/xiaomi-mitv-axso2/README.md](../../../../examples/xiaomi-mitv-axso2/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-AXSO2: notas de uma segunda unidade

Uma segunda MiTV-AXSO2 (`dangalUHD`, Índia) no mesmo firmware do cabeçalho do `debloat.txt`, PI.6432, Android TV 9
(SDK 28). A lista em si não mudou: esta unidade rodou as linhas ativas dela, aplicadas em cinco pequenos lotes,
com uma captura de tela depois de cada um, mais escolhas pessoais que ficam fora da lista compartilhada (Mi Cast e
Miracast). Rodou-as por uma tarde, não pelos vários dias que uma mudança de lista exige, então estas são notas, e
não alterações.

## O que se manteve nesta unidade

- **Todos os pacotes continuaram desativados após uma reinicialização.** `pm list packages -d` depois do `reboot`
  correspondia ao que foi desativado; o firmware não reativou nada.
- **A troca do Início foi limpa.** O `launcher/build-and-install.sh` encontrou `com.google.android.tvlauncher`
  como Início, iniciou o novo launcher (tela inicial), desativou o original e definiu o Início sem
  `STOCK_LAUNCHER` nem `FORCE_HOME`. Depois, apenas `com.android.tv.settings/.system.FallbackHome` pretendia o
  HOME, além do novo launcher.
- **Ao ligar, aparece o novo Início.** `logcat -b events` mostrou `FallbackHome` e depois o launcher; a TV ao vivo
  não tomou a tela, então nem `power_on_home` nem `boot_to_live_tv` foram necessários.
- **O controle não precisa de assistente de teclas.** Sem `HomeKeyService` nem `InputKeyService` ativados, os
  botões de verdade Início, Netflix, Prime Video, Assistant (microfone), Settings e Voltar fizeram o que deveriam,
  e um Volume Up mantido ainda fazia rampa.
- **Menu Inputs:** HDMI1, HDMI2, HDMI3, AV e Live TV (`com.android.tv`, como diz o cabeçalho da lista).

## Cuidado com

- **O setupwraith é dono da rede Wi-Fi salva aqui.** `dumpsys wifi | grep -o 'cname=[^ ]*'` imprimiu
  `cname=com.google.android.tungsten.setupwraith`. A lista não toca no setupwraith, e ele precisa continuar
  ativado em uma unidade configurada como esta: desativá-lo apaga a rede, e a TV sai do Wi-Fi e do ADB.
- **A pílula do Wi-Fi diz "Wi-Fi", não o nome da rede,** mesmo com `ACCESS_FINE_LOCATION` concedida: o Android 9
  oculta o nome enquanto a opção Localização da TV está desligada, o que aqui é o padrão.
- **O armazenamento era diferente do da primeira unidade:** esta tinha cerca de 3,7 GB livres em `/data`, não os
  600 MB que o cabeçalho menciona, então a nota sobre o erro 1008 da Play Store pode não valer para toda unidade.

## Configurações de som

O painel Sound (`com.droidlogic.tv.soundeffectsettings`, mantido) guarda seus valores em `settings list global`
como `sound_effect_sound_mode`, `sound_effect_sound_mode_eq`, `sound_effect_treble`, `sound_effect_bass`,
`sound_effect_surround`, `sound_effect_agc_on`, `sound_effect_dialog_clarity` e `virtual_surround`, todos nos
padrões em uma unidade que ninguém tinha ajustado: modo 0, treble, bass e balance em 50, surround, AGC e clareza
de diálogo desligados. Como um modo escolhido no painel se traduz nessas chaves não foi descoberto aqui.

## Outra unidade com Android 9 (PI.6432)

Outra `dangalUHD` no mesmo firmware Android 9, configurada em 17 de dezembro de 2026. Teste no mesmo dia, mais o
acompanhamento do dia seguinte abaixo, então estas são notas e a lista não muda. 31 pacotes foram desativados,
contando o launcher original; os 31 continuaram desativados após uma reinicialização e a TV iniciou no novo
Início.

- **O sistema é dono da rede Wi-Fi salva aqui**, e não o setupwraith como na unidade acima: `dumpsys wifi`
  imprimiu `cname=android.uid.system:1000`. Faça essa verificação no seu próprio aparelho; o setupwraith também
  foi deixado ativado aqui.
- **Fora da lista, desativado aqui sem problemas:** `com.google.android.partnersetup`, que
  `examples/xiaomi-mitv-axso2-android11/debloat.txt` também tem.
- **Espelhamento de tela desligado:** com `com.mitv.milinkservice`, `com.xiaomi.mitv.smartshare` e
  `com.xiaomi.wfdsinkhelperservice` desativados, o `com.google.android.apps.mediashell` (Chromecast) ainda estava
  rodando e a porta 8009 ainda aberta depois da reinicialização. A transmissão a partir de um celular não foi
  testada.
- **Não existem nesta unidade:** `com.google.android.music`, `com.tcl.browser`, `com.xiaomitv.sonyliv` e
  `com.zee5.xiaomiTV`. `com.google.android.youtube.tvmusic` e o atualizador foram deixados ativados.
- **Um bloco no Início para um set-top box no HDMI 1:** em `config.xml`, tire `com.android.tv` de `hidden_apps`,
  adicione-o a `dock_apps` e adicione
  `com.android.tv=input:com.droidlogic.tvinput/.services.Hdmi1InputService/HW5` a `launch_actions`. Verificado
  pela entrada que a TV selecionou, não pela imagem.
- **No dia seguinte, o atualizador foi desativado, como a lista faz.** `com.xiaomi.mitv.updateservice`, deixado
  ativado no primeiro dia acima, foi desativado; o Início e o controle estavam bem, e uma reinicialização abriu o
  novo Início.
- **Três entradas da lista existem apenas em `/data/app` neste firmware:** `co.sensara.tv.mitv`,
  `com.mitv.tvhome.mitvplus` e `android.autoinstalls.config.xiaomi.amelie`. Elas não são aplicativos de sistema
  ali e foram deixadas desativadas como as demais.

## Firmware Android 11 (`RTT0.211201.001.1150`)

Uma terceira unidade, uma Mi TV 4X de 43" vendida na Índia (`L43M4-4AIN`), roda Android 11 (SDK 30, 2 GB de RAM,
cerca de 4,4 GB em `/data`) em vez do firmware Android 9 acima. Testada por três dias.

- **A lista se aplica como está.** As entradas que o build não tem (o guia da Sensara, Play Music, a câmera e a
  galeria do Android, o navegador da TCL, uma cópia antiga do Zee5 e a configuração de autoinstalação da Xiaomi)
  são puladas pelo `tools/disable.sh`; as demais foram desativadas sem problemas e continuaram desativadas após uma
  reinicialização.
- **A TV ao vivo é `com.android.tv`**, como diz o cabeçalho: defina `live_tv_package` com ele e oculte-o em
  `launcher/app/src/main/res/values/config.xml`.
- **A troca do Início foi limpa.** `com.google.android.tvlauncher` era o Início; o
  `launcher/build-and-install.sh` o desativou depois que o novo launcher foi confirmado, sem substituição. A rede
  Wi-Fi salva pertence ao sistema aqui, não ao setupwraith, então nada se perdeu.
- **Diferente da unidade com Android 9, o assistente de teclas do Início custa a repetição ao manter
  pressionado.** Com `HOME_KEY_SERVICE=1` (necessário para o botão Apps e para `power_on_home`), manter Volume Up
  pressionado andava um passo por toque em vez de fazer rampa. Sem o assistente, os botões Início, Netflix, Prime
  Video, JioHotstar, fonte e Google funcionaram todos; apenas o botão Apps não fazia nada.
- **Uma reinicialização abria a última entrada HDMI.** O firmware inicia a TV ao vivo na entrada lembrada
  (`tv_current_inputid` nas configurações `system`). Mudar a própria configuração de entrada ao ligar da TV
  resolveu, sem assistente e sem ADB.
- **A RAM é apertada:** cerca de 150 MB livres com o JioHotstar aberto. Uma vez, ao abrir pelo controle, o
  launcher voltou para o Início e não foi possível reproduzir; o processo do aplicativo é encerrado em segundo
  plano e inicia a frio, o que leva cerca de 5 s para desenhar.
