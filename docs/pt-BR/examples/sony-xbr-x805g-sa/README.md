> Tradução para o português do Brasil de [examples/sony-xbr-x805g-sa/README.md](../../../../examples/sony-xbr-x805g-sa/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA XBR-x805G (BRAVIA_ATV3_4K_SA)

Android TV 9 em MediaTek MT5891, produto da América Latina `BRAVIA_ATV3_4K_SA`. Mesmo número de build do
firmware que [`sony-xbr-65x900f`](../../../../examples/sony-xbr-65x900f/) (UC), imagem regional diferente.

A lista de debloat desativa 56 pacotes. Aplicar e desfazer:

```bash
TV_HOST=<tv ip> tools/disable.sh examples/sony-xbr-x805g-sa/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/sony-xbr-x805g-sa/debloat.txt
```

O Início original é `com.google.android.tvlauncher` (prioridade 2). Instale o launcher (tela inicial) com
`launcher/build-and-install.sh`, que desativa esse pacote por último. Depois da primeira troca do Início,
reinicie uma vez antes de contar com o HDMI: esta placa pode deixar o HAL da TV sem superfície até então.

O `config.json` oculta o aplicativo de TV ao vivo e o guia de programação da Sony, define `live_tv_package` como
`com.sony.dtv.tvx` e ativa `inputs_connected_only` (o status por porta é real neste firmware).
