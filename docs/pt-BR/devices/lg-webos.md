> Tradução para o português do Brasil de [docs/devices/lg-webos.md](../../devices/lg-webos.md). Em caso de divergência, prevalece a página em inglês.

# LG webOS: reconhecimento da NU850B (webOS 26), configurações e filtragem de DNS

> **TL;DR: este repositório não consegue fazer debloat de uma TV LG webOS nem substituir o Início da LG.** Não
> existe ADB no firmware comercial, então nada em `tools/` ou `examples/` se aplica. O que funciona sem root são
> as configurações de privacidade da própria TV somadas à filtragem de DNS na sua rede, com uma regra de
> firewall para que a TV não consiga contornar o filtro. Para as configurações, veja
> [cleanyour.tv/not-android](https://cleanyour.tv/not-android#lg-2026). Para telas iniciais alternativas
> feitas para o webOS, veja [SHOWCASE.md](../SHOWCASE.md#outras-plataformas-fire-tv-e-lg-webos).

Notas de um proprietário usando um Mac na mesma rede, relatadas em
[#3092](https://github.com/Gathin23/cleanyourtv/issues/3092) por
[@joaomj](https://github.com/joaomj) entre 2026-10-30 e 2026-11-26. Isto não é um port nem uma lista
testada. Nada em `tools/` fala com o webOS: o `tools/tv.py` controla o `adb`, e este aparelho não tem `adb`
ao qual se conectar.

| Campo | Valor observado |
|---|---|
| Modelo comercial | 65NU850BPSA, 65" NANO, 2026 |
| Sistema | webOS 26 MR2, build `11.2.0-3219` |
| Versão do software | `43.21.87`, lida das informações do sistema da TV |
| Platform id | `HE_DTV_W26N_AFADATAA` |
| Rede | Wi-Fi |

## O que responde sem ADB

| Porta | Estado | O que é |
|---|---|---|
| 3000 | aberta | SSAP, o websocket de controle remoto da LG |
| 3001 | aberta | SSAP sobre TLS |
| 8008 | aberta | o receptor Google Cast integrado (`/setup/eureka_info`) |
| 5555 | fechada | sem ADB no firmware comercial |

- O **SSAP** responde depois que o proprietário aceita o pedido de pareamento na TV. `listApps` retornou 151
  apps instalados. O mesmo socket envia teclas do controle remoto e abre apps pelo id.
- O **Google Cast** na 8008 informa que o envio de relatórios de falhas e de uso está ligado
  (`opt_in: {crash: true, stats: true}`). Uma requisição `set_eureka_info` para desligá-los retornou
  HTTP 403, e as configurações da TV não têm nenhuma opção para eles.

## O que isso descarta

- **Sem `pm disable-user`.** Os apps da LG não podem ser desativados de fora no firmware comercial, e toda
  lista em `examples/` depende disso.
- **Sem captura de tela.** Não há API de captura pelo SSAP, então o ciclo de teclas e capturas de tela que o
  `tools/tv.py --screenshot` executa não tem equivalente no webOS.
- **Sem troca de Início.** Nenhum app de terceiros pode tomar o botão Início no webOS. As edições para webOS em
  [SHOWCASE.md](../SHOWCASE.md#outras-plataformas-fire-tv-e-lg-webos) abrem pela barra de apps ou por uma
  tecla de Acesso Rápido, não pelo Início.

## As configurações, com o controle remoto

Todas as opções da lista LG 2026 em
[cleanyour.tv/not-android](https://cleanyour.tv/not-android#lg-2026) foram encontradas e aplicadas neste
aparelho em 2026-11-04:

- Live Plus (ACR) desligado.
- Os User Agreements opcionais recusados: informações de visualização, informações de voz, publicidade baseada
  em interesses, marketing, Who.Where.What?. Do Not Sell ligado.
- Limit AD Tracking ligado e o AD ID redefinido.
- Home Promotion, Content Recommendation, Screen Saver Promotion e AI Recommendations desligados.
- SDDP e Wake On LAN desligados, em Network.

Este aparelho não tem a opção Hands-free Voice. Desligar as informações de voz desativa a busca por voz.
Uma atualização de firmware pode redefinir essas opções, então confira-as de novo depois de cada atualização.

## As mesmas opções em um aparelho de 2019

A lista acima é o menu de 2026. Um aparelho de 2019 tem as mesmas opções, um nível abaixo, e sua página General
não tem nenhum nível System: um proprietário digitou cada caminho abaixo em um LG 50UM7300AUE (`UM7300`,
UHD) e os relatou em [#2989](https://github.com/Gathin23/cleanyourtv/issues/2989), vindo da seção
`#lg-all` do guia.

| Passo | Caminho no aparelho de 2019 | O que oferece |
|---|---|---|
| 1 | Settings → All Settings → General → Additional Settings → Live Plus | Live Plus (ACR) |
| 2 | Settings → All Settings → General → About This TV → User Agreements | Viewing information, Voice information, Interest-based & Cross-device advertising, Who.Where.What? |
| 3 | Settings → All Settings → General → Additional Settings → Advertisement | Limit AD Tracking, Reset AD ID |
| 4 | Settings → All Settings → General → Additional Settings → Home Settings → Home Promotion | Home Promotion |
| — | Settings → All Settings → General → AI Service | AI Recommendation |

Portanto, neste aparelho os acordos ficam em **About This TV** em vez de em uma página User Agreements
própria, e Live Plus, Advertisement e Home Promotion dividem a mesma página **Additional Settings**;
AI Recommendation é a única opção em **AI Service**.

Esses são os caminhos do proprietário, não um teste nosso: nenhum aparelho LG foi testado para esta página, e
nada aqui diz se uma atualização de firmware reativa algum deles. A metade sobre DNS abaixo foi medida no
aparelho de 2026 e não depende do menu em que o firmware de cada ano coloca as opções.

## As mesmas opções em um aparelho de 2025

Um aparelho de 2025 chama uma delas por outro nome. Um proprietário de um 65QNED85AQA digitou a página por
trás do passo 4 da seção `#lg-2025` do guia em
[#3432](https://github.com/Gathin23/cleanyourtv/issues/3432): ela oferece **Power On Screen** e
**Content Recommendation**, onde o aparelho de 2026 acima desliga **Home Promotion** e
**Content Recommendation**. **Limit AD Tracking** não está nessa página; é uma entrada
**Advertisement** separada, que é onde ele a ativa.

A seção de 2025 do guia traz os caminhos para as duas páginas. Ele digitou os nomes dos itens em vez do
caminho, então esta página não acrescenta um, e ele não relatou uma entrada Screen Saver Promotion nem AI
Recommendations, então nada aqui diz que um aparelho de 2025 as tenha.

## AdGuard Home só para a TV

As configurações interrompem a coleta na TV. A filtragem de DNS interrompe os envios que sobram. Este aparelho
resolve nomes por uma instância do [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) que o roteador
distribui via DHCP. A TV é um cliente nomeado, então as regras dela não afetam os outros aparelhos da rede:

1. No AdGuard Home, vá em Settings > Client settings > Add client. Use o endereço fixo da TV como
   identificador e `lg-tv` como nome.
2. Use a TV normalmente por alguns dias e depois leia o log de consultas dela antes de adicionar regras.
3. Adicione as regras em Filters > Custom filtering rules, um domínio por vez, e teste cada app
   depois de cada regra.

Estas regras cobrem os nomes de publicidade e medição no log de consultas deste aparelho. Cada nome responde
`0.0.0.0` quando resolvido a partir da TV:

```text
||lgads.tv^$client='lg-tv'
||lgsmartad.com^$client='lg-tv'
||ad.lgappstv.com^$client='lg-tv',important
||alphonso.tv^$client='lg-tv'
||lgsmartplatform.com^$client='lg-tv'
||ottera.tv^$client='lg-tv'
||elastic.lgwebostv.com^$client='lg-tv'
```

Neste aparelho, as listas de bloqueio globais já bloqueavam `lgsmartad.com`, `ad.lgappstv.com` e
`alphonso.tv`, então o proprietário adicionou apenas as outras quatro como regras personalizadas.
O `ottera.tv` também serve os canais gratuitos da LG, então bloqueá-lo pode fazê-los parar.

O `lgsmartplatform.com` carrega mais do que publicidade: no aparelho de 2024 abaixo, o serviço de cobrança da
LG e os web apps em que seus redirecionamentos caem ficam sob essa zona, que é a zona que esta regra bloqueia
([lg-tv-blocklist#45](https://github.com/furkan-bayrak/lg-tv-blocklist/issues/45)). Uma compra, ou uma
página de conta que redireciona pela cobrança da LG, pode falhar com a regra ativa. Se acontecer, adicione
`@@||lgsmartplatform.com^$client='lg-tv'` e veja se as consultas de publicidade para as quais a regra existia
voltam a aparecer.

**Mantenha estes resolvendo**, ou adicione uma exceção `@@` para a TV se uma lista global os pegar:
`us.security.lgtvsdp.com` (o relógio e a descoberta de serviços), `lgappstv.com` (Content Store),
`ngfts.lge.com` e `aic-ngfts.lge.com` (imagens da loja) e `connectivitycheck.gstatic.com`. O guia not-android
relata que bloquear `us.lgtvsdp.com` redefine o relógio para 2019 depois de uma reinicialização e quebra vários
apps.

**Não bloqueie `wiselg.com`.** É o serviço de recomendação da tela inicial da LG e é a maior fonte de
consultas deste aparelho. Bloqueá-lo parece uma boa forma de cortar dados da LG, mas o webOS o consulta antes
de outros recursos funcionarem:

- **Tela Apps.** Enquanto `wiselg.com` está bloqueado, Apps mostra
  `Service is temporarily unavailable. Retrying E5.48.XV`.
- **Prime Video.** Depois de uma reinicialização da TV com `wiselg.com` bloqueado, todo título tocava por
  cerca de 5 segundos e depois travava. O anúncio pre-roll tocava. Nenhum nome da Amazon estava bloqueado
  naquele momento. Liberar `wiselg.com` para a TV corrigiu a reprodução. O log de consultas então mostrou a TV
  buscando vídeo nos servidores do Prime Video, legendas e pré-visualizações de avanço.
- **Conta LG e serviços de apps.** `br.membership.lgwebostv.com` e `br.app.lgwebostv.com` apareceram no
  log de consultas somente depois que `wiselg.com` foi liberado.

Para manter as outras regras, adicione `@@||wiselg.com^$client='lg-tv'`. O custo é que a LG volta a receber o
tráfego de recomendação da tela inicial.

O Prime Video também envia relatórios de reprodução para `global.telemetry.insights.video.a2z.com`, e listas
de bloqueio globais o bloqueiam. O proprietário adicionou `@@||telemetry.insights.video.a2z.com^$client='lg-tv'`
enquanto procurava a causa. A reprodução continuou travando com essa exceção até `wiselg.com` ser liberado. Se
o Prime Video precisa da exceção depois disso não foi testado. `minerva.devices.a2z.com` (métricas de
dispositivos Alexa) continuou bloqueado, e a reprodução funcionou.

Duas coisas que confundiram os testes no AdGuard Home `v0.107.79`:

- Desligar a filtragem para o cliente não parava as regras `$client`. Só uma exceção `@@` ou a
  remoção da regra mudava a resposta.
- A TV guarda as respostas de DNS em cache por conta própria. Um nome bloqueado depois que a TV o consultou
  ainda pode resolver na TV até o cache expirar. Envie uma consulta direta ao endereço do AdGuard para ver a
  resposta real.

## A regra de firewall: impedir a TV de alcançar outros resolvedores

Um filtro de DNS só se sustenta se a TV não puder perguntar a outro resolvedor. Smart TVs podem usar
resolvedores embutidos no firmware em vez do que o DHCP lhes entrega. No seu roteador, adicione uma regra para
o endereço da TV, de LAN para WAN, ação descartar (drop):

| Protocolo | Destino | Porta | Bloqueia |
|---|---|---|---|
| UDP | qualquer | 53 | DNS comum para resolvedores públicos |
| TCP | qualquer | 53 | DNS comum sobre TCP |
| TCP | qualquer | 853 | DNS-over-TLS |

O AdGuard Home está na mesma sub-rede, então as consultas da TV a ele não passam pelo firewall do roteador,
e a regra não as bloqueia. Se a TV tiver um endereço IPv6 global, adicione a mesma regra para
IPv6. Certifique-se também de que o roteador não anuncia seus próprios servidores DNS IPv6 para a TV.

Verificação: depois de uma reinicialização da TV, o log de consultas do AdGuard ainda mostra as consultas da
TV, e todo app que você usa continua tocando.

**Testado neste aparelho em 2026-11-11.** As três regras foram adicionadas no roteador como regras IPv4 para o
endereço da TV. Depois de uma reinicialização da TV, as consultas da TV para LG, Amazon e Google continuaram
aparecendo no log de consultas do AdGuard, os nomes de publicidade e medição da LG continuaram bloqueados, e o
Prime Video tocou por mais de um minuto. Netflix e YouTube não foram testados com as regras ativas. Nenhum
resolvedor fixo no código foi visto no log de consultas, então esta página não afirma que este firmware tenha
um. As regras estão aqui porque, sem elas, o filtro depende de o firmware escolher usá-lo.

No roteador usado aqui, o formulário de regra definia a porta de origem como `1` por padrão, então a regra só
correspondia a pacotes da porta 1 e não bloqueava nada. Defina a porta de origem como qualquer e deixe as flags
TCP desmarcadas.

## Um aparelho de 2024 de outra região

Um aparelho de 2024 relatado em [#4832](https://github.com/Gathin23/cleanyourtv/issues/4832) acrescenta dois
dados: um LG OLED77B46LA (B4), webOS 25 `10.3.2-33`, firmware `33.31.75`, nos Emirados Árabes Unidos, no Wi-Fi
com o DNS vindo de um gateway UniFi via DHCP. Uma única janela de 24 horas em um único gateway, em uma única
região, é tudo o que os números abaixo representam.

**Um resolvedor além do fornecido pelo DHCP.** O log de fluxo do gateway ao longo de 24 horas no início de
novembro de 2026, obtido antes de a TV receber root, contém quatro consultas DNS para `8.8.8.8`. Não se sabe
qual processo as enviou, e quatro em um dia não é um serviço resolvendo tudo em outro lugar, mas este é o caso
para o qual existe a regra de firewall acima: o aparelho de 2026 não mostrou nenhuma consulta assim, então lá a
regra é um seguro, e aqui há pelo menos uma consulta que ela teria descartado.

**De onde vem o 403 no `set_eureka_info`.** A configuração do núcleo do Cast neste aparelho, lida com root,
contém uma lista de strings de User-Agent permitidas para seus endpoints de termos e estatísticas. Isso
explicaria por que uma requisição de qualquer coisa que não seja o próprio software da TV é respondida com
HTTP 403 em vez de um erro das configurações. Nada escutava na porta 8008 neste aparelho, então a requisição
não foi testada ali, e suas configurações de Cast já mostravam `"stats": false`, então a opção que o aparelho de
2026 não conseguia alcançar não estava em questão. Um aparelho pode vir com o envio de relatórios desligado; qual
firmware ou região decide isso, esta página não sabe dizer.

## O que este relato não estabelece

- Um aparelho, um firmware, uma região, uma rede Wi-Fi.
- O DNS vê nomes, não conexões. Um serviço que se conecta por endereço IP não aparece no
  log de consultas e não é bloqueado por estas regras.
- Se desligar o SDDP quebra a transmissão de um celular para este aparelho.
- Se bloquear `wiselg.com` também interrompe o relógio automático. O proprietário viu a hora automática falhar
  com as regras ativas, mas o log de consultas nunca mostrou a TV perguntando pelo seu servidor de hora, então a
  causa não está confirmada.
- As listas de domínios refletem o log de consultas deste aparelho de 2026-10-30 a 2026-11-01. Os nomes mudam.

Se você tem um aparelho webOS de outro ano ou região, o log de consultas e os resultados com a regra de
firewall ativa são os dados úteis.
