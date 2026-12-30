> Tradução para o português do Brasil de [examples/sony-kdl-43w950d/README.md](../../../../examples/sony-kdl-43w950d/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KDL-43W950D

Unidade do mercado indiano, **Android TV 8.0.0 (API 26)**, build
`SVPDTV15_PA/SVP-DTV15:8.0.0/OPR2.170623.027.S16/6.827`. O rótulo genérico de modelo do Android é
"BRAVIA 2015"; confira também o modelo comercial e a build do firmware, não só o rótulo.

Mesmo número de build (`6.827`) que o [`examples/sony-xbr-55x850d`](../../../../examples/sony-xbr-55x850d), e a mesma
plataforma SVP-DTV15/MediaTek das outras listas Sony 2015/2016 `SVP-DTV15` deste repositório, apenas com
modelo comercial e mercado diferentes (Índia).

A [lista de debloat](../../../../examples/sony-kdl-43w950d/debloat.txt) desativa 71 pacotes: tudo o que o proprietário não usa, já que instala os
próprios apps pela Play Store depois, mais a cadeia do launcher (tela inicial) original (adiada até a tela Início
substituta ser confirmada, conforme a última seção da própria lista).

## Confirmado nesta unidade

- O `com.sony.dtv.b2b.hotelmode` precisa continuar ativado: o `com.android.tv.settings` lê o content
  provider `hotelsettings` dele enquanto monta o menu Configurações. Desativado, Configurações abre em uma
  tela em branco. Não está na lista.
- O `com.sony.dtv.tvx` reproduz a TV ao vivo e todas as entradas HDMI; mantê-lo ativado e apontar o
  `live_tv_package` para ele foi o correto, Configurações e o menu Entradas funcionaram depois.
- O `com.google.android.tungsten.setupwraith` não era dono de nenhuma rede Wi-Fi salva nesta unidade
  (`dumpsys wifi | grep cname` não mostrou nada); o `tools/disable.sh` o desativou sem problemas e sem aviso.
- A lista de debloat e a instalação do launcher sobreviveram a uma reinicialização completa, com a conexão
  Wi-Fi, a tela Início (`com.gathin.tvhome`) e o estado de todos os pacotes desativados intactos depois.
- A navegação pelo direcional foi verificada por eventos de tecla injetados: Direita/Esquerda percorrem o
  dock, com o destaque em vidro e o brilho ambiente acompanhando; Cima a partir do dock chega à barra
  superior (pílula Entradas); Esquerda/Direita nas pontas da barra superior não passam adiante. A lista
  suspensa da pílula Entradas lista corretamente HDMI 1/MHL, HDMI 2, HDMI 3, HDMI 4/ARC, Video 1,
  Video 2/Component e TV ao vivo.
- Configurações abriu corretamente (confirmando a constatação do hotelmode acima) tanto antes quanto depois
  de os pacotes da cadeia do launcher original terem sido desativados.

## Configuração do launcher

Apenas o `config.json` desta pasta foi alterado; nenhum código Java do launcher foi modificado. Dock: Google
Play Store, TV (`com.sony.dtv.tvx`), Programme Guide, Timer — 4 colunas, escolha do proprietário, já que
nenhum app de streaming foi mantido instalado para colocar no dock.

## Ainda não confirmado

Esta lista e a configuração do launcher acabaram de ser aplicadas. O proprietário ainda não conviveu com a TV
no dia a dia; não houve janela de observação de vários dias, verificação das teclas do controle físico (até
agora, só eventos de tecla injetados) nem teste de reprodução por fonte HDMI. Este README será atualizado
quando isso acontecer, conforme a convenção do projeto de "listar apenas os pacotes com os quais você conviveu
por alguns dias".
