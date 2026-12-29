> Tradução para o português do Brasil de [docs/devices/tcl-beyondtv-ap08.md](../../devices/tcl-beyondtv-ap08.md). Em caso de divergência, prevalece a página em inglês.

# TCL BeyondTV AP08: relato de configuração inicial

Verificado em uma TV real em uma sessão em 2026-10-21, incluindo uma reinicialização e checagens do dono com o controle físico e casting pelo telefone. Isto **não é uma lista de debloat testada por vários dias**. As mudanças de pacotes abaixo registram as escolhas deste dono, não uma lista para aplicar sem mudanças. O modelo de varejo não foi determinado naquela unidade; a [segunda unidade](#segunda-unidade-iffalcon-43k61-índia-v656) é um iFFALCON 43K61 vendido na Índia.

## Identificadores do aparelho

| Campo | Valor observado |
|---|---|
| Modelo / device / produto | `BeyondTV` |
| Placa | `RTD2851` |
| Android / API | Android TV 9 / 28 |
| Exibição da build | `PPR1.180610.011 release-keys` |
| Build incremental | `AP08` |
| Patch de segurança | `2021-01-05` |
| Memória informada | `2097152 kB` |

Isto complementa o [exemplo BeyondTV](../../../examples/tcl-beyondtv/debloat.txt). Não confunda o AP08 com o [exemplo RT2851 AP06](../../../examples/tcl-beyondtv-rt2851/debloat.txt), que tem um patch de segurança diferente. O teste usou um launcher compilado localmente que informava versão 2.5 / versionCode 6; ele não valida todas as revisões upstream posteriores.

## Configuração do launcher e das entradas

A configuração local do launcher usou estes valores em `launcher/app/src/main/res/values/config.xml`; os padrões compartilhados não precisam mudar:

```xml
<string-array name="dock_apps">
    <item>com.google.android.youtube.tv</item>
    <item>com.netflix.ninja</item>
    <item>com.amazon.amazonvideo.livingroom</item>
    <item>com.android.vending</item>
</string-array>
<string-array name="hidden_apps">
    <item>com.tcl.tv</item>
</string-array>
<string name="live_tv_package" translatable="false">com.tcl.tv</string>
```

Substitua as entradas de recurso correspondentes em vez de adicionar nomes duplicados. Mantenha `com.tcl.tv` e `com.tcl.tvinput` ativados: esconder o bloco da TV é só uma escolha de apresentação do launcher. Os serviços de entrada nesta unidade eram `com.tcl.tvinput/.TDTVInputService` e `com.tcl.tvinput/.passthroughinput.TvPassThroughService`.

A activity HOME original era `com.google.android.tvlauncher/.MainActivity`. O substituto foi instalado e aberto antes de desativar a HOME original, depois definido como HOME e verificado com a tecla Home. `com.gathin.tvhome/.MainActivity` era a activity retomada, inclusive após reiniciar. O `com.google.android.tungsten.setupwraith` estava instalado, mas não anunciava HOME nesta unidade e continuou ativado. As activities de personalização de teclas da TCL e a HOME de reserva das Configurações do Android também continuaram ativadas. Não foi necessário nenhum assistente de acessibilidade nem remapeamento de scancode do controle.

## Mudanças observadas nesta sessão

Todas as mudanças usaram desativação reversível de pacotes para o usuário 0, sem desinstalar. Havia 19 pacotes desativados antes da sessão e 30 depois. Estes onze acréscimos continuaram desativados após reiniciar, sem mudanças inesperadas no conjunto de pacotes desativados:

| Pacote | Escolha da sessão / restrição |
|---|---|
| `com.tcl.bi` | Analytics da TCL |
| `com.google.android.feedback` | Envio de feedback |
| `com.google.android.tv.bugreportsender` | Envio de relatórios de bug da TV |
| `com.tcl.tv.tclhome_passive` | Promoção passiva do TCL Home |
| `com.tcl.esticker` | Adesivos de loja |
| `com.google.android.tvrecommendations` | Recomendações da tela inicial original |
| `com.google.android.leanbacklauncher.recommendations` | Recomendações da tela inicial original |
| `com.google.android.tvlauncher` | Somente depois que a HOME substituta estava instalada e funcionando |
| `com.tcl.tvweishi` | Limpador; desativado após a instalação porque também expõe um serviço instalador |
| `com.tcl.appmarket2` | Loja duplicada; desativada após a instalação porque também expõe um serviço instalador |
| `com.tcl.versionUpdateApp` | Atualizador de firmware da TV, desativado a pedido explícito do dono; não é uma recomendação padrão |

O atualizador de firmware do controle continuou ativado. Nenhum pacote recém-desativado precisou ser reativado durante esta sessão; o comportamento a longo prazo é desconhecido. Registre os estados originais dos pacotes antes de fazer mudanças e restaure esses estados ao desfazê-las. Reative a HOME original antes de remover um launcher substituto.

YouTube, Netflix, Prime Video, Play Store, ZEE5, Google Play Movies & TV, YouTube Music e TCL Channel continuaram ativados. Chromecast, assistente de voz, Miracast e T-Cast continuaram ativados. Em particular, este dono **não** aplicou as desativações de Play Movies nem de YouTube Music do exemplo existente.

Pacotes ambíguos ou relacionados a entradas foram mantidos, incluindo `com.tcl.partnercustomizer` (activities da tecla T), `com.tcl.messagebox`, `com.tcl.usercenter`, `com.tcl.showmode`, `com.tcl.framework.custom` e `com.tcl.keycustomfunctionservice`. Este relato não permite nenhuma conclusão sobre a remoção segura deles.

## Verificação e limitações

- O menu Inputs mostrava HDMI 1, HDMI 2, AV e Live TV. Selecionar HDMI 1 abriu `com.tcl.tv/.TVActivity` e a tela de sem sinal dela; Home voltou ao launcher. **Imagem/áudio HDMI com uma fonte conectada e a recepção do sintonizador não foram testados.**
- O dono confirmou que todos os botões físicos do controle presentes funcionaram após reiniciar, cobrindo Home, Input/Source, Settings, volume, voz/microfone e os atalhos de app disponíveis que foram pedidos. É uma checagem do dono, não um rastreamento exaustivo de eventos do controle.
- A pedido do dono, o DNS privado do Android foi definido no modo hostname com `dns.adguard-dns.com`. A validação de conectividade passou e o dono confirmou vídeo e som em um teste de reprodução de streaming. Isso não estabelece reprodução em todos os apps mantidos nem bloqueia anúncios do YouTube. Restaure as configurações anteriores de DNS privado para desfazer.
- O dono confirmou que a TV aparecia para casting pelo telefone e reproduziu vídeo com som após reiniciar. Miracast e T-Cast foram preservados, mas não exercitados separadamente.
- O buffer de falhas pós-reinicialização estava vazio na inspeção. Ciclos de espera, uso prolongado, atualizações de firmware e o funcionamento de todos os apps não foram testados.
- Por fim, o dono revogou as autorizações de depuração USB, desligou a depuração e reiniciou. Uma tentativa de conexão TCP à porta 5555 retornou **conexão recusada**. A depuração pela rede não foi deixada ativada.

## Segunda unidade: iFFALCON 43K61 (Índia), V656

Uma sessão em 2026-11-10, com uma captura de tela após cada rodada de mudanças e duas reinicializações (após
as rodadas de pacotes e após o launcher); não é uma lista de vários dias. iFFALCON é a submarca da TCL, e o
K61 (43, 50 e 55 polegadas) é vendido como Android TV na Índia.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | iFFALCON 43K61 |
| Modelo / device / produto | `BeyondTV` |
| Placa | `RTD2851` (`ro.board.platform` `rtd285o`) |
| Android / API | Android TV 9 / 28 |
| Software | `V8-R851T02-LF1V656`, nome de versão `AP08` |
| Tipo de cliente | `TCL-AP-RT2851-S1` |
| Patch de segurança | `2021-01-05` |
| Memória informada | `2097152 kB` |
| Rede | Ethernet |

### Firmware e atualização de serviços da TCL

- A atualização de sistema da TCL não informou firmware mais novo para este tipo de cliente. A primeira
  verificação após uma inicialização disse que não havia rede, embora o Android tivesse validado o link
  Ethernet; `com.tcl.versionUpdateApp` tinha travado e reiniciado durante a inicialização. Uma segunda
  verificação alguns minutos depois respondeu normalmente.
- O mesmo atualizador também roda uma **atualização de serviços** separada (`AppUpdateService`) que substitui
  os apps da própria TCL. Neste dia ele instalou `com.tcl.usercenter` 4.0.2.1 e
  `com.tcl.waterfall.overseas` 7.5.1.11, e uma atualização descrita como "Optimize the upgrade process for
  TTVS" foi oferecida de novo após reiniciar. Esta build não tem pacote `com.tcl.ttvs` (o próprio código da
  TCL registra `NameNotFoundException` para ele); as classes TTVS rodam dentro do `com.tcl.bi`.
- `com.tcl.versionUpdateApp` foi desativado a pedido deste dono, depois da verificação de firmware acima. Não
  é uma recomendação: mantenha-o para as atualizações de firmware.

### Pacotes

Desativados um de cada vez, em três rodadas com uma captura de tela após cada uma, e mantidos após reiniciar:
`com.tcl.bi`, `com.google.android.feedback`, `com.google.android.tv.bugreportsender`,
`com.tcl.tv.tclhome_passive`, `com.tcl.esticker`, `com.google.android.tvrecommendations`,
`com.google.android.leanbacklauncher.recommendations`, `com.tcl.waterfall.overseas`,
`com.tcl.partnercustomizer`, `com.tcl.messagebox`, `com.tcl.smartalexa`, `com.google.android.partnersetup`,
`com.google.android.onetimeinitializer`, `com.tcl.useragreement`, `com.tcl.android.webview` (o Google WebView
é o provedor ativo), `com.tcl.miracast`, `com.tcl.MultiScreenInteraction_TV` e `com.tcl.versionUpdateApp`.
Depois da transferência para o launcher abaixo: `com.google.android.tvlauncher`, `com.tcl.tvweishi` e
`com.tcl.appmarket2`.

- `com.tcl.notereminder` e `com.tcl.usercenter` foram ativados de novo pela primeira reinicialização, como na
  segunda unidade RT2851 AP06 (`com.tcl.appstatecontroller`). Os dois ficam ociosos e foram deixados
  ativados; o `appstatecontroller` não foi tocado.
- Voz (`katniss`, `com.tcl.assistant`, `com.tcl.micmanager`) e `com.google.android.tv.remote.service` foram
  mantidos. Chromecast, a proteção de tela de fotos e o TalkBack já tinham sido desligados pelo dono pelos
  menus da própria TV.
- O HDMI passa pelo `com.tcl.tvinput`; não há um `com.tcl.tvpassthrough` separado nesta build, como na
  primeira unidade.

### Home original e o launcher

- A tela Início original (`com.google.android.tvlauncher` 7.7.15) mostra fileiras vindas do servidor no topo
  ("Presented by …", "Top-selling movies", "Trending on Google"). Settings > Home screen > Customize channels
  não as desliga, e desativar `tvrecommendations` e `partnercustomizer` não as removeu.
- Um `launcher/` sem modificações compilado com `tools/docker-build.sh` (sem JDK local), com apenas
  `live_tv_package` e `hidden_apps` definidos como `com.tcl.tv` no `config.xml`, foi iniciado com
  `am start -W` antes de o launcher original ser desativado, depois assumiu a tela Início com
  `cmd package set-home-activity`. Os outros únicos candidatos a HOME eram
  `com.tcl.keycustomfunctionservice/.FallbackHome` e `com.android.tv.settings/.system.FallbackHome`.
- Após reiniciar, o launcher estava na frente e `getprop sys.enable_key` era `true`: as setas e o OK
  travados vistos na build V237 ([tcl-beyondtv-rt2851.md](tcl-beyondtv-rt2851.md)) não ocorreram.
- Atualizações da Play Store para `com.google.android.tungsten.setupwraith` (1.0.993403918) e
  `com.google.android.tv.remote.service` (7.00.999235495), instaladas com o launcher original já desativado,
  não adicionaram nenhum candidato a HOME.
- O dono verificou no controle físico, após reiniciar: Home de dentro de um app, Voltar, as setas e OK,
  Source/Input com um aparelho HDMI, Power, o botão do microfone e os botões de apps.

### Não verificado

Recepção do sintonizador, espera por vários dias, uma instalação de firmware e uma restauração completa.

Depois, as Opções do desenvolvedor foram desligadas; `tools/adb-closed.py` informou a porta 5555 fechada.

Dumps privados do aparelho, endereços de rede, nomes de Wi-Fi, capturas de tela com identificadores de rede, chaves de assinatura e ferramentas de build baixadas estão propositalmente ausentes deste relato.
