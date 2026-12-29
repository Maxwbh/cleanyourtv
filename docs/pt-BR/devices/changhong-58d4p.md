> Tradução para o português do Brasil de [docs/devices/changhong-58d4p.md](../../devices/changhong-58d4p.md). Em caso de divergência, prevalece a página em inglês.

# Changhong 58D4P / ZLM97GiT (China, Android 9): troca da tela Início em um aparelho Mstar de 1 GB

Esta é uma nota sobre o launcher (tela inicial) observada por um proprietário, **não uma lista de debloat
testada** nem uma pasta de `examples/`. O aparelho é uma Changhong do mercado chinês rodando CHiQ OS, uma
build AOSP sem GMS. Nenhuma das listas de pacotes Changhong que já existem neste repositório se aplica:
elas cobrem placas ODM para o exterior com AI PONT, enquanto este firmware é uma pilha diferente, com
pacotes próprios do fabricante. Todas as afirmações abaixo foram observadas nesta única unidade; não está
estabelecido se a mesma build é distribuída em outros lotes da 58D4P.

| Campo | Valor observado |
|---|---|
| Modelo / dispositivo Android | `ChangHong Android TV` / `ChangHong` |
| Android / API | `9` / `28` |
| Build fingerprint | `changhong/changhong_MT9632_cn/changhong_MT9632_cn:9/PPR2.180905.006.A1/V2.00203:user/dev-keys` |
| Placa | `ro.board.platform=m7332`, kernel `4.9.118+` (Mstar MT9632) |
| Versão do software da TV | `ZLM97GiT-V2.00203-EMMC`, compilada em 2025-09-15 15:52 |
| Parâmetro de painel | `CHT-SU-C580U19-E1-E` (menu de fábrica, índice 1) |
| ABIs de aplicativos | `armeabi-v7a,armeabi` (apenas 32 bits, sem 64 bits) |
| RAM | `MemTotal: 911504 kB` (cerca de 890 MB) |
| Tela | 1920×1080 a 240 dpi informados ao Android; saída HDMI travada em `2160p30hz` pelo u-boot |
| ADB de rede | **fechado nesta unidade.** A porta 5555 responde com um token ADB `AUTH`, mas nenhuma chave é aceita: a entrada das opções do desenvolvedor foi removida desta build e o menu de fábrica não tem opção de ADB |

## Troca da Home

O launcher foi instalado e definido como Início com `cmd package set-home-activity`, e então o launcher
original foi desativado. A tela Início original neste aparelho é `com.changhong.system.launcher.v2`; deixá-lo
ativado é o que retoma a tela Início, e ele faz isso **sem perguntar**: depois de uma reinicialização, ele se
redefiniu como Início preferida enquanto o launcher de terceiros continuava instalado e ativado. Essa é a
única coisa que vale a pena copiar desta nota: desative o launcher original antes da primeira
reinicialização e depois confirme o resultado em vez de confiar no silêncio do comando.

A mesma fronteira de reinicialização mostrou um segundo comportamento que vale conhecer. Neste firmware,
um `cmd package set-home-activity` emitido enquanto a TV está a meio caminho da espera pode se perder sem
mensagem de erro, portanto um comando que não imprimiu nada não prova nada. A verificação que se
sustentou foi ler a tela Início resolvida pelo shell depois da reinicialização:

```text
adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell dumpsys activity activities | grep mResumedActivity
```

Três candidatos apareceram com tudo ativado: o launcher de terceiros,
`com.changhong.system.launcher.v2` e
`com.android.tv.settings/.system.FallbackHome`, o último recurso do próprio framework, não um app do
fabricante. Com o launcher do fabricante desativado, só o substituto é resolvido, e a tecla Início do
controle físico continuou levando a ele ao longo das reinicializações.

## O launcher é encerrado, e não é um vazamento

Este aparelho relata a tela Início ociosa sendo encerrada e iniciada a frio sempre que um app de vídeo tinha
sido aberto: voltar para a Início mostrava a própria tela de abertura "Home is starting" do fabricante.
O low-memory killer do kernel não era a causa. O `MemFree` no momento do encerramento era de 42–69 MB,
bem acima do piso de 24 MB em
`/sys/module/lowmemorykiller/parameters/minfree` do próprio kernel, e aumentar os limites `adj` do kernel
não mudou nada. O encerramento vinha do `lmkd` em espaço de usuário do fabricante, cujos limites ficam em
propriedades `ro.vendor.mstar.lmkd.*` somente leitura e são de cerca de 61 MB livres, não 24 MB.

Uma tela Início de terceiros é um processo em segundo plano entre as aberturas de apps, então, em um aparelho de
890 MB, ela fica bem dentro dessa faixa. Proteger o processo da tela Início por fora do launcher resolveu o
problema; o launcher em si não precisa de mudança, e nada aqui sugere que isso seja um bug do CleanYourTV,
já que o launcher original era encerrado do mesmo jeito. Quem usa uma tela Início de terceiros em um aparelho
Mstar com CHiQ OS e 1 GB de RAM deve esperar isso e não deve entender como mau comportamento do launcher.

## Ligar direto na entrada da TV, com `live_tv_action`

`boot_to_live_tv` precisa de `live_tv_package`, e a intent de abertura dele prefere o ponto de entrada
leanback desse app. O aplicativo de entrada deste aparelho é
`com.changhong.tvap.atv.activity`, e ele não declara nenhuma entrada `LEANBACK_LAUNCHER`, então a rota
leanback não encontra nada:

```text
$ adb shell cmd package resolve-activity -a android.intent.action.MAIN \
    -c android.intent.category.LEANBACK_LAUNCHER com.changhong.tvap.atv.activity
No activity found
```

A activity `MAIN` simples é resolvida, portanto a configuração que funciona é indicar essa ação em
`live_tv_action`, sem envolver nenhuma outra chave:

```json
{"boot_to_live_tv": true,
 "live_tv_package": "com.changhong.tvap.atv.activity",
 "live_tv_action": "android.intent.action.MAIN"}
```

```text
$ adb shell cmd package resolve-activity -a android.intent.action.MAIN com.changhong.tvap.atv.activity
ActivityInfo:
  name=com.changhong.tvap.atv.activity.AtvMainActivity
  enabled=true exported=true
```

O app então abre sozinho a última entrada usada, de modo que a primeira Home depois de uma inicialização
a frio cai na imagem da entrada. Isso fica registrado porque "o app do aparelho não tem ação própria"
leva à conclusão de que `boot_to_live_tv` não pode funcionar nele: `ACTION_MAIN` é uma ação utilizável
aqui, e não foi necessário indicar o componente da activity.

`com.changhong.source/.SourceActivity`, cujo nome sugere a tela de entradas, é um stub de depuração que
desenha um padrão de teste ciano e o texto "Hello World,
SourceActivity!". Ele não é o aplicativo de entrada.

Um detalhe sobre o estado de energia deste modelo importa para testá-lo: a tecla liga/desliga do controle
faz aqui um desligamento de verdade, não uma espera
(`boot reason=shutdown,userrequested`), então cada vez que se liga conta como uma inicialização a frio e
o comportamento de uma vez por inicialização é fácil de observar.

Note que `com.changhong.source/.SourceActivity`, que soa como a tela de entradas, é um stub de depuração
que desenha um padrão de teste ciano e o texto
"Hello World, SourceActivity!". Ele não é o aplicativo de entrada.

## Duas coisas que não são problemas do launcher

**O desligamento é lento e irregular.** Da tecla liga/desliga do controle até a tela escura leva de 10
segundos a mais de um minuto, variando entre tentativas no mesmo dia. Uma consulta ao estado da tela
feita a cada 2 segundos por 16 segundos depois da tecla mostrou o `PowerManager` do Android ainda
totalmente `ON`, então o atraso está abaixo do framework, no serviço de energia do fabricante ou na
sequência de desligamento do painel. Comparações controladas (launcher em primeiro plano ou outro app em
primeiro plano, o auxiliar de proteção de processo em execução ou encerrado, serviços do fabricante
reativados) não produziram uma correlação estável, então esta nota não afirma nenhuma. Apertar a tecla
uma vez e esperar foi o que o proprietário adotou; apertar repetidamente parece reiniciar o temporizador
em vez de ajudar.

**O despertar automático por sinal HDMI vem ativado por padrão, mas só a partir da outra ponta.** Um
aparelho de origem sendo ligado não despertou a TV em três sessões separadas, incluindo uma com o
launcher do próprio fabricante de volta, o que por um momento sugeriu um defeito de firmware. A causa era
o aparelho de origem: o controle HDMI-CEC dele estava desligado, então nenhum comando de despertar era
enviado. Com o CEC ativado na origem, a TV desperta com a entrada na tela e não precisa de nada do
launcher. Vale verificar antes de concluir que um aparelho não consegue fazer isso.

## O que esta nota não estabelece

- **Não há lista de debloat.** Os pacotes do fabricante que foram removidos aqui foram removidos com
  `pm uninstall --user 0`, e não desativados e usados no dia a dia como o
  [fluxo de lista de TV](../workflows/tv-list.md) pede, então eles não são oferecidos como lista.
  Uma passagem de `pm disable-user` neste firmware se comportou de forma diferente de outros aparelhos
  Android 9 em pelo menos um caso, e isso não foi evidência suficiente para publicar uma lista que outros
  aplicariam às cegas.
- **Se o painel de entradas do launcher, a voz, a transmissão (casting) ou o HDMI passthrough funcionam
  além dos caminhos descritos acima.** O app de entrada, o sintonizador e o menu de fontes foram mantidos;
  usou-se a troca de entrada do próprio fabricante.
- **Qualquer coisa sobre outros lotes ZLM97GiT.** A 58D4P é vendida com pelo menos cinco variantes de
  painel compartilhando esta placa, e o parâmetro de painel no menu de fábrica é a única forma confiável
  de diferenciá-las.

Número de série, endereço MAC, endereço de rede local e capturas de tela do painel foram omitidos de
propósito.
