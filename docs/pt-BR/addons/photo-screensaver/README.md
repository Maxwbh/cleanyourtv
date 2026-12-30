> Tradução para o português do Brasil de [addons/photo-screensaver/README.md](../../../../addons/photo-screensaver/README.md). Em caso de divergência, prevalece a página em inglês.

# Photo screensaver (Proteção de tela de fotos)

Uma proteção de tela do sistema (o "Daydream" do Android) para qualquer Android TV ou Google TV que mostra
suas próprias fotos e clipes MP4, separada do launcher. As fotos seguem a ordem dos nomes de arquivo, cada
uma exibida por 20 segundos (ou pelo tempo que você definir na sincronização ou nas configurações), e passam
para a seguinte com fade e animação Ken Burns opcional (zoom e deslocamento). Um clipe é reproduzido uma vez,
sem som e cortado para preencher a tela, e então o ciclo continua; um clipe sozinho fica se repetindo.
Qualquer tecla acorda a TV de volta para onde ela estava.

Pacote `com.gathin.photodream`. Ele aparece como **Fotos** (em holandês: **Foto's**) nas configurações de
proteção de tela da TV. Na tela Início do cleanyourtv também é um cartão de módulo, **Fotos**: OK inicia a mesma
apresentação na hora; manter OK pressionado, Menu ou o botão Configurações do controle abre as configurações;
Voltar sai. Os controles TCL com Google TV enviam o botão de engrenagem como `KEYCODE_NOTIFICATION`, que a
apresentação também trata como Configurações.

## Opções

Com exceção da animação Ken Burns, todas as opções vêm desativadas por padrão. Mude-as nas configurações da
própria proteção de tela (configurações da TV > proteção de tela > Fotos > configurações) ou mantendo OK
pressionado (ou pressionando Menu) na apresentação do cartão. O Google TV não tem entrada de configurações para
outras proteções de tela, então nele só é possível pela apresentação:

| Opção | O que faz |
|---|---|
| Animação Ken Burns (zoom e deslocamento) | Ativa o efeito lento de zoom e deslocamento em cada foto. Ativada por padrão; desative para uma apresentação estática. |
| Fotos nítidas | Desenha as fotos na resolução do próprio painel, para TVs 4K que exibem os apps em 1080p. Somente em tela cheia |
| Tempo por foto | Segundos que cada foto fica na tela, de 5 a 3600. Começa com o valor da sincronização em `seconds.txt` (20 segundos se ausente ou inválido); mudar nas configurações tem precedência sobre a sincronização. |
| Aleatório | Tela cheia: uma nova ordem aleatória a cada rodada em vez da ordem dos nomes de arquivo, e uma rodada nunca começa com a foto que encerrou a anterior. As três fotos impressas já são embaralhadas |
| Hora e data | Uma linha na parte inferior com a hora e a data, que se move um pouco a cada minuto para evitar burn-in |
| A hora a cada foto | A linha aparece por 10 segundos quando cada foto entra e depois some, para que nada fique fixo na tela. Somente em tela cheia: com três fotos impressas a linha permanece |
| Quando a foto foi tirada | Mês e ano, a partir de um nome terminado na data (`trip-20231202.jpg`) ou, se não houver, da data EXIF da câmera |
| Fotos do dia do Bing | 100 fotos do dia do Bing (cerca de 340 MB em uma TV 4K), as mais novas e outras a partir de dezembro de 2023, baixadas enquanto a apresentação está em execução, cada uma com seu crédito no canto superior direito. Somente em tela cheia; veja [Fotos do dia do Bing](#fotos-do-dia-do-bing) |
| Três fotos impressas | Três fotos por vez como impressões inclinadas, a foto inteira, nunca cortada; os clipes são pulados |
| Céu | Atrás das fotos impressas, um céu que acompanha a hora do dia |
| Clima | Temperatura e um símbolo do Open-Meteo a cada 30 minutos, para uma cidade que você digita ou, se não houver, para a localização aproximada da TV |

Para o clima, pressione **Cidade para o clima** abaixo da opção e digite sua cidade (com o país, se o nome for
comum); a geocodificação do Open-Meteo a encontra, e as configurações mostram o lugar encontrado. Com uma
cidade, não é preciso acesso à localização. Sem ela, o clima usa a localização da própria TV, o que exige
acesso à localização (pedido quando você ativa o clima) e os serviços de localização da TV ativados; as
configurações avisam quando eles estão desativados e abrem as configurações de localização da TV. Uma TV não
tem GPS, então essa localização vem apenas da localização por rede do Google, que no Google TV também exige o
consentimento de localização do Google: com ele desativado (`dumpsys activity service
com.google.android.gms/com.google.android.location.internal.GoogleLocationManagerService` imprime `nlp
consent=false`), a TV nunca sabe onde está e nenhum clima aparece. As fotos impressas, o céu e a data na foto
vêm do Photo Prints, de [@shivamsingh262](https://github.com/shivamsingh262) (#936).

## Fotos nítidas

Muitas TVs 4K montam os apps em 1920x1080 e ampliam o resultado (nesse caso, `wm size` imprime um tamanho
físico de 3840x2160 e um override de 1920x1080). Nelas, uma foto em uma view comum nunca tem mais de 1080
linhas próprias, por maior que seja o arquivo. Com esta opção ativada, as fotos são desenhadas em uma
superfície do tamanho do painel, que chega a ele pixel por pixel; a hora, a data e o clima ficam na janela
acima dela. Nada muda em uma TV cujos apps já rodam no tamanho do painel.

Isso custa memória: duas fotos do tamanho do painel em cores completas, cerca de 33 MB cada em 4K, e por um
momento até 160 MB a mais enquanto um original grande da câmera é ajustado ao painel. Deixe desativada em uma
TV com 1 GB de RAM. Os clipes não são afetados: são reproduzidos na janela, como antes.

## Instalação

JDK 17 e Android SDK 34, como no launcher, e o `tools/venv` do README principal. Os pequenos scripts
`gradlew` reutilizam o wrapper do Gradle fixado do launcher com esta pasta como projeto, então nenhum JAR do
wrapper é copiado para o complemento; mantenha esta pasta dentro do repositório ao compilar.

```sh
TV_HOST=192.168.1.50 addons/photo-screensaver/build-and-install.sh
```

```powershell
powershell -ExecutionPolicy Bypass -File addons\photo-screensaver\build-and-install.ps1 -TvHost 192.168.1.50
```

## Suas fotos

Crie uma pasta `pictures/` aqui (ela está no .gitignore, então suas fotos continuam sendo só suas), coloque
nela fotos (JPG, PNG, WebP, até 10 MB, no máximo 4K) e clipes MP4 (H.264 ou HEVC, até 1 GB), com nomes formados
apenas por letras, dígitos, `-`, `_` e `.`, no máximo 100 arquivos, e execute:

```sh
TV_HOST=192.168.1.50 addons/photo-screensaver/sync.sh                          # ou passe outra pasta
TV_HOST=192.168.1.50 SECONDS_PER_PICTURE=30 IDLE_MINUTES=5 START=1 addons/photo-screensaver/sync.sh
TV_HOST=192.168.1.50 START=1 addons/photo-screensaver/sync.sh                  # e mostre agora
TV_HOST=192.168.1.50 addons/photo-screensaver/sync.sh --off                    # volta à proteção de tela anterior
```

```powershell
addons\photo-screensaver\sync.ps1 -TvHost 192.168.1.50 [-Seconds 30] [-IdleMinutes 5] [-Start]
addons\photo-screensaver\sync.ps1 -TvHost 192.168.1.50 -Off
```

Isso torna Fotos a proteção de tela da TV e sincroniza a pasta por md5: só arquivos novos ou alterados são
enviados, e os arquivos que você removeu são removidos da TV. Uma sincronização interrompida (standby, queda do
Wi-Fi) é concluída executando-a de novo. Os arquivos passam pelo shell em base64, a cerca de 200 KB/s, então
use clipes curtos: um minuto de 1080p a 8 Mbit/s tem cerca de 60 MB, aproximadamente cinco minutos de envio. A
proteção de tela que a TV tinha antes da primeira execução é lembrada para o `--off`;
`build-and-install.sh --uninstall` faz o `--off` e remove o app.

Defina o tempo por foto com `sync.ps1 -Seconds` ou `SECONDS_PER_PICTURE` no `sync.sh` (de 5 a 3600 segundos,
padrão 20). A sincronização grava `seconds.txt`, que fornece o intervalo até você mudá-lo nas configurações do
app. Só abrir as configurações ou focar o campo não salva um valor próprio. Um valor salvo tem prioridade sobre
sincronizações posteriores, tanto em tela cheia quanto no modo de três fotos impressas. Abra as configurações
da proteção de tela na TV (configurações da TV > proteção de tela > Fotos > configurações) ou mantenha OK
pressionado / pressione Menu no cartão Fotos na tela Início do launcher. O tempo de inatividade (quando a proteção de
tela começa) é definido com `sync.ps1 -IdleMinutes` ou com a variável de ambiente `IDLE_MINUTES` no `sync.sh`.

## Fotos do dia do Bing

Desativado por padrão. Quando ativado, a apresentação acrescenta às fotos que você sincronizou outras que ela
mesma baixa, então também funciona com a pasta `pictures/` vazia. Ela mantém na TV um conjunto de 100 fotos do
dia do Bing:

- **Os dias mais recentes**, do próprio feed do Bing (`www.bing.com/HPImageArchive.aspx`, no mercado da TV),
  que lista os últimos 15 dias e é consultado no máximo a cada seis horas.
- **Dias anteriores**, escolhidos ao acaso na lista que o projeto de código aberto
  [Bing Wallpaper Archive](https://github.com/npanuhin/Bing-Wallpaper-Archive) publica para a edição
  americana do Bing. Essa lista é um arquivo de terceiros (`bing.npanuhin.me/US/en.json`, cerca de 5 MB), lido
  no máximo uma vez por semana e guardado na TV como um arquivo de texto de cerca de 185 KB. Só são usados os
  dias com imagem 4K no bing.com, ou seja, a partir de dezembro de 2023: 1.089 dias em dezembro de 2026. O
  feed do próprio Bing só alcança 15 dias atrás.

Com o conjunto completo, 10 das fotos baixadas há mais tempo são trocadas a cada dia por outras da lista. Toda
foto vem do próprio bing.com: um endereço da lista que não seja uma imagem 4K no bing.com é ignorado, então a
lista não pode mandar a TV para nenhum outro lugar. Se o arquivo sair do ar, o feed continua sozinho.

Só são mantidas imagens com pelo menos o tamanho do painel da TV, então nada na tela é ampliado: 3840x2160 em
uma TV 4K, e a versão 1080p do Bing em um painel 1080p. O crédito de cada foto (o que ela mostra e quem a tirou)
fica guardado ao lado dela e aparece no canto superior direito enquanto a foto está na tela. As três fotos
impressas usam apenas as fotos sincronizadas.

**Tamanho do download:** em 4K as fotos têm em média cerca de 3,4 MB, então o conjunto ocupa cerca de 340 MB em
`Android/data/com.gathin.photodream/files/web`. Depois disso, um dia em que a proteção de tela é executada custa
cerca de 40 MB (as 10 fotos trocadas e a do novo dia), mais a lista de 5 MB uma vez por semana. Os downloads só
acontecem enquanto a proteção de tela ou a apresentação do cartão está em execução, nunca em segundo plano, e
param quando ela para. Na primeira execução, "Buscando fotos na web" aparece até a primeira foto chegar. As
fotos ficam na TV quando a opção é desativada, sem serem exibidas, e somem quando o app é removido.

## Memória

São mantidas no máximo duas fotos do tamanho da tela, como bitmaps de GPU, e um player de vídeo por hardware.
Uma foto 4K é decodificada no tamanho da tela. Em uma TCL 43P69K (1,5 GB), um clipe 1080p foi reproduzido com a
proteção de tela usando cerca de 42 MB e ainda 705 MB de RAM livres.

Com as fotos nítidas ativadas, as duas fotos têm o tamanho do painel. Em uma TCL 75QM8L (2,3 GB, Mali-G57), a
proteção de tela mostrou fotos de 3840x2160 a 60 quadros por segundo constantes, inclusive nas transições,
usando cerca de 49 MB próprios e com 680 MB de RAM ainda livres.

## Permissões

- **Rede: `INTERNET` e `ACCESS_COARSE_LOCATION`**. `INTERNET` é usada apenas pelas opções de clima e de fotos
  do Bing, ambas desativadas por padrão, e a localização apenas pelo clima sem uma cidade digitada. Com o clima
  ativado, as coordenadas da cidade digitada ou, se não houver, a localização aproximada da TV, arredondadas
  para duas casas decimais (cerca de 1 km), vão para `api.open-meteo.com` a cada 30 minutos enquanto a proteção
  de tela está em execução, e voltam a temperatura e o código do tempo, com a indicação de se é dia. Uma cidade
  digitada é enviada uma vez, como foi digitada, com o idioma da TV, para `geocoding-api.open-meteo.com`, quando
  é informada; com uma cidade definida, a permissão de localização não é pedida. Com as fotos do Bing ativadas,
  o app pergunta ao feed do Bing em `www.bing.com` quais fotos existem, lê a lista das antigas no serviço de
  terceiros `bing.npanuhin.me` uma vez por semana e baixa as fotos de `bing.com`, cerca de 340 MB para o
  conjunto em uma TV 4K ([Fotos do dia do Bing](#fotos-do-dia-do-bing)). Essas requisições levam o nome do app
  e o endereço deste repositório como User-Agent, e a do feed também o idioma e o país da TV (`mkt=en-US`);
  nenhuma localização, nenhuma conta e nada que identifique a TV além do seu endereço de rede. Nada mais sai;
  com as duas opções desativadas, o app não faz nenhuma conexão de rede.
- Nenhuma permissão de armazenamento e nenhum serviço em segundo plano: as fotos ficam na TV, nas pastas do
  próprio app (`Android/data/com.gathin.photodream/files/pictures`, e `files/web` para as do Bing), e são
  removidas com o app.
- **`SlideshowActivity`** (exportada) é o cartão de módulo; **`SettingsActivity`** (exportada) é aberta pelas
  configurações de proteção de tela da TV. As duas só mostram a apresentação ou mudam suas opções.
- **`FilesProvider`** (exportado) é por onde o `sync.sh` grava as fotos, para que elas pertençam ao app: na TCL
  G10, um arquivo que o shell do adb copia para `Android/data` não pode ser lido pelo app. Só pode usá-lo quem
  tem `WRITE_SECURE_SETTINGS`, que o shell do adb tem e apps comuns não conseguem obter, e só são aceitos nomes
  de fotos e clipes e `seconds.txt`.
- **`PhotoDream`** é o serviço da proteção de tela, vinculado apenas pelo sistema (`BIND_DREAM_SERVICE`).
- **Somente TCL:** `build-and-install.sh` permite `APP_AUTO_START` com `appops`, porque o TclAppBoot da TCL
  bloqueia o provider sem isso. Em outros aparelhos essa op não existe e a linha não faz nada.

## Testado em

TCL 43P69K (G10, Google TV 12, Realtek), Holanda.

Fotos do dia do Bing: TCL 75QM8L (G17, Google TV 14, MediaTek), EUA, de 14 de novembro a 9 de dezembro de 2026,
uma unidade. O conjunto chegou a 100 fotos a partir do feed e da lista do arquivo, 343 MB no total, e uma foto
retirada dele foi baixada de novo em 3840x2160 com seu crédito.
