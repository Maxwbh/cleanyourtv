> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mteq0/xiaomi-mitv-mteq0.md](../../../devices/xiaomi-mitv-mteq0/xiaomi-mitv-mteq0.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MTEQ0: lista de permissão do Início por nome de pacote e o aplicativo de configurações do fabricante

Testado no MiTV-MTEQ0 (`baymax`, Android 10 / API 29), build HyperOS `22.6.27.2363`.
O Início original é `com.mitv.tvhome/.MainActivityUserMode`. Este é um registro apenas sobre o launcher (tela
inicial); nenhuma lista de debloat foi aplicada.

## A lista de permissão do Início

O `MitvConfigParser` imprime no logcat, durante o boot, a lista branca `mitv_security_center.xml` controlada pela
nuvem (`adb shell logcat -d -s MitvConfigParser | grep "\[White\]"`; reinicie antes se o buffer circular já tiver
dado a volta). Somente nomes de pacotes dessa lista podem virar Início. Neste firmware, `com.ts.launcher=511`
está nela, `com.gathin.tvhome` não está, e `com.dangbei.tvlauncher=1280` está na lista `[Black]`; por isso o APK de
um launcher comum instala sem problemas, mas o `set-home-activity` informa Success enquanto o HOME continua sendo
resolvido para a Xiaomi.

Compile com a identidade opcional, exatamente como em [xiaomi-mitv-aetp0-dofus](../xiaomi-mitv-aetp0-dofus.md):

```bash
(cd launcher && ./gradlew assembleRelease -PlauncherApplicationId=com.ts.launcher)
```

O componente de Início passa a ser `com.ts.launcher/com.gathin.tvhome.MainActivity`; o namespace Java continua
`com.gathin.tvhome`. Confira `pm path com.ts.launcher` primeiro: se outro aplicativo for dono desse nome, pare em
vez de sobrescrevê-lo.

## O botão de configurações e o aplicativo de configurações do fabricante

Este firmware traz as configurações de TV do AOSP (`com.android.tv.settings`) ao lado das da própria Xiaomi
(`com.xiaomi.mitv.settings`). A ação padrão `android.settings.SETTINGS` é resolvida para a do AOSP, que não tem a
página Account & Security (onde fica a chave do ADB), enquanto o botão Settings do launcher a abriria. A entrada da
própria Xiaomi, `com.xiaomi.mitv.settings/.entry.MainActivity`, abre a página principal de configurações nativas.

O menu de toque longo de Settings a oferece como **Native settings** (a linha aparece enquanto uma das entradas de
`settings_fallback_components` está instalada), então o aplicativo do fabricante fica a um toque de distância,
independentemente do destino da ação padrão. A página Account & Security dele também pode ser acessada
diretamente: `com.xiaomi.mitv.settings/.entry.SecurityActivity`.

## Notas sobre este aparelho

- O ADB continua ativado durante a espera; a porta precisa de cerca de 8 segundos para voltar depois de um
  despertar.
- O "open settings" do controle por voz abre o aplicativo de configurações da própria Xiaomi, não o do AOSP.

![Menu de toque longo de Settings com a linha Native settings](../../../devices/xiaomi-mitv-mteq0/native-settings-menu.png)
![Página principal das configurações nativas da Xiaomi](../../../devices/xiaomi-mitv-mteq0/native-settings.png)
