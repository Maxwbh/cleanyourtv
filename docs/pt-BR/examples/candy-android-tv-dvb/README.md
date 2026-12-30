> Tradução para o português do Brasil de [examples/candy-android-tv-dvb/README.md](../../../../examples/candy-android-tv-dvb/README.md). Em caso de divergência, prevalece a página em inglês.

# CANDY Android TV DVB (Android TV 14)

Um aparelho Candy fabricado pela Haier sobre uma placa CVTE com um MediaTek m7332, Android TV 14, firmware
UKNV.260408.001, cerca de 1,4 GB de RAM. Ele compartilha a maioria dos pacotes Haier e CVTE com
[o DVB2K](../../../../examples/haier-android-tv-dvb2k/debloat.txt), que roda Android 11 em uma placa diferente, e as notas
daquela lista sobre o controle remoto e os pacotes de fábrica valem aqui também.

## O que foi diferente neste aparelho

- **Um gerenciador de apps da Haier reativa apps na inicialização.** A Netflix, o app de canais FAST, o
  Chromecast, a sincronização de calendário, as fileiras de recomendações e o launcher de conteúdo da Haier
  voltavam depois de cada reinicialização enquanto `com.cvte.haier.tv.appmanager` estava ativado. Com ele
  desativado, o restante da lista se manteve após uma reinicialização. Aplique-o no primeiro lote.
- **A tela inicial original perdeu o ícone de Wi-Fi** depois que
  `com.mediatek.android.leanbacklauncher.partnercustomizer` foi desativado. A conectividade não foi
  afetada, e a pílula de rede do próprio launcher (tela inicial) o substitui.
- **Memória:** o MemAvailable foi de cerca de 450 MB para cerca de 485 MB. A maior parte da RAM pertence ao
  YouTube, ao sistema e ao Play Services.

## Launcher

`launcher/build-and-install.sh` encontrou `com.google.android.tvlauncher` como Início, iniciou o novo
launcher, desativou o original e definiu a tela Início sem nenhum aviso. Uma reinicialização voltou para o novo
launcher. O tema `dock-glass` com a TV ao vivo (`com.mediatek.wwtv.tvcenter`) como primeiro app do dock e
`boot_to_live_tv` ligado funcionou.

## Desfazer

`TV_HOST=<tv ip> tools/restore.sh examples/candy-android-tv-dvb/debloat.txt com.google.android.tvlauncher`
