> Tradução para o português do Brasil de [examples/realme-smart-tv/README.md](../../../../examples/realme-smart-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# realme Smart TV (Android TV 11): com debloat e Clean TV Home

Testado em uma realme Smart TV (Índia), placa Skyworth `SW4` (`SW4H_FF`, produto `SW4H_FF_realme`),
MediaTek `m7332` (`armeabi-v7a`, 1,7 GB de RAM, 1080p @ 320 dpi), Android TV 11 (API 30),
build `RTM5.220609.106`, patch de segurança 2023-10-06.

Este aparelho roda o Android TV clássico com `com.google.android.tvlauncher`, construído sobre uma placa
Skyworth SW4H com chipset MediaTek m7332. A troca para o Clean TV Home é limpa e padrão; a armadilha do
Wi-Fi do setupwraith não se aplica (o Wi-Fi pertence a `com.google.android.gms`).

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 20 pacotes a desativar, agrupados e comentados |
| `config.json` | 4 colunas, apps da dock, apps internos ocultos, pacote da TV ao vivo |
| `tv.json` | Modelo, versão do sistema e notas para as tabelas de TVs |

## Conectar

```bash
export TV_HOST=<tv ip>
```

Ative a Depuração de rede / Depuração sem fio nas Opções do desenvolvedor e confirme o aviso de autorização
na TV. Desative a depuração de rede/sem fio de novo quando terminar.

## Debloat

```bash
TV_HOST=<tv ip> tools/disable.sh examples/realme-smart-tv/debloat.txt
```

(Windows: `tools\disable.ps1 -TvHost <tv ip> examples\realme-smart-tv\debloat.txt`.)

A lista de debloat desativa 20 pacotes: o daily play da Skyworth, as recomendações ACR, o player e-POP, o
personalizador de loja, o navegador QJY, o speedchannels, as recomendações de parceiros e os adaptadores não
usados de feedback e sincronização de agenda do Google. Tudo é desativado com `pm disable-user --user 0`,
nunca desinstalado.

### Pacotes críticos mantidos ativados

- **`com.mediatek.partner.netflix`**: apesar do nome do pacote, nesta placa Skyworth/MediaTek ele contém o
  receptor de broadcast `GLOBAL_BUTTON` que trata as teclas de atalho físicas do controle remoto
  (`KEYCODE_YOUTUBE`, `KEYCODE_PRIMEVIDEO`, `KEYCODE_APPS`). Desativá-lo quebra os botões YouTube e Prime
  Video do controle. Mantenha-o ativado.
- **`com.google.android.sss.authbridge` e `com.google.android.partnersetup`**: exigidos pelo Google Play
  Services para a troca de tokens de autenticação ao transmitir mídia privada (como álbuns do Google Fotos).
  Mantenha-os ativados.
- **TV ao vivo e entradas**: a TV ao vivo é o `com.smartdevice.livetv`. As entradas HDMI1, HDMI2, HDMI3 e AV
  são gerenciadas pelo `com.mediatek.tvinput` e aparecem direto no menu Inputs do Clean TV Home.

## Instalar o launcher

O Clean TV Home, um launcher (tela inicial), instala sem problemas com o `build-and-install.sh`:

```bash
launcher/build-and-install.sh
```

(Windows: `launcher\build-and-install.ps1 -TvHost <tv ip>`.)

O script define `com.gathin.tvhome` como a atividade de Início padrão via `cmd package set-home-activity`,
confirma o foco e desativa com segurança `com.google.android.tvlauncher`.

## Enviar o tema e o layout

Envie o layout testado de 4 colunas e a dock:

```bash
tools/theme.sh examples/realme-smart-tv
```

Isso configura:
- Layout de 4 colunas
- Apps da dock: YouTube, Netflix, Prime Video, Disney+ Hotstar
- Pacote da TV ao vivo: `com.smartdevice.livetv`
- Apps internos ocultos: atalho da TV ao vivo, TVCenter e restos da Mi Gallery

## Restaurar

Para desfazer todas as mudanças e restaurar o launcher original da Android TV:

```bash
TV_HOST=<tv ip> tools/restore.sh examples/realme-smart-tv/debloat.txt com.google.android.tvlauncher
```

(Windows: `tools\restore.ps1 -TvHost <tv ip> examples\realme-smart-tv\debloat.txt -Stock com.google.android.tvlauncher`.)
