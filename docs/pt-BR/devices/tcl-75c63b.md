> Tradução para o português do Brasil de [docs/devices/tcl-75c63b.md](../../devices/tcl-75c63b.md). Em caso de divergência, prevalece a página em inglês.

# TCL 75c63b: notas de compatibilidade só com o launcher

Verificado em uma TV real em uma sessão em 2026-10-20, usando o upstream
`f2a336a62965832daad607fa288e1d8f1de528d4` (versão 2.3 do launcher).
Isto não é uma lista de debloat testada: não foi feita remoção geral de telemetria/pré-instalados nem
teste de regressão de vários dias.

![Launcher de referência na TCL testada](../../devices/tcl-75c63b-home.png)

## Identifique o firmware, não apenas o nome genérico do modelo

| Campo | Valor observado |
|---|---|
| Modelo de varejo | `75c63b`, informado pelo dono; não exposto por `ro.product.model` |
| `ro.product.manufacturer` | `TCL` |
| `ro.product.model` | `Smart TV Pro` |
| `ro.product.name` | `G03_4K_GB` |
| `ro.product.device` | `BeyondTV4` |
| Android / SDK | `11` / `30` |
| `ro.software.version_id` | `V8-R51MT05-LF1V652` |
| `ro.build.display.id` | `RP1A.200622.001 release-keys` |
| `ro.build.version.incremental` | `AR11` |
| Patch de segurança | `2024-12-05` |
| `ro.hardware` / `ro.board.platform` | `rtd288o` / `rtd288o` |

Não deduza um modelo de varejo exato a partir de `Smart TV Pro` ou `BeyondTV4`.
O exemplo `tcl-65c725` existente compartilha os identificadores genéricos de modelo/dispositivo,
mas o nome do launcher original dele não corresponde a esta unidade. O exemplo `tcl-43c645`
lista a mesma versão de firmware; estas observações não são evidência
de que toda escolha de pacote de algum dos exemplos seja adequada aqui.

## Depuração e conexão

Depois que o dono ativou a depuração nas Developer options, o ADB por rede ficou
acessível na porta 5555. Inicialmente ele informou `unauthorized`; aceitar o aviso
RSA na TV mudou para `device` e habilitou o shell. A combinação exata
de chaves de depuração não foi registrada de forma independente, então isto não é
uma afirmação de que só a chave de Depuração USB abre a porta em todo build.

Os testes usaram Ethernet, não Tailscale nem um cabo USB. A pílula de rede no topo mostrava
`Ethernet`. As redes Wi-Fi salvas informavam `cname=android.uid.system:1000`;
não informavam o setupwraith como criador. A reconexão por Wi-Fi não foi
testada: a continuidade da conectividade Ethernet/ADB não prova que o Wi-Fi sobreviveu.
Verifique o criador real da rede salva antes de desativar o setupwraith em outra
unidade, como descrito no README principal.

## Passagem da Home: o comando bem-sucedido pode enganar

Antes da passagem, os candidatos a HOME eram:

- `com.google.android.apps.tv.launcherx/.home.HomeActivity`: prioridade **2**.
- `com.google.android.tungsten.setupwraith/.RecoveryActivity`: prioridade **1**.
- `com.android.tv.settings/.system.FallbackHome`: prioridade **-1000**.

O APK de referência foi instalado e a `MainActivity` dele iniciou com `Status: ok`.
No entanto, `cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity`
informou `Success` enquanto o `resolve-activity` ainda retornava o launcherx na prioridade 2.
Sempre consulte a HOME e teste o controle real; um setter bem-sucedido não basta.

A tentativa de desativar apenas o `RecoveryActivity` do setupwraith foi rejeitada com
`SecurityException: Shell cannot change component state ...` tanto para
`pm disable-user` (estado 3) quanto para `pm disable` (estado 2). Nenhuma das tentativas mudou
o componente. Esta unidade exigiu mudanças no nível de pacote para a passagem testada.

Depois de um backup, de uma inicialização explícita bem-sucedida do novo launcher, da verificação do
criador da rede Wi-Fi salva e da aprovação do dono, estes foram os **únicos dois pacotes
recém-desativados** (os comandos abaixo são executados no shell ADB da TV):

```sh
pm disable-user --user 0 com.google.android.tungsten.setupwraith
pm disable-user --user 0 com.google.android.apps.tv.launcherx
cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity
cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

A HOME passou então a resolver para `com.gathin.tvhome/.MainActivity` na prioridade 0.
Uma tecla Início injetada voltava para ele, e o dono confirmou que os botões Início e
direcionais do controle físico funcionavam. Nenhum assistente de acessibilidade nem
concessão de localização em tempo de execução foi ativado nesta instalação.

A restauração também foi exercitada: os dois pacotes originalmente tinham o estado de ativação
`default` (0), então `pm default-state --user 0 PACKAGE` restaurou exatamente os
estados dos pacotes; definir a HOME como launcherx e iniciá-lo explicitamente retornou
`Status: ok`. O launcher personalizado então voltou a ser a HOME. Nada foi
desinstalado nem apagado. Registre os seus próprios estados originais em vez de presumir
que estes padrões se aplicam a outra TV.

## Config da TV ao vivo: distinga o player dos serviços de entrada dele

Use esta sobreposição de tema no diretório de arquivos externos do launcher
(`/sdcard/Android/data/com.gathin.tvhome/files/config.json`), ou os valores equivalentes
de `config.xml`:

```json
{
  "live_tv_package": "com.tcl.tv",
  "hidden_apps": ["com.tcl.tv"]
}
```

O `com.tcl.tvinput` fornece os serviços de sintonizador e HDMI, mas **não tem** nenhuma
atividade MAIN + LEANBACK_LAUNCHER neste firmware. Usá-lo como
`live_tv_package` omitiu a linha Live TV. O `com.tcl.tv` resolve para
`com.tcl.tv/.TVActivity`; mudar para esse pacote fez a linha aparecer.
Mantenha **os dois** pacotes ativados.

A entrada do sintonizador de hardware é
`com.tcl.tvinput/.TDTVInputService/HW1413742848`; as entradas HDMI usam
`com.tcl.tvinput/.passthroughinput.TvPassThroughService/HW...`.
A rota normal de URI de canal do launcher abriu `com.tcl.tv/.TVActivity` tanto para
a linha HDMI 1 quanto para a linha Live TV. Nenhum `input_action` personalizado foi necessário.
Imagem/áudio de HDMI externo, recepção RF e busca de canais não foram testados.
Não deduza a quantidade de conectores físicos a partir de cada entrada em `dumpsys tv_input`.

## Escopo da validação e o que foi deixado de propósito sem mexer

- O APK de release não modificado foi compilado, a assinatura foi verificada e todos os **96**
  testes JVM do launcher passaram (10 suítes, sem falhas/erros/pulados).
- Os cliques na dock do launcher despacharam para atividades do Jellyfin, Yle Areena, Spotify e Moonlight.
  Isso testa a abertura do app, não a reprodução de mídia nem o login.
- A pílula Settings na tela abriu `com.android.tv.settings/.MainSettings`;
  a pílula Ethernet abriu `.connectivity.NetworkActivity` no mesmo pacote.
  Foram verificações só de visualização, sem mudanças de rede.
- A passagem da tela Início, a restauração da tela Início original e a reaplicação foram testadas.
  Reiniciar o processo do launcher voltava à tela Início personalizada. A verificação do buffer de crashes
  após os testes de interface não tinha nenhuma entrada de `com.gathin.tvhome`.
- Todos os apps instalados pelo usuário foram mantidos. Atualização de firmware, Chromecast, voz,
  Bluetooth/controle, entrada de TV, rede e outros serviços do fabricante não foram desativados.
  A funcionalidade individual de cada um não foi toda retestada; nenhuma mudança de DNS foi feita.
- Boot a frio/reinício, espera/despertar, teclas dedicadas de Input/engrenagem/app/microfone do controle,
  transmissão (casting), alimentação de periféricos USB e estabilidade de vários dias continuam **não testados**.
  Apenas os botões físicos Home/direcionais foram confirmados pelo dono.

O ADB por rede é um acesso temporário de manutenção: desligue a depuração USB/de rede
quando terminar e verifique de forma independente que a porta 5555 está fechada. Não a exponha
pelo roteador. O fechamento da depuração e um teste de boot a frio posterior não
estão incluídos nos resultados de validação acima.
