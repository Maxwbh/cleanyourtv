> Tradução para o português do Brasil de [examples/skyworth-swtv-22ae-fhd/README.md](../../../../examples/skyworth-swtv-22ae-fhd/README.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth SWTV-22AE-FHD (umeda)

Configuração testada para este modelo Skyworth com Google TV.

## Informações do aparelho
- **Modelo:** SWTV-22AE-FHD
- **Codinome:** umeda
- **Fabricante:** Skyworth
- **SoC/Plataforma:** MediaTek
- **SO:** Google TV / Android TV 11 (SDK 30)
- **Firmware:** RTM7.230903.136
- **ADB de rede:** porta 5555

Estas informações são de uma **segunda unidade** deste modelo: a lista desta pasta (`debloat.txt`) foi
escrita no Android 14 (SDK 34), firmware `UKNV.260211.001`, e esta unidade com Android 11 aplicou a mesma
lista. Uma entrada que este build não traz aparece igual a uma que ele traz, então rode `pm list packages` e
comente o que seu aparelho não tem antes de aplicá-la.

## Terceira unidade: vendida como Spanio (2K NSTV)
Mesmo firmware (`UKNV.260211.001`, Android 14) e `ro.product.odm.model` `SWTV-22AE-FHD`; `ro.product.model` informa
`2K NSTV` e a string de marca é a do próprio fabricante. Testado em 2026-10-31, uma longa sessão, com um reinício depois da
última mudança; ainda não por vários dias. Tudo em `debloat.txt` foi aplicado, exceto três linhas, veja abaixo.

- **Botão de app do controle:** com `com.smartdevice.dailyshortcut`, `com.smartdevice.dailymanage` e
  `com.smartdevice.myapp` desativados, o botão não fazia nada. O kernel o registra como `KEY_EDIT`, o
  `SkwGlobalKeyReceiver` da Skyworth o recebe, e o proprietário reativou os três; o botão então abriu o painel da Skyworth.
  Esses três estão comentados na lista por esse motivo.
- **Botão de engrenagem do controle:** ele envia o `KEYCODE_NOTIFICATION` (83) do Android, que só o launcher original do Google TV
  atendia. Com o launcher original desativado, ele não fazia nada. O `HomeKeyService` do launcher com
  `settings_key_keycodes` definido como `[83]` abria Settings, mas qualquer serviço vinculado que filtre teclas fazia a tecla de volume
  mantida pressionada avançar um passo por toque (também com o assistente no próprio processo e com `consume_volume_keys`). O proprietário manteve
  o volume suave e deixou o botão de engrenagem sem mapeamento.
- **Transmissão:** não testada de novo depois que o setupwraith foi desativado.
- **DNS privado** (`dns.adguard-dns.com`) funcionou: o YouTube continuou carregando.

## Launcher original
- **Launcher:** `com.google.android.apps.tv.launcherx` (`.home.HomeActivity`)
- Ao restaurar, passe-o para `tools/restore.sh` como segundo argumento; ao compilar/instalar, passe `STOCK_LAUNCHER=com.google.android.apps.tv.launcherx` para `launcher/build-and-install.sh`.

## TV ao vivo
- **App/pacote de TV ao vivo:** `com.mediatek.wwtv.tvcenter`  
  Defina-o como `live_tv_package` e oculte-o no config.xml do launcher, se quiser.

## Notas sobre o debloat
- **Mantenha estes (a TV precisa deles):**
  - `com.smartdevice.global.service` – trata SkwGlobalKeyReceiver, OneKeyMenuDialog, teclas do controle
  - `com.skyworth.backligthadjust` – controle da retroiluminação
  - `com.smartdevice.bleconnectservice` – pareamento do controle Bluetooth SkyAutoPair
  - `com.mediatek.*` – TV ao vivo, sintonizadores, serviços de reprodutor de vídeo
  - `com.google.android.katniss` – Google Assistente (mantido por escolha do usuário)
  - `com.google.android.apps.mediashell` – Chromecast integrado (mantido por escolha do usuário)
  - `com.google.android.inputmethod.latin` – teclado na tela Gboard
- **Assistente de configuração:** `com.google.android.tungsten.setupwraith` está desativado na lista fornecida. Desativá-lo libera o Início no Google TV, mas pode quebrar o Chromecast integrado/transmissão em alguns casos. Se você precisa de transmissão, reative-o. Além disso, se o seu Wi-Fi pertencia ao setupwraith, talvez você precise esquecer a rede e conectar de novo antes.
- **Fábrica/demo/teste:** `com.coocaa.demonow.lightining`, `fusion.android.tv.demo`, `com.smartdevice.factory`, `mediatek.factorymenu.ui` desativados.

## Aplicar / Restaurar
A partir da raiz do repositório (no mesmo Wi-Fi da TV):

```bash
# Probe/verify
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --probe

# Apply debloat (backs up to ~/.cleanyourtv/)
TV_HOST=<tv ip> tools/disable.sh examples/skyworth-swtv-22ae-fhd/debloat.txt

# Restore to original (uses backup + stock launcher)
TV_HOST=<tv ip> tools/restore.sh examples/skyworth-swtv-22ae-fhd/debloat.txt com.google.android.apps.tv.launcherx

# Build/install CleanYourTV launcher and set as Home
STOCK_LAUNCHER=com.google.android.apps.tv.launcherx TV_HOST=<tv ip> launcher/build-and-install.sh
```

## Verificado
- Debloat aplicado sem problemas
- Launcher CleanYourTV (`com.gathin.tvhome`) instalado e definido como HOME padrão
- `com.google.android.apps.tv.launcherx` original desativado

## Unidades SWTV-22SA-FHD adicionais (28 de outubro de 2026)

Relato de proprietário: [#2726](https://github.com/Gathin23/cleanyourtv/issues/2726).

O modelo parecido **SWTV-22SA-FHD** também informa `umeda` e produto `SW7_B`.
Duas unidades separadas foram inspecionadas durante a configuração; não foi um teste de atualização do
Android 11 para o 14, e os builds delas não substituem as informações do SWTV-22AE-FHD acima.

| Modelo informado | Android / SDK | Build do firmware |
| --- | --- | --- |
| SWTV-22SA-FHD | 11 / 30 | `RTM6.230109.128` |
| SWTV-22SA-FHD | 14 / 34 | `UKNV.260211.001` |

Nessas unidades, `cmd package set-home-activity` informou sucesso enquanto o resolvedor de Home
continuava selecionando `com.google.android.apps.tv.launcherx/.home.HomeActivity`.
Não use só essa mensagem de sucesso como prova de que a passagem do Início foi concluída.
Na unidade com Android 14, a consulta de Home listava o launcherx com prioridade 2 e
`com.google.android.tungsten.setupwraith/.RecoveryActivity` com prioridade 1.

Apenas um subconjunto dos pacotes opcionais de telemetria/demo foi desativado, em pequenos
lotes. Na unidade com Android 14, a verificação pós-reinício encontrou recordactivation,
recommendation, o feedback do Google, as duas demos de loja e o customizador do launcher
ainda desativados; o recommendation já tinha sido desativado antes da sessão.
A lista completa desta pasta, as entradas de fábrica/teste e o caminho de remoção do
setupwraith **não** foram validados nessas unidades. Esta nota apenas acrescenta observações; ela
não amplia a lista de pacotes testada nem muda os padrões dela.
