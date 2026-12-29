> Tradução para o português do Brasil de [docs/devices/wanbo-t6-max.md](../../devices/wanbo-t6-max.md). Em caso de divergência, prevalece a página em inglês.

# Wanbo T6 Max: notas de launcher e pacotes de uma única sessão

Observado em um projetor em uma única sessão, não em vários dias de uso normal.
Este é um relato de aparelho, **não uma lista de debloat validada** para este modelo ou outro
firmware Wanbo. O exemplo do Wanbo X5 Pro usa uma plataforma Google TV diferente;
não aplique a lista de pacotes dele a esta unidade por analogia.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Wanbo T6 Max; o Android informa `T6 Max` |
| Android / SDK | `9` / `28` |
| Build incremental do firmware | `20220419` |
| Revisão do launcher de referência testada | `3e34f40f42728284bbb3d4d7bea57c3f504c3b31` |

O launcher de referência foi compilado com valores de recursos específicos do aparelho, sem
alterações no código Java. O APK de release, com minSdk 26 e targetSdk 34,
foi instalado com sucesso usando `pm install -r` no shell da TV.

## Conexão: confira a porta anunciada

O ADB de rede era anunciado por `_adb._tcp` na **3333**, enquanto a 5555 recusava
conexões. Use a porta que o projetor de fato anuncia em vez de
presumir 5555; as ferramentas do repositório aceitam `TV_HOST` e `TV_PORT=3333`.
A conexão usou Wi-Fi. ADB por USB e recuperação de energia de periféricos USB não foram
verificados.

## Home: mantenha o launcher original e o setupwraith ativados

Foram observados estes candidatos a HOME:

| Componente | Prioridade |
|---|---:|
| `com.google.android.tvlauncher/.MainActivity` | 2 |
| `com.google.android.tungsten.setupwraith/.RecoveryActivity` | 1 |
| `com.gathin.tvhome/.MainActivity` | 0 |

`cmd package set-home-activity` imprimiu `Success`, mas o HOME continuou resolvendo para o
launcher original. Depois de desativar o setupwraith e o launcher original, o resolvedor
nomeou o substituto, mas uma tecla Início injetada não saiu de Configurações nem da
activity de fonte HDMI. Os dois pacotes foram reativados. Esta é uma observação de tecla
injetada, **não uma medição do controle físico**.

O caminho automatizado que funcionou manteve **os dois pacotes ativados** e usou o
redirecionamento por mudança de janela da tela inicial original do HomeKeyService já existente. Os overrides testados em
`launcher/app/src/main/res/values/config.xml` foram:

```xml
<bool name="key_filter">false</bool>
<string name="stock_home_redirect" translatable="false">com.google.android.tvlauncher</string>
```

Depois de instalar e abrir explicitamente o launcher substituto, o serviço de acessibilidade do botão Início
dele foi ativado; o InputKeyService continuou desativado.
Mantenha o Início original ativado nesta abordagem, em vez de aceitar o passo do instalador que
desativa o launcher original. Só um instalador bem-sucedido ou um comando de Home preferencial
não prova que esse redirecionamento está ativado, vinculado ou funcionando.

Depois de um reinício, o `AccessibilityServiceInfo` ativado do
`com.gathin.tvhome/.HomeKeyService` informou `flags=0x0`, sem
`FLAG_REQUEST_FILTER_KEY_EVENTS`, e tipo de evento 32
(`TYPE_WINDOW_STATE_CHANGED`). A capability 8 significa que ele *pode* pedir a filtragem de teclas,
não que a filtragem esteja ativa. Isso **não** estabelece que a repetição de volume ao manter pressionado
ou outros botões do controle real funcionem neste firmware.

Com esse observador vinculado, o Início injetado voltava para o novo launcher a partir de
Configurações, de um app de streaming e da activity de fonte HDMI. Voltar do
app de streaming mantinha a seleção na dock; voltar do HDMI selecionava o
primeiro bloco da dock. Home físico, botões de apps, Input, Settings, microfone e repetição de volume
ao manter pressionado continuam sem verificação; não ative filtragem/remapeamentos para adivinhá-los.

A restauração também foi exercitada: remover apenas este observador Home dos serviços de acessibilidade
ativados, reativar as mudanças de pacotes da sessão, restaurar o
Home original e abrir explicitamente `com.google.android.tvlauncher/.MainActivity`
renderizou o launcher original. Desligue o observador antes de conferir o Início
original, ou o redirecionamento por mudança de janela dele pode mandar a tela de volta imediatamente.
Preserve quaisquer serviços de acessibilidade não relacionados ao fazer isso.

## Entradas: pacote do player versus provedor de hardware

O recurso de TV ao vivo testado foi:

```xml
<string name="live_tv_package" translatable="false">com.android.tv</string>
```

Mantenha `com.android.tv`, `com.droidlogic.tvinput` e
`com.droidlogic.tv.settings` ativados. O provedor de hardware é o
`com.droidlogic.tvinput`, não o pacote do player. O tipo MIME padrão de canal
`vnd.android.cursor.item/channel` resolvia para `com.android.tv/.MainActivity`;
selecionar HDMI abria `com.droidlogic.tv.settings/.TvSourceActivity`.
O menu suspenso Inputs expunha entradas HDMI, AV e Live TV.

Abrir essa activity não prova um sinal HDMI nem a reprodução de imagem/áudio.
Uma captura de tela de HDMI saiu vazia; confira a activity retomada como descrito em
[Solução de problemas](../TROUBLESHOOTING.md) e depois verifique a imagem real no
projetor. Sinal HDMI/AV, recepção do sintonizador e busca de canais não foram testados.
O pacote de fábrica `com.luxcine.factorytest` não foi aberto nem desativado; ocultar
o bloco dele não é o mesmo que mudar o estado do pacote.

## Alterações de pacotes observadas, não uma lista geral de desativação

Apenas estes três pacotes foram desativados com `pm disable-user --user 0` na
configuração final:

| Pacote | Função neste firmware |
|---|---|
| `com.google.android.tvrecommendations` | Serviço de recomendações do Google TV |
| `com.google.android.leanbacklauncher.recommendations` | Provedor de recomendações Leanback antigo |
| `com.overseas.store.appstore` | Loja de apps do fabricante |

A linha de base não tinha pacotes desativados. Os três continuaram desativados depois de um
reinício verificado de forma independente por um boot ID do kernel diferente e
`sys.boot_completed=1`; nenhum precisou ser desativado de novo. Todos os pacotes originais
continuaram instalados. O exercício de restauração voltou a uma lista de desativados vazia
antes de a configuração final de três pacotes ser reaplicada.

Nenhum pacote de telemetria avulso do fabricante foi confirmado. Os apps de streaming,
a voz, a transmissão, as atualizações de firmware, os serviços de entradas, os controles do projetor, os teclados,
os serviços de controle remoto/Bluetooth, a Play Store e o Play Services foram mantidos. O
estado dos pacotes não é um teste funcional de cada serviço. Nada foi desinstalado,
com root ou flash. DNS e tamanho/densidade da tela não mudaram.

## Limitações da validação e encerramento do acesso de manutenção

As capturas de tela puxadas do projetor foram inspecionadas. As verificações com D-pad injetado
cobriram o movimento Up/Down de uma linha, os limites da barra superior, Inputs e Settings.
O novo launcher apareceu depois do reinício funcional verificado sem uma abertura
explícita, e o observador continuou vinculado sem filtragem de teclas.

Não houve confirmação com controle físico nem com imagem projetada. A reprodução
por streaming, a transmissão, o CEC, a espera/despertar e a estabilidade por vários dias não foram verificados.
Não promova ainda estas observações a uma lista de vários dias em `examples/`.

No final, a depuração foi desativada com o cliente padrão de configurações do shell do Android.
As portas **3333 e 5555** recusaram explicitamente conexões enquanto o projetor
estava acessível, inclusive em uma verificação posterior, depois da janela de boot. Em outra
unidade, feche a depuração e confira tanto a porta anunciada quanto a padrão:

```sh
tools/venv/bin/python tools/adb-closed.py "<tv ip>" 3333
tools/venv/bin/python tools/adb-closed.py "<tv ip>" 5555
```

Um timeout sozinho não equivale a uma recusa; primeiro estabeleça que o
projetor está ligado e conectado. O desligamento final incluiu um comando de reinício,
mas um novo boot ID e a tela pós-encerramento não puderam ser lidos com o ADB
desligado. A perda intermitente de Wi-Fi não é prova independente de um reinício. O reinício
funcional anterior, não o estado final pós-encerramento, é o reinício verificado de forma
independente neste relato.
