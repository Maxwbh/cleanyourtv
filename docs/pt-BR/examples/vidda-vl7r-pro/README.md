> Tradução para o português do Brasil de [examples/vidda-vl7r-pro/README.md](../../../../examples/vidda-vl7r-pro/README.md). Em caso de divergência, prevalece a página em inglês.

# Vidda VL7R-PRO: ADB, motor óptico do projetor e transferência da tela Início em um aparelho MT9655

O [debloat.txt](../../../../examples/vidda-vl7r-pro/debloat.txt) ao lado deste arquivo é a lista de pacotes testada; o contexto técnico
aprofundado do firmware está documentado em [`docs/devices/vidda-vl7r-pro.md`](../../devices/vidda-vl7r-pro.md).
O que está aqui cobre o que você precisa saber antes e depois de aplicá-la.

## Modelo

| Item | Valor |
|---|---|
| Modelo de varejo | Projetor a laser Vidda VL7R-PRO 4K, China |
| Modelo Android / plataforma | `VIDAA_TV` / MediaTek `MT9655` (plataforma `mt5877`, hardware `mt9952`) |
| Placa | `LASER_MICRO_3DTOF` |
| Android | 14 / API 34 |
| Display ID da build | `UQ1A.240105.004.A1 release-keys` |
| Incremental | `07.02.70.202512281739` |
| Patch de segurança | `2024-08-05` |
| RAM | 3,7 GB (`MemTotal: 3890148 kB`) |
| Resolução da interface | 1080p (1920x1080), densidade 320 dpi |

`ro.product.model` é `VIDAA_TV` nesta plataforma. O identificador do modelo só sobrevive em
`ro.build.description` (`LASER_MICRO_3DTOF-user ...`), então confira o ID da build antes de aplicar a lista.

## ADB

A chave de depuração USB abre diretamente a **porta TCP 5555**. Como `ro.adb.secure=0`, o projetor
nunca mostra "Allow USB debugging?" na tela: qualquer computador na rede local ganha acesso imediato ao shell
sem autenticação RSA.

Quando o debloat terminar, desligue a depuração USB nas Configurações e verifique que a porta está fechada:
```bash
tools/adb-closed.py <projector ip>
```

## ⚠ Motor óptico do projetor: NÃO desative `com.hisense.screen`

**Esta é a diferença mais crítica de todas entre as TVs Hisense e os projetores a laser Vidda.**

Em TVs Hisense (por exemplo, `hisense-85e7q`), `com.hisense.screen` é muitas vezes desativado como parte do debloat
de casting.
**Em projetores a laser Vidda, `com.hisense.screen` (`/system_ext/app/Screen/Screen.apk`) abriga o subsistema
físico de motor óptico e calibração de lente:**

- `ElectricFocusingActivity` (电动对焦 / foco manual elétrico)
- `CalibrationFocusActivity` (自动对焦校准 / calibração de autofoco)
- `KeystoneActivity` (梯形校正 / correção de trapézio)
- `AutomaticEntryActivity` (自动入幕 / ajuste automático à tela)
- `LenPositionActivity` / `LenZoomActivity` (镜头位移与变焦 / zoom e deslocamento da lente)
- `ProjectorSensorService` (sensor de distância ToF, proteção ocular antiofuscamento e detecção de movimento por
  giroscópio)

Se `com.hisense.screen` for desativado, **o botão físico de foco do controle para de responder, o autofoco na
inicialização falha e a correção de trapézio deixa de funcionar.** Se algum dia o seu projetor não conseguir focar
depois do debloat, restaure-o imediatamente com:
```bash
adb shell pm enable --user 0 com.hisense.screen
```

### Nota sobre `com.android.camera2` e o autofoco ToF
Não confunda a API do framework Android `android.hardware.camera2` (as classes Java de framework do sistema
dentro de `framework.jar`, usadas por `com.hisense.screen` e pelo `cameraserver` para acessar o sensor ToF) com o
pacote `com.android.camera2` (`/product/app/Camera2/Camera2.apk`).
`com.android.camera2` é apenas a interface do app de câmera AOSP puro (para tirar fotos/vídeos) e contém 0
serviços exportados ou drivers em segundo plano. Neste firmware, o serviço do fabricante
(`com.jamdeo.tv.service`) já desativa `com.android.camera2` de fábrica (`enabled=2`). O autofoco e o
sensoriamento de profundidade ToF não dependem de `com.android.camera2`.

## A transferência da Home

Três coisas governam a substituição do launcher neste firmware MT9655 com Android 14:

1. **`persist.vt.use_home_pkg` precisa ser configurado:**
   ```bash
   adb shell setprop persist.vt.use_home_pkg app.orchard.tv
   ```
2. **Resolução por prioridade do manifesto:** O launcher JuUI original `com.jamdeo.tv.vod` declara `priority=50`.
   Um launcher substituto (por exemplo, Aerial `app.orchard.tv`) declara `0`. As activities de segunda tela de
   reserva do JuUI (`com.keylab.speech.view.vidaa` e `com.hisense.widget.pro`) declaram `-150`.
   Desativar `com.jamdeo.tv.vod` garante que o launcher substituto vença toda resolução de Home.
3. **Caminho de recuperação preservado:** `com.hisense.widget.pro` continua ativado nesta lista (`priority=-150`).
   Se o launcher de terceiros for desinstalado ou travar, o sistema cai de forma suave na segunda tela em vez de
   entrar em bootloop.

## Modo de fábrica M (Design) contra modo U (User): atualizações OTA

Entrando no menu de fábrica (Settings → Sound → Balance → digite `1969` no controle):
- **Modo M (modo Design):** As configurações AOSP nativas do Android (`com.android.settings`) ficam visíveis e o
  ADB permanece conectado de forma persistente. **Porém, o modo M bloqueia por completo as atualizações de firmware
  OTA.**
- **Modo U (modo User):** Modo padrão de fábrica para venda. As atualizações de firmware OTA funcionam
  normalmente. As configurações AOSP ficam congeladas (`enabled=2`).
- **Recomendação:** Mantenha o projetor no **modo U** para o uso diário, para receber patches de segurança e
  atualizações de firmware. Aerial TV e Key Mapper funcionam de forma totalmente estável no modo U.

## Remapeamento do botão de voz do controle (modo U)

O botão de voz do controle físico emite o scancode Linux 166 (`HISENSE_VOICE_NANOSIC`), mapeado para o
`KEYCODE 4381` do Android. Por padrão, apertá-lo aciona o assistente de voz do JuUI.

Para reaproveitar a tecla de voz como um launcher ou atalho personalizado usando o **Key Mapper**:
1. Desative os 6 pacotes de bloat de voz: `com.keylab.speech.core.vidaa`, `com.keylab.speech.view.vidaa`,
   `com.hispeech.ai.area`, `com.intelligent.speech`, `com.hisense.msvoicetome`, `com.vt.mic.service`.
2. Mantenha `com.hisense.vidaaassistant` ativado (necessário para as permissões de instalação de APK).
3. Coloque o Key Mapper na lista de exceções da otimização de bateria e conceda operações em segundo plano:
   ```bash
   adb shell dumpsys deviceidle whitelist +io.github.sds100.keymapper
   adb shell cmd appops set io.github.sds100.keymapper RUN_IN_BACKGROUND allow
   adb shell cmd appops set io.github.sds100.keymapper SYSTEM_ALERT_WINDOW allow
   ```
4. Agora o Key Mapper vai interceptar o keycode 4381 sem nenhuma interferência da interface de voz do sistema.

## Validação

Verificado em **2026-11-17** no Vidda VL7R-PRO (Android 14, MT9655) com o Aerial TV 1.99:

| Recurso | Resultado |
|---|---|
| Inicialização a frio direto no Aerial TV | Funcionando |
| Tecla Início do controle físico volta ao Aerial | Funcionando |
| Tecla Focus do controle físico e foco elétrico manual | Funcionando (com `com.hisense.screen`) |
| Calibração de autofoco ao mover o aparelho | Funcionando |
| Correção de trapézio automática e manual | Funcionando |
| Botão de voz do controle remapeado via Key Mapper | Funcionando (keycode 4381 interceptado sem problemas) |
| Troca de fonte de sinal HDMI (painel Inputs) | Funcionando (com `com.hisense.tv.tiletransition`) |
| Teclado virtual (método de entrada Sogou TV) | Funcionando (`com.sohu.inputmethod.sogou.tv`) |
| Sideload por ADB e instalador de pacotes | Funcionando (`com.hisense.vidaaassistant`) |
| Wi-Fi, Ethernet e pareamento Bluetooth do controle | Funcionando |
