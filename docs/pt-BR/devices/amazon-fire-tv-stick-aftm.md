> Tradução para o português do Brasil de [docs/devices/amazon-fire-tv-stick-aftm.md](../../devices/amazon-fire-tv-stick-aftm.md). Em caso de divergência, prevalece a página em inglês.

# Amazon Fire TV Stick AFTM (montoya): notas do aparelho

Informações de hardware e software coletadas de um Amazon Fire TV Stick.

## Identidade do aparelho

| Propriedade | Valor observado |
|---|---|
| Fabricante | Amazon |
| Modelo | AFTM |
| Produto | montoya |
| Dispositivo | montoya |
| Placa | capri |
| Fire OS | 5.2.9.5 (686800020) |
| Versão do Android | 5.1.1 |
| API do Android | 22 |
| ID de exibição do build | LVY48F |
| Fingerprint do build | `Amazon/montoya:5.1.1/LVY48F/54.6.8.6_user_686800020:user/release-keys` |
| Data do build | 22 de março de 2023 |

Compare o modelo e o firmware informados em vez de presumir que outros Amazon
Fire TV Sticks com nomes comerciais parecidos usam os mesmos pacotes ou se comportam igual.

## Escopo e segurança

Estas são notas de inspeção do aparelho, não uma lista de debloat testada.

O aparelho foi inspecionado usando ADB por Wi-Fi. As seguintes informações foram
coletadas:

- Inventário de pacotes do sistema.
- Inventário de pacotes de terceiros.
- Propriedades de build do Android e do Fire OS.
- Caminhos de alguns aplicativos do sistema.

Nenhum pacote foi desativado nem desinstalado. Nenhuma alteração na partição do sistema,
acesso root ou restauração de fábrica foi feito como parte desta inspeção.

Os inventários de pacotes foram salvos localmente durante a inspeção. Eles não estão
incluídos neste relato.

## Observações sobre pacotes selecionados

Os seguintes aplicativos do sistema e caminhos de APK foram observados:

| Componente | Pacote | Caminho do APK |
|---|---|---|
| Launcher da Amazon | `com.amazon.tv.launcher` | `/system/priv-app/com.amazon.tv.launcher/com.amazon.tv.launcher.apk` |
| TV ao vivo | `com.amazon.tv.livetv` | `/system/priv-app/com.amazon.tv.livetv/com.amazon.tv.livetv.apk` |

Os seguintes pacotes adicionais apareceram no inventário de pacotes
de terceiros:

- `com.amazon.firetv.youtube`
- `com.amazon.ftv.glorialist`
- `com.esaba.downloader`
- `com.netflix.ninja`
- `org.smarttube.stable`

A presença deles é uma observação de inventário, não uma recomendação para desativar
ou remover esses pacotes.

## Limitação da plataforma

O aparelho roda Android 5.1.1. O shell dele não tem o comando `cmd`.
Por isso, uma tentativa de usar `cmd package` retornou:

`/system/bin/sh: cmd: not found`

Essa é uma limitação da versão da plataforma Android, não uma evidência de que o ADB está
desconectado ou de que o gerenciador de pacotes está indisponível.

## Verificações pendentes

Aqui não se afirma nenhum teste de desativação de pacotes, de persistência após reinício, de regressão
de reprodução, de regressão do controle remoto ou de atualização de firmware.

Uma futura contribuição de debloat exigiria inspeção pacote por pacote,
testes cuidadosos, pacotes protegidos documentados e instruções de recuperação.
Este relato intencionalmente não fornece uma lista de debloat não testada.
