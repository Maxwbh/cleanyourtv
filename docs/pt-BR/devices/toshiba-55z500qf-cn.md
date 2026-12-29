> Tradução para o português do Brasil de [docs/devices/toshiba-55z500qf-cn.md](../../devices/toshiba-55z500qf-cn.md). Em caso de divergência, prevalece a página em inglês.

# Toshiba 55Z500QF (China, firmware Hisense): notas do aparelho

Este é um relato do aparelho feito pelo dono, não uma lista de debloat testada. Os pacotes
abaixo foram removidos com `pm uninstall --user 0` em setembro de 2026, não
desativados com `pm disable-user`; portanto, são registrados como histórico e **não**
são oferecidos como lista para o `tools/disable.sh`. Não repita as
desinstalações: este repositório apenas desativa, e nenhum deles foi testado desativado com
`pm disable-user` neste firmware. O launcher (tela inicial) de
referência não foi instalado neste aparelho.

Fontes: o registro de operações do dono, mantido desde 2026-09-01 (com uma
linha de base de diagnóstico salva antes de qualquer mudança), e a transcrição de uma
verificação ADB somente de leitura em 2026-10-22 (estados dos pacotes, propriedades, resolução do Início; nada
foi alterado). A saída de outubro sobrevive apenas como transcrição da
sessão: nenhum arquivo de saída bruta e nenhum status de saída por comando foram guardados.
As afirmações que se apoiam no registro do dono dizem isso.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Toshiba `55Z500QF` (China) |
| Modelo Android / device | `Toshiba_TV` / `T963D4` |
| Android / API | `11` / `30` |
| Fingerprint | `Toshiba/Toshiba_TV/T963D4:11/RD2A.211001.002/07.02.70.202503211952:user/release-keys` |
| Plataforma | `ro.board.platform=t5m`, `ro.hardware=amlogic` |
| ABIs de aplicativo | `armeabi-v7a,armeabi` (sem 64 bits) |
| RAM | 2,9 GB (`MemTotal: 2978936 kB`) |
| Interface | 1920×1080 a 320 dpi em um painel 3840×2160 |
| Serviços do Google | nenhum (sem GMS, sem Play Store) |

O negócio de TVs da Toshiba na China é operado pela Hisense, e este é um firmware
Hisense: pacotes `com.hisense.*` e `com.jamdeo.*` por toda parte, o launcher
original é o JuUI `com.jamdeo.tv.vod`, e o gancho de boot registra logs como
`HisenseStartManagerUtil`. Ele compartilha esse namespace com
[`vidda-mt9653`](../../../examples/vidda-mt9653/debloat.txt), mas o SoC
(Amlogic `t5m` contra MediaTek) e o build (`RD2A.211001.002`,
`07.02.70` contra `RP1A.200720.011`, `02.02.70.01`) são diferentes, então as
escolhas daquela lista não estão estabelecidas para este aparelho.

## Obtendo o ADB

O menu de configurações não tem entrada de Opções do desenvolvedor. O `com.android.settings` está
desativado tanto na linha de base anterior às mudanças do dono quanto na transcrição de
outubro; não se sabe quando nem por que foi desativado.

O caminho é iniciar a tela de Opções do desenvolvedor diretamente. Estes são os
alvos, na ordem em que o programa auxiliar do dono os tentou:

1. a ação de intent `android.settings.APPLICATION_DEVELOPMENT_SETTINGS`
2. a activity `com.android.tv.settings/.system.development.DevelopmentActivity`
3. a activity `com.android.settings/.Settings$DevelopmentSettingsActivity`

Qualquer aplicativo capaz de iniciar uma activity ou uma ação de intent, como um lançador público de
activities instalado por um pen drive, deve chegar às mesmas telas.
Neste aparelho, só o auxiliar do próprio dono foi usado: um pequeno APK compilado localmente
(não publicado), instalado por um pen drive, depois do qual a depuração foi
ligada na tela que ele abriu. Qual dos três alvos respondeu não foi
registrado.

O ADB de rede responde na TCP 5555. A saída transcrita informa
`ro.adb.secure=1`, e em 2026-10-22 um computador com uma chave adb nova ficou
`unauthorized` até o aviso "Allow USB debugging?" ser aceito na
TV.

## Início

- O Início original `com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity`
  declara `priority=50`. O `cmd package set-home-activity` grava um registro
  preferido (visível em `dumpsys package preferred-xml`), mas a resolução ainda
  escolhe o Início original (registro do dono). Desativar o pacote inteiro
  (`pm disable-user --user 0 com.jamdeo.tv.vod`) passou o Início adiante; o
  registro do dono diz que ele continua desativado entre reinicializações, e a
  saída transcrita ainda o lista como desativado.
- Um launcher de terceiros (Couchy, `com.conreo.couchytv`) instalado por
  `adb install` é dono do Início com o original desativado; segundo o registro do
  dono, a tecla Início e a saída de um aplicativo voltam para ele. A saída
  transcrita resolve o Início para ele. O launcher de referência não foi testado.
- O `com.meetingroom` (a tela inicial comercial da Hisense: seletor HDMI e transmissão) é
  a primeira tela depois do boot no registro do dono, e um toque em Início a
  deixa. O dono o desativou uma vez e o desinstalou para o usuário 0 uma vez;
  em ambas as vezes ele estava de volta depois da reinicialização seguinte. Nenhum dos métodos se manteve, e nenhum
  método persistente foi encontrado. Não foi estabelecido por que ele ocupa a primeira tela.
  A lista `vidda-mt9653` desativa esse pacote; neste aparelho, isso
  não sobreviveu a uma reinicialização.
- As Configurações continuam acessíveis por
  `com.android.tv.settings/com.hisense.systemsettings.MainActivity`.

## Fonte no boot

Segundo o registro do dono, um gancho de boot do fabricante (`HisenseStartManagerUtil` no
log de boot) trazia a TV ao vivo (`com.jamdeo.tv.livetv`) para a frente no boot.
Mudar 设置 → 通用 → 开关机设置 → 开机信号源 de 上次信号源 (última fonte) para
主页 (início) acabou com isso; o registro anota o valor `start up source`
registrado no log mudando de `2562` para `2304`. Gravar `persist.str.use_boot_app=1`
com as configurações de sistema `startupUrl` / `strStartupUrl` não teve efeito e
foi revertido.

## Pacotes removidos (histórico, não uma lista)

Removidos para o usuário 0 com `pm uninstall --user 0`. No registro do dono, todos
continuam removidos depois de uma reinicialização, sem travamentos. A saída
transcrita de 2026-10-22 informa todos os 23 como instalados no sistema, mas não para o
usuário 0, com 7 dias de atividade ininterrupta; esse é um único momento no tempo. O dono não
viu nenhum voltar. Cada um pode ser restaurado com
`cmd package install-existing --user 0 <package>`.

| Pacote | Grupo | O que se abriu mão neste aparelho |
|---|---|---|
| `com.hisense.hitv.das` | telemetria | nada observado |
| `com.hisense.platformreport` | telemetria | nada observado |
| `com.hisense.logupload` | telemetria | nada observado |
| `com.hisense.service.ad` | anúncios | nada observado |
| `com.hisense.service.message` | push do fabricante | nada observado |
| `com.hisense.demonstrate` | demonstração de loja | nada observado |
| `com.hisense.hotelmenu` | modo hotel | nada observado |
| `com.hisense.electronictutorial` | manual eletrônico | o manual eletrônico |
| `com.aispeech.dui.dds.tvassistant` | assistente de voz | assistente de voz; quanto da voz ainda funciona não foi testado |
| `com.hisense.msvoicetome` | assistente de voz | como acima |
| `com.hisense.tv.aivirtualassistant` | assistente de voz | como acima |
| `com.hispeech.ai.area` | assistente de voz | como acima |
| `com.intelligent.speech` | assistente de voz | como acima |
| `com.keylab.speech.core.vidaa` | núcleo de voz | como acima; as notas de `vidda-mt9653` o mantêm ativado |
| `com.keylab.speech.view.vidaa` | interface de voz | como acima |
| `com.speech.enchatroom` | assistente de voz | como acima |
| `com.vt.toshibaassistant` | assistente de voz | como acima |
| `com.vt.mic.service` | microfone | microfone do controle presumivelmente perdido; não testado |
| `com.jamdeo.updateservice` | OTA | atualizações de firmware por esse serviço; se o caminho de atualização por USB ainda funciona não foi testado |
| `com.kookong.tvplus` | listado entre as pilhas de transmissão em `vidda-mt9653` | impacto na transmissão não testado |
| `com.hisense.playerupdate` | não examinado | nada observado |
| `com.hisense.singlelisten` | não examinado | nada observado |
| `com.hisense.smartimages` | não examinado | nada observado |

O `com.hisense.business.ad` (o host de SDKs de anúncios e compras que a lista da Vidda
desativa) é um **aplicativo de usuário** neste aparelho, sem cópia em `/system`. Ele foi
removido por completo, então o `install-existing` não consegue trazê-lo de volta; só
reinstalar o APK traria. Confira `pm list packages -3` antes de remover
qualquer coisa que pareça pré-instalada: alguns aplicativos instalados pela loja neste aparelho
parecem pré-carregados do fabricante.

## Outros comportamentos do firmware

- Segundo o registro do dono, `settings get global favorite_black_list` contém uma
  lista de 60 entradas de pacotes de aplicativos que o firmware trata como bloqueados (em sua maioria
  aplicativos de IPTV).
- A TV ao vivo, o HDMI e o painel de fontes foram deixados como estavam; nenhum pacote do
  conjunto "Do NOT disable" de `vidda-mt9653` além dos listados acima foi
  tocado.

## Escopo da validação

- Verificado: a troca do Início e a tecla Início com um launcher de terceiros,
  Configurações acessíveis, reinicializações com as remoções em vigor (registro do dono);
  estados dos pacotes e resolução do Início em 2026-10-22 (somente leitura, apenas
  transcrição).
- Não verificado: o launcher de referência, `pm disable-user` nos 23 pacotes
  acima, voz e microfone, transmissão, OTA, CEC, comportamento de espera/despertar e
  a restauração do estado original de ponta a ponta.

Este relato omite endereços de rede, números de série, dados de contas, preferências
de aplicativos instalados e dumps brutos.
