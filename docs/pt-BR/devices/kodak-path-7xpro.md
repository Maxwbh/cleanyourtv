> Tradução para o português do Brasil de [docs/devices/kodak-path-7xpro.md](../../devices/kodak-path-7xpro.md). Em caso de divergência, prevalece a página em inglês.

# Kodak PATH_7XPRO / LEDTV32HD: observações do Android TV 9

Uma TV operada pelo dono, testada em 31 de outubro de 2026. Estas são observações de um mesmo dia,
não uma lista de debloat de vários dias nem uma declaração de compatibilidade para todas as TVs Kodak.
Veja o [CONTRIBUTING](../CONTRIBUTING.md) antes de promover este relato a uma lista.

## Identifique o firmware

| Propriedade | Valor observado |
|---|---|
| Marca informada pelo dono | Kodak |
| Fabricante | SPPL |
| Modelo | `PATH_7XPRO` |
| Produto / dispositivo | `LEDTV32HD` |
| Android / SDK | 9 / 28 |
| ID de exibição do build | `PI.20210601 release-keys` |
| Fingerprint do build | `THOMSON_KODAK/LEDTV32HD/LEDTV32HD:9/PI/20210601:user/release-keys` |
| RAM | Aproximadamente 1 GB |

O computador e a TV usaram Wi-Fi. Nenhum adaptador USB Ethernet estava em uso.
Confira o modelo e o firmware antes de tratar estas notas como aplicáveis a outro aparelho.

## Passagem da tela inicial e pacotes de entrada

A sessão usou o launcher (tela inicial) de referência baseado no commit `8ae8df8`, com personalizações locais de fonte,
tema e movimento do cartão focado. Essas personalizações não fazem parte desta nota.

O pacote da tela inicial original era `com.google.android.tvlauncher`. Definir a activity da nova
tela inicial enquanto a original continuava ativada imprimiu `Success`, mas o resolvedor
ainda selecionava a tela inicial original. O procedimento protegido existente, `launcher/build-and-install.sh`,
iniciou o substituto, desativou a tela inicial original e atribuiu a nova tela inicial.
`com.gathin.tvhome/.MainActivity` foi confirmado como padrão e voltou após a reinicialização.
Não trate a mensagem de sucesso do comando, sozinha, como prova de uma passagem.

A proteção dos manipuladores de entrada manteve `com.google.android.tv`: a inspeção do pacote mostrou
manipuladores VIEW de HDMI/AV/canal. `com.android.tv`, `com.droidlogic.droidlivetv` e
`com.droidlogic.tvinput` também foram mantidos. Eles não são candidatos à remoção só
porque o dono não assiste TV aberta. O menu Inputs listou HDMI1-3,
AV1-2 e Live TV; a reprodução de fontes externas não foi testada.

## Limpeza escolhida pelo dono

Estes seis pacotes foram desativados na sessão e continuaram desativados após uma reinicialização:

- `com.google.android.videos` (Google Movies)
- `com.jio.media.stb.ondemand` (JioCinema)
- `com.google.android.play.games` (Play Games)
- `com.sonyliv` (SonyLIV)
- `com.google.android.tvrecommendations`
- `com.google.android.leanbacklauncher.recommendations`

Os quatro primeiros foram escolhas de apps do dono, não recomendações universais de bloatware.
A tela inicial original foi desativada separadamente, como parte da passagem protegida. Os backups de
pacotes/configurações e as listas aplicadas foram salvos localmente. Nada foi desinstalado; nenhum root,
gravação de firmware ou menu de fábrica/serviço foi usado. Este relato não comprova estabilidade de vários
dias nem um teste de restauração, por isso deliberadamente não traz nenhuma lista de debloat executável.

Play Store, Play Services, o app de voz do Google, a transmissão e os pacotes de atualização de firmware
foram mantidos. O dono confirmou que vídeo por streaming, som e transmissão pelo celular funcionavam.
YouTube, Prime Video, JioHotstar, Apple TV e FanCode passaram nas verificações de abertura/primeiro plano;
isso não é um teste de DRM nem de acesso à conta de cada app.

## Proteção de tela aérea separada

O Aerial Views 1.8.5 foi instalado separadamente; ele não faz parte deste launcher.
Usou-se H.264 1080p depois que a reprodução HEVC selecionada inicialmente produziu erros de decodificação.
O dono confirmou paisagens em movimento na TV mesmo quando as capturas de tela do ADB não pegavam a
camada de vídeo por hardware. Não diagnostique uma captura com camada de vídeo preta, sozinha, como falha de reprodução.

O componente de dream era `com.neilturner.aerialviews/.ui.screensaver.DreamActivity`.
O tempo limite de inatividade do sistema era 300000 ms. Um teste completo de cinco minutos de inatividade chegou a Dreaming
com esse componente, e o dono confirmou que o botão Início do controle real saiu dele.
No Aerial Views, Settings → Overlays → Auto show/hide options → Overlay visibility →
Always hidden removeu o texto do relógio e da localização. Os vídeos eram transmitidos pela internet.

## Menus de som e imagem

`com.droidlogic.tv.settings/.SoundActivity` abriu Audio Output. A linha Sound dele abriu
`com.droidlogic.tv.soundeffectsettings/.SoundModeActivity`. As predefinições de som disponíveis eram
standard, music, news, movie, game e user. O dono escolheu uma configuração focada em diálogos;
news foi selecionada, o balanço ficou em 50% e a saída continuou nos alto-falantes da TV. Selecionar
standard no mesmo menu restaura a predefinição anterior. Nenhuma melhora acústica foi medida.

O painel de som parecia fechar durante sessões mais lentas com o controle. Abri-lo, esperar
a activity ser desenhada e navegar dentro de uma única conexão ADB permitiu alterar a configuração
e lê-la de volta. Uma captura de tela antiga poderia, de outra forma, dar a impressão de que o menu ainda
estava aberto depois de o foco ter voltado para a tela inicial.

Os menus normais de Device Preferences (Preferências do dispositivo) não expunham ajustes de imagem, e
`com.droidlogic.tv.settings/.display.DisplayActivity` mostrava uma página Display vazia.
O dono também não conseguiu acessar os controles de imagem pelo controle remoto. As configurações de imagem
não foram alteradas; isso não prova que o hardware não tenha controles de imagem.

## O controle com voz continua sem solução

O app do Google `com.google.android.katniss` abriu com
`android.intent.action.SEARCH_LONG_PRESS`; a permissão RECORD_AUDIO e o app-op dela estavam
permitidos. O controle abria o Assistente, mas a fala não era recebida. O Bluetooth informava
um pareamento salvo `TV BLE Remote` sem conexão ativa. O pacote do controle,
`com.droidlogic.BluetoothRemote`, continuava ativado.

A tela normal `com.droidlogic.tv.settings/.BtSetupActivity` instruía o dono a
pressionar Volume − e Volume + juntos para parear. A tentativa de reconexão não
teve sucesso, e o dono adiou o diagnóstico. O volume mantido pressionado e Início foram
confirmados separadamente; botões funcionando não comprovam que o áudio do microfone funciona.
Nenhum pareamento Bluetooth nem dado do Assistente foi apagado. Nenhuma causa é atribuída à limpeza.

## Estado no fim da sessão

O dono revogou as autorizações de depuração, desativou a depuração e reiniciou a TV.
Em seguida, o `tools/adb-closed.py` informou a porta 5555 fechada, com conexão recusada. Nenhum
nome de rede pessoal, endereço, número de série de dispositivo, chave ADB, log bruto ou detalhe de conta está
incluído aqui. A estabilidade no longo prazo, a reprodução por HDMI externo e a recuperação da voz continuam sem teste.
