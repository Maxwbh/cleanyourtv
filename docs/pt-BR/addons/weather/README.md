> Tradução para o português do Brasil de [addons/weather/README.md](../../../../addons/weather/README.md). Em caso de divergência, prevalece a página em inglês.

# Weather

O clima (Weather) de uma cidade, em tela cheia na TV: agora (temperatura, sensação térmica, condições), o índice
de qualidade do ar dos EUA como uma pílula colorida, e os próximos três dias. Para o launcher
[Clean Your TV](../../../../README.pt-BR.md) ele declara um [cartão de módulo](../../modules.md), então, depois que você
responde **Mostrar cartão**, o bloco dele mostra "Weather" com um brilho azul-celeste; em qualquer outra tela
inicial de Android TV ele é um app comum.

![A página do clima](https://raw.githubusercontent.com/Sumyabazar1/cleanyourtv/pr-assets/addon-weather/addon-3-weather.png)

- **A cidade** é escolhida uma vez: digite o nome dela com o teclado do controle (ou por voz), escolha entre os
  resultados, e ela fica guardada. **Trocar cidade**, na parte de baixo, escolhe outra.
- **Os dados** vêm do [Open-Meteo](https://open-meteo.com/), que não exige conta nem chave: o clima vem do modelo
  ICON do DWD (a combinação padrão do Open-Meteo chamou de "overcast", encoberto, uma neve fraca sobre
  Ulaanbaatar; o ICON acertou o que estava caindo), e a qualidade do ar vem do modelo do Copernicus (CAMS),
  mostrada na escala AQI dos EUA.
- **Neve, não chuva, perto de zero grau.** Os modelos classificam a precipitação pela temperatura do ar e chamam
  neve de "chuva fraca" a 1 °C (o ICON e o GFS fizeram isso, em uma nevasca em Ulaanbaatar). O app decide pela
  temperatura de bulbo úmido, que leva em conta quão seco está o ar: a 1 °C ou menos, chuva e garoa são mostradas
  como neve.
- Ele lê o Open-Meteo só enquanto a página está na tela, a cada 30 minutos, ou 5 minutos depois de uma falha.
- Graus Celsius por padrão (Fahrenheit é uma opção abaixo); textos em inglês, alemão, coreano, espanhol, francês, holandês, italiano, português do Brasil, russo ou turco, conforme o idioma da TV; os nomes dos dias seguem o idioma da TV.

## Opções

Abra **Configurações do clima**, ao lado de **Trocar cidade**, na parte de baixo da página. Use Cima/Baixo e OK
para mudar as unidades, a duração da previsão, as duas unidades, a umidade e o vento. Voltar cancela um seletor de
unidade/dias; **Concluído** ou Voltar fecha as configurações. As escolhas são salvas nesta TV e continuam valendo
depois de fechar o app e de reiniciar a TV.

As mudanças de exibição usam a leitura atual, sem outra requisição de rede e sem alterar a hora da atualização
dela. Mudar a duração da previsão faz uma busca quando as configurações são fechadas. **Redefinir configurações do
clima** restaura os padrões do build sem mudar a cidade.

`app/src/main/res/values/options.xml` continua definindo os padrões para uma instalação nova e para a redefinição.
As escolhas salvas prevalecem sobre esses padrões. Sem escolhas salvas, a página é como descrito acima.

| Opção | Padrão | O que faz |
|---|---|---|
| `forecast_days` | `3` | Dias na fileira da previsão depois de hoje, de 3 a 7. Acima de 3, os cartões dos dias dividem a fileira, com nomes de dias abreviados, para que uma semana caiba na tela. |
| `show_humidity` | `false` | A umidade relativa agora, depois de "Sensação térmica de". |
| `show_wind` | `false` | A velocidade do vento agora em km/h, depois de "Sensação térmica de" (mph com `temperature_unit` `f`). |
| `temperature_unit` | `c` | `f` mostra graus Fahrenheit na temperatura de agora, na sensação térmica e nas máximas e mínimas dos dias, convertidos da leitura antes do arredondamento. |
| `show_both_units` | `false` | A temperatura de agora também na outra unidade, no começo da linha "Sensação térmica de" ("22°C · Sensação térmica de 70°"). |

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | Open-Meteo: a busca de lugares, o clima e a qualidade do ar. |

É só isso. O que é enviado: o nome da cidade que você digita na busca e depois a latitude e a longitude desse
lugar. Sem conta, sem telemetria, sem anúncios, sem serviço em segundo plano, sem permissão de localização. A
cidade escolhida fica no armazenamento do próprio app (os backups estão desligados).

## Compilar e instalar

JDK 17 e a plataforma 34 do Android SDK com build-tools 34.0.0, como para o launcher:

```bash
cd addons/weather && ./gradlew assembleRelease
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py --push app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Aperte Home: o launcher pergunta uma única vez se deve mostrar o cartão. Para mudar a resposta depois, mantenha OK
pressionado em Configurações e abra Cartões de módulo.

O build de release é assinado com a chave de depuração para ser instalado por ADB como o launcher. Assine os seus
próprios builds com a sua própria chave se for distribuí-los; o launcher vincula a resposta Mostrar à chave de
assinatura.

## Testado em

Hisense SmartTV 4K FFM (lushan, MediaTek MT9676), Google TV 12 / Android 12: a busca de cidade com o teclado da TV,
a página do clima, a pergunta sobre o cartão, e o cartão mostrado no dock do launcher.

As opções: Xiaomi TV (MiTV-MOOR2), Google TV 11, com `forecast_days` 7, `show_humidity` e `show_wind` ativados.

## Mantenedor

[@Sumyabazar1](https://github.com/Sumyabazar1)
