> Tradução para o português do Brasil de [docs/devices/vu-smarttv-4k-ffm-remote-keys.md](../../devices/vu-smarttv-4k-ffm-remote-keys.md). Em caso de divergência, prevalece a página em inglês.

# VU SmartTV 4K FFM (MediaTek songshan, Android 11): botões de atalho do controle sem o launcherx e sobrevivendo à espera

Um relato de um proprietário de 2026-11-07, com capturas físicas das teclas do controle em uma VU SmartTV
4K FFM (modelo comercial vendido na Índia, controle VU Bluetooth/IR oficial). Ela pertence à mesma família
MediaTek `songshan` (m7632) que
[`examples/hisense-smarttv-4k-ffm-android11`](../../../examples/hisense-smarttv-4k-ffm-android11/debloat.txt),
onde a quinta unidade relatou que os botões YouTube, Prime Video e Disney+ pararam de funcionar depois de
desativar o `launcherx`.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Marca | `VU` |
| Modelo Android | `SmartTV 4K FFM` |
| Dispositivo / Placa | `songshan` / MediaTek `m7632` (`songshan_emH_FFM`) |
| Android / API | `11` / `30` |
| Build do firmware | `RTT2.220118.001` |
| Controle | VU Smart Remote (`SmartRC Keypad` / `SmartRC Consumer Control`, `MStar Smart TV IR Receiver`) |

O launcher (tela inicial) é o CleanYourTV como Início padrão. O `launcherx` está desativado, e os apps de
streaming originais (Netflix, YouTube, Prime Video, Disney+ Hotstar) continuam ativados.

## O problema

Com o `launcherx` desativado:

- A **Netflix** continua funcionando: o firmware trata a tecla Netflix
  (`com.mstar.netflixobserver.NetflixKeyReceiver`), então ela abre independentemente do launcher original.
- **YouTube, Prime Video e Disney+ Hotstar** não fazem nada: no Google TV, o `launcherx` original
  interceptava esses botões por meio de
  `com.google.android.apps.tv.launcherx.globalbutton.GlobalButtonLaunch_Receiver`. Depois que o
  `launcherx` é desativado, o broadcast não tem destinatário e os toques nos botões se perdem em silêncio.

## Códigos dos botões neste controle

Capturados via `logcat` (`WindowManager: interceptKeyTq keycode=... scancode=...`) e `getevent -lt`
enquanto se apertava cada botão no controle físico:

| Botão | KeyCode | ScanCode | Tecla Linux | HID Usage | Pacote de destino |
|---|---|---|---|---|---|
| Netflix | `KEYCODE_STEM_1` (265) | 242 | `KEY_STEM_1` | | `com.netflix.ninja` (tratado pelo firmware) |
| YouTube | 293 | 469 | `KEY_FN_F4` | `0x000c00ab` | `com.google.android.youtube.tv` |
| Prime Video | 295 | 468 | `KEY_FN_F3` | `0x000c00d6` | `com.amazon.amazonvideo.livingroom` |
| Disney+ Hotstar | 337 | 484 | `KEY_FN_B` | `0x000c00dc` | `in.startv.hotstar` |
| Cricket | 662 | 489 | `KEY_CRICKET` | `0x000c01d0` | `com.fancode.tv` / app de esportes |
| Cinema | 664 | 490 | `KEY_CINEMA` | `0x000c01d1` | `com.sonyliv` / app de entretenimento |

## Trazendo os botões de volta

O `InputKeyService` do CleanYourTV intercepta esses keycodes e scancodes e abre os apps correspondentes.

### 1. Mapeie as teclas no `config.xml` ou no `config.json` do tema

No `config.xml`:

```xml
<string-array name="app_keys" translatable="false">
    <item>293:com.google.android.youtube.tv</item>
    <item>scan:469:com.google.android.youtube.tv</item>
    <item>295:com.amazon.amazonvideo.livingroom</item>
    <item>scan:468:com.amazon.amazonvideo.livingroom</item>
    <item>337:in.startv.hotstar</item>
    <item>scan:484:in.startv.hotstar</item>
    <item>662:com.fancode.tv</item>
    <item>scan:489:com.fancode.tv</item>
    <item>664:com.sonyliv</item>
    <item>scan:490:com.sonyliv</item>
</string-array>
```

Ou em um `config.json` de tema enviado:

```json
{
  "app_keys": [
    "293:com.google.android.youtube.tv",
    "scan:469:com.google.android.youtube.tv",
    "295:com.amazon.amazonvideo.livingroom",
    "scan:468:com.amazon.amazonvideo.livingroom",
    "337:in.startv.hotstar",
    "scan:484:in.startv.hotstar",
    "662:com.fancode.tv",
    "scan:489:com.fancode.tv",
    "664:com.sonyliv",
    "scan:490:com.sonyliv"
  ]
}
```

### 2. Ative o `InputKeyService`

Confira antes `settings get secure enabled_accessibility_services`; se ele listar outros serviços,
acrescente `:com.gathin.tvhome/.InputKeyService` em vez de substituí-los. Em um aparelho cuja resposta é
vazia ou `null`, não há nada a manter na frente dele, e o serviço do launcher sozinho é a lista.

```bash
cmd appops set com.gathin.tvhome AUTO_START allow 2>/dev/null || true
cmd appops set com.gathin.tvhome APP_AUTO_START allow 2>/dev/null || true
appops write-settings 2>/dev/null || true
# <existing> is the answer the get above printed: the services this set already had
settings put secure enabled_accessibility_services '<existing>:com.gathin.tvhome/.InputKeyService'
settings put secure accessibility_enabled 1
```

### 3. Sobrevivendo à espera (`com.hisense.STR_SUSPEND`)

Como observado em
[`examples/hisense-smarttv-4k-ffm-android11`](../../../examples/hisense-smarttv-4k-ffm-android11/debloat.txt),
a espera desta placa encerra serviços de terceiros em segundo plano (`PowerVtImp: kill 3rd app`), o que
remove os serviços de acessibilidade de `enabled_accessibility_services`.

Para tornar o serviço persistente:
1. Conceda `WRITE_SECURE_SETTINGS`:
   ```bash
   pm grant com.gathin.tvhome android.permission.WRITE_SECURE_SETTINGS
   ```
   (Ou rode `build-and-install.sh` com `RESTORE_KEY_SERVICES=1`).
2. Defina `restore_key_services` como `true` no `config.xml` ou `"restore_key_services": true` no
   `config.json`.

Com os dois no lugar, o CleanYourTV restaura automaticamente o `InputKeyService` sempre que a tela inicial
volta ao primeiro plano depois da espera.
