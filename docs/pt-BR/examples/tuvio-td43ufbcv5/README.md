> Tradução para o português do Brasil de [examples/tuvio-td43ufbcv5/README.md](../../../../examples/tuvio-td43ufbcv5/README.md). Em caso de divergência, prevalece a página em inglês.

# Tuvio TD43UFBCV5 / TD50UFBCV5 (Google TV 14, AI PONT)

Os modelos de 43" e 50" compartilham o produto `DVB96` da Changhong, a placa `central`, MediaTek `m7632`
(armv7l), Google TV 14 (API 34) e firmware `UKNV.260506.001`. As notas originais do TD43 continuam
em `debloat.txt`; o TD50 é uma segunda unidade testada, não uma lista separada.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Lista compartilhada, com as notas de teste de cada unidade e as escolhas opcionais de pacotes |
| `config.json` | Dock e layout da unidade TD50; opcional para qualquer um dos tamanhos |
| `home.png` | O launcher na unidade TD50, depois da troca de Home e do reinício |

## Testado em: TD50UFBCV5, Rússia

**Testado em:** Tuvio TD50UFBCV5 (50", Changhong AI PONT, DVB96, MediaTek m7632), Google TV 14
(API 34), firmware `UKNV.260506.001`, 1º de novembro de 2026. Cerca de 1.8 GB de RAM, interface em 1920x1080
(320 dpi); sem apps Yandex pré-instalados.

Teste no mesmo dia, não uma prova de vários dias: os pacotes foram desativados em seis pequenos lotes, com
dois reinícios, o último depois da troca de Home. A tela Início, o menu de entradas, o HDMI, a reprodução no YouTube
e o controle real foram verificados; nenhum FATAL ou ANR no logcat. As escolhas de pacotes da segunda unidade
foram:

- `com.google.android.videos` não estava instalado; pule essa linha no TD50.
- `com.google.android.partnersetup` foi desativado no TD50. É uma entrada opcional, comentada na
  lista compartilhada porque não foi testada no TD43.
- Netflix, Prime Video e YouTube Music foram desativados por escolha dos dois donos. O dono do TD50
  também desativou Chromecast, AirPlay, compartilhamento de tela, Miracast (`com.mediatek.androidbox`) e os
  visualizadores de arquivos/fotos USB; o do TD43 os manteve. Todas essas escolhas estão comentadas na lista
  compartilhada para que não sejam aplicadas a toda casa.
- A busca por voz, Play Store/Services, Live TV, HDMI, pareamento do controle e atualizações de firmware foram
  mantidos. O partnercustomizer da MediaTek foi deixado ativado no TD50; a constatação de reativação do TD43
  continua na lista. O DNS privado não foi configurado nem testado no TD50.

A lista compartilhada não é uma afirmação de que as duas unidades rodaram seleções de pacotes idênticas.
Revise os comentários por unidade e descomente só os apps opcionais que você não usa.

## Wi-Fi e troca de Home

No TD50, a rede salva pertencia a `com.google.android.tungsten.setupwraith`.
Verifique `dumpsys wifi | grep -o 'cname=[^ ]*'` antes de desativá-lo. Se ele for dono da rede:

1. Em Configurações → Rede e Internet, esqueça a rede salva.
2. Conecte-se de novo e confirme que agora ela pertence a `android.uid.system:1000`.
3. Só então prossiga com o último lote. Caso contrário, desativar o setupwraith derruba o Wi-Fi e o ADB
   juntos. `tools/disable.sh` também verifica isso.

Siga o [procedimento da TV](../../PROMPT.md) do repositório, mantendo o backup e as proteções de Home dele.
Instale o launcher substituto e verifique-o antes do lote da tela Início original; nunca desative o launcher
original sem um substituto funcionando. Neste firmware, `set-home-activity` pode imprimir
"Success" enquanto `launcherx` ainda é dono da Home. Depois da troca protegida, defina a tela Início de novo e
confirme com `dumpsys activity activities | grep mFocusedApp`, depois reinicie e confira a tela Início e o Wi-Fi.

## Layout opcional do launcher do TD50

![O launcher do Clean Your TV no TD50UFBCV5, com Inputs, Wi-Fi, biblioteca de apps, Settings e uma dock de quatro apps](../../../../examples/tuvio-td43ufbcv5/home.png)

Depois que o launcher estiver instalado, aplique o layout com o endereço da TV (o endereço abaixo é um
exemplo, não o da unidade testada):

```bash
TV_HOST=192.168.1.50 tools/theme.sh examples/tuvio-td43ufbcv5
```

A dock é YouTube, NUM, OTT Navigator e AniLabX, com quatro colunas, um botão redondo da biblioteca de apps
na barra superior e nenhum papel de parede. Live TV (`com.mediatek.wwtv.tvcenter`) fica oculto da
grade inicial, mas continua na biblioteca de apps e no menu de entradas. Edite a dock para os seus apps
instalados antes de enviá-la. Esta configuração descreve o TD50; ela não muda os padrões do launcher nem
afirma que o TD43 usou este layout.

O TD50 usou a proteção de tela de relógio do launcher (`com.gathin.tvhome/.ClockDream`) em
`screensaver_components` e em `screensaver_default_component` antes de desativar o dreamx.

## Restaurar

```bash
TV_HOST=192.168.1.50 tools/restore.sh examples/tuvio-td43ufbcv5/debloat.txt com.google.android.apps.tv.launcherx
```

Use a mesma lista editada e o mesmo registro de recuperação de quando a aplicou. Nada é desinstalado.
A ferramenta de restauração não restaura as configurações de proteção de tela; o valor original de
`screensaver_components` e de `screensaver_default_component` no TD50 era
`com.google.android.apps.tv.dreamx/.service.Backdrop`.

## Outras observações do TD50

- A tecla Settings do controle chega como scancode 498 (`KEY_BRL_DOT2`). Um assistente de acessibilidade que
  filtra teclas a restaurou, mas quebrou a repetição do volume mantido pressionado, então o assistente foi
  deixado desligado. As Configurações continuam disponíveis pela pílula Configurações do launcher.
- A tecla Netflix fica inerte enquanto o Netflix está desativado.
- O firmware força a Localização desligada, então a pílula de rede diz "Wi-Fi", não o SSID.
- A espera é a suspensão da MediaTek: a partir da espera profunda o controle Bluetooth não conseguia acordar
  esta unidade; o controle IR e o botão físico liga/desliga conseguiam.
- As portas do ADB legado e da Depuração sem fio foram confirmadas como fechadas depois de desativar a
  depuração. Siga o reinício final e a verificação de porta do procedimento da TV; não deixe o ADB de rede
  ativado.
