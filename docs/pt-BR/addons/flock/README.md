> Tradução para o português do Brasil de [addons/flock/README.md](../../../../addons/flock/README.md). Em caso de divergência, prevalece a página em inglês.

# Flock (Revoada)

Uma simulação interativa de revoada para Android TV. Cada pássaro é um agente independente que reage aos
pássaros próximos; regras locais simples produzem o movimento coletivo visto em bandos de pássaros e cardumes.
Abra o cartão de módulo **Revoada** ou o app para assistir à simulação em tela cheia.

## Capturas de tela na TV

Feitas em uma TCL 32S5K com Android TV 14 em 1280 × 720:

![A revoada em movimento](../../../../addons/flock/screenshot.jpg)

![A simulação pausada com o controle da TV](../../../../addons/flock/screenshot-paused.jpg)

## Como funciona

O modelo implementa as três regras clássicas dos boids:

- **Separação:** afasta um pássaro de vizinhos muito próximos.
- **Alinhamento:** vira-o para a direção média dos pássaros próximos.
- **Coesão:** conduz o pássaro para o centro local do grupo.

Cada pássaro considera apenas os vizinhos dentro de um raio local. A posição e a velocidade usam o tempo decorrido
entre quadros, a velocidade é limitada para manter o movimento legível, e as bordas da tela se conectam. A simulação
começa com 84 pássaros; o controle ajusta o bando de 24 a 180. A busca de vizinhos é quadrática no tamanho do bando e
é limitada a 180 agentes.

## Controles

| Tecla do controle | Ação |
|---|---|
| **OK / Enter** | Pausar ou continuar a simulação |
| **↑** | Aumentar a quantidade em 12, até 180 |
| **↓** | Diminuir a quantidade em 12, até 24 |
| **Voltar** | Encerrar a simulação |

Os rótulos na tela estão em inglês, italiano e português do Brasil.

## Instalar e executar

Requer JDK 17 e Android SDK 34, como os outros complementos deste repositório. Na raiz do repositório:

```sh
cd addons/flock
./gradlew --no-daemon testReleaseUnitTest assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
adb shell am start -n io.github.cleanyourtv.flock/.FlockActivity
```

O app também pode ser aberto pelo cartão de módulo. O launcher pergunta se deve mostrar o cartão na primeira
vez; você pode mudar essa escolha depois em **Cartões de módulo**, nas configurações do launcher.

## Permissões

Nenhuma. O app não acessa a rede, arquivos nem localização, e não inicia serviços em segundo plano.
A simulação e a animação param quando a activity é fechada.

## Testado em

- **TCL 32S5K**, Android TV 14 / SDK 34, plataforma G13, 1280 × 720.
- Instalação e abertura da activity confirmadas na TV.
- OK pausou e retomou a simulação; ↑ mudou a contagem de 84 para 96; ↓ a trouxe de volta de 96 para 84.
- As capturas de tela acima mostram os estados em execução e pausado, capturados na TV.
