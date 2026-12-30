> Tradução para o português do Brasil de [docs/devices/dangbei-dbboxh3.md](../../devices/dangbei-dbboxh3.md). Em caso de divergência, prevalece a página em inglês.

# Dangbei DBBOXH3 (当贝盒子 H3, Rockchip `rk356x_box`)

Android 11 (API 30), build `RD2A.211001.002`, launcher (tela inicial) original
`com.dangbei.leard.leradlauncher`. Uma sessão, relatada em
[#2286](https://github.com/Gathin23/cleanyourtv/issues/2286); nenhuma lista de debloat foi guardada. Esta
nota existe por causa de um pacote: o nome dele soa como um baixador de propaganda que qualquer lista
removeria, e neste firmware removê-lo leva o `system_server` junto.

## Identifique o firmware

| Campo | Valor |
|---|---|
| Nome comercial | Dangbei 当贝盒子 H3 (Dangbei Box H3) |
| `ro.product.model` | `DBBOXH3` |
| Placa | `rk356x_box` (Rockchip) |
| Android / SDK | 11 / 30 |
| Build | `RD2A.211001.002` |
| Launcher original | `com.dangbei.leard.leradlauncher` |

## `com.dangbei.dbdownloadrefs` precisa continuar ativado

O pacote parece exatamente o tipo de coisa para a qual uma lista de debloat existe: "db download refs", um
banco de dados de referências de download, o encanamento de atualização/propaganda de um box chinês. Ele
vem em `/system/priv-app/DBdownloadrefs`, roda como `android.uid.system` (persistente) e expõe
`com.dangbei.dbdownloadrefs/.db.DatabaseProvider`. Neste build ele não é nada disso: o próprio
`ProcessManagementService` do fabricante, dentro do `system_server` sob o nome OptEngine, pede a ele a
lista de pacotes para forçar a parada toda vez que o launcher volta para a frente.

Desativado, o provider não existe, a consulta responde null, e `forceStopPackages` itera sobre o resultado
sem verificar se é nulo. O `system_server` morre e o framework faz um soft reboot: o uptime do kernel
continua contando, a tela fica preta e volta.

Então, neste box, ele entra na lista de pacotes que ficam ativados, ao lado dos pacotes principais: o mesmo
motivo, outro responsável pela falha. `tools/disable.sh`, `disable.ps1` e `check.py --fix` não podem
resolver isso por você -
`recovery.core_packages()` recusa os pacotes do próprio Android e o middleware da TV, e `com.dangbei.*` não
é nenhum dos dois - então a resposta aqui é humana: leia `dumpsys package com.dangbei.dbdownloadrefs` antes
que uma lista genérica o leve, e deixe-o fora da lista que você aplicar.

## A falha

Quatro mortes consecutivas, cada uma com um pid novo do `system_server` (436 → 3116 → 5202 → 7323), mais ou
menos uma por toque na tecla Início:

```
FATAL EXCEPTION IN SYSTEM PROCESS: OptEngine-ProcessManagementService
java.lang.NullPointerException: Attempt to invoke interface method
'java.util.Iterator java.util.List.iterator()' on a null object reference
  at com.dangbei.server.utils.SystemUtilsManagerService.forceStopPackages(SystemUtilsManagerService.java:626)
  at com.dangbei.server.utils.SystemUtilsManager.forceStopPackages(SystemUtilsManager.java:342)
  at com.android.server.dangbei.optengine.ProcessManagementService$ProcessManagementHandler.handleMessage(ProcessManagementService.java:68)
```

A cadeia é: tecla Início → launcher retomado → limpeza do OptEngine → `DatabaseProvider` indisponível → a
consulta responde null → `forceStopPackages(null)` → NPE → o `system_server` morre. A mesma NPE pode ser
atingida sempre que esse provider estiver indisponível por qualquer outro motivo - um banco de dados
corrompido, um provider morto, um `/data` cheio - e é por isso que quem relatou lê isso como um bug de
robustez do firmware e não como algo exclusivo do debloat; essa metade não foi testada, e esta nota
registra apenas o caminho por desativação, que foi.

## Como foi reproduzido e como voltar

Os dois comandos foram executados no aparelho; eles são o perigo, não um passo para copiar:

```bash
adb shell pm disable-user --user 0 com.dangbei.dbdownloadrefs
adb shell input keyevent KEYCODE_HOME   # crash within a second
```

O caminho de volta é `pm enable`, e neste build só isso não basta: o pacote mantém a flag de usuário
`stopped` que sobrou, então continua no grupo dos parados mesmo após reiniciar, e o provider continua
inacessível. `cmd package set-stopped-state` não existe neste build; quem relatou limpou a flag iniciando
uma vez um dos componentes do próprio pacote:

```bash
adb shell pm enable com.dangbei.dbdownloadrefs
adb shell am broadcast -n com.dangbei.dbdownloadrefs/.receiver.BootReceiver -a com.dangbei.probe.PING
```

Depois disso, nove toques consecutivos na tecla Início deixaram o pid do `system_server` inalterado, o
uptime monotônico e nenhuma nova entrada de falha no `logcat`. Não se testou se reiniciar também teria
limpado a flag.

## O que esta nota não cobre

Nada mais no box foi testado: não há lista, nem passagem da tela inicial para outro launcher, nem
verificação de HDMI ou de controle remoto, e `com.dangbei.leard.leradlauncher` é citado aqui apenas porque é
o launcher de onde a cadeia da falha começa. A única afirmação é a dependência, e é a medição de quem
relatou naquele aparelho.
