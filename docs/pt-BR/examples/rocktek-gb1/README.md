> Tradução para o português do Brasil de [examples/rocktek-gb1/README.md](../../../../examples/rocktek-gb1/README.md). Em caso de divergência, prevalece a página em inglês.

# RockTek GB1

Testado no RockTek GB1, Google TV 14, firmware `UTT1.241206.001.142008`.

## O que há nesta pasta

| Arquivo | Finalidade |
|---|---|
| `debloat.txt` | A lista reversível de pacotes desativados: sete pacotes sem uso/de privacidade mais o assistente de configuração necessário para a troca da Home. |
| `config.json` | Uma sobreposição do launcher (tela inicial) que restaura os dois controles físicos documentados abaixo. Envie com `TV_HOST=<tv ip> tools/theme.sh examples/rocktek-gb1` (ou `tools/theme.ps1 -TvHost <tv ip> examples/rocktek-gb1`). |

O `config.json` é deliberadamente específico deste aparelho. Ele deixa os padrões integrados do launcher
inalterados para todas as outras TVs.

## Troca da Home

A tela Início do Google TV é `com.google.android.apps.tv.launcherx`. Ela só foi desativada depois que
`com.gathin.tvhome` virou a tela Início e continuou assim após uma reinicialização. O assistente de primeira
execução, `com.google.android.tungsten.setupwraith`, também precisa ser desativado nesta unidade para que a
Home substituta continue ativa.

Antes de aplicar `setupwraith`, verifique qual pacote é dono da rede Wi-Fi salva. `tools/disable.sh` e
`disable.ps1` se recusam a desativá-lo enquanto ele for dono dessa rede; primeiro esqueça e reconecte o
Wi-Fi nas Configurações da TV. Reative-o antes de uma restauração de fábrica ou de um novo pareamento do
controle. O comportamento de transmissão (casting) depois de desativá-lo não foi testado, então esta lista
não faz nenhuma afirmação sobre o Chromecast.

## Botões do controle depois da tela Início do Google TV

O launcher original tratava dois controles físicos. Com ele desativado, eles pararam de fazer qualquer
coisa; o `HomeKeyService` opcional pode consumir os eventos de tecla do framework antes e iniciar a ação
desejada. Instale com `HOME_KEY_SERVICE=1` (ou `-HomeKeyService` no PowerShell) e depois envie o
`config.json` desta pasta.

| Controle físico | Evento do framework | Ação restaurada |
|---|---|---|
| Configurações / engrenagem | `KEYCODE_NOTIFICATION` (83); scan code Linux 240 | Abre as Configurações da TV por meio de `settings_key_keycodes` |
| Macro | `KEYCODE_GUIDE` (172) | Abre o `com.seena.app` instalado por meio de `app_keys` |

O launcher filtra valores de `KeyEvent` do Android, então a sobreposição usa os keycodes entregues em vez
de um valor HID `MSC_SCAN` bruto. Esses mapeamentos foram verificados com o controle real; `input keyevent`
por ADB não exercita um serviço de teclas de acessibilidade e não é um teste válido.

O `HomeKeyService` é opcional e um force-stop do launcher o desvincula. Reative o serviço antes de testar
de novo. Verifique que manter o Volume + e − pressionado ainda repete normalmente antes de deixá-lo
ativado; esse comportamento de repetição ainda não foi registrado neste firmware. Outros botões de marca
não estão mapeados.

## Verificação ainda necessária antes de enviar ao upstream

A lista, a troca da tela Início, a reinicialização e os dois botões acima foram verificados. Use o box normalmente
por alguns dias e depois atualize esta nota com qualquer pacote que tenha precisado ser reativado. Teste
explicitamente os apps de streaming que você usa, a voz, a transmissão e o comportamento de atualização de
firmware antes de afirmar que foram preservados ou desativados.
