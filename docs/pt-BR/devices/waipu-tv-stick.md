> Tradução para o português do Brasil de [docs/devices/waipu-tv-stick.md](../../devices/waipu-tv-stick.md). Em caso de divergência, prevalece a página em inglês.

# waipu.tv Stick (SEI700WP, Amlogic): `pm disable*` é recusado, então a lista é suspensa

Uma sessão, resultados do mesmo dia, mais uma verificação de inicialização a frio e uma de reinicialização. Por
isso isto é registrado aqui e não em `examples/`: o CONTRIBUTING pede alguns dias de convivência com uma lista.

## Identifique o aparelho

| Campo | Valor |
|---|---|
| Nome de varejo | waipu.tv Stick (`ro.product.model` `waipu tv stick`) |
| Fabricante | SEI Robotics (`ro.product.manufacturer`), device `SEI700WP`, placa `SEI700WP`, hardware `amlogic` |
| Android | 11 (SDK 30), build `RTT0.211009.001.6958 release-keys` |
| Fingerprint | `waiputv/SEI700WP/SEI700WP:11/RTT0.211009.001/6958:user/release-keys` |
| Tela | 1920x1080, densidade 320, sem override |
| Rede | Wi-Fi; sem adaptador USB Ethernet, nada na porta USB |
| ADB | porta 5555 após um aviso; `ro.adb.secure=1` |

## `pm disable-user` é recusado

Todo `pm disable-user`, e `pm disable <component>`, responde `Warning! This command is illegal!`, então o
`tools/disable.sh` registra os pacotes e não desativa nenhum (`pm list packages -d` fica vazio).
`/system/bin/pm` é um script de duas linhas (`cmd package "$@"`): a recusa está no serviço de pacotes do
firmware. É a mesma recusa do [Nokia Streaming Box 8000](../../../examples/nokia-streaming-box-8000/README.md)
e do TiVo Stream 4K, que compartilham os serviços `com.nes.*`.

O que funciona, como na box Nokia: `pm suspend --user 0 <pkg>` e
`cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore`, e `am force-stop`. Oito pacotes, um por
chamada de shell, cada um com `Package ... new suspended state: true`; `dumpsys package <pkg> | grep suspended`
mostrou `suspended=true` para todos após reiniciar:

| Pacote | O que é |
|---|---|
| `com.google.android.katniss` | busca por voz / Assistente |
| `com.google.android.tvrecommendations` | fileiras de recomendações |
| `com.google.android.apps.mediashell` | receptor Chromecast |
| `com.google.android.play.games` | Play Games |
| `com.google.android.videos` | Play Movies |
| `com.google.android.feedback` | feedback do Google |
| `com.google.android.backdrop` | modo ambiente / proteção de tela |
| `com.nes.tvbugtracker` | rastreador de bugs do fabricante |

Para desfazer, por pacote: `pm unsuspend --user 0 <pkg>` e `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND allow`.

Deixados em paz de propósito: `de.exaring.waipu` (o app waipu, veja Home), `com.google.android.tungsten.setupwraith`
(é dono da rede Wi-Fi salva, `dumpsys wifi | grep -o 'cname=[^ ]*'`), os pacotes `com.nes.*` de controle, OTA,
serviço central e tratador de teclas, `com.standard.irtvcontrol` e `com.utsmta.app` (um instalador de teste de
fábrica, nunca iniciado).

## Home

O app waipu é o launcher original: `de.exaring.waipu/.MainActivity` e a `FallbackHome` das Configurações são
os únicos dois candidatos a HOME, e não há um launcher do fabricante separado para desativar. O novo launcher
foi instalado com `STOCK_LAUNCHER=none launcher/build-and-install.sh` (o script não reconhece o app waipu
como launcher original e para sem isso), e o `set-home-activity` realmente pegou:
`cmd package resolve-activity` e `mFocusedApp` apontavam os dois para `com.gathin.tvhome`. Ele continuava
instalado e continuava Home após reiniciar, então o `com.nes.coreservice` não o removeu aqui, diferentemente
do que a nota do TiVo descreve para aquela box.

**Depois de uma inicialização a frio, o app waipu aparece por cima do launcher.** O app waipu tem um receiver de
`BOOT_COMPLETED`, `de.exaring.waipu/.entrypoint.RichBootReceiver`, e a permissão
`START_ACTIVITIES_FROM_BACKGROUND`, então abre a própria tela um instante depois da Home. Um toque em Home traz
o launcher de volta. O que não ajudou:

- a própria chave do app "App startet mit Startseite": ela só escolhe a primeira tela dentro do waipu (página
  inicial ou transmissão ao vivo); o app continua abrindo;
- `RUN_IN_BACKGROUND` e `RUN_ANY_IN_BACKGROUND` definidos como `ignore` para o app waipu, e depois reiniciar: o
  waipu ainda apareceu por cima do launcher (revertido);
- `pm disable` do receiver (ilegal) e `pm revoke` da permissão (`not a changeable permission
  type`: ela é `signature|privileged`).

`stock_home_redirect` apontado para o app waipu mandaria você de volta ao launcher, mas também faria isso toda
vez que você abre o waipu de propósito, já que a tela principal dele é a activity HOME dele, então não foi
tentado.

## Botões do controle

O controle (`B18F Consumer Control`, `Vendor_2d01_Product_c006.kl`) tem três botões de apps que informam
`KEY_UNKNOWN` com consumer usages `0x0c00d2` (waipu-thek), `0x0c00d1` (Netflix) e `0x0c00d3` (YouTube),
que o layout de teclas mapeia para `NES_SHORTCUT_02`, `STEM_1` e `NES_SHORTCUT_04`. O
`com.nes.tvglobalkeyhandler` do fabricante responde a eles (ele mesmo abre a Netflix e o YouTube), então, sem o
launcher original, os três continuam abrindo os apps e Início volta ao novo launcher. Não foi necessário nenhum
assistente de teclas do controle.

## Notas para o próximo dono

- Compile com um JDK 17 completo. No macOS, o único 17 que o `java_home` encontrou foi o JRE da Temurin, que não
  tem `jlink`, e o Gradle para com `jlink executable ... does not exist`; o `openjdk@17` do Homebrew como
  `JAVA_HOME` resolveu.
- O `app_process` é encerrado para o usuário shell aqui (`Error changing dalvik-cache ownership`, depois
  `Killed`), então não dá para rodar por ADB um pequeno auxiliar Java que chame o serviço de pacotes.
- A configuração de DNS privado, que não estava definida, foi trocada para `dns.adguard-dns.com`
  (`private_dns_mode hostname`) e a resolução continuou funcionando; para desfazer,
  `private_dns_mode opportunistic`.
- Feche o ADB depois: depuração USB desligada, autorizações revogadas, reinicialização, e então
  `tools/adb-closed.py <tv ip>` informou a porta recusada.
