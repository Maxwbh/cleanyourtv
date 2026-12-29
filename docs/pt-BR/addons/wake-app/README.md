> Tradução para o português do Brasil de [addons/wake-app/README.md](../../../../addons/wake-app/README.md). Em caso de divergência, prevalece a página em inglês.

# Open on wake (Inicialização automática)

Abre o app que você escolher toda vez que a tela acende, para que a TV acorde direto no YouTube, no seu app de TV
ao vivo ou no que você assiste primeiro, em vez da tela inicial. Separado do launcher.

Pacote `io.github.luyzfernando08.wakeapp`. Em português do Brasil ele aparece como **Inicialização automática** (em inglês: **Open on
wake**). Na tela Início do cleanyourtv também é um cartão de módulo, **Inicialização automática**, que abre suas configurações.

## Configurações

Abra o cartão (ou o bloco do próprio app). OK em uma linha muda o valor:

| Configuração | Opções |
|---|---|
| Inicialização automática | ativada (padrão), desativada |
| App | abre uma grade com todos os apps que um launcher mostraria, exceto telas iniciais; OK em um deles o escolhe. No começo nenhum está escolhido, então nada abre até você escolher |
| Link | aparece só quando há um definido (veja abaixo); OK o apaga |
| Atraso na inicialização | 0 s (padrão), 3 s, 5 s, 10 s, 15 s |
| Testar agora | abre o app escolhido uma vez |

Escolher outro app apaga o link, já que um link pertence ao app para o qual foi feito.

Telas iniciais (qualquer launcher, inclusive o do cleanyourtv) ficam fora da lista e nunca são abertas, mesmo que uma
seja definida pelo script de instalação: acordar em um launcher que abre o app que abre o launcher entraria em loop.

Nada abre em uma tela que acende e apaga de novo dentro da espera, nem duas vezes em 5 segundos. Depois de
reiniciar, o app abre com 8 segundos de atraso, para que a tela inicial já esteja aberta e não o cubra.

Um box ligado por HDMI é mais lento que uma TV com Android embutido: a tela dele acende antes de a TV ter ligado e
trocado para aquela entrada, então alguns segundos de espera dão tempo para a TV antes de o app iniciar (em um
Mi Box S a TV levou cerca de sete segundos). Se usado junto com o Efeito de TV analógica (TV Static), defina a espera com a duração
dele ou um pouco mais, para que o app abra depois do efeito.

## Abrir em um link (um canal, um vídeo)

Alguns apps aceitam um endereço e abrem nele: o app do YouTube, um vídeo ou playlist; um app de TV ao vivo, um canal.
Isso é definido por um computador, porque o controle remoto da TV é um péssimo teclado:

```powershell
addons\wake-app\build-and-install.ps1 -TvHost 192.168.1.50 -App com.google.android.youtube.tv -Link 'https://www.youtube.com/watch?v=VIDEO_ID'
```

```sh
TV_HOST=192.168.1.50 addons/wake-app/build-and-install.sh --app <package> --link '<address>'
```

O app recebe um `VIEW` simples para esse endereço e nada mais. Se não aceitar o endereço, o app abre normalmente.
Qual endereço cada app entende é assunto do próprio app e não é verificado aqui.

## Instalação

JDK 17 e Android SDK 34, como no launcher, e o `tools/venv` do README principal. Os scripts `gradlew`
reutilizam o wrapper do Gradle fixado do launcher com esta pasta como projeto.

```sh
TV_HOST=192.168.1.50 addons/wake-app/build-and-install.sh
TV_HOST=192.168.1.50 addons/wake-app/build-and-install.sh --uninstall
```

```powershell
powershell -ExecutionPolicy Bypass -File addons\wake-app\build-and-install.ps1 -TvHost 192.168.1.50 [-App <package>] [-Link <address>] [-Uninstall]
```

Depois pressione Home e responda **Mostrar cartão** se quiser o cartão; Manter oculto deixa um bloco de app comum.

## Permissões

- **Serviço em primeiro plano** (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`): o `WatchService` mantém
  registrado um receiver para `SCREEN_ON` e `SCREEN_OFF`, que o Android entrega apenas a receivers registrados em
  tempo de execução, nunca pelo manifesto. Ele não faz mais nada: sem polling, sem wake lock. Sua notificação fica
  em um canal de importância mínima.
- **Iniciar com o sistema** (`RECEIVE_BOOT_COMPLETED`): para iniciar o serviço de novo depois de reiniciar e abrir o
  app uma vez nesse momento. Em aparelhos TCL, o script de instalação também permite o app-op `APP_AUTO_START`.
- **Exibir sobre outros apps** (`SYSTEM_ALERT_WINDOW`), concedida pelo script de instalação com `appops`: o Android 10
  e posteriores só deixam um app abrir a tela de outro app em segundo plano quando ele tem essa permissão. O app não
  desenha nenhuma janela de sobreposição. No Android 9 ela não é necessária. No Android 10 e posteriores, sem ela nada
  abre: em uma Philco (Android 14) com a permissão revogada, a tela acendeu e o app continuou fechado; com ela
  concedida, o app abriu. O script de instalação a concede; se você instalar o APK de outra forma, execute
  `adb shell appops set io.github.luyzfernando08.wakeapp SYSTEM_ALERT_WINDOW allow`.
- **Lista de apps**: uma entrada `<queries>` para apps de launcher, para que o seletor possa listá-los. Sem `QUERY_ALL_PACKAGES`.
- Sem rede, sem permissão de armazenamento, nada coletado. As configurações ficam nas preferências privadas do app.
- **`WatchService`** é exportado apenas para quem tem `WRITE_SECURE_SETTINGS`, que o shell do adb tem e apps comuns
  não conseguem obter, então o script de instalação pode iniciá-lo e definir o app e o link, e nada mais pode.
- **`SettingsActivity`** (exportada) é o bloco do app e o cartão de módulo.

## Testado em

- Xiaomi Mi Box S (MIBOX4, Android TV 9), com o launcher de referência 3.1: o seletor e o cartão de configurações
  com o controle real; a abertura do app escolhido, sozinho, depois que a tela apagou e acendeu de novo (standby,
  acordado com o controle); um link: o app do YouTube abriu direto na tela de um vídeo, não na sua página inicial. Um
  launcher escolhido pelo script de instalação é recusado. Não testado: uma inicialização (o atraso de 8 segundos)
  nem um link para um canal de TV ao vivo.
- Philco Smart TV da Skyworth (sunnyvale, MediaTek, Android TV 14), launcher 3.1: a abertura do tinyCam, sozinho, ao
  acordar do standby, e a não abertura com a permissão de sobreposição revogada (veja Permissões). Não testado em um aparelho TCL.
