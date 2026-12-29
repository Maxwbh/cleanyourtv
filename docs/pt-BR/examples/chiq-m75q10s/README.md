> Tradução para o português do Brasil de [examples/chiq-m75q10s/README.md](../../../../examples/chiq-m75q10s/README.md). Em caso de divergência, prevalece a página em inglês.

# CHiQ M75Q10S: notas e limites do teste

Testado na TV em 2026-11-15, conferido ao longo de duas reinicializações no mesmo dia; não é um teste de vários
dias.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | CHiQ M75Q10S, 75" 4K, unidade do mercado hebraico |
| Modelo Android / product / device | `AI PONT MAX FF` / `G4FFDVB87` / `ventura`, MediaTek `mt5889` |
| Android / API | Google TV 14 / 34 |
| Firmware | `UKNV.260805.001` |
| RAM | `MemTotal: 3744808 kB` |
| Rede | Wi-Fi (`cname=android.uid.system:1000` era dono da rede salva) |
| Início original | `com.google.android.apps.tv.launcherx` |
| Aplicativo de TV ao vivo | `com.mediatek.wwtv.tvcenter` |

## O que a lista faz e o que foi verificado

A lista de debloat desativa 19 pacotes: o ACR da Anoki e os serviços de anúncios/personalização do Android, a loja
e a ajuda da Homwee, o personalizador de fileiras de parceiros e o partnersetup, os serviços em segundo plano de
calendário, saúde, Dynamic System e backup de papel de parede, o Google TTS e os dois pacotes da tela inicial
original (`com.google.android.tungsten.setupwraith` e `com.google.android.apps.tv.launcherx`).
Mais nove foram desativados no aparelho testado por escolha do dono e continuam comentados na lista compartilhada
(Prime Video, Netflix, YouTube Music, Play Games, TalkBack, a proteção de tela ambiente e os três pacotes de
compartilhamento de tela/Miracast).

Duas reinicializações: depois da primeira, `pm list packages -d` listava exatamente o que os lotes enviaram (o
firmware não reativou nada). O Início era o launcher (tela inicial) do repositório
(`cmd package set-home-activity`, depois `mFocusedApp` de `dumpsys activity activities`); a tela inicial original
e o assistente de configuração foram desativados depois, com `tools/disable.sh` e sua proteção do Início. Depois
da segunda reinicialização, foram conferidos o HDMI, a TV ao vivo, o YouTube a partir de um bloco do dock, a
navegação com o D-pad e o Início, o Input e o volume do controle. As capturas de tela da TV ao vivo saem pretas
(camada de vídeo protegido), como nas notas da CHiQ mtk5867.

A `RecoveryActivity` do setupwraith aparecia como `enabled=false` de fábrica, mas o pacote inteiro ainda precisou
ser desativado: só com o launcherx fora, o Início caía nele, o mesmo que examples/chiq-gtvu65 relata. A rede Wi-Fi
salva mostrava `cname=android.uid.system:1000`, não o do setupwraith, então não foi preciso esquecer nada antes.

## Teclas do controle neste firmware

`dumpsys window policy` mapeia as teclas globais do controle para receivers ativados que a lista mantém:
STAR/POUND/CLEAR/BUTTON_2 para `com.gdch.gameoptimiser`, a maioria das outras para
`com.homwee.factory.FactoryKeyReciver` e o dispatcher de hotkeys da MediaTek, KEYCODE_STEM_1 para
`com.mstar.netflixobserver.NetflixKeyReceiver` (que abre o com.netflix.ninja, que morre com a linha comentada da
Netflix) e os pares KEYCODE_SETTINGS/TV_INPUT para
`com.mediatek.tv.service/com.mediatek.hotkey.dispatcher`.

Com o launcherx desativado e sem assistente de teclas: Início, Input e as teclas de volume continuam funcionando;
o botão de engrenagem do controle, o toque longo em Início (KEYCODE_ALL_APPS), as teclas
GUIDE/PROFILE_SWITCH/MACRO_1 e a tecla Netflix não fazem nada. O dono recusou o assistente de teclas
(`HOME_KEY_SERVICE=1 launcher/build-and-install.sh`, `-HomeKeyService` no PowerShell) por causa da troca com a
rampa de volume (docs/devices/tcl-55p71b-g09-key-repeat.md); a tecla de engrenagem precisa desse assistente
(`settings_key_keycodes` 17 ou 83) do mesmo jeito que examples/sharp-aquos-tve23a a mapeia.

## Dock

Quatro vagas no dock (TiviMate `ar.tvplayer.tv`, Stremio, SmartTube, YouTube), com a biblioteca de aplicativos
ligada, definidas em `launcher/app/src/main/res/values/config.xml` antes de compilar. O tema Twilight da pasta
`themes/twilight` do repositório foi enviado depois com a ferramenta de temas, e sai de novo com o reset da mesma
ferramenta.

## Desfazer

```sh
TV_HOST=<tv ip> tools/restore.sh examples/chiq-m75q10s/debloat.txt com.google.android.apps.tv.launcherx
```

Depois, as linhas comentadas de tudo que você também desativou do bloco de escolha do dono, e
`tools/theme.ps1 -Reset` se houver um tema ativo.

## Limites do teste

Conferido no mesmo dia: a troca de HDMI e TV ao vivo pelo menu Inputs do launcher, o YouTube a partir de um bloco
do dock, o D-pad a partir de todas as bordas, o Início, o Input e o volume mantido pressionado no controle de
verdade, a entrada de voz com o botão do microfone, um `sync` + espera antes de cada reinicialização e, depois de
tudo, a Depuração USB, a Depuração de rede/ADB e a Depuração sem fio desligadas com as autorizações revogadas:
`tools/adb-closed.py` informou a porta 5555 e a porta da Depuração sem fio fechadas, e depois de um desligamento
completo ambas continuaram fechadas. Não verificado: uma busca de canais, o pareamento Bluetooth de um controle
novo, vários dias de uso, nem o que o firmware abre ao ligar com o ADB fechado (a nota do DEXP AI PONT,
examples/dexp-a651, relata TV ao vivo lá; `power_on_home` no `config.xml` do launcher
(`launcher/app/src/main/res/values/config.xml`), com `HOME_KEY_SERVICE=1`, cobre isso se desejado).
