> Tradução para o português do Brasil de [addons/hindu-calendar/README.md](../../../../addons/hindu-calendar/README.md). Em caso de divergência, prevalece a página em inglês.

# Panchang

Um cartão de módulo opcional e independente com o panchang hindu de hoje: tithi, nakshatra, yoga e karana
lidos ao nascer do sol, o momento em que cada um termina, nascer e pôr do sol, o Rahu Kala, o Yamaganda,
o Gulika e o Abhijit do dia, e o mês e o número do dia de hoje em um de cinco calendários regionais, com uma
grade do mês que mostra o tithi e o nakshatra de cada dia. Ele mesmo faz os cálculos astronômicos, por isso
não precisa de rede nem de permissão de localização. Também oferece uma proteção de tela opcional do sistema.
Instalá-lo nunca altera o cabeçalho, a linha de data, as configurações nem o tema do launcher; ele usa apenas
o contrato de cartão de módulo já existente.

## Configuração

Compile a partir desta pasta com o JDK 17 e o Android SDK 34:

```sh
./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease
```

Faça o sideload do APK com as ferramentas ADB normais do repositório. Na tela inicial, aprove **Panchang**
quando o launcher perguntar sobre o cartão dele, ou ative-o depois em Configurações → Cartões de módulo. O
cartão abre a tela própria do panchang; ele não consegue colocar uma leitura ao vivo no cabeçalho do launcher
nem na legenda do bloco.

A tela mostra o calendário e a era com o ano ("Norte da Índia · Vikram Samvat 2083"), o mês e o dia de hoje na
escrita da região e em letras latinas, a data gregoriana no idioma da TV, os quatro
membros com a hora em que cada um termina ("até 04:12", com "+1" quando cai depois da meia-noite), nascer e
pôr do sol, o Rahu Kala, o Yamaganda, o Gulika e o Abhijit do dia em duas colunas de dois, e a cidade a que a
leitura se refere. Purnima, Amavasya e Ekadashi aparecem em dourado ao lado da data gregoriana. **Anterior**,
**Hoje** e **Próximo** avançam ou voltam por dias inteiros, assim como Canal +/−, Page Up/Down e
Retroceder/Avançar. **Mês** abre a grade do mês. **Cidade** e **Região** abrem listas de escolha única;
a escolha é lembrada. Se ficar parada em Hoje, a tela acompanha a data sozinha.

A primeira região é a que o idioma da TV sugere: tâmil, bengali, guzerate ou marata quando o aparelho está
nesse idioma; caso contrário, o calendário do norte da Índia. A primeira cidade é a que o fuso horário da TV
sugere, que é Delhi para `Asia/Kolkata` (ou `Asia/Calcutta`) e, nos demais casos, a primeira cidade da lista
nesse fuso. A lista tem 44 cidades, as indianas de sempre e as maiores cidades da diáspora;
escolha uma e o nascer do sol passa a segui-la.

## Os cinco membros

Um panchang é lido ao nascer do sol, e este o lê no nascer do sol da cidade escolhida:

| Membro | O que é | Exibido como |
|---|---|---|
| Tithi | o avanço da Lua sobre o Sol em doze avos de um signo, com o seu paksha | `Shukla Ekadashi` ou `Krishna Ashtami`, e quando termina |
| Nakshatra | a mansão lunar em que a Lua está, entre 27 | `Rohini`, e quando termina |
| Yoga | a longitude combinada do Sol e da Lua, em 27 partes | `Shiva`, e quando termina |
| Karana | metade de um tithi, com um de 11 nomes | `Vishti`, e quando termina |
| Nascer e pôr do sol | calculados para a cidade naquele dia | `Nascer do sol 06:31 · Pôr do sol 18:28` |

Os nomes dos membros ficam em letras latinas, como termos técnicos do panchang, enquanto o mês, o paksha
e o número do dia são escritos na escrita e nos algarismos da própria região (o tâmil mantém os algarismos
latinos, que toda fonte de TV consegue desenhar). A numeração dos tithis segue a convenção impressa: 1 a 15
Shukla, 16 a 30 Krishna. Purnima (15) e Amavasya (30) aparecem sozinhos, os outros tithis levam o seu paksha, e
Purnima, Amavasya e Ekadashi (tithis 11 e 26) também aparecem em dourado ao lado da data.

## Muhurta

O período de luz do nascer ao pôr do sol é dividido em oito partes iguais. Cada dia da semana dá uma parte ao
Rahu Kala, uma ao Yamaganda e uma ao Gulika, conforme as tabelas que os panchangs impressos usam:

| Dia da semana | Rahu Kala | Yamaganda | Gulika |
|---|---|---|---|
| Domingo | 8ª | 5ª | 7ª |
| Segunda-feira | 2ª | 4ª | 6ª |
| Terça-feira | 7ª | 3ª | 5ª |
| Quarta-feira | 5ª | 2ª | 4ª |
| Quinta-feira | 6ª | 1ª | 3ª |
| Sexta-feira | 4ª | 7ª | 2ª |
| Sábado | 3ª | 6ª | 1ª |

O Abhijit é o oitavo dos quinze muhurtas do dia, portanto fica centrado no meio-dia solar: cerca de 48
minutos em torno do meio-dia em um dia de doze horas, mais longo no verão. Como todas as janelas vêm do
nascer e do pôr do sol da cidade escolhida, os horários mudam com a cidade e a estação.

As tradições divergem nos detalhes: alguns panchangs tomam o Abhijit como 48 minutos fixos a partir do
meio-dia, e uns poucos usam outra tabela de dias da semana para o Gulika. Este complemento usa a divisão do
período de luz descrita acima e escreve os horários com precisão de minuto. As linhas são as janelas do dia,
não uma busca por um horário auspicioso para uma cerimônia.

## Visão do mês

**Mês** abre na tela o mês em forma de grade: seis semanas de sete células, começando no domingo, para que as
linhas nunca mudem de altura quando você troca de mês. O cabeçalho traz a era da região, o nome do mês e
a primeira e a última datas civis. Cada célula traz o número do dia nos algarismos da região, o tithi
com o seu paksha e o nakshatra no nascer do sol daquele dia; Purnima, Amavasya e Ekadashi ficam em dourado. O
D-pad se move de dia em dia e a célula em foco recebe o fundo dourado; a linha abaixo da grade repete a data
completa, o número do dia no mês, o tithi e o nakshatra. **OK** em um dia leva esse dia de volta ao cartão.

Canal +/−, Page Up/Down, Retroceder/Avançar e os botões **Anterior**/**Próximo** trocam de
mês; **Hoje** volta a este mês e **Dia** sai da grade sem mudar o dia no
cartão. A grade segue a mesma cidade e região da tela do dia, e elas continuam sendo escolhidas
lá. Nos calendários lunares o mês vai de lua nova a lua nova ou de Purnima a Purnima, por isso pode
começar no dia 2 ou no dia 17 quando um kshaya tithi cai na emenda.

## Regiões

Os limites do mês, o número do dia e até a era variam pela Índia no mesmo dia, por isso a região
é uma configuração. A astronomia por trás das cinco é a mesma.

| Região | Meses | Ano |
|---|---|---|
| Norte da Índia (North Indian) | Purnimanta: de lua cheia a lua cheia, com o nome do mês que a Purnima encerra | Vikram Samvat, virando em Chaitra Shukla Pratipada |
| Guzerate (Gujarati) | Amanta: de lua nova a lua nova | Vikram Samvat, virando em Kartik Shukla Pratipada, o dia seguinte ao Diwali |
| Marata (Marathi) | Amanta: de lua nova a lua nova | Shaka Samvat, virando em Chaitra Shukla Pratipada |
| Tâmil (Tamil) | Solar: os doze signos siderais, com Chithirai 1 no sankranti de Mesha | Shaka, virando com Chithirai |
| Bengali | Solar: os doze signos siderais, com Boishakh 1 na manhã *seguinte* ao sankranti de Mesha | Bangabda, virando com Boishakh |

Um mês adhika (intercalar) é um ciclo lunar inteiro sem nenhum sankranti. Ele mantém os seus limites
lunares e recebe o rótulo *adhika* (अधिक, અધિક, அதிக, অধিক), e os meses de cada lado dele param nas
luas novas que o abrem e o fecham. Um mês adhika não vira o ano.

As duas regiões solares também mostram os quatro membros e o nascer do sol; só o mês e o número do dia
seguem o Sol em vez da Lua.

## Limites, e por que dois panchangs divergem

Um dia do panchang começa ao nascer do sol, então um mês lunar começa no primeiro nascer do sol depois da lua
nova ou da Purnima que o abre. Duas consequências que a tela mostra claramente:

- Um **kshaya tithi** é aquele que começa depois de um nascer do sol e termina antes do seguinte, de modo que
  nenhum nascer do sol o vê. Um mês que deveria começar em Krishna Pratipada pode, portanto, começar em
  Dwitiya, dia 2 nas regiões amanta ou dia 17 nas purnimanta.
- Perto de um limite, duas cidades separadas por meio mundo podem ter um dia de diferença, e panchangs
  impressos que usam outra cidade, outra regra de nascer do sol ou um ayanamsa ligeiramente diferente podem
  divergir em um dia. São os calendários que divergem, não uma tela errada.

## Permissões

Nenhuma é solicitada. Sem `INTERNET`, sem localização (a cidade é escolhida em uma lista), sem armazenamento,
sem câmera, sem alarmes, sem receptor de inicialização, sem serviço em primeiro plano, sem acessibilidade, sem
sobreposições, sem análise de uso e sem anúncios. Nada sai da TV. O único componente além da activity do
cartão é a proteção de tela opcional do sistema, um `DreamService`; `BIND_DREAM_SERVICE` é uma restrição de
vínculo sobre quem chama, não uma permissão concedida ao app, e o Android só inicia essa proteção de tela
quando o dono a seleciona. A cidade e a região são as únicas coisas armazenadas, nas preferências do próprio app.

## Dados e validação

As posições vêm de séries de Meeus truncadas para o Sol e a Lua, do ayanamsa Lahiri e de um nascer/pôr do sol
da NOAA, tudo em Java puro: cerca de um minuto de arco de erro, o que basta para os membros.
As janelas de muhurta herdam o nascer e o pôr do sol, que têm precisão de minuto. Nada é
tabelado, então o complemento funciona para qualquer ano que o calendário gregoriano alcance; não está preso à
edição de um panchang impresso.

As leituras foram conferidas com o `python-ephem` para cinco cidades (Delhi, Londres, Chennai, Kolkata,
Sydney) ao longo de 2024–2026, 5.480 dias-cidade: três divergiram, cada uma em uma unidade de um membro, em um
dia em que o membro mudou a menos de um minuto do nascer do sol. A estrutura foi conferida em 2020–2030 em
Delhi, Kolkata, Londres e Sydney para todas as regiões: nenhum dia fora de um mês, nenhum número repetido ou
pulado, exceto o salto do kshaya tithi e um tithi que dura mais de um nascer do sol.

Os testes unitários cobrem o Diwali de 2024 (Kartik Amavasya), o Holi de 2025 (Phalgun Purnima), o Janmashtami
de 2024 (Bhadrapad Krishna Ashtami), o nascer e o pôr do sol em Delhi e Londres, os oito nomes do ciclo do
karana, as tabelas de dias da semana para Rahu Kala, Yamaganda e Gulika, o Abhijit centrado no meio-dia, os
tithis destacados, a região que o idioma da TV sugere, os meses adhika de 2023 e 2026, o ano-novo guzerate
depois do Diwali, as regras de Mesha tâmil e bengali, a virada do samvat 2083/2086, o Chaitra adhika de 2029,
em que o sankranti de Mesha cai minutos depois da lua nova, que os meses se sucedem
sem lacunas nos cinco calendários, e que a grade do mês contém cada data civil uma única vez com o seu
número, tithi e nakshatra e que uma data e o seu nascer do sol caem no mesmo mês.

Esta é uma leitura do dia, não um calendário de festivais: não lista festivais, vratas,
muhurtas eletivos para uma cerimônia nem feriados oficiais.

## Proteção de tela opcional

Abra **Proteção de tela** e selecione este app, se quiser. O botão só aparece onde as Configurações da TV
respondem a `android.settings.DREAM_SETTINGS`, o que não acontece em todo aparelho: este com Android TV 14 não
tem seletor de proteção de tela, e o Google TV não tem um para proteções de tela de outros apps, então ali o
botão fica oculto. O complemento não se seleciona sozinho nem altera o tempo de inatividade. A proteção de tela
dele mostra a mesma leitura em tamanho maior, deslocando-se um pouco com o relógio, e qualquer tecla sai dela.
Ela não substitui a activity de relógio de inatividade do próprio launcher.

## Testado em

Noble Skiodo NS 2K SmartTV (Skyworth sunnyvale), Android TV 14, com o launcher CleanYourTV. No
aparelho foram conferidos: a tela, a troca de dias com Canal +/−, Esquerda/Direita do D-pad pela fileira de
botões, os seletores de Cidade e Região, as linhas de Rahu Kala, Yamaganda, Gulika e Abhijit, e as leituras do
norte da Índia, tâmil, guzerate, marata e bengali com suas próprias escritas e algarismos. A grade do mês
também foi conferida no mesmo aparelho: o foco do D-pad pelas células, a troca de mês com Canal +/−, o OK
levando um dia de volta ao cartão, e a grade nos calendários do norte da Índia e guzerate. A pergunta do
launcher sobre um cartão novo apareceu quando o complemento foi instalado; a resposta foi **Manter oculto**,
para que a tela inicial do aparelho ficasse como estava. O botão **Proteção de tela** fica oculto ali porque a
TV não tem activity para `android.settings.DREAM_SETTINGS`.

![Panchang em uma TV real](../../../../addons/hindu-calendar/screenshot.jpg)
