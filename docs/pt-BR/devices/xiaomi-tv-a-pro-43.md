> Tradução para o português do Brasil de [docs/devices/xiaomi-tv-a-pro-43.md](../../devices/xiaomi-tv-a-pro-43.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi TV A Pro 43 polegadas (`MiTV-MZTU0` / `river`): relato original e auditoria independente de 2026

Xiaomi TV A Pro de 43 polegadas relatada por quem é dono. O Android informa o mesmo modelo `MiTV-MZTU0` e o
mesmo codinome `river` do perfil de 75 polegadas de 2026 já existente ([examples/xiaomi-tv-a-pro-2026](../../../examples/xiaomi-tv-a-pro-2026/debloat.txt)), mas esta unidade tem um build de firmware diferente. Este é
um relato inicial de compatibilidade, não uma lista de debloat usada por vários dias.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Xiaomi TV A Pro 43 polegadas (relatado por quem é dono) |
| Modelo do sistema / codinome | `MiTV-MZTU0` / `river` |
| Plataforma da placa | `merak` |
| Sistema | Google TV sobre Android 14 (SDK 34) |
| Firmware | `UKN1.240806.017.V816.0.26.6.2.6.URTMIXM` |
| Launcher original | `com.google.android.apps.tv.launcherx` |
| App de TV ao vivo | `com.mitv.livetv` |

## Relato original (#1285 / #1401)

As observações desta seção e a lista de pacotes abaixo vêm do
[relato original](https://github.com/Gathin23/cleanyourtv/issues/1285) de `doriel1243`, incorporado na
[PR #1401](https://github.com/Gathin23/cleanyourtv/pull/1401). Aquele relato não estabeleceu o ano do modelo de
varejo.

### Assistente de configuração e Home

O CleanYourTV Setup deixou a tela inicial original em paz e informou que o assistente de configuração era dono
da rede Wi-Fi salva. Quem é dono já tinha esquecido o Wi-Fi e conectado a Ethernet, mas o aviso continuou.
A inspeção por ADB mostrou `com.google.android.tungsten.setupwraith` como dono da configuração Wi-Fi. Depois
de confirmar a Ethernet como a rede padrão ativa, o assistente de configuração foi desativado; o script de
compilação e instalação do launcher instalou e abriu o CleanYourTV, tornou-o o Início e só então desativou o
launcher original. Depois de um reinício, o Início ainda resolvia para `com.gathin.tvhome/.MainActivity`.

Não desative o assistente de configuração enquanto a TV ainda depende da rede Wi-Fi salva por ele. Confirme
antes que a Ethernet (ou outra rede que não pertença ao assistente) está ativa. Desativá-lo também pode fazer a
transmissão pelo celular parar depois de um reinício, já que o receptor do Cast lê as credenciais do
setupwraith.

### Estado dos pacotes observado

Este subconjunto foi adaptado do perfil `river` de 75 polegadas. Dez entradas já estavam desativadas antes
desta sessão; `com.google.android.tungsten.setupwraith` foi o único pacote desta lista desativado nela. O
launcher original foi desativado separadamente pelo `build-and-install`, depois que o Início substituto abriu
com sucesso.

```text
# Xiaomi and Google telemetry
com.miui.tv.analytics
com.xiaomi.statistic
com.xiaomi.tvqs.overseas.y24
com.google.android.feedback

# PatchWall and sponsored/content rows
com.mitv.tvhome.atv
com.mitv.tvhome.michannel
com.mitv.tvhome.oemtab
com.xm.webcontent
android.autoinstalls.config.google.gtvpai
com.xiaomi.mitv.tvmanager

# Newly disabled for Home handover
com.google.android.tungsten.setupwraith
```

Apps de streaming, busca por voz, Chromecast/transmissão e atualizações de firmware foram mantidos ativados a
pedido de quem é dono. SmartTube e TV Bro foram fixados na dock do launcher. O estado dos pacotes e o launcher
foram conferidos em uma sessão e depois de um reinício; use este relato como provisório até que quem é dono
tenha convivido com a configuração por vários dias.

## Unidade independente de 43 polegadas de 2026, relatada por quem é dono (31 de outubro de 2026)

Esta é uma unidade separada da do relato original acima. Quem é dono a identifica como **Xiaomi TV A Pro
43 2026**. A Xiaomi tem uma [página de produto indonésia para esse modelo de varejo](https://www.mi.co.id/id/product/xiaomi-tv-a-pro-43-2026/specs/),
mas o SKU da etiqueta traseira desta unidade, o registro de compra e a variante de mercado não foram
verificados de forma independente. O modelo Android sozinho não estabelece o ano de varejo nem o tamanho da
tela.

| Campo | Valor observado na unidade independente |
|---|---|
| Modelo Android / device / placa | `MiTV-MZTU0` / `river` / `river` |
| Plataforma da placa / hardware de boot | `merak` / `mt5896` |
| Android / SDK | 14 / 34 |
| Build | `UKN1.240806.017.V816.0.26.6.2.6.URTMIXM` |
| Patch de segurança | 5 de maio de 2026 |
| Kernel | `5.15.192-android14-11-ga8e52546df5f-dirty`, build datado de 2 de julho de 2026 |
| Memória informada pelo kernel | `MemTotal: 1827500 kB` |
| Estado da tela, observado e não alterado para este relato | Físico 3840x2160; substituição já existente 1920x1080; densidade 320 |
| Home resolvido | `com.gathin.tvhome/.MainActivity` |

O [relato da segunda unidade, de 55 polegadas](https://github.com/Gathin23/cleanyourtv/pull/1971) tem a mesma
string de build completa, enquanto o relato de 75 polegadas na [issue #90](https://github.com/Gathin23/cleanyourtv/issues/90)
tem `V816.0.25.3.10`. Identificadores ou firmware em comum não provam que painéis, sintonizadores,
comportamento do controle, tratamento do Início ou middleware sejam intercambiáveis. Nenhum hardware de 55 ou 75
polegadas estava disponível para uma comparação direta. Não aplique a lista completa deles às cegas nesta
unidade de 43 polegadas.

### Estado e limitações da verificação

O backup anterior às mudanças registrou quatro pacotes desativados: `com.iwedia.tvinput`,
`com.mediatek.dtv.tvinput.atsctuner`, `com.mediatek.dtv.tvinput.isdbtuner` e
`com.xiaomi.floatingframe`. Em 31 de outubro os três primeiros continuavam desativados. O floatingframe estava
ausente tanto do inventário de instalados quanto do de desativados; isso não prova que ele foi reativado. O
estado de instalação dele por usuário e a causa dessa diferença continuam não verificados.

Outros catorze pacotes foram desativados durante a personalização desta unidade: os quatro pacotes de
telemetria, os cinco pacotes de PatchWall/conteúdo (incluindo `com.mitv.tvhome.mitvplus`), o TV Manager, o
Play Games, o Mi Music, o setupwraith e o launcherx. O estado foi conferido de novo depois de um reinício em 30
de outubro e por uma auditoria somente leitura em 31 de outubro. Isto não é uma afirmação de validação de
vários dias de cada função, e nenhuma nova lista ativa de debloat é acrescentada aqui.

Diferente do exemplo de 75 polegadas, os três pacotes de atualização de firmware continuam ativados, assim como
o Prime Video, o YouTube Music, `android.autoinstalls.config.google.gtvpai` e
`com.google.android.apps.mediashell`. Um pacote ativado não é prova de que o recurso funciona: instalação OTA,
HDMI, recepção do sintonizador, Ethernet e mídia USB não foram validadas funcionalmente nesta unidade.
Quem é dono confirmou que o AirPlay funciona. O Samsung Smart View e o `Win + K` do Windows inicialmente não
encontraram a TV; depois de abrir o app receptor Miracast integrado na TV, os dois a descobriram e conectaram
com sucesso. Quem é dono testou separadamente o Google Cast pelo Chrome depois de voltar a TV para o Home: a TV
foi descoberta e imagem e som funcionaram. AirPlay, Miracast e Google Cast são registrados como testes
separados, não inferidos do fato de os pacotes estarem ativados.

Quem é dono esqueceu e reconectou o Wi-Fi pelas Configurações da TV antes de o setupwraith ser desativado. O
Wi-Fi e o ADB continuaram disponíveis depois do reinício testado. O setupwraith e o launcherx estão ambos
desativados no momento; o Início substituto foi resolvido e observado depois do reinício. Este relato não
reproduz de propósito o loop de falhas original nem afirma diagnosticar um comportamento idêntico de firmware
entre tamanhos.

O botão físico YouTube precisou do `InputKeyService` do launcher depois que o launcherx foi desativado.
Quem é dono confirmou que o YouTube abriu, mas manter um botão de volume pressionado passou a dar um passo por
toque enquanto o assistente estava ativo; quem é dono escolheu manter o mapeamento do YouTube. Depois do último
reinício o assistente estava vinculado, e quem é dono confirmou que o botão físico YouTube funcionou.

## Outra unidade no mesmo firmware (novembro de 2026)

Uma terceira unidade, mesmo modelo `MiTV-MZTU0` / `river` e mesmo build `V816.0.26.6.2.6.URTMIXM`, com
1,8 GB de RAM. Ela foi limpa em 2 de novembro de 2026 com o `PROMPT.md`. Tudo abaixo foi conferido após
reinícios. Isto não é uma afirmação de validação de vários dias de cada função, e nenhuma lista nova é
acrescentada aqui.

Sete lotes desativaram 31 pacotes, mais o launcherx depois que o novo launcher virou o Home: telemetria e
feedback, PatchWall e canais Mi, apps Xiaomi e Google não usados, Privacy Sandbox, setupwraith,
`com.google.android.apps.tv.dreamx` e `com.mediatek.calman`. O Calman Ready é o serviço de calibração de imagem
a partir de um PC; nada mais sentiu falta dele aqui. Os três atualizadores de firmware, a TV ao vivo e os
sintonizadores, o AirPlay, o Assistente, o microfone do controle, o Chromecast e a Play Store continuaram
ativados.

- **Assistente de configuração:** nesta unidade, `dumpsys wifi | grep -o 'cname=[^ ]*'` apontou
  `android.uid.system`, então o setupwraith foi desativado estando no Wi-Fi, e o Wi-Fi continuou funcionando. A
  verificação continua importante: o primeiro relato acima encontrou o setupwraith como dono. Com o setupwraith
  desligado, "Usage and diagnostics" (Uso e diagnóstico) em Configurações não abre mais.
- **Netflix:** depois de um reinício, 31 dos 32 pacotes listados continuavam desligados. O firmware tinha ligado
  o `com.netflix.ninja` de novo e redefinido os appops dele para permitido. Ele foi deixado ligado, mantido fora
  do Início e da biblioteca (`hidden_apps`, `library_excluded_apps`) e impedido de rodar em segundo plano, como o
  [TROUBLESHOOTING](../TROUBLESHOOTING.md) descreve: `cmd appops set com.netflix.ninja RUN_ANY_IN_BACKGROUND ignore`,
  o mesmo para `RUN_IN_BACKGROUND`, depois `cmd appops write-settings`. Um reinício confirmou que isso se
  manteve. `tools/restore.sh` não desfaz isso: volte os dois para `default` e grave as configurações de novo.
- **Um pendrive como memória interna:** esta unidade tinha um configurado como armazenamento adotável e parecia
  lenta antes da limpeza. Essa é a causa provável, não comprovada. A média de carga de 19 não é uma CPU ocupada:
  cerca de 20 threads de driver da MediaTek ficam esperando no kernel, e a CPU estava 94 % ociosa nessa leitura.
- **Armazenamento:** os apps do sistema ficam na parte somente leitura, então desativá-los não libera nada.
  Limpar dados de fala e reduzir caches levou o espaço livre em `/data` de 2,3 GB para 2,6 GB.
- **Papel de parede depois de um reinício:** o Início não mostrou papel de parede até o tema ser enviado de novo.
  O Início inicia antes de o armazenamento compartilhado ser montado, então o launcher não encontra arquivos de
  papel de parede naquele momento.
- **Redefinição de fábrica:** não testada. Por precaução, rode `tools/restore.sh` antes, citando também o
  launcherx, para que o assistente de configuração e o launcher original estejam ligados quando a redefinição
  começar.

## Os botões do controle e a tecla de volume mantida pressionada (novembro de 2026)

A unidade de 43 polegadas acima manteve o assistente e perdeu a rampa: um botão de volume mantido pressionado
dava um passo por toque, e quem é dono escolheu manter o mapeamento do YouTube. O modelo não está limitado a
essa troca. `volume_pauses_filter` (desligado por padrão) faz uma mudança de volume parar a filtragem dos
assistentes de teclas por quatro segundos, de modo que o primeiro toque anda um passo, um toque ou manter
pressionado dentro desses quatro segundos repete como de costume, e os botões voltam a responder quando a pausa
termina. Ele precisa de `key_filter` ligado, e
[`themes/README.md`](../themes/README.md) o documenta junto com as demais chaves de tema.

Uma pessoa dona de outro aparelho `MiTV-MZTU0` / `river` relatou o resultado na
[#3360](https://github.com/Gathin23/cleanyourtv/issues/3360) em 17 de novembro de 2026: Google TV 14, build
`UKN1.240806.017.V816.0.25.1.14.2.URTMIXM`, launcher compilado do main de 15 de novembro apenas com mudanças
locais de aparência, os dois assistentes vinculados (`INPUT_KEY_SERVICE=1 HOME_KEY_SERVICE=1`) e `key_filter`
ligado. Antes da mudança, uma tecla de Volume mantida pressionada andava um passo por toque. Com
`"volume_pauses_filter": true`, um toque seguido de manter pressionado dentro desses quatro segundos fez a rampa
como de costume no controle físico, e manter Volume - pressionado em uma lista do YouTube continuou rolando com
os assistentes ainda vinculados.

A troca não mudou: enquanto a pausa dura, os botões que os assistentes filtram não respondem, então a rampa e
esses botões se revezam no controle. Essa pessoa também registrou os keycodes deste modelo para `app_keys`:
YouTube é `KEYCODE_BUTTON_3`, o botão Input é `KEYCODE_TV_INPUT` (`KEYCODE_TV_INPUT:inputs` abre o menu de
Entradas do launcher no lugar do seletor de fontes da Xiaomi) e o botão Settings é `KEYCODE_SETTINGS` (176), que
o `HomeKeyService` já estava atendendo, não o `KEYCODE_NOTIFICATION` 83 que outros controles Xiaomi enviam.

O mecanismo, as outras alternativas e o custo de cada uma estão em
[A key helper is bound and a held remote button stopped repeating](../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir).

## Outra unidade no mesmo firmware, na Ethernet (25 de novembro de 2026)

Mesmo modelo `MiTV-MZTU0` / `river` e build `V816.0.26.6.2.6.URTMIXM`, 1,8 GB de RAM, ligada por cabo à própria
porta Ethernet, sem rede Wi-Fi salva. Foi limpa com o `PROMPT.md`: 29 pacotes, partindo da lista de 75
polegadas, mais o Privacy Sandbox, o modo de demonstração de loja `com.xiaomi.floatingframe` (ativado de fábrica
nesta unidade) e os apps de streaming que a casa não usa. Os três atualizadores de firmware, o Assistente, o
Chromecast, o AirPlay e o Miracast continuaram ativados. Conferido ao longo de dois reinícios no mesmo dia; isto
não é uma afirmação de validação de vários dias.

- **Assistente de configuração na Ethernet:** `tools/disable.sh` pula o setupwraith aqui, porque sem rede Wi-Fi
  salva o `dumpsys wifi` não aponta dono para verificar, e a mensagem dele pede `FORCE_SETUPWRAITH=1` quando a
  TV usa Ethernet. Era o caso, e isso foi aplicado com a concordância de quem é dono. A instalação feita antes
  disso parou com o Início resolvendo para a `.RecoveryActivity` do setupwraith e recolocou o launcherx, como
  projetado. Com o setupwraith desligado, o serviço de Cast continuou se anunciando e respondeu depois de cada
  reinício; uma sessão de transmissão em si não foi testada.
- **Papel de parede depois de um reinício, sem ADB:** como na terceira unidade, um reinício completo sobe o Início
  com as configurações do tema, mas sem papel de parede (o launcher guarda uma cópia do `config.json` no próprio
  armazenamento para iniciar antes de o armazenamento compartilhado ser montado, não as imagens). Apertar Home e
  esperar a próxima rotação não as trouxe de volta. Mudar um valor nas configurações do launcher traz, porque o
  Home se reconstrói quando as configurações mudam: mantenha OK pressionado na pílula Settings (Configurações),
  escolha as configurações do launcher, defina o Relógio como 24 horas e de volta para System (Sistema), depois
  aperte Voltar. Escolher o valor que já está selecionado não muda nada. Forçar parada em Configurações > Apps
  também reiniciaria o Início, mas desliga os assistentes de teclas. A espera pelo controle não é um reinício, e
  as imagens permanecem.
- **Os outros botões do controle:** Netflix é o keycode 193 (`KEYCODE_BUTTON_6`) e Prime Video 194
  (`KEYCODE_BUTTON_7`). Sem assistente de teclas, os dois vão para o `GlobalKey` do `mitv.service`
  (`ACTION_GLOBAL_BUTTON`), que abria a Netflix (ligada de novo após cada boot) e apenas registrava um erro para
  o Prime Video desativado. Com `INPUT_KEY_SERVICE=1`, as entradas `"193:<package>"` e `"194:<package>"` de
  `app_keys` pegaram os dois botões antes dele, conferido com o controle real. Vermelho é `KEYCODE_PROG_RED`, e
  `"KEYCODE_PROG_RED:com.android.tv.settings/com.xiaomi.gtv.settings.display.picture.MiPictureActivity"` abre o
  painel de imagem da Xiaomi (modo de imagem, luz de fundo, conforto visual) sobre o que estiver na tela, um
  controle de brilho em um toque; uma tecla colorida usada assim não chega mais ao teletexto da TV ao vivo. Com
  apenas o `InputKeyService` vinculado, o botão Settings (176) não fazia nada até `"176:settings"` ser
  adicionado, e o botão Input continuava abrindo o seletor de fontes da Xiaomi
  (`com.mitv.livetv/.input.SelectInputActivity`), já que não havia entrada `inputs`.
- **Lendo os keycodes:** `tools/tv.py 'getevent -lt'` não retornou nenhuma saída, incluindo os toques, antes do
  limite de leitura de 120 segundos do tv.py. Este build registra toques reais (não os injetados) como
  `WindowManager: interactive:true,keyCode:<n>,action:0`, então
  `tools/tv.py 'logcat -d | grep "WindowManager: interactive"'` logo depois dos toques deu os códigos acima. Mais
  tarde na mesma sessão, depois que o aparelho passou pela espera, essas linhas não apareceram mais.
- **Despertar pela rede:** os Modos de energia (Configurações > Sistema > Energia) estavam no nível mais alto,
  "Always connected" (Sempre conectado). Em espera, o sistema suspende (`System STR on ... wakeup_reason=cast`
  no log) e o controlador Ethernet o desperta com tráfego de rede. A integração Android TV Remote do Home
  Assistant ligou a TV a partir da espera. Enquanto ela dormia, 2 de 8 conexões TCP à porta remota 6466
  estouraram o tempo, então um primeiro "ligar" pode falhar onde um segundo funciona. Um pacote mágico
  Wake-on-LAN para o endereço MAC da porta Ethernet ligou a tela cerca de 10 segundos depois, a partir de uma
  espera profunda o bastante para o aparelho não responder mais ao ping. Os modos de energia mais baixos não
  foram testados.
- **Apps:** o userspace é somente 32 bits (`ro.product.cpu.abilist` é `armeabi-v7a,armeabi`), então um APK
  instalado por sideload precisa do build armeabi-v7a ou universal; o build estável armeabi-v7a do SmartTube
  instalou e abriu. `tools/tv.py --push` travou nesse APK de 25 MB, enquanto o `adb push` do Android SDK levou
  dois segundos pela mesma conexão de rede, sem novo pedido de autorização: com `tools/adbkey/` vazio,
  `tools/tv.py` assina com o mesmo `~/.android/adbkey`. A Play Store oferece o Nuvio como `com.nuvio.app` (não
  `com.nuvio.tv`) e o Jellyfin como `org.jellyfin.androidtv`; ela não oferece o app do Home Assistant neste
  aparelho ("not compatible").

## Os botões do controle sem nenhum assistente de teclas vinculado (28 de novembro de 2026)

Modelo de varejo relatado por quem é dono: Xiaomi TV X Pro 43 (2025). O Android informa `MiTV-MZTU0` / `river`,
o modelo que esta página cobre: Google TV 14, build `UKN1.240806.017` na linha `V816.0.26` (build
`UKN1.240806.017.V816.0.26.6.2.6.URTMIXM`), plataforma da placa `merak` (MediaTek MT5896), userspace de 32
bits. O objetivo era este launcher como Início com o botão YouTube, Home, o botão Settings e uma tecla de volume
mantida pressionada todos funcionando. Tudo abaixo foi conferido com o controle real em uma sessão em 28 de
novembro de 2026; isto não é uma validação de vários dias, e nenhuma lista é acrescentada aqui.

- **Com um assistente que filtra teclas vinculado, uma tecla de volume mantida anda um passo por toque e o botão
  Settings se comporta mal**, como a [#3360](https://github.com/Gathin23/cleanyourtv/issues/3360) descreve. Foi
  igual com o `InputKeyService`, com o `HomeKeyService` e com um remapeador de botões de terceiros, então esta
  unidade foi configurada sem nenhum assistente que filtre teclas vinculado.
- **Botão YouTube:** `KEYCODE_BUTTON_3` (190) vai para o `GlobalKeyListener_Receiver` do launcherx, então com o
  launcherx desativado e sem assistente ele não faz nada. Aqui o launcherx continuou ativado e foi mantido fora
  do segundo plano, e o botão funcionou então como no aparelho original:

  ```sh
  tools/tv.py 'cmd appops set com.google.android.apps.tv.launcherx RUN_ANY_IN_BACKGROUND ignore'
  tools/tv.py 'cmd appops set com.google.android.apps.tv.launcherx RUN_IN_BACKGROUND ignore'
  tools/tv.py 'cmd appops write-settings'
  ```

  `am set-standby-bucket com.google.android.apps.tv.launcherx restricted` também foi executado, mas
  `am get-standby-bucket` leu de volta `5` (isento) depois, então ele não é contado como parte da configuração.
- **Botão Settings:** `KEYCODE_SETTINGS` (176) vai para o `mitv.service`, que precisa do
  `com.xiaomi.tvqs.overseas.y24` ativado. A [lista de 75 polegadas](../../../examples/xiaomi-tv-a-pro-2026/debloat.txt)
  desativa esse pacote como um enviador de estatísticas de qualidade, então uma unidade limpa com ela perde o
  botão Settings até `tools/tv.py 'pm enable com.xiaomi.tvqs.overseas.y24'` ligá-lo de novo.
- **Home:** com o launcherx ativado, o botão Início abre o home do Google TV neste firmware, mesmo com este
  launcher definido como Home. Um pequeno serviço de acessibilidade que não filtra teclas nem lê conteúdo de
  janelas o manda de volta. Ele só ouve eventos de janela do launcherx e deste launcher, abre este launcher
  sempre que o home do Google TV aparece (`.home.HomeActivity`, ou o `FrameLayout` raiz dele mudando sem evento
  de estado de janela), deixa em paz as outras janelas do launcherx, como o painel de Configurações
  (`DashboardActivity` / `DashboardHandler`), e redireciona no máximo uma vez a cada 700 ms. Em 28 de novembro
  ele rodou como um app auxiliar separado; a mesma lógica é o `HomeRedirectService` no
  [fork Tordroid CleanYourTV](https://github.com/1tordroid/Tordroid-CleanYourTV/blob/main/launcher/app/src/main/java/com/gathin/tvhome/HomeRedirectService.java).
  Ele não faz parte do launcher deste repositório.
- **Resultado:** o botão YouTube, Home, um Volume + ou - mantido pressionado e o botão Settings funcionaram
  todos juntos. O home do Google TV pode aparecer por um instante depois do Início antes de este launcher surgir,
  e por alguns segundos depois de um reinício, até o Android iniciar o assistente.
- **Não testado nesta unidade:** o redirecionamento do próprio repositório, `HomeKeyService` com
  `stock_home_redirect` definido como launcherx e `key_filter` false, o caminho em
  [A key helper is bound and a held remote button stopped repeating](../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir).
  A alternativa dele para a tecla Início precisa de filtragem de teclas ([#2779](https://github.com/Gathin23/cleanyourtv/issues/2779)).
- **Desfazer:** volte os dois app-ops para `default`, rode `cmd appops write-settings` de novo e desligue o
  assistente em Configurações > Acessibilidade.

## Uma unidade de 43 polegadas que informa `MiTV-MZTU1` (29 de novembro de 2026)

Outro relato de dono de 43 polegadas ([#4635](https://github.com/Gathin23/cleanyourtv/issues/4635)) não traz a
identidade que o restante desta página descreve: o modelo Android dele é `MiTV-MZTU1`, não `MiTV-MZTU0` /
`river`, e o build é `UKN1.240806.017.V816.0.26.6.8.3.UZTMBTV` no Android TV 14. Modelo e build são os que a
[issue #3368](https://github.com/Gathin23/cleanyourtv/issues/3368) diagnosticou em uma A Pro 2026 de 55
polegadas (`stepup`, MediaTek MT5873, a mesma string de build), então o que esses aparelhos têm em comum é o
nome de varejo e a linha de firmware `V816.0.26.6.8.3`, não o painel, a placa nem o chip.

Nessa unidade, a [lista de 2026](../../../examples/xiaomi-tv-a-pro-2026/debloat.txt) foi aplicada com
`tools/disable.ps1`, depois do que o aparelho não detectava nenhum dispositivo USB, e `tools/restore.ps1` na
mesma lista não trouxe a porta de volta. Essa é a armadilha que o
[TROUBLESHOOTING](../TROUBLESHOOTING.md#trabalhando-na-tv) cobre em **"USB devices go dead while USB
debugging is on"**: o `/vendor/etc/init/hw/init.common.usb.rc` deste build carrega o controlador dual-role
`mtu3` como gadget sempre que `persist.sys.usb.config=adb`, e como host somente em `none`, então o ADB e uma
porta USB host não podem estar ambos ativos; a #3368 encontrou a porta ainda morta depois de reativar todos os
pacotes que a lista daquele aparelho tinha desativado. Os três pacotes que o relato dele cita como
desativados - `com.iwedia.tvinput`, `com.mediatek.dtv.tvinput.isdbtuner` e
`com.mediatek.dtv.tvinput.atsctuner` - são os que o cabeçalho da própria lista registra como já desligados de
fábrica, não linhas que ela desliga.

O relato não traz `getprop persist.sys.usb.config`, nenhuma linha `mtu3_dev_en` do log do kernel, nenhuma
listagem de `/dev/bus/usb` nem `dumpsys usb | grep host_connected` daquele aparelho, então a placa dele é
identificada aqui pelo modelo e build, e o comportamento do USB acima é o conhecido do build e não uma leitura
feita na unidade dele. Nenhuma lista é acrescentada para `MiTV-MZTU1`, e o aviso mais acima vale também nesta
direção: um nome de varejo em comum não torna o hardware intercambiável.
