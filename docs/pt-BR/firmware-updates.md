> Tradução para o português do Brasil de [docs/firmware-updates.md](../firmware-updates.md). Em caso de divergência, prevalece a página em inglês.

# Depois de uma atualização de firmware

[Voltar ao README](../../README.pt-BR.md#depois-de-uma-atualização-de-firmware)

Uma atualização é instalada por cima do sistema já limpo: os pacotes da lista voltam, a tela inicial volta para o
launcher original e surgem novos aplicativos pré-instalados que nenhuma lista menciona. Nada mais aqui percebe
isso, então compare a TV com a lista que você aplicou.

## Abra o ADB de novo e verifique

A verificação e o `--fix` chegam à TV pelo ADB de rede. Se você fechou o ADB como descrito em
[O acesso ADB não é uma falha de segurança?](faq.md#o-acesso-adb-não-é-uma-falha-de-segurança), abra-o de novo antes: Depuração
USB, e Depuração de rede/ADB se a TV tiver, ativadas novamente como na etapa 1 do
[Início rápido](../../README.pt-BR.md#início-rápido). Em uma TV cuja porta 5555 só abre pela Depuração sem fio, ative-a
também e pareie de novo com o `adb` padrão. A partir daí, qualquer um dos dois caminhos funciona:
`adb tcpip 5555`, como em [Fazendo manualmente](../../README.pt-BR.md#fazendo-manualmente), que normalmente só dura até a TV
reiniciar, ou manter a 5555 fechada e verificar pelo transporte pareado, descrito no parágrafo depois do comando
abaixo.
Ao fechar, a autorização deste computador foi revogada; por isso o caminho da 5555 pergunta "Allow USB debugging?"
("Permitir depuração USB?") na TV quando a verificação conecta, enquanto o caminho pareado não pergunta nada: o
código dele foi digitado no pareamento.
Enquanto o ADB está fechado, a verificação só consegue informar "could not reach the TV", mesmo com a TV ligada e o
`TV_HOST` correto. Feche o ADB do mesmo jeito quando terminar. Com ele aberto:

```bash
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/<your tv>/debloat.txt
```

No Windows, o mesmo comando é `tools\venv\Scripts\python.exe -I tools\check.py <list>`.

Uma TV que só oferece Depuração sem fio não precisa da porta em texto puro: deixe `adb tcpip 5555`
de fora, aponte `TV_ADB_BINARY` para o mesmo `adb` do platform-tools e `TV_HOST` para a porta de conexão da
Depuração sem fio, e a verificação passa pelo transporte já pareado, sem nada escutando na 5555
e sem a pergunta "Allow USB debugging?" para aceitar
([tools/native-adb.md](tools/native-adb.md)). Leia essa porta de novo antes de cada execução, pois ela muda
quando a Depuração sem fio é desligada e ligada.

## Códigos de saída e uma tarefa semanal

Ele sai com `0` quando a TV ainda corresponde à lista, `1` quando algo mudou e `2` quando não
conseguiu verificar: a TV não respondeu, ninguém aceitou a pergunta "Allow USB debugging?" a
tempo, o caminho da lista não existe, a lista desativa pacotes centrais do Android ou, com `--fix`, o
registro de recuperação desta TV e desta lista não pôde ser lido ou atualizado (nesse caso nada é alterado na TV).
Um aparelho que não consegue dizer qual aplicativo é o dono da tela Início também sai com 2: `cmd package` não existe antes
do Android 7 e, quando `dumpsys activity` também não informa nenhum processo de Home, a execução não tem o que
relatar e não altera nada ([#795](https://github.com/Gathin23/cleanyourtv/issues/795)). Esses aparelhos são lidos
por `dumpsys activity`, a mesma linha que `tools/disable.sh` já lê, então um que informa ali o processo de Home
é verificado normalmente.
Só 1 é uma mudança; então uma
tarefa que envia e-mail só com 1 fica calada quando a verificação nunca rodou. Envie e-mail para tudo que não for 0,
ou também para 2, e uma tarefa semanal em um servidor doméstico ou em um Pi basta para você ficar sabendo:

```bash
0 9 * * 1 cd ~/cleanyourtv && TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/<your tv>/debloat.txt
```

`TV_HOST` é lido antes de tudo isso: uma execução sem ele para em `tools/tv.py` com a própria
mensagem e sai com 2, o código de uma verificação que nunca rodou. Defina-o na linha da tarefa, como acima, já que o
cron não o herda do seu shell. Uma tarefa em um computador onde o venv das ferramentas sumiu também responde 2
e mostra a linha que o recria.

A tarefa só recebe resposta de uma TV que mantém o ADB de rede escutando entre as execuções e que
aceitou "Allow USB debugging?" para o computador que a executa com "Always allow from this computer"
("Sempre permitir neste computador") marcado: sem essa marcação, a TV pergunta de novo a cada execução e, sem ninguém
para aceitar, a execução sai com 2. Uma porta deixada escutando é justamente a que
[O acesso ADB não é uma falha de segurança?](faq.md#o-acesso-adb-não-é-uma-falha-de-segurança) manda fechar, já que qualquer
coisa na rede pode alcançá-la. Com o ADB fechado como descrito lá, toda execução sai com 2: em vez disso, rode a
verificação manualmente depois de uma atualização, com o ADB aberto de novo como acima.

## Colocando tudo de volta com `--fix`

`--fix` reaplica a lista ao que mudou: passa a tela Início para o launcher que a lista não
desativa (informe um pacote como segundo argumento se você usa um fork), depois desativa os pacotes da lista
que voltaram e relê a TV para confirmar as duas coisas. Ele nunca grava um registro de recuperação próprio,
porque só o registro da primeira execução guarda o estado de antes da limpeza. Quando há um, `--fix`
primeiro acrescenta a ele o que uma segunda execução de `tools/disable.sh` acrescentaria (nomes que a lista ganhou e
um pacote que não estava instalado antes e agora está instalado e ativado), para que `tools/restore.sh` ainda
devolva a TV ao estado original depois. A tela Início é corrigida primeiro; se não sobrar nenhum launcher para assumi-la,
`--fix` não altera nada e avisa. Ele também avisa quando o launcher que espera ter como tela Início está instalado
mas não responde a nenhuma activity HOME, que é como um launcher desativado aparece: passar a tela Início para
qualquer outro launcher que ainda responda só faria a próxima verificação relatar a mesma divergência, então `--fix`
mostra o pacote a reativar (`pm enable --user 0 com.gathin.tvhome`) ou indica o `launcher/build-and-install.sh`,
e não desativa nada.

Ele faz as mesmas verificações de segurança que `tools/disable.sh` antes de desativar qualquer coisa, já que uma
atualização é o momento em que elas voltam a importar: mantém o setupwraith ativado enquanto a rede Wi-Fi salva
pertence a ele (`FORCE_SETUPWRAITH=1` em Ethernet), mantém ativados os pacotes por trás das entradas HDMI/AV
(`TVINPUT_ALLOW=1` se você realmente os quer desativados), mantém ativados os aplicativos com que a TV abre as
entradas e as Configurações (`HANDLERS_ALLOW=1`) e nunca passa a tela Início para um `FallbackHome` do fabricante nem para
um aplicativo de teste de fábrica.
Cada pacote que ele mantém ativado vem com o motivo e faz a saída ser 1, porque a TV não volta a corresponder à lista
enquanto você não resolver aquele pacote manualmente.

## Quando o launcher original continua como Início de propósito

Com `stock_home_redirect`, o launcher original pode continuar como Início de propósito: a lista o deixa de fora, o
script de instalação foi executado com `STOCK_LAUNCHER=none`, o Android o mantém como Início, e o `HomeKeyService`
redireciona a tela inicial dele para este launcher. No Chromecast with Google TV 4K, essa configuração corresponde ao
`debloat-keep-cast.txt` da pasta, não ao `debloat.txt`, que desativa o setupwraith e o
par de proteção de tela que o redirecionamento mantém. No Acer AR55AR2851UDPRO é o
`debloat.txt` da pasta. Verifique essas listas com o launcher original como segundo argumento. Sem ele, a
verificação espera `com.gathin.tvhome` como Início, então toda execução acusa uma mudança na tela Início, e `--fix` tenta
passar a tela Início para ele, o que essas TVs não mantêm:

```bash
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/google-chromecast-gtv-4k/debloat-keep-cast.txt com.google.android.apps.tv.launcherx
TV_HOST=192.168.1.50 tools/venv/bin/python -I tools/check.py examples/acer-ar55ar2851udpro/debloat.txt com.google.android.tvlauncher
```

Omita o argumento quando o launcher original deve estar desativado. Quando é o script de instalação que
o desativa, como com o `debloat.txt` do Chromecast e a lista do XGIMI MoGo 3 Pro (onde o
redirecionamento só cobre o firmware que o reativa), o launcher original como Início é uma mudança, e
informá-lo como segundo argumento esconderia isso. Quando é a própria lista que o desativa, como a do
XGIMI MoGo 4, `check.py` recusa esse argumento com saída 2 e não verifica nada: um launcher que a
lista desativa não pode ser aquele em que a tela Início permanece.

## Listas que desativam o atualizador

Listas que também desativam o atualizador não recebem atualização nenhuma. Para instalar uma, reative o atualizador
na TV, deixe-a atualizar, execute `check.py --fix` e desative o atualizador de novo.

## Quando a atualização não inicia

Tudo acima supõe que a atualização é instalada. Há um caso em que isso não acontece: a TV baixa
a atualização, reinicia e não volta.

Há um relato disso, [#4619](https://github.com/Gathin23/cleanyourtv/issues/4619), em uma Xiaomi TV S
Pro 100 Mini LED 2025 (MiTV-MFFU0, `finch`, firmware da China `OS3.0.115.0.UFFMATV`, HyperOS 3) limpa
com `examples/xiaomi-mitv-mffu0/debloat.txt`, uma lista que mantém o atualizador ativado: a OTA para o HyperOS 4
não iniciou, e o aparelho só voltou depois de apagar os dados do usuário pelo menu de recuperação. A
saída do dono, e a parte que vale planejar, é uma restauração de fábrica *antes* da atualização: iniciar
o aparelho, restaurá-lo e só então fazer a atualização, que dessa forma foi concluída.

O relato não cita nenhum pacote e não traz log, então nada aqui diz qual linha de uma lista causou isso, nem
que foi uma lista. Um `pm list packages` e o `logcat` de um aparelho que falha assim é que
responderiam, e a issue é o lugar para colocá-los.

Uma restauração de fábrica custa a limpeza além dos dados: todos os pacotes voltam, e um launcher que este
repositório instalou some junto; portanto, instale-o de novo e reaplique a lista depois. Neste aparelho,
isso significa recompilar com o id de aplicativo permitido que o cabeçalho da pasta dele descreve. Quando
a TV ainda responde por ADB depois de uma atualização que falhou, `tools/restore.sh <list>` devolve o sistema
sem o menu de recuperação, como descreve [a página de restauração](restore.md).

## Uma versão mais nova do Android

A limpeza não muda a versão: `tools/disable.sh` só desativa pacotes e o launcher é um
APK, então a TV permanece na versão do Android que o firmware dela traz. Um dono que pergunta se o aparelho pode
passar para o Android 8 ou 9 ([#4625](https://github.com/Gathin23/cleanyourtv/issues/4625), uma ATV Realtek no
7.1.1) está pedindo um firmware que o fabricante precisa lançar para aquele modelo exato, e o que a página de
suporte ou a ferramenta de atualização do fabricante pede é o modelo e a string do build, que
`tools/tv.py --probe` mostra. Nada neste repositório grava firmware, e uma lista não mexe no atualizador a menos que
o cabeçalho diga o contrário; assim, um aparelho que ainda recebe atualizações continua a recebê-las normalmente
(veja acima).

Em um aparelho abaixo do Android 8.0 (API 26), o launcher não pode ser instalado de forma nenhuma - o `minSdk` do APK
é um piso definido na compilação, não uma configuração -, enquanto as listas continuam valendo onde o firmware deixa o
shell desativar pacotes. O item `INSTALL_FAILED_OLDER_SDK` em [Solução de problemas](TROUBLESHOOTING.md) traz os
dois números a ler antes de alterar qualquer coisa.

## Quando o atualizador diz que o sistema está atualizado

"Atualizado" é o que o fabricante ofereceu àquela unidade, não o build mais novo que outro aparelho do mesmo modelo
usa; então duas TVs podem estar em builds diferentes e ouvir as duas que não há nada a instalar. Uma pasta
aqui registra isso: [`examples/xiaomi-mitv-moor2`](../../examples/xiaomi-mitv-moor2/debloat.txt) tem a
mesma MiTV-MOOR2 (venom, MediaTek) no `RTM5.220609.003.2674` e, como quarta unidade, no mais antigo
`RTM5.220609.003.1917`, em que a lista foi aplicada sem alterações e três linhas foram puladas porque
esse build não traz aqueles pacotes. [#4760](https://github.com/Gathin23/cleanyourtv/issues/4760)
é de um dono desse modelo parado no `.1917` por um atualizador que informa que o software está atualizado.

Nada aqui muda qual build é oferecido a um aparelho: uma lista só desativa pacotes, então uma unidade que o
fabricante não atualizou não está esperando nada desta página. O que vale enviar é o modelo, o
codinome e o build, que `tools/tv.py --probe` mostra como `ro.product.model`, `ro.product.device`
e `ro.build.display.id`: os três que a página de suporte e a ferramenta de atualização do fabricante pedem, e os três
de que uma nota sobre outra unidade do mesmo modelo precisa.
