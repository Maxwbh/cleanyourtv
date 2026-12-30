> Tradução para o português do Brasil de [addons/tv-inspector/README.md](../../../../addons/tv-inspector/README.md). Em caso de divergência, prevalece a página em inglês.

# TV Inspector

(Inspetor de TV) Cartão de módulo opcional e independente para Android TV, mantido por [@shaharukhs](https://github.com/shaharukhs).
Ele responde às duas perguntas que uma lista de TV ou um relato de bug sempre faz: o que este controle realmente envia,
e o que esta TV consegue reproduzir?

- **Teclas do controle.** Pressione qualquer botão e veja o nome da tecla, o código da tecla, o scan code e o dispositivo
  de entrada de onde ela veio, com as últimas oito teclas listadas. O direcional é relatado em vez de mover o foco.
  Pressione Voltar duas vezes para sair; as teclas de volume continuam alterando o volume. Uma tecla injetada com
  `input keyevent` aparece como dispositivo virtual, então uma tecla injetada não pode ser confundida com o controle real.
  Home e Liga/desliga nunca chegam aos apps, e um botão que um assistente de acessibilidade (como o do próprio launcher)
  captura antes não mostra nada aqui: isso, por si só, já é a resposta.
- **Informações da TV.** Fabricante e modelo, dispositivo, placa e SoC, versão do Android, build do firmware, patch de
  segurança e RAM; o modo de exibição atual, cada resolução suportada com suas taxas de atualização e os formatos HDR
  que a tela informa; decodificadores por hardware ou software para AV1, VP9, HEVC, H.264, Dolby Vision e
  MPEG-2, com o maior tamanho que cada um aceita; as saídas de áudio (alto-falantes, HDMI ARC/eARC, óptica, Bluetooth)
  com os formatos que elas aceitam, e os decodificadores Dolby e DTS presentes; e os controles e outros dispositivos de
  entrada conectados. Percorra as seções com o direcional.

Cada linha também é gravada no logcat com a tag `TvInspector`, para que você possa copiá-la para um `tv.json`, uma
nota em `docs/devices/` ou uma issue sem digitá-la olhando para a tela:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'logcat -d -s TvInspector'
```

## Compilar e instalar

JDK 17 e Android SDK 34, a partir desta pasta: `./gradlew testReleaseUnitTest lintRelease assembleRelease`.
Os pequenos scripts gradlew reutilizam o Gradle wrapper de versão fixada do repositório com esta pasta como projeto, então
mantenha a pasta dentro do repositório ao compilar. Instale como `addons/README.md` descreve, ou com
`TV_HOST=<tv ip> tools/venv/bin/python -I tools/manage.py install tv-inspector`. Nenhum binário ou APK pré-compilado é incluído no repositório.

O launcher descobre o cartão de módulo estático e pergunta uma vez se deve mostrá-lo. A especificação de módulo 1 tem
legendas estáticas, então o cartão sempre mostra "Remote keys and TV info" (teclas do controle e informações da TV); OK
abre o app.

## Permissões

Nenhuma. Sem rede, sem telemetria, sem anúncios, sem serviço em segundo plano, e nada roda depois que você sai da tela.
Ele só lê o que o Android fornece a qualquer app: campos de `Build`, os modos de exibição, `MediaCodecList`, os
dispositivos de saída de áudio e a lista de dispositivos de entrada. Ele não lê o número de série, o Android ID, o endereço
MAC, o Wi-Fi nem as contas. As saídas de áudio são listadas por tipo, não por nome, porque o nome de uma caixa de som
Bluetooth é o que o dono tiver escolhido. Os nomes dos dispositivos de entrada são mostrados como o dispositivo os informa:
desfoque o nome antes de publicar uma captura de tela se ele contiver o nome de uma pessoa.

## Validação

Testado em uma **TV Sansui (Skyworth eleonas, MediaTek MT9676) com Android TV 14**, firmware
UKN5.251016.083: o testador de teclas com o controle BLE real (direcional e OK relatados com seus scan codes e o
dispositivo), a tela de informações da TV (4K a 60 Hz, Dolby Vision, HDR10 e HLG, AV1 por hardware, Dolby Atmos pelos
alto-falantes) e as linhas do logcat.

7 testes de JVM, o lintRelease (0 erros) e o build de release passam. O APK de release tem cerca de 18 KB.
