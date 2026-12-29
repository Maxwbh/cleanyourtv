> Tradução para o português do Brasil de [addons/ad-blocking/README.md](../../../../addons/ad-blocking/README.md). Em caso de divergência, prevalece a página em inglês.

# Ad Blocking

O bloqueador de anúncios da sua rede na TV (Ad Blocking = Bloqueio de anúncios): as consultas de hoje, quantas
foram bloqueadas e a proporção, a partir do [Pi-hole](https://pi-hole.net) (versão 6 ou versão 5) ou do
[AdGuard Home](https://adguard.com/adguard-home/overview.html), e um único OK para pausar o bloqueio por cinco
minutos quando um site ou app não funciona. Um complemento da comunidade, não feito por nenhum dos dois projetos
nem afiliado a eles. Para o launcher [Clean Your TV](../../../../README.pt-BR.md) ele declara um
[cartão de módulo](../../modules.md): depois que você responde **Mostrar cartão**, o bloco dele mostra
"Ad Blocking" com um brilho vermelho. Em qualquer outra tela inicial de Android TV ele é um app comum.

![Ad Blocking em uma TV, com dados de demonstração](../../../../addons/ad-blocking/screenshot.jpg)

| Linha | O que faz |
|---|---|
| **Blocking** (Bloqueio) | On (Ativado) ou Paused (Pausado). OK pausa o bloqueio por 5 minutos ou o ativa de novo. |
| **Queries today** (Consultas hoje), **Blocked today** (Bloqueadas hoje), **Blocked share** (Proporção bloqueada) | Os contadores do próprio servidor. |
| **Blocker** (Bloqueador) | Pi-hole ou AdGuard Home; OK alterna. |
| **Address** (Endereço), **Username** (Usuário, AdGuard Home), **Password** (Senha) | A conexão. |

Ele lê o servidor a cada 30 segundos enquanto a tela está aberta, e nada quando ela está fechada.

## Como ele fala com cada servidor

- **Pi-hole 6:** `POST /api/auth` com a senha (ou uma senha de app, necessária quando o login em duas etapas está
  ativado), depois `GET /api/stats/summary` e `GET /api/dns/blocking` com o id da sessão,
  `POST /api/dns/blocking` para pausar, e `DELETE /api/auth` no fim de cada rodada, para nunca segurar uma das
  sessões limitadas do Pi-hole. Um Pi-hole sem senha não precisa de nenhuma.
- **Pi-hole 5** (quando `/api/auth` não existe): `/admin/api.php?summaryRaw&auth=<API token>`, e `disable=300` ou
  `enable` para pausar. O token da API fica em Settings, API, na página web do Pi-hole.
- **AdGuard Home:** `GET /control/stats` e `GET /control/status` com autenticação HTTP básica, e
  `POST /control/protection` para pausar.

## Configuração

Abra o app e preencha o endereço e o login com o teclado da TV, ou envie-os de um computador como arquivo, para
que a senha nunca seja digitada na TV nem colocada em uma linha de comando:

```bash
echo '{"kind": "pihole", "url": "http://192.168.1.50", "password": "..."}' > backup/ad-blocking.json
# AdGuard Home: {"kind": "adguard", "url": "http://192.168.1.50:3000", "user": "admin", "password": "..."}
TV_HOST=<tv ip> addons/ad-blocking/install.sh backup/ad-blocking.json
```

O app leva o arquivo para o próprio armazenamento e o apaga. Mantenha o arquivo fora do repositório (`backup/` é
ignorado pelo git).

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | O seu Pi-hole ou AdGuard Home, e nada mais: sem telemetria, sem verificação de atualizações, sem anúncios. |

`http://` simples é permitido para a rede doméstica (`res/xml/network.xml`). A senha fica no armazenamento do
próprio app (os backups estão desligados) e só é enviada ao endereço que você informou. O `ConfigProvider` recebe
um arquivo enviado, e só o shell do ADB pode usá-lo (ele exige `WRITE_SECURE_SETTINGS`). Sem serviço em segundo
plano, contas ou bibliotecas.

## Compilar e instalar

JDK 17 e a plataforma 34 do Android SDK com build-tools 34.0.0, como para o launcher:

```bash
TV_HOST=<tv ip> addons/ad-blocking/install.sh [config.json]
```

Só para compilar: `cd addons/ad-blocking && ./gradlew assembleRelease`; os testes de JVM rodam com
`./gradlew testReleaseUnitTest`.

## Limitações

- Certificados **HTTPS autoassinados** são recusados. Use `http://` na rede doméstica.
- **Hoje** é a janela do próprio servidor: o Pi-hole conta as últimas 24 horas; o AdGuard Home, o período de
  estatísticas dele.

## Testado em

MOKA R8G (Android 14), em um app de tela inicial que implementa a especificação de cartão de módulo, contra um Pi-hole 6 simulado na rede doméstica, respondendo com os formatos de resposta documentados: a configuração enviada pelo `ConfigProvider`, o login, os números, pausar e retomar, e a sessão encerrada depois de cada rodada. **Ainda não testado com um Pi-hole ou AdGuard Home real:** o autor não tem nenhum dos dois; relatos são bem-vindos. O Pi-hole 5 e o AdGuard Home são cobertos por testes de JVM contra as respostas documentadas deles e simuladores locais. A captura de tela mostra esses dados de demonstração, com o endereço desfocado.

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
