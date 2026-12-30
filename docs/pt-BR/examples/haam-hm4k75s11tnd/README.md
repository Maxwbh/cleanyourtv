> Tradução para o português do Brasil de [examples/haam-hm4k75s11tnd/README.md](../../../../examples/haam-hm4k75s11tnd/README.md). Em caso de divergência, prevalece a página em inglês.

# HAAM HM4K75S11TND (SCBC R4)

Testado em uma **HM4K75S11TND** de varejo, Android TV 11 / API 30, Realtek
`rtd2851m`, build `RTT7.221026.001/3172`, software `V8-T851MGL-0001103`.
O Android informa o modelo como `R4`; esse nome sozinho não identifica um modelo
de varejo ou firmware correspondente. Isto não é uma recomendação de
compatibilidade de firmware.

A lista desativa **5 pacotes**: recomendações do Início original, feedback do
Google, dois apps de demonstração de loja e o TV Booster. Os cinco foram
desativados em 20 de outubro de 2026 e continuaram desativados em verificações
posteriores até 2 de novembro de 2026. Foram verificações repetidas na TV de uma
única pessoa, não um monitoramento automatizado contínuo. Não há nenhuma
afirmação de desempenho para este subconjunto de cinco pacotes.

## Aplicar e desfazer

Depois do backup e da configuração da conexão do repositório, execute na raiz dele:

```sh
TV_HOST=<tv ip> tools/disable.sh examples/haam-hm4k75s11tnd/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/haam-hm4k75s11tnd/debloat.txt
```

Equivalentes em PowerShell:

```powershell
tools\disable.ps1 -TvHost '<tv ip>' examples\haam-hm4k75s11tnd\debloat.txt
tools\restore.ps1 -TvHost '<tv ip>' examples\haam-hm4k75s11tnd\debloat.txt
```

Use a mesma lista e guarde o registro de recuperação das ferramentas. Nenhum pacote é desinstalado.

## O que foi conferido e o que continua ativado

Quem é dono confirmou imagem e som da TV ao vivo por satélite e o botão Início
físico repetidamente, depois de mudanças no launcher e reinícios. A verificação
mais recente, em 2 de novembro, também confirmou o menu de apps ao manter OK
pressionado no launcher. Verificações anteriores confirmaram imagem via HDMI,
armazenamento USB e funcionamento de mouse Bluetooth. Esses resultados descrevem
a configuração personalizada completa; eles não isolam o efeito de cada app
desativado.

O sintonizador/player e os serviços de entrada, as Configurações, os serviços do
controle e de Bluetooth, o teclado, os apps de streaming/IPTV, a transmissão, a
voz, a Play Store/Services e o atualizador de firmware foram mantidos. Manter um
pacote não é afirmar que cada um dos seus recursos foi testado de novo na sessão
mais recente.

O launcher personalizado de quem é dono também substituiu o Início original, e a
configuração particular desativou `com.google.android.tvlauncher` e
`com.realtek.leanbacklauncher.partnercustomizer`. Esses dois pacotes estão de
propósito ausentes aqui: a troca do launcher pertence ao procedimento de
instalação com proteções, e esta sessão não estabeleceu que remover o
personalizador de parceiro seja necessário ou seguro para os atalhos de entrada
de outros donos. Nenhum pacote desta lista compartilhada precisou ser reativado
durante as verificações registradas.

## Roteamento de satélite

As [notas sobre a entrada de satélite da HAAM](../../devices/haam-r4.md) documentam
o caminho verificado de coleta de canais e o ID exato da entrada neste firmware.
Use isso somente depois de conferir a sua própria entrada registrada e a antena
conectada. Esta lista de limpeza não faz busca de canais, não os reordena, não
muda as configurações da antena nem substitui o serviço do sintonizador.
