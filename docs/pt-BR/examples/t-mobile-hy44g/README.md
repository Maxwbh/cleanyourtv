> Tradução para o português do Brasil de [examples/t-mobile-hy44g/README.md](../../../../examples/t-mobile-hy44g/README.md). Em caso de divergência, prevalece a página em inglês.

# T-Mobile TV Box HY44G (Skyworth HY4403-DT-CZ-SK): Android TV 12

Set-top box de streaming da T-Mobile CZ/SK, fabricado pela Skyworth (product `HY4403-DT-CZ-SK`, device
`HY44G`, placa `HY44GX4`, Amlogic), Android TV 12 (SDK 31), firmware
`STTC.230104.002.C3.4.4_20250729` (build `STTC.230104.002`), 1,9 GB de RAM e Ethernet com fio (`eth0`).

É um set-top box, não uma TV: sem tela própria, com saída HDMI para a TV e sem entrada HDMI ou AV. Ele tem
uma **entrada de antena DVB-T/T2** e uma **porta USB 2.0**; nada foi conectado a nenhuma delas durante os
testes. O Chromecast, o controle remoto pelo celular do Google TV, o caminho de OTA da operadora, o controle
remoto Bluetooth e os serviços de entrada/provedor DVB são mantidos.

## Debloat

A [lista de debloat](../../../../examples/t-mobile-hy44g/debloat.txt) desativa 11 pacotes: configuração de parceiro/única do Google, verificação
de links de apps, a proteção de tela básica, o backup de papel de parede, o provisionamento de perfil de
trabalho, o login em hotspot Wi-Fi, a sincronização de calendário, as fileiras de recomendações, a
configuração de instalação automática da Play da operadora e a camada de personalização de parceiros da
Skyworth.

```bash
TV_HOST=<box ip> TVINPUT_ALLOW=1 tools/disable.sh examples/t-mobile-hy44g/debloat.txt
TV_HOST=<box ip> tools/restore.sh examples/t-mobile-hy44g/debloat.txt
```

`TVINPUT_ALLOW=1` é necessário porque o `tools/disable.sh` não consegue ler as permissões de driver de
entrada de dois pacotes de UID compartilhado (`com.android.wallpaperbackup` e
`android.autoinstalls.config.dt.cz.sk.hy44g`). Ambos foram conferidos à mão e nenhum é um driver de entrada.
O sintonizador DVB-T/T2 em si é o `com.google.android.tv.dtvinput`, que a lista mantém ativado.

Os apps de streaming e o Google Assistant estão comentados na lista: são escolhas que cada proprietário faz.
O launcher (tela inicial) original é tratado por `launcher/build-and-install.sh`, que desativa o
`com.google.android.tvlauncher` somente depois que o novo launcher é confirmado como Home.

## DVB-T/T2 e USB

O serviço do sintonizador (`com.google.android.tv.dtvinput`), seu provedor e o `com.sdt.dt.cbs.dtvsetup` são
mantidos. A única atividade do serviço é a configuração de canais; este box não traz um player de TV ao vivo
separado, e o launcher substituto toma o lugar da aba Live do launcher original. Por isso o launcher não tem
`live_tv_package` definido, e assistir a DVB-T exigiria um app de TV ao vivo que hospede entradas de
sintonizador do Android TV (ou manter o launcher original pela aba Live dele).

Nenhum pacote USB foi desativado. O `com.android.externalstorage` e o suporte a host/armazenamento USB não
foram tocados, então a porta USB 2.0 está disponível para um pendrive; nada foi conectado durante os testes.

## Netflix

A Netflix **não está desativada**. O firmware a reativa a cada boot
(`setNetflixApplicationEnabledOrDisableSetting SHOW_NETFLIX STATE_ENABLED`) e também redefine a configuração
global `show_netflix` para `1`, então o `pm disable-user` só se mantém até a próxima reinicialização. Em vez
disso, oculte ou remova o atalho dela na tela Início do launcher.

## Launcher

O launcher de referência roda como Início (`com.gathin.tvhome`), com um dock de seis apps e o
`com.google.android.tvlauncher` original desativado. A biblioteca de apps do launcher pode ser usada como
seletor de visibilidade da tela Início, se desejado.

## ADB

O ADB pela rede é aberto pela depuração USB em Developer options (Opções do desenvolvedor). Este firmware
também abre a porta 5555 enquanto essa opção está ligada. Ao terminar, desligue a depuração USB, revogue as
autorizações de depuração salvas na própria tela de Developer options da TV e confira pelo computador com
`tools/adb-closed.py <box ip>`; só uma conexão recusada conta como fechada.
