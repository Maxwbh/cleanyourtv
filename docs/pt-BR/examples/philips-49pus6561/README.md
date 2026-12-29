> Tradução para o português do Brasil de [examples/philips-49pus6561/README.md](../../../../examples/philips-49pus6561/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips 49PUS6561/12 (QM16XE_U, Android TV 8.0)

Notas de um único aparelho, na build `OPR5.170623.014` (incremental 026701). A lista e o cabeçalho dela estão em
[`debloat.txt`](../../../../examples/philips-49pus6561/debloat.txt). Esta é a plataforma TP Vision de 2016 (modelo `QM163E`, device `QM16XE_U`), não a
placa TPM171E do [55PUS7503](../../../../examples/philips-55pus7503/debloat.txt): o app de TV ao vivo é `org.droidtv.zapster` e
os pré-instalados do NetTV são diferentes.

## Conectando

A depuração USB sozinha abre o ADB na TCP 5555. O aviso "Allow USB debugging?" apareceu na primeira conexão.

## Launcher

A tela Início original é `com.google.android.tvlauncher`; `com.google.android.leanbacklauncher` também está instalado, mas
não reivindica nenhum intent HOME, então foi deixado em paz. O `launcher/build-and-install.sh` desativou o
launcher original depois que a nova tela Início foi confirmada, e Início resolveu para
`com.gathin.tvhome/.MainActivity` em três reinicializações.

A pílula de Entradas lista HDMI 1-4, SCART, Y Pb Pr e Live TV. O [`config.json`](../../../../examples/philips-49pus6561/config.json) define o pacote de Live TV
e esconde três blocos: Live TV (o menu Inputs já a cobre), `org.droidtv.eum` (os vídeos "How to...") e
`org.droidtv.nettvbrowser` (o bloco "Internet"). Os dois são mantidos ativados: o `eum` é o que o menu Sources no
50PUS7303 precisava, e o `nettvbrowser` é o tratador de HbbTV.

## Ligar e o controle

A TV liga na última fonte usada (TV ao vivo), não na tela inicial, como fazem os aparelhos Philips. O dono manteve
assim, então `power_on_home` não foi tentado.

No controle real com a lista aplicada: Home abre o novo launcher, Sources abre o menu de fontes da Philips,
Settings abre as configurações rápidas da Philips, Ambilight abre o menu do Ambilight. Se você desativar a Netflix
(está comentada na lista), o botão Netflix não faz nada; a
[nota do 55POS9002](../philips-55pos9002/README.md) descreve o remapeamento do scancode 632, que não foi tentado
aqui.

## Os dois pacotes com permissão de entrada

`org.droidtv.usagelogger` e `org.droidtv.demome` declaram `TV_INPUT_HARDWARE`, então o `tools/disable.sh` os pula
sem `TVINPUT_ALLOW=1`. Nenhum dos dois é um serviço de entrada de TV. Eles foram desativados por último, depois de
uma reinicialização e uma checagem da TV ao vivo; a TV ao vivo abriu, e a TV voltou na TV ao vivo depois da
reinicialização seguinte.

## Segunda unidade: 55PUS6581/12

Um aparelho de 55 polegadas da mesma linha, na Turquia, na Ethernet: mesmo modelo `QM163E`, device `QM16XE_U` e
firmware `QM163E.0.26.70.1`. O dono aplicou parte desta lista em nove pequenos lotes, com uma checagem no
controle real depois de cada um, e acrescentou três pacotes que agora estão na lista:
`com.google.android.tv.bugreportsender`, `com.google.android.onetimeinitializer` e `org.droidtv.dms` (o servidor
de mídia UPnP da Philips, iniciado por um receiver de boot; `org.droidtv.dlna` e `org.droidtv.contentexplorer`
foram mantidos). Todo pacote desativado continuava desligado depois de um ciclo de energia na tomada e de novo uma
semana depois.

- `org.droidtv.usagelogger` e `org.droidtv.demome` são aqui os mesmos falsos positivos de `TV_INPUT_HARDWARE` e
  foram em um lote próprio com `TVINPUT_ALLOW=1`.
- O botão Top Picks do controle não faz nada depois que o `org.droidtv.nettvrecommender` é desativado. O dono
  manteve assim.
- A TV também liga na TV ao vivo aqui, e o dono manteve isso.
- As outras linhas (o resto da loja NetTV, os web apps, a configuração pelo telefone e os pré-instalados de
  terceiros) não foram executadas neste aparelho.
- Esconder as Developer options não fechou o ADB. Depois de as autorizações serem revogadas na TV e o menu
  Developer options ser escondido, a porta 5555 ainda aceitava o computador usado para a lista como um
  dispositivo autorizado após um ciclo de energia na tomada. O que a fechou, uma semana depois: ligar as
  Developer options de novo, escolher "Revoke USB debugging authorisations" e então desligar as Developer
  options. Logo depois disso, o `tools/adb-closed.py` informou a conexão recusada com a TV ligada. Confirme que a
  porta recusa a conexão em vez de confiar no menu.

## Desfazer

    TV_HOST=<tv ip> tools/restore.sh examples/philips-49pus6561/debloat.txt com.google.android.tvlauncher
