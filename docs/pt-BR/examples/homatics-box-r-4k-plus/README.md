> Tradução para o português do Brasil de [examples/homatics-box-r-4k-plus/README.md](../../../../examples/homatics-box-r-4k-plus/README.md). Em caso de divergência, prevalece a página em inglês.

# Homatics Box R 4K Plus

`debloat.txt` é a lista, para o Box R 4K Plus (SEI804HM, device YYJ) na build `UKG3.250803.001.8963` do
Android TV 14, usada com o launcher (tela inicial) original do Android TV mantido como Home. O cabeçalho dela
traz os detalhes, as teclas do controle e como fechar o ADB de novo.

O relato de primeira sessão de outro proprietário no mesmo box, com o launcher de referência como Início e
Depuração sem fio pareada, está em
[docs/devices/homatics-box-r-4k-plus.md](../../devices/homatics-box-r-4k-plus.md).

**Feche o ADB quando terminar.** Esta unidade aceitou uma nova chave ADB sem o aviso "Allow USB debugging?",
então, enquanto a depuração USB estiver ligada, qualquer pessoa na rede pode obter um shell na porta 5555.
Desligue a depuração USB, revogue as autorizações de depuração USB, reinicie e confira com
`tools/adb-closed.py <tv ip>`.
