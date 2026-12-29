> Tradução para o português do Brasil de [examples/philips-32pfs6402/README.md](../../../../examples/philips-32pfs6402/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips 32PFS6402/12 (QM16XE_F, Android TV 7.1.2)

Notas de um aparelho na França, no firmware `QM164E.0.16.102.24` (build `N2G48H`). A lista e o cabeçalho dela
estão em [`debloat.txt`](../../../../examples/philips-32pfs6402/debloat.txt). Esta é a plataforma TP Vision de 2016 da
[`philips-49pus6561`](../../../../examples/philips-49pus6561/debloat.txt), na placa FHD (modelo `QM164E`, device `QM16XE_F`,
MediaTek MT5861), que ficou no Android 7.1.2.

## Somente debloat

O aparelho é API 25 e o launcher de referência precisa da API 26, então o home original
(`com.google.android.leanbacklauncher`) fica e não está na lista. O DNS privado também não existe antes do
Android 9.

## Capturas de tela

`screencap` grava 0 bytes em todas as telas aqui, inclusive no home original e nas Configurações, não só na TV
ao vivo. Confira o que está na tela com `dumpsys activity activities | grep mResumedActivity` e olhe a TV.

## Os dois pacotes com permissão de entrada

`org.droidtv.usagelogger` e `org.droidtv.demome` declaram `TV_INPUT_HARDWARE`, então `tools/disable.sh` os pula
sem `TVINPUT_ALLOW=1`. As entradas da TV vêm de `org.droidtv.tunerservice`, `hdmiService` (HDMI 1-4),
`scartService` e `componentService`. Eles foram desativados por último, depois de um reinício e de uma
conferência da TV ao vivo no controle real, e a TV voltou na TV ao vivo depois do reinício seguinte.

Play Movies (`com.google.android.videos`), VLC e Molotov declaram, cada um, um `TvInputService` para os canais
de prévia; nenhum deles é uma entrada de hardware.

## Fechando o ADB: a porta 5555 continua aberta

Só a Depuração USB já abre o ADB pela rede na 5555. Depois da sessão, quem é dono revogou as autorizações de
depuração USB, desligou a Depuração USB e as Opções do desenvolvedor e desligou e ligou a TV na energia:
`tools/adb-closed.py` ainda informava a 5555 aberta depois que a TV ligou. `settings get global adb_enabled`
ainda lia `1` com a opção mostrada como desligada, como na [TCL Q7C](../tcl-q7c-google-tv/README.md).
Defini-lo como `0` por ADB derrubou a conexão, mas depois de mais um ciclo de energia da tomada a porta estava
aberta de novo.

O que resta: `ro.adb.secure=1` e nenhuma chave autorizada, então uma conexão só provoca o pedido "Allow USB
debugging?" (Permitir depuração USB?) na TV e não obtém nada, a menos que alguém o aceite ali. Recuse esse
pedido quando não foi você quem o iniciou, e bloqueie a tcp/5555 para a TV no roteador, ou coloque a TV em uma
rede de convidados, se isso não bastar.

## Desfazer

    TV_HOST=<tv ip> tools/restore.sh examples/philips-32pfs6402/debloat.txt
