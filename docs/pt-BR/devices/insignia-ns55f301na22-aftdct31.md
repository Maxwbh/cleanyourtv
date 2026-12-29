> Tradução para o português do Brasil de [docs/devices/insignia-ns55f301na22-aftdct31.md](../../devices/insignia-ns55f301na22-aftdct31.md). Em caso de divergência, prevalece a página em inglês.

# Fire TV Insignia 55" F30 4K (NS-55F301NA22, AFTDCT31): notas de sessão

Observado em uma única unidade em outubro de 2026. O rótulo de varejo é NS-55F301NA22; o aparelho informa
`ro.product.model` **AFTDCT31**, codinome `duckie`, Fire OS **7.0** / Android 9 (SDK 28), build
**PS7717.5741N** (`ro.build.fingerprint` `Amazon/duckie/duckie:9/PS7717.5741N/0036408028416:user/amz-p,release-keys`).
O painel é 3840x2160 com o override de tamanho 1920x1080 do próprio Fire OS (`wm size`), que é o padrão e foi
deixado como estava.

[`examples/insignia-ns55f301na25/debloat.txt`](../../../examples/insignia-ns55f301na25/debloat.txt) já cobre
este código de modelo (cita o firmware PS7715.5585N). Esta nota não é uma lista nova. Ela acrescenta
observações de um segundo firmware e o que aconteceu quando um launcher de terceiros foi tentado no Fire OS 7.

## O que foi desativado

Quarenta pacotes foram desativados com `pm disable-user --user 0` (`pm list packages -d` mostra 41:
`com.android.nfc` já estava desativado antes da sessão). Backups das listas de pacotes, do `getprop` e dos
três namespaces de configurações foram feitos primeiro, e o trabalho foi feito em pequenos lotes, com uma
captura da tela inicial entre eles. Nada foi desinstalado.

- Telemetria e rastreamento: `com.amazon.tv.fw.metrics`, `wirelessmetrics.service`, `perfcollection`,
  `perfc`, `tv.acr`, `hybridadidservice`, `dp.logger`, mais três que **não** estão na lista do
  NS-55F301NA25: `com.amazon.neo.minerva`, `com.amazon.neo.minerva.logcat` e
  `com.amazon.tv.developer.dataservice`.
- Recomendações, compras, tutoriais, conteúdo de demonstração e apps da Amazon sem uso:
  `media.recommendations`, `shoptv.client`, `shoptv.firetv.client`, `sneakpeek`, `minitv.android.app`,
  `tv.releasenotes`, `tmm.tutorial`, `storm.lightning.tutorial`, `tv.alexanotifications`,
  `tv.alexaalerts`, `bueller.music`, `bueller.photos`, `gamehub`, `tv.localgallery`,
  `tv.democontent.provider` e os cinco stubs `com.amazon.dummy.*`.
- A escolha de apps de streaming do próprio dono (não faz parte de nenhuma lista).

O Fire OS recusou estes como pacotes protegidos (`SecurityException: Cannot disable a protected package`):
`com.amazon.device.metrics`, `com.amazon.device.logmanager`, `com.fireos.usagestats.proxy`,
`com.amazon.ftvads.deeplinking`, `com.amazon.tv.launcher` e `com.amazon.firehomestarter`. O primeiro e o
quarto também são citados no cabeçalho da lista do NS-55F301NA25; os de logmanager e usagestats são novos
neste firmware.

Depois de reiniciar, `pm list packages -d` ficou idêntico à lista anterior (comparado com diff, nada foi
reativado), a tela inicial apareceu, a Netflix abriu, e o menu Inputs do launcher substituto ainda listava
HDMI 1 a 3, Composite e Live TV. Trocar para uma entrada HDMI por esse menu funcionou com o controle real (a
captura de tela de uma entrada HDMI sai vazia, então foi conferido a olho).

## Um launcher de terceiros no Fire OS 7 (experimental)

A lista do NS-55F301NA25 diz que o Fire OS não permite um launcher de terceiros. Isso bate com o que foi
visto: `pm disable-user com.amazon.tv.launcher` é recusado, `cmd package set-home-activity` mostra `Success`
e não muda nada, e `query-activities` ainda lista `com.amazon.tv.launcher/.ui.HomeActivity_vNext` com
prioridade 950 à frente de um launcher com prioridade 0.

Mesmo assim, um pequeno launcher foi feito funcionar por um **serviço de acessibilidade** que fica de olho na
janela `HomeActivity_vNext` original e inicia o substituto. O que foi medido:

- Depois de um `KEYCODE_HOME` injetado, o sistema inicia a tela Início original cerca de um segundo depois; o
  redirecionamento do serviço iniciou o substituto cerca de 0,3 s depois disso. O Fire OS bloqueia o início
  de activities por cerca de 5 s após um toque em Home, e o substituto só desenhou depois que esse bloqueio
  acabou. Com o controle real, o dono viu cerca de 2 s: a tela inicial antiga, depois a nova 1,5 s mais tarde.
- Um filtro de eventos de tecla (`flagRequestFilterKeyEvents`) não recebeu teclas injetadas, então não foi
  possível mostrar pelo shell a captura mais cedo da tecla Home. Também não foi confirmado com o controle real.
- Reinstalar o app, ou `am force-stop`, limpa `enabled_accessibility_services`; é preciso defini-lo de novo
  com `settings put secure enabled_accessibility_services <pkg>/<service>` e `accessibility_enabled 1`.
- É um serviço em segundo plano, então não pertence ao launcher do CleanYourTV. Trate como uma nota, não como
  um recurso.

### Configurações no Fire OS 7

A página original de Settings faz parte da `HomeActivity_vNext`, então um redirecionamento como o acima a
rebate: apertar um botão Settings no launcher substituto piscava e voltava. Páginas que são uma activity
própria em `com.amazon.tv.settings.v2` abriram normalmente:

| Abre | Não abre |
|---|---|
| `.tv.network.NetworkActivity`, `.tv.device.DeviceActivity` (Device & Software, com Developer options), `.tv.controllers_bluetooth_devices.ControllersAndBluetoothActivity`, `.tv.applications.ApplicationsActivity`, `android.settings.ACCESSIBILITY_SETTINGS`, `android.settings.WIFI_SETTINGS` | `.tv.display_sounds.DisplayAndSoundsActivity`, `.tv.preferences.PreferencesActivity`, `.tv.my_account.MyAccountActivity` (`Permission Denial ... requires com.amazon.tv.permission.LAUNCHER_SETTINGS`, uma permissão signature\|privileged); `android.settings.DISPLAY_SETTINGS` e `SOUND_SETTINGS` abrem um seletor |

Chegar às Configurações originais completas exige uma pausa no redirecionamento. **Mantenha o ADB ligado até
que um caminho para as Configurações tenha sido conferido com o controle real**, porque religar a depuração
ADB exige as Configurações (Device & Software, Developer options).

## Proteção de tela durante os testes

Depois de alguns minutos parado, a proteção de tela do Fire TV (um dream) cobre a tela, então uma captura
feita nessa hora mostra a proteção de tela e não o launcher. `KEYCODE_WAKEUP` traz a tela de volta.

## Fechando o ADB

`settings put global adb_enabled 0` seguido de uma reinicialização fez a porta 5555 responder
`Connection refused`. O shell não consegue apagar `/data/misc/adb/adb_keys`, então a autorização armazenada
permanece até que as Developer options (Opções do desenvolvedor) da própria TV a revoguem.

## Não verificado

Troca para TV ao vivo a partir do launcher substituto (capturas do sintonizador saem vazias), HDMI-CEC e
atualizações de firmware depois de a lista ser aplicada.
