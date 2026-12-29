> Tradução para o português do Brasil de [addons/jewish-calendar/README.md](../../../../addons/jewish-calendar/README.md). Em caso de divergência, prevalece a página em inglês.

# Jewish Calendar (Calendário judaico)

Um cartão de módulo opcional e independente com datas gregorianas e hebraicas, saudações de feriados
judaicos/vésperas e do Shabat, e um relógio. Também oferece uma proteção de tela de relógio do sistema, opcional.
Instalá-lo nunca muda o cabeçalho, a linha de data, as configurações ou o tema do launcher. Ele substitui a proposta
de opção no launcher em #1284 e usa apenas o contrato de cartão de módulo existente.

## Configuração

Compile a partir desta pasta com JDK 17 e Android SDK 34:

```sh
./gradlew --no-daemon testReleaseUnitTest lintRelease assembleRelease
```

Faça o sideload do APK com as ferramentas ADB normais do repositório. Na tela Início, aprove **Calendário judaico** quando o
launcher perguntar sobre o cartão, ou ative-o depois em Configurações → Cartões de módulo. O cartão abre a tela do
próprio calendário; ele não pode colocar uma data ou saudação ao vivo no cabeçalho do launcher nem na legenda do bloco.

Abra **Configurações do calendário**, informe a latitude e a longitude da sua cidade e salve. As duas coordenadas são
guardadas apenas nas preferências privadas deste app; nenhuma coordenada vem embutida, e não há GPS nem consulta à
rede. Limpar as duas remove a localização. Use ponto decimal e sinal de menos para sul/oeste. Mantenha corretos a
data, a hora e o fuso horário da TV. Coordenadas inválidas/não finitas são recusadas. Sem uma localização, ou quando
não há pôr do sol no local naquele dia, as datas hebraicas e as saudações de feriados são omitidas e a tela explica o
motivo. A data gregoriana e o relógio continuam utilizáveis.

O dia hebraico muda no pôr do sol local aproximado, atualizado uma vez por minuto enquanto está visível. Este é
um calendário informativo, **não uma orientação para o acendimento das velas nem para a Havdalá**. O calendário de
feriados segue por padrão o país do idioma do app: Israel para o país IL, Diáspora para outros países explícitos;
hebraico sem país usa Israel. Escolha Israel ou Diáspora explicitamente se isso não corresponder ao calendário que você observa.

As saudações de feriados e do Shabat podem ser desativadas separadamente neste app. A prioridade é o feriado de hoje,
depois um feriado no dia hebraico seguinte (véspera de feriado), depois o Shabat. O Shabat vai do pôr do sol de
sexta-feira ao pôr do sol de sábado, não até a Havdalá. As saudações disponíveis cobrem Rosh Hashaná, Yom Kipur,
Sucot/Shemini Atseret/Simchat Torá, Chanucá, Purim/Shushan Purim, Pessach e Shavuot. Israel e Diáspora usam o mesmo
texto de saudação, com suas respectivas datas de observância. São mensagens baseadas no calendário, não um
cronograma completo de observância pessoal.

Os textos da interface em hebraico, inglês, italiano e português do Brasil estão incluídos. Outros idiomas usam controles em inglês e os nomes de
meses do calendário hebraico localizados pelo ICU do Android. O RTL segue o idioma do sistema. Os anos hebraicos
omitem o prefixo de milhar; o dia 5 e os marcadores Adar I/II permanecem intactos. As datas mantêm o caractere
hebraico gershayim correto, com o excesso de espaçamento da fonte aparado visualmente.

## Proteção de tela opcional

Abra **Configurações de proteção de tela do sistema** e selecione este app, se quiser. O complemento não se seleciona
sozinho nem muda o tempo limite de inatividade. Seu dream mostra o relógio e “data gregoriana, data hebraica”, com a
saudação quando aplicável; ele se desloca dentro de uma área com margens. Qualquer tecla sai da proteção de tela. Ele
usa as mesmas configurações privadas de localização e feriados do cartão. Não substitui a activity de relógio de inatividade do próprio launcher.

## Permissões

Nenhuma solicitada. O dream exportado exige de quem o chama a permissão `BIND_DREAM_SERVICE` do Android; isso é uma
restrição de vinculação, não uma permissão concedida ao app. Sem internet, localização, sobreposições,
acessibilidade, receiver de inicialização, alarmes, serviço em primeiro plano, análise de uso ou anúncios. O único
serviço é o `DreamService` opcional gerenciado pelo sistema; as atualizações param quando a activity/dream não está visível.

## Validação

Os testes unitários cobrem os limites do pôr do sol e o horário de verão, localizações inválidas/polares, a
precedência de idioma/região, a duração dos feriados em Israel/Diáspora, a Chanucá de oito dias, Adar e a pontuação do
ano hebraico, e a prioridade feriado/véspera/Shabat. O auxiliar solar off-line é copiado do launcher do repositório,
sob licença MIT; a conversão de datas usa o ICU HebrewCalendar embutido no Android (API 24+, mínimo do app API 26).
A validação de referência no computador usa o [Hebcal](https://www.hebcal.com/home/developer-apis); nenhuma chamada
de rede nem biblioteca do Hebcal é executada na TV.

A validação em TV real e um recorte aprovado contendo só a data/relógio estão registrados no PR. O modelo do aparelho
e a localização permanecem privados a pedido do proprietário.

![Calendário em uma TV real](../../../../addons/jewish-calendar/screenshot.jpg)
