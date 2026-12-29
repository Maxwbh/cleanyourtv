> Tradução para o português do Brasil de [examples/btv-b11/README.md](../../../../examples/btv-b11/README.md). Em caso de divergência, prevalece a página em inglês.

# BTV B11

Box de streaming com Android TV 9 do mercado brasileiro em um build de referência da Amlogic
(`Amlogic/franklin/franklin:9/PPR1.180610.011/20210527:user/test-keys`), 2 GB de RAM. Testado em uma unidade
por Wi-Fi, com reinicializações entre os lotes.

## Conectando

O ADB por rede está na **porta 5188**, não na 5555 (`service.adb.tcp.port=5188`). Ligue a Depuração USB nas
Opções do desenvolvedor e use `TV_HOST=<tv ip>:5188` com o `tools/tv.py` e todos os outros scripts. A porta
fecha de novo quando a Depuração USB é desligada.

## Launcher

- O Início original é o `com.bb.launcher2`. Passe `STOCK_LAUNCHER=com.bb.launcher2` para o
  `launcher/build-and-install.sh`, que então o desativa depois que o novo launcher (tela inicial) é confirmado
  como Início.
- O Netflix pré-instalado é a versão de celular (`com.netflix.mediaclient`, sem entrada leanback), então o
  launcher não o lista sozinho. Adicione-o a `library_apps` em
  `launcher/app/src/main/res/values/config.xml` (a Play Store, `com.android.vending`, é igual) para colocá-lo
  no Início ou na dock.
- Não há sintonizador nem entrada HDMI: deixe `live_tv_package` vazio.

## O que saber sobre este firmware

- O SELinux vem **permissive** de fábrica (`getenforce`), e o build é assinado com test keys.
- `com.android.icore` não é um pacote do Android, apesar do nome: ele fica em `/data/app`, com classes
  ofuscadas, e pode instalar e remover apps. A lista o desativa.
- `com.bb.ota` e `com.bb.otaback` rodam com o uid do sistema a partir de `/data/app`; o proprietário desativou
  os dois; a lista os deixa como comentários (veja o cabeçalho do `debloat.txt`).
- O Wi-Fi é apenas de 2,4 GHz: o box não enxerga nenhuma rede de 5 GHz e conecta a 72 Mbps. Em um canal
  congestionado, transmissões ao vivo perderam quadros (`/sys/class/video/fps_info` mostrou até 18 de 30
  quadros perdidos) enquanto a CPU estava ociosa e fria. Use a porta Ethernet para TV ao vivo, se puder.
- O YouTube responde "this device is not compatible" neste build, antes e depois da lista: o build não é
  certificado pelo Google.

## Desfazer

```bash
TV_HOST=<tv ip>:5188 tools/restore.sh examples/btv-b11/debloat.txt com.bb.launcher2
```
