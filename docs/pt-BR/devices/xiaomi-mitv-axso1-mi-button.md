> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-axso1-mi-button.md](../../devices/xiaomi-mitv-axso1-mi-button.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-AXSO1: tecla Mi TV para Home sem um assistente que filtra teclas

Este é um relato de um dono, de 2026-11-02, com uma releitura depois de um reinício em 2026-11-04 e uma
verificação no controle físico em 2026-11-09. Não é uma opção do launcher upstream, e nada é distribuído aqui: o
dono compila o pequeno app provedor abaixo. Ele registra uma sobreposição de layout de teclado que devolve uma
função à tecla Mi TV (PatchWall) do controle depois que `com.mitv.tvhome.atv` é desativado, em um aparelho em que
o `HomeKeyService` quebra a repetição do volume mantido pressionado. É uma solução alternativa, usando a mesma
ideia da [nota sobre a tecla Settings do Sony VH22](sony-bravia-4k-vh22-settings-key.md), selecionada com
`service call` em vez de um dex executado pelo `app_process`.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo Android | `MiTV-AXSO1` |
| Device | `dangalFHD` |
| Android / API | `9` / `28` |
| Build do firmware | `PI.6157 release-keys` |
| Controle | `Xiaomi RC`, vendor `0x2717`, product `0x32b9` (Bluetooth) |

O launcher é o CleanYourTV 3.3 como Início, sem nenhum serviço de acessibilidade ativado. A lista de debloat deste
modelo é [`examples/xiaomi-mitv-axso1/debloat.txt`](../../../examples/xiaomi-mitv-axso1/debloat.txt).

## O problema que isto contorna

A tecla envia o scancode 400, que `Vendor_2717_Product_32b9.kl` mapeia para `BUTTON_5` (192). O recurso
`global_keys` do framework entrega essa tecla a `com.xiaomi.android.tvsetup.partnercustomizer/.GlobalKeyReceiver`,
que inicia `com.mitv.tvhome.atv` pelo nome, sem configuração e sem fallback. Com o PatchWall desativado, o toque
não faz nada.

`app_keys` `"192:home"` com o `HomeKeyService` traz a tecla de volta, mas uma tecla de volume mantida pressionada
então move um passo só, como na [seção sobre repetição de teclas](../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir)
do guia de solução de problemas.

## A sobreposição

Um layout do tipo `OVERLAY` muda só as teclas que ele nomeia. Este transforma o scancode 400 em `HOME` antes que
a política de janelas veja a tecla, então o receiver da Xiaomi nunca dispara e o Android abre o launcher padrão.
Nenhuma tecla passa por um app, então o filtro de entrada continua desligado.

O arquivo de layout (`res/raw/mi_button_home.kcm`):

```text
type OVERLAY

map key 400 HOME
```

O app provedor não precisa de permissões e tem um receiver, que nada nunca inicia: o sistema só lê os metadados
dele.

```xml
<!-- AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="local.mitv.mibutton"
    android:versionCode="1"
    android:versionName="1.0">
    <uses-sdk android:minSdkVersion="21" android:targetSdkVersion="28" />
    <application android:label="Mi button to Home" android:allowBackup="false">
        <receiver android:name=".Layouts" android:label="Mi button to Home" android:exported="true">
            <intent-filter>
                <action android:name="android.hardware.input.action.QUERY_KEYBOARD_LAYOUTS" />
            </intent-filter>
            <meta-data
                android:name="android.hardware.input.metadata.KEYBOARD_LAYOUTS"
                android:resource="@xml/keyboard_layouts" />
        </receiver>
    </application>
</manifest>
```

```xml
<!-- res/xml/keyboard_layouts.xml -->
<keyboard-layouts xmlns:android="http://schemas.android.com/apk/res/android">
    <keyboard-layout
        android:name="mi_button_home"
        android:label="Mi button opens Home"
        android:keyboardLayout="@raw/mi_button_home" />
</keyboard-layouts>
```

```java
// src/local/mitv/mibutton/Layouts.java
package local.mitv.mibutton;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;

public class Layouts extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
    }
}
```

O APK desta unidade foi compilado com `aapt2` contra o android-28, `javac` e `d8` para o receiver, depois
`zipalign` e `apksigner` com uma chave de debug.

## Selecionando

O layout precisa ser selecionado para o controle. O shell tem `SET_KEYBOARD_LAYOUT`, então não é preciso nenhum
dex auxiliar:

```sh
adb install -r mi-button-home.apk
tools/tv.py 'service call input 15 i32 1 s16 <descriptor> i32 10007 i32 12985 s16 local.mitv.mibutton/local.mitv.mibutton.Layouts/mi_button_home'
```

- 15 é `IInputManager.setCurrentKeyboardLayoutForInputDevice` e 14 é o getter dele neste firmware. Os números de
  transação variam entre builds, então não os reutilize em outro sem ler o `IInputManager` dele.
- 10007 e 12985 são o vendor e o product do controle em decimal. A configuração é guardada para esse modelo de
  controle, então sobrevive a um novo pareamento, e `<descriptor>` só importa quando os dois são 0. Pegue-o em
  `dumpsys input` e deixe-o fora dos relatos.

Leia de volta:

```sh
tools/tv.py "dumpsys input | grep -A13 'Xiaomi RC' | grep Overlay"
tools/tv.py 'service call input 14 i32 1 s16 <descriptor> i32 10007 i32 12985'
```

O primeiro deve mostrar `HaveKeyboardLayoutOverlay: true` enquanto o controle estiver conectado. O segundo
retorna um Parcel que soletra o nome do layout.

**Pegadinha:** depois de um reinício, o controle Bluetooth não é um dispositivo de entrada até que uma tecla
seja apertada. `dumpsys input` não listou nenhum `Xiaomi RC`, e portanto nenhuma sobreposição, quase seis minutos
depois desse reinício. Isso não significa que a sobreposição se perdeu: o getter continuou retornando o layout.

Desfazer: `adb uninstall local.mitv.mibutton`. O Android descarta os layouts de um pacote removido, e a tecla
volta a não fazer nada.

## O que o dono verificou

No controle físico, com a sobreposição ativa:

- A tecla Mi TV abriu a tela Início a partir de dentro de um app.
- Volume + e Volume − mantidos pressionados subiram e desceram em rampa até soltar, em vez de mover um passo.

Por adb:

- Um `sendevent` do scancode 400 no dispositivo de entrada do controle produziu `KEYCODE_HOME` e iniciou
  `com.gathin.tvhome`.
- `dumpsys input` informou `HaveKeyboardLayoutOverlay: true` para `Xiaomi RC`.
- Depois do reinício em 2026-11-04, o getter continuava nomeando o layout e a lista de serviços de acessibilidade
  estava vazia. Depois que o controle se conectou, `dumpsys input` informou
  `HaveKeyboardLayoutOverlay: true` novamente.

## O que isto não resolve

Ele remapeia só esta tecla deste controle. Não muda nenhuma configuração da Xiaomi e não dá à tecla nada além da
Home.
