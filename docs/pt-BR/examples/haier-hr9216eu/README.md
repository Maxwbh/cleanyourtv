> Tradução para o português do Brasil de [examples/haier-hr9216eu/README.md](../../../../examples/haier-hr9216eu/README.md). Em caso de divergência, prevalece a página em inglês.

# Haier MatrixTV GE / HR9216EU (Google TV 14, haeundae)

Aparelho da UE, firmware `UKN6.260116.152` (MediaTek, placa da família CVTE), painel 1080p com a interface
renderizada em 1280x720 (a substituição do `wm size` é o padrão de fábrica aqui). As duas partes funcionam neste
aparelho: a lista de debloat e o launcher (tela inicial) do Clean Your TV como Início. Testado em 23 de outubro de
2026 em um aparelho, incluindo duas reinicializações, com o controle de verdade.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 14 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Ordem do dock (YouTube, Netflix) e 4 colunas; envie com `tools/theme.sh` |

Todos os comandos são executados na raiz do repositório, com o IP da TV em `TV_HOST`. O ADB de rede precisa estar
ligado enquanto você os executa (Configurações → Preferências do dispositivo → Sobre → Versão (Build) x7 →
Opções do desenvolvedor). A porta 5555 abre com `adb tcpip 5555`, mas não sobrevive a uma reinicialização; a
Depuração sem fio sobrevive e volta a se anunciar no mDNS.

## Instalar, do zero ou de novo

A ordem importa: primeiro a nota sobre Wi-Fi em `debloat.txt` (esqueça e reconecte a rede salva para que ela não
pertença mais ao setupwraith), depois a lista enquanto a tela inicial original ainda é dona do Início, e depois o
launcher.

```bash
TV_HOST=<tv-ip> tools/disable.sh examples/haier-hr9216eu/debloat.txt
HOME_KEY_SERVICE=1 TV_HOST=<tv-ip> launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/haier-hr9216eu
```

`HOME_KEY_SERVICE=1` é uma escolha do dono: ele mapeia o botão de engrenagem do controle (KEY_UNKNOWN, scancode
240; adicione-o a settings_key_scancodes em `launcher/app/src/main/res/values/config.xml` antes de compilar, o
único lugar onde scancodes podem entrar) para as Configurações da TV. O preço é a rampa de volume: enquanto esse
serviço que filtra teclas está vinculado, o volume anda um passo por toque em vez de subir em rampa (a mesma troca
de [docs/devices/tcl-55p71b-g09-key-repeat.md](../../devices/tcl-55p71b-g09-key-repeat.md), o terceiro
aparelho em que isso foi visto, o primeiro em Google TV 14). Omita a opção para manter a rampa; nesse caso o botão
de engrenagem não faz nada e as Configurações abrem pela pílula da barra superior do launcher.

## Desfazer tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/haier-hr9216eu/debloat.txt com.google.android.apps.tv.launcherx
```

O launcher continua instalado, mas não é mais o Início. Nunca reative apenas o
`com.google.android.tungsten.setupwraith` sozinho enquanto o novo launcher é o Início; o `restore.sh`
traz primeiro a tela inicial do Google TV de volta.

## Reativar um aplicativo

```bash
TV_HOST=<tv-ip> tools/venv/bin/python -I tools/tv.py 'pm enable com.google.android.youtube.tvmusic'
```

Comente a linha dele em `debloat.txt` para que a próxima execução o deixe em paz. Sem um computador:
Configurações → Apps → Ver todos os apps → escolha o app → Ativar.

## Peculiaridades deste firmware, todas conferidas na TV

- Dois dos pacotes desativados, `com.haier.oemtabprovider` e `com.haier.launcher.haiermatrix`, voltam
  ativados a cada boot. Ambos ficam inertes depois que o launcherx é desativado; desative-os de novo após um boot
  ou deixe-os.
- Netflix, Prime, Hotstar, iQiyi, Tencent, WBD e TrueID vieram desativados de fábrica. A Netflix foi reativada
  (`pm enable com.netflix.ninja`) e fixada no dock.
- Com a tela inicial original desativada, os botões Netflix / YouTube / Input / TV ao vivo / voz do controle
  continuam funcionando pelos próprios serviços de teclas globais da Haier; só o botão de engrenagem precisou do
  assistente do launcher.
- As capturas de tela de HDMI e TV ao vivo saem pretas (camada de vídeo protegido); o `topResumedActivity` mostra
  o que está de fato sendo reproduzido.
