> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-axfr1.md](../../devices/xiaomi-mitv-axfr1.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-AXFR1 (rango, dune): configuração no Android TV 11 e áudio por HDMI ARC

Testado no **Xiaomi MiTV-AXFR1** (codinome `rango`, produto `dune`, Amlogic/droidlogic, 1 GB de RAM, Índia), rodando **Android TV 11** (SDK 30, build `RTT0.210630.002.485`).

---

## 1. Detalhes de hardware e sistema

| Propriedade | Valor |
|---|---|
| Modelo | `MiTV-AXFR1` |
| Codinome / Produto | `rango` / `dune` |
| Chipset | Amlogic / droidlogic |
| Android / API | 11 / 30 |
| Build do firmware | `RTT0.210630.002.485` |
| Áudio externo | JBL Cinema SB510 por HDMI ARC (porta 1) |
| App de TV ao vivo | `com.android.tv` |
| Launcher original | `com.google.android.tvlauncher` |

---

## 2. Lista de debloat testada

A lista de debloat em [`examples/xiaomi-mitv-axfr1/debloat.txt`](../../../examples/xiaomi-mitv-axfr1/debloat.txt) desativa com segurança 25 pacotes em sete grupos — telemetria, PatchWall e fileiras patrocinadas, serviços em segundo plano, apps pré-instalados, e depois três marcados por escolha (espelhamento de tela, atualizações de firmware e os apps de streaming não usados):

### Notas críticas de segurança:
- Mantenha `com.droidlogic.tvinput`, `com.android.tv` e os serviços de Bluetooth/controle ativados.
- O menu de Configurações e Entradas (`com.android.tv.selectinput.SelectInputActivity`) continua totalmente funcional.
- As mudanças sobrevivem a reinícios e são aplicadas com `pm disable-user --user 0`, nunca desinstaladas.

---

## 3. Configuração do launcher (`com.gathin.tvhome`)

- **Sideload e Início personalizada**: o Android TV 11 deste aparelho aceita pacotes `CATEGORY_HOME` de terceiros sem exigir assinatura do fabricante.
- **Barra superior só com ícones**:
  Definir `icon_only_buttons` e `icon_only_inputs` como `true` desenha Inputs, Wi-Fi, Reorder e Settings como botões circulares limpos de 42dp, sem os rótulos de texto.
- **Reordenação interativa de apps**:
  Ativada com `<bool name="reorder_button">true</bool>`, e em um build anterior ao launcher 3.3 também
  `<bool name="tile_menu">true</bool>`: a 3.3 traz o menu do bloco ligado, então manter pressionado um bloco
  o abre ali sem isso (`themes/README.md`, a tabela Keys). Esse menu oferece Move e App info, e Remove from
  Home apenas quando `app_library` está ligado, o que por padrão não está. Os usuários podem mover os blocos de
  apps usando o ícone de reordenar na barra superior ou mantendo pressionado o botão OK em qualquer bloco e
  escolhendo Move.

---

## 4. Áudio por HDMI ARC e sobreposição de volume flutuante

### O problema do volume no HDMI ARC
Quando uma soundbar externa (por exemplo, JBL Cinema SB510) está ativa no HDMI ARC (`mArcEstablished: true`, `mSystemAudioActivated: true`), o `AudioService` do Android suprime a caixa de diálogo nativa de volume da TV (`flags: 0x0`) para evitar indicadores duplicados na tela.
