> Tradução para o português do Brasil de [addons/brightness/README.md](../../../../addons/brightness/README.md). Em caso de divergência, prevalece a página em inglês.

# Brightness

O Brightness (Brilho) escurece a imagem inteira abaixo do que as configurações da própria TV permitem, e a deixa mais
quente à noite, por cima de todos os apps, da TV ao vivo e da tela inicial. Para o launcher
[Clean Your TV](../../../../README.pt-BR.md) ele declara um [cartão de módulo](../../modules.md): depois que você responde
**Mostrar cartão**, o bloco dele mostra "Brightness" com um brilho âmbar. Em qualquer outra tela inicial de Android TV
ele é um app comum.

![Brightness no modo noturno a 40 %, quente, por cima das próprias configurações](../../../../addons/brightness/screenshot.jpg)

Um botão do controle mapeado para a barra rápida dele (a chave `app_keys` do launcher:
`hold:191:io.github.maxhayim.brightness/.QuickActivity` a coloca no botão Netflix mantido pressionado) abre uma barra
pequena na parte de baixo, por cima do que estiver passando: Esquerda/Direita ajustam o brilho, OK a fecha.
`.NightToggleActivity` no lugar dela alterna o modo noturno com um toque, e o toque seguinte traz de volta o que ele
substituiu (a programação ou desativado); o botão da hora de dormir do Sleep Timer também a usa. O bloco e o cartão
abrem as configurações, uma única lista usada só com o controle:

| Linha | O que faz |
|---|---|
| **Dimming** (escurecimento) | O interruptor geral, o primeiro a receber o foco. **Off (desativado) devolve a tela ao normal na hora**; as outras configurações ficam para a próxima vez. |
| **Brightness** (brilho) | Um controle deslizante de 100 % até 1 % (◀ ▶): passos de 5 %, depois passos de 1 % abaixo de 10 %. Usado fora do modo noturno. |
| **Night mode** (modo noturno) | Off, On (agora, até ser desativado) ou Scheduled (programado: todos os dias entre dois horários). |
| **Night brightness** (brilho noturno) | Um controle deslizante próprio, de 1 % a 100 %. |
| **Warmth** (tom quente) | Só no modo noturno: um tom âmbar que tira o azul da imagem, de 0 a 100 %. |
| **Night starts**, **Night ends** (a noite começa, a noite termina) | A programação, em passos de 15 minutos; uma noite pode passar da meia-noite (das 21:00 às 07:00 é o padrão). |
| **TV picture at night** (imagem da TV à noite) | Só em TVs baseadas em Realtek: também reduz a luz de fundo, o contraste e o brilho da própria TV durante a noite, com a luz de fundo dinâmica ativada, e traz de volta a imagem do dia pela manhã. Veja abaixo. |
| **Night backlight**, **Night contrast**, **Night TV brightness**, **Night dynamic backlight** (luz de fundo, contraste, brilho da TV e luz de fundo dinâmica à noite) | A imagem da própria TV para a noite: luz de fundo 0, contraste 15, brilho 35 e luz de fundo dinâmica ativada por padrão. As mudanças chegam à TV na hora enquanto é noite. |
| **Use the TV's picture now** (usar a imagem atual da TV) | Usa o que está definido no menu de imagem da própria TV como os valores da noite. |

Cada mudança aparece na hora, também por cima da tela de configurações, então você vê o resultado enquanto move o
controle deslizante. As configurações são mantidas, e a camada e a programação voltam depois de reiniciar.

A camada nunca fica abaixo de 1 %. Abaixo de cerca de 5 % é difícil ver a imagem, por isso o interruptor para voltar ao
normal é sempre a primeira linha. Se algum dia estiver escuro demais para achar o caminho, qualquer um destes devolve a
tela normal:

- abra o Brightness e pressione OK em **Dimming**;
- de um computador, `adb shell am broadcast -a io.github.maxhayim.brightness.OFF -n io.github.maxhayim.brightness/.OffReceiver`;
- `adb shell am force-stop io.github.maxhayim.brightness`, ou desinstale-o.

## A imagem da própria TV

A camada de escurecimento escurece a imagem, mas a luz de fundo do painel continua acesa atrás dela, e essa claridade é
a maior parte da luz em um quarto escuro. Em TVs feitas com chips Realtek, como a TV de teste,
o menu de imagem da TV é feito de slices de configurações, e o Brightness aciona os mesmos controles que o menu. Quando
a noite começa, ele anota a imagem atual da TV, aplica a da noite e devolve a anotada quando a noite termina
ou o escurecimento é desativado. Se a TV já mostra a imagem da noite quando a noite começa (definida à mão antes),
a imagem do dia é a que foi anotada na noite anterior, ou o padrão Standard das TVs (luz de fundo 100, contraste 50,
brilho 50, luz de fundo dinâmica desativada).

A TV pergunta uma vez, "Allow Brightness to show RtkSliceProvider slices?" (permitir que o Brightness mostre slices do
RtkSliceProvider?); o app mostra uma linha que abre essa pergunta.
Em outras TVs essas linhas não aparecem.

## Como funciona

É um escurecimento por software. Uma janela de tela cheia, de uma cor só, fica por cima de tudo
(`TYPE_APPLICATION_OVERLAY`), preta na proporção do brilho que falta e com o âmbar misturado para o tom quente. Ela
nunca pega o foco nem as teclas, então o controle continua comandando o que estiver na tela. Um serviço em primeiro
plano mantém a janela e alterna o modo noturno nos horários programados, e se encerra sozinho quando não há nada a
desenhar nem programação a seguir.

## Permissões

| Permissão | Por quê |
|---|---|
| Exibir sobre outros apps (`SYSTEM_ALERT_WINDOW`) | Para desenhar a camada de escurecimento por cima de outros apps. Concedida pelo `install.sh`, já que muitas TVs escondem essa configuração. Sem ela o app avisa e não desenha nada. |
| Serviço em primeiro plano (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`) | Um serviço mantém a camada e segue a programação. Ele só roda enquanto o escurecimento está ativado e há uma camada a desenhar ou uma programação a seguir. |
| Iniciar com o sistema (`RECEIVE_BOOT_COMPLETED`) | Para trazer de volta a camada e a programação depois de reiniciar ou de uma atualização, se o escurecimento estava ativado. |

Em TVs Realtek, a permissão de slices do sistema para as configurações de imagem da TV, pedida uma vez na TV (veja "A
imagem da própria TV"). Ela deixa o app ler e alterar as configurações do menu de imagem e nada mais.

Sem permissão de internet: nada sai da TV. Sem contas, telemetria, anúncios ou bibliotecas. As configurações ficam no
armazenamento do próprio app (os backups estão desativados). O `OffReceiver` é aberto a qualquer remetente de propósito:
ele só consegue desativar o escurecimento.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como para o launcher. Da raiz do repositório, com o ADB ativado:

```bash
TV_HOST=<tv ip> addons/brightness/install.sh
```

Ele compila o complemento, instala, permite a exibição sobre outros apps (e o início automático da TCL) e o abre.
Pressione Home: o launcher pergunta uma vez se deve mostrar o cartão. Mude a resposta depois mantendo OK pressionado em
Configurações e escolhendo Cartões de módulo. Só para compilar:
`cd addons/brightness && ./gradlew assembleRelease`; os testes de JVM rodam com
`./gradlew testReleaseUnitTest`.

O build de release é assinado com a chave de debug para poder ser instalado via ADB como o launcher. Assine os seus
builds com a sua própria chave se for distribuí-los; o launcher vincula a resposta de mostrar o cartão à chave de assinatura.

## Limitações

- **A camada escurece a imagem, não a luz de fundo.** Os brancos ficam mais escuros, mas os pretos não ficam mais pretos.
  Em TVs Realtek a opção de imagem da TV reduz a própria luz de fundo; nas outras, reduza a luz de fundo nas
  configurações de imagem da própria TV e use a camada para o resto.
- **A opção de imagem da TV usa os slices de configurações da TV, que não são uma API pública.** Uma atualização de
  firmware pode renomeá-los; nesse caso as linhas continuam aparecendo, mas a TV deixa de acompanhar, e o menu da própria
  TV funciona como sempre.
- **Algumas coisas são desenhadas por cima dela.** O Android mantém o teclado na tela, a barra de volume, os toasts e os
  painéis do próprio sistema acima das sobreposições de apps, então eles aparecem com brilho total.
- **Algumas telas a escondem.** Desde o Android 12, os pedidos de permissão e o instalador de apps podem esconder as
  sobreposições enquanto estão abertos.
- **Os menus desenhados pela própria TV** não são janelas do Android em alguns aparelhos (menus de imagem em vários
  modelos TCL e Sony), então aparecem com brilho total.
- **Os planos de vídeo variam.** Na maioria das TVs o vídeo, as entradas HDMI e o sintonizador ficam abaixo dos gráficos
  do Android e são escurecidos junto com o resto. Alguns chips colocam vídeo protegido, HDR ou em túnel em um plano
  próprio, que pode aparecer sem escurecimento ou perder o tom. Confira na sua TV com cada fonte que você usa.
- **A configuração pode estar escondida.** Alguns firmwares (TCL, alguns builds de Fire TV) não têm uma tela para
  permitir a exibição sobre outros apps; o `install.sh` a permite via ADB, ou o app mostra o comando ADB.
- **Gerenciadores de memória agressivos** podem parar o serviço em TVs de 1 GB. Se isso acontecer, a camada some e a tela
  fica mais clara, nunca mais escura; abrir o app o inicia de novo.
- **Abaixo de 20 %, o ponteiro de um air mouse não consegue clicar através dela.** Desde o Android 12, uma janela que
  deixa os toques passarem é desenhada com no máximo 80 % de opacidade; mais escura que isso, a camada retém os toques.
  As TVs não têm tela sensível ao toque e as teclas do controle nunca são afetadas; só um ponteiro (um air mouse) é.
- As capturas e gravações de tela incluem a camada.

## Testado em

MOKA R8G (Android 14), via ADB, com o app de tela inicial dela: a permissão de sobreposição concedida por ADB, a camada
desenhada por cima da tela de configurações e da tela inicial, o modo noturno programado entrando às 21:13 dentro de uma
janela das 21:00 às 07:00 (40 %, depois até 1 %, quente), cada controle deslizante alterando a camada na hora,
**Dimming** em Off e o broadcast por ADB removendo a camada na hora e On trazendo-a de volta, a opção de imagem da TV
pedindo e recebendo a permissão de slices e movendo a luz de fundo da própria TV para 1 e de volta para 0 conforme o
controle deslizante se movia, a imagem do dia da TV (luz de fundo 100, contraste 50, brilho 50) voltando sozinha às 07:00
depois de uma noite com luz de fundo 0, a pergunta do cartão, o cartão em primeiro na grade e abrindo o app (em um app de
tela inicial que implementa a spec dos cartões de módulo; ainda não no launcher deste repositório) e a camada voltando
sozinha depois que o app foi atualizado. Memória: cerca de 22 MB com a camada na tela.

Os testes de JVM cobrem os níveis, a aritmética das cores, a programação (depois da meia-noite, limites, janelas vazias),
o piso de 1 %, os passos finos e o ajuste dos valores salvos aos limites.

Ainda falta conferir em uma TV com o launcher deste repositório (o app de tela inicial da TV de teste não tem cartões de módulo):

1. O cartão no launcher deste repositório.
2. O começo da noite sem abrir o app, e a imagem do dia voltando quando o escurecimento é
   desativado.
3. A camada por cima de um app de streaming reproduzindo vídeo, da TV ao vivo e de uma entrada HDMI, com todas as teclas
   do controle ainda chegando ao app embaixo.
4. Reiniciar com o escurecimento ativado traz de volta a camada e a programação.

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
