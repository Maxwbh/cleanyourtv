> Tradução para o português do Brasil de [addons/bluetooth-toggle/README.md](../../../../addons/bluetooth-toggle/README.md). Em caso de divergência, prevalece a página em inglês.

# Bluetooth Toggle

O Bluetooth Toggle (Ativar ou desativar Bluetooth) liga e desliga o Bluetooth da TV com um toque. Para o launcher
[Clean Your TV](../../../../README.pt-BR.md) ele declara um [cartão de módulo](../../modules.md); depois que você responde
**Mostrar cartão**, o bloco dele mostra "Bluetooth Toggle" com um brilho azul. Em qualquer outra tela inicial de
Android TV ele é um app comum.

> **Para o Android 12 e anteriores.** O Android 13 e os mais novos não deixam apps ligar e desligar o Bluetooth. Neles
> este complemento só consegue pedir ao Android para ativá-lo e mandar você às Configurações para desativá-lo, o que as
> configurações de Bluetooth da própria TV já fazem, então ele não acrescenta nada nesses aparelhos. A versão fica em
> Sobre, nas configurações da TV; confira antes de instalar.

![O painel depois de desativar o Bluetooth](../../../../addons/bluetooth-toggle/screenshot.jpg)

- **Abra e o Bluetooth muda de estado.** Um pequeno painel de vidro no canto superior direito mostra o resultado
  ("Bluetooth desativado"), um botão para reverter e **Parear acessório**, que abre a tela de pareamento da própria TV.
  Ele se fecha sozinho depois de 5 segundos sem nenhuma tecla pressionada, ou com Voltar.
- **O bloco não consegue mostrar o estado.** O nome e a legenda de um cartão de módulo são texto fixo, então o bloco
  sempre mostra "Bluetooth Toggle"; o painel diz para que lado foi.
- **Não é um alternador de dispositivos.** O [Bluetooth Connect](../bluetooth-connect/README.md) conecta ou desconecta uma caixa de
  som pareada e o [Headphones](../headphones/README.md) controla para onde o som vai; este liga e desliga o próprio rádio
  Bluetooth. Eles podem ficar lado a lado.
- **Controles Bluetooth.** Muitos controles de TV são pareados por Bluetooth. Só o desative se o seu também funciona por
  infravermelho, ou você fica sem o controle até o Bluetooth voltar (pelos botões da própria TV, por um app de celular ou
  por `adb shell svc bluetooth enable`). O controle da Hisense 75U75N passa para o infravermelho (as teclas dele
  então chegam pelo receptor IR da TV); o botão de voz dele não foi testado com o Bluetooth desativado. Fones de ouvido,
  caixas de som e controles de videogame se desconectam enquanto ele está desativado.

## Opções

Defina em `app/src/main/res/values/options.xml` antes de compilar.

| Opção | Padrão | O que faz |
|---|---|---|
| `switch_on_open` | `true` | Abrir o complemento muda o estado do Bluetooth na hora. `false` abre o painel no estado atual, e **Ativar** / **Desativar** faz a mudança. |
| `close_after_seconds` | `5` | Segundos sem nenhuma tecla pressionada até o painel se fechar; `0` o mantém aberto até Voltar. |

## Permissões

| Permissão | Por quê |
|---|---|
| `BLUETOOTH_CONNECT` | Android 12 e mais novos: ligar e desligar o Bluetooth e abrir a tela de pareamento. Pedida uma vez, com a pergunta do próprio Android, na primeira mudança. |
| `BLUETOOTH`, `BLUETOOTH_ADMIN` | Só do Android 8 ao 11 (`maxSdkVersion` 30): o mesmo, concedido na instalação. |

Sem rede, sem conta, sem telemetria, sem anúncios, sem serviço em segundo plano: o receptor do estado do Bluetooth fica
registrado só enquanto o painel está na tela.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como para o launcher:

```bash
cd addons/bluetooth-toggle && ./gradlew assembleRelease
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py --push app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Pressione Home: o launcher pergunta uma vez se deve mostrar o cartão. Mude a resposta depois mantendo OK pressionado em
Configurações e escolhendo Cartões de módulo.

## Limitações

- **O Android 13 e os mais novos** não deixam apps ligar e desligar o Bluetooth (`BluetoothAdapter.enable` e `disable`
  retornam false). Neles, ativá-lo passa pela pergunta do próprio Android, "turn on Bluetooth?" (ativar o Bluetooth?), e
  desativá-lo fica para as Configurações: o painel diz isso. É por isso que o complemento é para o Android 12 e anteriores.
- Parear acessório abre `com.google.android.intent.action.CONNECT_INPUT` (Google TV e Android TV); se não houver,
  as configurações de Bluetooth do Android; se não houver, as Configurações.

## Testado em

Hisense 75U75N (`hengshan`, MediaTek), Google TV 12 / Android 12, firmware `STT2.230310.002`: desativar e
ativar pelo bloco, o pedido de permissão, Parear acessório e o controle por infravermelho com o Bluetooth desativado.

## Mantenedor

[@justin-newman](https://github.com/justin-newman)
