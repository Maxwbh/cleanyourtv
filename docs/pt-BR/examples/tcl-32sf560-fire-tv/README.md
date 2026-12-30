> Tradução para o português do Brasil de [examples/tcl-32sf560-fire-tv/README.md](../../../../examples/tcl-32sf560-fire-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 32SF560 (TCL Fire TV Edition, Fire OS 7.7.1.7)

TCL Fire TV Edition de 32", modelo Amazon `AFTSHN02`, codinome `shine`, Fire OS 7.7.1.7 sobre Android 9
(SDK 28), build `PS7717.5741N.0036408028416` - a mesma build de `toshiba-fire-tv-aftha004/`, que junto com
`amazon-fire-tv-afttiff43/`, `amazon-fire-tv-stick-lite-2020/`, `insignia-ns55f301na25/` e
`amazon-fire-tv-afteu014/` foi o ponto de partida desta lista. Aparelho europeu com sintonizador DVB. Feito
pelo Wi-Fi em 24 de outubro de 2026 com `tools/tv.py` (adb-shell, sem binário adb; a porta 5555 abre assim que
a depuração ADB é ligada, sem pareamento), em quatro lotes, com uma captura de tela depois de cada um e um
reinício no final.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 83 pacotes que foram desativados, agrupados e comentados, mais os 10 que o Fire OS protege |

Todos os comandos rodam a partir da raiz do repositório com o IP da TV em `TV_HOST`.

## O que funcionou e o que não funcionou

**Debloat: sim.** O ACR da Amazon (que também lê a entrada HDMI), todo envio de métricas e logs, o ID de
publicidade e os lances de anúncios, Shopping, conteúdo de demo de loja, os tutoriais do controle, as promoções
e popups, as fileiras de recomendações, Fire TV Channels, Amazon Music, Photos, Kids, miniTV e Luna, o Silk e
o atalho de site dele, os serviços de sincronização de conta, os placeholders `dummy.*`, os auxiliares da
Alexa, os receptores Miracast e DIAL, impressão e o promotor de OTA forçada. Aplicado em quatro lotes com uma
captura de tela depois de cada um, depois reiniciado: os 83 continuaram desativados através desse reinício, e
HDMI, Live TV, Configurações e os apps de streaming instalados por sideload foram confirmados no aparelho
depois. Dez pacotes são protegidos (`Cannot disable a protected package`) e ficam fora da lista; o cabeçalho
de `debloat.txt` os nomeia.

**Launcher: não.** Isto é Fire OS, não Google TV. `com.amazon.tv.launcher` reivindica a tela Início com prioridade 950
e é um pacote protegido, `cmd package set-home-activity` imprime Success e não muda nada, e o filtro HOME de um
launcher de terceiros fica em 0 porque o Fire OS ignora a prioridade de um app que ele não assinou. Então
`launcher/build-and-install.sh` não se aplica aqui: o launcher original mantém a tela Início e o banner principal no
topo dela, que é o feed do próprio launcher. As fileiras de recomendações abaixo desse banner somem depois que
`media.recommendations` e `kso.blackbird` são desligados. Launchers que se colocam *por cima* da tela Início da Amazon
com um serviço de Acessibilidade são trabalho de um fork e vivem [no showcase](https://github.com/Gathin23/cleanyourtv/blob/main/SHOWCASE.md),
não nesta lista.

## Aplicar e desfazer

```
TV_HOST=<tv ip> tools/disable.sh examples/tcl-32sf560-fire-tv/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/tcl-32sf560-fire-tv/debloat.txt com.amazon.tv.launcher
TV_HOST=<tv ip> tools/tv.py 'pm enable com.amazon.cloud9'      # one app back
```

## Notas

- `com.amazon.vizzini` (voz da Alexa) não está listado: o Fire OS o reativa a cada boot no 7 e no 8, então o
  botão do microfone vai e volta. `com.amazon.vizzini.ftvcds` continua desligado. Definir
  `secure voice_disabled=1` também não sobrevive a um reinício.
- Os pacotes de OTA obrigatória são protegidos, então as atualizações de firmware e de segurança continuam
  rodando; só `com.amazon.tv.forcedotaupdater.v2`, o promotor de atualização, está desativado.
- Uma configuração foi mudada à mão, e ela não faz parte da lista:
  `settings put global com.amazon.tv.settings.featured_item_video_enabled 0` desliga o vídeo de anúncio com
  reprodução automática no banner principal da Home. `limit_ad_tracking` e `amz_limit_ad_tracking` já eram `1`.
- O DNS privado deliberadamente não foi configurado: o roteador já filtra por domínio, e o DNS privado faria a
  TV contornar essas regras. As fileiras Sponsored são o feed do próprio launcher e são afetadas apenas em
  parte por qualquer um dos dois.
- A barra de favoritos na tela Início mantém blocos de pacotes que agora estão desativados (Music, Photos, Kids,
  Silk): destaque um, aperte o botão ☰ e remova-o.
- O gravador de tela retorna quadros pretos para o Netflix e outros apps com DRM (o `screencap` não é um bug
  desta lista); verifique `dumpsys activity activities | grep topResumedActivity` no lugar.
- Espere cerca de 20 segundos depois do último `pm disable-user` antes de reiniciar: o Android grava o estado
  dos pacotes no disco com um atraso, e um reinício imediato pode perder a última mudança.
