> Tradução para o português do Brasil de [addons/nepali-calendar/README.md](../../../../addons/nepali-calendar/README.md). Em caso de divergência, prevalece a página em inglês.

# Nepali Calendar

Um cartão de módulo opcional e independente com a data de hoje no Bikram Sambat (BS) em devanágari e em letras
latinas, a data gregoriana, um relógio e o mês BS em grade. Ele também oferece uma proteção de tela opcional do sistema
com relógio. Instalá-lo nunca muda o cabeçalho, a linha de data, as configurações ou o tema do launcher; ele
usa apenas o contrato de cartão de módulo já existente.

## Configuração

Compile a partir desta pasta com JDK 17 e Android SDK 34:

```sh
./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease
```

Faça o sideload do APK com as ferramentas ADB normais do repositório. Na tela inicial, aprove **Nepali Calendar** quando o
launcher perguntar sobre o cartão, ou ative-o depois em Configurações → Cartões de módulo. O cartão abre a
tela do próprio calendário; ele não consegue colocar uma data dinâmica no cabeçalho do launcher nem na legenda do bloco.

A tela mostra o relógio, a data como "मंगलबार, कार्तिक १०, २०८३" e "Kartik 10, 2083 BS" e a
data gregoriana no idioma da TV. A grade mostra o mês BS, começando no domingo, cada dia com seu
dia gregoriano embaixo; hoje fica marcado, e os sábados, os domingos e os dias nacionais de data fixa ficam em vermelho.
Use **Mês anterior**, **Hoje** e **Próximo mês** para navegar pelo calendário. Também é possível usar os botões Canal +/− e Retroceder/Avançar do controle remoto.
O dia BS muda à meia-noite local, então mantenha corretos a data, a hora e o fuso horário da TV.

Os dias nacionais são os que têm data BS fixa: Ano Novo (Baishakh 1), Loktantra Diwas
(Baishakh 11), Dia da República (Jestha 15), Dia da Constituição (Asoj 3), Prithvi Jayanti (Poush 27), Maghe
Sankranti (Magh 1), Dia dos Mártires (Magh 16) e Dia da Democracia (Falgun 7). Nesses dias, a tela mostra
o nome do dia. Dashain, Tihar, Holi, Teej e os outros festivais lunares mudam todo ano e não são
mostrados; também não são mostrados os tithis nem os feriados anunciados pelo governo. Este é um calendário de datas, não
um patro para rituais.

Os textos da interface em inglês, italiano, nepalês e português do Brasil estão incluídos; a data BS é sempre mostrada nas duas escritas.

## Proteção de tela opcional

Abra **Proteção de tela** e selecione este app, se quiser. O botão aparece apenas em TVs com um
seletor de proteção de tela; o Google TV não tem um para proteções de tela de outros apps, então nele o botão fica oculto.
O complemento não se seleciona sozinho nem muda o tempo ocioso. Seu dream mostra o dia nacional, quando há um, o relógio, a data BS
nas duas escritas e a data gregoriana, e se desloca dentro de uma área com margem. Qualquer tecla sai da proteção de tela.
Ela não substitui a tela de relógio ocioso do próprio launcher.

## Permissões

Nenhuma solicitada. O dream exportado exige de quem o chama a permissão `BIND_DREAM_SERVICE` do Android;
essa é uma restrição de vínculo, não uma permissão concedida ao app. Sem internet, localização, sobreposições,
acessibilidade, receptor de inicialização, alarmes, serviço em primeiro plano, análises ou anúncios. Nada é armazenado. O
único serviço é o `DreamService` opcional gerenciado pelo sistema; as atualizações param quando a activity/dream não está
visível.

## Dados e validação

Os meses BS têm de 29 a 32 dias, definidos a cada ano pelo comitê do calendário, então a conversão precisa de uma tabela,
mantida em `BikramSambat.java`. Ela cobre de BS 1970 a 2090 (de 13 de abril de 1913 até cerca de abril de 2034); fora
disso, a tela avisa e mostra apenas o relógio e a data gregoriana.

Os testes unitários cobrem conversões conhecidas nos dois sentidos, os anos-novos de 2082 e 2083, a duração dos meses, uma
ida e volta dia a dia por toda a tabela, os limites da tabela, a paginação de meses entre anos, os algarismos devanágari,
o tratamento de dias da semana e fins de semana, e que todo dia nacional existe em todos os anos.

Testado em uma Hisense 50A6H4 (SmartTV 4K, songshan), Android TV 11, com o launcher CleanYourTV: o
cartão, a tela, o foco do direcional a partir de cada borda, a paginação de meses pelo botão e por Canal −, Voltar para a
tela inicial, e a proteção de tela iniciada e encerrada com uma tecla.

![Nepali Calendar em uma TV real](../../../../addons/nepali-calendar/screenshot.jpg)
