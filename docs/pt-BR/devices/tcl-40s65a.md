> Tradução para o português do Brasil de [docs/devices/tcl-40s65a.md](../../devices/tcl-40s65a.md). Em caso de divergência, prevalece a página em inglês.

# TCL 40S65A (Android TV 9): uma nota de compatibilidade, ainda sem lista

Relato de um dono (#1862), testado com o CleanYourTV v3.0.0. O Android informa modelo `40S65A`,
Android TV 9, build `PPR2.180905.006.A1 release-keys`. O relato é um registro de compatibilidade,
não uma lista: ele não diz quais pacotes foram desativados neste aparelho, então ainda não há pasta em
`examples/` para montar a partir dele, e a issue continua aberta aguardando a lista de quem relatou.

## O que funcionou

O launcher instalou, abriu e assumiu a tela Início, e a tela Início ficou com ele: Netflix e YouTube tocam,
e o aparelho pareceu mais responsivo depois. Quem relatou não fez mais mudanças de pacotes após
a primeira passagem.

## A peculiaridade do BACK

Depois de um tempo dentro de um app, apertar BACK às vezes cai no HDMI 2 - que mostra "No signal",
pois há ali um stick de streaming onn. em espera - em vez do launcher. Sair de um app logo depois
de abri-lo não apresenta o comportamento. HOME volta ao launcher na hora e de forma confiável, por isso
quem relatou deixou tudo como está e está acompanhando. O relato não diagnostica a causa; não é a
transferência em si que está falhando.

## Listas testadas mais próximas

O relato não informa a placa deste aparelho. As listas TCL testadas na mesma versão do Android são
[examples/tcl-32s334](../../../examples/tcl-32s334/README.md) (BeyondTV5, América do Norte, Realtek RTD2851),
[examples/tcl-43ep660](../../../examples/tcl-43ep660/) (Europa, BeyondTV, Realtek,
`V8-R851T02-LF1V378`) e [examples/tcl-55c715](../../../examples/tcl-55c715/) (Europa, BeyondTV2,
Realtek RTD2851, `V8-R851T02-LF1V606`). Confira a string da build antes de aplicar qualquer uma; não
aplique uma só porque a marca bate.

## Daqui em diante

Quando quem relatou enviar os pacotes desativados e tiver convivido com eles por alguns dias,
isto vira uma pasta própria em `examples/`, do jeito que
[docs/workflows/tv-list.md](../workflows/tv-list.md) descreve.
