> Tradução para o português do Brasil de [docs/devices/master-g-2k-smart-tv.md](../../devices/master-g-2k-smart-tv.md). Em caso de divergência, prevalece a página em inglês.

# Master-G 2K Smart TV (KTC `jagalchi`, Android 14): uma sessão de Google TV no mesmo dia

Uma sessão relatada pelo dono em 2026-10-22, feita com o prompt por Wi-Fi a partir de um PC com Windows. É uma
nota, não uma lista de vários dias: tudo abaixo foi desativado e verificado de uma só vez, mais uma
reinicialização. Um `debloat.txt` virá depois que o aparelho tiver sido usado por alguns dias.

| Campo | Valor observado |
|---|---|
| Marca / fabricante | `MASTER-G` (marca de varejo, vendida no Chile) / `KTC` |
| String do modelo | `2K SMART TV`, device `jagalchi`, product `KTC_MASTER_G_2K_SA_25GV1` |
| Sistema | Google TV no Android 14 (SDK 34), `armeabi-v7a`, 1280x720 a 213 dpi |
| Firmware | `MASTER-G/KTC_MASTER_G_2K_SA_25GV1/jagalchi:14/UKN4.250714.046/13878873:user/release-keys` |
| Pacotes | 147 (139 de sistema, 8 de usuário) |
| Rede | Wi-Fi |

## ADB

- A porta 5555 estava aberta assim que a Depuração USB foi ligada; o primeiro `adb connect` respondeu
  `failed to authenticate` e o aviso "Allow USB debugging?" então apareceu na TV. A Depuração sem fio também
  estava ligada e anuncia uma segunda porta aleatória, que o `adb connect` não conseguiu usar sem parear.
- O `adb install` do launcher (tela inicial) funcionou normalmente (sem diálogo de confirmação).

## Troca do Início

- Launcher original: `com.google.android.apps.tv.launcherx` (prioridade HOME 2). Pretendentes a HOME no aparelho:
  `launcherx`, `com.google.android.tungsten.setupwraith/.RecoveryActivity`, o launcher e
  `com.android.tv.settings.system.FallbackHome`.
- `cmd package set-home-activity` imprimiu `Success` e o Início continuou abrindo o Google TV.
- Com apenas o `launcherx` desativado, o Início caiu na `RecoveryActivity` do `setupwraith` (abriu a última tela
  das Configurações). Desativar também o `setupwraith` deu o Início ao launcher.
- A rede Wi-Fi salva pertencia ao `setupwraith` (`cname=com.google.android.tungsten.setupwraith` no
  `dumpsys wifi`). Primeiro o dono esqueceu a rede e se conectou de novo nas Configurações, depois disso o dono
  dela passou a ser `android.uid.system:1000`, e só então o `setupwraith` foi desativado; a TV continuou no Wi-Fi.
  É a mesma manobra de segurança do Início de `aipro2k` e `tcl-75qm751g-qm7`.
- Conferido após reinicialização: nada se reativou sozinho, e o launcher continuou como Início.

## O que foi desativado (`pm disable-user --user 0`, nada desinstalado)

- Troca do Início: `com.google.android.apps.tv.launcherx`, `com.google.android.tungsten.setupwraith`.
- Serviços de anúncios/ML do Android 14: `com.android.adservices.api`,
  `com.android.ondevicepersonalization.services`, `com.android.federatedcompute.services`.
- Escolha do dono: `com.electronic.manual` (o manual na TV), `com.google.android.play.games` e os aplicativos que
  o dono não usa (Prime Video, Netflix, Mercado Play, iQIYI, Jellytelly).

## Deixados em paz de propósito

- Receptor de Chromecast (`com.google.android.apps.mediashell`), a Play Store, as atualizações de firmware, o
  assistente de voz (`com.google.android.katniss`, ligado ao microfone do controle), o aplicativo de TV ao vivo
  `com.mediatek.wwtv.tvcenter.plus` (`live_tv_package` do launcher) e o reprodutor de mídia
  `com.mediatek.wwtv.mediaplayer`.
- Pacotes de fábrica da KTC, nunca abertos nem desativados: `com.ktc.tv.factory`, `com.ktc.serialport`.
- Já desativados de fábrica: `com.cltv.hybrid`, `fusion.android.tv.demo`,
  `com.mediatek.wwtv.tvcenter.overlay`, `com.mediatek.tvinput.overlay`. `com.android.tv.settings` também aparece em
  `pm list packages -d`, mas as Configurações abrem normalmente.

## Configuração do launcher usada

Dock: `com.google.android.youtube.tv`, `com.disney.disneyplus`, `com.wbd.stream`, `cl.movistarplay`;
`live_tv_package` e o aplicativo oculto `com.mediatek.wwtv.tvcenter.plus`. Verificado com capturas de tela (dock,
grade, Configurações, pílula do Wi-Fi). A troca de entrada HDMI pela pílula Inputs não foi testada.
