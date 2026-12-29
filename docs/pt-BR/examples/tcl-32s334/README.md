> Tradução para o português do Brasil de [examples/tcl-32s334/README.md](../../../../examples/tcl-32s334/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 32S334, firmware norte-americano

Quem é dono identifica os dois aparelhos pelo número de modelo da etiqueta traseira, TCL 32S334. Essa pessoa
informa o produto Android `BeyondTV5`, o device `BeyondTV` e o cliente RTD2851 norte-americano. O build é
`PPR1.180610.011 AP13` no Android TV 9, com o patch de segurança de 2020-11-01.

Os pacotes testados estão em [`debloat.txt`](../../../../examples/tcl-32s334/debloat.txt). Quem é dono relata que as duas TVs usaram essa
configuração por vários dias sem problemas, e o CleanYourTV continuou sendo o Início depois do reinício. O
launcher original só é desativado depois que o script de compilação do launcher confirma a troca.

## Comportamento do firmware e escopo

- `com.tcl.bootadservice` e `uk.co.freeview.systemdistributor` já estavam desativados antes da configuração
  nos dois aparelhos; a lista não mexe neles.
- A TV 2 também tinha Play Música, Play Games e Play Filmes e TV desativados antes da configuração. Os três
  foram ativados para igualar à TV 1 e não fazem parte da lista compartilhada.
- A TCL reativou `com.tcl.smartalexa` no reinício nos dois aparelhos depois de ele ter sido desativado. Ele é
  deixado ativado e excluído da lista de ações.
- O Chromecast e o atualizador de firmware continuam ativados. O Miracast já estava desligado nas
  Configurações das duas TVs.
- O YouTube é desativado por escolha. O YouTube TV é um app separado e foi instalado nestas TVs.
- O Fox Sports não foi instalado: a Play Store informou que a TV é incompatível. Isso não faz parte da lista
  de debloat.

A entrada existente [`tcl-beyondtv`](../../../../examples/tcl-beyondtv/) cobre uma BeyondTV do mercado indiano no Android 9.
Estas são unidades norte-americanas 32S334 / BeyondTV5, por isso a lista de desativados delas é mantida
separada.
