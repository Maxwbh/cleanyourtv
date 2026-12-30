> Tradução para o português do Brasil de [docs/devices/sony-kd-65a8f-tw.md](../../devices/sony-kd-65a8f-tw.md). Em caso de divergência, prevalece a página em inglês.

# Sony KD-65A8F (firmware de Taiwan): relatório de compatibilidade

Limpeza inicial e troca para o launcher (tela inicial) de referência em uma TV OLED de 65 polegadas do mercado
de Taiwan em 24 de outubro de 2026, com retorno do proprietário e verificações com o controle remoto físico
em 29 de outubro. A troca do Início passou na sua verificação original após reinicialização. A regressão do
botão Apps dedicado foi reproduzida, e depois uma solução alternativa de layout de entrada passou nas
verificações físicas do proprietário sem quebrar a repetição do volume mantido pressionado. O proprietário
informou depois que as verificações de reinicialização solicitadas também passaram. Isso não altera o
roteamento subjacente do launcher nem estabelece a confiabilidade de todos os recursos.
A falha mais antiga, sem relação, do botão Google Play tem um recurso alternativo nativo da Play Store
verificado pelo proprietário.
Isto continua sendo uma nota de compatibilidade, não uma lista de debloat executável totalmente
validada. O modelo comercial foi fornecido pelo proprietário; o Android informa um modelo de plataforma
genérico.

## Firmware original da Sony

O firmware foi registrado antes de qualquer mudança de pacotes. Nenhum firmware foi gravado
nem atualizado durante esta sessão.

| Campo | Valor registrado |
|---|---|
| Modelo comercial informado pelo proprietário | Sony `KD-65A8F`, Taiwan |
| Modelo Android | `BRAVIA 4K GB ATV3` |
| Produto / dispositivo | `BRAVIA_ATV3_4K_TW` / `BRAVIA_ATV3_4K` |
| Android / API | `9` / `28` |
| Build display ID original da Sony | `BRAVIA_ATV3_4K_TW-user 9 PTT1.190515.001.S54 672201 release-keys` |
| Build incremental | `672201` |
| Patch de segurança | `2022-01-05` |
| Plataforma | MediaTek `mt5891` |

O fingerprint completo registrado é:

```text
Sony/BRAVIA_ATV3_4K_TW/BRAVIA_ATV3_4K:9/PTT1.190515.001.S54/672201:user/release-keys
```

Estes são os identificadores de firmware exatos informados pelo sistema. Uma versão `PKG...` separada da Sony,
da tela Help da TV, não foi capturada e não é deduzida
do número de build. Não se estabeleceu que a variante OLED de Taiwan seja equivalente
aos modelos LCD dos EUA/Canadá ou da UE que compartilham a família de build S54 / 672201.

## Troca do launcher e resultado após reinicialização

O launcher de referência foi compilado a partir do commit
`cc4c7c596c089c4a16f39480fef75c3349469bf9`, versão 2.7 / versionCode 8. Apenas
a configuração de recursos específica da TV foi alterada; fontes Java, manifest,
permissões e níveis de SDK não mudaram. A compilação teve sucesso em um host Raspberry
Pi ARM64 usando um JDK 21 local do usuário e a substituição nativa do AAPT2 do Debian.

O componente de Início original era:

```text
com.google.android.tvlauncher/.MainActivity
```

O substituto foi instalado e aberto explicitamente enquanto o Início original continuava
ativado. Pressionar Início ainda voltava para o original durante esse teste, como esperado.
Depois que o proprietário aprovou a troca:

- O Início original respondia a HOME com prioridade 2, o substituto com prioridade 0, e o `FallbackHome` das
  configurações da Sony com prioridade -1000. Nenhum assistente de configuração reivindicava HOME.
- `set-home-activity` informou `Success` com o Início original ativado, mas tanto o
  resolvedor de HOME quanto a janela em foco ainda selecionavam o Início original.
- Desativar apenas `com.google.android.tvlauncher` e definir
  `com.gathin.tvhome/.MainActivity` novamente fez as duas verificações selecionarem o substituto.
  Nenhum pacote de assistente de configuração foi desativado.
- Uma reinicialização posterior mudou o boot ID do kernel e terminou normalmente. O ADB
  reconectou, o substituto já estava em foco antes de uma tecla Início ser
  injetada, e tanto o resolvedor de HOME quanto o Início injetado o selecionaram.
- O conjunto original de pacotes desativados, mais os sete pacotes da limpeza inicial
  e o Início original, continuaram desativados depois dessa reinicialização. Outros pacotes ativados,
  registros de serviços de entrada, valores de exibição, proteção de tela, tempo limite, teclado
  e configurações de acessibilidade permaneceram iguais nas comparações registradas.

Os assistentes de acessibilidade opcionais de Início/Input não foram ativados. O proprietário
informou que as verificações físicas de Início, Input, Settings, atalhos de apps e volume mantido
pressionado foram normais antes da reinicialização final do launcher. Foram verificações
agrupadas do proprietário, não testes instrumentados separados de cada botão. O retorno de 29 de
outubro constatou que o botão Apps dedicado não funciona depois da troca;
o relato agrupado anterior não pode ser lido como validação individual desse
botão. Veja a regressão e os resultados da revisão abaixo.

## Entradas Sony e configurações OLED

A configuração local usou `com.sony.dtv.tvx` como `live_tv_package` e ocultou
`com.sony.dtv.tvx` e `com.sony.dtv.tvxlauncher.programguide` apenas da grade
de apps. Nenhum dos dois pacotes, nem os serviços de HDMI/sintonizador, foi desativado.

A interface informava um tamanho físico de 1920 x 1080 e densidade 320, sem substituições.
Esses valores não foram alterados; eles descrevem a interface, não a resolução
nativa do painel OLED. A proteção de tela e as configurações de espera existentes do sistema foram
preservadas. A proteção de tela de relógio do launcher não foi selecionada, e seu relógio
opcional de inatividade na tela inicial permaneceu desligado.

## Mudanças de pacotes registradas, não uma lista recomendada

A desativação de pacotes usou `pm disable-user --user 0`; nada foi desinstalado e nenhum dado
de app foi apagado. Os sete pacotes a seguir formaram o lote inicial de limpeza
e foram verificados após a reinicialização:

| Pacote | Finalidade registrada |
|---|---|
| `tv.samba.ssm` | Reconhecimento do que se assiste pela Samba TV |
| `com.sony.dtv.sonyselect` | Ponto de entrada de conteúdo/promoções Sony Select |
| `com.sony.dtv.discovery` | Interface de conteúdo Sony Discover; ressalva sobre processo persistente abaixo |
| `com.google.android.tvrecommendations` | Serviços de recomendação do Google |
| `com.sony.dtv.demomode` | Modo de demonstração de loja |
| `com.sony.dtv.demosupport` | Suporte à demonstração de loja |
| `com.sony.dtv.multiscreendemo` | Demonstração multitela de loja |

O Início original foi uma oitava mudança separada, feita somente depois que o substituto foi
testado. Um lote posterior, com backup separado, desativou mais cinco pacotes:

| Pacote | Finalidade / compensação registrada |
|---|---|
| `com.sony.dtv.sonybugreportsys` | Integração de relatórios de erro da Sony |
| `com.google.android.tv.bugreportsender` | Envio de relatórios de erro do Google TV |
| `com.google.android.feedback` | Market Feedback Agent |
| `com.sony.dtv.da.service` | Rótulo do APK `Remote Support`; coletores de status de atividade de apps, energia e áudio; perde o suporte remoto da Sony |
| `com.qterics.da.product` | Provedor Qterics Product Kit usado por esse agente de suporte remoto |

Os cinco estados de pacotes posteriores foram lidos como desativados antes da reinicialização
feita pelo proprietário em 29 de outubro. O proprietário informou depois uma inicialização normal e as
verificações do controle remoto solicitadas após essa reinicialização, mas **os cinco estados de pacotes
não foram lidos novamente depois**. O sucesso funcional não prova que cada desativação
persistiu. O uso continuado desde a limpeza inicial também não estabelece que
todo recurso, caminho de espera ou mudança posterior tenha passado em um teste de longa duração. Este
relatório não afirma que toda a telemetria embutida em apps de streaming ou serviços
do Google foi bloqueada.

Dois pacotes já estavam desativados antes deste trabalho e foram deixados como estavam:
`com.sony.dtv.smarthomesettings` e `com.google.android.inputmethod.latin`.
Os estados originais dos pacotes da limpeza inicial, do Início original e dos cinco
pacotes posteriores de relatórios/suporte foram registrados como enabled=0 (padrão do manifest),
com as substituições por componente mantidas intactas. A mudança separada do Play Movies em 29 de
outubro, abaixo, tinha estado original enabled=1, não 0. Os planos de recuperação preservam
essa distinção em vez de ativar cegamente todos os pacotes ou redefinir todos
para os padrões do manifest. A restauração real dos pacotes não foi exercitada.

## Componentes importantes mantidos e observações

- `com.sony.dtv.bivlinfo` foi mantido: seu dump de pacote ativo registra eventos de resultado
  de busca/download de software (`SW_SEARCH_*`, `SW_MANUAL_SEARCH_*` e
  `SW_*_DL_*`). Seu papel nas recomendações, por si só, não era motivo para desativá-lo
  preservando as atualizações de firmware.
- Chromecast, espelhamento de tela, voz, controle remoto pelo celular, controle IP da Sony, atualizações
  de firmware, Play Store/Services, HDMI/CEC, áudio, Bluetooth, teclado e a
  infraestrutura Sony/MediaTek foram mantidos. Manter não é afirmar que
  cada recurso foi exercitado individualmente.
- Apesar de `com.sony.dtv.discovery` manter enabled=3 no user-0 após a reinicialização,
  o ActivityManager ainda mostrava seu próprio processo com
  `packageList={com.sony.dtv.discovery}`, `persistent=true` e um estado de processo
  de sistema persistente. As flags do APK incluem `PERSISTENT`. A desativação
  bem-sucedida do pacote **não** estabeleceu que seu processo parou de rodar. O
  caminho de inicialização do firmware não foi investigado nem modificado.
- O proprietário confirmou explicitamente a reprodução da Netflix e depois informou que as verificações
  agrupadas de apps/navegação foram normais. Sinal/áudio HDMI, ARC/CEC, recepção do
  sintonizador, cada protocolo de transmissão, voz, atualizações, espera/despertar prolongados e manutenção
  do OLED não foram verificados de forma independente.
- Capturas de tela confirmaram que o Início substituto foi renderizado e que seus blocos de
  apps configurados estavam presentes. Não se faz nenhuma afirmação medida de desempenho ou economia de RAM.

## Revisão do proprietário em 29 de outubro e acompanhamento dos botões do controle

O proprietário revisou a configuração depois do uso continuado desde 24 de outubro. O acompanhamento
estabeleceu os seguintes resultados, e não uma afirmação genérica de que "tudo funciona":

- O Início substituto continua em uso. A evidência de reinicialização original de 24 de outubro ainda
  se aplica apenas à limpeza inicial e à troca do Início.
- O botão Apps físico tem uma regressão reproduzível depois que o Início original é
  desativado. Uma solução alternativa posterior de layout de teclado por dispositivo passou nas verificações
  físicas do proprietário e foi mantida; a rota ALL_APPS subjacente continua igual.
- A falha mais antiga do botão Google Play físico é anterior à limpeza. Um recurso alternativo nativo
  da Play Store foi aplicado, e o proprietário confirmou que agora funciona,
  com o volume mantido pressionado ainda funcionando e a filtragem de teclas desativada.
- Depois que o mapeamento aceito foi salvo, o proprietário fez o teste de reinicialização
  solicitado e informou que todas as verificações de inicialização/controle pedidas foram normais. Isso
  é validação física relatada pelo proprietário, não uma captura instrumentada do boot ID ou do
  estado de pacotes/layout após a reinicialização; os detalhes estão abaixo.
- Espera/despertar, HDMI/ARC, transmissão, atualizações de firmware, todas as teclas do controle e a
  manutenção do OLED não foram validados de novo. Os estados dos pacotes posteriores de
  relatórios/suporte não foram lidos individualmente após a reinicialização.

### Regressão: o botão Apps físico não faz nada

No build registrado da versão 2.7 e no firmware Sony acima, pressione Início para mostrar
`com.gathin.tvhome/.MainActivity` e depois pressione o botão Apps físico. Nenhuma lista
de apps abre. A mesma falha foi reproduzida a partir das configurações de rede da Sony.
A tecla física foi observada como o keycode 284 do Android (`KEYCODE_ALL_APPS`),
scan code 580, durante um experimento de diagnóstico temporário.

A requisição de abertura observada nos dois contextos foi:

```text
act=android.intent.action.ALL_APPS pkg=com.android.tv.settings
```

O Início substituto estava em foco, mas a requisição ainda mirava as configurações da Sony;
resolver exatamente essa requisição não encontrava nenhuma atividade. O launcher original desativado havia
registrado `com.google.android.tvlauncher/.appsview.AppsViewActivity` para
`android.intent.action.ALL_APPS`. O substituto instalado não declarava um
manipulador para essa ação.

[O `PhoneWindowManager.launchAllAppsAction()` do Android 9](https://android.googlesource.com/platform/frameworks/base/+/android-9.0.0_r61/services/core/java/com/android/server/policy/PhoneWindowManager.java)
resolve HOME com `MATCH_SYSTEM_ONLY` em dispositivos Leanback e restringe a
requisição ALL_APPS ao pacote selecionado. Os candidatos HOME ativados eram
o substituto instalado pelo usuário e o `FallbackHome` de sistema das configurações da Sony, o que
corresponde ao roteamento observado. Esta é uma explicação baseada no código-fonte do AOSP, corroborada
pelos registros de resolução e de abertura desta TV, não uma afirmação de que o framework do fabricante
foi descompilado de forma independente. Adicionar apenas um intent filter ALL_APPS genérico ao
substituto não faria chegar uma requisição restrita a outro pacote.

Isto continua sendo uma regressão na rota do launcher/firmware sem modificações. A
solução alternativa separada de layout de entrada, abaixo, foi aceita após testes físicos;
o Início original continua desativado. A verificação agrupada de atalhos anterior do proprietário não
estabeleceu que este botão dedicado funcionava. Estas constatações não estabelecem
se uma versão mais nova do launcher upstream tem o mesmo comportamento.

### Solução rejeitada: a filtragem de teclas quebra a repetição do volume mantido pressionado

Um experimento separado, compilado localmente, de filtro de teclas por acessibilidade restaurou os dois
atalhos, mas o proprietário constatou que manter um botão de volume pressionado mudava o volume
em apenas um passo. Uma tentativa posterior de compensação com repetição temporizada não ajudou:
o serviço recebia outras teclas, mas não recebia os eventos físicos de volume
necessários para iniciar a compensação; o log de eventos de áudio atribuía os ajustes
ao WindowManager.

O serviço de filtro foi desativado. A releitura das configurações e o dump de acessibilidade
confirmaram que não havia serviço ativado, e o proprietário confirmou que a repetição nativa do volume
mantido pressionado voltou. O experimento **não** é uma correção que funcione e não está incluído neste
PR; nenhum código do launcher de referência foi alterado. Não trate a filtragem de teclas como um
reparo validado para este firmware só porque um atalho de app abre.

### Solução aceita: uma sobreposição KCM para o dispositivo IR, sem filtragem de teclas

Depois de revisar o [código-fonte do app complementar de layout Apps para o Sony X9000H](https://github.com/Lzchyi/cleanyourtv/tree/ad1c9badcf745acbd86332c40004e53d54fc09a6/companions/sony-apps-layout)
e os [relatos de layout do VH22](https://github.com/Gathin23/cleanyourtv/issues/1680),
o proprietário aprovou um teste local limitado dessa abordagem nesta TV com Android 9.
Os identificadores do dispositivo Bluetooth de referência e o uso HID **não** foram copiados.
Uma nova captura física atribuiu tanto Apps quanto volume menos ao dispositivo
`mtkinp_ir_events` desta TV. Seu arquivo de layout de teclas original mapeia o scan code 580 para
`ALL_APPS`.

Um provedor local separado, só de metadados, registrou este mapa de caracteres de tecla (KCM)
mínimo, selecionado para aquele dispositivo de entrada medido usando a interface
InputManager do lado do shell:

```text
type OVERLAY
map key 580 CALCULATOR
```

A entrada de abertura `android.intent.category.APP_CALCULATOR` do Android era tratada por
uma pequena atividade sem exibição que abria diretamente a grade local existente de todos os apps,
sem passar pelo Início. Uma verificação do resolvedor não encontrou nenhum manipulador existente
antes da instalação e apenas o manipulador pretendido depois. Isso reaproveita
a categoria de abertura de aplicativos; não abre uma calculadora. Pode conflitar
com um futuro app de calculadora ou uma tecla real de calculadora, então é específico do dispositivo.

- O provedor não adiciona serviço de acessibilidade, observador em segundo plano, permissão de rede nem
  de armazenamento. O assistente anterior continua instalado por causa da sua grade de apps,
  mas seu serviço de acessibilidade fica desativado. Nenhum código nem permissão do launcher
  foi alterado, e o Início original não foi restaurado.
- Apenas o scan code 580 de Apps foi mapeado. Volume, Início, Input, mídia e outras teclas
  não foram remapeadas. Os arquivos originais do fabricante de layout de teclas e de mapa de caracteres
  permaneceram idênticos byte a byte; não foi usada modificação com root nem de arquivos de sistema.
- O layout atual original era nulo e sua lista de layouts ativados estava vazia.
  Antes do teste do proprietário, um ensaio de cinco segundos foi autorizado a se restaurar automaticamente
  depois que o ADB desconectasse. Uma sobreposição reversa explícita (`580` para `ALL_APPS`) foi
  aplicada antes de restaurar exatamente a seleção original e a lista de ativados;
  a releitura pela API confirmou que ambas foram restauradas. Não se presumiu que apenas limpar uma
  seleção desfizesse um mapa de entrada ativo já mesclado.
- Em um teste de três minutos, o proprietário confirmou que o Apps físico abria a
  grade de apps a partir do Início e novamente a partir do YouTube, que manter volume menos pressionado
  continuava baixando o volume e parava ao soltar, e que Início e Input físicos estavam normais.
  O primeiro teste expirou e restaurou antes que o resultado pudesse ser confirmado;
  o mapeamento aceito idêntico foi reaplicado e salvo, e depois relido.
- O processo de curta duração de configuração/reversão não precisa continuar rodando depois da
  aceitação. O mapeamento não exige ADB contínuo nem conexão com um
  computador. O conjunto de pacotes desativados, o resolvedor de HOME, os valores de exibição e o
  estado de acessibilidade desativada permaneceram iguais nas comparações finais.

Esta é uma **solução alternativa local testada pelo proprietário**, não uma correção do launcher de
referência nem um complemento pronto para uso fornecido por este PR. O código-fonte do app complementar, os
binários, os descritores privados do dispositivo, as capturas brutas e os scripts locais de
configuração/recuperação não estão incluídos. A abordagem com código-fonte citada acima é a referência, não
uma afirmação de que sua configuração específica para Bluetooth possa ser usada sem alterações neste
dispositivo IR. O proprietário informou depois que Apps e volume mais/menos funcionaram após a
reinicialização, conforme listado abaixo. Espera/despertar, todas as demais teclas do controle, controles
alternativos e outras versões de firmware continuam sem validação; não foi feita nenhuma releitura do layout
pela API após a reinicialização.

### Botão Google Play: recurso alternativo nativo da Store, não uma regressão da limpeza

O proprietário esclareceu que esse botão apenas fazia uma tela piscar havia muito tempo
antes da limpeza, por volta da época em que a antiga entrada do Play Movies foi desativada. A
relação de tempo com a transição do serviço é uma lembrança do proprietário, não uma causa do
fechamento da atividade comprovada de forma independente. Os logs mostraram o manipulador de teclas da Sony
iniciando `com.google.android.videos/.tv.presenter.activity.TvLauncherActivity`, seguido
da atividade encerrando com `app-request`; isso não é prova de uma falha.

Uma inspeção somente leitura do APK SonySystemService original desta TV identificou que
`GlobalKeyIntentService.getGooglePlayLaunchIntent()` escolhe primeiro o
`com.google.android.videos` ativado e depois o `com.android.vending` ativado como
alternativa. Com a aprovação do proprietário, apenas o antigo pacote do Play Movies, sem uso,
foi desativado:

```sh
pm disable-user --user 0 com.google.android.videos
```

O estado original no user-0 era enabled=1; o novo estado foi lido como
3 (`disabled-user`). Os conjuntos de pacotes ativados/desativados mudaram apenas para esse pacote.
As verificações de HOME, exibição, acessibilidade, proteção de tela e tempo limite permaneceram iguais.
O proprietário então confirmou que o botão Google Play físico abria a Play Store e que
o volume mantido pressionado continuava funcionando, sem ativar a filtragem de teclas.

Isso também desativa os pontos de entrada do próprio app antigo de filmes e as pré-visualizações
relacionadas; não é uma recomendação para desativar um app que outro proprietário use. O pacote
não foi removido e seus dados não foram apagados. Restaurar o estado original registrado
desta TV usaria `pm enable --user 0 com.google.android.videos`, não
`default-state`. O proprietário confirmou depois que a tecla da Store funcionou após a
reinicialização, mas o valor enabled do pacote não foi lido novamente depois. Nenhum APK da Sony,
código-fonte descompilado do fabricante, app de diagnóstico ou log bruto é publicado aqui.

### Validação após reinicialização relatada pelo proprietário

Depois que o mapeamento final de Apps foi salvo, pediu-se ao proprietário que desativasse a
depuração USB/de rede e usasse o comando Restart (Reiniciar) da TV em vez de alternar a
espera pelo botão de energia. O proprietário informou que todas as verificações solicitadas foram normais:

- A TV entrou automaticamente no Início substituto depois da reinicialização.
- A tecla Google Play física abriu a Play Store.
- A tecla Apps física abriu a lista de todos os apps a partir do Início e do YouTube.
- Manter volume mais ou menos pressionado repetia o ajuste e parava ao soltar.
- Início e Input físicos funcionaram normalmente.

Estes são os resultados físicos agrupados do proprietário a partir da lista de verificação pós-reinicialização
solicitada. Nenhuma autenticação ADB, injeção de entrada, abertura de app ou mudança de
configuração foi feita para obter esses resultados. Não houve captura de boot ID, de estado de
pacotes nem de layout selecionado após a reinicialização. A evidência sustenta que as duas soluções
alternativas de botões continuaram funcionando após a reinicialização relatada, e não uma auditoria
independente de persistência pacote a pacote nem um teste de espera/despertar.

## Encerramento da depuração e limites do acompanhamento

A TV usava sua porta Ethernet integrada, sem acessórios USB externos.
`ro.adb.secure` era 1, e a identidade ADB salva foi reutilizada. Em 24 de outubro, depois que
o proprietário informou ter desativado a depuração, três verificações apenas TCP da porta ADB
antes acessível retornaram `ECONNREFUSED`, em vez de expirar. Nenhuma autenticação ADB
nem interação com a TV foi tentada durante essas verificações de encerramento.
A revogação das autorizações na interface da TV não foi confirmada de forma independente. Esse
registro histórico de encerramento não incluía outra reinicialização depois do lote posterior
de pacotes; a reinicialização mais recente relatada pelo proprietário está documentada separadamente acima.

O proprietário reabriu a depuração para os diagnósticos e testes de 29 de outubro. Depois
do relato de reinicialização do proprietário, três novas verificações apenas TCP às 13:36, horário de Taiwan,
em 29 de outubro, retornaram `ECONNREFUSED` no último endereço/porta ADB conhecido da TV,
em vez de expirar. Nenhum protocolo ou autenticação ADB foi tentado. Isto
é uma nova evidência de porta fechada, não a reutilização do resultado de 24 de outubro. A revogação
das autorizações na interface continuou sem confirmação independente. Nenhuma das
duas soluções de botões aceitas exige deixar a depuração ativada.

Esta nota omite deliberadamente endereços IP, identificadores de dispositivo, detalhes de conta,
dumps brutos, chaves privadas, capturas de tela, APKs e scripts locais de recuperação. Conforme o
fluxo de listas de TV, uma lista executável deve aguardar a validação explícita das
limitações restantes, incluindo espera/despertar e os estados reais dos pacotes posteriores após a
reinicialização. Este PR altera apenas a documentação; não afirma corrigir o tratamento de botões do
launcher nem validar versões posteriores do launcher upstream.
