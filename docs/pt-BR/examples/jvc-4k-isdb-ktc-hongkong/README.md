> Tradução para o português do Brasil de [examples/jvc-4k-isdb-ktc-hongkong/README.md](../../../../examples/jvc-4k-isdb-ktc-hongkong/README.md). Em caso de divergência, prevalece a página em inglês.

# JVC 4K ISDB TV (KTC `hongkong`, Android TV 11): Google TV mantido, o launcher no botão Início

JVC fabricada pela KTC, produto `KTC_JVC_4K_ISDB_22GV1`, dispositivo `hongkong`, MediaTek m7632, Android TV
11 (SDK 30) com o launcher Google TV, build `RTM7.230903.140`, sintonizador ISDB-T. Espaço de usuário de 32
bits (`armeabi-v7a`), cerca de 1,8 GB de RAM. Feito por ADB de rede em 2026-11-13 em um aparelho, com uma
reinicialização depois, e então usado todos os dias até 2026-11-24 (11 dias) sem problemas encontrados.
Mesma placa da [lista da Philips 65PQT8169](../../../../examples/philips-65pqt8169/debloat.txt), que desativa o launcherx e o
setupwraith; este aparelho mantém os dois.

## Conectar

Aqui não há Depuração sem fio: só Developer options > USB debugging (Opções do desenvolvedor → Depuração
USB) já abre a porta 5555 na rede, e ela volta depois de uma reinicialização enquanto a opção continuar
ligada. A TV pergunta uma vez se deve permitir a chave do computador.
Quando terminar: revogue as autorizações de depuração USB, desligue a Depuração USB e as Opções do
desenvolvedor e depois confira com `tools/adb-closed.py <tv ip>`.

## A lista

[`debloat.txt`](../../../../examples/jvc-4k-isdb-ktc-hongkong/debloat.txt) desativa 3 pacotes: Play Games, Play Movies e a proteção de tela do modo
ambiente do Google. Antes de desativar o modo ambiente, escolha outra proteção de tela, ou a TV fica sem a
que está selecionada: a básica `Colors` funciona, e o relógio do launcher (tela inicial) também (abaixo).

O Assistente (`com.google.android.katniss`) e o TalkBack também foram desativados, e este firmware reativou
os dois na inicialização seguinte. A causa não foi encontrada, então eles estão comentados na lista.

## Launcher: redirecionamento da tela Início, Google TV mantido

O proprietário queria a antena, as entradas, a transmissão (casting) e o controle pelo celular intocados,
então o Google TV (launcherx) e o setupwraith continuam ativados e o Google TV continua sendo a tela Início que o
Android resolve. O novo launcher assume o botão Início por meio do `HomeKeyService` com
`stock_home_redirect`, e `key_filter` desligado ([`config.json`](../../../../examples/jvc-4k-isdb-ktc-hongkong/config.json)):

1. Compile o launcher e instale-o. Este aparelho foi feito à mão, antes de a #4161 ensinar o
   `launcher/build-and-install.sh` a manter a tela Início original com
   `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1`: o APK foi compilado com
   `./gradlew --no-daemon assembleRelease` em `launcher/` e instalado com
   `adb install --user 0`, sem `-g` e sem nenhuma permissão extra concedida. O caminho pelo script também
   deve funcionar, mas não foi executado aqui; ele também instala para todos os usuários (este aparelho tem
   um segundo perfil inativo), concede localização e ainda envia `set-home-activity`, que o launcherx supera
   neste aparelho.
2. Envie as configurações: `TV_HOST=<tv ip> tools/theme.sh examples/jvc-4k-isdb-ktc-hongkong`.
3. Ligue o assistente: Settings > Accessibility > Home button (Configurações → Acessibilidade). Esse é o
   único serviço de acessibilidade ativado; `InputKeyService`, o listener de notificações e
   `restore_key_services` continuam desligados.

Verificado neste aparelho:

- `dumpsys input` lê `InputFilterEnabled: false` com o assistente vinculado, antes e depois da
  reinicialização, então o assistente não filtra teclas, e o volume mantido pressionado continua subindo.
- Abrir a tela inicial do Google TV manda a TV para o novo launcher; Início a partir de apps e das
  Configurações também o abre.
- O proprietário então conferiu o volume mantido pressionado, Configurações e Input, a antena, HDMI e CEC, a
  transmissão a partir de um celular, o controle pelo celular, o Bluetooth e a reprodução nos apps de
  streaming, tudo funcionando, e reiniciou uma vez com o mesmo resultado. O aparelho foi então usado todos
  os dias por 11 dias sem nada quebrar, e desligado da tomada várias vezes nesse período: depois de cada
  inicialização a frio, ele voltou com o redirecionamento e tudo funcionando.

Não verificado de propósito: o caso que `themes/README.md` descreve para `stock_home_redirect` com
`key_filter` desligado, em que Início é pressionado enquanto a tela inicial do Google TV já está à frente
(não apareceu no uso diário).

Proteção de tela: o proprietário escolheu o `ClockDream` do launcher
(`settings put secure screensaver_components com.gathin.tvhome/.ClockDream`). Ele pertence ao pacote do
launcher, então escolha outra proteção de tela antes de desinstalar o launcher.

## Desfazer

Desligue o assistente do botão Início em Settings > Accessibility (Configurações → Acessibilidade), volte a
usar uma proteção de tela de outro pacote e desinstale o launcher (`pm uninstall --user 0 com.gathin.tvhome`).
O Google TV nunca foi desativado, então a tela Início volta direto para ele. Depois:

```bash
TV_HOST=<tv ip> tools/restore.sh examples/jvc-4k-isdb-ktc-hongkong/debloat.txt com.google.android.apps.tv.launcherx
```

Para ter o modo ambiente de volta como proteção de tela, ative-o primeiro e depois selecione
`com.google.android.apps.tv.dreamx/.service.Backdrop`.
