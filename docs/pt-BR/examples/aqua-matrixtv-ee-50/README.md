> Tradução para o português do Brasil de [examples/aqua-matrixtv-ee-50/README.md](../../../../examples/aqua-matrixtv-ee-50/README.md). Em caso de divergência, prevalece a página em inglês.

# AQUA MatrixTV EE 50" 4K (Google TV 14, omonia)

TV indonésia vendida sob a marca AQUA da Haier, product `AQ9676EU`, firmware `UKN7.260716.049` (MediaTek,
placa da família CVTE). Painel 4K com a interface renderizada em 1920x1080 (a substituição de `wm size` é o
padrão de fábrica). As duas metades funcionam nesta TV: a lista de debloat e o launcher (tela inicial) do
Clean Your TV como Home. Testado em 24 de outubro de 2026 em uma TV, incluindo duas reinicializações, com o
controle de verdade. Teste no mesmo dia, não uma prova de vários dias. Parente próximo do
[`haier-hr9216eu`](../../../../examples/haier-hr9216eu/) (MatrixTV GE, UE).

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 20 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Dock (Netflix, YouTube, Vidio, Spotify), 6 colunas, app de TV ao vivo e o botão de engrenagem; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP da TV em `TV_HOST`. O ADB de rede
precisa estar ligado enquanto você os executa (Settings → System → About → Android TV OS build x7 →
Developer options → USB debugging). Na TV de teste, a porta 5555 respondeu de imediato e sobreviveu às
reinicializações.

## Instalar, do zero ou de novo

A ordem importa: confira primeiro a nota sobre Wi-Fi em `debloat.txt`, depois aplique a lista enquanto a tela
inicial do Google TV ainda é a dona da tela Início (o setupwraith vai junto) e só então o launcher.

```bash
TV_HOST=<tv-ip> tools/disable.sh examples/aqua-matrixtv-ee-50/debloat.txt
HOME_KEY_SERVICE=1 TV_HOST=<tv-ip> launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/aqua-matrixtv-ee-50
```

`HOME_KEY_SERVICE=1` é escolha do proprietário: com `settings_key_keycodes` `[83]` e `settings_key_panel` do
`config.json`, o botão de engrenagem do controle abre o painel rápido do launcher (configurações da TV,
Imagem, Rede, Apps), como antes abria o painel do Google TV. O preço é a rampa de volume: enquanto esse
serviço de filtragem de teclas está vinculado, manter pressionado Aumentar volume move um passo por toque (a
mesma troca de
[docs/devices/tcl-55p71b-g09-key-repeat.md](../../devices/tcl-55p71b-g09-key-repeat.md) e do
`haier-hr9216eu`). Omita a opção para manter a rampa; a engrenagem então não faz nada e as Configurações
abrem pela pílula da barra superior do launcher.

## Desfazer tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/aqua-matrixtv-ee-50/debloat.txt com.google.android.apps.tv.launcherx
```

O launcher continua instalado, mas deixa de ser a Home. Nunca reative apenas o
`com.google.android.tungsten.setupwraith` sozinho enquanto o novo launcher for a tela Início; o `restore.sh` traz a
tela inicial do Google TV de volta primeiro.

## Reativar um app

```bash
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'pm enable com.amazon.amazonvideo.livingroom'
```

Comente a linha dele em `debloat.txt` para que a próxima execução o deixe em paz. Sem computador: Settings
(Configurações) → Apps → See all apps (Ver todos os apps) → escolha o app → Enable (Ativar).

## Peculiaridades deste firmware, todas conferidas na TV

- O setupwraith era dono de uma rede Wi-Fi salva na primeira configuração que não era a que estava em uso
  (`dumpsys wifi`, `cname=com.google.android.tungsten.setupwraith`). O `tools/disable.sh` recusa o
  setupwraith enquanto ele for dono de qualquer rede, então ela foi esquecida primeiro
  (`cmd wifi forget-network <id>`). Se ele for dono da rede em que a TV está, esqueça essa rede e conecte-se
  a ela de novo nas Configurações.
- O `com.haier.gamingbar` volta ativado a cada boot, por isso está comentado na lista. O provedor de abas da
  Haier e o launcher Zeasn, que voltam na MatrixTV GE, continuaram desativados aqui.
- A TV ao vivo é o `com.cltv.hybrid` (Anoki "LiveTV"), não o `com.mediatek.wwtv.tvcenter`; o `config.json`
  aponta a fileira TV ao vivo do menu Entradas para ele. O `com.mediatek.tv.oneworld.tvcenter` vem
  desativado. HDMI 1-4 abrem em `com.google.android.tv.inputplayer` pelo menu Entradas.
- Com a tela inicial do Google TV desativada, as teclas Netflix, YouTube, Input e de voz do controle
  continuam funcionando por meio de `com.mediatek.tv.agent` e dos receptores de teclas globais da Haier. A
  tecla YouTube Music abre o YouTube Music, que nesta build encaminha para o YouTube; a tecla Prime Video só
  funciona enquanto o Prime Video está ativado.
- As teclas de engrenagem, YouTube Music e Prime Video chegam todas como `KEY_UNKNOWN` (scancode 240) no
  "SmartTV-RC Consumer Control", diferenciadas apenas pelo uso HID (0x0c009f, 0x0c00cb, 0x0c00a6). A
  engrenagem é mapeada para `KEYCODE_NOTIFICATION` (83), que o `dumpsys window policy` lista como tecla
  global do launcherx. Use o código de tecla: o scancode 240 em `settings_key_scancodes` capturaria também as
  outras duas teclas.
- O Android 14 arquiva apps que nunca foram abertos: o iQIYI aparece como um atalho de reativação e se baixa
  de novo na primeira abertura.
- Capturas de tela de HDMI e TV ao vivo saem vazias (camada de vídeo protegida); `topResumedActivity` mostra
  o que de fato está sendo reproduzido.
