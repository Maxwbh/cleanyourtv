> Tradução para o português do Brasil de [docs/devices/whaley-wtv55k1.md](../../devices/whaley-wtv55k1.md). Em caso de divergência, prevalece a página em inglês.

# Whaley WTV55K1 (MStar helios, China, Android 5.0.2): `pm hide` é o único canal de debloat

Este é o relato do proprietário de um único aparelho, **não uma lista de debloat para as ferramentas do
repositório**. Neste firmware as ferramentas não conseguem aplicar nem desfazer nenhuma lista de pacotes
(veja a próxima seção), por isso não há, de propósito, nenhuma entrada em `examples/`
para esta TV. O que vem a seguir é o que o proprietário fez no próprio aparelho e o que isso
mudou, para que outro proprietário do mesmo firmware julgue por si.

A Whaley (Micro Whale) encerrou as atividades por volta de 2018–2020; este firmware não recebe
atualização desde dezembro de 2018 e nenhuma é esperada.

| Campo | Valor observado |
|---|---|
| Modelo comercial | `WTV55K1` (55") |
| Modelo / dispositivo Android | `WTV55K1` / `helios` (placa MStar 6A828) |
| Android / API | `5.0.2` / `21` |
| Build | `Fri Dec 7 08:47:15 CST 2018` |
| Versão do software da TV | `HELIOSR-02.08.03.1849508`, WUI `02.08.03.21` (tela Sobre) |
| Armazenamento / RAM | eMMC de 8 GB (7,28 GiB no total: 1 G /system + 1 G de backup de OTA + 4,95 G /data + 64 M /cache + partições do fabricante), RAM na faixa de 1 GB |
| Início original | `com.helios.launcher` |

## `pm disable-user` é recusado neste firmware

A partir do adb shell, `pm disable-user --user 0 <pkg>` falha para **todos** os
pacotes, inclusive pacotes que não pertencem ao shell:

```text
java.lang.SecurityException: Permission Denial: attempt to change component state
```

O `pm block` não existe mais no Android 5, e este é um build `user`, então
também não há caminho por root. O `tools/disable.sh` e o
`tools/restore.sh` do repositório só desativam e ativam, e é por isso que um arquivo de lista para
esta TV não poderia ser aplicado nem desfeito com as ferramentas do repositório.

## O que o proprietário fez no lugar: `pm hide`

O único canal que funciona e é reversível neste aparelho é:

```text
adb shell pm hide <pkg>     # hide a package
adb shell pm unhide <pkg>   # bring it back
```

O estado oculto sobrevive à reinicialização. Nada foi desinstalado; todos os pacotes abaixo
podem ser restaurados com `pm unhide`.

### Pacotes ocultados (17)

```text
cn.whaley.adsys                  # Whaley ad system
com.helios.ad.service            # ad service
com.helios.cleantools            # "cleanup" nag tool
com.helios.sports                # sports feed
com.helios.kids                  # kids mode
com.helios.globalmusic           # global music
com.xiami.tv                     # Xiami music (service dead since 2019)
com.helios.message               # push messages
cn.whaley.remotehelp.tv          # remote assistance
com.helios.remoteassisthelper    # remote assistance helper
com.helios.facerecognition       # face recognition
com.aliyun.ams.tyid              # Aliyun device-ID telemetry
com.aliyun.ic                    # Aliyun telemetry
cn.whaley.mobile.tv              # phone companion link
com.helios.appstore              # app store (apps go in via adb)
com.helios.guide                 # first-run guide
tv.whaley.usbinfostatics         # USB usage statistics reporting
```

### Deixados ativados de propósito

- `com.helios.launcher` — Início original.
- `com.helios.setting`, `com.helios.mediaplayer`, `com.helios.vod` —
  dependências do launcher.
- `com.iflytek.xiri`, `com.iflytek.xiri.recorder.svc`, `com.helios.voice`,
  `com.helios.heliosvoice` — a tecla de voz do controle remoto está presa a essa cadeia
  do fabricante e não pode ser reatribuída sem root.
- `com.yunos.*` / serviços de pagamento — não foram mexidos.
- `com.mstar.*` — serviços da placa.

## O que se calou (evidência de DNS)

Verificado ao vivo com os logs de consultas do AdGuard Home em 2026-10-24. Desde a inicialização, o
firmware original consulta estes a **mais de 30 consultas DNS/hora**:

- `*.aginomoto.com` — `ad.`, `wlslog.`, `u.`, `member.`, `appstore.`,
  `kids.`, `vod.`, `passport.`, `parse.`, `parse2.`, `parse3.`
- `scs.openspeech.cn` (iFlytek)
- `ic.tv.aliyun.com`

Depois que os pacotes acima foram ocultados e o aparelho reiniciado, tudo isso
parou: **zero consultas**, reverificado após uma redefinição de fábrica com os
pacotes ocultados de novo.

## Outras peculiaridades, todas conferidas no aparelho

- O `pm trim-caches` precisa de um sufixo: `1G` funciona, um número puro falha com
  "Invalid suffix".
- A instalação por cima de um app **em execução** é cancelada pela ROM;
  faça `am force-stop <pkg>` antes.
- O shell não consegue ler `/data/app` nem os diretórios de dados de outros pacotes, então nenhuma
  auditoria de tamanho por app é possível.
- Alguns applets toybox do aparelho são limitados (sem `head`/`wc`/`grep -E` em
  alguns lugares); em vez disso, envie a saída para o computador com um pipe.
- `/sdcard` está vazio nesta unidade (sem armazenamento adotável; o diretório público de cache
  recai no interno).
- O ADB na porta 5555 **não** é encaminhado para a WAN em um roteador iKuai de fábrica
  (conferido de um ponto de observação externo); exposição apenas na rede local, como de costume.
