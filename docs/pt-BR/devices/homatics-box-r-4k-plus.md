> Tradução para o português do Brasil de [docs/devices/homatics-box-r-4k-plus.md](../../devices/homatics-box-r-4k-plus.md). Em caso de divergência, prevalece a página em inglês.

# Homatics Box R 4K Plus: ADB criptografado e verificações da primeira sessão

Observado em um Box R 4K Plus, informado pelo Android como SEI Robotics, produto `SEI804HM`,
dispositivo `YYJ`, Android TV 14 / SDK 34, build `UKG3.250803.001.8963`. São observações de uma sessão de
configuração, não uma lista de debloat testada ao longo de vários dias. O perfil relacionado do
[Nokia 8010](../../../examples/nokia-streaming-box-8010/debloat.txt) usa a mesma plataforma YYJ, mas as
escolhas de pacotes dele não substituem a verificação deste box.

## Conexão

A conexão que funcionou usou a tela de **Depuração sem fio** do box e o cliente ADB do Google. A porta da
caixa de diálogo de pareamento é diferente da porta de conexão da tela principal. Pareie uma vez,
conecte-se ao endpoint atual da tela principal e use o backend opcional
[`TV_ADB_BINARY`](../tools/native-adb.md). O pareamento persistiu após uma inicialização a frio; a
porta de conexão mudou, então precisou ser lida novamente. O transporte simples do cliente Python não
fala TLS, e esta configuração não precisou de `adb tcpip 5555`.

O computador usava Ethernet e o box usava Wi-Fi em uma sub-rede roteada diferente. Conexões explícitas
por IP/porta funcionaram assim que a rede permitiu o tráfego TCP. A descoberta ADB por multicast
continuou vazia. Só um ping bem-sucedido não estabelecia que a porta de pareamento ou de conexão podia
ser alcançada. A propriedade `service.adb.tcp.port` também informava 5555; uma propriedade não é prova de
que há um serviço escutando ali.

## Home e mudanças de pacotes

A tela Início original era `com.google.android.tvlauncher/.MainActivity`. Antes da instalação, o único outro
candidato a HOME era o `FallbackHome` das Configurações; o setupwraith não reivindicava HOME e foi
mantido ativado. O instalador padrão iniciou o CleanYourTV antes de passar a tela Início para ele e desativar o
launcher original. Um dock com cinco apps foi aplicado com a ferramenta de temas. A captura de tela
precisou de um tempo para o primeiro quadro novo se estabilizar depois de reiniciar o app.

Doze pacotes selecionados, incluindo o launcher original, aceitaram `pm disable-user` passando pelas
verificações de segurança existentes. Eles continuavam desativados após uma inicialização a frio, a tela Início
ainda resolvia para `com.gathin.tvhome/.MainActivity` e o tema persistiu. O proprietário confirmou as
teclas físicas Início/D-pad/apps, o Kodi e a reprodução de streaming. Todos os apps de streaming e os
serviços de controle remoto, áudio, HDMI, entrada e atualização de firmware verificados continuaram
ativados. O `com.nes.seilivetv`, originalmente desativado, foi deixado como estava.

Os serviços do fabricante foram mantidos: `com.nes.blerc`, `com.nes.tvglobalkeyhandler`,
`com.nes.remoteota.*`, `com.nes.coreservice`, `com.nes.skywayclient`,
`com.nes.sound.daemon`, `com.sei.hdmi.services`, os pacotes `com.droidlogic.*` da Amlogic e
`org.dtvkit.inputsource`. Voz e transmissão (casting) opcionais ficaram desligadas por escolha do
proprietário. Nenhuma activity de fábrica/teste foi aberta e nenhum pacote de sistema foi desinstalado.

O backup completo dos pacotes/configurações originais e o registro de recuperação anterior às mudanças
foram salvos. O plano de restauração restaura a tela Início original; a restauração ao vivo não foi exercitada.
A lista aplicada permanece local até ter sido usada normalmente por vários dias.

## Segurança e encerramento da sessão

Esta unidade informou bootloader bloqueado, Verified Boot verde, SELinux Enforcing,
`ro.adb.secure=1`, `ro.debuggable=0` e uma build user de produção. Os níveis dos patches de segurança do
sistema e do fabricante eram ambos `2026-04-05`. Essas verificações não são uma auditoria de
vulnerabilidades, e a limpeza não atualiza o firmware do fabricante. Os serviços de atualização foram
mantidos.

O launcher instalado não declarava permissão de Internet. A permissão de localização dele foi revogada e
nenhum assistente de teclas de acessibilidade foi ativado. No final, o proprietário esqueceu o computador
pareado, desligou a Depuração sem fio e a Depuração USB e revogou as autorizações de depuração USB. A
porta de conexão anotada e a 5555 recusaram conexões enquanto o box ainda respondia ao ping. Depois de
mais uma reinicialização, o proprietário confirmou que a tela Início funcionava e que as opções de depuração
continuavam desligadas.
