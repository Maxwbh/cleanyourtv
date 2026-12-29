> Tradução para o português do Brasil de [addons/lich-van-nien/README.md](../../../../addons/lich-van-nien/README.md). Em caso de divergência, prevalece a página em inglês.

# Lịch Vạn Niên (almanaque vietnamita)

Um cartão de módulo opcional e independente para o almanaque lunar vietnamita. O bloco da tela inicial diz se hoje
é um dia *hoàng đạo* (auspicioso) ou *hắc đạo* (inauspicioso) e lista as seis boas horas duplas de hoje, de modo
que basta olhar a tela inicial. OK abre uma tela cheia com a data lunar, o *can chi* (nomes sexagenários) do dia,
do mês e do ano, a estrela do dia, um anel de 12 horas com os animais do zodíaco (a fonte de emoji da própria TV)
que marca as boas horas e a atual, e o *trực* do dia com o que ele favorece e o que evitar. Esquerda/Direita
percorre os dias, OK volta para hoje. Tudo é calculado na TV para o Vietnã (UTC+7); nenhum dado é baixado.
Notas de design em [DESIGN.md](../../../../addons/lich-van-nien/DESIGN.md). A tela é em vietnamita.

## Como o bloco muda todos os dias

Um cartão só pode ter texto fixo e uma imagem fixa, por isso o app traz 12 aliases de launcher (`.Day0` … `.Day11`),
cada um com o próprio banner: 6 conjuntos de boas horas × dia bom/ruim. O `DayUpdater` mantém ativado o de hoje
e desativados os outros: depois de ligar, depois de uma mudança de relógio ou de fuso horário, em um alarme inexato
até 15 minutos depois da meia-noite (hora do Vietnã) e sempre que a tela é aberta. O launcher reconstrói os blocos
dele em `PACKAGE_CHANGED`. Como o componente do bloco muda com o dia, uma posição escolhida com o Mover do menu do
bloco não se mantém; coloque o pacote em `dock_apps` (comparado pelo nome do pacote) para fixá-lo.

## Configuração

Compile a partir desta pasta com o JDK 17 e o Android SDK 34:

```sh
./gradlew --no-daemon testReleaseUnitTest assembleRelease
```

Faça o sideload de `app/build/outputs/apk/release/app-release.apk` com as ferramentas ADB normais do repositório e
depois ative o bloco de hoje uma vez (o app não tem entrada no launcher até ter sido executado):

```sh
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'am broadcast -n com.tungpv.lichvannien/.DayReceiver'
```

Aperte Home e aprove **Lich Van Nien** quando o launcher perguntar sobre o cartão dele. Até o app ser executado uma
vez, o bloco mostra uma imagem neutra "Hôm nay / Bấm OK" (Hoje / Aperte OK). Se o app sofrer uma parada forçada, o
Android descarta o alarme e o receptor de inicialização dele até que seja aberto de novo, então o bloco pode ficar
parado em um dia antigo: abra o bloco uma vez.

Veja uma prévia do bloco de outro dia só por ADB (o `PreviewReceiver` é protegido por `DUMP`, que apps não podem
ter): `am broadcast -n com.tungpv.lichvannien/.PreviewReceiver --ei preview_days 1`; `--ei preview_days 0`, ou a
próxima meia-noite, traz o de hoje de volta. Os banners são gerados por `tools/make_banners.py` (Pillow, com fontes
extraídas de `/system/fonts` da TV).

## Dados e validação

O calendário lunar é o algoritmo de Hồ Ngọc Đức (luas novas e termos solares astronômicos em UTC+7). A estrela do
dia, o *trực* e as boas horas seguem as tabelas usuais dos almanaques vietnamitas (*hoàng đạo* pelo ramo do dia
dentro do mês lunar, *trực* pelo ramo do mês, boas horas pelo ramo do dia). Os testes unitários comparam 9 datas de
2025–2027 com xemlicham.com e ngaydep.com (data lunar, can chi, estrela, trực, boas horas), mais dois termos solares
de 2027 que começam logo depois da meia-noite. A partir das 23:00, o segmento Tý do anel segue o dia seguinte, já
que giờ Tý abre o dia seguinte. Esquerda/Direita param em 1900 e 2199.

## Permissões

- `RECEIVE_BOOT_COMPLETED`: para recolocar o bloco de hoje depois que a TV liga.

Sem acesso à rede, sem serviço em segundo plano, sem serviço de acessibilidade. Um único alarme diário inexato que
não acorda a TV.

## Testado em

Expressluck AiPro4K (sepolia), Android TV 14 (UKN7.260716.014).
