> Tradução para o português do Brasil de [docs/specs/card.md](../../specs/card.md). Em caso de divergência, prevalece a página em inglês.

# Cartão de módulo, spec 1

Um app de Android TV instalado pode declarar um cartão para o launcher. Um cartão é o bloco do app com um
rótulo à escolha dele, uma legenda opcional e uma cor de brilho opcional, colocado antes da
grade alfabética. O launcher só mostra um cartão depois que o dono da TV respondeu Mostrar em uma pergunta, e
lembra essa resposta para a chave de assinatura do app.

Este documento é o contrato entre um módulo (o app) e o launcher. O guia prático para autores de
módulos é [`docs/modules.md`](../modules.md).

## Declaração

No `AndroidManifest.xml` do módulo, na activity que já tem o filtro `LEANBACK_LAUNCHER`
(a que o launcher mostra como bloco):

```xml
<activity android:name=".LibraryActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
    </intent-filter>
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="com.gathin.tvhome.category.DOCK_CARD" />
    </intent-filter>
    <meta-data android:name="com.gathin.tvhome.card" android:resource="@xml/module_card" />
</activity>
```

`res/xml/module_card.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<card spec="1" label="Retro" caption="NES games" accent="#E8A33D" />
```

Regras da declaração:

- O filtro do cartão e o `meta-data` ficam em uma activity que também tem `MAIN` +
  `LEANBACK_LAUNCHER`, é `exported` e está ativada. Um cartão em qualquer outra activity é descartado.
- O `meta-data` precisa usar `android:resource` apontando para um recurso XML. `android:value` não é
  lido.
- Um cartão por pacote. Se um pacote declarar mais de um, só o primeiro que o sistema listar é
  lido.
- O elemento raiz é `<card>`, só com atributos, sem namespace XML. Elementos filhos são ignorados.
  Atributos desconhecidos são ignorados, até 16 atributos no total.

## Campos

Os valores são texto literal escrito no arquivo XML. Referências (`@string/name`, `?attr/name`) não
são resolvidas na spec 1 e tornam o cartão inválido; portanto, um cartão não é localizável na spec 1.

| Atributo | Obrigatório | Regra |
| :- | :- | :- |
| `spec` | sim | Inteiro decimal. Este launcher lê a spec `1`. Qualquer outro valor: o cartão é ignorado, com uma linha de log. |
| `label` | sim | De 1 a 24 caracteres entre `A-Z a-z 0-9` espaço `. & + ' -`, sem espaço no início ou no fim, com pelo menos uma letra ou um dígito. Veja os nomes reservados abaixo. |
| `caption` | não | Até 32 caracteres do mesmo conjunto, sem espaço no início ou no fim. Aparece depois do rótulo enquanto o cartão está em foco na grade. A linha do nome embaixo do bloco é uma linha só; rótulo e legenda juntos mostram cerca de 26 caracteres em uma grade de 4 colunas, então limite a legenda a poucas palavras. |
| `accent` | não | `#RRGGBB`. A cor do brilho ambiente enquanto o cartão está em foco no dock. |

O compilador de recursos guarda alguns valores de atributos em uma forma tipada; o launcher aceita as formas
que ele devolve para os valores acima (`spec="1"` como inteiro, `accent="#E8A33D"` como cor,
que volta como `#ffe8a33d`). Use palavras nos rótulos e nas legendas: um valor que se leia como
número com unidade ou como cor é guardado nessa forma tipada e não vai corresponder ao que você escreveu.

### Nomes reservados

As comparações usam a forma simplificada do rótulo: minúsculas, com tudo removido exceto letras e
dígitos ASCII. "Live TV", "live-tv" e "LIVETV" são o mesmo nome.

Um rótulo é rejeitado quando:

- contém `verified` ou `official` em qualquer posição: palavras que sugerem endosso são reservadas, e
  nada que um módulo declare é jamais apresentado como endossado (as mesmas duas palavras são recusadas na
  legenda);
- é um dos nomes que a própria interface do launcher usa, em inglês ou no idioma da TV: o que as
  pílulas e os diálogos dele dizem (`Home`, `Settings`, `Inputs`, `Wi-Fi`, `Live TV`, `App library`,
  `Choose default home`), o nome da proteção de tela de relógio no seletor de proteções de tela da TV (`Clock`),
  `Default home` palavra por palavra e os dois nomes do projeto, `cleanyourtv` e `tv-vibehack`;
- é o nome de uma entrada que o menu de entradas mostra: `HDMI` e tudo o que começa com ele, `AV`;
- enquanto a pergunta está pendente (um cartão novo, ou um cuja chave de assinatura ou rótulo mudou): é igual ao rótulo de
  outro app instalado nesta TV (os nomes na tela inicial), ou o rótulo do próprio app é igual ao
  rótulo de outro app instalado. O rótulo do próprio app do módulo é aceito: um cartão chamado "Retro" de um
  app chamado "Retro" é o caso normal. Depois que o dono respondeu, o nome fica com aquele cartão:
  um app instalado depois com o mesmo rótulo não o desloca. A resposta vale para aquele nome:
  um cartão que muda o rótulo em uma atualização volta a ficar pendente e passa de novo por estas verificações;
- dois cartões têm o mesmo rótulo: aquele sobre o qual o dono já decidiu fica com o nome (a decisão
  mais antiga vence), o outro é descartado; quando nenhum tem decisão, os dois são descartados e ninguém é
  perguntado sobre um nome em disputa.

## Limites

O launcher nunca confia que a entrada de um módulo seja pequena ou bem formada. Tudo tem limite, e
qualquer violação descarta aquele cartão específico, com uma linha de log e nenhum outro efeito.

| O quê | Limite |
| :- | :- |
| Cartões lidos a cada atualização da lista de pacotes | 32, o resto é ignorado |
| Cartões mostrados como blocos | 8, por rótulo; o resto aparece como acima do limite na lista Cartões de módulo e mantém o bloco comum |
| Decisões lembradas em `cards.json` | 128, as mais antigas são descartadas além disso |
| Eventos XML percorridos por cartão | 64 |
| Profundidade de aninhamento do XML | 2 (`<card>` e seus filhos diretos) |
| Atributos em `<card>` | 16 |
| Comprimento do rótulo e da legenda | 24 e 32 caracteres, verificado antes que qualquer outra coisa olhe o valor |
| Signatários | exatamente um certificado de assinatura; um pacote com vários é rejeitado |

## Comportamento do launcher

1. Descoberta. Toda vez que a tela inicial vem para a frente, o launcher pede ao gerenciador de pacotes
   as activities com `MAIN` + `com.gathin.tvhome.category.DOCK_CARD` (uma consulta ao gerenciador de pacotes,
   sem polling, sem serviços, sem rede). Para cada uma, ele verifica a activity, lê o XML pelo gerenciador
   de pacotes, aplica as regras acima e calcula o digest do signatário. Cada cartão é lido dentro do
   próprio limite de erro.
2. Digest do signatário. SHA-256 do certificado de assinatura, codificado em DER, do único signatário do pacote,
   como o `apksigner verify` com a opção `print-certs` o mostra ("Signer #1 certificate SHA-256
   digest"). No Android 9 e mais novos, o launcher lê o signatário atual; no Android 8, lê
   a assinatura do pacote. Um pacote assinado com mais de um certificado é rejeitado.
3. Registro da decisão. A decisão do dono é guardada por pacote no armazenamento privado do launcher
   (`files/cards.json`, versão 2 do formato): pacote, digest do signatário, o rótulo simplificado do cartão, decisão
   (`show` ou `hide`), visto pela primeira vez em, decidido em. O arquivo é gravado de forma atômica e validado rigorosamente na leitura; um arquivo que não
   passa na validação é movido para `cards.json.bad` e o launcher continua como se nenhuma decisão tivesse sido tomada.
   O registro nunca sai da TV (os backups estão desativados para o launcher).
4. Pergunta. Um cartão sem registro, ou cujo digest do signatário ou rótulo simplificado difere do registro, não
   é mostrado. Quando
   a grade está montada e a tela inicial tem o foco, sem nenhum menu aberto, o launcher mostra uma
   pergunta. Ela identifica o app pelo rótulo dele (sem caracteres de controle e de formatação, no máximo 40
   caracteres) e pelo pacote, e a chave pelos primeiros doze caracteres hexadecimais do digest; quando o
   rótulo do cartão difere do rótulo do app, ela diz os dois nomes.
   Os botões são "Manter oculto" (com o foco inicial) e "Mostrar cartão"; Voltar significa Manter oculto. A pergunta
   também diz como mudar a resposta depois. Esquerda e Direita alternam entre os botões; Cima e Baixo
   não fazem nada. Depois de uma resposta, o próximo cartão com pergunta pendente vem em seguida.
5. Mudança de signatário. Um pacote cujo digest do signatário difere do registro é tratado como novo: o cartão
   não é mostrado, e a pergunta diz que o app foi atualizado com outra chave de assinatura. O registro
   só é substituído pela resposta do dono, nunca pela detecção sozinha.
   Mudança de rótulo. Um cartão cujo rótulo simplificado difere do registro é tratado do mesmo jeito: não
   é mostrado, e a pergunta diz que o cartão mudou de nome. Uma decisão vale para um nome sob uma chave.
6. Posicionamento. Um cartão mostrado substitui todos os blocos do seu pacote: o bloco comum não aparece
   ao lado dele. Um pacote em `hidden_apps` (`config.xml`) não mostra nem bloco nem cartão. Um pacote em
   `dock_apps` recebe o cartão naquela posição do dock. Os outros cartões vêm logo depois dos apps configurados no dock
   e antes da grade alfabética, por rótulo. Na configuração padrão, quatro apps no dock e quatro
   colunas, isso é o primeiro bloco da grade. Com menos `dock_apps` do que colunas, as posições livres do dock recebem
   os primeiros apps da grade (`fill_dock`, ativado por padrão), então um cartão mostrado preenche a posição livre do dock, já que
   o dock é, nesse caso, simplesmente a primeira fileira; com `fill_dock` false, as posições livres ficam vazias e um
   cartão mostrado é o primeiro bloco da grade. No dock, a prateleira superior mostra o rótulo e o brilho usa
   a cor de destaque; na grade, a linha do nome embaixo do bloco em foco mostra o rótulo e a legenda,
   até onde couberem em uma linha. Um cartão usa o banner (ou ícone) do próprio app como arte.
7. Ocultar. Um cartão oculto deixa o bloco comum do app exatamente como antes: ocultar um cartão nunca
   remove um app, e mostrar um nunca instala nada. Um cartão é ocultado ou mostrado de novo pela
   lista Cartões de módulo: segure OK na pílula Configurações. A lista mostra cada cartão descoberto com
   o rótulo do app, o pacote, o digest completo do signatário e o estado; OK alterna entre Visível e Oculto.
8. Desinstalação. Remover o módulo remove o cartão. O registro dele permanece, então uma reinstalação com a mesma
   chave de assinatura não precisa de uma nova pergunta.
9. Abertura. Um cartão abre a activity que o declarou por componente explícito, sem extras e sem dados,
   do mesmo jeito que todo bloco é aberto. Nenhum campo de um cartão pode indicar uma intent, uma URI, uma classe ou um
   pacote. Manter OK pressionado em um cartão abre o mesmo menu que um bloco abre (`tile_menu`, ativado por padrão
   desde o launcher 3.3: Adicionar ao dock, ou Substituir por outro app em um bloco que já está no dock, os dois
   com `dock_row`; depois Mover, Remover da tela inicial com `app_library`, e Informações do app onde o firmware
   tem essa página); com `tile_menu` desativado, abre a página Informações do app do próprio app, como fazia antes.
10. Chave para desligar. `module_cards` em `config.xml` ou no overlay de tema `config.json` (padrão `true`). Quando é `false`, o launcher nunca procura
    cartões, nunca pergunta, e a lista Cartões de módulo só diz que não há nenhum instalado.

## Segurança

- O launcher nunca instala, baixa, ativa ou desativa nada, não se vincula a nenhum serviço, não carrega
  código, views nem recursos de um módulo além daquele único arquivo XML e do rótulo e da arte que todo
  bloco já usa, e não tem permissão de rede.
- Nada é mostrado até que o dono autorize, e a resposta fica presa à chave de assinatura. O dono
  julga um nome de pacote e um rótulo de app; o launcher julga o digest.
- Um cartão só pode dar outra aparência à própria activity; não pode iniciar mais nada. Abri-lo
  é o mesmo que abrir o bloco comum do app.
- As regras de rótulo são só ASCII para que letras parecidas não possam imitar outro nome, e rótulos
  iguais aos de outro app instalado ou aos da própria interface do launcher são recusados.
- O código dos cartões nunca pode derrubar a tela inicial: se qualquer parte dele falhar em uma TV, os cartões
  são desligados naquela sessão, com uma linha de log, e a tela Início se comporta como com `module_cards` false.
- Risco residual: um app que tem a permissão "draw over other apps" (sobrepor a outros apps) poderia desenhar sobre o texto da
  pergunta. Ele não consegue pressionar os botões da pergunta no lugar de um controle remoto. A pergunta só é mostrada enquanto a tela
  inicial tem o foco da janela e é dispensada quando a tela inicial sai da frente.

## Rejeições

Cada cartão rejeitado produz uma linha no logcat com a tag `TvHomeCards`, com o pacote e
o motivo, por exemplo:

```
W TvHomeCards: io.example.spoof: label 'Retro' is the name of another installed app
W TvHomeCards: io.example.deep: XML nested deeper than 2
W TvHomeCards: io.example.big: label is longer than 24 characters
```

Leia-as com `adb logcat -s TvHomeCards` (ou `tools/tv.py 'logcat -d -s TvHomeCards'`). Um cartão
rejeitado não tem nenhum outro efeito: o app mantém o bloco comum.
