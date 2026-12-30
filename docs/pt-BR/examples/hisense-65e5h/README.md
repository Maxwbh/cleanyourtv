> Tradução para o português do Brasil de [examples/hisense-65e5h/README.md](../../../../examples/hisense-65e5h/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 65E5H: ADB pelo menu de fábrica, e o que esta lista muda

Relato de proprietário sobre uma Hisense 65E5H do mercado chinês rodando JuUI 9 no Android 9. A lista testada é
[debloat.txt](../../../../examples/hisense-65e5h/debloat.txt); ela mantém a tela Início e a TV ao vivo originais, portanto é só debloat. Uma segunda
unidade com a mesma placa e o mesmo build, uma Hisense 85U7G PRO da China, está [abaixo](#segunda-unidade-hisense-85u7g-pro).
A lista dela é [debloat-85u7g-pro.txt](../../../../examples/hisense-65e5h/debloat-85u7g-pro.txt).

| Item | Valor |
|---|---|
| Modelo comercial | Hisense 65E5H, China |
| `ro.product.model` / `ro.product.device` | `VIDAA_TV` / `MTK9652` |
| Placa | `hisense_m7642_cn` |
| Android / API | 9 / 28 |
| Build | `PPR2.180905.006.A1 release-keys`, incremental `02.02.60.01` |
| Painel | informado como 1920x1080, densidade 320 |
| ABIs | somente `armeabi-v7a` |
| `ro.adb.secure` | `1` |
| `service.adb.tcp.port` | `5555` |
| Pacotes | 126 instalados, 0 desativados de fábrica |
| Home original / TV ao vivo | `com.jamdeo.tv.vod` / `com.jamdeo.tv.livetv` |

| Arquivo | Conteúdo |
|---|---|
| `debloat.txt` | Os 29 pacotes que foram desativados, agrupados e comentados |
| `debloat-85u7g-pro.txt` | Os 26 pacotes desativados na 85U7G PRO |

## Ativando o ADB

As configurações nativas do Android ficam escondidas atrás do menu de fábrica nesta TV, a mesma rota que a
[E5Q Pro](../hisense-e5q-pro/README.md) documenta para o firmware dela:

1. **Configurações → Som → Configurações avançadas → Balanço de som** (设置 → 声音 → 高级设置 → 音量平衡).
   Se o Dolby Atmos estiver ativado, o Balanço de som não pode ser aberto: desligue primeiro o efeito Dolby e
   restaure suas configurações de som depois.
2. Alterne as teclas OK e Menu/Settings do controle até aparecer a tela de fábrica com um grande **M**,
   aperte Menu para abrir o menu de fábrica e mude **Options (选项) → ToFac** de U para M.
3. Reinicie. Abra a página de informações de versão/aparelho (本机信息) e aperte a tecla Menu cerca de cinco
   vezes para chegar às configurações nativas do Android: **About → Build number** (Sobre → Número da versão)
   várias vezes, depois **Developer options → USB debugging** (Opções do desenvolvedor → Depuração USB).
4. Quando o trabalho terminar, volte o ToFac de M para U e reinicie. O modo M é o que as notas da E5Q Pro
   apontam como bloqueando a verificação de OTA, e deixar a TV nele não serve para nada; a chave ADB
   autorizada sobrevive à volta. Desligue a depuração USB também: neste firmware, ela também deixa o ADB aberto
   na porta 5555 por Wi-Fi.

`service.adb.tcp.port` já é 5555, então ligar a depuração USB abre a porta por Wi-Fi; não há um botão separado
de depuração de rede e não é preciso cabo.

`ro.adb.secure=1`, então o computador precisa ser autorizado uma vez. Esta unidade demora a mostrar o aviso:

- A caixa de diálogo é desenhada pela camada Android. Se a TV estiver mostrando HDMI ou a imagem da TV ao vivo,
  o aviso existe mas não pode ser visto; fique na tela inicial do JuUI ou dentro das páginas nativas de
  Configurações.
- Se nenhum aviso aparecer, feche o que estiver empilhado na tela, use **Revoke USB debugging
  authorizations** (撤销 USB 调试授权), desligue e ligue a depuração USB e reconecte.
- Se `adb connect` disser `failed to authenticate` em um segundo e nada nunca aparecer na TV, confira se o
  computador tem alguma chave (`~/.android/adbkey`). Um adb sem chave não envia chave pública, então a TV não
  tem sobre o que perguntar. `adb keygen <file>` grava uma, ou deixe uma primeira execução normal criá-la.

## Uma particularidade do firmware que vale conhecer

Reiniciar logo depois de `pm disable-user` pode perder a desativação: o primeiro lote aplicado aqui voltou
ativado depois de um reinício cerca de 30 s depois, e os mesmos pacotes persistiram quando o reinício esperou um
minuto. Espere um minuto, reinicie e confirme com `pm list packages -d`.

## O que a lista não toca

Home (`com.jamdeo.tv.vod`), TV ao vivo (`com.jamdeo.tv.livetv`), `com.jamdeo.tv.service`,
`com.hisense.tv.inputs`, `com.hisense.tv.baseservice` e `com.hisense.tv.tiletransition` (sem este último, o
painel de fontes abre, mas trocar de entrada não faz nada, sem aviso), o pareamento Bluetooth
(`com.hisense.bluetoothpair`), o teclado Sogou TV, o OTA (`com.jamdeo.updateservice`,
`com.hisense.usbupgrade`), o conjunto de voz, a transmissão, `com.hisense.childlock`, os pacotes de NAS e
`com.ju.miguvideoTV.cmcc` (escolha do proprietário). `com.hisense.aiot` deliberadamente não é tocado: a
família aiot mandou outra placa Hisense para o Android Recovery.

## Resultado

Aplicada em seis lotes, com um reinício a frio depois de cada um: 29 pacotes continuam desativados, a tela Início
inicia, o Wi-Fi reconecta, o painel de entradas/fontes e o serviço de pareamento Bluetooth continuam rodando, e
o buffer de falhas continua vazio. As fileiras patrocinadas da tela inicial do JuUI são buscadas pelo próprio
`com.jamdeo.tv.vod`, então permanecem - só trocar o launcher as remove, e isso não foi tentado neste firmware.

## Segunda unidade: Hisense 85U7G PRO

Uma 85U7G PRO comercial da China, sondada em 2026-11-14. Mesma placa e mesmo firmware da 65E5H:
`VIDAA_TV` / `MTK9652` / `hisense_m7642_cn`, Android 9 (API 28),
`U7G_PRO-user 9 PPR2.180905.006.A1 02.02.60.01 release-keys`. ABIs `armeabi-v7a` e `armeabi`.
127 pacotes instalados e nenhum desativado antes. A tela Início original e a TV ao vivo são os mesmos pacotes, e
ambos continuam ativados.

A depuração USB já estava ligada. `ro.adb.secure` é `1` e `service.adb.tcp.port` é `5555`, como na
65E5H. Os passos do menu de fábrica acima são a rota daquela TV e não foram usados aqui, então esta página não
afirma que eles abrem a depuração em uma 85U7G PRO.

[debloat-85u7g-pro.txt](../../../../examples/hisense-65e5h/debloat-85u7g-pro.txt) é a lista da 65E5H menos os três pacotes que esta unidade não
instala: `com.hisense.platformreport`, `com.hisense.tv.weather` e `com.hisense.tv.fitmirror`.
`fusion.android.tv.demo` está instalado e não foi tocado. O gerenciador de microfone de karaokê continua
ativado. A linha `settings put secure screensaver_enabled 0` do cabeçalho da 65E5H não foi executada aqui.

```
TV_HOST=<tv ip> tools/disable.sh examples/hisense-65e5h/debloat-85u7g-pro.txt
TV_HOST=<tv ip> tools/restore.sh examples/hisense-65e5h/debloat-85u7g-pro.txt
```

Os 26 pacotes foram desativados de uma só vez. Um reinício cerca de um minuto depois deixou todos os 26
desativados, e a tela Início original ainda iniciou. Reiniciar antes de cerca de um minuto perdeu uma desativação na
65E5H, e a mesma espera foi usada aqui. Esta é uma sessão em um único dia, não vários dias de uso.

Não acrescente `com.jamdeo.tv.vod`. Desativar esse pacote e depois esperar o bastante para a desativação
persistir deixou um reinício sem nenhuma Home: nada tinha o foco, HOME não resolvia para nenhuma activity, e
não foi possível iniciar outro launcher até `com.jamdeo.tv.vod` ser ativado de novo. O shell também é recusado
quando tenta desativar somente `com.ju.main.launcher.LauncherActivity`.

O launcher de referência pode conviver com o JuUI, com o launcher original mantido ativado. Depois de
`cmd package set-home-activity`, a tecla Início abre `com.gathin.tvhome`. Um boot a frio ainda inicia
`com.jamdeo.tv.vod`. Apontar `stock_home_redirect` para esse pacote e ativar o serviço de acessibilidade do
launcher não tirou a imagem do JuUI em cerca de um minuto, e o serviço não estava vinculado, então esta
unidade não mostra uma passagem automática.

O vídeo antes da área de trabalho não é um desses pacotes. `mstar.hardware.bootvideo` reproduz arquivos de
`/bootad/local/misc/` (`ro.his.ad.adpath`; a partição `bootad` é `mmcblk0p27`). Nesta unidade, esses arquivos
eram `third_party_bootvideo.mp4` e `third_party_fast_bootvideo.mp4`, e
`persist.sys.video_advert_time` era 16143. Desativar `com.hisense.service.ad` não para um vídeo que já está
lá. Remover os dois arquivos parou o vídeo de terceiros; a tela de abertura do JuUI ainda é exibida. O serviço
de anúncios já estava desativado, e o diretório continuava vazio após o reinício seguinte.
