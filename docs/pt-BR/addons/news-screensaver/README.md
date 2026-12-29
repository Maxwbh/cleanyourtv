> Tradução para o português do Brasil de [addons/news-screensaver/README.md](../../../../addons/news-screensaver/README.md). Em caso de divergência, prevalece a página em inglês.

# News screensaver (Proteção de tela de notícias)

Uma proteção de tela do sistema (o "Daydream" do Android) para qualquer Android TV ou Google TV que mostra as
notícias dos feeds RSS e Atom que você escolher: uma manchete por vez, grande, com a fonte, há quanto tempo foi
publicada e um breve resumo, passando à seguinte com uma transição suave depois de 15 segundos (ou do tempo que você
definir). Ao lado, um código QR abre a matéria no seu celular, e "3 / 34" abaixo dele diz onde você está. As
manchetes de vários feeds se alternam, as mais novas primeiro, e tudo com mais de dois dias fica de fora. Há um
relógio no canto. O layout é fixo: fonte, manchete, resumo, contagem e código mantêm seus lugares de uma manchete para
a outra, e uma manchete longa recebe letras menores em vez de mais linhas. Contra o burn-in, a imagem inteira se
desloca junta, 6 dp em torno de um pequeno círculo, um passo lento a cada dois minutos. A mesma notícia publicada
palavra por palavra por dois jornais (texto de agência) aparece uma só vez.

Esquerda e Direita no controle avançam e voltam pelas manchetes, na hora, e o temporizador recomeça. Qualquer outra
tecla acorda a TV de volta para onde ela estava.

Pacote `com.gathin.newsdream`. Ele aparece como **Notícias** (em dinamarquês: **Nyheder**) nas configurações de
proteção de tela da TV. Na tela Início do cleanyourtv também é um cartão de módulo, **Notícias**: OK mostra as manchetes na
hora, Esquerda e Direita passam por elas, e qualquer outra tecla volta para a tela Início, como na proteção de tela.

![A proteção de tela de notícias em uma TV Philips: uma manchete da TV 2 com seu código QR](../../../../addons/news-screensaver/screenshot.jpg)

## O que você pode definir

| Configuração | Padrão | Onde |
|---|---|---|
| Feeds: até 10 endereços RSS ou Atom, somente `https://` | BBC News, World | `feeds.txt` e `setup.sh`, ou as configurações na TV |
| Segundos por manchete: de 5 a 600 | 15 | `SECONDS_PER_HEADLINE` / `-Seconds`, ou as configurações na TV (de 8 a 120, em etapas) |
| Quando a proteção de tela começa: minutos sem pressionar uma tecla | o da própria TV | `IDLE_MINUTES` / `-IdleMinutes`, ou as configurações de proteção de tela ou de energia da própria TV |

As configurações na TV ficam na entrada da própria proteção de tela (configurações da TV > Proteção de tela >
Notícias > configurações). O Google TV não tem entrada de configurações para outras proteções de tela, então nele use o
`setup.sh`. Digitar o endereço de um feed com o controle funciona, mas o `setup.sh` é mais rápido.

## Instalação

JDK 17 e Android SDK 34, como no launcher, e o `tools/venv` do README principal. Os pequenos scripts `gradlew`
reutilizam o wrapper do Gradle fixado do launcher com esta pasta como projeto, então mantenha esta pasta dentro do
repositório ao compilar.

```sh
TV_HOST=192.168.1.50 addons/news-screensaver/build-and-install.sh
```

```powershell
powershell -ExecutionPolicy Bypass -File addons\news-screensaver\build-and-install.ps1 -TvHost 192.168.1.50
```

## Escolha os feeds e torne-a a proteção de tela

Copie `feeds.example.txt` para `feeds.txt` (o git o ignora), coloque um endereço de feed por linha (linhas que começam
com `#` são puladas) e execute. Um nome antes do endereço e uma barra vertical, `Ekstra Bladet | https://...`, é
mostrado como fonte em vez do título do próprio feed, que às vezes é só "Nyheder". A mesma forma funciona nas
configurações na TV.

```sh
TV_HOST=192.168.1.50 addons/news-screensaver/setup.sh                              # feeds.txt, ou passe outro arquivo
TV_HOST=192.168.1.50 SECONDS_PER_HEADLINE=20 IDLE_MINUTES=10 START=1 addons/news-screensaver/setup.sh
TV_HOST=192.168.1.50 addons/news-screensaver/setup.sh --default-feeds              # volta ao feed embutido
TV_HOST=192.168.1.50 addons/news-screensaver/setup.sh --off                        # volta à proteção de tela anterior
```

```powershell
addons\news-screensaver\setup.ps1 -TvHost 192.168.1.50 [D:\my-feeds.txt] [-Seconds 20] [-IdleMinutes 10] [-Start]
addons\news-screensaver\setup.ps1 -TvHost 192.168.1.50 -DefaultFeeds
addons\news-screensaver\setup.ps1 -TvHost 192.168.1.50 -Off
```

Isso torna Notícias a proteção de tela da TV e muda só o que você passar: execute sem um arquivo de feeds (e sem
`feeds.txt` aqui) e os feeds na TV ficam como estão. Os feeds e os segundos são gravados pelo provider do próprio app,
que só o shell do ADB pode usar. A proteção de tela que a TV tinha antes da primeira execução é lembrada para o
`--off`; `build-and-install.sh --uninstall` faz o `--off` e remove o app.

`IDLE_MINUTES` define `screen_off_timeout`, o tempo após o qual a TV inicia a proteção de tela; na maioria das TVs o
mesmo valor está em configurações da TV > Proteção de tela (ou Economia de energia) como "When to start" ("Quando
iniciar"). Alguns aparelhos entram em standby em vez de mostrar a proteção de tela nesse momento: nesse caso, escolha o
tempo nas configurações da própria TV.

O endereço de um feed geralmente tem um link no site como "RSS", ou é encontrado acrescentando `/rss` ou `/feed` ao
endereço de uma seção. Alguns que funcionam:

| Feed | Endereço |
|---|---|
| DR, últimas notícias | `https://www.dr.dk/nyheder/service/feeds/senestenyt` |
| TV 2 Nyheder | `https://feeds.services.tv2.dk/api/feeds/nyheder/rss` |
| Ekstra Bladet, Nyheder | `https://ekstrabladet.dk/rssfeed/nyheder/` |
| B.T., mais recentes | `https://www.bt.dk/bt/seneste/rss` |
| BBC News, World | `https://feeds.bbci.co.uk/news/world/rss.xml` |
| The Guardian, World | `https://www.theguardian.com/world/rss` |
| NPR News | `https://feeds.npr.org/1001/rss.xml` |

`feeds.example.txt` traz os cinco primeiros ativados, com nomes.

## O código QR

Ele contém o link do próprio item (RSS `<link>`, Atom `<link href>`), desenhado na TV por um pequeno codificador
embutido (modo byte, nível de correção de erros M, até 400 caracteres), então nada a mais é buscado nem enviado para
criá-lo. Um item sem link, ou com um mais longo, não mostra código. Ele é desenhado no azul-marinho da tela sobre um
cinza-azulado suave, e não preto no branco, para não ofuscar; os celulares o leem do sofá com contraste de cerca de 9:1.

## Como ele busca

Os feeds são lidos quando a proteção de tela ou o cartão começa, depois a cada 15 minutos enquanto está na tela, ou 2
minutos depois de tudo falhar. Nada é executado em segundo plano quando não está na tela. A última lista boa fica
guardada no armazenamento do app, então a proteção de tela mostra manchetes na hora e, sem rede, as últimas que tinha.
Um feed que falha é pulado e os outros continuam aparecendo. Cada resposta é lida até 2 MB, com no máximo 20 itens por feed; 60 manchetes no total.

## Memória

Sem fotos e sem web view: uma tela de views de texto, uma lista de no máximo 60 manchetes curtas, um código QR por vez
(desenhado como retângulos, sem bitmap) e uma thread para as buscas. O APK release tem cerca de 30 KB.

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | Para buscar os feeds que você definiu, por HTTPS, enquanto a proteção de tela ou o cartão está na tela. |

É só isso. O que sai é um GET simples para cada endereço de feed, com o user agent
`cleanyourtv-news/1.0`; cada site de notícias vê o endereço IP da TV, como em qualquer visita. Sem conta, sem telemetria,
sem anúncios, sem serviço em segundo plano, sem localização. Feeds, segundos e as manchetes em cache ficam no
armazenamento do próprio app (os backups estão desativados). O provider pelo qual o `setup.sh` grava exige
`WRITE_SECURE_SETTINGS`, que o shell do ADB tem e os apps não, então nenhum outro app pode mudar os feeds.

## Testado em

Philips 2021/22 UHD Android TV, Android 11: instalado com `build-and-install.sh`, feeds e segundos definidos com
`setup.sh`, a proteção de tela iniciada, manchetes de DR, TV 2, Ekstra Bladet, B.T. e BBC com letras dinamarquesas, os
códigos QR lidos de volta a partir de capturas de tela da TV, a navegação com Esquerda e Direita, e Cima, Baixo, OK,
Voltar e um dígito, cada um acordando a TV para a Home. O parser, a mesclagem e o codificador QR têm testes unitários
JVM (`./gradlew testReleaseUnitTest`).

## Mantenedor

[@modist](https://github.com/modist)
