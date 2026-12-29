> Tradução para o português do Brasil de [examples/homatics-dongle-r-4k/README.md](../../../../examples/homatics-dongle-r-4k/README.md). Em caso de divergência, prevalece a página em inglês.

# Homatics Dongle R 4K (Telly)

A Telly inclui este dongle em pacotes como "Dongle R 4K". Ele se identifica como Homatics / SEI Robotics
`SEI700DHM`, dispositivo `YQB`, Amlogic S905Y4, 2 GB de RAM, Android TV 14 (SDK 34), build
`UKG3.250826.001.7879`. O Início original é `com.google.android.tvlauncher/.MainActivity`; o único outro que
reivindica HOME é o `FallbackHome` das Configurações, e o assistente de configuração não reivindica HOME.

A [lista de debloat](../../../../examples/homatics-dongle-r-4k/debloat.txt) desativa 14 pacotes: feedback do Google e consentimento de feedback da TV,
configuração de parceiro, os três módulos do Privacy Sandbox, o enviador de relatórios de erro da NES, as
fileiras de recomendação do launcher (tela inicial) original, a configuração de instalação automática SEI Play,
o inicializador de execução única, o spooler de impressão, o adaptador de sincronização de calendário, Starz e
Vudu. Todo o resto instalado continuou ativado: os demais apps de streaming, o Google Assistente, o Chromecast
integrado, AirCast/AirPlay, o controle remoto pelo celular, a proteção de tela ambiente Backdrop, o Telly ECP
Server, os dois atualizadores de firmware, Play Store/Services, Gboard e os serviços SEI/Amlogic de controle
remoto, Bluetooth, HDMI e áudio.

`pm disable-user --user 0` funciona neste firmware. A lista deixa o launcher original de fora;
`launcher/build-and-install.sh` (ou `launcher/build-and-install.ps1` no Windows) instala o launcher
CleanYourTV, verifica-o e então desativa `com.google.android.tvlauncher`. Ele foi instalado em 2026-12-19 e
usado por cinco dias com o launcher de referência como Início, uma dock de seis apps (Netflix, Disney+, YouTube,
Prime Video, Hulu, Max) e a pílula de Entradas oculta (o dongle tem apenas saída HDMI). Depois de uma reinicialização,
os pacotes continuaram desativados, o novo Início voltou e o Wi-Fi reconectou.

O layout de launcher que funcionou está em [config.json](../../../../examples/homatics-dongle-r-4k/config.json): seis colunas e apps na dock, um
`live_tv_package` vazio e `show_inputs_pill` false. Envie-o ao launcher com:

```text
TV_HOST=<tv ip> tools/theme.sh examples/homatics-dongle-r-4k
tools\theme.ps1 -TvHost <tv ip> examples\homatics-dongle-r-4k
```

**O serviço principal da NES não remove este launcher.** `com.nes.coreservice` contém o
desinstalador de apps HOME `EvoBlackListAppsFun`, mas seu portão (`i0()` / `o0()`) só roda para os valores
`Build.PRODUCT` `SEI500L`, `SEI700L`, `SEI700CAR`, `SEI700CR`, `SEI700PA`, `SEI700PR` ou `SEI700CLARO`, ou
quando uma propriedade TiVo de varejo/MSO está definida. Este dongle é `SEI700DHM` sem nenhuma dessas
propriedades, e `com.gathin.tvhome` continuou instalado e como Início após a reinicialização.

**ADB neste dongle.** A Depuração sem fio é criptografada e usa uma porta que muda: pareie uma vez com o
`adb` do Google, conecte à porta mostrada na tela principal de Depuração sem fio e aponte `TV_ADB_BINARY` para o
`adb.exe` com `TV_HOST=<ip>:<port>`. Depois de uma reinicialização, a Depuração sem fio estava desligada e só a
Depuração USB já abria a porta 5555. Revogue as autorizações de depuração USB, desligue a Depuração USB,
reinicie e confira pelo computador com `tools/venv/Scripts/python.exe -I tools/adb-closed.py <ip>` (código de
saída 0 significa fechada).

Restaure a lista (o launcher original é passado para que também seja reativado):

```text
TV_HOST=<tv ip> tools/restore.sh examples/homatics-dongle-r-4k/debloat.txt com.google.android.tvlauncher
tools\restore.ps1 examples\homatics-dongle-r-4k\debloat.txt -Stock com.google.android.tvlauncher -TvHost <tv ip>
```
