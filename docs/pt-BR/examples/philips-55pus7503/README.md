> Tradução para o português do Brasil de [examples/philips-55pus7503/README.md](../../../../examples/philips-55pus7503/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips 50PUS7303/12: notas sobre o Philips Sources e o launcher

A Philips 50PUS7303/12 na Europa está registrada aqui como um segundo modelo testado no mesmo produto,
placa e build de firmware da 55PUS7503/12. O dono relata vários dias de uso sem problemas.

## Identifique o firmware exato

| Campo | Valor observado |
|---|---|
| Modelo comercial | Philips `50PUS7303/12`, Europa |
| Placa | `TPM17XE_96` |
| Produto | `PH7M_EU_5596` |
| SoC / memória | MediaTek MT5891 / aproximadamente 2 GB |
| Android / SDK | Android TV 8.0.0 / 26 |
| Build display | `OC release-keys`, incremental `4718` |
| Patch de segurança do Android | 2021-01-05 |
| Fingerprint | `Philips/PH7M_EU_5596/PH7M_EU_5596:8.0.0/OC/4718:user/release-keys` |

Esta é a geração TPM171E. Os valores de build acima foram lidos do backup original; nenhuma versão de firmware
comercial foi registrada. A lista da 65PUS8102 também usa este código de produto e build, mas as escolhas de
pacotes adicionais dela não foram validadas nesta 50PUS7303.

## Escolhas de pacotes testadas

A configuração da 50PUS7303 desativou os sete pacotes de feedback, tutorial, promoção, registro de logs e
recomendação das primeiras seções do [debloat.txt](../../../../examples/philips-55pus7503/debloat.txt). O launcher (tela inicial) original foi
substituído pelo CleanYourTV. Ela também desativou o Inscape ACR e o par de DAC da Philips
(`org.droidtv.candeebug`, `org.droidtv.gel`), que a lista agora desativa nos dois modelos, e os cinco pacotes
mostrados como opções comentadas no final daquele arquivo: adesivos de demonstração de loja, compartilhamento no
Twitter, a galeria de apps NetTV, Prime Video e Alexa. Essas opções continuam comentadas para preservar os
padrões da lista da 55PUS7503 e deixar os apps de streaming e os assistentes de voz disponíveis, a menos que o
dono escolha outra coisa.

Use as instruções de Apply e Undo no cabeçalho da lista. As verificações de porta HDMI, YPbPr e Netflix da
55PUS7503 não são afirmações de teste para a 50PUS7303.

## Tela inicial e Philips Sources

A tela inicial original era `com.google.android.tvlauncher`; o CleanYourTV agora é a Home. A TV ao vivo é
`org.droidtv.playtv`.

`org.droidtv.eum` (Ajuda da Philips) precisa continuar ativado para o menu Philips Sources neste aparelho. Com
ele desativado, pressionar o botão físico Entrada abria
`org.droidtv.channels/.sources.SourcesDrawerActivity`, o destino padrão dele, mas a gaveta fechava na hora com
uma `NullPointerException` em `bindToEumService`. Reativar `org.droidtv.eum` restaurou o menu, confirmado com o
controle físico.

Depois de algumas reinstalações do launcher, o `HomeKeyService` estava configurado mas não vinculado; um reinício
o restaurou. Reinstalações posteriores conectaram com sucesso, então isso não estabelece que um reinício seja
sempre necessário.

## Scancodes dos botões do controle

Estes scancodes de entrada do Linux foram observados no controle usado com esta 50PUS7303/12. Eles não são
keycodes do Android e não foram verificados em outros controles ou modelos TPM171E.

| Botão | Scancode |
|---|---|
| Vermelho | `398` |
| Verde | `399` |
| Amarelo | `400` |
| Azul | `401` |
| Entrada | `610` |

O destino padrão do botão Entrada é a gaveta Philips Sources descrita acima; mantenha `org.droidtv.eum` ativado
para ela. Atribuições de apps personalizadas e mapeamentos de toque/manter pressionado não estão incluídos aqui.

## Limitações de pacotes e testes

- Mantenha ativados a pilha de sintonizador/HDMI, o Philips Sources, os serviços de controle remoto e
  Bluetooth, o teclado, a Play Store e o Play Services, Chromecast, o Assistente, as atualizações de firmware e o
  Ambilight.
- O dono confirmou reprodução HDMI, recepção do sintonizador e reprodução de mídia USB pelo app integrado.
- Outras funções não são declaradas como testadas.

## Terceira unidade: Philips 49PUS7502/12 (um dia de uso)

Mesmo produto, placa e firmware acima, lidos da TV: `TPM171E`, `PH7M_EU_5596`, Android TV 8.0.0 (SDK 26),
build `OC release-keys` 4718, patch de segurança 2021-01-05, fingerprint
`Philips/PH7M_EU_5596/PH7M_EU_5596:8.0.0/OC/4718:user/release-keys`, 1920x1080, densidade 320. Foi uma tarde e
uma noite, não vários dias; as afirmações da lista acima não são repetidas para esta unidade.

**`tools/disable.sh` recusou dois pacotes desta lista nesta TV.** `org.droidtv.usagelogger` e
`org.droidtv.demome` têm `android.permission.TV_INPUT_HARDWARE`, então a proteção de entradas dele os pula
("the software layer under the HDMI/AV/tuner inputs"). Eles continuaram ativados aqui e nada foi forçado. Se os
donos da 50PUS7303 e da 55PUS7503 os desativaram por outro caminho, esse é o resultado deles; esta unidade não o
testou.

O que foi aplicado aqui, com os dois pulados pela proteção deixados ativados:

- O grupo de telemetria (Inscape ACR, o par de DAC, o logger do framework, Partner Setup, Market Feedback).
- O grupo de promoção da Philips e os tutoriais do Android TV, incluindo as três opções que a lista mantém
  comentadas (`org.droidtv.sticker`, `org.droidtv.twittershare`, `org.droidtv.nettv.market`).
- O launcher original e seus dois mecanismos de recomendação, substituídos pelo launcher de `launcher/`.
- Fora desta lista, por escolha do próprio dono: `com.google.android.videos`, `com.google.android.music` e
  `com.google.android.play.games`.

Mantidos: Netflix, Prime Video, YouTube, ZDF e ARD, Assistente, Alexa, Chromecast, atualizações de firmware,
`org.droidtv.eum`, Ambilight, DLNA e Play Store. Nenhum DNS privado foi definido.

Verificado nesta unidade, com capturas de tela da TV e toques de tecla via ADB: a tela inicial substituta como
Home (a activity retomada e a resolução da tela Início), movimentos do direcional de uma fileira, a pílula de Entradas
abrindo HDMI 4 (`org.droidtv.playtv` na frente, captura de tela vazia como esperado), Netflix, ZDF e ARD abrindo
pelos blocos e a tecla Início voltando, um reinício com a lista de desativados idêntica antes e depois, e a API
de controle da Philips ainda respondendo na porta 1926 (`tools/philips-api.py`). O dono pressionou os botões
Início, Entrada e Netflix do controle real e manteve o volume para cima pressionado: todos funcionaram com o
serviço de tecla Início vinculado. Não testado: recepção do sintonizador, mídia USB, Ambilight/Hue, DLNA.

**Ao ligar, cai na TV ao vivo.** Depois de um boot a frio, a TV abriu `org.droidtv.playtv` sozinha, então a tela
inicial não foi o que apareceu. Em `launcher/app/src/main/res/values/config.xml`, `power_on_home` sozinho não
mudou isso; com `power_on_home_always` também true, e o launcher instalado com o serviço de tecla Início, o boot a
frio seguinte subiu na tela inicial. Isso bate com a nota para a Philips 65OLED706 em `docs/TROUBLESHOOTING.md`.
O launcher substituto usou `org.droidtv.playtv` como `live_tv_package`; Assistir TV também está na pílula
Inputs.

**O Android 8 não tem Depuração sem fio.** A depuração USB sozinha abre a porta 5555. Nenhum aviso
"Allow USB debugging?" (permitir depuração USB?) apareceu na primeira tentativa (o handshake deu timeout);
depois de um reinício completo (não espera), a conexão funcionou, como sugere o cabeçalho da lista. Desligar a
depuração USB fechou a porta de novo.

## Quarta unidade: Philips 55PUS7363/12 (uma noite)

Mesmo produto, placa e firmware acima, lidos da TV: `TPM171E`, `PH7M_EU_5596`, Android TV 8.0.0 (SDK 26),
build `OC release-keys` 4718, versão de software `TPM171E_R.107.001.143.000`, patch de segurança 2021-01-05. A
etiqueta nomeia o chassi `TPM18.1E LA`; o firmware se identifica como TPM171E mesmo assim. Esta unidade tem a
própria lista, [debloat-55pus7363.txt](../../../../examples/philips-55pus7503/debloat-55pus7363.txt), porque o dono foi além do `debloat.txt`: o app de
exemplo Opera TV SDK e, como opções comentadas, Alexa, os antigos apps do Google Play, a galeria de apps NetTV
inteira com seus web apps e o DLNA. O cabeçalho dela traz as linhas Apply e Undo e o que foi verificado.

**O aviso RSA** não apareceu até que as autorizações de depuração USB fossem revogadas, a depuração desligada e
ligada de novo e a TV desligada e religada na tomada. Uma reconexão simples, e uma reconexão depois de um
reinício pela tomada sem a revogação, deixaram a conexão `unauthorized`.

**`org.droidtv.usagelogger` e `org.droidtv.demome`** foram desativados com `TVINPUT_ALLOW=1` depois de conferir
que nenhum dos dois atende uma entrada de TV
(`cmd package query-services -a android.media.tv.TvInputService` lista apenas `com.mediatek.tvinput`,
`com.mediatek.agent` e VLC). A tela inicial, o botão Fonte real, o HDMI 2 e um reinício foram verificados
depois.

**Galeria NetTV.** O bloco "Philips TV Collection" é `org.droidtv.nettv.market`. O dono mudou para apps da Play
Store e desligou juntos a galeria, os três pacotes de serviço dela e os três web apps pré-instalados;
`org.droidtv.nettvbrowser` continuou ligado. Netflix e MagentaTV ainda abriam a partir da tela inicial depois.

**Um app pausado em segundo plano.** O ZDF Mediathek, deixado pausado com a tecla Início em vez de fechado com
Voltar, ocupava cerca de 78% de CPU no `dumpsys cpuinfo`, e a TV inteira ficava perto de 54% ocupada; depois de
`am force-stop`, a TV caiu para cerca de 5%. Isso é o app, não o debloat. As três escalas de animação do Android
foram definidas em 0.5 neste aparelho a pedido do dono (`settings put global window_animation_scale 1` e as duas
irmãs desfazem).

**Ao ligar**, voltou na última entrada (HDMI 2), não na tela inicial, e o dono manteve assim; o botão Início real
abria o launcher substituto sem `HOME_KEY_SERVICE`. Sem antena conectada, `live_tv_package` foi deixado vazio e
`org.droidtv.playtv` continuou em `hidden_apps`. Não testado aqui: recepção do sintonizador, Ambilight,
reprodução USB, envio via Chromecast.

## Quinta unidade: Philips 55OLED903/12 (uma semana)

A Philips 55OLED903/12 na Europa está registrada aqui como uma quinta unidade testada no mesmo produto, placa e
build de firmware: fingerprint `Philips/PH7M_EU_5596/PH7M_EU_5596:8.0.0/OC/4718:user/release-keys`, patch de
segurança 2021-01-05. É um OLED de 2017 na mesma plataforma TPM171E dos modelos LED acima.

### TVINPUT_ALLOW nesta unidade

Nesta 55OLED903/12, `org.droidtv.demome` e `org.droidtv.usagelogger` pedem
`android.permission.TV_INPUT_HARDWARE` sem atender um `TvInputService`, então a proteção do `tools/disable.sh`
os pula, a menos que o lote que contém esses dois seja aplicado com `TVINPUT_ALLOW=1`. O sintonizador e as
entradas HDMI são atendidos por `com.mediatek.tunerservice` e `com.mediatek.tvinput`, que continuam ativados;
depois do reinício, a reprodução HDMI e o menu Philips Sources do botão físico Entrada foram confirmados
funcionando com os dois desativados. Em outra unidade, verifique as entradas antes de confiar nesta leitura.

### Escolhas de pacotes testadas

Todas as linhas ativas do [debloat.txt](../../../../examples/philips-55pus7503/debloat.txt) foram aplicadas, mais as três opções comentadas que a
50PUS7303 e a 49PUS7502 também ativaram: adesivos de demonstração de loja, compartilhamento no Twitter e a
galeria de apps NetTV. Prime Video e Alexa foram mantidos nesta unidade (escolha do dono). O launcher original
só foi desativado depois que o launcher substituto respondeu a HOME, conforme a proteção da tela inicial.

### Comportamento ao ligar (sem antena)

Esta unidade não tem antena, mas o firmware ainda abre o app de TV ao vivo (`org.droidtv.playtv`) ao ligar. O
launcher foi, portanto, compilado com `HOME_KEY_SERVICE=1` e `power_on_home_always=true`: depois que o firmware
coloca a TV ao vivo na frente, o launcher volta para a tela inicial sem nenhum toque de tecla. Verificado em um
reinício: sem nenhuma tecla pressionada, `mResumedActivity` é o launcher. Um aparelho com antena que queira a TV
ao vivo ao ligar deve usar `boot_to_live_tv` em vez disso, nunca os dois.

### Reconferência depois de uma semana

Aplicado em 2026-11-22 e reconferido no aparelho em 2026-11-29: todas as linhas da lista continuavam
desativadas, nada tinha se reativado sozinho no boot, os serviços de entrada HDMI e sintonizador continuavam
atendidos e a API de controle JointSpace/Ambilight respondia na porta 1926. O dono relata o controle físico
(repetição de Volume, Início, Fontes) funcionando normalmente.

## TV ao vivo na 55PUS7503/12: logotipos de canais, guia e relógio

Visto na Espanha na primeira unidade, a 55PUS7503/12, versão de software `TPM171E_R.107.001.143.000`, com uma
antena. Nada disso parece relacionado ao debloat, e não foi verificado nas outras unidades.

**Logotipos de canais ausentes ou desatualizados.** `com.example.tvcontentprovider` compara os nomes dos canais
com um banco de logotipos datado de março de 2021 que vem dentro do app. Vários canais sem logotipo têm nomes que
não estão nele, embora alguns nomes que batiam também não tivessem logotipo, o que não foi explicado. La Séptima,
um canal que não existia em 2021, ainda mostrava o logotipo do Atreseries. Nenhum código de download foi
encontrado no app, então o banco integrado parece depender de atualizações de firmware.

Logotipos gravados à mão pelo provider de TV do Android (`content://android.media.tv/channel/<id>/logo`, PNG
136x104) permaneceram após um reinício: no boot o app só olha para canais que não têm logotipo. O comando
`content` deste build não tem `write`, então é preciso um pequeno auxiliar rodado pelo shell ADB, e o
`org.droidtv.playtv` foi reiniciado depois para recarregá-los. O app de código aberto
[Channel Logos](https://github.com/berkbb/tv_channel_logos) diz que faz o mesmo em um aparelho TPM171E; ele não
foi instalado aqui. Não testado: se os logotipos sobrevivem a uma nova busca de canais.

**Programação de outro canal no guia.** Com os dados do guia definidos como From the Internet (Da Internet), La
Séptima listava a programação do Clan, um canal diferente. Mudar para From the Broadcaster (Da emissora)
corrigiu. A configuração fica em TV Guide no menu Options do guia; o manual também a lista em All Settings >
General Settings > Advanced. O manual diz que From the Broadcaster é o padrão, que a TV pode mudar para a
Internet sozinha e que gravações feitas com uma fonte ficam ocultas enquanto a outra está selecionada. Com os
dados da emissora, um canal pode ficar vazio até a TV ter sido sintonizada na frequência dele.

**Relógio uma hora adiantado depois de um reinício.** Com o modo de relógio automático em Automatic, a TV voltou
em `Etc/GMT-2` em dezembro, embora o sinal de horário da transmissão dissesse UTC+1, e o guia acompanhou.
Settings > Region and language > Clock > Auto clock mode > Country dependent (Configurações > Região e idioma >
Relógio > Modo de relógio automático > Dependente do país) e depois escolher o fuso horário de novo definiu
`Europe/Madrid`. Continuou certo depois de outro reinício e no dia seguinte. Não se descobriu por que aconteceu.
