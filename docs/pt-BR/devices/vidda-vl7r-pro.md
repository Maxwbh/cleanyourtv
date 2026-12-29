> Tradução para o português do Brasil de [docs/devices/vidda-vl7r-pro.md](../../devices/vidda-vl7r-pro.md). Em caso de divergência, prevalece a página em inglês.

# Vidda VL7R-PRO (China, Android 14 no MT9655): subsistema óptico do projetor e resolução da Home

Relato de dono sobre um projetor a laser tricolor 4K Vidda VL7R-PRO do mercado chinês. A lista de pacotes testada
está em [`examples/vidda-vl7r-pro/debloat.txt`](../../../examples/vidda-vl7r-pro/debloat.txt); o que está aqui
é a arquitetura do firmware, os mecanismos do motor óptico específicos de projetores a laser e como a passagem da
Home e o remapeamento de teclas do controle funcionam nesta plataforma MT9655.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Vidda VL7R-PRO (projetor a laser 4K) |
| Fabricante / marca | `Hisense` / `Vidda` |
| `ro.product.model` / `.name` / `.device` | `VIDAA_TV` / `VIDAA_TV` / `MT9655` |
| Placa / plataforma | `LASER_MICRO_3DTOF` / `mt5877` |
| SoC de hardware | `mt9952` (MediaTek MT9655) |
| Android / API | `14` / `34` |
| ID de exibição do build | `UQ1A.240105.004.A1 release-keys` |
| Fingerprint do build | `Hisense/VIDAA_TV/MT9655:14/UQ1A.240105.004.A1/07.02.70.202512281739:user/release-keys` |
| Descrição do build | `LASER_MICRO_3DTOF-user 14 UQ1A.240105.004.A1 07.02.70.202512281739 release-keys` |
| Patch de segurança | `2024-08-05` |
| ABI | `arm64-v8a` |
| RAM | 3.7 GB (`MemTotal: 3890148 kB`) |
| `ro.adb.secure` | `0` |
| `service.adb.tcp.port` | `5555` |
| Total de pacotes instalados | 137 |
| Desativados após o debloat | 52 |

Como na família de TVs Hisense MT9655, o `ro.product.model` informa apenas o genérico `VIDAA_TV`. A identidade
do projetor a laser fica registrada em `ro.build.description` (`LASER_MICRO_3DTOF-user ...`).

## Acesso ADB pela rede

Ligar a chave de Depuração USB nas Developer Options ativa ao mesmo tempo o **ADB por rede na porta 5555**.
Como `ro.adb.secure=0`, o sistema omite a caixa de diálogo de autorização RSA: qualquer máquina na rede local
obtém acesso imediato ao shell sem root (`uid=2000`).

Garanta que a Depuração USB esteja desligada quando as modificações terminarem e verifique usando `tools/adb-closed.py <projector ip>`.

## O motor óptico do projetor: `com.hisense.screen`

Em TVs de tela plana, listas de pacotes frequentemente desativam `com.hisense.screen` presumindo que ele
apenas hospeda auxiliares de transmissão (casting) do fabricante. **Nos projetores a laser Vidda, este pacote é o motor óptico físico.**

Localizado em `/system_ext/app/Screen/Screen.apk`, o `com.hisense.screen` reúne:

- **`ElectricFocusingActivity`:** interface de foco manual elétrico, comandada por teclas do controle.
- **`CalibrationFocusActivity`:** gerador de padrões de autofoco de alta precisão e loop de calibração ToF.
- **`KeystoneActivity`:** correção de trapézio de 4 pontos, 8 pontos manual e automática assistida por câmera.
- **`AutomaticEntryActivity`:** detecção de bordas da tela e desvio motorizado de obstáculos.
- **`LenPositionActivity` & `LenZoomActivity`:** drivers de zoom óptico motorizado e deslocamento de lente.
- **`ProjectorSensorService`:** monitoramento em segundo plano dos sensores de distância ToF, detecção antiofuscamento
  de corpo humano (reduz o brilho do laser quando alguém passa na frente da lente) e detecção de movimento por giroscópio.

### Falha observada se desativado
Desativar `com.hisense.screen` corta o IPC com o daemon do motor óptico:
- A tecla física de foco no controle remoto para de responder completamente.
- O autofoco ao ligar falha silenciosamente.
- A calibração de trapézio não pode ser aberta.

**Regra:** `com.hisense.screen` PRECISA permanecer ativo em todas as configurações de projetores Vidda/Hisense.

### `android.hardware.camera2` do framework vs o app `com.android.camera2`
Um equívoco comum é achar que o pacote `com.android.camera2` é necessário para o sensor ToF.
A inspeção de `/product/app/Camera2/Camera2.apk` mostra que ele é estritamente o app de interface de câmera do AOSP
puro, expondo só `CameraActivity` e `VideoCamera`, com **zero serviços em segundo plano e zero interfaces AIDL**.
Na verdade, o serviço de sistema do fabricante (`com.jamdeo.tv.service`) desativa `com.android.camera2` no boot
(`enabled=2`).
O sensor ToF real e o pipeline de processamento de autofoco rodam inteiramente por meio de:
1. HALs de hardware da MediaTek e da Hisense (`vendor.mediatek.camera.provider-V1-external-service`,
   `vendor.hisense.hardware.cameracontrol@1.0-service`)
2. Daemon `cameraserver` nativo do Android
3. Classes do framework do sistema Android (`android.hardware.camera2.*` em `framework.jar`)
4. Controlador óptico do sistema (`com.hisense.screen`)

`com.android.camera2` não tem nenhum papel no autofoco do projetor nem na telemetria dos sensores.

## Mecânica da passagem da Home

Quatro atividades candidatas se registram para `android.intent.action.MAIN` + `android.intent.category.HOME`:

| Pacote | Atividade | Prioridade no manifesto |
|---|---|---|
| `com.jamdeo.tv.vod` (launcher JuUI original) | `com.ju.main.launcher.LauncherActivity` | `50` |
| Launcher de terceiros (Aerial TV `app.orchard.tv`) | `app.orchard.tv/.MainActivity` | `0` |
| `com.keylab.speech.view.vidaa` (segunda tela JuUI) | `com.ju.secondscreen.HomeActivity` | `-150` |
| `com.hisense.widget.pro` (Card Home) | `com.ju.secondscreen.HomeActivity` | `-150` |
| `com.android.settings` (fallback AOSP) | `.FallbackHome` | `-1000` |

### Tomada de controle em duas etapas
1. Defina a propriedade persistente do fabricante:
   ```bash
   adb shell setprop persist.vt.use_home_pkg app.orchard.tv
   ```
2. Desative o launcher original:
   ```bash
   adb shell pm disable-user --user 0 com.jamdeo.tv.vod
   ```
Com `com.jamdeo.tv.vod` desativado, o Aerial TV (`priority=0`) passa a ser a atividade ativada de maior
prioridade, vencendo toda resolução de Home no boot a frio e ao pressionar o botão do controle.
`com.hisense.widget.pro` (`priority=-150`) continua ativado como fallback de segurança.

## Modo de fábrica M vs Modo U: a restrição de OTA

O menu de engenharia de fábrica pode ser acessado por:
`Settings → Sound → Balance → enter 1969 on remote` (digite 1969 no controle)

- **Modo de fábrica M (Design):**
  - Expõe o `com.android.settings` puro do AOSP.
  - Mantém o daemon do ADB escutando continuamente.
  - **Desvantagem fatal:** o Modo M suprime e rejeita todos os broadcasts de atualização de firmware Over-The-Air (OTA).
- **Modo de usuário U (Produção):**
  - As atualizações de firmware OTA funcionam normalmente.
  - O settings do AOSP é protegido e desativado por política do sistema (`enabled=2`).
  - Os recursos nativos de configuração continuam acessíveis pela interface de configurações JuUI do fabricante (`com.hisense.tv.globalui`).

**Recomendação:** mantenha o projetor no **Modo U**. Todas as trocas de launcher, mapeamentos de teclas e
ajustes de debloat funcionam de forma confiável sem exigir o Modo M.

## Remapeamento de tecla do controle: tecla de voz (scancode 166 / keycode 4381)

O controle remoto físico se conecta por Bluetooth. O botão de voz envia o scancode Linux 166
(`HISENSE_VOICE_NANOSIC`), reconhecido pelo Android como `KEYCODE 4381`.

No firmware original, pressionar este botão aciona a interface do assistente de voz JuUI (`com.keylab.speech.view.vidaa`).
Para remapear o keycode 4381 de forma limpa usando o **Key Mapper**:
1. Desative os 6 pacotes do assistente de voz do fabricante:
   - `com.keylab.speech.core.vidaa`
   - `com.keylab.speech.view.vidaa`
   - `com.hispeech.ai.area`
   - `com.intelligent.speech`
   - `com.hisense.msvoicetome`
   - `com.vt.mic.service`
2. Mantenha `com.hisense.vidaaassistant` ativado (necessário para as permissões de instalação de APK e o gerenciamento de pacotes).
3. Conceda ao Key Mapper as permissões necessárias no Modo U:
   ```bash
   adb shell dumpsys deviceidle whitelist +io.github.sds100.keymapper
   adb shell cmd appops set io.github.sds100.keymapper RUN_IN_BACKGROUND allow
   adb shell cmd appops set io.github.sds100.keymapper SYSTEM_ALERT_WINDOW allow
   ```
O Key Mapper agora pode vincular o keycode 4381 a qualquer aplicativo ou atalho sem popups do assistente de voz.

## Pacotes indispensáveis

- `com.hisense.screen`: motor de foco do projetor, calibração de autofoco e correção de trapézio.
- `com.hisense.vidaaassistant`: instalador de pacotes por sideload e verificador de permissões.
- `com.sohu.inputmethod.sogou.tv`: o único teclado na tela incluído na imagem do sistema.
- `com.hisense.tv.tiletransition`: hospeda o `TileAnimationService`, ao qual o painel Inputs do fabricante se vincula
  ao trocar de porta HDMI. Desativá-lo deixa a troca de HDMI inerte.
- `com.jamdeo.updateservice` & `com.hisense.usbupgrade`: mecanismos de atualização do sistema (funcionais no Modo U).
