> Tradução para o português do Brasil de [addons/sound-check/README.md](../../../../addons/sound-check/README.md). Em caso de divergência, prevalece a página em inglês.

# Sound Check

O som está atrasado? A esquerda e a direita estão do lado certo? Gotas de luz caem em água preta e parada à noite, e
cada uma soa como um pequeno sino. Você responde com as setas, do sofá, e fica sabendo em palavras simples o que há de
errado com o som da TV, se houver algo.

- **Imagem e som juntos.** Esquerda faz o sino tocar mais cedo, Direita mais tarde, 10 ms por toque e mais rápido ao
  segurar; aperte OK quando ele tocar no momento em que a gota cair. São duas rodadas, uma começando com o som
  claramente adiantado e outra com ele claramente atrasado, em ordem aleatória. Se as duas respostas diferirem em mais
  de 80 ms, o resultado é "Sem certeza".
- **Esquerda e direita.** Oito gotas caem sem serem vistas no escuro: três à esquerda, três à direita, duas no meio,
  embaralhadas. Aperte o lado que você ouviu, Cima para o meio, Baixo para nada. Depois a água se ilumina onde a gota
  realmente caiu.
- **O resultado** é uma frase e uma coisa para tentar, e a água mostra: anéis que se encontram, ou anéis separados.

É um cartão de módulo, **Sound Check**, na tela inicial do CleanYourTV, e um bloco comum em qualquer outra. Voltar sai
de um teste, e Voltar de novo sai do app.

- Pacote: `io.github.betelheize.soundcheck`
- Autor: [@Betelheize](https://github.com/Betelheize)

![Sound Check em uma TV Sony: uma gota de luz pousou na água](../../../../addons/sound-check/screenshot.jpg)

Testado em uma Sony XR-65X90K, Google TV 12, pelos próprios alto-falantes. Pelos carimbos de tempo da própria TV, em
amostras de 126 imagens cada uma foi exibida a até 1 ms do momento planejado, e em cerca de 50 sinos cada um saiu a até
2 ms do seu. Nos primeiros 20 segundos, mais ou menos, depois de abrir, algumas imagens atrasaram ou ficaram de fora
(até 194 em uma execução); depois disso a contagem parou.

## O que ele pode e não pode dizer

- Ele informa **o que você percebeu**. Não tem microfone e não mede nada.
- Trata do som e da imagem **produzidos por um app na TV**. Um console ou aparelho no HDMI segue outro caminho e pode
  ser diferente.
- O som leva cerca de 3 ms por metro até o sofá, e isso faz parte do que você ouve.
- Ele não muda nenhuma configuração da TV e nunca o volume. O som só toca depois que você inicia um teste, começa
  suave e para quando você sai da tela.
- **O que conta como perceptível** segue a [Recomendação ITU-R BT.1359-1](https://www.itu.int/rec/R-REC-BT.1359-1-199811-I/en)
  (1998), *Relative timing of sound and vision for broadcasting*. Ela dá limites médios de testes subjetivos com imagens
  de televisão: uma diferença é detectável a partir de cerca de 45 ms quando o som está à frente da imagem e de cerca de
  125 ms quando está atrás, e deixa de ser aceitável a partir de cerca de 90 ms à frente e 185 ms atrás. (Ela escreve o
  som adiantado como positivo: +45, -125, +90, -185.) Os testes usaram material de televisão e observavam os lábios de
  apresentadores; uma gota e um sino podem ser mais fáceis de julgar, então aqui você talvez perceba menos que isso.
- **"Juntos" não é o mesmo instante para todo mundo.** Esses dois limites não são centrados em zero: o meio deles é o
  som 40 ms *atrasado*. Se você deixar o sino 40 ms atrasado em uma TV sem defeito, o som dela parece 40 ms adiantado,
  então um "adiantado" pequeno diz mais sobre as pessoas do que sobre a TV. Por isso o Sound Check os trata de forma
  diferente:

| O som parece | O que ele diz |
|---|---|
| até 20 ms atrasado, ou até 60 ms adiantado (os 40 acima, e 20 de folga) | Juntos: nada a mudar |
| mais de 20 e até 125 ms atrasado | Um pouco atrasado: muita gente não percebe; o que tentar se os lábios parecerem fora de sincronia |
| mais de 125 ms atrasado | Atrasado, e o que tentar |
| mais de 60 e até 85 ms adiantado | Um pouco adiantado: deixe como está |
| mais de 85 ms adiantado (40 + 45) | Adiantado, e o que tentar |

A mesma tendência pode esconder parte do atraso: uma TV 150 ms atrasada pode aparecer como 110.

| Esquerda e direita: suas respostas | O que ele diz |
|---|---|
| Pelo menos 5 das 6 gotas laterais no próprio lado | A esquerda e a direita estão onde deveriam |
| O mesmo, mas as duas gotas do meio não ouvidas | Cada lado toca sozinho, mas não os dois juntos: talvez um alto-falante esteja ligado invertido |
| Todas as 6 no outro lado, e pelo menos uma gota do meio ouvida | A esquerda e a direita estão trocadas |
| Pelo menos 7 das 8 no meio | Os dois lados parecem tocar o mesmo som |
| Nenhuma das 3 gotas de um lado ouvida, o outro lado ouvido, e aquele lado nunca apertado | Nada daquele lado |
| Pelo menos 7 das 8 não ouvidas | Absolutamente nada |
| Qualquer outra coisa | Não ficou claro: sente-se no meio e tente de novo |

## Como funciona a sincronização

Um único fluxo de áudio roda durante todo o teste, silêncio incluído. Cada batida é fixada pelo menos 0,9 segundo
antes, antes de sua gota começar a cair: a imagem para um instante em que a tela mostra um novo quadro, o sino para o
quadro exato do fluxo que o `AudioTrack.getTimestamp()` diz que sairá nesse momento, mais o deslocamento que você
escolheu. Se você mover o sino enquanto uma gota cai, essa gota ainda o recebe, a menos que o sino dela esteja próximo
demais. O lugar da gota é calculado a partir do momento em que a imagem dela será exibida, então uma imagem perdida não
move a batida.

As imagens são desenhadas com três quadros de antecedência, ou dois em uma TV com poucos buffers de imagem. A água é
desenhada em no máximo 720 linhas e ampliada até a tela; se o chip gráfico termina as imagens tarde demais para o
momento delas, ela é desenhada em 540 linhas, depois 432. Se ainda assim for lento demais, o resultado avisa que o
número é menos preciso.

A água precisa de um chip gráfico com floats de 32 bits em fragment shaders, o que todo chip OpenGL ES 3 tem. Os mais
antigos, como o Mali-450, têm só 16 bits ali: isso não foi testado, e a imagem pode ficar danificada ou não aparecer.

Se a TV não der carimbos de tempo estáveis por três segundos, o resultado avisa que o número é menos preciso. Se não der
nenhum, não há veredito: o app então não consegue separar o atraso da TV do dele.

Se você toca o sino 150 ms **adiantado** para os dois coincidirem, o som da TV chega 150 ms **atrasado**.

Cada batida grava uma linha no nível debug, com todos os tempos em nanossegundos no mesmo relógio:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'logcat -d -s SoundCheck:D'
```

- `picture_ns` e `audio_ns` são o plano.
- `shown_ns` é o momento para o qual a primeira imagem com o pouso foi desenhada, mais quadros inteiros se o chip
  gráfico a terminou tarde demais. Deve ficar a menos de meio quadro de `picture_ns`. No teste de esquerda e direita é
  `none`, já que nenhuma gota é mostrada.
- `reported_ns` é quando a TV diz que o primeiro quadro do sino foi apresentado; `off_us` é isso menos o plano, em
  microssegundos.
- `timing` diz quão bem a batida foi sincronizada: `STEADY`; `UNSTEADY` se os carimbos de tempo oscilaram, o sino foi
  informado a mais de 15 ms do plano ou o pouso foi mostrado mais de 15 ms atrasado; `GUESSED` sem carimbos de tempo. Um
  OK só conta com o melhor que há para obter.
- `late_pictures` conta, desde que o app foi aberto, as imagens que ficaram de fora ou foram terminadas tarde demais
  para serem exibidas a tempo.

Tudo isso termina onde o app entrega a imagem. O que o painel e o processamento de imagem acrescentam depois não está no
log; faz parte do que você vê, e portanto do resultado.

## Permissões

Nenhuma. Sem acesso à rede (sem a permissão `INTERNET`) e sem microfone: nada é gravado e nada sai da TV. Sem serviço
em segundo plano: ele só roda enquanto a tela dele está aparecendo. Durante um teste ele assume o foco de áudio, o que
pausa a música de outro app, e depois o devolve.

## Compilar e instalar

JDK 17 e Android SDK 34, como para o launcher. Na raiz do repositório, compile, instale e abra de uma vez:

```bash
TV_HOST=<tv ip> addons/sound-check/build-and-install.sh
```

No Windows: `addons\sound-check\build-and-install.ps1 -TvHost <tv ip>`. Sem JDK? Compile no Docker com
`tools/docker-build.sh addons/sound-check` e instale com `SKIP_BUILD=1` (ou `-SkipBuild`).

Ou à mão, como em qualquer complemento:

```bash
cd addons/sound-check && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/sound-check/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

A lógica está em classes simples com testes: `./gradlew testReleaseUnitTest`.

## Desfazer

```bash
TV_HOST=<tv ip> addons/sound-check/build-and-install.sh --uninstall
```

## Como mudar

- Cada palavra: `res/values/strings.xml`. Onde as palavras ficam: `Page.java`.
- A água, o céu, a gota e os anéis: `res/raw/water.frag`; como se movem: `Light.java`.
- Os dois sinos: `Bell.java`. As regras dos resultados: `LipSync.java`, `Rounds.java` e `Sides.java`.
- Quando uma batida pode ser planejada e considerada confiável: `Timing.java`. Se as imagens acompanham: `Pace.java`.
