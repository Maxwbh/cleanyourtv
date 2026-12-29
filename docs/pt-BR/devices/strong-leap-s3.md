> Tradução para o português do Brasil de [docs/devices/strong-leap-s3.md](../../devices/strong-leap-s3.md). Em caso de divergência, prevalece a página em inglês.

# Strong LEAP-S3: uma box Google TV, uma lista de dois dias e a ordem que evita a tela preta

A `Strong LEAP-S3` é um conversor set-top box (a caixa e a etiqueta embaixo dele dizem "STRONG LEAP S3"). O
Android o chama de `4K Google TV Box`, feito pela SkyworthDigital sobre um Amlogic S905Y4. É da mesma
família de firmware Skyworth que o [`wanbo-x5-pro`](../../../examples/wanbo-x5-pro/debloat.txt) e o
[`byintek-t5-max`](../../../examples/byintek-t5-max/debloat.txt), mas é uma box (device `YDA`) em uma build
mais antiga (`C3.0.12`, enquanto aqueles dois são `C3.3.5`).

O dono seguiu o [`PROMPT.md`](../PROMPT.md) no Windows 11 e aplicou a lista à mão com
`pm disable-user`, não por meio de `tools/disable.sh`, e o primeiro dia disso é o que esta nota registra. A
lista em si passou desde então para
[`examples/strong-leap-s3/debloat.txt`](../../../examples/strong-leap-s3/debloat.txt), usada por mais de uma
semana com várias reinicializações no mesmo firmware - os poucos dias que o
[`CONTRIBUTING.md`](../CONTRIBUTING.md) pede - então aplique-a de lá e leia esta página para o que a lista
não consegue dizer. O que vale para outra unidade é a ordem, as peculiaridades e os botões do controle abaixo.

Um acompanhamento separado, de uma única sessão, em um [LEAP-S3+](#acompanhamento-do-leap-s3-google-tv-14) usou a
mesma transferência de Home em etapas, mas uma build de firmware e uma configuração de botões do controle
diferentes. Não é uma lista de vários dias.

## Identifique o firmware

`tools/tv.py --probe` na unidade:

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `STRONG LEAP S3` (caixa e etiqueta) |
| `ro.product.model` | `4K Google TV Box` |
| `ro.product.device` | `YDA` |
| `ro.product.manufacturer` | `SkyworthDigital` |
| Produto / placa / plataforma | `HP4624gb-STRONG` / `HP46AY4` / `HP46A`, Amlogic S905Y4 |
| Android / SDK | 14 / 34, Google TV |
| `ro.build.display.id` | `UKG3.260128.001.C3.0.12_20260904` |
| RAM utilizável / userspace | cerca de 1,9 GB, 32 bits (`armeabi-v7a`) |
| `ro.adb.secure` | `1` |

`/oem/oem.prop` também diz `ro.mecool.device.model=KM7PLUS`, então a placa parece ser compartilhada com um
Mecool KM7 Plus (não confirmado). O launcher original é `com.google.android.apps.tv.launcherx`. É uma box:
sem app de TV ao vivo e sem entradas HDMI (`dumpsys tv_input` mostra um `mHardwareList` vazio), então a
pílula Inputs não tem o que trocar.

## A lista como foi aplicada

A lista depois desse primeiro dia de uso e de uma reinicialização; é a mesma que vem em
[`examples/strong-leap-s3/debloat.txt`](../../../examples/strong-leap-s3/debloat.txt) depois de uma semana.
Leia-a como um ponto de partida e comente o que você precisa.

```text
# Privacy Sandbox / ads framework
com.android.adservices.api
com.android.ondevicepersonalization.services
com.android.federatedcompute.services

# Vendor test, QA and feedback
com.oem.qa
com.sdt.producttest
com.amlogic.voicesubtitle              # no visible effect when disabled
com.android.tv.feedbackconsent

# Google extras
com.google.android.play.games

# Only to let a replacement launcher take Home (see below). Disabling it deletes the Wi-Fi network
# saved during setup on this unit.
com.google.android.tungsten.setupwraith
com.google.android.apps.tv.launcherx   # after the replacement is Home and survived a reboot
```

Desativados por escolha do dono, não fazem parte da lista: o Assistente (`com.google.android.katniss`), o
receptor Cast (`com.google.android.apps.mediashell`) e o app oficial do YouTube (substituído por um
instalado por sideload). Desinstalado para o usuário 0 (este repositório nunca lista desinstalações):
YouTube Music.

## HOME e Wi-Fi: a ordem que funcionou e uma falha que não foi explicada

O `launcherx` declara HOME com prioridade 2 e `com.google.android.tungsten.setupwraith/.RecoveryActivity`
com prioridade 1; um launcher substituto tem prioridade 0. Depois de desativar só o `launcherx`, Home abria a
`RecoveryActivity` mesmo com o substituto definido como detentor do papel HOME
(`cmd role add-role-holder --user 0 android.app.role.HOME <pkg>`) e com `set-home-activity`. O substituto só
assumiu a tela Início depois que o `setupwraith` também foi desativado.

Desativar o `setupwraith` derrubou a box do Wi-Fi nas duas vezes (a rede salva durante a configuração inicial
era dele), e o ADB ficou offline junto. Reconectar à rede nas Configurações a trouxe de volta. Outros perfis
de Google TV mandam esquecer e reconectar à rede **antes** de desativá-lo, e o `tools/disable.sh` protege
contra isso.

**Uma falha não foi explicada.** Na primeira tentativa os dois pacotes foram desativados e a box foi
reiniciada logo em seguida: o sinal HDMI permaneceu, a tela ficou preta e o controle não fazia nada. A box
não tem botão de reset; ela foi recuperada com um
[reset de hardware por um pad na placa](#reset-de-fábrica-por-hardware-tela-preta-ou-loop-de-inicialização). A causa não foi
identificada. Na segunda vez foi seguida esta ordem, com um teste de reinicialização que passou:

1. Pareie a Depuração sem fio (`adb pair`) como opção de recuperação. Ela pode se desligar ou usar uma porta
   nova depois de reiniciar.
2. Desative o `setupwraith` enquanto o `launcherx` ainda está ativado; reconecte o Wi-Fi a partir da tela Início
   original.
3. Defina o substituto como detentor do papel HOME, depois desative o `launcherx`, aperte Home e confira.
4. Reinicie e confira se ele volta.

Em uma box sem botão de reset, parear e não desativar os dois pacotes de uma vez reduz o risco; nenhuma das
duas coisas garante a recuperação se a box não conseguir inicializar ou se reconectar.

## Reset de fábrica por hardware (tela preta ou loop de inicialização)

**Isto apaga a box.** Apps, a conta do Google e a rede Wi-Fi salva são excluídos, e todos os pacotes que você
desativou voltam. Depois você passa de novo pela configuração do Google TV e reaplica a lista na ordem acima.
Use isto somente quando a box não mostrar imagem utilizável (tela preta ou animação de inicialização do
Google TV infinita) e o ADB não conseguir alcançá-la (`adb connect <tv ip>` falha). Primeiro, tente tirar da
tomada por um minuto e depois esperar cinco minutos após ligar de novo.

A LEAP-S3 não tem botão de reset por fora nem parafusos: não descole os pés de borracha nem a etiqueta de
baixo procurando por eles. Por dentro, a placa (`KB-6160A` / `4E16000A0`) tem um espaço vazio marcado `SW01`
onde um botão de reset teria sido soldado. Ligar dois dos pads dele enquanto se conectava a energia disparou
um reset de fábrica nesta unidade.

Você precisa de uma ferramenta plástica fina (palheta de guitarra, spudger ou um cartão plástico velho) e de
uma pinça de metal ou um clipe de papel endireitado. Abrir a caixa pode anular a garantia, e as travas podem
quebrar se forçadas. A energia é de 12 V do adaptador, baixa demais para dar choque: o risco é para a box se
uma ponta escorregar.

### 1. Abra a caixa

Desconecte todos os cabos da box antes. A tampa de baixo é presa apenas por quatro travas plásticas
internas, uma em cada canto.

![Back of the LEAP-S3 shell showing the pry gap below the 12V power port](../../devices/strong-leap-s3-shell.jpg)

- Encontre a pequena fresta para alavancar na junção, logo abaixo da porta de energia `12V=1A` na traseira.
- Enfie a ferramenta plástica nessa fresta e percorra a junção em direção a cada canto até as quatro travas
  soltarem.

### 2. Localize o `SW01`

Deixe a placa assentada no encaixe dentro da caixa e coloque a box em uma mesa não metálica, sem parafusos,
moedas ou papel-alumínio soltos por perto. Dois fios pretos finos de antena Wi-Fi estão presos à placa em
`JW03` e `JW04` - não os puxe, e você não precisa desconectá-los nem virar a placa para alcançar o `SW01`.

![Front side of the LEAP-S3 board showing SW01 next to the side USB port, 2TP1 to avoid, and JW03/JW04 antenna sockets](../../devices/strong-leap-s3-pcb-front.jpg)

*(Nesta foto a placa está fora da caixa com os fios de antena desconectados; dentro da sua box os dois fios
pretos continuam presos nos círculos laranja.)*

### 3. Ligue os pads do `SW01` e conecte a energia

![Close-up of SW01 showing the middle signal pad, flat edge ground pads, USB shell ground, and 2TP1 to avoid](../../devices/strong-leap-s3-sw01.jpg)

*(Este close está girado um quarto de volta em relação à foto da placa acima: a borda da placa está embaixo
e a porta USB lateral está no canto inferior direito.)*

1. Deixe a energia desconectada. Ligue o HDMI e coloque a TV nessa entrada para poder observar.
2. Os dois pontos a ligar são:
   - o pad estreito do **meio** do `SW01` (caixa verde), e
   - qualquer um dos **pads planos bem na borda da placa** nas extremidades do `SW01` (caixas azuis), ou a
     **carcaça metálica da porta USB lateral** bem ao lado (muitas vezes mais firme para apoiar). Não toque
     nos pads imediatamente à esquerda ou à direita do pad do meio.
3. Não toque em mais nada, principalmente no ponto laranja rotulado `2TP1` logo acima do `SW01` (cruz
   vermelha).
4. Segure a pinça ou o clipe de modo que as pontas toquem os dois pontos. Ainda segurando, conecte o cabo de
   energia `12V=1A`, continue segurando por **5 a 8 segundos** e então solte.
5. Na unidade testada aqui, fazer a ponte no `SW01` na hora de ligar entrou direto em um **reset de fábrica**
   (sem parar em um menu de recuperação interativo) e eliminou uma animação de inicialização infinita do
   Google TV. Deixe ligada na tomada: a primeira inicialização após um reset leva vários minutos, e termina
   quando a tela de configuração do Google TV aparece.

Se nada mudar depois de alguns minutos, desconecte a energia e tente de novo, garantindo que as duas pontas
toquem metal exposto. Dica: se por acaso você tiver um resistor de 330 Ω a 1 kΩ, fazer a ponte através dele
em vez de metal direto limita a corrente caso uma ponta escorregue.

Desconecte a energia antes de encaixar a tampa de baixo nas quatro travas dos cantos. Se um dia você
levantar a placa, solte `JW03` e `JW04` puxando direto para cima por baixo dos conectores dourados, em vez de
puxar pelos fios pretos, e depois pressione-os de volta para baixo até fazerem clique.

## Botões do controle

O controle é Bluetooth (vendor `0x0957`, keylayout `Vendor_0957_Product_000f.kl`):

| Botão | Keycode |
|---|---|
| YouTube | `KEYCODE_STEM_2` (266) |
| Netflix | `KEYCODE_STEM_1` |
| Prime Video | `F8` |
| Disney+ | `F6` |
| Engrenagem (Settings) | `KEYCODE_NOTIFICATION` (83) |
| Assistente | `ASSIST` |

O botão da engrenagem para de funcionar quando o `launcherx` é desativado. Com o launcher de referência, ele
é consertado em `config.xml` (o launcher foi compilado com estes valores e os botões reais foram verificados
após reiniciar):

```xml
<integer-array name="settings_key_keycodes"><item>83</item></integer-array>
<string-array name="app_keys" translatable="false"><item>266:<your YouTube replacement package></item></string-array>
```

com o `HomeKeyService` ativado. Uma tecla injetada com `adb shell input keyevent` não chega a um serviço de
acessibilidade, então teste com o botão real.

## Notas menores

- **ADB.** A depuração USB abre a porta 5555 e isso sobreviveu a uma reinicialização; o primeiro
  `adb connect` pede confirmação na TV. A Depuração sem fio com código de pareamento também funciona.
  `adb install` pode travar no Android 14, então envie o APK e rode `pm install -r`.
- **Capturas de tela** de janelas com DRM (Netflix) saem vazias; verifique o `topResumedActivity` em vez
  disso.
- O **DNS privado** (`dns.adguard-dns.com`, modo `hostname`) foi validado após 15 a 60 s nesta rede, mas os
  nomes pararam de resolver em duas tentativas anteriores. Verifique `ping -c1 www.google.com` após cada
  mudança.
- **`restore.sh`.** Com o launcher de referência já como Início, o restore reativa o launcher original e o
  define como Início de novo, como foi projetado. Passe `com.google.android.apps.tv.launcherx` como o launcher
  original.

## O que foi mantido e por quê

- `com.sdt.globalkey`, `com.sdt.vendor`: receptores de botões de app do controle.
- `com.droidlogic.*`: serviços de fabricante da Amlogic (pareamento do controle, HDMI-CEC, imagem).
  `com.mft.rcupair`: pareamento do controle. `com.mft.frontpanelledsservice`.
- `com.sdt.ota`, `com.sdt.upgrade`, `com.google.android.tv.dfuservice`: atualizações de firmware e do
  controle.
- `com.google.android.tv.remote.service` (controle pelo telefone), `com.google.android.apps.tv.dreamx`
  (proteção de tela), Play Store e Play Services.
- `com.sdt.deviceinfo` (v1.0.4): lê informações de HDMI e EDID de `/sys/class/amhdmitx` e `hdmirx` e
  exporta um content provider, um serviço e uma activity, então outros apps do fabricante podem lê-lo. Sem
  URLs no código. Cerca de 8 MB de PSS; o ps mostra um RSS maior porque as páginas são compartilhadas.
- `com.sdt.customization`: finalidade incerta.

As listas do Wanbo e do Byintek desativam `com.oemservice` ("xcpe", 1.2.1). Nesta build o APK dele tem 21 KB
e todo o código é um receiver de `BOOT_COMPLETED` que tenta instalar APKs que encontra em `/oem` por meio do
`PackageInstaller`, mais um `UpgradeService`. O dex não tem classes de rede nem URLs, embora o manifesto
declare `INTERNET`, `MASTER_CLEAR` e `WRITE_SECURE_SETTINGS`. `/oem` não tem APK aqui, então ele só registra
`Failed to open APK '/oem/oem.prop'` uma vez por inicialização. Parece seguro desativar (cerca de 6 MB de
PSS); foi deixado ativado. A build `C3.0.14` o remove (veja abaixo).

## Depois de duas atualizações de firmware

Duas atualizações de firmware chegaram à unidade com a lista aplicada: `C3.0.13_20260929` e depois
`C3.0.14_20261105` (patch de segurança `2026-09-05`, ante `2026-08-05` no `C3.0.12`). Verificado após a
segunda:

- Nada voltou. Todo pacote listado que ainda estava instalado continuou desativado, assim como os três
  mantidos desligados por escolha; o CleanYourTV manteve o papel Home, e o `HomeKeyService` continuou ativado
  e vinculado.
- A `C3.0.14` retira dois apps do fabricante de `/system/priv-app`: `com.oem.qa` (BoxFactoryTest), que está na
  lista, e `com.oemservice` (xcpe), que foi deixado ativado. Nenhum dos dois está mais instalado, nem mesmo
  desinstalado para o usuário, então nesta build a lista tem um pacote a menos para atuar; o `tools/check.py`
  o informa como "not installed any more", não como divergência. Ele fica na lista para unidades ainda em uma
  build mais antiga.
- O launcher 3.7, com os botões da engrenagem e do YouTube no `config.json`, funciona na `C3.0.14` com o
  controle real.

## Limitações

- As observações originais do LEAP-S3 acima cobrem uma unidade, cerca de um dia e meio e duas
  reinicializações antes das atualizações de firmware posteriores. Um segundo LEAP-S3 ainda não foi testado;
  o acompanhamento do LEAP-S3+ abaixo é um aparelho e uma sessão separados.
- O reset de fábrica por hardware via `SW01` foi confirmado nesta unidade para eliminar um loop de
  inicialização infinito do Google TV (a falha anterior de tela preta também foi recuperada por um pad da
  placa).
- No LEAP-S3 original, a lista foi aplicada à mão, não por meio de `tools/disable.sh`. Esse script e o
  `tools/recovery.py` foram executados em dois dos pacotes (`com.oem.qa`, `com.sdt.producttest`) e
  funcionaram; o `restore.sh` e a lista completa não foram executados por eles.
- Nada aqui diz que outra box `YDA` tem o mesmo firmware: verifique o `ro.build.display.id` antes.
- Duas atualizações de firmware chegaram com a lista aplicada (acima). Cada uma pode adicionar ou remover
  apps do fabricante: compare `pm list packages` depois de uma atualização.

## Acompanhamento do LEAP-S3+: Google TV 14

Um Strong LEAP-S3+ identificado pelo dono informou `4K Google TV Box`, SkyworthDigital, device `YDA`, placa
`HP46AY4` e Android 14. O firmware dele informava Thomson. Uma atualização de sistema mudou a build de
`UKG3.260128.001.C3.0.13_20260929` para `UKG3.260128.001.C3.0.14_20261105`. São observações de uma única
sessão, não evidência de que todo S3+ tenha o mesmo software ou as mesmas opções de recuperação.

O dono manteve Netflix, YouTube, Google Assistente, atualizações de firmware, Play Store e Play Services.
A limpeza desativou `com.android.adservices.api`, `com.android.ondevicepersonalization.services`,
`com.android.federatedcompute.services`, `com.sdt.producttest`, `com.android.tv.feedbackconsent` e
`com.google.android.feedback`. O dono também escolheu desativar o Play Games
(`com.google.android.play.games`), o Prime Video (`com.amazon.amazonvideo.livingroom`), o YouTube Music
(`com.google.android.youtube.tvmusic`) e o Chromecast (`com.google.android.apps.mediashell`). Esses quatro
não são padrão para outra casa. O `com.oem.qa` foi desativado antes da atualização, mas depois já não estava
instalado. Os outros dez pacotes continuavam desativados logo após a atualização; as mudanças de Home abaixo
aconteceram depois. Isso não mostra que essas mudanças de Home vão sobreviver a uma atualização de firmware.

### Transferência da tela Início e recuperação

No início o launcher original ficou ativado (`STOCK_LAUNCHER=none` na instalação). Com
`HOME_KEY_SERVICE=1` e `stock_home_redirect` definido como `com.google.android.apps.tv.launcherx`, apertar
Home chegava ao launcher de referência, mas a tela Início original piscava brevemente. O dono então escolheu testar
sem a tela Início original.
Neste firmware o `launcherx` tinha prioridade HOME 2, a `RecoveryActivity` do setupwraith prioridade 1 e o
launcher de referência prioridade 0. Mesmo com o launcher de referência detendo o papel HOME, o resolvedor
ainda escolhia a tela Início original enquanto ela estava ativada. Desativar só a tela Início original traz o risco de
entregar o HOME à recuperação.

A [falha anterior do S3](#home-e-wi-fi-a-ordem-que-funcionou-e-uma-falha-que-não-foi-explicada)
continua relevante: uma tentativa precisou de um reset de hardware e a causa não foi determinada. Uma
conexão ADB pareada ou um rollback cronometrado não podem garantir a recuperação se uma box não conseguir
inicializar ou se reconectar. Verifique as opções de recuperação física do modelo antes de tentar isto. A
Home original pode, em vez disso, continuar ativada como reserva, aceitando a piscada breve.

No S3+ a tentativa em etapas abaixo funcionou através de duas reinicializações; isso não estabelece que seja
segura em outra unidade:

1. Siga [o procedimento de backup e instalação](../PROMPT.md) e deixe a tela Início original ativada. Aperte Home
   e confirme que o launcher de referência fica visível após o redirecionamento. Esta é uma checagem de que
   ele abre, não uma prova de que o Android resolve o HOME para ele. Pareie e verifique a Depuração sem fio
   como descrito em [`tools/native-adb.md`](../tools/native-adb.md); ela pode se desligar ou usar uma porta
   nova ao reiniciar.
2. Verifique a quem pertence o Wi-Fi salvo com `dumpsys wifi`. A rede conectada nesta unidade pertencia ao
   Android, mas outra rede salva pertencia ao setupwraith. Com permissão do dono, a rede sem uso foi
   esquecida; isso também apagou a senha salva dela. Não remova uma rede de que alguém precisa: tenha
   certeza de que consegue reconectar a ela nas Configurações antes de esquecê-la. Verifique de novo a
   propriedade do Wi-Fi e o ADB antes de continuar. O `tools/disable.sh` protege o setupwraith quando alguma
   rede salva ainda pertence a ele.
3. Salve um registro de recuperação cobrindo tanto `com.google.android.tungsten.setupwraith` quanto
   `com.google.android.apps.tv.launcherx` antes de qualquer uma das mudanças. Pré-visualize o plano de
   restauração e confirme que ele encontrou o registro salvo. Desative **somente o setupwraith** com
   `tools/disable.sh`, enquanto a tela Início original continua ativada. Verifique a tela, a tela Início e o ADB antes de
   continuar.
4. Com o substituto detendo o papel HOME, desative **somente o launcherx** com `tools/disable.sh`.
   Verifique que o resolvedor e a activity em foco apontam os dois para `com.gathin.tvhome/.MainActivity`,
   depois teste o controle real. Somente depois dessas checagens o dono aprovou uma reinicialização e
   confirmou a tela Início e os botões de novo.

Use listas separadas de um pacote para as duas etapas de desativação, e uma lista combinada para o registro
de recuperação. A lista combinada tem estas duas linhas; coloque a primeira na lista só do assistente de
configuração e a segunda na lista só do launcher:

```text
com.google.android.tungsten.setupwraith
com.google.android.apps.tv.launcherx
```

Nos comandos abaixo, `<tv ip>` representa o endereço real. Com a Depuração sem fio pareada, defina
`TV_ADB_BINARY` e use o endpoint de conexão atual (não a porta de pareamento) como no
[guia do ADB nativo](../tools/native-adb.md). Salve e pré-visualize o registro combinado **antes** de
qualquer uma das etapas de desativação, e mantenha exatamente essa lista no mesmo caminho para desfazer:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/recovery.py --save <combined-list>
TV_HOST=<tv ip> tools/venv/bin/python -I tools/recovery.py --commands <combined-list> com.google.android.apps.tv.launcherx
```

Rode primeiro a etapa só do assistente de configuração:

```bash
TV_HOST=<tv ip> tools/disable.sh <setup-only-list>
```

Só rode a etapa do launcher depois de confirmar que o setupwraith está desativado e que a tela, a tela Início e o
ADB ainda funcionam. Se uma proteção recusar a mudança ou uma checagem falhar, pare em vez de passar por cima
da proteção.

```bash
TV_HOST=<tv ip> tools/disable.sh <launcher-only-list>
```

Para desfazer a transferência da tela Início (não a limpeza anterior), use o registro combinado salvo. Nesta
unidade a pré-visualização mostrou o launcherx sendo reativado **antes** do setupwraith, e então a tela Início
original restaurada. O plano foi pré-visualizado, não aplicado como parte deste teste:

```bash
TV_HOST=<tv ip> tools/restore.sh <combined-list> com.google.android.apps.tv.launcherx
```

Uma restauração exige uma conexão ADB autorizada e alcançável. O registro é identificado pelo endereço da TV
e pelo caminho da lista, não pela porta. Se a pré-visualização avisar que não consegue encontrar o registro,
localize-o antes de restaurar; caso contrário, a ferramenta recorre a ativar a lista inteira e redefinir os
padrões.

O dono usou a aparência embutida com quatro colunas, Netflix, Jellyfin e YouTube nessa ordem, `fill_dock`
falso e um `live_tv_package` vazio. Essas escolhas de dock são independentes das teclas do controle.

### Escolhas do controle e volume

Com a tela Início original desativada, Home, Netflix e YouTube funcionavam, mas os botões físicos de Settings,
perfil e TV não. O `HomeKeyService` do launcher de referência e esta sobreposição de tema restauraram o botão
Settings e mapearam os outros dois conforme as escolhas deste dono:

```json
{
  "key_filter": true,
  "volume_pauses_filter": true,
  "settings_key_keycodes": [83],
  "app_keys": [
    "scan:433:action:android.settings.SYNC_SETTINGS",
    "scan:362:org.jellyfin.androidtv"
  ]
}
```

O botão de perfil abre as configurações de conta do Android, **não** o seletor de perfis do Google TV que ele
abria com a tela Início original. O botão TV abre o Jellyfin. Os dois valores `scan:` são deste controle; outros
controles podem enviar códigos diferentes. Esses mapeamentos são escolhas, não padrões: deixe de fora
qualquer mapeamento que não queira, ou use o nome de pacote de outro app instalado. Comece com uma pasta de
tema pessoal (ou use a cópia local do tema que já está na box) e substitua os destinos na lista `app_keys`
completa. `set` substitui a lista inteira e envia o tema; enviar um tema também substitui o tema atual da TV
e os papéis de parede dele. Mantenha quaisquer outras teclas e imagens desejadas nessa pasta pessoal.

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/manage.py set app_keys '["scan:433:action:android.settings.SYNC_SETTINGS","scan:362:org.jellyfin.androidtv"]' --theme <your-theme-folder>
```

Defina `key_filter`, `volume_pauses_filter` e `settings_key_keycodes` na mesma pasta com
`tools/venv/bin/python -I tools/manage.py set`, ou edite o `config.json` dela e use `tools/theme.sh`.
Ative o `HomeKeyService` ao instalar o launcher (`HOME_KEY_SERVICE=1`); os mapeamentos não fazem nada sem o
assistente vinculado.
Teste com o controle real, não com teclas injetadas.

Em **Remotes & Accessories > Set up remote buttons > Volume control**, o dono trocou de **CEC automatic**
para **Google TV**. Os testes de CEC em um monitor e em uma TV Sony não determinaram a causa: segurar o
volume não repetia mesmo com o assistente desligado. O controle de volume Google TV funcionou e repetiu. Com
a filtragem de teclas ativada para os mapeamentos finais do controle, segurar o volume dava um passo só;
`volume_pauses_filter` fazia um toque seguido de segurar dentro de quatro segundos repetir. Outros botões
mapeados podem não funcionar durante essa pausa de quatro segundos. O dono confirmou Home, Netflix, YouTube,
Settings, configurações de conta, TV para Jellyfin e o contorno do volume no controle físico depois de
reiniciar.

### Fechando a depuração

A Depuração sem fio se desligou ao reiniciar, e a porta anotada antes foi confirmada fechada. A porta 5555,
porém, ainda respondia ao handshake do ADB com um pedido de autorização depois de o dono relatar todas as
chaves de depuração desligadas, autorizações revogadas e mais uma reinicialização. Ela **não foi
verificada como fechada**. Não trate um pedido de autorização, uma sessão ADB desconectada ou uma
reinicialização como prova de fechamento; verifique com `tools/adb-closed.py <tv ip>` e investigue a
configuração de depuração pela rede que resta.
