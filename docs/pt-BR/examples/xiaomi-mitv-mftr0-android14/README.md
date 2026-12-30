> Tradução para o português do Brasil de [examples/xiaomi-mitv-mftr0-android14/README.md](../../../../examples/xiaomi-mitv-mftr0-android14/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MFTR0 no HyperOS TV 3 (OS3.0.101.0, Android 14)

Complemento do `debloat.txt` daqui. O build Android 11 do mesmo modelo é
[`../xiaomi-mitv-mftr0/`](../../../../examples/xiaomi-mitv-mftr0/), e os dois aparelhos OS3 com que este se parece são
[`../xiaomi-mitv-astr0/`](../../../../examples/xiaomi-mitv-astr0/) (OS3.0.106) e
[`../xiaomi-mitv-mffu0/`](../../../../examples/xiaomi-mitv-mffu0/) (OS3.0.115). Os caminhos das entradas e as intents de
configurações deste modelo estão em
[`docs/devices/xiaomi-mitv-mftr0-freeguy.txt`](../../../devices/xiaomi-mitv-mftr0-freeguy.txt).
A unidade OS3.0.28 que não conseguia mudar a tela Início é
[`docs/devices/xiaomi-mitv-mftr0-hyperos3.md`](../../devices/xiaomi-mitv-mftr0-hyperos3.md); esta unidade é
um terceiro build (`OS3.0.101.0`), e o caminho da lista de permissões abaixo assumiu a tela Início aqui.

Tudo abaixo foi feito por ADB de rede em uma unidade, em 2026-11-10, e relido depois de um reinício.

## Home: o launcher precisa ser instalado como `com.ts.launcher`

`cmd package set-home-activity` e `cmd role add-role-holder` respondem ambos `Success` neste build e não
mudam nada: a HOME é decidida por uma lista de permissões por nome de pacote, como nos outros aparelhos Xiaomi
com firmware da China ([documento do aparelho](../../devices/xiaomi-mitv-mftr0-debloat-home.md)). A
sequência que funciona aqui, nesta ordem:

```shell
cd launcher
./gradlew assembleRelease -PlauncherApplicationId=com.ts.launcher
# then push app/build/outputs/apk/release/app-release.apk and install it, e.g.
#   tools/tv.py 'pm install -r /data/local/tmp/tvhome.apk'
# its HOME component is com.ts.launcher/com.gathin.tvhome.MainActivity
cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
pm disable-user --user 0 com.mitv.tvhome
sync                       # let the state land before rebooting
```

A HOME então resolve para `com.ts.launcher/com.gathin.tvhome.MainActivity`, e continua assim depois de um
reinício. O mesmo APK sob o nome padrão `com.gathin.tvhome` cai em
`com.xiaomi.mitv.settings/.entry.FallbackHome` com a imagem preta, então a identidade faz parte da receita, não é
uma preferência.

Duas coisas que custaram tempo aqui:

- **Espere antes de reiniciar.** `pm disable-user` retorna antes de o PackageManager gravar o estado; um reinício
  dentro dessa janela traz o PatchWall de volta e parece que o firmware o está reativando. `sync` mais 15 a 30 s
  bastaram.
- **O `tools/theme.sh` não consegue enviar um tema para esta identidade.** Ele tem `com.gathin.tvhome` fixo para
  o diretório de arquivos, a authority do `ThemeProvider` e o reinício, então um launcher instalado como
  `com.ts.launcher` recebe os arquivos em um diretório que nunca lê e nenhum reinício. Até isso ser corrigido,
  envie à mão:

  ```shell
  adb push themes/<name>/config.json /sdcard/Android/data/com.ts.launcher/files/config.json
  tools/tv.py 'am force-stop com.ts.launcher'
  tools/tv.py 'am start -W -a android.intent.action.MAIN -c android.intent.category.HOME -n com.ts.launcher/com.gathin.tvhome.MainActivity'
  ```

  O `launcher/build-and-install.sh` tem a mesma suposição nos passos de iniciar/verificar (`am force-stop`, o
  `am start -n`, a linha `set-home-activity` e a verificação `Home now resolves to ...` citam todos
  `com.gathin.tvhome`), então neste aparelho a troca foi feita à mão com os comandos acima.

## Entradas: as fileiras precisam de `input_action` e dos números de porta

De fábrica, a pílula de Entradas abre o menu e nenhuma fileira faz nada. Neste firmware, nenhuma activity responde a
`ACTION_VIEW` com a URI do canal passthrough, então o launcher mostra "Not available on this TV" ("Não
disponível nesta TV") embora o hardware troque sem problemas. A entrada do fabricante é
`com.xiaomi.mitv.tvplayer/.ExternalSourceActivity` com um extra INTEGER `input`; o mapeamento é o de
[`docs/devices/xiaomi-mitv-mftr0-freeguy.txt`](../../../devices/xiaomi-mitv-mftr0-freeguy.txt):

```json
{
  "input_action": "com.xiaomi.mitv.tvplayer/.ExternalSourceActivity",
  "input_sources": ["HW5=23", "HW6=24", "HW7=25", "HW8=-", "HW2=2"]
}
```

`HW5/6/7` são HDMI 1/2/3 (`input=23/24/25`), `HW2` é a tomada AV/composto (`input=2`), e `HW8` é uma quarta
entrada que o framework registra sem conector físico: `=-` a deixa fora do menu. Com isso no `config.json`,
selecionar HDMI 2 cai em `com.xiaomi.mitv.tvplayer/.ExternalSourceActivity` e a tela Início continua voltando.

## O que mais é específico aqui

- Os anúncios na espera são o próprio `com.xiaomi.mitv.hyper.screensaver` (uma Activity comum com o próprio
  carrossel baixado), então limpar as fontes de conteúdo não o para. `com.mitv.screensaver` e
  `com.xiaomi.mitv.advertise` não existem neste build, e `boot_ad` é `0`.
- `com.mitv.overseaservice` existe aqui (não existe no build Android 11) e está na lista.
- O Android 14 traz os módulos de serviços de anúncios do AOSP (`com.android.adservices.api`,
  `com.android.ext.adservices.api`, `com.android.ondevicepersonalization.services`,
  `com.android.federatedcompute.services`), que a lista do OS2 não pode ter.
- Mantidos de propósito: `com.xiaomi.mitv.smartpanel` (painel da tecla Menu), `com.xiaomi.voicecontrol` e
  `com.xiaomi.wakeupservice` (XiaoAI), `com.xiaomi.miplay`/`com.xiaomi.mitv.smartshare`/`com.xiaomi.mi_connect_service`
  (transmissão), `com.xiaomi.mitv.tvplayer` e `mitv.service` (app de TV, HDMI, sintonizador) e
  `com.xiaomi.mitv.tvmanager` (o comando `open <app>` do XiaoAI passa pelo provider dele — veja a nota do MFFU0).
- **O ADB fecha a cada reinício** neste aparelho: Settings → 账号与安全 → ADB 调试 o reabre.
