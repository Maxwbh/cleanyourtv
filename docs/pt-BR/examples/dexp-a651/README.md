> Tradução para o português do Brasil de [examples/dexp-a651/README.md](../../../../examples/dexp-a651/README.md). Em caso de divergência, prevalece a página em inglês.

# DEXP A651 (Changhong AI PONT, longshan), Android TV 14

Uma unidade, firmware `UKNV.260518.001`, mercado russo, Wi-Fi.

## Ao ligar, cai na TV ao vivo

O firmware inicia `com.mediatek.wwtv.tvcenter` a cada boot. `power_on_home` com `HOME_KEY_SERVICE=1`
o manda de volta para a tela Início (conferido após um reinício), mas, com o `HomeKeyService` vinculado, manter o
volume pressionado para cima ou para baixo move um passo por toque: a mesma troca de
[tcl-55p71b-g09-key-repeat.md](../../devices/tcl-55p71b-g09-key-repeat.md). Limpar
`enabled_accessibility_services` traz a subida progressiva de volta. A TV testada mantém a subida progressiva
e abre a tela Início com o botão Home.

## RuStore

A RuStore vem pré-instalada pelo `com.homwee.upgrade` na versão 1.36, que mostra "Здесь пока нет приложений"
sem mais nada no menu. Reativar `com.homwee.upgrade` não mudou isso; instalar o
`RuStoreTV.apk` atual do rustore.ru por cima (mesmo certificado de assinatura da RuStore, `pm install -r`)
trouxe o catálogo de volta. Mantenha o `com.homwee.upgrade`, já que ele é o instalador da RuStore.

## Outras notas

- Candidatos a Home: o tvlauncher original, `com.android.tv.settings/.system.FallbackHome` e qualquer app de
  usuário que declare HOME (o Movix, `com.ertelecom.domrutvstb`, declara).
- `com.homwee.factory/com.gdch.hotel.ui.ProtocolActivity` aparece sozinho no log de boot; ele não foi aberto.

## Também testado: Hyundai AI PONT

Uma segunda unidade com a mesma placa e o mesmo firmware, vendida como Hyundai. O número do modelo comercial
não foi registrado. Estas são observações de um único dia, 2026-11-02, não um teste de vários dias.

| Campo | Valor observado |
|---|---|
| `ro.product.model` / device | `AI PONT` / `longshan` |
| Fabricante | `Changhong` |
| Android / API | 14 / 34 |
| Firmware | `UKNV.260518.001` |
| RAM | `MemTotal: 1824352 kB`, cerca de 1,8 GB |
| Tamanho de exibição do Android | override de 1920 x 1080 sobre um tamanho físico de 3840 x 2160 |
| Rede | Wi-Fi |
| Home original | `com.google.android.tvlauncher/.MainActivity` |

A lista inteira foi aplicada com `tools/disable.ps1`, depois `launcher/build-and-install.ps1` passou a tela Início e
desativou o launcher original. Todos os pacotes listados e `com.google.android.tvlauncher` continuaram
desativados após um reinício, e a tela Início continuou em `com.gathin.tvhome`. `com.cltv.fast` estava ativado nesta
unidade e foi deixado assim.

- Os candidatos a tela Início eram os mesmos dois acima, e o setupwraith era dono da rede Wi-Fi salva, então ele
  continuou ativado.
- Cerca de 12 segundos depois de `sys.boot_completed`, o launcher estava na frente, não a TV ao vivo, com
  `power_on_home` desligado. Isso foi após um reinício por software; um ligar a frio não foi verificado.
- YouTube e Configurações abriram, e a tela Início voltou de ambos. O proprietário experimentou o controle real e
  relatou que tudo funcionava, sem registro botão a botão.
- Com `com.google.android.backdrop` desativado, `screensaver_components` ainda apontava para ele, então foi
  definido como o Clock do launcher, como em `docs/launcher.md`. Não se observou a proteção de tela iniciar.
- Não verificados: vários dias de uso, Chromecast ou uma atualização de firmware.

## Também testado: Hyundai H-LED50QBU7500 (Changhong `DVB95ML`, longshan)

Uma unidade comercial cujo número de modelo foi registrado, limpa em 2026-11-20 e usada por três dias.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Hyundai H-LED50QBU7500 |
| Fabricante / produto | `Changhong` / `DVB95ML` |
| Modelo Android / device | `AI PONT` / `longshan` |
| Android / API | 14 / 34 |
| Firmware | `UKNV.260518.001` |
| Home antes | o FLauncher do proprietário, com `com.google.android.tvlauncher` já desativado por ele |

- A lista inteira foi aplicada com `tools/disable.sh`; tudo continuou desativado após um reinício.
- `launcher/build-and-install.sh` com `STOCK_LAUNCHER=me.efesser.flauncher` passou a tela Início para o launcher de
  referência; a tela inicial de terceiros do proprietário foi desativada e desinstalada a pedido dele.
  Ligar a frio cai na tela Início, conferido ao longo de três dias.
- Controle por voz: o proprietário tinha desativado `com.google.android.tv.remote.service` meses antes.
  O Assistente abria, mas não ouvia nada: o katniss registra `AudioProviderSource is null` e a interação
  termina com `EMPTY_QUERY` / `NO_SPEECH_DETECTED`. `pm enable com.google.android.tv.remote.service` trouxe a
  voz de volta; ele continua ativado.
- Com `com.google.android.backdrop` desativado, `screensaver_components` ainda apontava para ele; foi definido
  como o Clock do launcher, como em `docs/launcher.md`.
- Três dias de uso diário: voz, repetição do volume mantido pressionado (nenhum assistente de teclas estava
  ativado), os apps do dock, Chromecast e espelhamento de tela funcionaram. Nenhuma atualização de firmware
  chegou, então o efeito do OTA sobre a lista continua sem verificação.
