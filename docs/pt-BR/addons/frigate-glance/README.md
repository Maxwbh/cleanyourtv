> Tradução para o português do Brasil de [addons/frigate-glance/README.md](../../../../addons/frigate-glance/README.md). Em caso de divergência, prevalece a página em inglês.

# Frigate Glance

Um complemento da comunidade, não feito pelo projeto Frigate nem afiliado a ele.

## O que ele faz

Enquanto você assiste a qualquer coisa na TV (um app, TV ao vivo, uma entrada HDMI), um pequeno cartão desliza
para um canto no momento em que o [Frigate](https://frigate.video) gera um alerta: qual câmera, o que ela viu
(e quem ou qual placa, quando o Frigate sabe), a imagem com uma caixa em volta do objeto e uma barra fina no
alto da imagem, que fica vermelha enquanto o evento continua e vai se esgotando depois que ele termina, como no
Peek. O cartão sai sozinho alguns segundos depois do fim do evento.

Enquanto há um cartão na tela, os botões do controle indicados nele agem sobre ele: **Dismiss** (Dispensar,
padrão ◀) o fecha, **Snooze** (Adiar, padrão ▶) o fecha e mantém todos os cartões afastados por um tempo
(padrão: 1 hora), e o opcional **Full screen** (Tela cheia, padrão ▲) abre aquela câmera na tela inteira até
você apertar Voltar. Cada um pode ser configurado para agir só quando mantido pressionado, contra um toque
acidental enquanto você navega em um app; nesse caso, uma pílula vai se desenhando em volta da ação enquanto o
botão é mantido pressionado e fica verde quando soltar vai acioná-la. Todos os outros botões continuam
controlando o que você assiste, e quando não há cartão na tela o complemento não lê botão nenhum. Um selo na
imagem mostra se ela é vídeo ao vivo (um ícone de câmera sobre vermelho) ou instantâneos (quadros empilhados).

Por padrão, só os **alertas** do Frigate abrem um cartão, então o que merece interromper um filme é definido
uma única vez, nas configurações de revisão do Frigate (por exemplo, uma pessoa em uma zona obrigatória), e a
tela de configurações restringe ainda mais por câmera e objeto.

![O cartão do complemento na grade do launcher](../../../../addons/frigate-glance/docs/card-in-grid.jpg)

## Permissões

| Permissão | Por quê |
|---|---|
| Sobrepor a outros apps (`SYSTEM_ALERT_WINDOW`) | Para desenhar o cartão sobre o que estiver passando. O cartão nunca recebe foco nem toques. Concedida pelo `install.sh` (a TCL a esconde nas Configurações). |
| Serviço de acessibilidade (`KeyService`) | Para captar os botões do cartão (Dismiss, Snooze e, quando ativado, Full screen) enquanto há um cartão na tela. Ele liga a filtragem de teclas só enquanto um cartão aparece e a desliga em seguida, e não lê nenhuma outra tecla nem o conteúdo da tela. |
| Internet (`INTERNET`) | Para acessar o seu broker MQTT e o seu servidor Frigate, e nada mais: sem telemetria, sem verificação de atualizações, sem anúncios. |
| Serviço em primeiro plano (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`) | Um único serviço em segundo plano mantém a conexão MQTT aberta (um keep-alive a cada 30 s, sem polling). |
| Iniciar com a TV (`RECEIVE_BOOT_COMPLETED`) | Para reconectar depois de reiniciar. Em aparelhos TCL, o `install.sh` também permite o app-op `APP_AUTO_START`, sem o qual o firmware da TCL bloqueia isso. |

Dois componentes só podem ser usados pelo shell do ADB (exigem `WRITE_SECURE_SETTINGS`, como o
ThemeProvider do launcher): o `ConfigProvider` recebe o `config.json` do `install.sh`, para que o arquivo
pertença ao complemento e não ao shell, e o `TestCardReceiver` mostra um cartão de teste sobre o que estiver passando.

## Configuração

1. Crie um arquivo de configuração a partir de [`config.example.json`](../../../../addons/frigate-glance/config.example.json) e mantenha-o fora do
   repositório (`backup/` é ignorado pelo git). Use um usuário do Frigate com o papel **viewer** (nomes de
   usuário do Frigate não aceitam `-`) e um usuário MQTT só dele, em vez das suas contas principais.
2. Instale, a partir da raiz do repositório, com o ADB ligado como para o launcher:

   ```bash
   TV_HOST=<tv ip> addons/frigate-glance/install.sh backup/frigate-glance-config.json
   ```

   Sem JDK nem Android SDK neste computador, compile antes no Docker e pule a etapa de build:
   `tools/docker-build.sh addons/frigate-glance`, depois o mesmo comando com `SKIP_BUILD=1` na frente.

   Ele compila o complemento, instala, concede a sobreposição e o início automático, envia a configuração, ativa
   o serviço de teclas ao lado de qualquer outro que o launcher use, e imprime `Config: read by the app`,
   `MQTT: ok` e `Frigate: ok` (ou o que deu errado); depois mostra um cartão de teste. O arquivo enviado é
   apagado da TV assim que o complemento o lê.
3. Aperte Home e responda **Mostrar cartão** quando o launcher perguntar sobre o cartão do complemento. Abra-o
   para ver as configurações, em cinco seções: **Overview** (Visão geral: adiamento, estado da conexão),
   **Cameras** (Câmeras: quais câmeras, e se as adicionadas depois contam), **Alerts** (Alertas: só alertas ou
   também detecções, quais objetos), **Card** (Cartão: um cartão de teste para qualquer câmera, tamanho, canto,
   quanto tempo fica, vídeo ao vivo, caixas) e **Remote** (Controle: cada tecla escolhida ao apertá-la, manter
   pressionado para agir, tela cheia). As configurações alteradas ali valem até o próximo envio de configuração.

## Chaves de configuração

| Chave | Padrão | Significado |
|---|---|---|
| `mqtt` | obrigatória | `mqtt://user:password@host:1883`; use codificação percentual para `@ : /` no usuário ou na senha |
| `frigateUrl` | obrigatória | `https://host:8971` (porta autenticada) ou `http://host:5000` |
| `frigateUser`, `frigatePassword` | vazio | Login do Frigate; o certificado é aceito no primeiro contato e fixado. O Frigate cria um novo, autoassinado, sempre que o contêiner dele é recriado (uma atualização), a menos que `/etc/letsencrypt` seja um volume; nesse caso, Overview mostra **New certificate** (Novo certificado) com as duas impressões digitais, e OK na linha do Frigate passa a confiar nele |
| `topicPrefix` | `frigate` | Prefixo dos tópicos MQTT do Frigate |
| `cameras` | `{}` (todas) | nome da câmera para o nome mostrado no cartão; só as câmeras listadas |
| `newCameras` | `false` | com `cameras` preenchida: câmeras que o Frigate ganhar depois também abrem cartões |
| `camerasOff` | `[]` | câmeras desligadas (a tela de configurações escreve isto) |
| `labels` | `[]` (todos) | objetos que podem abrir um cartão, ex.: `["person"]` |
| `severity` | `alerts` | `alerts` ou `alerts_and_detections` |
| `corner` | `top-right` | `top-left`, `bottom-left`, `bottom-right` |
| `cardScale` | `100` | tamanho do cartão em porcentagem (50 a 200), imagem e texto juntos |
| `dismissSeconds` | `8` | segundos que o cartão fica depois que os objetos do alerta saíram (1 a 120); um objeto que volta interrompe a contagem |
| `dismissOnStationary` | `true` | um objeto parado conta como se tivesse saído, como no Peek |
| `snoozeMinutes` | `60` | duração de um adiamento (5 a 720) |
| `liveVideo` | `true` | imagem ao vivo pela porta RTSP 8554 do go2rtc; `false` atualiza um instantâneo a cada segundo |
| `streams` | `{}` | câmera para o stream do go2rtc usado no vídeo ao vivo, quando o stream ao vivo do próprio Frigate é grande demais |
| `rtspUser`, `rtspPassword` | vazio | credenciais RTSP do go2rtc, se definidas |
| `boxes` | `true` | caixas em volta dos objetos detectados |
| `fullscreen`, `fullscreenKey` | `false`, `KEYCODE_DPAD_UP` | uma terceira tecla do cartão que abre a câmera em tela cheia; Voltar retorna |
| `dismissHold`, `snoozeHold`, `fullscreenHold` | `false` | a tecla só age quando mantida pressionada por 0,6 s; um toque rápido não faz nada |
| `dismissKey`, `snoozeKey` | `KEYCODE_DPAD_LEFT`, `KEYCODE_DPAD_RIGHT` | nomes de teclas do Android; Voltar, OK, Enter e Início são recusadas |

## Vídeo ao vivo

O vídeo ao vivo vem da porta RTSP do go2rtc (8554) no host do Frigate, decodificado pelo decodificador de vídeo
da própria TV. Enquanto outro app reproduz som, o cartão mostra instantâneos no lugar: na TV de teste, um
segundo stream de vídeo ao lado de um vídeo do YouTube em reprodução falhou e fez o YouTube travar por um
momento. Sobre a tela inicial e os menus ele passa ao vivo, com o primeiro quadro depois de cerca de 1,3 s. O
stream principal de uma câmera pode ser grande (as câmeras de teste enviam 2560x1920); publicar o substream da
câmera no go2rtc e indicá-lo em `streams` deixa tudo mais leve.

Um replay de depuração do Frigate (câmera `_replay_<name>`) conta como a câmera que ele reproduz e aparece como
"Name (replay)". O Frigate não publica itens de revisão para um replay, então cada objeto rastreado faz as vezes
de um alerta, e o go2rtc não tem stream para ele, por isso um cartão de replay sempre mostra instantâneos.

## Testado em

TCL 65Q650G (Android TV 11, Realtek RTD2851, 2 GB) com o launcher de referência 2.6, Frigate 0.18.2 e o
broker Mosquitto do Home Assistant. Conferido com o controle real: Dismiss e Snooze sobre um vídeo do YouTube em
reprodução sem que ele avançasse ou voltasse, todas as outras teclas passando direto, os botões Netflix,
YouTube, Prime, Configurações e Entrada do launcher inalterados, o cartão sobre a tela inicial, o YouTube e a
tela de configurações, a reconexão depois de reiniciar sem abrir o app, manter pressionado para adiar, e um
replay de depuração de uma câmera no Frigate. Memória: cerca de 25 MB em repouso, 40 a 53 MB com um cartão e
vídeo ao vivo na tela, cerca de 35 MB depois de um cartão.

## Créditos

A ideia, a barra de tempo e as chaves de configuração seguem o [Peek](https://github.com/casi-3/peek) (MIT), a
versão para desktop.
