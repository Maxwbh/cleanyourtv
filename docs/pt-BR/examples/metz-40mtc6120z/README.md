> Tradução para o português do Brasil de [examples/metz-40mtc6120z/README.md](../../../../examples/metz-40mtc6120z/README.md). Em caso de divergência, prevalece a página em inglês.

# METZ 40MTC6120Z (METZ 2K TV)

- **Modelo:** METZ 40MTC6120Z, 40" 1280x720 (`ro.product.model` lê `METZ 2K TV`, produto `Metz_EU`)
- **Placa:** Skyworth `shinagawa`, MediaTek, cerca de 900 MB de RAM. É a mesma placa da
  [VISIO 32"](../visio-32/README.md), em um build mais novo.
- **Sistema:** Android TV 11 (SDK 30), firmware `RTO9.250817.002`
- **ADB:** só ligar a Depuração USB abre o ADB pela rede na porta 5555. Não há menu de Depuração sem fio,
  então desligue a Depuração USB quando terminar.
- **Testado:** 2026-11-07, com o launcher de referência como Início e um reinício depois da última mudança.
  Nenhum dos 18 pacotes que quem é dono desativou voltou depois do reinício (o `debloat.txt` deixa quatro
  deles comentados).
- **Outros firmwares:** relatos da METZ 2K TV enviados pelo app de celular Clean Your TV mostram o mesmo
  build do Android 11 e também um build mais antigo do Android 9 (`PTM6.200722.178`, uma imagem `userdebug`
  com o launcher Leanback). Esta lista não foi testada no build do Android 9: rode `pm list packages` lá e
  comente o que aquele build não tem antes de aplicá-la.

## Notas

- **Home:** o launcher de referência instala e assume o Início com `launcher/build-and-install.sh`, que
  desativa `com.google.android.tvlauncher`. Somente esse launcher e `com.android.tv.settings` reivindicam
  HOME (`cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.HOME`).
  O `setupwraith` não o reivindica neste build, mas era dono da rede Wi-Fi salva na primeira configuração,
  então deixe-o ativado. A tomada do Início funciona com ele ligado:
  `dumpsys activity activities | grep mFocusedApp` mostrou `com.gathin.tvhome` depois de toques em Home e
  depois de um reinício.
- **Ao ligar:** o firmware sempre abre a TV ao vivo (`com.mediatek.wwtv.tvcenter`) depois de um boot a frio.
  O `TvSettingsPlus` tem uma entrada "Power on behavior" (comportamento ao ligar), mas o URI de slice dele
  (`power_boot_resume_slice_uri`) está vazio neste build, então não há configuração de firmware para mudar.
  Um toque curto no botão de energia do controle só põe o aparelho em espera
  (`SHORT_PRESS_POWER_GO_TO_SLEEP`), e despertá-lo traz de volta o que estava na tela, inclusive o launcher.
  Um toque longo abre o menu de energia com desligamento de verdade.
- **Botões do controle:** Input abre o painel de entradas do próprio `tvcenter`, e Netflix abre a Netflix,
  ambos sem os assistentes do launcher. O botão YouTube envia `KEYCODE_TV_INPUT_COMPOSITE_1` (247),
  scancode 506. O HotKeyDispatcher do `com.mediatek.tv.service` o captura e inicia `com.google.android.youtube.tv`
  pelo nome do pacote, então com o YouTube desativado o botão não faz nada. `scan:506:<package>` em
  `app_keys` (`launcher/app/src/main/res/values/config.xml`) com `HOME_KEY_SERVICE=1` o remapeou para outro
  app, confirmado com o controle real.
- **Assistentes de teclas custam a repetição do volume:** com o `HomeKeyService` vinculado, um Volume +
  mantido pressionado andava um passo por toque. `consume_volume_keys` não trouxe a rampa de volta, o mesmo
  resultado do TCL G08 em `docs/devices/tcl-55p71b-g09-key-repeat.md`. Então `power_on_home` e o remapeamento
  do YouTube têm como preço a rampa de volume. Quem é dono manteve os assistentes desligados.
- **Capturas de tela:** `tools/tv.py --screenshot` funcionou neste firmware. TV ao vivo e HDMI voltam vazias,
  como de costume.
- **MetzFirewall (`com.heyzqt.wifimonitor`, mantido):** uma desmontagem de `/system/app/MetzFirewall` mostra
  uma barreira de consentimento do GDPR.
  - No boot, ela só age na primeira abertura ou se o aviso foi recusado (`settings global
    privacy_status` = 0).
  - Ela verifica a internet com um ping ICMP para cada um dos servidores de horário públicos do NIST e da
    Universidade de Erlangen, depois mostra o diálogo "Data Privacy Information" (Informações de privacidade
    de dados) da Metz.
  - Aceitar chama `INetworkManagementService.setFirewallEnabled(false)`. Recusar chama
    `setFirewallEnabled(true)`, o que corta a rede.
  - Sem HTTP, sem envio, sem identificadores. Com o aviso aceito, ela não roda.
- **Fábrica:** `com.coocaa.factory` vem neste aparelho. Deixe-o em paz e nunca o abra.
- **Memória:** a memória disponível foi de cerca de 289 MB para 365 MB depois da lista e da troca do
  launcher. O launcher original usava cerca de 108 MB e o Assistente (`katniss`) cerca de 74 MB.
