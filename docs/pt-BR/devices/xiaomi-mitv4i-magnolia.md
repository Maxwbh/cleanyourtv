> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv4i-magnolia.md](../../devices/xiaomi-mitv4i-magnolia.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV4I (`magnolia`): configuração do launcher e ordem dos apps

Testado em uma Xiaomi MiTV4I (`magnolia`), Android TV 9 / API 28, firmware `PI.3698`.
Esta página é o registro apenas do launcher (tela inicial) dessa configuração: nenhum debloat foi aplicado
na sessão que ela descreve. A lista que este modelo traz é
[`examples/xiaomi-mitv4i-magnolia/`](../../../examples/xiaomi-mitv4i-magnolia/debloat.txt) - 22 pacotes no
mesmo firmware (telemetria da Xiaomi e do Google, PatchWall e suas fileiras Sensara, TV Manager e os serviços
de limpeza, vídeo e música pré-instalados), com o controle remoto pelo celular e o atualizador de firmware
deixados como comentários e os números de memória antes/depois no README da pasta. O que esta página
acrescenta: a ordem da dock e da grade de apps definida aqui, as entradas que o aparelho mostrou e o estado
do ADB em que ele foi deixado.

## Launcher e entradas

O CleanYourTV foi instalado a partir deste repositório e confirmado como o launcher da tela inicial.
O menu Inputs mostrava HDMI 1–3 e AV, e o YouTube estava disponível.

## Layout configurado

A dock foi configurada como Live TV, YouTube, TV Manager e Media Player.

A grade de apps foi reordenada nesta sequência: Disney+ Hotstar, Prime Video, Sony LIV,
AirConsole, Google Play Store, YouTube Music, Google Play Movies & TV e Sensy TV Guide.
A ordem da dock foi definida no `config.xml` local; a ordem da grade de apps foi salva na TV.
As duas ordens foram verificadas na tela.

## ADB e limitações

O ADB pela rede foi ativado temporariamente para a configuração e as mudanças de layout e depois desativado.
A porta ADB da TV foi verificada e estava fechada.
