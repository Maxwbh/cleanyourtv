> Tradução para o português do Brasil de [addons/files-card/README.md](../../../../addons/files-card/README.md). Em caso de divergência, prevalece a página em inglês.

# Files card

Um cartão para o seu gerenciador de arquivos (Files card = Cartão de arquivos). O Android TV não tem um gerenciador
de arquivos próprio, e os bons não têm [cartão de módulo](../../modules.md). Depois que você responde
**Mostrar cartão**, o bloco deste complemento mostra "Files · Amaze file manager" com um brilho azul, e OK abre o
[Amaze File Manager](https://github.com/TeamAmaze/AmazeFileManager) (gratuito, de código aberto, sem anúncios, com um
bloco próprio para TV). Sem o Amaze, ele abre o primeiro que estiver instalado entre X-plore, Solid
Explorer, FX File Explorer, CX File Explorer ou Files by Google; sem nenhum deles, ele avisa isso
e indica onde obter o Amaze. Ele apenas inicia o outro app: navegar, copiar e os compartilhamentos de rede são todos
do gerenciador de arquivos. O banner é arte própria nas cores do Amaze.

![Files card em uma TV](../../../../addons/files-card/screenshot.jpg)

## Permissões

Nenhuma. A visibilidade de pacotes é limitada aos seis gerenciadores de arquivos que ele pode abrir (`<queries>` no
manifesto). Sem permissão de internet, serviço em segundo plano, contas, telemetria, anúncios ou bibliotecas. Nada é
armazenado.

## Compilar e instalar

JDK 17 e a plataforma 34 do Android SDK com build-tools 34.0.0, como para o launcher. Instale antes um gerenciador de
arquivos (Amaze: o `app-fdroid-release.apk` da
[versão mais recente](https://github.com/TeamAmaze/AmazeFileManager/releases/latest) dele ou o F-Droid). A partir da
raiz do repositório, com o ADB ligado:

```bash
TV_HOST=<tv ip> addons/files-card/install.sh
```

Só para compilar: `cd addons/files-card && ./gradlew assembleRelease`; os testes de JVM rodam com `./gradlew testReleaseUnitTest`.

## Limitações

- **Um gerenciador de arquivos.** Com vários instalados, o cartão abre o primeiro na ordem acima. O bloco do próprio
  Amaze continua na grade; o cartão não o oculta.
- **A legenda cita o Amaze.** A especificação do cartão lê uma legenda fixa, então ela diz "Amaze file manager" mesmo
  quando é outro gerenciador de arquivos que abre.

## Testado em

MOKA R8G (Android 14), em um app de tela inicial que implementa a especificação de cartão de módulo: a pergunta sobre
o cartão, o cartão, e o OK abrindo o Amaze File Manager 3.11.4. Também instalado em um ASUS M1G (Android TV 11), ainda
não aberto ali.

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
