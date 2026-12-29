> Tradução para o português do Brasil de [examples/sharp-4t-m60q6ca/README.md](../../../../examples/sharp-4t-m60q6ca/README.md). Em caso de divergência, prevalece a página em inglês.

# SHARP 4T-M60Q6CA (LCD_xxSUFOCB7CA / CVTM648): Android 6.0

Aparelho FXC/CVTE sobre uma placa MStar mooney, vendido na China. A propriedade ro.product.model informa a
string de modelo genérico LCD_xxSUFOCB7CA; o modelo comercial é 4T-M60Q6CA. A build do firmware é MRA58K
em uma build user/release-keys, portanto é firmware de produção: ro.debuggable=0, ro.secure=1,
ro.build.type=user, e adb root é recusado. Não há nenhuma pilha Google TV / GMS na lista de pacotes, então
nada aqui pressupõe uma.

Firmware diferente das outras duas pastas SHARP daqui:
[sharp-aquos-tve23a](../../../../examples/sharp-aquos-tve23a/debloat.txt) é Google TV 14 em MediaTek mt5889,
e [sharp-aquos-tve21f](../../../../examples/sharp-aquos-tve21f/debloat.txt) é mais uma build Aquos diferente.
Este traz uma camada com.sharp.fxc.* / com.mstar.* / com.cvte.* em vez de uma jp.co.sharp.av.*, então tem
a própria pasta em vez de ser uma segunda unidade de uma build compartilhada.

Tudo abaixo é sobre software do sistema. Os apps que o usuário instalou em uma unidade são assunto do
proprietário e não fazem parte desta lista.

## O que a lista desativa

15 pacotes, em quatro grupos: os serviços FXC de entrega de anúncios, relatório de uso e popups push; o
guia do usuário e a proteção de tela do fabricante; as proteções de tela e papéis de parede animados do
AOSP; e impressão, Exchange, Bluetooth MIDI, o inicializador de execução única e o visualizador de HTML. O
atualizador de firmware está na lista comentado, desligado neste aparelho por escolha do proprietário.

## Como aplicar: o ADB vem desligado por padrão

O ADB não roda sozinho e nada nesta pasta o liga. Para conectar, abra
com.android.settings na TV, vá em Opções do desenvolvedor e ligue você mesmo a depuração ADB / depuração de
rede; esta build não tem um app de configurações do Google TV, então esse app é o único lugar onde a opção
fica. Quando terminar, desligue a mesma opção: neste firmware, a porta continua escutando ao longo de uma
reinicialização até a opção ser desligada, então deixá-la ligada significa uma porta ADB de rede aberta na
rede local.

## O launcher deste repositório não pode ser instalado aqui

O launcher (tela inicial) publicado tem minSdk 26 (Android 8), então `pm install` responde
INSTALL_FAILED_OLDER_SDK nesta build Android 6.0 (SDK 23)
([#576](https://github.com/Gathin23/cleanyourtv/issues/576),
docs/TROUBLESHOOTING.md). Nada nesta pasta coloca um launcher no aparelho: é só a metade do debloat,
aplicada a partir da tela inicial original, e a tela Início continua onde o proprietário já a tem. Um fork que
reduza o minSdk precisaria das quatro mudanças que
[docs/devices/mtek-mk32cs1nb.md](../../devices/mtek-mk32cs1nb.md) registra para uma build com minSdk
menor.

## Verificado depois de aplicar

Reiniciado em 2026-12-13 com a lista aplicada. Todos os pacotes continuaram desativados, a tecla Início
ainda abria o launcher que este aparelho usa como padrão, o Wi-Fi reconectou sozinho e o botão de fonte do
controle ainda abria o seletor de fontes de entrada. O aparelho ficou em uso diário até 2026-12-24: todas
as linhas continuaram desativadas e nada precisou ser reativado.

## Launcher original: mantenha-o

Tirar o com.sharp.launcher3 nesta unidade deixou o aparelho travado na certificação de inicialização. Com
ele de volta, o aparelho inicializa normalmente, então o launcher original é deixado fora da lista de
propósito. Vale saber antes de aplicar qualquer outra coisa neste firmware.

## A pilha de voz: mantida aqui, mas não é uma recomendação

Oito pacotes do sistema são aquilo com que a tecla de voz do controle conversa:

| Pacote | O que é |
|---|---|
| com.iflytek.xiri | interface de voz |
| com.iflytek.xiri2.system | motor de voz |
| com.iflytek.xiri2.hal | camada de hardware do microfone |
| com.iflytek.xiri2.fxc.sharp.iqy.search | busca por voz |
| com.sharp.fxc.voicecontrol.system.fxcxirivoice | serviço de voz do fabricante |
| com.sharp.fxc.voicecontrol.action.voiceaction | ação da tecla de voz |
| com.sharp.fxc.ai.voice | recurso de voz do fabricante |
| com.sharp.fxc.assistant | assistente de voz |

Eles são mantidos neste aparelho por um motivo: o proprietário não queria que a tecla de voz do controle
parasse de fazer alguma coisa. Isso não é um argumento de que mantê-los é a melhor escolha. Um aparelho cujo
proprietário nunca aperta a tecla de voz tem bons motivos para tirá-los, e a lista os cita como um grupo
exatamente para esse leitor. Nenhum deles foi testado desativado com reinicialização nesta unidade, então,
se você tentar, desative um de cada vez e reinicie entre um e outro: o que quebra costuma ser o
emparelhamento entre a tecla e o serviço, não um pacote sozinho.

## Outros softwares do sistema mantidos de propósito

- com.sharp.fxc.shortcut e com.mstar.tvsetting: o seletor de fontes de entrada e as configurações da TV.
  Sem eles, não há como trocar de fonte com este controle.
- A cadeia de sinal de TV (com.mstar.tv.service, com.mstar.android.providers.tv,
  com.cvte.tv.api.impl, com.cvte.tv.media, com.cvte.tv.player).
- Todos os menus de fábrica (mstar.factorymenu.ui, com.cvte.fac.menu, com.cvte.yichang.factory.at):
  lidos apenas com dumpsys, nunca abertos.

com.oversea.aslauncher é citado uma vez, e só porque é o app de tela inicial desta unidade: é por isso que a
Home abre onde abre depois de aplicar esta lista. É um software instalado pelo usuário, registrado como um
fato sobre este aparelho para que o resultado acima possa ser reproduzido, e não uma recomendação. Nenhuma
linha da lista mexe nele.

## A conta SHARP e a fileira de streaming do launcher original

O launcher original desta build é uma build de parceiro de conteúdo (o firmware o traz em
/system/app como FxcSharpLauncher_Youku), e a fileira que ele coloca na tela inicial é de conteúdo de
streaming. O login e esses blocos funcionam com com.sharp.fxc.account (o login SHARP que essa fileira usa),
com.sharp.home.resource (o conteúdo que o launcher mostra) e com.foxconn.fxcsprcservice (o serviço de
plataforma por trás deles).

Eles continuam nesta unidade pelo mesmo motivo que o launcher original continua: o launcher precisa
permanecer neste firmware (veja a nota sobre certificação de inicialização acima), e estas são as peças
dele. Um aparelho que não usa a fileira de streaming que o launcher original oferece pode ter bons motivos
para tirá-los; isso não foi testado nesta unidade, então, se tentar, desative um de cada vez e reinicie
entre um e outro.

## Parecem candidatos, ainda não testados com reinicialização

O que cada um é, lido dos componentes que o firmware registra para ele (nenhum testado com reinicialização):

- com.sharp.fxc.newsetupwiz: o assistente de primeira execução do fabricante: os passos dele, o
  pareamento do controle, o login por QR e as telas de direitos de acesso pelas quais ele passa.
- com.mstar.android.setupwizard: o assistente do lado da plataforma, e o componente que responde à ação
  "setup is finished".
- com.mstar.android.pppoe: discagem PPPoE, com um receiver de inicialização e um serviço que roda como
  o uid de sistema; deixe-o se o aparelho faz a discagem da linha ele mesmo.
- com.mstar.bluetooth3dservice: o serviço Bluetooth por trás do modo 3D.
- com.android.captiveportallogin: a página que o Android mostra para um Wi-Fi que pede login pela web.

Nenhum destes passou por um teste com reinicialização, então nenhum está na lista. Os dois assistentes ficam
no caminho da primeira execução, então trate-os como o par arriscado.
