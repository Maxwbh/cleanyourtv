> Tradução para o português do Brasil de [addons/bluetooth-connect/README.md](../../../../addons/bluetooth-connect/README.md). Em caso de divergência, prevalece a página em inglês.

# Bluetooth Connect

(Conectar Bluetooth) As configurações de Bluetooth da TV oferecem conectar e desparear uma caixa de som, mas não
desconectar. Este complemento lista as caixas de som e os fones pareados, cada um com seu estado, e OK em um deles o conecta
ou, quando está conectado, o desconecta. Nada é despareado. Para o launcher [Clean Your TV](../../../../README.pt-BR.md), ele declara um
[cartão de módulo](../../modules.md): depois que você responde **Mostrar cartão**, o bloco dele mostra "Bluetooth"
com um brilho verde-azulado. Em qualquer outra tela inicial de Android TV, é um app comum.

![Bluetooth Connect em uma TV](../../../../addons/bluetooth-connect/screenshot.jpg)

| Linha | O que faz |
|---|---|
| **Cada caixa de som ou fone pareado** | Mostra Connected (Conectado) ou Not connected (Não conectado). OK conecta ou desconecta; a linha mostra Working... (Aguarde...) até o Android informar a mudança. Uma caixa de som desligada continua como Not connected. |

A API pública do Android não tem nenhuma das duas chamadas, então o complemento usa o conectar e o desconectar do próprio perfil de áudio, que um
app comum pode chamar com a permissão Dispositivos por perto (BLUETOOTH_ADMIN até o Android 11). Ele atua somente em áudio Bluetooth clássico (A2DP). Na
Philips em que foi feito, a caixa de som ficou desconectada até ser conectada de novo; uma caixa de som pode se reconectar sozinha
quando é ligada, como já faz sem este app. O [Headphones](../headphones/README.md) lista os mesmos dispositivos com
a bateria e uma proteção de silêncio, mas não consegue conectá-los nem desconectá-los.

## Instalar

`TV_HOST=<tv ip> addons/bluetooth-connect/install.sh` compila, instala e concede a permissão.

## Permissões

| Permissão | Por quê |
|---|---|
| Dispositivos por perto (`BLUETOOTH_CONNECT`, Android 12+) | Para listar os dispositivos pareados e conectá-los ou desconectá-los. Concedida pelo `install.sh`; caso contrário, o app pede uma vez. |
| Bluetooth (`BLUETOOTH`, Android 11 e mais antigos) | O mesmo em versões mais antigas, concedida na instalação. |
| Administração de Bluetooth (`BLUETOOTH_ADMIN`, Android 11 e mais antigos) | Conectar e desconectar uma caixa de som no Android 9 a 11, concedida na instalação. |

Nenhuma busca de dispositivos, nenhuma localização, nenhuma permissão de internet: nada sai da TV. Nenhum serviço em segundo plano, telemetria, anúncio,
conta ou biblioteca.

Testado em uma Philips (TPV, MediaTek, Android 14) com uma JBL PartyBox 110. Ele chama o conectar e o desconectar do próprio
perfil A2DP, que outros firmwares podem recusar; nesse caso, o app mostra o erro em vez da mudança.
