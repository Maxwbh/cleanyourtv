> Tradução para o português do Brasil de [addons/continue-watching/README.md](../../../../addons/continue-watching/README.md). Em caso de divergência, prevalece a página em inglês.

# Continue watching

O Continue watching adiciona um cartão de módulo e uma lista simples dos títulos em andamento publicados na tabela Watch Next do Android TV. Cada linha mostra o banner ou ícone do app, o título e o nome do app; OK retoma um título pelo app dele, sem reprodução automática. Ele não tem telemetria nem acesso à rede.

![Continue watching em uma TV](../../../../addons/continue-watching/screenshot.jpg)

## Permissões

- `READ_TV_LISTINGS` — lê as linhas do Watch Next. Conceda-a com `pm grant` (o script de instalação faz isso).

Ele não pede nenhuma outra permissão: sem `INTERNET`, nada é enviado para fora da TV. A arte da linha é o banner ou ícone do app de origem, lido localmente na TV.

Não há acesso às notificações, serviço em segundo plano nem alteração no launcher.

## Compilar e instalar

Com o ADB disponível:

```bash
TV_HOST=<ip> addons/continue-watching/install.sh
```

Para só compilar, execute `gradlew assembleRelease` em `addons/continue-watching`.

Testado em uma TCL 55QM51L (Google TV 14, SDK 34).

## Limites

O suporte ao Watch Next depende do que os apps publicam e de futuras mudanças no provedor de TV. As linhas mostram o banner ou ícone do app, não o pôster do próprio título.
