> Tradução para o português do Brasil de [examples/anker-nebula-mars-3-air/README.md](../../../../examples/anker-nebula-mars-3-air/README.md). Em caso de divergência, prevalece a página em inglês.

# Anker Nebula Mars 3 Air (Google TV 14): debloat feito, com uma tela inicial no estilo Apple TV

Modelo D2325 (nome do firmware `Nebula_Mars_2_V2`, dispositivo `taihang`, placa ANKER, MediaTek m7332),
Google TV 14 / Android 14, SDK 34, build `UKNV.260210.001`. Feito por ADB de rede em 2026-10-22
e 2026-10-23, com uma captura de tela após cada passo, um reinício no meio e o controle real.

Todos os comandos abaixo rodam a partir da raiz do repositório. Troque `<projector ip>` pelo endereço
do projetor (Settings > Network no projetor).

## O que mudou

| | |
|---|---|
| **Desativados** (15 pacotes, nunca desinstalados) | Feedback e consentimento do Google, serviços de anúncios do Privacy Sandbox, aprendizado federado, personalização no aparelho, atribuição de parceiros, os dois apps de demonstração de loja, o receptor AirPlay, Spotify, Max, o app de filmes do Google TV, o assistente de configuração, a tela inicial original do Google TV e suas fileiras de parceiros. A lista completa com os motivos está em [`debloat.txt`](../../../../examples/anker-nebula-mars-3-air/debloat.txt) |
| **Voltam a cada boot** | O firmware reativa o `com.google.android.katniss` (Assistente) a cada boot. O proprietário o deixa ligado, para que o botão do microfone funcione. Para mantê-lo desligado, descomente `com.google.android.katniss` e `com.google.android.tv.assistant` em [`debloat.txt`](../../../../examples/anker-nebula-mars-3-air/debloat.txt) e rode `tools/disable.sh` nele de novo, o que os registra primeiro para que [Desfazer tudo](#desfazer-tudo) os traga de volta; depois de cada boot, `tools/venv/bin/python -I tools/check.py --fix` desativa de novo o que voltou |
| **Mantidos** | Chromecast integrado, Prime Video, YouTube + YouTube Music, Play Games, Nebula Play, Nebula Life, Netflix (veja as particularidades), a proteção de tela Modo ambiente do Google e tudo o que o projetor precisa: configurações de foco / keystone / bateria, controle remoto, pareamento Bluetooth, entradas HDMI, player de mídia USB, áudio Dolby, teclado, Play Store, interface de atualização de firmware |
| **Proteção de tela** | Google Modo ambiente: desativado no início, com a proteção de tela trocada para a "Colors" embutida, depois reativado a pedido e definido de novo como a proteção de tela ativa |
| **Tela inicial** | `com.gathin.tvhome`, configurado por [`config.json`](../../../../examples/anker-nebula-mars-3-air/config.json): dock de seis colunas (YouTube, Twitch, Netflix, Prime Video, Vodafone TV, VLC), a biblioteca de apps e o menu de engrenagem |

## As particularidades que mais tomaram tempo

1. **O Google TV 14 entrega o Início ao assistente de configuração.** `cmd package set-home-activity` imprime
   `Success`, mas enquanto o setupwraith está ativado o Início continua resolvendo para
   `setupwraith/.RecoveryActivity` e o novo launcher nunca aparece (o mesmo comportamento do
   [xiaomi-tv-a-pro-2026](../../../../examples/xiaomi-tv-a-pro-2026/)). O pacote inteiro do assistente de configuração precisa sair;
   ele só é usado na configuração inicial. Antes de desativá-lo, verificamos o que ele possuía: nesta unidade
   ele tinha uma rede Wi-Fi antiga e oculta, que já não estava conectada — a rede em uso pertence
   ao `android.uid.system` e continuou funcionando após a desativação. Reative-o (o restore.sh faz isso)
   antes de uma restauração de fábrica. A transmissão pelo celular também continuou funcionando aqui. Em outras unidades Google TV, o receptor Cast
   perde suas credenciais sem o setupwraith e a transmissão pelo celular falha com "Untrusted device"
   ([docs/TROUBLESHOOTING.md](../../TROUBLESHOOTING.md)) — reative o setupwraith se seu celular
   se recusar a transmitir, com o launcherx ativado antes (`pm enable com.google.android.apps.tv.launcherx`). Com o
   launcherx desligado, o Início não tem outro candidato e a `.RecoveryActivity` do setupwraith o assume — o
   comportamento descrito na particularidade 1 acima — e em um Xiaomi MiTV-MOEU0 (`V816.0.26.10.12.1`) um reinício nesse
   estado nunca saiu da animação de boot, e só uma restauração de fábrica trouxe a TV de volta
   ([#3578](https://github.com/Gathin23/cleanyourtv/issues/3578)). `cmd package set-home-activity` não
   tirou o Início da `.RecoveryActivity` com o assistente ligado, então o que importa é a ordem, não o comando. Desative
   o setupwraith e o launcherx de novo quando a transmissão funcionar, um pacote por chamada.
2. **O firmware reativa o Assistente a cada boot.** `com.google.android.katniss` volta
   ativado depois de cada reinício, e o serviço de LED dele junto (o mesmo comportamento da lista do
   [D2426 Capsule](../anker-nebula-d2426/README.md)). O proprietário o deixa ligado para que o botão do microfone funcione.
3. **O botão de engrenagem do controle não pode ser recuperado.** Ele envia o KEY_MENU do Linux, o keylayout do fabricante
   o mapeia para KEYCODE_NOTIFICATION (83), e o GlobalKeyManager do Android o consome para o launcherx
   original antes que qualquer app ou serviço de acessibilidade possa vê-lo (`dumpsys window policy`,
   `mKeyMapping`). O mapeamento vem do overlay estático
   `com.mediatek.android.tv.globalkeyoverlay` (`Nebula_GlobalKeyHandlerOverlay_Taihang.apk`), e
   overlays estáticos ignoram o estado do pacote: `cmd overlay disable` lança uma SecurityException, e até
   `pm disable-user` mais um reinício o deixam aplicado. Não mexa no overlay; em vez disso, Configurações é a pílula de
   engrenagem na barra superior do launcher (`top_menu` em [config.json](../../../../examples/anker-nebula-mars-3-air/config.json)).
4. **O botão da Netflix é só da Netflix.** A tecla é consumida pela mesma camada de teclas globais
   (o NetflixKeyReceiver de `com.mediatek.tv.service`) e nunca chega a um app, então nenhum remapeamento é
   possível sem root. A Netflix continua ATIVADA para o botão funcionar — ela fica na dock do launcher
   como um bloco. Desativar a Netflix mata o botão; `pm enable --user 0 com.netflix.ninja`
   a traz de volta.
5. **Mantenha os serviços de teclas do launcher desligados** (`key_filter` false, sem as flags de build `INPUT_KEY_SERVICE` /
   `HOME_KEY_SERVICE`): neste firmware, qualquer serviço vinculado que filtre teclas transforma o volume em rampa
   em um passo por toque, e os serviços de qualquer forma não veem os botões especiais do controle
   (particularidades 3 e 4).

## Desfazer tudo

```bash
TV_HOST=<projector ip> tools/restore.sh examples/anker-nebula-mars-3-air/debloat.txt com.google.android.apps.tv.launcherx
```

Isso reativa todos os pacotes desativados aqui e devolve o Início à tela inicial original do Google TV.
Antes, o ADB precisa estar ligado de novo — veja [ADB](#adb).

## Reativar um app

No projetor: Settings > Apps > See all apps > show system apps > escolha o app > Enable.

Ou por ADB:

```bash
tools/venv/bin/python tools/tv.py 'pm enable --user 0 com.spotify.music'
```

Para mantê-lo ativado na próxima vez que a lista for aplicada, coloque um `#` na frente da linha dele em
[`debloat.txt`](../../../../examples/anker-nebula-mars-3-air/debloat.txt).

## A dock

[`config.json`](../../../../examples/anker-nebula-mars-3-air/config.json) fixa a dock (seis apps, seis colunas) e liga a biblioteca de apps
e o menu de engrenagem (`top_menu`). Envie-o com:

```bash
tools/theme.sh examples/anker-nebula-mars-3-air
```

Vodafone TV é um app que este proprietário instalou; um app da dock que não está instalado é simplesmente
ignorado, então reduza `dock_apps` aos seus próprios apps. Enviar o `config.json` também apaga as escolhas de layout
feitas no projetor, em Configurações do launcher.

## Notas deste projetor

- O menu Inputs lista HDMI 1 e HDMI 2, abrindo no player passthrough do Google. As capturas de tela de
  HDMI voltam vazias, o que é do projetor, não um defeito.
- Sem sintonizador, então `live_tv_package` fica vazio.
- Todos os botões do controle (Home, Voltar, microfone, botões de apps, foco) foram testados no controle real depois que a
  tela inicial original foi desativada. O botão de engrenagem é a única exceção — particularidade 3.

## ADB

O ADB foi deixado ligado no fim da configuração, por escolha. A porta 5555 é em texto puro, então feche-a quando você não
precisar mais: Settings > Device Preferences > Developer options > revogue as autorizações de depuração
USB, desligue a Depuração sem fio e a Depuração USB, reinicie e então confira pelo repositório:

```bash
tools/venv/bin/python tools/adb-closed.py <projector ip>
```

Só "Connection refused" (saída 0) prova que a porta está fechada. Para usar qualquer comando acima depois, ligue de novo a
Depuração USB (e a Depuração sem fio), aceite o pedido "Allow USB debugging?" e, se a
porta 5555 estiver fechada, pareie como descrito no README principal.
