> Tradução para o português do Brasil de [tools/docker-build.md](../../../tools/docker-build.md). Em caso de divergência, prevalece a página em inglês.

# Compilar no Docker

O `tools/docker-build.sh` (e seu equivalente `tools/docker-build.ps1`) compila o launcher ou um complemento dentro de
um contêiner que tem JDK 17, Android SDK 34 e build-tools 34.0.0. Este computador precisa do Docker e de mais nada:
nem JDK, nem Android Studio, nem `ANDROID_HOME`. O APK é compilado a partir desta cópia do repositório, neste
computador, e vai parar no mesmo lugar em que uma compilação nativa o coloca.

## Compilar

```bash
tools/docker-build.sh                                          # o launcher (assembleRelease)
tools/docker-build.sh addons/weather                     # um complemento
tools/docker-build.sh launcher testReleaseUnitTest lintRelease assembleRelease   # o que a CI executa
```

```powershell
tools\docker-build.ps1
tools\docker-build.ps1 -Project addons\weather
tools\docker-build.ps1 -Project launcher -Tasks testReleaseUnitTest,lintRelease,assembleRelease
```

A primeira execução cria a imagem a partir de `tools/docker/Dockerfile` (alguns minutos, cerca de 1.5 GB) e o Gradle
baixa sua distribuição para o volume `cleanyourtv-gradle`; as compilações seguintes reaproveitam os dois. No Linux e no
macOS o contêiner roda com o seu usuário, então a saída da compilação não fica pertencendo ao root. O Dockerfile fixa
a imagem base pelo digest e confere o zip das ferramentas de linha de comando com o SHA-256 que o Google publicou para
ele, de modo que todo computador cria a mesma imagem e um download interrompido ou alterado interrompe a compilação.

| Variável | Padrão | O que ela muda |
|---|---|---|
| `IMAGE` | `cleanyourtv-android-build` | O nome da imagem |
| `GRADLE_VOLUME` | `cleanyourtv-gradle` | O volume do Docker que guarda os caches do Gradle e a chave de assinatura |
| `KEY_DIR` | `/gradle/.android` | Onde a chave de assinatura de debug fica guardada dentro do contêiner |
| `HOST_KEY_DIR` | (nenhum) | Uma pasta deste computador de onde pegar a chave em vez disso, como `~/.android` |

## Em um Mac com Apple Silicon ou outro computador ARM

O AAPT2 para Linux que o plugin Android do Gradle baixa é compilado apenas para x86-64, então os dois scripts criam e
executam a imagem como `linux/amd64`, seja qual for o computador; o Docker Desktop a executa com o Rosetta (ative "Use
Rosetta for x86_64/amd64 emulation" nas configurações dele) ou com o QEMU, e o Colima a executa com o Rosetta quando é iniciado com
`colima start --vm-type vz --vz-rosetta`. Em um Mac da série M, a primeira compilação levou cerca de 7 minutos e
as seguintes bem menos de um minuto ([#2941](https://github.com/Gathin23/cleanyourtv/issues/2941)). O Rosetta é o
caminho rápido, não um requisito: sem ele, um simples `colima start --vm-type vz` ainda funciona, com a imagem amd64
sob a emulação do QEMU que o Colima configura por padrão: a imagem levou cerca de 2,5 minutos e o primeiro
`assembleRelease`, 25 minutos e 17 s ([#5346](https://github.com/Gathin23/cleanyourtv/issues/5346)). Antes disso, uma
imagem arm64 parava em `:app:mergeReleaseResources` com `AAPT2 aapt2-8.5.2-11315950-linux Daemon #0: Daemon
startup failed` ou `rosetta error: failed to open elf at /lib64/ld-linux-x86-64.so.2`. Se uma cópia mais antiga do
script deixou essa imagem arm64 para trás, remova-a uma vez para que a próxima execução crie a certa:

```bash
docker image rm cleanyourtv-android-build
```

Uma compilação nativa também funciona nesses computadores: o `openjdk@17` do Homebrew e um Android SDK com a platform 34
e build-tools 34.0.0, que o script de instalação abaixo encontra sozinho quando é executado sem `SKIP_BUILD`.

## Instalar

O script de instalação do launcher compila com o JDK deste computador, a menos que você diga para não fazer isso. Com o
APK compilado no Docker:

```bash
SKIP_BUILD=1 TV_HOST=<tv ip> launcher/build-and-install.sh
```

```powershell
$env:SKIP_BUILD = '1'; launcher\build-and-install.ps1 -TvHost <tv ip>
```

Todo o resto que o script faz (a verificação do SDK, a proteção da tela inicial, o launcher original) continua igual. O
APK de um complemento é enviado e instalado como [`addons/README.md`](../../../addons/README.md) mostra, sem a etapa de
compilação dele.

## A chave de assinatura

O APK de release é assinado com uma chave de debug, e o Android só instala uma atualização assinada com a mesma chave do
app que já está na TV. O Docker guarda a chave dele no volume do Gradle, e ela é diferente da que uma compilação
nativa usa (`~/.android/debug.keystore`). Por isso, alternar entre uma compilação no Docker e uma nativa falha
com `INSTALL_FAILED_UPDATE_INCOMPATIBLE`.

- Compile um mesmo app sempre do mesmo jeito, ou
- assine as compilações do Docker com a sua chave nativa: `HOST_KEY_DIR=~/.android tools/docker-build.sh`, ou
- desinstale o app na TV uma vez e instale a nova compilação (as configurações dele na TV são perdidas).

Essa pasta precisa ser uma que o Docker consiga montar, por isso os dois scripts a recusam antes de compilar qualquer
coisa quando ela não existe ou não está escrita por extenso: o próprio Docker cria uma pasta que não existe (vazia e,
no Linux, pertencente ao root) e lê um caminho relativo como o nome de um volume, então qualquer um dos dois erros
assinaria a compilação com uma chave nova - a falha acima, alcançada sem nenhum aviso. Escreva o caminho por extenso;
`~/.android` entre aspas não é expandido.

Para ver qual chave um app instalado carrega, compare
`apksigner verify --print-certs` no APK com `keytool -list -v -keystore <dir>/debug.keystore -storepass android`.
