> Tradução para o português do Brasil de [addons/quiet-hours/README.md](../../../../addons/quiet-hours/README.md). Em caso de divergência, prevalece a página em inglês.

# Quiet Hours

O Quiet Hours (Horário de silêncio) é um limite de volume para a noite: das 20:00 às 07:00 (ou o dia todo, ou nunca) o
volume de mídia da TV não passa do nível que você define. Um toque em Aumentar volume, um app que começa alto ou um
anúncio barulhento volta na hora para o limite. O limite nunca aumenta um volume mais baixo, e os fones de ouvido podem
ficar sem limite, já que não acordam o quarto. Para o launcher [Clean Your TV](../../../../README.pt-BR.md) ele declara um
[cartão de módulo](../../modules.md): depois que você responde **Mostrar cartão**, o bloco dele mostra "Quiet Hours"
com um brilho violeta. Em qualquer outra tela inicial de Android TV ele é um app comum.

![Quiet Hours em uma TV](../../../../addons/quiet-hours/screenshot.jpg)

| Linha | O que faz |
|---|---|
| **Quiet hours** (horário de silêncio) | Off (desativado), Scheduled (programado: todos os dias entre os horários abaixo) ou Always (sempre). A primeira a receber o foco. |
| **Volume cap** (limite de volume) | O volume mais alto que a TV pode usar, de 5 % a 100 % da faixa de volume dela, em passos de 5 % (◀ ▶). A linha embaixo diz qual é esse passo de volume nesta TV. Nunca 0, para que um limite não pareça uma TV quebrada. |
| **Starts**, **Ends** (começa, termina) | A programação, em passos de 15 minutos; das 20:00 às 07:00 por padrão, e uma janela pode passar da meia-noite. |
| **Headphones** (fones de ouvido) | No cap (sem limite, o padrão) ou Capped too (também com limite), para fones Bluetooth, com fio e USB. |

A linha no topo mostra o volume atual e se o limite está valendo, e acompanha as teclas de volume do controle enquanto a
tela está aberta. Ele combina com o [Headphones](../headphones/README.md) (a proteção de silêncio dele pausa e silencia quando os
fones caem) e com o [Brightness](../brightness/README.md) (uma imagem noturna escura e quente).

## Permissões

| Permissão | Por quê |
|---|---|
| Serviço em primeiro plano (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`) | Um serviço observa as mudanças de volume e traz o volume de volta ao limite. Ele roda enquanto o Quiet Hours está ativado (Scheduled ou Always) e para quando é desativado. |
| Iniciar com o sistema (`RECEIVE_BOOT_COMPLETED`) | Para trazer o limite de volta depois de reiniciar ou de uma atualização. |

Alterar o volume de mídia não exige permissão. Sem permissão de internet: nada sai da TV. Sem contas,
telemetria, anúncios ou bibliotecas. As configurações ficam no armazenamento do próprio app (os backups estão desativados).

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como para o launcher. Da raiz do repositório, com o ADB ativado:

```bash
TV_HOST=<tv ip> addons/quiet-hours/install.sh
```

Ele compila o complemento, instala (e permite o início automático da TCL) e o abre. Pressione Home: o launcher pergunta
uma vez se deve mostrar o cartão. Só para compilar: `cd addons/quiet-hours && ./gradlew assembleRelease`; os testes de JVM
rodam com `./gradlew testReleaseUnitTest`.

O build de release é assinado com a chave de debug para poder ser instalado via ADB como o launcher.

## Limitações

- **Volume fixo.** Quando o som da TV sai por HDMI ARC ou por um amplificador, o Android informa um volume fixo e
  nenhum app pode alterá-lo; a tela diz isso e o limite não faz nada. Defina o máximo do próprio amplificador.
- **Uma TV sem som não é tocada.** No Android, definir o volume de um stream silenciado pode reativar o som dele, então o
  limite espera: reativar o som é uma mudança de volume, e aí o volume desce para o limite.
- **Um instante acima do limite.** O limite age depois da mudança de volume; um começo muito alto pode ser ouvido por uma
  fração de segundo antes de baixar.
- **Uma saída por vez.** O Android mantém um volume por saída; o limite vale para a que está tocando agora e para cada
  saída quando ela começa a tocar.
- **Os gerenciadores de memória** em TVs de 1 GB podem parar o serviço. O limite então deixa de valer até o app ser aberto
  ou a TV reiniciar.

## Testado em

MOKA R8G (Android 14), via ADB, em um app de tela inicial que implementa a spec dos cartões de módulo: a pergunta do cartão e o cartão, a tela com a linha de volume e o serviço rodando enquanto Quiet Hours está em Scheduled. O teste mostrou que baixar o volume de um stream silenciado pode reativar o som dele no Android, então agora o limite não mexe em uma TV sem som (um teste de JVM cobre isso). O volume sendo baixado até o limite não foi testado com som: a TV de teste fica silenciada porque um bebê dorme por perto. Os testes de JVM cobrem as decisões (a janela que passa da meia-noite, o limite como passo de volume, nunca silêncio, fones de ouvido, volume fixo, sem som).

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
