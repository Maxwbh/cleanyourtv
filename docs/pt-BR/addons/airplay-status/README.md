> Tradução para o português do Brasil de [addons/airplay-status/README.md](../../../../addons/airplay-status/README.md). Em caso de divergência, prevalece a página em inglês.

# AirPlay Status

(Status do AirPlay) Como iPhones, iPads e Macs veem esta TV: o nome com que ela aparece, se ela oferece espelhamento de
tela ou só áudio, e os outros receptores AirPlay da rede. Ele procura do mesmo jeito que um iPhone, escutando os
anúncios mDNS (`_airplay._tcp` para vídeo e espelhamento, `_raop._tcp` para áudio) por seis segundos enquanto a tela
está aberta. É para TVs que rodam um receptor AirPlay, como o
[AirPlay Server](https://github.com/jqssun/android-airplay-server) (código aberto); não é feito pela Apple nem por
esse projeto, nem afiliado a eles. Para o launcher [Clean Your TV](../../../../README.pt-BR.md), ele declara um
[cartão de módulo](../../modules.md): depois que você responde **Mostrar cartão**, o bloco dele mostra
"AirPlay Status" com um brilho azul-claro. Em qualquer outra tela inicial de Android TV, é um app comum.

![AirPlay Status em uma TV](../../../../addons/airplay-status/screenshot.jpg)

| Linha | O que mostra |
|---|---|
| **iPhones and Macs see this TV as** (iPhones e Macs veem esta TV como) | O nome no menu do AirPlay, ou Not seen (Não vista). |
| **Screen mirroring** (Espelhamento de tela) | Offered (Oferecido), Audio only (Só áudio) ou No (Não). |
| **Other AirPlay receivers here** (Outros receptores AirPlay aqui) | Quantos, com os nomes. |
| **AirPlay Server** | Abre o app, ou diz que ele não está instalado. |
| **Look again** (Procurar de novo) | Escuta mais uma vez. |

A linha no topo explica o que fazer. O problema mais comum que ele detecta: um nome de AirPlay exatamente igual ao nome
de dispositivo da própria TV. Nesse caso, o Android 14 recusa o segundo serviço mDNS com esse nome, então só o serviço de áudio é
anunciado e os iPhones não oferecem espelhamento. Um nome que parece igual, mas é diferente (um espaço inseparável), resolve.

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | O Android a exige para a descoberta mDNS pelo `NsdManager`. O app não abre conexão com nada: ele só escuta anúncios na rede de casa. |
| `ACCESS_NETWORK_STATE` | Os endereços desta própria TV, para distinguir o anúncio dela dos anúncios de outros receptores. |
 A visibilidade de pacotes é limitada a
`io.github.jqssun.airplay`. Nada é enviado a lugar nenhum: ele só escuta na rede de casa, e só enquanto está aberto. Nenhum
serviço em segundo plano, conta, telemetria, anúncio ou biblioteca.

## Compilar e instalar

JDK 17 e plataforma 34 do Android SDK com build-tools 34.0.0, como para o launcher. A partir da raiz do repositório, com o ADB ativado:

```bash
TV_HOST=<tv ip> addons/airplay-status/install.sh
```

Para apenas compilar: `cd addons/airplay-status && ./gradlew assembleRelease`; os testes de JVM rodam com
`./gradlew testReleaseUnitTest`.

## Limitações

- **As configurações do próprio AirPlay Server** só respondem ao ADB (elas exigem a permissão `DUMP`), então este app não consegue lê-las nem
  alterá-las; ele informa o que a rede vê, que é também o que um iPhone vê.
- **Redes que bloqueiam mDNS** entre dispositivos (Wi-Fi de convidados, alguns sistemas mesh) escondem os receptores deste app
  exatamente como de um iPhone.

## Testado em

MOKA R8G (Android 14) com o AirPlay Server 0.0.36, em um app de tela inicial que implementa a especificação de cartão de módulo: a pergunta sobre o cartão e o cartão, a TV encontrada pelo nome de AirPlay com espelhamento oferecido, e um outro receptor da rede encontrado pelo nome. Os testes mostraram que o Android exige `INTERNET` para o `NsdManager` (ele lançou uma SecurityException sem ela). Os nomes na captura de tela estão desfocados. Os testes de JVM cobrem o reconhecimento dos anúncios desta TV, o formato `MAC@Name` e o conflito de nomes.

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
