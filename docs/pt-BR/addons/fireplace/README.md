> Tradução para o português do Brasil de [addons/fireplace/README.md](../../../../addons/fireplace/README.md). Em caso de divergência, prevalece a página em inglês.

# Fireplace

Fogo a lenha em uma lareira de tijolos, preenchendo a tela em pixel art, como proteção de tela da TV e como cartão na tela
inicial. Ele foi feito para rodar por horas como um fundo calmo: chamas lentas, brasas incandescentes, sem som.

- **Iluminada como uma fornalha de verdade.** A lareira é um pequeno modelo 3D, calculado por ray casting uma vez e depois
  guardado no cache do app: uma fornalha de tijolos com laterais abertas vista por uma lente longa, um piso de cinzas e
  sete toras empilhadas ao acaso. Cada tijolo, tora e brasa é iluminado pelas chamas conforme a distância e o ângulo,
  sombreado pelas toras, com a fuligem subindo pela parede do fundo.
- **Chamas com profundidade.** Três camadas de chamas queimam entre as toras: altas atrás da pilha, mais algumas no meio
  e curtas lambendo as toras da frente, cada uma desenhada atrás das toras à sua frente. Cada língua de fogo sobe no
  seu próprio ritmo, algumas largas e outras finas, e sua cor é somada à da parede atrás, então a chama fina continua
  translúcida. As toras são carbonizadas em um padrão de pele de jacaré cujas rachaduras brilham, e o leito de brasas
  brilha pedaço por pedaço.
- **Calma por muito tempo.** O brilho desliza devagar de um lado para o outro, as línguas de fogo vagam, crescem e
  encolhem ao longo de minutos, e não há saltos repentinos de luminosidade.
- **Feita para Ambilight.** As paredes laterais e o piso nas bordas da tela são iluminados pelo fogo e por
  luz quente refletida, então a borda nunca fica preta: mais quente embaixo, um pouco mais escura em cima, e ela se move
  com o fogo.

A cena é desenhada em 640x360 e ampliada com pixels nítidos, três para um em uma imagem 1080p, em uma única thread de
renderização a cerca de 30 quadros por segundo. Os tijolos, as toras, as chamas, o ícone e o banner são desenhados em
código para este complemento. A primeira abertura depois de uma instalação leva cerca de cinco segundos em uma TV,
enquanto a lareira é calculada por ray casting; as seguintes a leem de volta do cache (cerca de 8 MB, que o Android pode
limpar quando o espaço fica curto) em uma fração de segundo.

Na tela inicial do cleanyourtv, ele é um cartão de módulo, **Fireplace**: abre o fogo em tela cheia, e Voltar sai dele.
Como proteção de tela, qualquer tecla acorda a TV, como de costume.

- Pacote: `io.github.cleanyourtv.fireplace`
- Testado em: Philips Android TV 12 (ARM de 32 bits, armeabi-v7a), só a tela do cartão: cerca de 31 ms por quadro
  (percentil 99: 36 ms) para um orçamento de 33 ms, em janelas de 300 quadros; cerca de 30 MB de memória (PSS). A proteção
  de tela não foi ativada durante os testes.

## Permissões

Nenhuma. Sem acesso à rede (sem a permissão `INTERNET`): nada sai da TV. Sem serviço em segundo plano: ele só roda
enquanto a proteção de tela ou a tela do cartão está sendo exibida.

## Compilar e instalar

JDK 17 e Android SDK 34, como no launcher. Na raiz do repositório, compile, instale e torne-o a proteção de tela de
uma só vez:

```bash
TV_HOST=<tv ip> addons/fireplace/build-and-install.sh
```

No Windows: `addons\fireplace\build-and-install.ps1 -TvHost <tv ip>`. Acrescente `START=1` (ou `-Start`) para vê-lo agora.
Sem JDK? Compile no Docker com `tools/docker-build.sh addons/fireplace` e depois instale com `SKIP_BUILD=1` (ou
`-SkipBuild`). O script guarda a proteção de tela que a TV tinha antes, em `/data/local/tmp/cyt-fireplace-before`.

Ou manualmente, como em qualquer complemento, sem mexer na configuração de proteção de tela:

```bash
cd addons/fireplace && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/fireplace/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

depois escolha **Fireplace** (em português, **Lareira**) como proteção de tela em Configurações (Preferências do
dispositivo > Proteção de tela, ou Sistema > Modo ambiente no Google TV; o nome do menu depende da TV).

Para vê-lo agora: `TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'am start -n io.github.cleanyourtv.fireplace/.FireActivity'`
Os tempos de quadro vão para `logcat -s Fireplace` a cada 300 quadros.

## Desfazer

```bash
TV_HOST=<tv ip> addons/fireplace/build-and-install.sh --uninstall
```

restaura a proteção de tela anterior e remove o app. Sem o script: escolha outra proteção de tela em Configurações e
depois `TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.cleanyourtv.fireplace'`.

## Mudar o visual

- A fornalha, as toras, as luzes e as cores dos tijolos e da fuligem: `Hearth.java` (tamanhos em metros, a câmera no topo).
- As chamas: as camadas, quantas línguas de fogo, suas alturas e larguras e a velocidade com que sobem em `Fire.java`; suas
  cores em `FireRenderer.java`.
