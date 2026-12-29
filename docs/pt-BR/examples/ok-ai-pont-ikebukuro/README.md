> Tradução para o português do Brasil de [examples/ok-ai-pont-ikebukuro/README.md](../../../../examples/ok-ai-pont-ikebukuro/README.md). Em caso de divergência, prevalece a página em inglês.

# Segunda unidade: Nikkei DVB91NK

Um segundo aparelho na mesma plataforma e firmware da lista acima: **Nikkei DVB91NK** (`AI PONT`, fabricado pela
Changhong, dispositivo `ikebukuro`, MediaTek/MStar `m5621`), Android TV 11, build `RTO2.250804.001`, Itália, Wi-Fi,
0.9 GB de RAM, partição de dados de 4.2 GB, ARM de 32 bits. Uma noite de uso, um reinício depois da limpeza.

## Também relatado: Changhong AI PONT / DVB91

Um dono relata um **Changhong AI PONT / DVB91** com o mesmo dispositivo (`ikebukuro`) e build (`RTO2.250804.001`,
incremental `13882904`), Android TV 11 / API 30, Itália, ARM de 32 bits (`armeabi-v7a`), cerca de 0.9 GB de RAM e
uma partição de dados de 4.2 GB. Qual lista foi aplicada lá não está registrado, então leia isso como uma
correspondência de modelo para esta pasta, não como um segundo teste dela.

## O que foi desativado

Os lotes 1 e 2 de `debloat.txt` foram aplicados (os lotes 3 e 4 não), com estas diferenças:

- Mantidos de propósito (a família do dono os usa): Prime Video, o Assistant,
  Chromecast e Miracast/AirPlay (lote 3, nada dele foi aplicado) e Mediaset Infinity (`it.mediaset.infinitytv`,
  no lote 4).
- O lote 5 é novo, desta unidade.
- Também desativados por escolha do dono, fora da lista: `com.homwee.dmt.upgrade` (atualizador de firmware; é
  preferível mantê-lo ativado), `com.google.android.tungsten.setupwraith` e `com.google.android.youtube.tv`.
  - setupwraith: `dumpsys wifi` não mostrou nenhuma rede salva pertencente a ele; a tela Início continuou no launcher depois
    e após um reinício.
  - `com.google.android.youtube.tv` só foi desativado depois que o SmartTube foi instalado e reproduziu um vídeo.
- YouTube Music (`com.google.android.youtube.tvmusic`, no lote 2) está desativado, por escolha do próprio dono e à
  mão, não como efeito colateral de desativar `com.google.android.youtube.tv`. Ficou desativado.
- 27 pacotes estão desativados no total, 2 deles já desligados antes da limpeza. A lista estava idêntica após um
  reinício.

## Launcher

O `launcher/build-and-install.sh` definiu `com.gathin.tvhome` como Início (verificado com `mFocusedApp`), depois o
`tools/theme.sh` enviou o tema `scenes`. O Weather Clock foi definido como proteção de tela e forçado com
`am start -n com.android.systemui/.Somnambulator`; os emojis de clima são desenhados corretamente com o
`NotoColorEmoji.ttf` original.

- `live_tv_package` continua `com.mediatek.wwtv.tvcenter`. Para mostrá-lo como bloco na dock, remova-o de
  `hidden_apps`: a lista padrão o oculta porque o menu Inputs já cobre a TV ao vivo.
- `advanced_effects` desligado, em um aparelho tão pequeno.

## O botão Settings do controle e o volume mantido

O botão Settings chega como `KEYCODE_SETTINGS` (176, scancode 92). `com.mediatek.tv.service` (`HotKeyDispatcher`)
abre o TV Settings por conta própria, então o launcher só recebe a tecla pelo assistente de teclas dele:
`settings_key_keycodes` `[176]` com o filtro ligado. `getevent -lt` imprime esta tecla como `KEY_HENKAN`; o keycode
do Android não é 214.

Enquanto um assistente com filtragem de teclas está vinculado, uma tecla de volume mantida move um passo em vez de
subir continuamente. Isso vale com `key_filter` true e também com `consume_volume_keys` true (o controle envia um
down e um up sem eventos de repetição entre eles, e a repetição do próprio assistente não moveu o volume).
`cmd media_session volume --stream 3 --adj raise` sobe o volume normalmente, então o sistema de volume em si está
bem. Com `key_filter` false a rampa volta e o botão Settings abre o próprio Settings da TV. Mesmo sintoma da #1680
em outro modelo; o dono escolheu a rampa.

## Não testado

- Um teste de vários dias na Nikkei DVB91NK.
- Se uma busca por cabo ou antena funciona com o bloco "TV in diretta": o bloco abre o `tvcenter`.
- Um teste de vários dias da unidade Changhong DVB91 do dono.

## Unidade Saba SA40S67A9 com outra marca

**Testado em:** Saba SA40S67A9, Android TV 11, firmware `RTO2.250804.001`,
incremental `13882904`; o dono confirma vários dias de uso e todos os botões físicos do controle.

Uma Saba SA40S67A9 foi trabalhada pelo ADB em 2026-11-03 e 2026-11-04. O dono confirmou
que tudo funciona após a limpeza. Este relato registra os pacotes aplicados e a passagem da tela Início;
depois o dono confirmou vários dias de uso e testou todos os botões físicos do controle.
Um teste de reinício separado após a limpeza não foi registrado.

| Identificador | Valor observado |
|---|---|
| Modelo de varejo | Saba SA40S67A9 |
| Fabricante | Changhong |
| Modelo de produto / produto / dispositivo no ADB | `AI PONT` / `DVB91` / `ikebukuro` |
| Android | Android TV 11, build `RTO2.250804.001`, incremental `13882904` |
| Memória e armazenamento | 929000 kB de RAM, partição de dados de 4.2 GB |
| Home original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo | `com.mediatek.wwtv.tvcenter/.nav.TurnkeyUiMainActivity` |

Esta unidade compartilha o dispositivo e o firmware desta pasta. Apenas o subconjunto documentado abaixo
foi aplicado na Saba. Não aplique a lista inteira sem mudanças para reproduzir a configuração dela;
o Disney+ do lote 4 e o Multi Screen Share do lote 3 foram mantidos ativados.

### Passagem da Home

O `launcher/build-and-install.sh` instalou o launcher compilado a partir do código-fonte e iniciou
`com.gathin.tvhome/.MainActivity`. Depois que a inicialização teve sucesso, o script desativou
`com.google.android.tvlauncher` e definiu a nova Home. A tela Início passou então a resolver para
`com.gathin.tvhome/.MainActivity`. `com.google.android.tungsten.setupwraith` continuou ativado.

O `tools/theme.sh` aplicou um layout de quatro colunas com Netflix, Prime Video, YouTube e Disney+
na dock, com Multi Screen Share e Play Store abaixo. Capturas de tela confirmaram o layout e
os botões Inputs, Wi-Fi e Settings. Os efeitos avançados foram desativados e o movimento reduzido ativado.

### Pacotes desativados durante a limpeza

O estado dos pacotes foi salvo antes da limpeza. O `tools/disable.sh` aplicou as mudanças em pequenos lotes
e gravou registros de recuperação. Nada foi desinstalado.

- Reconhecimento de conteúdo e recomendações: `tv.anoki.acr.controller` (Anoki ACR),
  `com.homwee.aipont` (portal e canais AI PONT), `com.google.android.tvrecommendations`,
  `android.autoinstalls.config.homwee` (instalações automáticas de parceiros).
- Apps do fabricante e feedback: `com.homwee.store`, `com.homwee.help`, `com.google.android.feedback`.
- Pré-instalados que o dono não usa: `com.google.android.play.games`,
  `com.google.android.youtube.tvmusic`, `tv.wuaki.apptv` (Rakuten TV).
- Pesquisa por voz e transmissão, que o dono não usa: `com.google.android.katniss`
  (o Assistant e a pesquisa por voz param de funcionar), `com.google.android.apps.mediashell`
  (o Chromecast embutido para de funcionar).
- Home original: `com.google.android.tvlauncher`, desativado pelo script de instalação depois que a nova tela Início iniciou.

Já desativados antes da limpeza: `com.cltv.fast` e `com.google.android.marvin.talkback`.

Mantidos: Netflix, Prime Video, YouTube, Disney+, Play Store/Services, Multi Screen Share
(`com.homwee.multiscreenshare`), TV ao vivo (`com.mediatek.wwtv.tvcenter`), middleware de TV/entradas,
serviços de controle e Bluetooth, o teclado, atualizações de firmware e o setupwraith.

### Controle

O dono testou todos os botões do controle físico após a limpeza e relatou
que funcionam sem problemas.

### Agilidade e streaming

As três escalas globais de animação (`window_animation_scale`, `transition_animation_scale` e
`animator_duration_scale`) foram definidas como `0.5` e lidas de volta com sucesso. Não foi feita nenhuma
comparação de desempenho medida.

Travamentos intermitentes de streaming foram relatados durante a sessão. Depois o dono confirmou que
tudo funciona, mas o app afetado, os passos para reproduzir e a causa não foram estabelecidos.
Não foi demonstrado que a limpeza resolva os travamentos.

### Limites da validação

O dono confirmou vários dias de uso e botões físicos do controle funcionando.
Uma verificação com reinício separada após a limpeza, a reprodução por HDMI, o CEC e um teste funcional
dedicado do Multi Screen Share não foram registrados. Nenhum pacote foi registrado como reativado nesta limpeza.
