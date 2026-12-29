> Tradução para o português do Brasil de [examples/haier-h75s5ug/README.md](../../../../examples/haier-h75s5ug/README.md). Em caso de divergência, prevalece a página em inglês.

# Haier H75S5UG (Android TV 14)

Uma Haier de 75 polegadas na plataforma Haier/CVTE `dupont` (produto `HaierATVT32DVB`), MediaTek m7332, Android TV 14,
firmware UKNV.260408.001, cerca de 1,4 GB de RAM. A [nota da plataforma](../../devices/haier-haieratvt32dvb.md)
descreve o mesmo produto e build em uma unidade que tinha sido modificada antes de ser sondada; este aparelho foi limpo
a partir do original, com um backup primeiro, um pressionamento no controle real depois de cada um dos quatro lotes e duas reinicializações. O
[irmão da Candy](../../../../examples/candy-android-tv-dvb/debloat.txt) compartilha a maioria dos pacotes Haier e CVTE.

## O que foi diferente neste aparelho

- **Mantenha o `com.haier.apps`.** O botão Shahid do controle passa por `com.haier.apps/.ShahidActivity`, então
  desativá-lo como app promocional, como fazem outras listas da Haier, deixa esse botão morto.
- **O controle, rastreado botão por botão:**

  | Botão | Tratado por |
  |---|---|
  | Netflix (`KEYCODE_STEM_1`) | `com.mediatek.tv.service` (NetflixKeyReceiver) |
  | Casa azul (`KEYCODE_MEDIA_EJECT`) | despachante de teclas de atalho da MediaTek → `com.haier.apps/.EvoSmartActivity` → uma tela de privacidade da Zeasn |
  | Shahid | `com.haier.apps/.ShahidActivity` |
  | TV, Input | `com.mediatek.wwtv.tvcenter` |
  | Engrenagem, favorito | `com.haier.tv.hmagicboard` |

  O botão da casa azul não abre nada útil por padrão; `app_keys` com `KEYCODE_MEDIA_EJECT` e o assistente de teclas
  podem apontá-lo para um app.
- **Só o `set-home-activity` não muda a tela inicial.** Ele imprime Success e não muda nada enquanto o
  `com.google.android.tvlauncher` está ativado, porque esse launcher (tela inicial) detém o HOME com prioridade 2.
  O `launcher/build-and-install.sh` o desativa depois de confirmar o novo launcher, e então a tela inicial muda.
- **O `com.google.android.tvrecommendations` volta a cada boot**, com o gerenciador de apps do boot já desligado.
  Ele continua na lista: com a tela inicial original desativada, não tem nada para mostrar.
- **O `com.at.factory.factorymanager` pisca na tela por menos de um segundo no boot.** Verificado após as duas reinicializações:
  o modo de fábrica está desligado e nada foi alterado por ele. É o comportamento de boot do próprio firmware.
- **A depuração sem fio se desliga sozinha a cada boot**, enquanto a depuração de rede (porta 5555) continua ligada. Desligue-a
  quando terminar e verifique com `tools/adb-closed.py <tv ip>`.
- **Memória:** a tela inicial original usava 106,5 MB e o launcher do CleanYourTV, cerca de 58 MB.

## Desfazer

`TV_HOST=<tv ip> tools/restore.sh examples/haier-h75s5ug/debloat.txt com.google.android.tvlauncher`
