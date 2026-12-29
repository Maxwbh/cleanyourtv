> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-axs00.md](../../devices/xiaomi-mitv-axs00.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-AXS00 (Android 9): orientação de compatibilidade, sem lista testada

Esta é uma dúvida de compatibilidade relatada por um dono, **não uma lista de debloat testada**. Ela registra o que
a pessoa viu, qual lista existente provavelmente serve e as verificações somente de leitura a coletar antes de
qualquer limpeza. Nenhum pacote é desativado aqui.

| Campo | Valor relatado |
|---|---|
| String do modelo | `MiTV-AXS00` |
| Android / API | `9` / `28` |
| Build | `PI.6036 release-keys` |
| Patch de segurança do Android | 5 de junho de 2021 |
| Kernel | `4.9.113` |

## Qual lista existente provavelmente serve

`MiTV-AXS00`, como escrito, não é um código de dispositivo da Xiaomi que eu consiga confirmar; difere em um
caractere de `MiTV-AXSO0` (um `O` maiúsculo, não o dígito `0`), e o build relatado `PI.6036` é exatamente o
firmware que a [lista `xiaomi-mitv-axso0`](../../../examples/xiaomi-mitv-axso0/debloat.txt) tem como alvo:
codinome `dangal`, vendida como Mi TV 4C Pro 2019 e Mi TV 4A Pro, Android TV 9 (SDK 28), Amlogic. Confirme
a placa antes de aplicá-la:

```text
getprop ro.product.device     # dangal on the AXSO0 units
getprop ro.product.model      # the model string the About screen shows
getprop ro.build.display.id    # PI.6036 here
```

Se `ro.product.device` indicar `dangal`, a lista `xiaomi-mitv-axso0` é o ponto de partida; a irmã UHD
[`xiaomi-mitv-axso2`](../../../examples/xiaomi-mitv-axso2/debloat.txt) (`dangalUHD`, Índia, 2 GB)
faz escolhas de manter/desativar um pouco diferentes. Se indicar outra coisa, a família MediaTek `PI.*` da
Mi TV 4A é a próxima mais parecida, por exemplo [`xiaomi-mitv-mssp0`](../../../examples/xiaomi-mitv-mssp0/debloat.txt)
(Mi TV 4A 32, `PI.5926`). Aplique a lista, não copie à mão os pacotes de uma placa diferente; um nome que
não está instalado é simplesmente pulado.

## Navegação sozinha com as pilhas do controle retiradas

A pessoa viu a TV navegar sozinha, com as pilhas do controle retiradas e depois de duas ou
três restaurações de fábrica, e não atribuiu isso ao CleanYourTV nem ao HDMI. Um aparelho que se move sozinho
sem nenhum controle em jogo é quase sempre outro dispositivo enviando pressionamentos de teclas, não a TV:

- **HDMI-CEC de um aparelho fonte.** Desligue o HDMI-CEC nas configurações da TV, ou desconecte os aparelhos HDMI
  um de cada vez, e observe se a navegação sozinha para.
- **Um celular pareado como controle** (Mi Remote, o app Google TV). Despareie ou desconecte a conta no celular e
  observe de novo.

Resolva isto primeiro: é um comportamento do firmware original, então deve ser resolvido antes de qualquer debloat,
e nada em uma lista de debloat trata disso. São mudanças de configurações e de pareamento, que só leem o estado;
nenhum pacote é desativado para testá-las.

## Verificações somente de leitura a coletar antes de qualquer limpeza

Faça backup primeiro (lista de pacotes, lista de pacotes desativados, `getprop`, configurações) e depois reúna o
estado que decide se a lista AXSO0 serve, sem mudar nada:

```text
pm list packages                                 # everything installed
pm list packages -d                              # anything already disabled
dumpsys package <name>                           # what a package actually is, before deciding on it
getevent -pl                                     # which input device is sending keys (for the self-navigation)
```

`tools/tv.py --probe` imprime o modelo, o dispositivo e o firmware em uma chamada. Tire uma captura da tela
inicial com `tools/tv.py --screenshot shots/home.png` para registrar o launcher e quaisquer fileiras de anúncios.
Mantenha ativados o app de TV, o menu de entrada/fonte, o pareamento do controle e do Bluetooth, o teclado na tela,
a Play Store e os Play Services; desative com `pm disable-user --user 0`, nunca desinstale. O procedimento
completo e as regras de segurança estão em [`PROMPT.md`](../PROMPT.md) e
[`docs/TROUBLESHOOTING.md`](../TROUBLESHOOTING.md).

Esta nota omite o número de série da unidade, endereços de rede e quaisquer detalhes de conta; são citados apenas o
modelo, a versão do Android e o build do firmware.
