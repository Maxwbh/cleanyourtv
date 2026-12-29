> Tradução para o português do Brasil de [examples/chiq-ai-pont/README.md](../../../../examples/chiq-ai-pont/README.md). Em caso de divergência, prevalece a página em inglês.

# Também testado: OK. ODL 43951UC-TAB / DVB93KO

<!-- Made by PapaGordon -->

Uma segunda unidade na mesma plataforma `samseong` e firmware `RTO2.250508.001` da lista CHiQ DVB93CQ: uma
**OK. ODL 43951UC-TAB**, modelo Android `AI PONT`, produto `DVB93KO`, fabricada pela Changhong. São
observações do mesmo dia, 2026-11-02, não um teste de vários dias da lista completa ao lado desta nota.

| Campo | Valor observado |
|---|---|
| Android / API | 11 / 30 |
| Dispositivo / placa | `samseong` / `m7322` |
| Firmware | `RTO2.250508.001` |
| RAM | `MemTotal: 1381996 kB`, cerca de 1,3 GB |
| Modo de exibição do Android | 1920 x 1080, 320 dpi; este é o modo da interface do Android, não uma medição da resolução do painel |
| Rede | Ethernet |
| Home original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo / player HDMI | `com.mediatek.wwtv.tvcenter` |

## Limpeza de fato aplicada nesta unidade

Apenas este subconjunto da lista existente foi aplicado, em pequenos lotes, com um backup de
pacotes/configurações e um registro de recuperação salvos antes:

```text
tv.anoki.acr.controller
com.homwee.aipont
com.google.android.tvrecommendations
android.autoinstalls.config.homwee
com.homwee.store
com.homwee.help
com.google.android.feedback
```

Esses pacotes continuaram desativados depois da reinicialização. `com.homwee.store` declara o receiver e o
serviço de demonstração de loja da Changhong; ele não é a Play Store.

Todos os apps de streaming instalados, o Chromecast, o Assistente, o Miracast/AirPlay, a proteção de tela
ambiente, os apps de mídia USB, os atualizadores de firmware/apps e os serviços do Google foram mantidos.
Valem as mesmas regras importantes de manter da lista, incluindo
`com.google.android.leanbacklauncher.partnercustomizer`, `com.homwee.synckey`,
`com.homwee.dmt.upgrade` e os serviços de TV/entrada da MediaTek.

`com.cltv.fast` estava ativado antes da limpeza e não foi enviado a `pm disable-user`.
Depois da reinicialização ele estava desativado, com `lastDisabledCaller: com.mediatek.tv.service`
em `dumpsys package com.cltv.fast`. Essa foi uma ação do próprio firmware, separada dos lotes de limpeza.
O TalkBack já estava desativado antes da limpeza.

## Launcher e comportamento ao ligar

O launcher (tela inicial) de referência 3.3, sem alterações, compilou e instalou com sucesso. O launcher
original só foi desativado por meio de `launcher/build-and-install.ps1`, depois que a nova tela Início iniciou. A
Home resolvida e a activity em foco foram verificadas, inclusive depois da reinicialização. O Aurora foi
aplicado por `tools/theme.ps1`, com uma cópia local da configuração dele; as cópias pessoais do dock e do
papel de parede não são compartilhadas aqui.

Sem um assistente, o firmware abre `com.mediatek.wwtv.tvcenter` na inicialização e restaura a última fonte,
mesmo quando o launcher de referência é a Home. O `HomeKeyService` com estas opções existentes abre a tela Início
uma vez depois de ligar:

```json
{
  "live_tv_package": "com.mediatek.wwtv.tvcenter",
  "power_on_home": false,
  "power_on_home_always": true,
  "key_filter": false,
  "consume_volume_keys": false
}
```

Ative o assistente com `-HomeKeyService` em `launcher/build-and-install.ps1`
(`HOME_KEY_SERVICE=1` no equivalente em shell) e mescle as opções no tema local antes de aplicá-lo. Nenhuma
mudança no código-fonte do launcher é necessária.

Não combine `power_on_home: true` com `key_filter: false` aqui. O primeiro continua redirecionando a TV ao
vivo durante a janela de inicialização/tela ligada dele; o evento de tecla que normalmente o desarma não
chega ao assistente quando a filtragem está desligada. Nesta unidade, uma fonte selecionada pouco depois de
ligar abriu o player de TV e foi mandada de volta para a Início. Passou a funcionar depois que a janela
expirou. A opção de disparo único acima evita manter esse redirecionamento da TV ao vivo armado.

Depois da mudança, a tela inicial veio para a frente após a reinicialização sem uma tecla Início injetada.
Uma verificação com dormir/despertar injetado também abriu a tela Início, e depois selecionou HDMI 3 no menu Fontes
do topo cerca de oito segundos depois de despertar. O player de TV e a sessão de entrada HW6 dele
continuaram ativos depois de mais seis segundos, dentro da antiga janela de tela ligada.

## HDMI e o seletor de fontes

Os IDs de entrada nesta unidade mapeiam assim:

| Porta | ID de entrada de TV |
|---|---|
| HDMI 1 | `com.mediatek.tvinput/.hdmi.HDMIInputService/HW4` |
| HDMI 2 | `com.mediatek.tvinput/.hdmi.HDMIInputService/HW5` |
| HDMI 3 | `com.mediatek.tvinput/.hdmi.HDMIInputService/HW6` |

Um bloco do dock usando `launch_actions` com
`com.mediatek.wwtv.tvcenter=input:com.mediatek.tvinput/.hdmi.HDMIInputService/HW6`
selecionou o HDMI 3, confirmado pela sessão de entrada ativa. As capturas de tela de HDMI saem vazias neste
firmware, então uma captura vazia não é evidência de que a entrada falhou.

## Limites do teste

A navegação pelo dock/grade/barra superior, a troca da tela Início e o comportamento de dormir/despertar injetado
foram verificados na TV.
O proprietário também confirmou a imagem do console, a reprodução de vídeo em streaming, a transmissão
(casting) pelo celular, a abertura do Steam Link, os controles físicos Início/Configurações/Fonte e o volume
mantido pressionado. Isso não estabelece compatibilidade com todo app de streaming nem com streaming do PC.
As autorizações de depuração foram revogadas e a depuração foi desligada no final.
Depois que o proprietário reiniciou a TV, a porta 5555 recusou explicitamente conexões tanto pelo IPv4 da
Ethernet quanto pelo endereço IPv6 link-local usado na configuração.
Não foram feitos varredura de antena/cabo, restauração completa nem teste de vários dias. Esta nota não
valida todos os pacotes de `debloat.txt` para a unidade OK.

## Também testado: Changhong AI PONT (ikebukuro / RTO2.250804.001)

Observações de 2026-11-07 em um aparelho Changhong que informa o modelo `AI PONT`, dispositivo `ikebukuro`,
firmware `RTO2.250804.001` (Android TV 11 / API 30):

| Campo | Valor observado |
|---|---|
| Android / API | 11 / 30 |
| Modelo / Dispositivo | `AI PONT` / `ikebukuro` |
| Firmware | `RTO2.250804.001` |
| Home original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo | `com.mediatek.wwtv.tvcenter` |

### Limpeza aplicada
Os 15 pacotes abaixo foram desativados nessa unidade, em lotes, com um backup completo de pacotes e
configurações salvo antes. Quatorze são linhas da lista desta pasta; `com.homwee.howtocast` está nesse
aparelho e em nenhuma lista daqui:
- Telemetria e bloat: `tv.anoki.acr.controller`, `com.homwee.aipont`, `com.google.android.tvrecommendations`, `android.autoinstalls.config.homwee`
- Serviços do fabricante: `com.homwee.store`, `com.homwee.help`, `com.homwee.howtocast`
- Pré-instalados sem uso: `com.google.android.feedback`, `com.google.android.play.games`, `com.google.android.youtube.tvmusic`, `com.google.android.videos`, `com.google.android.syncadapters.calendar`, `com.homwee.multiscreenshare`, `com.homwee.mmp.screenshare`, `com.google.android.backdrop`

Todos os 15 pacotes continuaram desativados depois de uma reinicialização a frio.
