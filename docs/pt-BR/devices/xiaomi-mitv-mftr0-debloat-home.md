> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mftr0-debloat-home.md](../../devices/xiaomi-mitv-mftr0-debloat-home.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MFTR0: debloat e Início de terceiros no HyperOS TV 2, e a OTA OS3.0

Complemento de [xiaomi-mitv-mftr0-freeguy.txt](../../devices/xiaomi-mitv-mftr0-freeguy.txt) (rotas de entrada, intents de
configurações da Xiaomi, descoberta de apps). Esta nota cobre a sessão de debloat/Home de 2026-10-22 em uma
MiTV-MFTR0 (`freeguy`, MediaTek mt9653), **firmware chinês
`OS2.0.23.0.RFTMATV` (HyperOS TV 2), Android 11 (SDK 30)**: o segundo aparelho CN das mesmas sessões que a
[MiTV-ASTR0](xiaomi-mitv-astr0-blueplanet.md) (HyperOS TV 3, Android 14), e o ponto de partida foram as
descobertas da ASTR0. Tudo abaixo foi verificado antes pacote por pacote neste aparelho.

Uma unidade deste modelo que recebeu a OTA OS3.0 responde à questão da tela Início de outra forma:
[Depois da OTA OS3.0.28](#depois-da-ota-os3028-a-tela-início-não-se-move).

## A mesma proteção de tela com anúncios, uma geração antes

`com.xiaomi.mitv.hyper.screensaver` existe no OS2 com configurações idênticas
(`screen_saver_timeout=480000`, cartões de hora/clima abertos, o `screensaver_enabled=0` do AOSP não tem
relação). Ela foi desativada sem esperar uma captura ao vivo: mesmo pacote, mesmo formato de configurações,
mesma família de firmware da evidência da ASTR0. Os clássicos
`com.mitv.screensaver` / `com.xiaomi.mitv.advertise` também não existem aqui;
`boot_ad=0` já de fábrica.

## Home: o trampolim pela lista de permissões também funciona no OS2

Mesma sequência da ASTR0, mesmo resultado: com a tela Início de identidade da lista de permissões
(`com.ts.launcher`) instalada e o PatchWall (`com.mitv.tvhome`) desativado, HOME resolve para o trampolim e
cai no launcher (tela inicial) de terceiros instalado (`com.oversea.aslauncher`, Emotn UI), ao longo das
reinicializações; o aparelho inicia direto nele. `cmd package set-home-activity` em um app comum é
igualmente cosmético aqui (informa `Success`, não muda nada). Então, nos aparelhos Xiaomi CN, o padrão até
agora: OS2/Android 11 e OS3/Android 14 respeitam ambos a lista de permissões por nome de pacote, incluindo a
MiTV-MFFU0 (OS3.0.115). Como nas listas no estilo ASTRP0: instale o trampolim primeiro, desative o PatchWall
depois; `pm enable com.mitv.tvhome` mais uma reinicialização desfaz.

## O que difere do aparelho ASTR0

- Sem pré-carga do WPS (`cn.wps.moffice_i18n_TV` ausente), sem `com.mitv.overseaservice`,
  sem os pacotes de módulos AOSP adservices/ondevicepersonalization/federatedcompute
  (o Android 11 é anterior a eles).
- `com.emotn.browser` (o navegador da Emotn, distinto do launcher deles) vem pré-instalado aqui e foi
  desativado.
- Lista de manter verificada de novo: `com.xiaomi.mitv.smartpanel` é o painel do botão Menu;
  `com.sohu.inputmethod.sogou.tv` é o único IME; `com.xiaomi.mitv.tvplayer`,
  `com.xiaomi.mitv.settings`, `com.xiaomi.mitv.systemui` e `mitv.service` não foram mexidos.

## Duas notas operacionais

- A primeira conexão ADB por TCP precisa da confirmação RSA `允许USB调试` na TV (marque
  "sempre permitir"); se a caixa de diálogo nunca aparecer, `adb kill-server` + reconectar dispara o
  handshake de novo. O ADB fecha novamente a cada reinicialização.
- **Classifique as pré-cargas por `pm path`, não de memória**: um Moonlight
  (`com.limelight`) instalado pelo proprietário estava em um rascunho inicial da lista porque um pacote de
  mesmo nome é pré-carga de fábrica em outros aparelhos; `pm path` mostrou `/data/app/...` (instalação do
  usuário), e ele foi tirado da lista e reativado. `pm disable-user` esconde o ícone, o que para o
  proprietário parece "apagado"; `pm enable` o restaura com os dados intactos.

## Depois da OTA OS3.0.28: a tela Início não se move

Uma unidade de um proprietário recebeu uma OTA silenciosa em 2026-10-24, do OS2.0 para o
**`OS3.0.28.0.UFTMATV` (HyperOS TV 3), Android 14 (SDK 34)** (`persist.os2.upgraded=true`, e
`persist.sys.boot.reason.history` terminando em `reboot,ota,...`). Tudo acima foi escrito no OS2.0.23.0 /
Android 11 e ainda descreve essa build. O relato é a
[#1355](https://github.com/Gathin23/cleanyourtv/issues/1355): uma unidade, uma sessão, nada refeito aqui.
Essa unidade rodava um app de tela inicial comum de terceiros (`app.orchard.tv`,
MAIN + HOME + DEFAULT) com o PatchWall mantido ativado, e não a identidade da lista de permissões que este
repositório instala em aparelhos Xiaomi CN, então esta seção registra o que um app de tela inicial comum de
terceiros encontra nessa build, não o que o trampolim encontra.

### Os dois comandos padrão informam sucesso e não mudam nada

```shell
cmd role add-role-holder --user 0 android.app.role.HOME app.orchard.tv
cmd role get-role-holders --user 0 android.app.role.HOME     # app.orchard.tv
cmd package set-home-activity --user 0 app.orchard.tv/.MainActivity    # Success
cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
# com.mitv.tvhome/.MainActivityUserMode
cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
# two activities: com.mitv.tvhome/.MainActivityUserMode (0), com.xiaomi.mitv.settings/.entry.FallbackHome (-1000)
```

Quatro amostras nos oito segundos depois de `input keyevent KEYCODE_HOME` caíram todas no PatchWall, e o
resolvedor lista dois candidatos: o PatchWall com prioridade 0 e
`com.xiaomi.mitv.settings/.entry.FallbackHome` com -1000. O novo app de tela inicial não era um deles, então
é uma escolha do resolvedor, não uma configuração de Home padrão ausente.

### Por quê: uma preferred activity persistente com `mAlways=true`

`dumpsys package com.mitv.tvhome` traz o registro que tem precedência sobre a função e sobre
`set-home-activity`:

```
PreferredActivities:
  mitv.intent.action.PW_CUSTOMIZATION:
    com.mitv.tvhome/.MainActivityUserMode
     mMatch=0x100000 mAlways=true
      Selected from:
        com.mitv.tvhome/.MainActivityUserMode
        com.xiaomi.mitv.settings/.entry.FallbackHome
      Action: "android.intent.action.MAIN"
      Category: "android.intent.category.HOME"
```

A pergunta do proprietário era como limpar isso sem root. `clear-package-preferred-activities`
responde `Unknown command` nesta build, e nada neste repositório grava registros de preferred activity: as
ferramentas desativam e reativam pacotes e definem uma activity Home, nada mais. Portanto, não há um passo a
oferecer para esse estado, e nenhum é inventado aqui.

### Desativar o launcher original deixa HOME sem janela nesta build

A sequência do OS2 acima funciona porque o app de tela inicial está instalado sob a identidade da lista de
permissões (`com.ts.launcher`) e o firmware passa HOME para ele assim que o PatchWall é desativado. Com
aquele registro no lugar e nenhum app de tela inicial da lista de permissões,
`pm disable-user --user 0 com.mitv.tvhome` foi aceito e HOME passou a não resolver para nada:
`mCurrentFocus=null`, nenhuma janela utilizável, até o proprietário rodar
`pm enable --user 0 com.mitv.tvhome` e
`cmd package set-home-activity --user 0 com.mitv.tvhome/.MainActivityUserMode` por ADB.
Até que uma build com a identidade da lista de permissões tenha sido testada neste firmware, trate o
PatchWall como o único destino de HOME.

### Uma segunda unidade do mesmo modelo relata o oposto

Outro proprietário do mesmo modelo e build (uma placa `MT5879`, `L55MA-SPL`, painel 4K) viu o Projectivy
(`com.spocky.projengmenu`) assumir a tela Início depois de desativar o Xiaomi TV Home, o Google TV Launcher e o
`FallbackHome` das Configurações da Xiaomi, e ele continuava à frente depois de um ciclo de energia. As duas
unidades diferem na placa e no que foi desativado, então esta nota registra os dois relatos e não considera
nenhum resolvido.

### O que mais a mesma build não deixa você manter

- Nenhum item de acessibilidade em lugar nenhum das configurações MiTV:
  `android.settings.ACCESSIBILITY_SETTINGS` e as activities
  `com.android.tv.settings/.oemlink.Accessibility*` que o proprietário tentou deixaram todas o app de
  configurações do OEM à frente.
- Configurações gravadas por ADB não sobrevivem a uma inicialização a frio:
  `enabled_accessibility_services` voltou `null` e `accessibility_enabled` `0`.
- `pm grant <pkg> android.permission.WRITE_SECURE_SETTINGS` é relido como
  `granted=false` depois de reiniciar.

Para este repositório, isso significa que um assistente de teclas ou uma gravação de configuração neste
firmware é uma mudança que dura só a sessão: reaplique depois de cada inicialização e não conte com um
assistente de acessibilidade sobrevivendo a uma.

### O que esta nota deixa em aberto

- A rota da lista de permissões não foi testada nesta build 3.0.28. Ela funciona no OS3.0.106
  (ASTR0), no OS3.0.115 (MFFU0), no OS3.0.103 (uma terceira unidade, abaixo) e no OS3.0.106 neste modelo
  (uma imagem DSU, abaixo), e nada aqui diz que ela falha no OS3.0.28.
- De onde o registro veio não está estabelecido, e essa OTA é silenciosa; uma restauração de fábrica não
  foi tentada.
- Nada aqui foi medido com o launcher deste repositório: a unidade rodava um app de tela inicial de
  terceiros.

## Uma terceira unidade no OS3.0.103: a rota da lista de permissões funciona

A rota que a unidade 3.0.28 deixou em aberto foi executada em uma terceira MiTV-MFTR0 (`freeguy`, 4 GB) no
firmware chinês `OS3.0.103.0.UFTMATV` (Android 14, patch de segurança 2025-07-05). Nenhum root foi usado e
nenhum arquivo do firmware foi editado. É uma unidade diferente do aparelho da OTA acima, não uma nova
execução nele.

O comportamento da 3.0.28 se reproduziu primeiro:

- `cmd package set-home-activity --user 0 <a third-party HOME app>` imprimiu `Success` e a tecla Início
  ainda foi para o PatchWall. O logcat trazia
  `W/PackageManager: addPreferredActivity: Don't set 3-app default home`.
- Um detentor de `cmd role add-role-holder --user 0 android.app.role.HOME` não fez diferença.
- Com um launcher de terceiros comum e `pm disable-user --user 0 com.mitv.tvhome`,
  HOME resolveu para `com.xiaomi.mitv.settings/.entry.FallbackHome` e a imagem ficou preta.
- `am start -a android.intent.action.MAIN -c android.intent.category.HOME` pelo shell foi recusado:
  `requires com.mitv.tvhome.permission.HOME_STATE`.

Esta unidade não tinha registro de preferred activity citando `com.mitv.tvhome` quando foi lida pela
primeira vez. O único registro dela citava `com.xiaomi.setupwizard/.guide.PqGuideActivity`, uma activity de
guia de configuração que está desativada e não pode corresponder. Os comandos falharam do mesmo jeito sem
ele, portanto o registro `mAlways` explica a unidade 3.0.28, mas não é necessário para a recusa; o guarda de
`addPreferredActivity` acima é o que se vê aqui.

O que funcionou, nesta ordem:

1. Compile o launcher de referência com `-PlauncherApplicationId=com.ts.launcher`
   (`./gradlew assembleRelease`; o APK tinha 535.569 B) e instale-o. O componente HOME dele é
   `com.ts.launcher/com.gathin.tvhome.MainActivity`, e
   `cmd package query-activities --brief -a android.intent.action.MAIN -c
   android.intent.category.HOME` o lista ao lado do PatchWall.
2. `pm disable-user --user 0 com.mitv.tvhome`.
3. HOME resolveu para `com.ts.launcher/com.gathin.tvhome.MainActivity`, e ele continuava sendo a tela Início
   depois de uma reinicialização. Para desfazer: `pm enable --user 0 com.mitv.tvhome` e uma reinicialização.

A escolha de HOME segue o nome do pacote: o mesmo APK é aceito sob `com.ts.launcher` e não sob o padrão
`com.gathin.tvhome`, e é por isso que a identidade é recompilada com a propriedade do Gradle em vez de
renomeada depois.

### O que o comportamento estabelece e o que não estabelece

O mecanismo subjacente do firmware não foi totalmente estabelecido pelo procedimento suportado e sem root
documentado aqui. Os resultados mostram o comportamento dependente do nome do pacote e as builds em que foi
visto; não são uma inspeção, sem root, da lista de permissões interna do firmware, e esta nota não afirma
ter feito uma.

Trate a regra como comportamento observado nas builds citadas acima, não como uma interface documentada:
outra build, região ou canal pode ser diferente.

Um detalhe de tempo custou uma conclusão errada aqui: depois de `pm disable-user`, o shell retorna antes de o
PackageManager ter gravado o novo estado. Uma reinicialização nessa janela traz o PatchWall de volta, o que
parece o firmware reativando-o. Deixe a gravação terminar (um `sync`, ou 15-30 s) antes de reiniciar.

## A mesma resposta no OS3.0.106, a partir de uma imagem DSU

Uma imagem `OS3.0.106.0.UFTMATV` do mesmo modelo foi iniciada como uma Dynamic System Update, com uma
partição de sistema nova e dados de usuário novos (109 pacotes, nenhum app de terceiros).

As duas verificações que decidem a questão deram as mesmas respostas do 3.0.103:

- `cmd package set-home-activity` imprimiu `Success` e o logcat trazia o mesmo
  `W/PackageManager: addPreferredActivity: Don't set 3-app default home`.
- Com `com.mitv.tvhome` desativado, a build sob o padrão `com.gathin.tvhome` caiu em
  `com.xiaomi.mitv.settings/.entry.FallbackHome` e a imagem ficou preta, enquanto a build
  `com.ts.launcher` foi a tela Início e continuava sendo a tela Início depois de uma reinicialização.

Esta foi uma instalação DSU, não uma atualização gravada por flash, e partiu de dados de usuário novos: o
resultado descreve esse estado.
