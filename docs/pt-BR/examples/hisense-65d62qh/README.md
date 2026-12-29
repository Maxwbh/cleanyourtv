> Tradução para o português do Brasil de [examples/hisense-65d62qh/README.md](../../../../examples/hisense-65d62qh/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 65D62QH (China, JuUI 9.0.10.845)

**Apenas debloat.** Esta lista deixa o launcher original (`com.jamdeo.tv.vod`, 聚好看) ativado e não
substitui o Início; todos os pacotes abaixo são desativados com `pm disable-user`, nenhum é desinstalado.

| Campo | Valor |
|---|---|
| Modelo comercial | Hisense 65D62QH, 65", mercado chinês |
| Interface | JuUI 9.0.10.845 |
| Modelo / dispositivo Android | `VIDAA_TV` / `MT9653` |
| Android / build | 11 (API 30) / `RP1A.200720.011` |
| GMS | nenhum (sem Play Store, sem conta Google) |

Mesma plataforma e build de `../vidda-mt9653/` e `../hisense-e5q-pro/`; esta lista foi derivada das deles e
depois reconferida pacote por pacote contra o `pm list packages` deste aparelho
(131 pacotes, nada desativado de fábrica).

- `debloat.txt` — cinco lotes, cada um seguido de uma inicialização a frio, com o painel de entradas trocando
  de HDMI, o controle remoto, o Wi-Fi, o pareamento Bluetooth e o IME conferidos antes de o próximo lote
  entrar. 26 pacotes permanecem desativados. `com.android.calendar`, `.deskclock` e `.music` são reativados
  pelo firmware em toda inicialização, então são anotados na lista em vez de desativados de novo depois de
  cada uma.
- `config.json` — o painel de fontes do fabricante (`dumpsys tv_input` está vazio neste firmware, então não há
  entrada para a pílula Inputs do launcher (tela inicial) listar), TV ao vivo e os blocos que devem ficar fora
  do Início.

Aplicada em 2026-10-22 e em uso diário desde então, sempre com o Início original no lugar: oito inicializações
a frio no total, entre os lotes e depois, e então um dia inteiro de uso normal. Inicialização normal todas as
vezes, sem travamentos; a troca de HDMI, a transmissão, o controle remoto e o IME continuam funcionando.

```bash
TV_HOST=<tv ip> tools/disable.sh examples/hisense-65d62qh/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/hisense-65d62qh/debloat.txt
TV_HOST=<tv ip> tools/theme.sh examples/hisense-65d62qh
```

`com.jamdeo.tv.vod` **não** está na lista de propósito: ele é o Início original e, com ele desativado, este
firmware não inicia Início nenhum na inicialização e o botão Início do controle para de responder. Como isso
se apresenta, e o que é preciso para substituir o Início neste aparelho, está escrito em
[`docs/devices/hisense-65d62qh.md`](../../devices/hisense-65d62qh.md) para quem estiver avaliando trocar
o launcher na própria TV.
