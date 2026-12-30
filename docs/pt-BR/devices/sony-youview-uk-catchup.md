> Tradução para o português do Brasil de [docs/devices/sony-youview-uk-catchup.md](../../devices/sony-youview-uk-catchup.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA (Reino Unido): BBC iPlayer, ITVX, Channel 4 e 5 são web apps do YouView

Visto em uma Sony KD-65XH9296 (Android 12, `BRAVIA_VH1_EU-user 12 STT2.230505.001.S137 626241`), a versão britânica da
placa em [`examples/sony-bravia-4k-vh1/`](../../../examples/sony-bravia-4k-vh1/debloat.txt), em 2026-10-28.
As aberturas abaixo foram testadas por ADB; os blocos criados a partir delas e o remapeamento do botão Play foram
verificados no controle real. Outros aparelhos Sony britânicos com o app YouView (`com.youview.poa`) podem se comportar
igual; este não foi testado neles.
Também confirmado em um KE48A9BU britânico (BRAVIA_UR3, Android 10, 2026-12-09): iPlayer e Channel 4 abrem com
o mesmo intent e os mesmos endereços, a partir de blocos de atalho próprios.

## Não desative `com.youview.poa` em um aparelho do Reino Unido

`com.youview.poa` é o Freeview Play: o bloco "Live TV & Catch Up". Ele estava na lista VH1 como "unused on this EU unit".
Na unidade britânica, desativá-lo tirou o BBC iPlayer, o ITVX, o Channel 4 e o 5 da TV. `pm enable com.youview.poa` os
trouxe de volta. A lista agora o mantém ativado.

## Eles não são pacotes

`pm list packages -u` na mesma unidade não encontra nada com `bbc`, `iplayer`, `itv` ou `channel4` no nome, e a
Play Store responde "isn't available on Google Play on this device" para iPlayer, ITVX e Channel 4. (O Channel 5 tem
um app na Play Store; o caminho do YouView abaixo não precisa de instalação.) Esses aparelhos também não têm pacotes
por canal, diferentemente dos launchers no estilo `com.sony.dtv.iplayerlauncher` e `com.sony.dtv.itvlauncher` que
algumas outras listas da Sony mencionam.

O app YouView abre o web app próprio de cada canal no player HbbTV da Sony. Capturar o `logcat` ao abrir cada um
em "Live TV & Catch Up" mostra um intent comum:

```text
act=com.sony.dtv.intent.action.LAUNCH_HBBTV  cmp=com.sony.dtv.hbbtvplayer/.HbbTvPlayerActivity  dat=<address>
```

| Canal | Endereço que o app YouView usou |
|---|---|
| BBC iPlayer | `https://www.live.bbctvapps.co.uk/tap/iplayer/?origin=portal` |
| ITVX | `http://app.10ft.itv.com/youviewsony/` (o app acrescentava uma consulta `dttRegion=` com a localização da TV; não é necessária) |
| Channel 4 | `https://yvweb.channel4.com/yvwebapp//` |
| Channel 5 | `https://c5apps.channel5.com/my5youviewsonytv/index.html` |

De um shell, `am start -a com.sony.dtv.intent.action.LAUNCH_HBBTV -d <address> -n com.sony.dtv.hbbtvplayer/.HbbTvPlayerActivity`
abriu cada um: o iPlayer no seletor de perfil, o ITVX e o Channel 4 nas páginas iniciais, e o Channel 5 carregou o endereço dele. O dono então confirmou os quatro blocos no controle real.
Estes são os web apps das emissoras, então os endereços podem mudar; para achar os atuais, rode
`adb shell logcat -c`, abra o canal pelo bloco do YouView e depois `adb shell logcat -d | grep -E 'LAUNCH_HBBTV|loadApplication'`.

## Dando a cada um um bloco na tela inicial

O launcher lista os apps instalados que têm uma entrada de launcher, e não tem um bloco que abra "uma tela dentro de outro
app", então um canal precisa de uma entrada de launcher própria. O jeito mais simples é um app minúsculo seu com uma
activity por canal; isto não é código do launcher e não pertence a `launcher/`.

```xml
<queries><package android:name="com.sony.dtv.hbbtvplayer" /></queries>
<activity android:name=".IPlayer" android:exported="true" android:label="BBC iPlayer"
    android:icon="@drawable/ic_iplayer" android:banner="@drawable/banner_iplayer"
    android:theme="@android:style/Theme.NoDisplay" android:excludeFromRecents="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
    </intent-filter>
</activity>
```

```java
public class IPlayer extends Activity {
    @Override protected void onCreate(Bundle b) {
        super.onCreate(b);
        startActivity(new Intent("com.sony.dtv.intent.action.LAUNCH_HBBTV",
                Uri.parse("https://www.live.bbctvapps.co.uk/tap/iplayer/?origin=portal"))
                .setComponent(new ComponentName("com.sony.dtv.hbbtvplayer",
                        "com.sony.dtv.hbbtvplayer.HbbTvPlayerActivity")));
        finish();
    }
}
```

Instale por sideload como qualquer APK, com `minSdk` 26 e uma assinatura de debug ou qualquer outra. Cada activity então aparece como um bloco próprio e
abre o canal dela com um toque. Traga a sua própria imagem de banner (320x180 ou 640x360) para cada uma; os logotipos dos canais são deles,
então nenhum vem aqui. Para deixá-los no começo da grade, adicione o pacote do app a `dock_apps` depois dos seus apps do dock. Fora isso, a grade é
alfabética.

## Um botão do controle relacionado

O botão Google Play deste controle envia o scancode 587 (`0x24b` em `getevent -lt`, sem nome de tecla), ao qual o firmware
responde abrindo a Play Store. Para abrir o YouTube no lugar, adicione `scan:587:com.google.android.youtube.tv` a `app_keys` e
compile com `INPUT_KEY_SERVICE=1`, como descreve o exemplo de scancode da Sony em `config.xml`.
