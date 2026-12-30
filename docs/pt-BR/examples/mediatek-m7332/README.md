> Tradução para o português do Brasil de [examples/mediatek-m7332/README.md](../../../../examples/mediatek-m7332/README.md). Em caso de divergência, prevalece a página em inglês.

# Placa Android TV MediaTek m7332 (Android 11, firmware chinês "RP")

Uma placa de TV chinesa sem marca: `ro.product.model` é `m7332`, `ro.product.brand` é `MediaTek`, e o
firmware é a build "RP" do fabricante (`m7332_eu-userdebug 11 RP1A.200720.011`, test-keys). Todos os apps do
fabricante são `com.rp.*` e o launcher (tela inicial) original é `com.rp.launcher`, e é assim que você
distingue este firmware das outras placas MediaTek em `examples/`. Cerca de 1,8 GB de RAM,
`ro.config.low_ram=true`, 32 bits, 1920x1080.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 18 pacotes que foram desativados, agrupados e comentados, com o que manter e por quê |

## Instalar

Todos os comandos são executados a partir da raiz do repositório.

1. Aponte a tela Início para um launcher de que você goste. O launcher do fabricante esconde apps instalados por
   sideload e ocupa cerca de 150 MB, então vale a pena um mais leve; `launcher/build-and-install.sh` compila
   e instala o launcher Clean Your TV e faz a troca ele mesmo. O Projectivy (`com.spocky.projengmenu`, cerca
   de 11 MB) também funciona aqui.
2. Desative a lista:
   `TV_HOST=<tv ip> tools/disable.sh examples/mediatek-m7332/debloat.txt`
   Rode depois do passo 1: a linha do launcher do fabricante só é desativada quando outro launcher responde a
   HOME.
3. Envie um tema, se quiser um: `TV_HOST=<tv ip> tools/theme.sh themes/onyx`

Pronto quando HOME mostrar o seu launcher e as Configurações ainda abrirem o app de configurações do
fabricante.

## Notas

- **A central de transmissão.** `com.android.toofifi` com `com.mphotool.apiservice` é o receptor AirPlay,
  Chromecast e DLNA de uma placa chinesa barata. Desativar os dois fecha as portas de rede local que ele
  mantém abertas e impede os celulares de transmitir para esta TV; deixe-os ativados se você transmite.
- **O loop de falhas.** `com.rp.uhd` (o app de demonstração 4K do fabricante) mantinha um serviço
  persistente que dava `ClassNotFoundException` e era reiniciado a cada poucas centenas de milissegundos. Só
  isso mantinha um box de quatro núcleos com load average acima de 60 e ~150-220 MB de RAM, e nenhum
  `am force-stop` o eliminava: desativar o pacote é a única alavanca. Vale verificar com
  `adb shell logcat -d | grep 'Scheduling restart of crashed service'` em qualquer placa parecida.
- **adb root funciona** neste firmware test-keys. Nada nesta lista precisa dele, e ele deve ser desligado de
  novo (`adb unroot`) no uso do dia a dia.
- **O dongle do controle.** Ligar as opções do desenvolvedor pode deixar um receptor USB de controle de 2,4
  GHz enumerado, mas sem nós de evento em `/dev/input`. É um travamento do lado do kernel e exige mover o
  dongle para outra porta USB mais um desligamento na tomada; uma reinicialização suave não resolve. Tenha o
  app Android TV Remote Control em um celular à mão antes de ligar a depuração.
- **Apps instalados por sideload.** O launcher do fabricante só mostra o que veio de fábrica; depois da
  troca, a biblioteca de apps do novo launcher (ou Configurações -> Apps -> Ver tudo) é onde os apps
  instalados por sideload aparecem.
