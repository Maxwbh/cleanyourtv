> Tradução para o português do Brasil de [examples/sber-salute-tv-t5d/README.md](../../../../examples/sber-salute-tv-t5d/README.md). Em caso de divergência, prevalece a página em inglês.

# Sber Salute TV (StarOS no Android 13, Amlogic t5d)

A Salute TV da própria Sber, modelo `SaluteTV`: uma placa CVTE com um Amlogic `t5d` e 1.5 GB de RAM,
Android 13 (SDK 33), build `TP1A.220905.004.A2.eng.tuz_st.20260922.200035` — uma build `eng`. Sem serviços do
Google. As outras duas pastas Salute cobrem outras placas: `examples/sber-salute-tv-at30a6` (CVTE, T962D4,
2 GB) e `examples/sber-salute-tv-pb766` (MediaTek MT9256, 1 GB).

A lista desta pasta é a do dono, da issue #3550, não uma execução nossa. Ele desativou dez pacotes à mão com
`pm disable-user --user 0` — a TV e o PC dele estavam em redes diferentes, então ele não executou
`tools/disable.sh` — e conviveu com o resultado por um mês antes de ser escrito aqui. Nada foi desinstalado.
Ele não instalou um launcher substituto: a tela Início ficou no launcher da própria Sber o tempo todo, então esta
pasta é apenas uma lista de debloat, e cada linha é desfeita pelo comando de restauração abaixo.

O efeito que ele mediu: swap de 715 MB → 293 MB, RAM livre de 76 MB → 84–92 MB, e nove processos em segundo
plano que não iniciam mais no boot. Depois de dois reinícios tudo da lista continuava desativado, a tela Início, as
Configurações, o controle e o HDMI voltaram, e o app de IPTV do provedor dele (HLS ao vivo, SD e HD) tocou
sem um único evento de buffering depois disso.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os dez pacotes que ele desativou, agrupados e comentados, o desfazer dele, e os apps de conteúdo que ele deixou ativados como comentários |

Execute a partir da raiz do repositório, com o IP da TV em `TV_HOST`:

```bash
TV_HOST=<tv ip> tools/disable.sh examples/sber-salute-tv-t5d/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/sber-salute-tv-t5d/debloat.txt ru.sberdevices.starlauncher
```

O ADB de rede é o caminho neste aparelho (porta 5555, como nas outras placas Sber em `examples/`). Desligue
essa chave de novo quando terminar — neste firmware a porta pode continuar escutando através de um reinício
até você fazer isso — e verifique com `tools/adb-closed.py <tv ip>`: só o "closed" dele conta.
`docs/TROUBLESHOOTING.md` (Connecting) tem o restante.

## Wi-Fi de 5 GHz: economia de energia ligada, um fluxo se arrastando

Neste firmware o driver do Wi-Fi mantém a economia de energia ligada enquanto a TV está conectada ao SSID de
5 GHz do ponto de acesso. Um único fluxo TCP então cai para 57–72 KB/s com picos de latência de até 200 ms: o
HLS ao vivo a cerca de 3 Mbit/s trava e o player registra `SocketTimeoutException`. No SSID de 2.4 GHz do mesmo
ponto de acesso, a economia de energia fica desligada e um fluxo chega a 7 MB/s. `iw dev wlan0 get power_save`
mostra em que estado o driver está, então verifique isso antes de culpar o app ou a lista.

A solução do dono foi conectar ao SSID de 2.4 GHz neste aparelho; com o de 5 GHz não há nada neste repositório
para mudar, já que o launcher não está envolvido e a configuração do driver faz parte do firmware.

## Um abort do init no boot no buffer de crash

Todo boot nesta build `eng` grava no buffer de crash:

```
init: cannot setexeccon('u:r:sys_ctl:s0') for ctl_wifi: Invalid argument
Fatal signal 6 (SIGABRT) ... name: init
```

A TV inicia normalmente e o abort não tem relação com os pacotes desativados: é um defeito de firmware/SELinux
desta build `eng`, e já estava lá antes de a lista ser aplicada. Está anotado aqui para que o próximo dono de
um desses aparelhos não passe uma noite lendo o `logcat` em busca de um pacote para reativar.
