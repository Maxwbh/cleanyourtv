> Tradução para o português do Brasil de [docs/devices/pptv-p34a4p.md](../../devices/pptv-p34a4p.md). Em caso de divergência, prevalece a página em inglês.

# PPTV p34a4p (Suning PPTV, Amlogic, China, Android 5.1.1): três camadas de anúncios atrás de um launcher travado

Relato do dono de um aparelho, que dá suporte à lista em `examples/pptv-p34a4p/`. A lista remove a
camada 1 dos anúncios; esta nota cobre o que uma lista de pacotes não alcança neste firmware: o
anúncio em vídeo na animação de boot, os anúncios na camada de rede e por que o launcher (tela inicial) original não pode ser substituído.

| Campo | Valor observado |
|---|---|
| Modelo comercial | `p34a4p` (Suning PPTV) |
| Android / API | 5.1.1 / 22 |
| Build | `LMY47V.20251117` |
| Tela inicial original | `com.pptv.launcher` |
| TV ao vivo | `com.pptv.tv` |
| RAM / armazenamento | 1 GB de RAM |
| ADB | porta 5555, sem autenticação (`ro.adb.secure=0`); depuração de rede reaberta pelo dono após cada ciclo de energia |

## `pm disable-user` é recusado

`pm disable-user --user 0 <pkg>` falha para todos os pacotes com uma SecurityException (tentativa de
mudar o estado de componente — a mesma barreira dos aparelhos [FFalcon r34a0](../../../examples/ffalcon-r34a0-cn/debloat.txt)
e [Whaley WTV55K1](whaley-wtv55k1.md) no Android 5.x). O `tools/disable.sh`
e o `tools/restore.sh` do repositório não funcionam aqui; a lista é aplicada com `pm hide`, desfeita com
`pm unhide`, e o estado oculto sobrevive a reinicializações.

## Camada 2: o anúncio em vídeo na animação de boot

O `/system/bin/bootanimation` da Amlogic neste build reproduz um anúncio em vídeo de ~35 s antes da tela inicial
(strings `has video advert` / `playAdvert` no binário; o cache fica em `/data/tvad`,
acessível só ao sistema; o clipe original é `/system/media/settings_video.mp4`). Nenhum app o desenha, então nenhuma
lista de pacotes e nenhuma regra de DNS o afeta. Cinco propriedades o desligam, e sobrevivem a reinicializações:

```sh
adb shell "setprop persist.sys.videoadvert 0; setprop persist.sys.picadvert 0; \
            setprop persist.sys.advert 0; setprop persist.sys.advert_enable 0; \
            setprop persist.sys.advert_status 0"
```

Alguma coisa volta `persist.sys.advert` para 1 depois do boot; com `videoadvert=0`, o anúncio continua
desligado de qualquer forma.

## Camada 3: anúncios na camada de rede

O que a lista de pacotes não alcança: o launcher original embute um SDK de anúncios que puxa imagens de banner
de `hifuntv.com` e `huan.tv`, e o app de transmissão LeBo (`com.hpplay.happyplay.aw`, o receptor DLNA/AirPlay
que esta TV realmente usa) exibe promoções de `ad.hpplay.cn` antes de transmitir. Bloqueá-los na
rede está fora do que este repositório cobre; se você fizer isso, mantenha `cibntv.net` (os streams dos apps de vídeo e
o Dangbei Market incluído) e `sdkauth.hpplay.cn` / `vipauth.hpplay.cn` (autenticação da transmissão)
acessíveis, ou a reprodução e a transmissão quebram.

## O travamento no launcher

O filtro de intent HOME do launcher original carrega uma categoria personalizada `android.intent.category.HOME.pptv`
(além de `TV_HOME`, `COMMON_HOME`, `HOME` e `DEFAULT`), e nenhum seletor de HOME jamais
aparece. Ocultar o `com.pptv.launcher` funciona em tempo de execução — um launcher de terceiros assume a
tecla HOME imediatamente —, mas, depois de reiniciar, a tecla morre: a resolução de HOME no boot
não encontra candidato, o aparelho sobe em uma página de informações do sistema, e só `pm unhide` via ADB
o traz de volta. O ADB sobrevive a todo o procedimento, então o estado é recuperável, mas o launcher
original permanece.

Um launcher de terceiros (Dangbei 3.3.6, dos links de download do próprio fornecedor) faz sideload e
roda neste aparelho — ~88 MB de RSS contra os ~125 MB do launcher original —, mas não pode ser definido como Início
pelo mecanismo acima. A versão do Dangbei Market do fornecedor filtra completamente os apps de área de trabalho do
catálogo (a própria API dele serve a lista de apps; nenhuma categoria de launcher é retornada).
Reempacotar um launcher com `HOME.pptv` no filtro não foi tentado.

## O vigia de reinstalação

`com.pptv.search`, `com.pptv.usercenter` e o launcher embutem cada um um `MyInstallReceiver`
que escuta `PACKAGE_REMOVED` e tenta baixar e reinstalar o pacote
(palavra-chave no log `installAppDownload`). Ele precisa da permissão `INSTALL_PACKAGES`, então, uma vez que os
três pacotes que a têm estejam ocultos, a cadeia está morta — nada voltou ao longo de um dia
de reinicializações. O receiver do `com.pptv.usercenter` vem quebrado de fábrica (`ClassNotFoundException`
nos próprios logs).

## O lote que travou, e por que a lista é curta

Um segundo lote de oito ocultações (`search`, `usercenter`, `terminalmanager`, `tvhousekeeper`,
`microhelper`, `remoteota`, `upgrad`, `karaok`) colocou o launcher em um loop de travamento no boot
até que os oito fossem reexibidos; o culpado nunca foi isolado, então a lista entregue mantém todos
eles e documenta o experimento. Oculte um de cada vez, com uma reinicialização entre um e outro.
