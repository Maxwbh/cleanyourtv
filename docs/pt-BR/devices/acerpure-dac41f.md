> Tradução para o português do Brasil de [docs/devices/acerpure-dac41f.md](../../devices/acerpure-dac41f.md). Em caso de divergência, prevalece a página em inglês.

# Acerpure 32 polegadas 720p Google TV (DAC41F)

Esta nota registra o [relato de um dono na issue #4438](https://github.com/Gathin23/cleanyourtv/issues/4438). É uma única falha, não uma lista de debloat testada: o relato não traz lista de pacotes, e a sessão quebrou antes que uma fosse anotada.

| Campo | Valor relatado |
|---|---|
| Modelo comercial | Acerpure 32 polegadas 720p Google TV (DAC41F) |
| Placa | `anglelake` (`ro.product.device`) |
| Android / SDK | Google TV no Android 11 / API 30 |
| Firmware | `RTK2.230523.103` (`ro.build.display.id`) |
| Lista de debloat | nenhuma: nenhuma lista foi validada nesta unidade |

## O launcher original precisa continuar ativado

Desativar `com.google.android.apps.tv.launcherx` nesta unidade "triggers a black screen / system hang until re-enabled" (causa uma tela preta / travamento do sistema até ser reativado), nas palavras do dono, e o caminho de volta foi o ADB, não o controle:

```sh
TV_HOST=<tv ip> tools/tv.py 'pm enable --user 0 com.google.android.apps.tv.launcherx'
```

e depois desligar e ligar da tomada. A conclusão do dono, mantida aqui sem ampliar: mantenha o launcher original ativado neste aparelho e abra o `com.gathin.tvhome` a partir dele, em vez de passar a tela Início para o novo e desativar o launcherx.

Esse é o formato da entrada "Black screen at every boot after the launcher change" no [TROUBLESHOOTING](../TROUBLESHOOTING.md), e os dois comandos que ela mostra são o que resolve a questão antes de desativar qualquer coisa: um pergunta se alguma activity responde a HOME enquanto o usuário ainda está bloqueado, o outro se este launcher declara que consegue iniciar nesse estado. Onde nada responde, o launcher original fica e o novo é aberto a partir dele; `stock_home_redirect` em [themes/README.md](../themes/README.md) é a opção que mantém a tela Início original ativada enquanto os toques em Home caem neste launcher.

## O que as duas verificações mostram

Em 2026-12-02 o dono rodou esses dois comandos nesta unidade, com o `launcherx` ainda ativado e o `com.gathin.tvhome` instalado, e publicou a saída na issue. Cinco activities respondem a HOME, cada uma com `isDefault=true`:

```text
priority=2     com.google.android.apps.tv.launcherx/.home.HomeActivity
priority=1     com.google.android.tungsten.setupwraith/.RecoveryActivity
priority=0     com.gathin.tvhome/.MainActivity
priority=-999  com.realtek.keyintercept/.fallbackhome.FallbackHome
priority=-1000 com.android.tv.settings/.system.FallbackHome
```

Duas coisas decorrem dessa lista. O filtro HOME do launcher original declara uma prioridade maior que a deste launcher, que é o caso em que, segundo a entrada do TROUBLESHOOTING, o `set-home-activity` pode mostrar `Success` e não mudar nada; então, a menos que uma tela Início preferida tenha sido definida e se mantenha, o resolvedor pode favorecer o `launcherx` neste aparelho. E a placa tem activities `FallbackHome`, duas delas, então o caso "sem `FallbackHome`" que aquela entrada descreve não se aplica aqui.

O segundo comando mostra `PARTIALLY_DIRECT_BOOT_AWARE` tanto para o `launcherx` quanto para o `com.gathin.tvhome`. Para este launcher essa é a resposta que a entrada do TROUBLESHOOTING já prevê - o `HomeKeyService` declara a flag e a `MainActivity`, a activity que responde a HOME, não - então isso, sozinho, não resolve nada sobre o direct boot; as linhas `FallbackHome` acima mostram que a placa tem fallbacks, não o que de fato inicia antes do primeiro desbloqueio.

## O que o relato não resolve

Não há lista de pacotes, nem informação sobre se o `com.gathin.tvhome` havia sido definido como Início manualmente antes de o `launcherx` ser desativado: a consulta acima foi feita depois, com o `launcherx` ativado novamente, então ela mostra a classificação que o resolvedor tem numa instalação nova, não o estado no momento da tela preta. O relato também não diz se a tela voltou sem desligar e ligar da tomada. Portanto, esta nota não afirma que outro DAC41F se comporta da mesma forma, e não indica nenhum pacote para desativar nesta placa: ela registra uma unidade em que a troca da tela Início precisa ser verificada primeiro, e um caminho de volta que exige o ADB já aberto.

## Situação do debloat

Nenhuma lista de debloat foi validada para esta TV. O launcher original continua ativado.
