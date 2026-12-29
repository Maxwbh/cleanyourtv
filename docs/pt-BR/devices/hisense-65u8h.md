> Tradução para o português do Brasil de [docs/devices/hisense-65u8h.md](../../devices/hisense-65u8h.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 65U8H (wuyishan): a passagem do Início e a lista testada

Relato de proprietário sobre um Hisense 65U8H dos EUA. A lista de pacotes testada fica em
[`examples/hisense-65u8h/debloat.txt`](../../../examples/hisense-65u8h/debloat.txt); aqui está o
comportamento do firmware em torno dela, em especial quem é dono do Início e do Wi-Fi salvo. Os 26 pacotes
foram aplicados em 2026-11-02, o aparelho foi reiniciado duas vezes e usado assim até 2026-11-21.

| Identificador | Valor observado |
|---|---|
| Modelo comercial | Hisense 65U8H (EUA) |
| Modelo / dispositivo do produto no ADB | `SmartTV 4K FFM` / `wuyishan` |
| Placa | MediaTek MT9900 (`mt5895`), `armeabi-v7a`, 2 GB de RAM |
| Android | Google TV / Android 11, SDK 30, build `RTT2.211209.001` / `00.00.00.56` |
| Interface | 1920x1080 com densidade 320, sem override de `wm size` ou `wm density` |
| Home original | `com.google.android.apps.tv.launcherx/.home.HomeActivity` |
| TV ao vivo e HDMI | `com.mediatek.wwtv.tvcenter/.LiveTVMainActivity` |
| Menu de entradas | `com.vt.tv.input/.view.activity.MainActivity` |

## Passagem do Início

`cmd package set-home-activity` imprimiu `Success` enquanto `launcherx` estava ativado, mas o Início continuava
resolvendo para `launcherx`. Depois de desativar `launcherx`, a `.RecoveryActivity` do `setupwraith` virou o Início
(prioridade 1), então ele também precisou sair.

O `setupwraith` também era dono da rede Wi-Fi salva: `dumpsys wifi` mostrava só o `cname` dele. A rede
foi primeiro esquecida e conectada de novo em Configurações, e depois disso o dono passou a ser `com.android.tv.settings`.
Desativar o `setupwraith` então deixou de apagar a rede, e a TV continuou no Wi-Fi e no ADB. Com
os dois pacotes desativados, o Início resolveu para `com.gathin.tvhome/.MainActivity` e sobreviveu a dois reinícios;
o log de boot mostra `FallbackHomeCustomizer` e depois o launcher.

O AirPlay nativo continuou funcionando depois que o `setupwraith` foi desativado, testado a partir de um aparelho Apple. Isso difere
do [relato do U7 wutaishan](../../../examples/hisense-u7-wutaishan/debloat.txt), em que o AirPlay para
junto com o assistente de configuração. Chromecast, Miracast e a proteção de tela do Google TV também funcionaram.

## A lista

26 pacotes, em três lotes com uma captura de tela entre cada um, depois dois reinícios. A lista de desativados era
idêntica após o reinício, e o aparelho foi então usado até 2026-11-21. Nada foi desinstalado.
A lista compartilhada mantém os seis apps de streaming comentados, como pede a política do mantenedor, então ela
desativa 20 por padrão; neste aparelho os seis estavam desativados.

- Rastreamento: `com.hisense.evservice` (ACR), `android.autoinstalls.config.google.gtvpai` (PAI),
  `com.google.android.partnersetup`, `com.google.android.feedback`,
  `com.google.android.syncadapters.calendar`.
- Loja, primeira execução e pré-instalados: `com.hisense.storemode`, `com.hisense.fte`, `com.vt.eula`,
  `com.google.android.onetimeinitializer`, `com.hisense.hibrowser`, `com.hisense.tv.protector`
  (DeviceAssistant), `com.vt.tv.mediacenter` (central de mídia USB), `com.android.printspooler`,
  `com.android.dreams.basic`, `com.google.android.youtube.tvmusic`.
- Assistentes de voz: `com.google.android.katniss`, `com.google.android.tv.assistant`,
  `com.hisense.alexa`.
- DLNA: `com.hisense.tv.dlna`.
- Apps de streaming não usados nesta casa, comentados na lista compartilhada: `com.amazon.amazonvideo.livingroom`,
  `com.hulu.livingroomplus`, `com.wbd.stream`, `com.tubitv`, `tv.pluto.android`, `com.haystack.android`.
- Assistente de configuração: `com.google.android.tungsten.setupwraith`.

Já desativados de fábrica: Netflix, Disney+, filmes do Google TV, Play Games e
`net.vidaatv.android.tv`.

Mantidos: todos os pacotes de entrada e middleware `com.mediatek.*`, `com.vt.tv.input`, a família smartsense/AIoT
(`com.hisense.tv.smartsense`, `com.vt.tv.smartsense.ui`, `com.vt.tv.aiot`, `com.vt.tv.aipq`), Play
Store/Services, o teclado, os serviços de Bluetooth/controle remoto, OTA, Chromecast (`mediashell`), Miracast,
AirPlay/HomeKit, a proteção de tela (`dreamx`), YouTube TV, Twitch e Jellyfin.

## Controle remoto, volume e tela

- A tecla Input abre o menu Inputs do launcher nativamente através de `com.vt.tv.input`; não é preciso assistente de teclas.
- O botão do YouTube é o keycode 265 (scancode 246) e a engrenagem é o keycode 83 (scancode 512). Com
  `launcherx` desativado, eles não fazem nada. `HOME_KEY_SERVICE=1` com `app_keys` e
  `settings_key_keycodes` abriu o painel de configurações rápidas da engrenagem, mas o botão do YouTube continuou sem
  abrir e a rampa de volume ao manter pressionado caiu para um passo por toque. O assistente foi removido e a rampa
  voltou, então nenhum assistente de teclas é usado. É a mesma troca da
  [nota sobre repetição de tecla do TCL G09](tcl-55p71b-g09-key-repeat.md).
- A pílula de Wi-Fi mostra "Wi-Fi", não o SSID, porque a Localização do Android está desligada; ativar a Localização
  revela o nome da rede.
- `wm size` é 1920x1080 e `wm density` 320, sem override.

## Não testado

- Transmissão a partir de um celular, reprodução de sinal HDMI e CEC não foram testados além da listagem no menu Inputs de
  HDMI 1-4, AV e Live TV.
- Nenhuma restauração completa foi executada depois que a lista se estabilizou.
- As capturas de tela e os comandos exatos ficam privados e não são commitados.
