> Tradução para o português do Brasil de [examples/sony-kd-55x80j/README.md](../../../../examples/sony-kd-55x80j/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KD-55X80J - firmware chinês

Testado no KD-55X80J comercial, informado pelo Android como `BRAVIA 4K VH2`,
produto `BRAVIA_VH2`, MediaTek MT5895, Android 12 / API 31,
firmware `BRAVIA_VH2_M_CN-user 12 STT2.230505.001.S102 681621`, 18 GB `/data`.

Este aparelho não tem Play Store nem apps do Google, então as listas de Google TV deste repositório
não correspondem a ele linha por linha: a [KD-65X80J](../../../../examples/sony-kd-65x80j/debloat.txt) foi testada em
firmware Google TV / Android 10 e a [KD-55X8000C](../../../../examples/sony-kd-55x8000c/debloat.txt)
no Android TV 7.0.

- A [lista de debloat](../../../../examples/sony-kd-55x80j/debloat.txt) desativa 28 pacotes. Cada entrada é um pacote que este
  aparelho tem, e todos foram desativados nele em 2026-11-01.
- Essa execução foi verificada com reinicialização no mesmo dia: o Início continuou no novo launcher (tela
  inicial) e o estado desativado sobreviveu à reinicialização. Depois o aparelho foi restaurado ao estado de
  fábrica, então esta lista é um registro daquela execução, não do estado atual do aparelho.
- O launcher original é `com.dangbei.TVHomeLauncher` (当贝桌面, `system_ext/priv-app/ChinaHome`).
  Ele não está entre os launchers originais conhecidos pelo `build-and-install.sh`, então instale o launcher de
  referência com `STOCK_LAUNCHER=none` e defina o Início com `cmd package set-home-activity`.
  A linha Undo abaixo passa o pacote, para que o Início original possa ser restaurado.
- Defina `live_tv_package` como `com.sony.dtv.tvx`. Mantenha-o junto com os serviços de entrada de TV:
  o TVX cuida do HDMI, além da reprodução de televisão.
- A transmissão aqui é o 乐播投屏 (HappyCast, `com.hpplay.happyplay.aw`), não um pacote da Sony.
  A lista o mantém e, em vez disso, derruba as pilhas DLNA da própria Sony.

Aplicar e desfazer:

```sh
TV_HOST=<tv ip> tools/disable.sh examples/sony-kd-55x80j/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/sony-kd-55x80j/debloat.txt com.dangbei.TVHomeLauncher
```

Dois pacotes deste aparelho vêm desligados de fábrica e deliberadamente não estão na
lista: `com.sony.dtv.b2b.softap` e `com.sony.dtv.b2b.vendorprotocol` (o shell
não consegue alternar o segundo, então uma lista que o incluísse falharia em toda execução).
`com.sony.dtv.appassistant` estava desligado durante essa execução; esta lista o deixa ativado.
