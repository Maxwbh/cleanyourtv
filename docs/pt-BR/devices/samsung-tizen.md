> Tradução para o português do Brasil de [docs/devices/samsung-tizen.md](../../devices/samsung-tizen.md). Em caso de divergência, prevalece a página em inglês.

# Samsung Tizen: reconhecimento do AU8000 e testes de app personalizado no DU7000

> **Resumo: não gaste tempo neste repositório esperando fazer debloat de uma TV Samsung Tizen ou substituir
> o Samsung Home. Esse fluxo não funciona aqui.** Um app Tizen personalizado separado foi testado, mas
> o botão Início continuou abrindo o Samsung Home, e um reinício por pressionamento longo voltou para o HDMI.
> A retomada da espera funcionou em uma sequência; não é uma substituição do launcher do sistema.
> Não foi estabelecida nenhuma remoção segura de apps do sistema nem um backup completo restaurável.
> Para desligar o rastreamento em uma TV Samsung (ou LG, Roku) com o controle, veja
> [cleanyour.tv/not-android](https://cleanyour.tv/not-android).

Reconhecimento feito por um proprietário a partir de um Mac na mesma rede, não um port nem uma lista testada. Foi
relatado na [#441](https://github.com/Gathin23/cleanyourtv/issues/441) em 2026-10-20 por
[@csmith1133](https://github.com/csmith1133), sem nada alterado na TV. Nada em `tools/`
fala Tizen: `tools/tv.py` controla o `adb`, e este aparelho não tem `adb` para conectar.

| Campo | Valor observado |
|---|---|
| Modelo comercial | UN50AU8000FXZA, AU8000 de 50", 2021 |
| String do modelo (`/api/v2/`) | `21_KANTSU2E_UHD_VOICE` |
| Sistema | Tizen, firmware dos EUA |
| Rede | Wi-Fi |

## AU8000: o que responde sem tocar na TV

- O SSDP responde como `Samsung-Linux/4.1, UPnP/1.0, Samsung_UPnP_SDK/1.0`, com um DMR em `9197` e
  `nservice` em `7678`.
- `GET http://<tv>:8001/api/v2/` retorna o modelo, o estado de energia, `TokenAuthSupport: true` e
  `developerMode: 0`.

| Porta | Estado | O que é |
|---|---|---|
| 8001 | aberta | API HTTP e o websocket do controle remoto |
| 8002 | aberta | o mesmo controle remoto sobre TLS |
| 8080 | aberta | aberta no relato, finalidade não identificada |
| 9080 | aberta | aberta no relato, finalidade não identificada |
| 9197 | aberta | UPnP DMR (renderização de mídia) |
| 7678 | aberta | `nservice` |
| 5555 | fechada | sem ADB no firmware de varejo |
| 26101 | fechada | sem `sdb` com o Developer Mode desligado |

## AU8000: o que isso descarta

- **Sem shell, portanto sem `pm disable-user`.** Os apps da própria Samsung não podem ser desativados de fora no
  firmware de varejo, que é a base de todas as listas em `examples/`.
- **Sem captura de tela.** `screencap` faz parte desse shell que não existe, e não há API de captura em 8001
  nem em 8002, então um script não consegue ver a TV para decidir qual deve ser o próximo toque de tecla.
- **Sem tomada do Home.** Nenhum app de terceiros consegue assumir o botão Início, então o `launcher/` não tem para onde
  ir aqui, mesmo que pudesse ser instalado.

## O que ainda poderia ser uma limpeza no Tizen

O controle remoto em 8002 aceita toques de tecla depois que o pedido "Allow" é aceito na TV, e
`/api/v2/applications/<appId>` pode abrir um app, então um script pode percorrer os menus de configurações que o proprietário
citou no relato: anúncios baseados em interesses, serviços de informações de visualização, início automático do Smart Hub. Isso é uma
sequência de teclas com uma pessoa olhando a tela, não uma lista de pacotes. Combinado com bloqueio de DNS
no roteador, é o formato realista de uma versão Tizen deste repositório: configurações por teclas do controle mais
DNS, em vez de debloat mais um launcher.

Um port desses pertence a um repositório próprio, com uma linha em [SHOWCASE.md](../SHOWCASE.md), o
mesmo que o [launcher para webOS](https://github.com/OmkarK97/webos-vibehack).

## O que o relato do AU8000 não estabelece

- Um aparelho, um firmware, uma região, uma sessão. As versões do Tizen diferem entre anos e mercados,
  e nada disso foi verificado em uma segunda TV.
- O Developer Mode estava desligado, então o caminho pelo `sdb` em 26101 não foi testado. Um aparelho em modo de desenvolvedor
  ainda assim não teria `adb`, e nenhuma desativação de pacotes no estilo `pm` foi afirmada.
- Se o socket do controle pede o "Allow" de novo depois de cada reinício da TV, e quanto tempo
  essa permissão dura, não foi medido.
- O endpoint de abertura de apps foi relatado como funcionando; quais apps do Smart Hub respondem a ele, e se ele consegue
  chegar a uma activity de configurações em vez de só a um app, não foi medido.

Se você tem um desses aparelhos e quer ampliar esta página, uma segunda unidade de outro ano ou
região é o dado útil.

## DU7000: Developer Mode e um painel personalizado, testados em 2026-10-23

A sessão de um segundo proprietário usou uma Samsung UA43DU7000UXEG, string de modelo `24_KSUE_UB_T09`,
por Wi-Fi a partir de um Mac com Apple Silicon. O SDB informou Tizen 9.0; a API de metadados HTTP retornou
`Unknown` para a versão do firmware, então o build exato do firmware não foi estabelecido.
Este é um relato de capacidades, não uma lista de debloat testada nem um port do launcher deste repositório.
Nenhum aplicativo existente foi removido, e não houve tentativa de root nem de modificação do Início do sistema.

**O resultado prático:** um aplicativo Web Tizen assinado separadamente conseguiu exibir uma interface
personalizada em tela cheia, descobrir aplicativos, abrir aplicativos selecionados e exibir uma fonte
HDMI conectada. Ele não substituiu o Samsung Home. Distinga esses dois objetivos antes de gastar
tempo no design.

### Rede e acesso de desenvolvedor

Estes resultados são do DU7000 com o Developer Mode ligado e o endereço do Mac informado no campo
Host PC IP. Uma porta acessível, sozinha, não identifica o serviço por trás dela.

| Porta | Resultado no DU7000 | Verificação | Limitações |
|---|---|---|---|
| 8001 | aberta | HTTP `GET /api/v2/` retornou metadados do modelo | Websocket do controle remoto não testado |
| 8002 | aberta | HTTPS `GET /api/v2/` retornou metadados do modelo | A verificação do certificado TLS autoassinado foi ignorada somente nesta leitura local |
| 8080 | aberta | Conexão TCP | Serviço não identificado |
| 9080 | fechada ou inacessível | Conexão TCP falhou | Sem mais distinção |
| 9197 | aberta | Conexão TCP | Serviço não identificado de forma independente |
| 7678 | aberta | Conexão TCP | Serviço não identificado de forma independente |
| 5555 | fechada ou inacessível | Conexão TCP falhou | Nenhuma conexão ADB estabelecida |
| 26101 | aberta | SDB conectou com sucesso | Developer Mode não é acesso irrestrito de shell ou root |

`sdb capability` informou `intershell_support:disabled`, `sdbd_rootperm:disabled`,
`rootonoff_support:disabled` e `filesync_support:pushpull`. Um comando de shell comum não
produziu a saída esperada, e puxar `/etc/os-release` foi recusado com
`You cannot pull files from this path`. Portanto, o suporte a transferência de arquivos **não** estabeleceu
acesso ao sistema de arquivos da TV nem um backup completo.

Mesmo assim, as ferramentas de desenvolvedor conseguiram instalar e depurar um aplicativo assinado. A ausência de um
shell comum não significa que o caminho suportado de desenvolvimento de aplicativos esteja indisponível.

### Configuração no Mac e armadilhas de instalação

- Use o SDB da Samsung, não o ADB do Android. O SDB testado era a versão 4.2.36 do
  [instalador oficial da Tizen Web CLI](https://download.tizen.org/sdk/Installer/tizen-sdk_10.0/).
  O executável era só para Intel e rodou através da instalação existente do Rosetta no Mac.
- O instalador da CLI baixou cerca de 326 MB. A CLI instalada ocupava cerca de 478 MB, mais
  cerca de 216 MB do runtime Java inicializado por ele, antes de extensões adicionais do SDK.
  O SDB em si tinha cerca de 1 MB; esse não é o tamanho da instalação do SDK.
- A primeira execução do instalador falhou ao abrir o extrator de arquivos embutido, sem deixar um
  runtime Java utilizável. Extrair o JDK embutido no instalador com o `unzip` do macOS e executar de novo o instalador
  oficial usando esse runtime deu certo. Nenhum binário de SDB de terceiros foi usado.
- Instale a Samsung Certificate Extension e as ferramentas de implantação para TV pelo Package Manager
  oficial. O emulador não foi necessário. A instalação das ferramentas de TV também trouxe a
  dependência de recursos, incluindo recursos do simulador.
- Não rode o Package Manager gráfico e o de linha de comando ao mesmo tempo. Durante uma sessão
  sobreposta, um download falhou porque faltava um arquivo parcial; tentar de novo depois de fechar o gerenciador
  gráfico deu certo. A sobreposição foi observada, não comprovada como causa.
- Siga a [configuração de certificados](https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/creating-certificates.html) da Samsung:
  faça o login você mesmo, selecione os privilégios TV e Public e inclua o DUID da TV de destino no
  certificado de distribuidor. Mantenha os arquivos de certificado, senhas e perfis de assinatura privados.
- No Device Manager, use **Permit to install applications** para a TV conectada.
- **Use um nome de pacote sem espaços.** Tentativas pela CLI e pelo Device Manager com um
  nome de arquivo com espaço falharam sem um erro que indicasse o que fazer. O proprietário instalou com sucesso
  depois de usar um nome sem espaços. As falhas anteriores não estabeleceram uma rejeição de assinatura do lado da TV.
- Rodar a CLI a partir do diretório do pacote, sem um `-- <directory>` no final, funcionou para o
  proprietário. Use uma identidade de aplicativo separada para que o teste não sobrescreva um aplicativo existente.

Por exemplo, a partir do diretório que contém seu próprio pacote assinado:

```sh
sdb connect <tv ip>:26101
tizen install -n DashboardTest.wgt -s <tv ip>:26101
```

Este é um fluxo de app de desenvolvedor, não uma permissão para remover componentes do sistema nem para contornar verificações.
Mantenha o código-fonte e o material de assinatura com backup local antes de atualizar o teste.

### O que o aplicativo personalizado de fato estabeleceu

| Capacidade | Resultado observado |
|---|---|
| Aplicativo Web em tela cheia e navegação pelo D-pad físico | Funcionou |
| `tizen.application.getAppsInfo()` | Retornou 486 entradas visíveis pela API, incluindo entradas de sistema e auxiliares |
| Abrir os três aplicativos de streaming escolhidos pelo proprietário | O proprietário confirmou que os testes manuais funcionaram |
| Descoberta de fontes com `tizen.systeminfo.getPropertyValue("VIDEOSOURCE")` | Retornou fontes conectadas e desconectadas |
| HDMI 1 conectado via `tizen.tvwindow` | O proprietário confirmou que o teste manual de imagem funcionou |
| HDMI 3 desconectado | O diagnóstico desativou de propósito o botão de teste dele; a troca para essa porta não foi testada |
| Botão Início físico com o diagnóstico aberto | Abriu o Samsung Home |

A Samsung documenta a seleção de fontes na [TV Window API](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references/tvwindow-api.html)
como uma capacidade **pública** que exige `http://tizen.org/privilege/tv.window`.
Não presuma que o controle de HDMI exige root. Este teste exibiu o HDMI dentro da janela de TV do
aplicativo; ele não estabeleceu todos os aspectos de uma passagem de fonte em todo o sistema.

A [Application API](https://developer.samsung.com/smarttv/develop/api-references/tizen-web-device-api-references/application-api.html)
permitiu testes de inventário e de abertura de apps selecionados. Uma entrada estar visível não é evidência de que foi
instalada pelo usuário, de que é removível, de que é seguro removê-la ou de que está rodando em segundo plano.

### Inicialização: retomar da espera não substitui o Home

Nesta interface do Tizen 9, o menu ficava em **All Settings > Advanced features > Start Screen
Options**, e não no local antigo General & Privacy. Antes de testar, o proprietário fotografou
os valores originais: **Start with Smart Hub Home on**, **Autorun Last App off**. Esses são os valores de desfazer
desta unidade, não padrões recomendados para toda TV.

O proprietário então testou com a inicialização do Smart Hub desligada e o início automático do último app ligado:

| Teste | Resultado observado |
|---|---|
| Espera normal com toque curto, desligar/ligar, depois de um teste HDMI | Voltou para o HDMI 1, apesar de a interface de diagnóstico ter estado visível |
| Espera normal desligar/ligar depois de abrir o diagnóstico recém, sem teste HDMI | Reabriu o diagnóstico |
| Reinício por pressionamento longo de Power | Voltou para o HDMI 1 |
| Botão Início físico | Abriu o Samsung Home |

Isso estabelece **retomada da espera em uma sequência testada**, não inicialização garantida nem tomada do Home.
A Samsung [avisa que nem todo aplicativo suporta o início automático do último app](https://www.samsung.com/ae/support/tv-audio-video/use-autorun-start-screen-options-on-your-samsung-tv/).
Remoção/reconexão da energia, várias tentativas de reinício e a inicialização depois de usar outros aplicativos não foram
testadas. Não foi estabelecida nenhuma forma suportada de trocar o destino do botão Início físico.

### Exportação de inventário, limitações do backup e remoção

O diagnóstico instalado foi aberto em modo de depuração pelo SDB. O Web Inspector dele expôs um endpoint local de
depuração; avaliar `tizen.application.getAppsInfo()` dentro desse aplicativo permitiu salvar o
inventário no Mac como JSON e CSV. As duas exportações continham 486 IDs de aplicativo únicos.
A API **não** expôs uma flag de removível nesta sessão; a exportação a registrou como desconhecida.
Isso evitou instalar um coletor de inventário ou publicar a lista de aplicativos do proprietário.

Os metadados, resultados de capacidades, material de assinatura e a foto das configurações originais de inicialização foram
preservados de forma privada no Mac. **Nenhum deles é um backup completo e restaurável da TV.** Dados de apps, contas,
configurações do sistema e firmware não foram salvos, e a reinstalação de pacotes do sistema não foi verificada.

Nenhum experimento de desinstalação foi feito. Em particular:

- Um nome ligado a anúncios não estabelece que um componente é seguro de remover ou que outros recursos da TV
  não dependem dele.
- Remover um componente de publicidade da TV não estabeleceria a remoção dos anúncios entregues dentro
  dos aplicativos de streaming.
- Uma grande contagem no inventário não mede o uso de recursos em segundo plano. Nenhuma melhoria de velocidade, memória, armazenamento ou
  redução de anúncios foi medida.

Não trate este relato como uma lista de desinstalação. Um painel personalizado pode limitar as próprias escolhas visíveis
sem remover aplicativos nem arriscar o HDMI, o controle remoto ou o streaming.
O aplicativo Tizen personalizado pertence a um repositório separado; esta nota não adiciona suporte a Tizen
a `tools/` nem torna o launcher Android instalável no firmware Samsung.

## NU7405 (2018): o mesmo quadro em um aparelho mais antigo, verificado em 2026-10-24

A verificação somente leitura de um terceiro proprietário a partir de um Mac na mesma rede, sem nada alterado na TV e com o
Developer Mode desligado. Só foram usados `GET /api/v2/` em 8001 e conexões TCP.

| Campo | Valor observado |
|---|---|
| Modelo comercial | UE50NU7405, série NU7400 de 50", 2018, Espanha |
| String do modelo (`/api/v2/`) | `18_KANTME_UHD` |
| Sistema | Tizen; a API retornou `Unknown` para a versão do firmware |
| API | `version` 2.0.25, `TokenAuthSupport: true`, `developerMode: 0` |
| Rede | Wi-Fi |

| Porta | Resultado no NU7405 | Verificação | Limitações |
|---|---|---|---|
| 8001 | aberta | HTTP `GET /api/v2/` retornou metadados do modelo | Websocket do controle remoto não testado |
| 8002 | aberta | Conexão TCP | Endpoint TLS não lido |
| 8080 | aberta | Conexão TCP | Serviço não identificado |
| 9080 | fechada | Conexão recusada | Aberta no AU8000 |
| 9197 | aberta | Conexão TCP | Serviço não identificado de forma independente |
| 7678 | aberta | Conexão TCP | Serviço não identificado de forma independente |
| 5555 | fechada | Conexão recusada | Sem ADB no firmware de varejo |
| 26101 | fechada | Conexão recusada | Developer Mode desligado |

Três anos mais velho que o AU8000, o aparelho responde do mesmo jeito: sem ADB, sem shell e sem `sdb`, então
as listas em `examples/` e o launcher também não se aplicam a ele. A TV não respondeu à descoberta SSDP
a partir do Mac e só foi encontrada varrendo a sub-rede por 8001, 9197 e 7678.
A resposta de `/api/v2/` também traz o DUID, o MAC do Wi-Fi, o MAC do ponto de acesso, o endereço IP e
o nome dado à TV; deixe esses dados fora de qualquer coisa que você publicar.

## Q67BA (2022): o dado útil, uma região e um ano adiante, verificado em 2026-10-24

A verificação somente leitura de um quarto proprietário em um quarto aparelho, um ano depois do AU8000 e em outra
região, sem nada alterado na TV e com o Developer Mode desligado, relatada na
[#441](https://github.com/Gathin23/cleanyourtv/issues/441) em 2026-10-24 por
[@niepiekm](https://github.com/niepiekm). Só foram usados `GET /api/v2/` em 8001 e 8002, conexões TCP nas
oito portas já documentadas e uma sondagem SSDP. Nada aqui verifica um segundo
Q67BA nem um estado após reinício, e o aparelho foi uma unidade, uma sessão, uma passada de leitura.

| Campo | Valor observado |
|---|---|
| Modelo comercial | QE43Q67BAUXXH, Q67BA de 43" (série QLED Q6), 2022, Polônia |
| String do modelo (`/api/v2/`) | `22_NIKEL_UHD` |
| Sistema | Tizen; a API retornou `Unknown` para a versão do firmware |
| API | `version` 2.0.25, `TokenAuthSupport: true`, `developerMode: 0`, `PowerState: on` |
| Rede | Wi-Fi |

| Porta | Resultado no Q67BA | Verificação | Limitações |
|---|---|---|---|
| 8001 | aberta | HTTP `GET /api/v2/` retornou metadados do modelo | Websocket do controle remoto não testado |
| 8002 | aberta | HTTPS `GET /api/v2/` retornou metadados iguais aos de 8001 em todos os campos do aparelho | A verificação do certificado TLS autoassinado foi ignorada somente nesta leitura local |
| 8080 | aberta | Conexão TCP | Serviço não identificado |
| 9080 | aberta | Conexão TCP | Serviço não identificado |
| 9197 | aberta | Conexão TCP | Consistente com o UPnP DMR do AU8000; não identificado de forma independente aqui |
| 7678 | aberta | Conexão TCP | Consistente com o `nservice` do AU8000; não identificado de forma independente aqui |
| 5555 | fechada | Sem resposta | Sem ADB no firmware de varejo |
| 26101 | fechada | Sem resposta | Developer Mode desligado; por isso o `sdb` não foi instalado nem testado |

A TV respondeu em 8001 na mesma janela de um minuto em que um M-SEARCH SSDP (`ST: ssdp:all`)
enviado uma vez não gerou resposta. Isso coincide com o NU7405 e diverge do AU8000; só uma sondagem
foi enviada, então uma nova tentativa por unicast ou repetida não foi testada. Consultar a porta 8001 é o jeito confiável de
encontrar este aparelho.

Entre os aparelhos desta página em que a 9080 foi lida, o Q67BA acrescenta dois dados:

- A **9080** agora é observada aberta em uma unidade de 2021 (AU8000) e nesta unidade de 2022, e fechada nas
  unidades de 2018 e 2024. O serviço continua não identificado, e as leituras são poucas e distantes demais
  em ano para se tirar uma regra por geração.
- **`firmwareVersion: Unknown`** agora está confirmado em todos os aparelhos aqui cuja versão de firmware foi lida,
  de uma unidade de 2017 a uma de 2024, o que parece um comportamento da API da Samsung e não um defeito
  de um modelo específico.

O que se mantém inalterado: sem ADB, sem shell no firmware de varejo e, com `developerMode: 0`, sem
`sdb`, então o caminho do modo de desenvolvedor (app personalizado assinado, instalação de depuração, Web Inspector) não estava
disponível nem foi testado nesta geração. `TokenAuthSupport: true` é só uma flag declarada pela API: nenhuma
sessão de controle remoto foi aberta, então nenhum pedido "Allow" foi disparado, não existe permissão de pareamento desta
sessão, e a duração da permissão continua sem medição neste aparelho. A resposta de `/api/v2/` trazia o
DUID, o MAC do Wi-Fi e o MAC do ponto de acesso, que são deixados de fora de tudo que é publicado aqui.

## UA50MU7000: leitura de segunda unidade, 7 Series 50", por Wi-Fi

A verificação somente leitura de um terceiro proprietário de uma Samsung UA50MU7000 (7 Series 50", 2017) na mesma
rede doméstica de um PC. Capturado apenas de `GET http://<tv>:8001/api/v2/`, mais uma foto da
tela "About This TV". Nada na TV foi alterado, e nenhuma porta além da 8001 foi sondada nesta primeira leitura (o teste da 8002 vem abaixo).
Os identificadores (série, MAC, IDs do Smart Hub, ESN da Netflix, UID do aparelho) foram omitidos de propósito.

| Campo | Valor observado |
|---|---|
| String do modelo (`/api/v2/`) | `17_KANTM_UHD_BASIC` |
| Modelo comercial | UA50MU7000 |
| Sistema | Tizen (Samsung Smart Hub) |
| Versão do software (tela About) | `T-KTMUABC-1410.1` |
| Versão do sub-micom | `T-KTMINTV-1012` |
| Versão do e-Manual | `KTMISDBL-3.2.1` |
| `firmwareVersion` (API) | `Unknown` |
| `developerMode` | `0` |
| `TokenAuthSupport` | `true` |
| `networkType` | wireless |
| Código do país (API) | `MA` |
| Resolução (API) | 3840x2160 |

O que esta unidade responde: a API HTTP 8001 com metadados do modelo, o websocket do controle
(`TokenAuthSupport: true`) e um `type` Samsung SmartTV. O Developer Mode está desligado.

O que ela descarta, como no AU8000 acima: sem ADB no firmware de varejo, então nenhuma lista `pm disable-user`
é possível de fora. Configurações por teclas do controle ou bloqueio de DNS são os caminhos realistas; veja
[cleanyour.tv/not-android](https://cleanyour.tv/not-android).

Não verificado: uma varredura completa de portas, 26101, Developer Mode e se o firmware pode ser lido
pelo `sdb`.

### UA50MU7000: o socket do controle pareou, e a navegação às cegas mesmo assim falhou

O websocket do controle remoto na 8002 foi então testado nesta unidade, a partir do Windows com o `websockets` do Python
e um certificado autoassinado aceito apenas para a conexão local.

| Passo | Resultado |
|---|---|
| `wss://<tv>:8002/api/v2/channels/samsung.remote.control?name=<base64>` | `ms.channel.connect`, depois que o proprietário aceitou o pedido na tela |
| Token | Retornado na primeira conexão e reutilizado em conexões posteriores sem segundo pedido |
| Cliques `ms.remote.control` / `SendRemoteKey` | Entregues; `KEY_MENU` abriu o menu de configurações |

Então a metade "toques de tecla" da ideia acima de "configurações por teclas do controle mais DNS" funciona em um aparelho de 2017,
e a permissão sobrevive à reconexão. A outra metade é que falha.

**Sem captura de tela, uma sequência de teclas não pode ser executada em malha aberta.** Duas sequências foram enviadas
às cegas, cada uma conferida perguntando ao proprietário o que a TV mostrava:

- `KEY_MENU` e depois cinco `KEY_DOWN`: esperava-se o fim da coluna da esquerda; caiu dentro de Support
  em Terms & Privacy.
- Dois `KEY_UP`, esperando Software Update uma ou duas linhas acima: caiu em uma tela de configuração de TV ao vivo.

A tentativa foi abandonada ali com `KEY_RETURN` e `KEY_EXIT`, e a atualização de firmware foi feita
pelo controle do proprietário. Nada foi confirmado com `KEY_ENTER` em momento algum, e essa é a
única razão pela qual uma tela errada continuou inofensiva: a lista Support neste modelo fica a duas linhas de
uma nova sintonia de canais.

A lição para um port para Tizen não é que a API do controle seja inutilizável, mas que a posição no menu é
impossível de saber de fora. A ordem das linhas difere por ano, região e firmware, o destaque não
começa em um lugar fixo, e `/api/v2/` não informa o estado da interface. Um port que percorre menus precisa ou de uma
pessoa lendo a tela a cada passo, que foi o que aconteceu aqui, ou de um caminho de captura que esta
geração não oferece. Abrir um app pelo id através de
`/api/v2/applications/<appId>` continua sendo a única ação determinística.

## UA65KS9000 (2016): a redefinição do ID de publicidade é a última linha de Terms & Privacy

A leitura dos menus feita por um proprietário em uma Samsung UA65KS9000 (2016, Tizen), relatada na
[#3941](https://github.com/Gathin23/cleanyourtv/issues/3941) por
[@Arkom-Natwor](https://github.com/Arkom-Natwor). Nenhuma sessão deste repositório tocou naquele aparelho: isto
é o que a tela mostrou, e está aqui porque o caminho do menu muda entre anos de modelo.

A linha que redefine o identificador de publicidade não é um item "Advertising ID" no nível superior. É a
última entrada em **Settings › Support › Terms & Privacy**, e se chama **Reset PSID**; a própria
descrição dela chama o PSID de "a unique, resettable ID for personalised services" (um ID único e redefinível para serviços personalizados). As linhas acima são
os avisos de privacidade do Smart Hub e da Nuance, os termos de gerenciamento remoto, o pacote de vídeo UHD da Samsung
e os avisos de informações de visualização, publicidade baseada em interesses e reconhecimento de voz. System ›
Expert Settings, onde ficam Autorun Smart Hub e Change PIN, não tem essa linha.

Essa também é a tela em que a sequência às cegas de cinco `KEY_DOWN` acima acabou caindo, então um proprietário de 2016
que a percorra com as teclas do controle deve esperar Terms & Privacy e sua última linha, não um item Advertising ID
na lista de nível superior.

## CU7700 (2023, Índia): token reutilizado, sem lista de apps, DNS manual não mantido, verificado em 2026-11-05

A verificação de um proprietário de um aparelho de 2023 na Índia (o ano vem do prefixo `23_` da string do modelo), relatada na
[#3326](https://github.com/Gathin23/cleanyourtv/issues/3326) por
[@vishal-s22](https://github.com/vishal-s22), a partir de um Mac na mesma rede. O Developer Mode estava desligado.
O lado da rede foi somente leitura: requisições `GET`, conexões TCP e duas conexões websocket de controle remoto
em que nenhuma tecla foi enviada. O proprietário depois mudou configurações de privacidade e de rede com o
controle. Um aparelho, um firmware, uma sessão. A resposta de `/api/v2/` trazia o DUID, o MAC do Wi-Fi, o
MAC do ponto de acesso e o endereço IP, que são deixados de fora aqui.

| Campo | Valor observado |
|---|---|
| Modelo comercial | UA65CU7700KLXL, CU7700 de 65", Índia |
| String do modelo (`/api/v2/`) | `23_KSUE_UV_T09` |
| Sistema | Tizen; a API retornou `Unknown` para a versão do firmware |
| API | `version` 2.0.25, `TokenAuthSupport: true`, `developerMode: 0`, `PowerState: on`, `countryCode: IN` |
| Rede | Wi-Fi |

| Porta | Resultado no CU7700 | Verificação | Limitações |
|---|---|---|---|
| 8001 | aberta | HTTP `GET /api/v2/` retornou metadados do modelo | |
| 8002 | aberta | HTTPS `GET /api/v2/` retornou os mesmos valores de 8001 nos campos comparados; o websocket do controle conectou (abaixo) | A verificação do certificado TLS autoassinado foi ignorada somente nesta conexão local |
| 8080 | aberta | HTTP `GET /` respondeu `403 Forbidden` | Serviço não identificado |
| 9197 | aberta | `GET /dmr` retornou uma descrição UPnP listando AVTransport, RenderingControl e ConnectionManager | |
| 7678 | aberta | `GET /nservice/` retornou uma descrição DIAL (`dial:1`) cujo `sec:ProductCap` inclui `Tizen,Y2021` | |
| 9080 | fechada | Sem conexão TCP | |
| 5555 | fechada | Sem conexão TCP | Sem ADB no firmware de varejo |
| 26101 | fechada | Sem conexão TCP | Developer Mode desligado; `sdb` não testado |
| 1515 | fechada | Sem conexão TCP | Verificada porque o aparelho tem uma opção IP Remote nas configurações de rede; a opção não foi alterada |

**Websocket do controle.** `wss://<tv>:8002/api/v2/channels/samsung.remote.control?name=<base64>` disparou
o pedido "Allow"; o proprietário aceitou e a TV emitiu um token. Uma segunda conexão com esse
token retornou `ms.channel.connect` sem o proprietário aceitar um pedido de novo, como no
UA50MU7000. Se a permissão sobrevive a um reinício da TV não foi medido. O pareamento foi removido no
Device Connection Manager depois.

**Inventário de apps.** `ed.installedApp.get`, enviado por esse socket em duas tentativas, não teve resposta; a
segunda tentativa esperou 15 segundos. `GET /api/v2/applications/<appId>` em 8001 respondeu por id, com
o nome, a versão e o estado de execução do app, e com `404` para ids não encontrados no aparelho.

**Configurações de privacidade, com o controle.** O proprietário desligou Viewing Information Services e
Interest-Based Advertisement. O identificador de publicidade é oferecido como **Reset PSID**, e o proprietário
o redefiniu. Terms & Privacy não tinha a entrada Voice Recognition Services.

**O DNS não foi mantido.** Um servidor DNS manual (`94.140.14.14`) informado em Network Status → IP Settings
estava de volta no automático quando o proprietário conferiu de novo, tanto com IP Setting no automático quanto depois de IP
Setting também ser colocado em manual. `samsungads.com`, que esse resolvedor responde com `0.0.0.0`, continuava
carregando no navegador da TV, o que é coerente com a configuração não ter sido aplicada. DNS definido no roteador
não foi tentado.

O que se mantém inalterado: 5555 e 26101 não dão conexão TCP, então não há ADB nem `sdb`
com que trabalhar, como no AU8000, no NU7405 e no Q67BA. Esta unidade acrescenta dois dados: a **9080** está fechada
em um aparelho de 2023 (aberta nas unidades de 2021 e 2022, fechada nas de 2018 e 2024), e a TV não
manteve um servidor DNS manual.
