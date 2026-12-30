> Tradução para o português do Brasil de [docs/devices/lyncast-x3aq-allwinner-h726.md](../../devices/lyncast-x3aq-allwinner-h726.md). Em caso de divergência, prevalece a página em inglês.

# LYNCAST X3AQ / Allwinner H726 (LuminaOS), Android 14

Especificação de hardware, comportamento do ADB do fabricante e notas de debloat do projetor **LYNCAST X3AQ**.

| Campo | Valor observado |
|---|---|
| Modelo comercial | LYNCAST X3AQ Android TV Projector |
| SoC / Placa | Allwinner H726 (`sun50iw15p1`), a placa informa `model: h726-2` / `H726 Focus` |
| Modelo informado | `product: rk3562_projector`, `device: rk3562_projector` |
| Fingerprint | `google/redfin/redfin:13/TQ2A.230305.008.F1/7679548:user/release-keys__2025-10-05` (falsificado como Pixel 5 Android 13, mas na verdade Android 14 / API 34) |
| Android / API | Android 14 / API 34 (`ro.build.version.sdk=34`) |
| Kernel | `5.15.167-g3b33e70e1aa6-dirty #249 SMP PREEMPT armv7l Toybox` |
| SELinux | `Permissive` (`ro.boot.selinux=permissive`) |
| Home original | `com.htc.luminaos` (`.activity.MainActivity`) |
| Autofoco / Correção trapezoidal | `com.hysd.vafocus` (ChuangFei Vision / stepper de câmera `tpjz_allwinner`) + `com.htc.luminaos` |
| Entradas de vídeo | `com.softwinner.awsource`, `com.softwinner.vis` (VideoInputService) |
| API web de controle remoto | `com.htc.btremote.receiver` (API REST "Lumina Go" escutando na porta `8899`) |

---

## Comportamento do ADB do fabricante

No firmware original de fábrica, o fabricante restringe ativamente a depuração ADB por meio de hooks personalizados no `SettingsProvider.apk`:
- Ativar a **Depuração USB** nas Opções do desenvolvedor, no modo de desenvolvedor do LuminaOS ou no menu de fábrica Softwinner (`*#*#3646633#*#*` / `AwTvFactoryMenu`) volta imediatamente para **Desativado / Off** em menos de 1 segundo.
- A descompilação do `SettingsProvider.apk` revela uma lógica que força `adb_enabled = 0`, `adb_wifi_enabled = 0` e `development_settings_enabled = 0` sempre que `!Build.IS_DEBUGGABLE`.
- Como `adb_enabled` continua `0`, o `AdbDebuggingManager` no `system_server` fica inativo. Ele nunca mostra na tela a caixa de diálogo de confirmação da chave, deixando as conexões ADB de rede recebidas permanentemente `unauthorized`.

Contornar essa restrição do fabricante exige obter um shell privilegiado inicial ou provisionamento externo de chave, o que está fora do escopo do CleanYourTV como um debloater reversível e sem root.

Para ambientes em que uma conexão ADB autorizada já está estabelecida, as seções abaixo documentam a configuração verificada do launcher (tela inicial) e a lista segura de pacotes.

---

## Assumindo a tela Início com o launcher CleanYourTV

1. **Compilação**: o CleanYourTV (`com.gathin.tvhome`) compila sem problemas para a API 34.
2. **Instalação**:
   ```bash
   adb push app-release.apk /sdcard/cleanyourtv.apk
   adb shell pm install -r /sdcard/cleanyourtv.apk
   adb shell rm -f /sdcard/cleanyourtv.apk
   ```
3. **Definir a tela Início padrão**:
   ```bash
   adb shell cmd package set-home-activity com.gathin.tvhome/.MainActivity
   ```
4. **NÃO DESATIVE `com.htc.luminaos` COMPLETAMENTE**:
   Diferente dos aparelhos Android TV comuns, em que o launcher original pode ser desativado com segurança, o `com.htc.luminaos` também hospeda os receivers de ajuste da correção trapezoidal do projetor (`com.htc.intent.action.OPEN_MANUAL_KEYSTONE`), os modos de orientação da projeção e os vínculos do controle remoto Bluetooth. 
   Deixar o `com.htc.luminaos` ativado enquanto `set-home-activity` aponta para `com.gathin.tvhome` funciona de forma confiável ao longo das reinicializações sem perder os controles do projetor.

---

## Lista de debloat

Veja [`examples/lyncast-x3aq/debloat.txt`](../../../examples/lyncast-x3aq/debloat.txt). Testada em uma unidade de varejo, conferida após reinicialização.

### Seguros para desativar (`pm disable-user --user 0`)
- `com.android.ytb` (assistente de acessibilidade do YouTube)
- `com.android.nfx` (assistente de acessibilidade da Netflix)
- `com.android.music` (player de música original do AOSP)
- `com.softwinner.TvdVideo` (player de vídeo original do AOSP)
- `com.softwinner.awlogsettings` (interface de logs do fabricante)
- `com.htc.hyk_test` (app de teste de fábrica)
- `com.htc.screensaver` (proteção de tela do fabricante)
- `com.hotack.screensaversdk` (SDK de proteção de tela do fabricante)
- `com.android.bips` (serviço de impressão integrado)
- `com.android.companiondevicemanager` (gerenciador de dispositivos complementares)
- `com.android.dreams.basic` (proteção de tela do AOSP)
- `com.android.traceur` (rastreamento do sistema)
- `com.android.htmlviewer` (visualizador de HTML)

### Desativados por escolha (comentados em `debloat.txt`)
- `com.toofifi.lineserver` (servidor de transmissão)
- `com.mphotool.usbcastserver` (servidor de espelhamento USB)
- `com.google.android.youtube.tv` (YouTube TV original)
- `com.google.android.katniss` (Google Assistente / pesquisa por voz)

### Essenciais: mantenha ativados
- `com.hysd.vafocus` (câmera de autofoco e motores de passo)
- `com.htc.luminaos` (correção trapezoidal, configurações, vínculos do controle)
- `com.softwinner.awsource` (seletor de entradas HDMI / AV)
- `com.softwinner.vis` (Video Input Service)
- `com.softwinner.miracastReceiver` (espelhamento de tela Miracast)
- `com.htc.btremote.receiver` (receptor do controle e API web Lumina Go)
- `com.softwinner.update` (serviço de atualização OTA)

---

## Lojas de apps e navegação pelo controle
- **F-Droid oficial**: interface só para toque. Não lida bem com a navegação Leanback pelo D-pad.
- **Droid-ify (`com.looker.droidify`)**: totalmente compatível com os controles D-pad do Android TV; o design Material You funciona bem em 1080p.
- **Google Play Store**: a Play Store integrada continua 100% operacional após o debloat.
