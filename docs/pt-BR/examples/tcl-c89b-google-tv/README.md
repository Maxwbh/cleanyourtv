> Tradução para o português do Brasil de [examples/tcl-c89b-google-tv/README.md](../../../../examples/tcl-c89b-google-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL C89B e 65C89K (G08, Google TV 14)

Esta pasta cobre duas unidades G08 europeias no firmware `G08_4K_GB`
`UTT2.250416.001 AU02`: a C89B original de 85 polegadas e uma TCL 65C89K na França.

O dono da 65C89K usou o CleanYourTV por vários dias, até 2 de novembro de 2026.
O Início continuou sendo o launcher (tela inicial) padrão, e o dono usou Sources, Live TV
e Ethernet. A barra de jogo e o teste de audição continuam ativados
naquela unidade, então suas entradas são comentários no `debloat.txt`.

O `config.json` mapeia os botões de engrenagem, Netflix, Prime Video e YouTube. A
segunda unidade usou o próprio tema pessoal e complementos opcionais; nenhum dos dois é compartilhado
aqui.

## Terceira unidade: TCL 55QM8B, Alemanha

Mesmo produto e build (`G08_4K_GB`, `UTT2.250416.001 AU02`), no Wi-Fi, testada
em uma sessão em 12 de novembro de 2026. A lista foi aplicada como está, mais o teste de
audição, o Miracast e o reprodutor de mídia e galeria USB, que este dono não
usa; a barra de jogo ficou. Antes das linhas do launcher, a rede Wi-Fi salva teve
de ser esquecida e conectada de novo nas Configurações, porque pertencia ao setupwraith.

Os botões de engrenagem, Netflix, Prime Video e YouTube funcionam com os keycodes
desta pasta e `HOME_KEY_SERVICE=1`. Com esse assistente vinculado, manter o volume para cima ou
para baixo pressionado andava um passo por toque (veja
`docs/devices/tcl-55p71b-g09-key-repeat.md`). O `consume_volume_keys` não
mudou isso. O `volume_pauses_filter` mudou, em parte: dê um toque no volume, e um toque mantido
nos próximos 4 segundos faz a rampa; os botões mapeados voltam a funcionar quando a pausa
termina. Para usá-lo, adicione `"volume_pauses_filter": true` ao `config.json`, ou defina-o
em `launcher/app/src/main/res/values/config.xml` antes de compilar.

## Quarta unidade: TCL C855

A própria C855 (`G08_4K_GB`, `UTT2.250416.001 AU02`), no Wi-Fi. Parte da
lista foi aplicada em outubro de 2026 e usada por cinco semanas; as linhas de rastreamento,
promoções e parceiros da TCL, os serviços de anúncios do Android 14 e a proteção de tela
Ambient vieram em 1º de dezembro de 2026, em quatro lotes, e o conjunto desativado
se manteve ao longo de três reinicializações. A TV liga direto no Início.

Mantenha o `com.tcl.suspension` ativado: ele é o painel de fontes que o botão Input do controle
abre, e uma passagem anterior nesta unidade que o desativou deixou o Input
sem funcionar até ele ser reativado. O botão de engrenagem funciona com o keycode
desta pasta e `HOME_KEY_SERVICE=1`, e o HomeKeyService voltou sozinho depois
de cada reinicialização depois que o AUTO_START foi salvo. A rede Wi-Fi salva pertencia ao
sistema e não ao setupwraith, então sobreviveu à desativação do setupwraith.
