> Tradução para o português do Brasil de [addons/remote-access/README.md](../../../../addons/remote-access/README.md). Em caso de divergência, prevalece a página em inglês.

# Remote Access (Acesso remoto)

Esta TV está aberta ao controle remoto pela rede agora? Uma única tela diz se a depuração de rede (ADB) está ativada e em
qual porta, o endereço da TV na sua rede doméstica e se o [Tailscale](https://tailscale.com) está instalado e
conectado, com seu endereço. Um botão desativa a depuração de rede: a depuração ativada para configurar uma TV
e depois esquecida é o motivo mais comum de uma TV continuar aberta. Para o launcher do [Clean Your TV](../../../../README.pt-BR.md), ele declara
um [cartão de módulo](../../modules.md): depois que você responde **Mostrar cartão**, seu bloco mostra "Acesso remoto" com um
brilho vermelho. Em qualquer outra tela inicial de Android TV, é um app comum.

![Acesso remoto em uma TV](../../../../addons/remote-access/screenshot.jpg)

| Linha | O que faz |
|---|---|
| **Network debugging (ADB)** (Depuração de rede) | Off (desativada), USB only (somente USB), On (ativada, porta 5555) ou Wireless debugging (Depuração sem fio). Recebe o foco primeiro. OK duas vezes em cinco segundos a desativa, o que também encerra qualquer sessão ADB em andamento. |
| **This TV's address** (Endereço desta TV) | Seu endereço IPv4 na rede doméstica. |
| **Tailscale** | Not installed (não instalado), Installed, not connected (instalado e não conectado) ou Connected (conectado) com seu endereço 100.x. OK abre o Tailscale. |
| **Developer options** (Opções do desenvolvedor) | Abre as opções, onde a depuração é ativada de novo. |

Ele nunca ativa a depuração: isso continua nas Opções do desenvolvedor da própria TV.

## Permissões

| Permissão | Por quê |
|---|---|
| `ACCESS_NETWORK_STATE` | Os endereços da TV e se uma VPN como o Tailscale está ativa. |
| `WRITE_SECURE_SETTINGS` | Apenas para desativar a depuração de rede. O Android só deixa o ADB concedê-la; o `install.sh` faz isso. Sem ela, o botão abre as Opções do desenvolvedor. |

Ele lê `adb_enabled`, `adb_wifi_enabled` e a propriedade `service.adb.tcp.port`, os mesmos valores que as
configurações da TV mostram. A visibilidade de pacotes se limita a `com.tailscale.ipn`. Sem permissão de internet: nada
sai da TV. Sem serviço em segundo plano, contas, telemetria, anúncios ou bibliotecas.

## Compilar e instalar

JDK 17 e Android SDK platform 34 com build-tools 34.0.0, como no launcher. Na raiz do repositório, com o ADB ativado:

```bash
TV_HOST=<tv ip> addons/remote-access/install.sh
```

Isso compila o complemento, instala, concede a permissão para o botão de desativar e o abre. Desativar a depuração
pelo app encerra a conexão ADB que o script usou; é esse o objetivo. Para apenas compilar:
`cd addons/remote-access && ./gradlew assembleRelease`; os testes JVM são executados com `./gradlew testReleaseUnitTest`.

## Limitações

- **A porta** vem de uma propriedade do sistema que fica oculta para os apps em alguns firmwares; nesse caso a linha
  diz On (ativada), sem a porta.
- **Outros apps de controle** (o app de celular de um fabricante, Chromecast, AirPlay) não são ADB e não são cobertos.

## Testado em

MOKA R8G (Android 14), por ADB, em um app de tela inicial que implementa a especificação de cartão de módulo: a pergunta sobre o cartão e o cartão, o ADB mostrado como ativado na porta 5555, o endereço da TV, o Tailscale mostrado como não instalado e a permissão do botão de desativar concedida pelo comando do `install.sh`. O botão de desativar em si não foi pressionado na TV de teste, já que encerraria a sessão ADB usada nos testes. Os testes JVM cobrem os estados, a propriedade da porta e o intervalo de endereços do Tailscale.

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
