> Tradução para o português do Brasil de [examples/vityas-hitv-50-m7332/README.md](../../../../examples/vityas-hitv-50-m7332/README.md). Em caso de divergência, prevalece a página em inglês.

# Vityas "Hi TV" 50 (build KTC/KGZN, placa m7332, MediaTek)

Um aparelho "Hi TV" de baixo custo em uma placa MTK m7332 com uma pilha de fabricante KGZN/KTC. Android TV 11 em
firmware userdebug. Outros m7332 remarcados com os mesmos pacotes KGZN provavelmente podem partir da mesma lista.

## O que é diferente neste aparelho

- Firmware de depuração: ro.adb.secure não está definido, então o ADB pela rede na porta 5555 aceita qualquer
  aparelho na rede local sem o aviso "Allow". Desligue a depuração USB quando terminar e confira que a porta
  está fechada com `tools/adb-closed.py`.
- Os assistentes de configuração do fabricante (com.kgzn.oobe, com.mediatek.wwtv.setupwizard) não são donos da
  rede Wi-Fi salva aqui: o dumpsys wifi mostra que a rede pertence a android.uid.system, então desativá-los não
  tira a TV da rede. Confira isso de novo na sua unidade antes de desativá-los.
- Os três pacotes de fábrica (kgzn.factorymenu.ui, mediatek.factorymenu.ui, com.kgzn.tv.factory) foram
  desativados, nunca abertos.
- com.kgzn.assistant é mantido: ele tem permissões de CAMERA, INTERNET e de inicialização, mas foi apenas lido
  com dumpsys package, não testado desativado. Desative-o se você não usa o assistente do fabricante.
- O app de configurações do fabricante com.kgzn.setting também reivindica HOME e precisa continuar ativado: ele é
  o ponto de entrada das configurações. O launcher (tela inicial) original é com.kgzn.mslauncher, a última
  entrada da lista.

## O launcher

Os 20 pacotes que a lista desativa saíram em uma única sessão com o launcher de referência já como Início:
4 colunas, uma dock com Play Store e Spotify, e live_tv_package definido como com.kgzn.tvplayer em
`launcher/app/src/main/res/values/config.xml` antes de compilar com
`launcher/build-and-install.sh` (Windows: `launcher/build-and-install.ps1`). Tudo se manteve depois de
uma reinicialização, inclusive o Wi-Fi.

## Restaurar

```
TV_HOST=<tv ip> tools/restore.sh examples/vityas-hitv-50-m7332/debloat.txt com.kgzn.mslauncher
```

O launcher em si continua instalado; remova-o em Configurações → Apps (Settings → Apps) se quiser se livrar dele.
