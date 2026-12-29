> Tradução para o português do Brasil de [addons/headphones/README.md](../../../../addons/headphones/README.md). Em caso de divergência, prevalece a página em inglês.

# Headphones

Fones de ouvido Bluetooth na TV, com o silêncio garantido sem esforço: uma tela que mostra para onde o som está indo
agora, seus fones pareados com a bateria, um atalho para o pareamento e um **guardião do silêncio** que pausa e silencia
os alto-falantes quando os fones se desconectam, para que uma bateria descarregada não mande o som de um filme para um
cômodo onde alguém está dormindo. Para o launcher [Clean Your TV](../../../../README.pt-BR.md), ele declara um [cartão de módulo](../../modules.md):
depois que você responde **Mostrar cartão**, seu bloco mostra "Headphones" com um brilho azul. Em qualquer outra tela
inicial de Android TV, ele é um app comum. A tela está em inglês, francês, italiano e português do Brasil.

![Headphones em uma TV ainda sem nenhum fone pareado](../../../../addons/headphones/screenshot.jpg)

Ao abri-lo, você vê:

| Linha | O que faz |
|---|---|
| **O som está saindo por** | No topo: o nome dos próprios fones, os alto-falantes da TV ou a saída de áudio da TV (ARC ou óptica). |
| **Parear ou conectar fones** | Abre as configurações de Bluetooth da TV. No Android, os apps não conseguem parear nem conectar fones por conta própria; as configurações da TV fazem isso. |
| **Silenciar ao desconectar os fones** | Ativado por padrão. Quando fones ou uma caixa de som Bluetooth se desconectam, ele envia uma pausa para o que estiver tocando e silencia os alto-falantes da TV. Quando eles se conectam de novo, ele desfaz o próprio silenciamento (nunca um que você mesmo ativou). |
| **Reativar o som dos alto-falantes** | Aparece só enquanto o silenciamento do guardião está ativo, para desfazê-lo manualmente. |
| **Fones e caixas de som pareados** | Cada par, conectado ou não, com a bateria quando os fones a informam. OK abre as configurações de Bluetooth para conectá-lo. |
| **Vários fones ao mesmo tempo** | O que esta TV pode fazer para dois ouvintes ou mais; veja abaixo. |

## Vários fones ao mesmo tempo

O Android TV envia som para um par de fones Bluetooth clássicos por vez; um app não consegue mudar isso. A
tela diz o que a TV à sua frente suporta:

- **Transmissão LE Audio (Auracast)**, em TVs com Android 13+ cujo chip Bluetooth a tenha: qualquer quantidade de fones
  Auracast pode ouvir ao mesmo tempo, com o início feito nas configurações de Bluetooth da TV.
- Caso contrário, um **transmissor Bluetooth de conexão dupla** na saída de fone ou óptica da TV alimenta dois pares, e
  alguns fones conseguem compartilhar o som com um segundo par da mesma marca.

## Permissões

| Permissão | Por quê |
|---|---|
| Dispositivos próximos (`BLUETOOTH_CONNECT`, Android 12+) | Para listar os fones pareados e se estão conectados, e para receber os avisos de conexão e desconexão aos quais o guardião do silêncio reage. Concedida por `install.sh`; caso contrário, o app pede uma vez. |
| Bluetooth (`BLUETOOTH`, só Android 8 a 11) | O mesmo em versões mais antigas, concedida na instalação. |

Sem varredura e sem localização: ele lê apenas dispositivos já pareados nas configurações da TV. Sem permissão de
internet: nada sai da TV. Sem contas, telemetria, anúncios ou bibliotecas. Sem serviço em segundo plano: o Android inicia
o guardião do silêncio só para um aviso de conexão ou desconexão. Silenciar e a tecla de pausa não precisam de permissão.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como no launcher. Na raiz do repositório, com o ADB ligado:

```bash
TV_HOST=<tv ip> addons/headphones/install.sh
```

Ele compila o complemento, instala, concede o acesso ao Bluetooth (e o início automático da TCL) e o abre. Pressione Home:
o launcher pergunta uma vez se deve mostrar o cartão. Mude a resposta depois mantendo OK pressionado em Configurações e
entrando em Cartões de módulo. Para só compilar: `cd addons/headphones && ./gradlew assembleRelease`; os testes de JVM
rodam com `./gradlew testReleaseUnitTest`.

O build de release é assinado com a chave de debug, para que seja instalado por ADB como o launcher. Assine seus próprios
builds com a sua própria chave se for distribuí-los; o launcher vincula a resposta Mostrar à chave de assinatura.

## Limitações

- **Um instante de som ainda pode escapar.** O Android redireciona para os alto-falantes quando os fones se desconectam,
  e os players que seguem as regras do Android pausam por conta própria nesse momento. A pausa e o silenciamento do
  guardião vêm depois do aviso de desconexão, uma fração de segundo mais tarde. Mantenha baixo o volume da própria TV
  enquanto usa os fones para ter o silêncio mais garantido.
- **Volume fixo.** Quando o som da TV passa por HDMI ARC ou por um amplificador, o Android informa um volume fixo
  e um app não consegue silenciá-lo; nesse caso, o guardião só pausa, e a tela avisa isso.
- **A pausa vai para o app que está reproduzindo mídia.** Apps sem uma sessão de mídia (alguns de TV ao vivo e entradas
  HDMI) a ignoram; o silenciamento ainda vale.
- **A bateria** vem de uma chamada que não é uma API pública do Android. Muitas TVs a respondem; onde uma não responde, a
  bateria não é mostrada.
- **As telas de pareamento variam.** Em TVs sem uma tela própria de configurações de Bluetooth, o atalho abre as
  Configurações principais.
- **A TCL** bloqueia avisos do sistema para apps que ela não autorizou a iniciar automaticamente; `install.sh` autoriza.

## Testado em

MOKA R8G (Android 14), por ADB, com seu próprio app de tela inicial e nenhum fone pareado: acesso ao Bluetooth concedido
por ADB, a tela indicando os alto-falantes da TV como saída, a linha do guardião, a lista vazia de pareados e a linha de
compartilhamento para uma TV Android 14 sem transmissão LE Audio.

Os testes de JVM cobrem as decisões do guardião (só dispositivos de áudio, só pausa em volume fixo, desfazer só o próprio
silenciamento), os textos de bateria e compartilhamento e a limpeza de nomes.

Ainda a verificar, com um par de fones Bluetooth e em uma TV com o launcher deste repositório (o app de tela inicial da TV
de teste não tem cartões de módulo):

1. A pergunta do cartão e **Mostrar cartão**; o cartão abre o app.
2. O pareamento pelo atalho e depois o par listado como Conectado, com a bateria quando informada.
3. "O som está saindo por" mostra o nome dos fones e, depois de desconectar, os alto-falantes.
4. Com um vídeo tocando, desligue os fones: ele pausa e os alto-falantes ficam sem som. Ligue-os: o
   silenciamento é desfeito. Com o guardião desativado, nada disso acontece.
5. A desconexão de um controle ou teclado nunca pausa nada.
6. Em uma TV com ARC ou volume fixo, a tela avisa isso e o guardião só pausa.

## Responsável

[@maxhayim](https://github.com/maxhayim)
