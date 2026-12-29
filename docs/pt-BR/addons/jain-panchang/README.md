> Tradução para o português do Brasil de [addons/jain-panchang/README.md](../../../../addons/jain-panchang/README.md). Em caso de divergência, prevalece a página em inglês.

# Jain Panchang

(Panchang jainista) Um panchang jainista Digambar offline (जैन पंचांग). O cartão abre um calendário do mês: cada dia
mostra seu udaya tithi e a forma da Lua, com Ashtami, Chaturdashi, os festivais e os kalyanaks de todos os 24
Tirthankaras em açafrão. O painel ao lado traz, do dia escolhido, a hora em que o tithi termina, o próximo tithi,
o nakshatra, o nascer e o pôr do sol, o festival e os kalyanaks, e os quatro próximos dias de parv e kalyanaks.

![Jain Panchang em uma TV](../../../../addons/jain-panchang/screenshot.jpg)

O texto é em hindi. O cabeçalho mostra os meses lunares, o Vira Nirvana Samvat e o Vikram Samvat.

## Instalar

A partir da raiz do repositório, com JDK 17 e Android SDK 34:

```bash
cd addons/jain-panchang && ./gradlew --no-daemon assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/jain-panchang/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Na tela inicial, aprove **Jain Panchang** quando o launcher perguntar sobre o cartão, ou ative-o depois em
Configurações → Cartões de módulo. O app também está na lista de apps da própria TV.

É o mesmo app de [saranshj4/jain-panchang-tv](https://github.com/saranshj4/jain-panchang-tv),
com o mesmo nome de pacote. Se você instalou o APK de lá, desinstale-o primeiro: os dois são
assinados com chaves diferentes, então um não consegue atualizar o outro.

Para removê-lo: `pm uninstall com.jainpanchang.tv`.

## Controle

| Botão | O que faz |
| --- | --- |
| ◀ ▶ | dia anterior / próximo |
| ▲ ▼ | semana anterior / próxima |
| CH+ / CH− (ou ⏩ ⏪) | próximo mês / mês anterior |
| OK | vai para hoje |
| Manter OK pressionado, ou Menu | configurações: cidade, estilo de mês |
| Voltar | sai |

O app pede uma cidade na primeira vez que é aberto e a usa somente para calcular o nascer e o pôr do sol. A lista tem
cidades de toda a Índia e algumas no exterior; adicione uma linha a `Cities.java` para incluir outra. Os horários estão no
fuso horário da própria TV. Os meses são Purnimant (norte da Índia) ou Amanta (Gujarat, Maharashtra, sul).

## Como as datas são calculadas

As posições do Sol e da Lua são calculadas na TV. Um dia recebe o tithi em curso no nascer do sol, e
os tithis pulados (kshaya) e repetidos (vriddhi) são tratados. As horas de término dos tithis ficam a poucos minutos
das dos panchangs impressos. Se o calendário impresso da sua comunidade diferir em um dia, siga o impresso.

Os tithis dos kalyanaks vêm da tabela do [Jinvani Sangrah](https://www.jinvanisangrah.com/) e
da página [Panch Kalyanaka](https://en.wikipedia.org/wiki/Panch_Kalyanaka) da Wikipédia. Eles estão em
`KALYANAK_TITHIS`, em `JainPanchang.java`; correções com fonte são bem-vindas.

`./gradlew testReleaseUnitTest` confere as datas publicadas dos festivais de 2025 e 2026.

## Permissões

Nenhuma. Nenhum acesso à rede, serviço em segundo plano, anúncio ou rastreamento. A cidade e o estilo de mês ficam no
armazenamento do próprio app.

## Testado em

Hisense HiSmartTV A4 (firmware Vu), Android TV 9.

## Licença

MIT, como o resto deste repositório. A fonte Outfit incluída está sob a SIL Open Font Licence
(`app/src/main/assets/OFL.txt`).
