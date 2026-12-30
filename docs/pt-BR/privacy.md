> Tradução para o português do Brasil de [docs/privacy.md](../privacy.md). Em caso de divergência, prevalece a página em inglês.

# O microfone e o que é possível afirmar sobre ele

[Voltar ao README](../../README.pt-BR.md#o-microfone-e-o-que-é-possível-afirmar-sobre-ele)

"Qual destes pacotes está escutando?" não tem uma resposta honesta em uma linha, e uma varredura de permissões
piora a situação:

- Em muitos aparelhos, a maioria dos pacotes roda como `android.uid.system`, então cinquenta deles mostram
  `RECORD_AUDIO: granted=true` e nenhum grava coisa alguma.
- Em outros, o microfone fica no controle, não no painel, e um pacote sem nenhuma permissão de áudio
  ainda assim vê tudo o que está na tela — clientes de ACR como `tv.inscape.tvclient.inscapeacr` identificam o
  conteúdo pela imagem e só precisam de `INTERNET`.

`tools/privacy.py` relata o que a TV de fato informa, em vez de adivinhar:
`TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/privacy.py` mostra candidatos de voz, ACR e telemetria
em até quatro grupos — os três tipos cuja função ele sabe nomear e um quarto com o título
"Matched by name only, nothing else known" (reconhecidos só pelo nome, nada mais se sabe) — cada um com:

- a evidência: indicado pelo `voice_interaction_service` do próprio firmware, um componente conhecido de
  [`examples/`](../../examples/) ou nada além de um nome parecido;
- se o pacote declara `RECORD_AUDIO` e se compartilha o UID do sistema;
- se o histórico de AppOps retornado contém acesso ao microfone. Um modo configurado ou uma tentativa
  rejeitada, sozinhos, não são evidência de acesso.

`--write privacy.txt` transforma os candidatos identificados em uma lista de debloat normal, então aplicá-la
e desfazê-la são os comandos que você já usa (`tools/disable.sh`, `tools/restore.sh`). Os pacotes
do quarto grupo, os que só coincidiram pelo nome, ficam de fora a menos que você passe `--include-low`;
são eles que devem ser verificados antes com `dumpsys package <name>`.

A auditoria lê `dumpsys package` de no máximo 25 pacotes. Em uma TV com uma lista maior de nomes
coincidentes, o relatório mostra os 25 primeiros e diz quantos deixou de fora, e `--write` grava apenas
esses: verifique o restante manualmente.

O que a auditoria não consegue fazer é provar intenção. `appops` mostra que uma operação foi acionada, não o que
aconteceu com o fluxo depois, e nenhuma varredura de nomes de pacotes prova que uma TV está ou não gravando.
Desativar um assistente é uma troca com uma perda específica (o botão de microfone do controle, a busca por voz
dentro dos aplicativos), e é por isso que o relatório nomeia essa perda em cada pacote, em vez de chamá-la de vitória.

## ACR e o bloqueio dos servidores dele

Um cliente de ACR nem sempre tem um nome que o denuncie. Nas TVs Google TV da TCL, o servidor de quadros da Samba TV
fica dentro de `com.tcl.ttvs`, ao lado do atualizador de firmware, então uma busca só pelos nomes dos pacotes não o
encontra. `dumpsys package r | grep -i -E 'samba|acr'` lista os componentes que o carregam, seja qual for o
pacote, e `pm list features | grep -i acr` mostra se o firmware ativa o
recurso. A auditoria nomeia os pacotes de ACR conhecidos em [`examples/`](../../examples/), e desativá-los
é a solução: um cliente desligado não envia nada.

Estar desligado não é o mesmo que estar vazio: o que o cliente coletou antes de ser desativado continua nos
próprios dados de aplicativo, e desativar um pacote não os apaga. `pm clear <package>` é o comando
que apaga os dados de um pacote - a [nota da Haier M638](../devices/haier-m638-mooka-ud-yunos44.md) o executou em
quatro pacotes de telemetria para limpar os dados acumulados, e eles continuaram instalados e ativados -, então
limpar os dados de um cliente é uma segunda etapa, depois de desligá-lo. Quando o cliente é um
componente de um pacote que a própria TV usa (`com.tcl.ttvs`, acima), o que isso apaga é o estado do próprio
pacote, não o de um rastreador. Uma atualização de firmware também pode reativar o pacote, e é para isso que
servem [as atualizações de firmware](firmware-updates.md) e `tools/check.py`.

Um bloqueio por DNS é uma segunda camada, para um cliente que você decide manter ou que volta com uma
atualização. O Android TV não tem um arquivo hosts editável sem root, então o bloqueio fica na rede: um
Pi-hole ou AdGuard Home que o roteador distribui como DNS, ou um resolvedor de DNS privado que aceite suas
próprias regras (um perfil pessoal do AdGuard DNS ou do NextDNS). Os servidores públicos do AdGuard DNS das
[perguntas frequentes](faq.md#também-dá-para-bloquear-anúncios-dentro-dos-aplicativos) não bloqueavam os hosts `cid.samba.tv` da Samba TV
quando verificados em novembro de 2026. Estes são os domínios de segundo nível da
[lista de bloqueio Watching the Watchers](https://github.com/IlgarNEU/Watching-the-Watchers/tree/main/Blocklist)
(Northeastern University, 2026), com o serviço de ACR a que cada um pertence:

| Bloquear | Serviço de ACR |
|---|---|
| `samba.tv` | Samba TV (TVs Google TV da Sony, Philips e TCL) |
| `alphonso.tv` | Alphonso (LG webOS, alguns boxes Android TV) |
| `samsungacr.com`, `acr-us-prd.samsungcloud.tv` | Samsung |
| `tvinteractive.tv` | Inscape (Vizio) |
| `acr.unruly.co` | Unruly (VIDAA) |
| `scribe.logs.roku.com` | Roku |

A mesma lista diz que a Samba TV também se conecta a um endereço fixo, `216.183.117.80`, que só uma regra de
firewall no roteador bloqueia. Uma TV que resolve nomes pelo próprio DNS sobre HTTPS ignora totalmente o bloqueio
por DNS, e os fabricantes renomeiam hosts; então procure nomes novos no log do resolvedor em vez de confiar que a
lista continue completa.

### Os servidores da própria TCL, para um aparelho que mantém `com.tcl.ttvs`

Desativar `com.tcl.ttvs` também leva junto o atualizador de firmware e as telas de atualização do sistema, então
o dono pode mantê-lo e bloquear os servidores dele. Estes são os domínios da nuvem da TCL citados nos aplicativos
da TCL em uma TCL 55C7L (G08_4K_GB, UTT2.250416.001 AU02, firmware da UE), com a finalidade de cada um e quais
deles esse aparelho realmente consultou no log do resolvedor durante uma semana (novembro de 2026):

| Bloquear | Para que a TCL usa | Consultado |
|---|---|---|
| `leiniao.com` | a nuvem da TCL: análise de audiência e uso, identificadores do dispositivo, configuração remota, conteúdo da tela inicial, pré-instalação de aplicativos, busca e as atualizações de firmware (veja abaixo) | sim, muitos hosts |
| `cedock.com` | registro do dispositivo ("informações básicas" para o fabricante), hosts `eu-`, `as-` e `na-` | sim |
| `tcllauncher.com` | conteúdo da TCL para a tela inicial e o TCL Channel | sim |
| `huan.tv` | o filtro de firmware (`eu-filter-upgrade.huan.tv`) e a página de administração do menu de fábrica | sim, o filtro de firmware |
| `tclking.com` | diagnóstico remoto (ele fornece o endereço para onde os diagnósticos vão) e o cliente da Alexa | não |
| `tclai.top` | pôsteres e títulos para o reprodutor de mídia USB, enviados com o nome do arquivo | não |
| `my7v.com` | hosts de teste e depuração | não |

Bloquear `leiniao.com` e `huan.tv` por inteiro também interrompe as atualizações de firmware: Configurações >
Sistema > Sobre > Atualização do sistema falha então com um erro de rede. Para atualizar, libere estes três hosts
durante a atualização e bloqueie-os de novo depois, ou mantenha-os liberados se quiser que as atualizações cheguem
sozinhas:

```
@@||on-hw-tdp-o.api.leiniao.com^
@@||on-hwupgrade-o.api.leiniao.com^
@@||eu-filter-upgrade.huan.tv^
```

`on-hw-tdp-o` é o que a verificação de atualização precisa: sem ele, o atualizador registra
`Failed to connect to on-hw-tdp-o.api.leiniao.com`. O download do firmware em si vem de um endereço que o
servidor informa na hora, então acompanhe o log do resolvedor durante uma atualização. Como no caso do ACR, um
bloqueio por DNS não impede conexões feitas diretamente a um endereço IP, e os nomes acima são os que um único build usa.
