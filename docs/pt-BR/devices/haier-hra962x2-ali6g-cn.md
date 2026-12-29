> Tradução para o português do Brasil de [docs/devices/haier-hra962x2-ali6g-cn.md](../../devices/haier-hra962x2-ali6g-cn.md). Em caso de divergência, prevalece a página em inglês.

# Haier HRA962X2_2G_ALI6G_A (China): launcher, Home físico e painel de configurações sobreposto

Relato de campo de um dia, testado em 2026-10-21 usando um launcher CleanYourTV
v2.5.0 adaptado localmente. **O APK original da v2.5.0 não inclui as adaptações de Home/boot/configurações
descritas abaixo.** Esta é uma nota de aparelho reproduzível, não uma afirmação
de que todas as TVs Haier funcionam do mesmo jeito nem uma recomendação de debloat de vários dias.
Não houve root, flash nem alterações no menu de fábrica.

![Launcher adaptado na TV, com um papel de parede estático](../../devices/haier-hra962x2-home.jpg)

## Identifique este firmware

| Campo | Valor observado |
|---|---|
| Marca / fabricante | Haier / `haier` |
| `ro.product.model`, `.device`, `.name` | `HRA962X2_2G_ALI6G_A` |
| SDK do Android | `28` (Android 9) |
| `ro.build.version.release` | `9.0.0-RS-20230315.0915` (string de versão do fabricante) |
| `ro.build.display.id` | `PPR1.180610.011.20220620 test-keys` |
| `ro.product.cpu.abilist` | `armeabi-v7a,armeabi`; sem ABI de 64 bits |
| RAM | `MemTotal: 2054120 kB` |
| Armazenamento | Configurações informa 16 GB de armazenamento físico; isso não é RAM |
| App de conteúdo original | Coolme / 华数酷喵 `13.5.3.7`, `com.youku.taitan.tv` |
| HOME preferencial original | `com.haier.tv.provision/.DefaultActivity` |
| Pacote de TV ao vivo | `com.droidlogic.droidlivetv` |

O nível de API e a RAM foram lidos por ADB, não inferidos da string de firmware
nem do `2G` no identificador do modelo. O launcher compila e roda nessa ABI.
Outros modelos Haier em `examples/` usam plataformas e conjuntos de pacotes diferentes.

## Instale pela interface comum do instalador

Depois que o proprietário ativou a depuração ADB, o ADB de rede na porta 5555 funcionou. Esta
unidade informou `ro.adb.secure=0` e não mostrou um pedido de autorização. Mantenha
o ADB em uma rede local confiável e desligue a depuração quando terminar.

Sessões diretas de `adb install` / gerenciador de pacotes travaram esperando a
interface de instalação da Haier. O caminho confiável foi enviar o APK e abrir o
instalador normal, depois aceitar as confirmações na tela:

```sh
adb connect <tv-ip>:5555
adb -s <tv-ip>:5555 push launcher.apk /sdcard/Download/CleanYourTV.apk
adb -s <tv-ip>:5555 shell am start -W \
  -a android.intent.action.VIEW \
  -t application/vnd.android.package-archive \
  -d file:///sdcard/Download/CleanYourTV.apk -f 0x10000001
```

O instalador de pacotes mostrou primeiro `正在检查安装包` (verificando o pacote)
e depois `继续安装` (continuar a instalação). O `com.yunos.tvmgr` da Haier também mostrou
uma confirmação de `安全风险`. Espere o botão ficar ativo; emitir comandos de instalação
repetidamente deixa pedidos duplicados. A instalação de atualização
preservou os dados do launcher. Confira a versão instalada com
`dumpsys package com.gathin.tvhome` em vez de confiar só na caixa de diálogo.

Desperte/dispense a proteção de tela antes de abrir o instalador. Um instalador pode
estar rodando atrás dela enquanto `uiautomator dump` mostra só a proteção de tela.
Despeje o XML da interface em um arquivo e puxe-o para o computador; coordenadas fixas não são um
procedimento de instalação portável.

## HOME padrão, Home físico e boot são três verificações separadas

Antes de mudar qualquer coisa, registre estes valores e o estado de ativação de cada
pacote que será alterado:

```sh
adb -s <tv-ip>:5555 shell cmd package resolve-activity --brief \
  -a android.intent.action.MAIN -c android.intent.category.HOME
adb -s <tv-ip>:5555 shell settings get secure enabled_accessibility_services
adb -s <tv-ip>:5555 shell settings get secure accessibility_enabled
adb -s <tv-ip>:5555 shell dumpsys package com.haier.tv.provision
```

`com.haier.tv.provision/.DefaultActivity` assumia o HOME com prioridade 1. Nesta
unidade, o pequeno APK dele declarava apenas essa activity, sem serviços, receivers
ou providers. A desativação do componente de sistema individual foi recusada; desativar
o pacote para o usuário 0 funcionou. Somente depois que o novo launcher tinha sido instalado
e iniciado explicitamente, a passagem testada foi:

```sh
adb -s <tv-ip>:5555 shell pm disable-user --user 0 com.haier.tv.provision
adb -s <tv-ip>:5555 shell cmd package set-home-activity --user 0 \
  com.gathin.tvhome/.MainActivity
```

Coolme e `com.yunos.tv.alihomeshell` continuaram ativados como caminhos de recuperação.
Desativar pacotes preservou APKs e dados. Não copie este passo para outro
firmware sem verificar o que o pacote provision dele contém.

**Só o HOME preferencial não bastou.** O controle físico continuava abrindo
o Coolme. No build local, o `HomeKeyService` existente foi estendido para aceitar
`KEYCODE_HOME` além de `KEYCODE_ALL_APPS`, usando a verificação de ACTION_UP /
não cancelado já existente e um intent HOME explícito do launcher:

```java
if (event.getKeyCode() != KeyEvent.KEYCODE_ALL_APPS
        && event.getKeyCode() != KeyEvent.KEYCODE_HOME) return false;
```

Ative esse serviço em Acessibilidade, preservando quaisquer serviços
já ativados. Não sobrescreva uma lista existente de serviços separados por dois-pontos só com
este app. Na unidade testada não havia serviços de acessibilidade
ativados antes. O proprietário pressionou Home no controle físico e confirmou que voltou
para o novo launcher.

`adb shell input keyevent 3` continuava abrindo o Coolme neste firmware mesmo depois
que o controle físico passou a funcionar. Eventos injetados não passavam pelo mesmo
caminho de filtro de teclas de acessibilidade. Um resultado de Home simulado, portanto, não
substitui a verificação com o controle real.

**O boot era outro caminho independente.** O fluxo de boot do fabricante abria explicitamente
o Coolme apesar do HOME preferencial. A adaptação local usou o `onServiceConnected()` do serviço de
acessibilidade *já existente* para ler o `boot_count` Global,
compará-lo com uma preferência privada `last_home_boot` e agendar uma abertura
da `MainActivity` depois de 8 segundos. O callback atrasado verificava de novo e salvava
o contador de boot antes de abrir. Reconectar o serviço no mesmo boot
não agendava outra tomada de tela enquanto se assistia a um vídeo. Nenhum polling ou
serviço em segundo plano novo foi adicionado. Um reinício foi verificado separadamente: o launcher
adaptado passou para o primeiro plano e o proprietário confirmou que a TV mostrou uma tela
inicial normalmente. Depois que o proprietário desligou e ligou a TV, a atualização
das configurações (versionCode local 9) também foi verificada: o novo launcher passou para o
primeiro plano, o serviço de acessibilidade Home dele estava ativado e vinculado, e o
proprietário confirmou de novo que o botão Início físico voltava para o novo launcher.
O APK instalado conferia com o SHA-256 do APK compilado localmente.

O núcleo daquele acréscimo local em `onServiceConnected()` foi:

```java
int boot = Settings.Global.getInt(getContentResolver(), "boot_count", -1);
android.content.SharedPreferences startup =
        getSharedPreferences("haier_startup", MODE_PRIVATE);
if (boot >= 0 && startup.getInt("last_home_boot", -2) != boot) {
    new android.os.Handler(android.os.Looper.getMainLooper()).postDelayed(() -> {
        if (startup.getInt("last_home_boot", -2) == boot) return;
        startup.edit().putInt("last_home_boot", boot).apply();
        startActivity(new Intent(this, MainActivity.class)
                .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK
                        | Intent.FLAG_ACTIVITY_RESET_TASK_IF_NEEDED));
    }, 8000);
}
```

Essas adaptações deveriam virar configuração opcional se forem implementadas no
launcher compartilhado. Não intercepte o Início globalmente nem force uma abertura na inicialização em
outras TVs. Uma implementação de produção também deveria considerar o desbloqueio atrasado
e um usuário que inicia um vídeo de propósito durante o boot; esses casos não foram
testados nesta sessão.

## Configurações é um serviço de sobreposição, não a RootActivity

Dois pontos de entrada tentadores estavam errados neste firmware:

- `android.settings.SETTINGS` resolvia para
  `com.haier.bluetooth.settings/.SettingsActivity` (só Bluetooth).
- `com.haier.tv.menusetting/.RootActivity` pertencia ao pacote legado de fonte/menu.
  Abri-la a partir do launcher levava o proprietário de volta à tela de fonte de sinal
  em vez das configurações completas.

A interface de configurações de verdade estava em **`com.haier.tv.menusetting.ui`**, um
pacote separado. O `SettingsService` exportado dele aceita o seguinte intent de
serviço comum; `command=0` é essencial:

```java
Intent settings = new Intent("com.haier.settings.intent.action.SettingsService")
        .setClassName("com.haier.tv.menusetting.ui",
                "com.haier.tv.menusetting.ui.SettingsService")
        .putExtra("command", 0);
context.startService(settings);
```

Um diagnóstico só por ADB para esse mesmo painel é:

```sh
adb -s <tv-ip>:5555 shell am startservice \
  -n com.haier.tv.menusetting.ui/.SettingsService \
  -a com.haier.settings.intent.action.SettingsService --ei command 0
```

Isso abriu uma sobreposição com **图像 / 声音 / 节能 / 系统** (Imagem / Som /
Economia de energia / Sistema). Voltar fechou a sobreposição e retornou à
tela inicial do CleanYourTV. A correção local direcionou o botão Settings do canto superior direito,
o item de configurações da TV nas configurações do launcher, a tecla de configurações do controle e a
linha de configurações da TV do painel rápido para uma única função auxiliar. O **botão do canto superior direito e o Voltar**
foram exercitados na atualização instalada; as outras rotas compartilham a função
mas não foram testadas individualmente com o controle físico.

O broadcast de nome parecido `com.haier.tv.menusetting` foi negado ao shell como
broadcast protegido. Ele é desnecessário: use o serviço exportado
no lugar. Nenhuma verificação de permissão ou de assinatura foi desativada.

## Aparência e atalhos de apps

A dock e um papel de parede estático usaram a configuração já existente do launcher. Um app
de vídeo local apareceu com um ID de pacote inesperado; o rótulo visível e a activity de
abertura dele foram conferidos antes de fixá-lo, e o primeiro bloco foi ativado com
navegação pelo D-pad para verificar que abria o app pretendido. Não presuma o nome do pacote
de um app a partir do rótulo visível.

Para esta plataforma, os valores de tema de TV ao vivo foram `live_tv_package` =
`com.droidlogic.droidlivetv` e `live_tv_action` = `android.intent.action.MAIN`.
Isso identifica uma rota de abertura; os cabos HDMI e a recepção do sintonizador não foram
testados individualmente.

Papéis de parede estáticos funcionam via
`/sdcard/Android/data/com.gathin.tvhome/files/wallpaper.jpg`; o seletor de papel de parede já
existente nas configurações do launcher pode escolher uma imagem ou nenhum papel de parede.
Use uma imagem escura e discreta para que o relógio e os rótulos dos apps continuem legíveis. Não há
necessidade de um serviço de papel de parede pela rede nem de fundo animado. Reiniciar o
launcher para recarregar um arquivo pode afetar o serviço de acessibilidade: depois de uma parada
forçada, verifique de novo se o serviço Home continua ativado e vinculado. A TV ficou
offline quando o proprietário a desligou. Depois de ligá-la novamente, o serviço
foi confirmado vinculado de forma independente, o papel de parede continuava visível em uma
captura de tela puxada, e o fluxo Settings do canto superior direito / Voltar passou de novo. O SHA-256 do arquivo
de papel de parede continuava igual ao da imagem original. Nenhum comando de reparo foi necessário
durante essa verificação posterior.

## Observações de pacotes no mesmo dia, não uma lista de debloat pronta para rodar

Os sete pacotes a seguir foram desativados com `pm disable-user --user 0`;
os dados e APKs deles foram mantidos. Educação, fitness e jogos só foram removidos
depois que o proprietário escolheu abrir mão desses recursos.

| Pacote | Função identificada | Estado original de ativação |
|---|---|---|
| `com.yunos.advert.service` | Serviço de publicidade | 1 (ativado explicitamente) |
| `com.haier.tv.modelintroduction` | Demonstração do produto | 1 |
| `com.yunos.tv.edu` | Educação | 1 |
| `com.health.aisportcoach` | Fitness | 0 (padrão do manifesto) |
| `com.nibiru.play` | Jogos de movimento / periféricos de jogo | 0 |
| `com.nibiru.alipaytv` | Pagamento em jogos | 0 |
| `com.haier.tv.speakingtest` | Aprendizado de inglês falado | 0 |

Os estados desativados sobreviveram a um reinício. Esta é **uma sessão**, não vários
dias de uso normal, então continua sendo uma observação de uma sessão. Para uma lista
executável, `examples/` tem uma para esta placa, de outra unidade no build
`PPR1.180610.011.20220314`:
[`examples/haier-hra962x2/`](../../../examples/haier-hra962x2/debloat.txt) desativa
seis desses sete pacotes (todos menos `com.health.aisportcoach`); o build aqui
é `PPR1.180610.011.20220620`, então leia aquela lista como um ponto de partida.
`com.yunos.tv.probe` foi identificado como **diagnóstico de rede** e mantido;
o nome por si só não era motivo para chamá-lo de telemetria. Os apps de vídeo existentes,
e os pacotes de transmissão, voz, entradas, Bluetooth e OTA foram mantidos. Manter um
pacote não prova que a transmissão, a voz ou o HDMI funcionam: eles não foram totalmente
testados. Nenhuma medição de desempenho controlada nem afirmação sobre anúncios dentro de apps/no boot
foi feita.

## Restaure o estado exato de antes da mudança

O estado original de `com.haier.tv.provision` era 0 (padrão do manifesto), então a
restauração correspondente é `pm default-state`, seguida da restauração do HOME
preferencial original:

```sh
adb -s <tv-ip>:5555 shell pm default-state --user 0 com.haier.tv.provision
adb -s <tv-ip>:5555 shell cmd package set-home-activity --user 0 \
  com.haier.tv.provision/.DefaultActivity
```

Restaure também `enabled_accessibility_services` e `accessibility_enabled` para os
valores salvos. Se uma chave não existia (`null`), apague-a em vez de
gravar a string literal `null`. Para cada pacote opcional acima, use
`pm enable --user 0 PACKAGE` quando o estado salvo era 1, ou
`pm default-state --user 0 PACKAGE` quando era 0. Releia os estados resultantes do HOME
e dos pacotes. Restaurar apenas os sete pacotes opcionais não desfaz
as mudanças separadas de HOME/acessibilidade.

Os scripts de recuperação tiveram a sintaxe verificada e foram exercitados com o `-WhatIf` do PowerShell
contra esta TV; uma reversão completa de verdade não foi executada. Nenhum IP de aparelho,
endereço MAC, UUID, número de série, dump bruto de configurações nem chaves de assinatura/ADB
estão incluídos neste relato.
