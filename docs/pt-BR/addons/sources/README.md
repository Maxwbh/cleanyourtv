> Tradução para o português do Brasil de [addons/sources/README.md](../../../../addons/sources/README.md). Em caso de divergência, prevalece a página em inglês.

# Sources

O Sources (Fontes) mostra as entradas da TV pelos nomes que os próprios dispositivos se dão: "PlayStation 5" e "Apple TV"
em vez de "HDMI 2" e "HDMI 3". Os dispositivos HDMI-CEC informam seus nomes à TV, que lista cada um como uma entrada sob a
porta dele; esta tela mostra esses nomes (ou o nome que você deu a uma porta nas configurações da TV), os conectados
primeiro e com brilho total, e OK muda para um deles. A TV ao vivo vem por último. Para o launcher
[Clean Your TV](../../../../README.pt-BR.md) ele declara um [cartão de módulo](../../modules.md): depois que você responde
**Mostrar cartão**, o bloco dele mostra "Devices" (dispositivos) com um brilho verde. Em qualquer outra tela inicial de
Android TV ele é um app comum. (O launcher reserva para si o nome do próprio menu Entradas, em inglês e no idioma da TV.
Em francês esse nome é "Sources", por isso o cartão se chama Devices.)
A tela está em inglês, francês, italiano e português do Brasil.

![Sources em uma TV](../../../../addons/sources/screenshot.jpg)

Uma porta com um dispositivo é uma linha com o nome desse dispositivo, com "HDMI 2 · conectado" embaixo; uma porta com
vários (um receiver e o console ligado a ele) tem uma linha para cada um; uma porta sem nada mantém o próprio nome
e aparece esmaecida.

## Permissões

Nenhuma. Ele lê a lista de entradas da TV pelo `TvInputManager`, que não exige permissão; a visibilidade de pacotes se
limita aos serviços de entrada de TV. Sem permissão de internet: nada sai da TV. Sem serviço em segundo plano, contas,
telemetria, anúncios ou bibliotecas. Nada é armazenado.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como para o launcher. Da raiz do repositório, com o ADB ativado:

```bash
TV_HOST=<tv ip> addons/sources/install.sh
```

Só para compilar: `cd addons/sources && ./gradlew assembleRelease`; os testes de JVM rodam com `./gradlew testReleaseUnitTest`.

## Limitações

- **Os nomes dos dispositivos exigem HDMI-CEC** na TV e no dispositivo (ele tem nomes de marca: Anynet+, BRAVIA Sync,
  SimpLink, EasyLink…). Sem ele, a linha mantém o nome da porta.
- **A troca** abre a entrada pelo app de entradas da própria TV, como faz o menu Entradas do launcher; uma TV sem
  um app desses avisa isso.
- **"Conectado"** é o que a TV informa para cada porta. Algumas TVs informam uma porta como conectada (ou conectada, em
  espera) sempre que há algo plugado, esteja ligado ou não; a MOKA R8G informa a entrada AV dela como
  conectada sem nada nela.
- **Um cartão.** A spec dos cartões permite um cartão por app, então os dispositivos são linhas lá dentro, não cartões próprios.

## Testado em

MOKA R8G (Android 14), em um app de tela inicial que implementa a spec dos cartões de módulo: a pergunta do cartão e o cartão, três portas HDMI que a TV informa como conectadas em espera, AV e TV ao vivo. Nenhum dispositivo HDMI-CEC estava ligado, então os nomes de dispositivos são cobertos só pelos testes de JVM (portas, dispositivos atrás de uma porta, os nomes dados pelo dono, espera).

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
