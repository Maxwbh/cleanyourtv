> Tradução para o português do Brasil de [docs/launcher.md](../launcher.md). Em caso de divergência, prevalece a página em inglês.

# O launcher

[Voltar ao README](../../README.pt-BR.md#o-launcher)

Uma pequena tela inicial nativa para Android TV: **cerca de 609 KB**, Java puro, feita para TVs com 1 GB de RAM.
Sem desfoque, sem vídeo, sem permissão de rede, sem serviços em segundo plano. Esta página traz os detalhes que o
README deixa de fora: configurações, idiomas, teclas do controle e como compilar você mesmo. Todas as chaves que um
tema pode definir estão em [`themes/README.md`](../../themes/README.md), e as opções desativadas por padrão, com
capturas de tela, estão em [`docs/switches.md`](switches.md).

## Quais TVs

A **TV** precisa do Android 8.0 (API 26) ou mais recente: `minSdk` é um piso definido na compilação em
[`launcher/app/build.gradle`](../../launcher/app/build.gradle), e o script de instalação consulta o
`ro.build.version.sdk` da TV antes de compilar; assim, um aparelho mais antigo recebe os dois números em vez de falhar
no `pm install` (veja em [Solução de problemas](TROUBLESHOOTING.md) o que resta para um aparelho assim).

## Compile você mesmo

São necessários o JDK 17 e a plataforma 34 do Android SDK. No macOS: `brew install openjdk@17 android-commandlinetools`
e `sdkmanager "platforms;android-34" "build-tools;34.0.0"`. No Linux, o script de instalação encontra
`~/Android/Sdk` e o `java` do seu PATH.

A compilação lê três propriedades do projeto. A primeira é `launcherApplicationId`
([`launcher/app/build.gradle`](../../launcher/app/build.gradle)), que vale `com.gathin.tvhome` quando não é
passada. Ela existe porque alguns firmwares só aceitam como Início um nome de pacote que esteja na lista de permitidos;
esses aparelhos são compilados com outro id - `com.ts.launcher` em Xiaomi do mercado chinês, `com.coocaa.tvhome` em uma
Coocaa. `launcher/build-and-install.sh` compila e instala o id padrão e também aceita outro:
`LAUNCHER_APPLICATION_ID=com.ts.launcher launcher/build-and-install.sh` (no equivalente em PowerShell,
`-LauncherApplicationId`) compila o APK com ele e o usa nas etapas seguintes - a verificação de início,
a passagem da tela Início, as concessões de acessibilidade - no lugar do padrão. É uma opção explícita, sem detecção: a
lista de permitidos é uma propriedade do launcher instalado, então nada distingue de antemão um aparelho da China de um
global. As classes não acompanham o id, então o componente é
`com.ts.launcher/com.gathin.tvhome.MainActivity`, e os scripts escrevem a classe por extenso quando os dois nomes
diferem. Compilar fora do script continua funcionando: `./gradlew assembleRelease -PlauncherApplicationId=<id>`
deixa o APK em `launcher/app/build/outputs/apk/release/app-release.apk`. As
[notas de dispositivos](../devices/) e a [Solução de problemas](TROUBLESHOOTING.md) informam o id que cada aparelho
desses exige.

A segunda é `bootListing`, `false` se não for passada. `BOOT_LISTING=1 launcher/build-and-install.sh` (no
equivalente em PowerShell, `-BootListing`) compila ativado o receptor `BOOT_COMPLETED` do launcher, que não faz nada,
para que o Launch Management da Hisense liste o launcher e ele possa ser ativado lá. Aparelhos Hisense `songshan` com
Android 11 precisam disso para que os assistentes do controle se vinculem depois de reiniciar; veja
[Solução de problemas](TROUBLESHOOTING.md).

A terceira é `launcherProcessName`, cujo padrão é `launcherApplicationId`. O único uso dela é a Xiaomi
MFTP0 (Android 9): o gerenciador de espera do firmware força a parada de todo processo cujo nome não tem dois-pontos,
então `-PlauncherProcessName=:home` executa o launcher em um processo privado `:home`, que sobrevive à espera
(#1434). Nesse aparelho, ela é combinada com o id do mercado chinês:
`./gradlew assembleRelease -PlauncherApplicationId=com.ts.launcher -PlauncherProcessName=:home`; a
[nota redmi-mitv-mftp0](../../examples/redmi-mitv-mftp0/debloat.txt) traz os detalhes. Os scripts de compilação
não a passam.

## Configuração

[`config.xml`](../../launcher/app/src/main/res/values/config.xml) define:

- a ordem do dock, os aplicativos ocultos e o pacote da TV ao vivo;
- as colunas (os blocos diminuem a partir de 5) e as fileiras abaixo do dock;
- um aplicativo de VPN opcional para o indicador de rede;
- `reduced_motion`, para TVs cuja GPU não dá conta.

Os temas definem as mesmas chaves, além de uma cor de fundo e um papel de parede.

## Configurações do launcher e a tela inicial padrão

Clique em **Configurações** para abrir as da própria TV. Mantenha OK pressionado nele para abrir o menu:

- **Configurações do launcher**. Com `launcher_settings_button`, um clique abre estas, e o menu
  deixa a linha de fora.
- **Configurações do fabricante**, quando a TV traz um aplicativo de configurações próprio ao lado do do Android -
  Xiaomi China, TCL/FFALCON e Fire OS estão em `settings_fallback_components` -, porque esse aplicativo tem páginas
  para as quais o do Android não tem linha, como Account & Security da Xiaomi, com a opção de ADB.
- **Cartões de módulo**, com `module_cards`.
- **Editar o dock**, com `dock_row`.
- **Reordenar apps**: pressione OK para selecionar um aplicativo, use as setas para movê-lo e Voltar para posicioná-lo; pressione Voltar novamente para concluir.
  Com `tile_menu` (ativado por padrão desde a 3.3), manter OK pressionado em um bloco oferece **Mover**, que já pega aquele aplicativo.
- **Reiniciar…** enquanto o `HomeKeyService` está em execução, que abre o menu de energia do sistema (um launcher não
  pode reiniciar a TV por conta própria).

**O menu do bloco.** Com `tile_menu` (ativado por padrão desde a 3.3), manter OK pressionado em um bloco - ou
pressionar a tecla Menu do controle - abre um pequeno menu: **Adicionar ao dock** em um bloco fora do dock,
**Substituir por outro app** em um que já está nele (ambos com `dock_row`), depois **Mover**, **Remover da tela
inicial** (com a biblioteca de aplicativos) e **Informações do app**, quando o firmware tem essa página. Adicionar ao
dock pede um lugar no dock e troca o aplicativo para lá; Substituir pede o aplicativo, e os dois trocam de lugar.
Voltar recua uma etapa e, na primeira etapa, sai do menu. Um lugar vazio do dock não tem menu.

**Editar o dock** (a linha do menu de Configurações, com `dock_row`) inicia o mesmo modo pela outra ponta: o foco
começa no dock, OK em um lugar esmaece os outros e o foco passa para a grade, onde OK em qualquer bloco troca
aquele aplicativo para o lugar escolhido e encerra o modo. As setas movem o foco como sempre, e um aplicativo sob OK
nunca é aberto enquanto o modo está ativo. Voltar recua uma etapa - da escolha do aplicativo para a do lugar, e depois
para fora do modo -, e é ao sair do modo que a nova ordem é salva; então Voltar duas vezes é uma saída sem troca.

A página do próprio launcher tem estas linhas, de cima para baixo:

- **Reordenar apps**, só com `launcher_settings_button`, igual à do menu.
- **Apps por fileira** 4, 5, 6 ou 7; **Fileiras abaixo do dock** de 0 a 3, quantas fileiras de blocos ficam visíveis
  sob a faixa do dock; **Opacidade da faixa do dock** 100%, 70%, 50% ou 30%. As duas últimas só têm efeito enquanto o
  dock é uma fileira própria (`dock_row`, ativado por padrão).
- **Relógio**: **Sistema** segue a configuração de 12 ou 24 horas da TV; **12 horas** ou **24 horas** define assim os
  relógios do launcher (a tela inicial e a proteção de tela Relógio), seja qual for a da TV (`clock_format` em um tema).
- **Papel de parede**: uma imagem da coleção do tema (ou o `wallpaper.jpg` dele), **Nenhum** ou **Padrão do
  tema**. Uma escolha mantém aquela imagem e interrompe a rotação até você escolher Padrão do tema, pressionar
  Seguir o tema ou enviar o tema de novo.
- **Animações** ativadas ou desativadas e, com elas ativadas, **Efeitos avançados** (elevação do bloco, zoom no ícone
  e transições suaves da cor ambiente; podem usar mais memória).
- **Abrir ao iniciar**, só com `open_on_start_choice`: Desativado ou um aplicativo que abre no lugar da tela inicial na
  primeira vez que ela aparece depois que a TV inicia. Uma vez por inicialização, então Home e Voltar ainda chegam ao launcher.
- **Seguir o tema (desfaz as escolhas feitas na TV)**, que limpa todas as escolhas acima. Enviar ou redefinir um tema
  também as limpa.
- **Tela inicial padrão** abre o seletor de tela inicial do Android, e **Configurações do sistema da TV**, a página de
  configurações da própria TV.

**Mudar a tela inicial padrão:** as Configurações do launcher e o bloco opcional Tela inicial padrão
(`show_home_settings_shortcut`) abrem o seletor de tela inicial do Android. Escolha o launcher original para deixar de
usar o CleanYourTV como tela inicial, ou o CleanYourTV para voltar. O launcher original precisa estar ativado; se o
script de instalação o desativou, execute antes o [script de restauração](../../README.pt-BR.md#restaurando-sua-tv). Algumas TVs
não oferecem seletor de tela inicial.

## Idiomas

Inglês, alemão, dinamarquês, espanhol, espanhol latino-americano, catalão, francês, russo, sérvio (latino), esloveno, polonês, tcheco, italiano, português,
turco, árabe, hebraico, chinês simplificado, chinês tradicional (Taiwan), tailandês, finlandês, vietnamita,
bengali, indonésio, norueguês bokmål, sueco, holandês, uzbeque (latino), ucraniano, japonês, coreano, asturiano, húngaro, grego e eslovaco. O launcher segue o idioma da TV. O Android 13+ permite defini-lo só para o
launcher: `tools/tv.py 'cmd locale set-app-locales com.gathin.tvhome --locales ca'`.

O hebraico espelha o layout:

- botões de menu à esquerda, data e relógio à direita, com a saudação acima;
- o dock e as fileiras de aplicativos começando à direita, com a navegação do controle correspondente;
- os ícones e nomes do seletor de entradas à direita;
- datas com o prefixo de mês ב (por exemplo, 19 באוקטובר).

| ![Tela inicial em hebraico: os botões à esquerda, a saudação, o relógio e a data à direita](../hebrew-home.png) | ![Dock e grade: as duas fileiras começam à direita](../hebrew-apps.png) |
|---|---|
| ![O menu Entradas: nomes e ícones das fontes à direita, o que não está conectado à esquerda](../hebrew-inputs.png) | ![A proteção de tela Relógio, a data sob a hora, à direita do centro](../hebrew-screensaver.png) |

A proteção de tela Relógio alinha a data e a hora à direita. O russo cobre todas as telas, inclusive fins de semana de
corrida, saudações de festivais e a data Shamsi. Os outros idiomas mantêm o layout original.

## Cartões de módulo

Qualquer aplicativo de TV pode declarar o próprio bloco (nome, legenda, brilho). O launcher pergunta uma vez por
aplicativo, mantém o cartão oculto por padrão e lembra a resposta para a chave de assinatura e o nome do cartão daquele
aplicativo. Mantenha OK pressionado em Configurações e escolha Cartões de módulo para mudar de ideia. Como criar um:
[`docs/modules.md`](modules.md); o contrato: [`docs/specs/card.md`](specs/card.md). Há cartões prontos em
[`addons/`](../../addons/), e [cleanyour.tv/addons](https://cleanyour.tv/addons) mostra juntos os temas, as opções e os
complementos.

## Proteção de tela Relógio

Escolha "Relógio" nas configurações de proteção de tela da TV, ou por ADB:

```bash
tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream; settings put secure screensaver_enabled 1'
```

## Teclas do controle

- Um serviço de acessibilidade opcional mantém o botão **Input** do controle funcionando no Google TV
  (`INPUT_KEY_SERVICE=1` na instalação). O instalador o procura como o componente completo sob o application id
  que está instalando (`<id>/.InputKeyService` ou `<id>/com.gathin.tvhome.InputKeyService`), de modo que uma entrada
  que outra cópia deixou em `enabled_accessibility_services` (um build com outro application id) não conta como o
  assistente deste build já ativado: o componente do pacote solicitado é acrescentado ao lado dela.
- Ele pode trazer de volta outros botões a que só o launcher original respondia, como o botão **YouTube**
  (`app_keys` e `input_key_keycodes`, em config.xml ou em um tema; `HOME_KEY_SERVICE=1` também lê `app_keys`).
- Um prefixo `hold:` em uma entrada de `app_keys` dá àquele botão um segundo aplicativo: um toque normal abre o
  aplicativo sem prefixo, e segurar por meio segundo abre o de hold (por keycode ou `hold:scan:...`). Uma entrada pode
  indicar uma activity (`package/.Activity`), como a barra rápida de um complemento, em vez da entrada de abertura do
  aplicativo. Um prefixo `front:` define o que um toque abre enquanto o aplicativo daquele botão já está em primeiro
  plano. Isso exige o `HomeKeyService` vinculado (`HOME_KEY_SERVICE=1`); nesse caso, o `InputKeyService` o acompanha.
- No lugar de um aplicativo, uma entrada de `app_keys` pode indicar uma ação: `back`, `home`, `recents`, `mute`, `sleep`
  (espera, Android 9 e mais recentes), `screensaver`, `settings`, `wifi`, `library` (a tela inicial com a biblioteca de
  aplicativos aberta, para o botão Apps de um controle; exige `app_library`), `ignore` (o botão não faz nada) ou
  `notifications` (o painel de notificações do sistema: o painel do Google TV com os blocos de saída de áudio e Wi-Fi);
  assim, um botão colorido sem uso pode silenciar a TV ou, ao ser mantido pressionado, colocá-la em espera.
  `action:<intent action>` inicia essa ação de intent, para uma tela do fabricante que se fecha sozinha se não for aberta
  por ela, como o painel de imagem da TCL (`action:android.settings.DISPLAY_SETTINGS`).
- `HOME_KEY_SERVICE=1` também corrige sticks cuja tecla Início envia ALL_APPS e abre as Configurações pelo botão de
  **engrenagem** do controle, mesmo um que o Android não mapeia (scancodes ou keycodes em config.xml).
- Com `settings_key_panel`, a engrenagem abre um [pequeno painel de configurações rápidas](../quick-settings-panel.jpg)
  sobre a tela inicial ou qualquer aplicativo: configurações da TV, Imagem, Rede, Apps e Configurações do launcher.

O formato completo de `app_keys` está na [tabela de chaves de `themes/README.md`](../../themes/README.md), e o passo a passo de captura e configuração está no [Guia de teclas do controle](remote-keys.md).

### Um atalho para a luz de fundo e o brilho da própria TV

Em algumas TVs, a ação de intent `android.settings.DISPLAY_SETTINGS` abre o painel de imagem, com luz de fundo e
brilho. Veja o que a sua faz com ela:

```sh
TV_HOST=<tv ip> tools/tv.py 'am start -a android.settings.DISPLAY_SETTINGS'
```

Se o painel de imagem abrir, há três maneiras de deixá-lo à mão:

- **O painel de configurações rápidas**: a linha Tela (Display) dele inicia essa ação. `settings_key_panel` abre o
  painel pela engrenagem do controle, e `settings_button_panel`, pelo botão Configurações da tela inicial.
- **Um botão sobrando no controle**: `action:android.settings.DISPLAY_SETTINGS` em `app_keys`, como acima.
- **Um bloco na tela inicial**: um app muito pequeno seu, sem permissões. A única activity dele tem a categoria
  `LEANBACK_LAUNCHER` e o tema `@android:style/Theme.NoDisplay`, o app tem um `android:banner` para o bloco, e o
  `onCreate` é:

  ```java
  super.onCreate(state);
  startActivity(new Intent(Settings.ACTION_DISPLAY_SETTINGS).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK));
  finish();
  ```

O bloco foi testado em uma CHIMEI 4K Smart TV (KTC `elliniko`, Google TV 14, `UKN4.250714.142`): OK abre o painel
sobre a tela inicial e Voltar retorna a ela. As outras duas maneiras não foram testadas nesse aparelho. A ação varia
conforme o firmware: em algumas TVs Xiaomi ela abre uma tela vazia. Para escurecer abaixo do mínimo da própria TV, ou
em horários programados, use o [complemento Brightness](../../addons/brightness/README.md).

## Navegação e imagens

Cima e Baixo movem uma fileira. Os botões do topo nunca caem nos blocos, e Baixo a partir deles volta para o
bloco do dock de onde você veio. O último aplicativo em foco é lembrado, e instalar ou remover um aplicativo atualiza
os blocos enquanto a tela inicial está aberta. Os banners dos aplicativos são carregados em xhdpi ou melhor, para que
interfaces de TV de baixa densidade não os reduzam antes do zoom de foco.
