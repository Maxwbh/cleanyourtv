> Tradução para o português do Brasil de [examples/hy320/README.md](../../../../examples/hy320/README.md). Em caso de divergência, prevalece a página em inglês.

# Projetor HY320 — Configuração do CleanYourTV

## Aparelho
- **Modelo**: projetor HY320 (t950s_be311, Android TV certificado pelo Google)
- **Android**: 13 (SDK 33)
- **Firmware**: be311-13 TQ2A.20250729 06:21:20.E1
- **Resolução**: 1280x720, 213dpi

## O que foi feito
1. **Debloat de 23 pacotes** — serviços de anúncios, lojas de apps, lixo em segundo plano, apps pré-instalados não usados
2. **Instalado um launcher no estilo Apple TV** (com.gathin.tvhome) com dock: Netflix, YouTube, Wave IPTV, MX Player
3. **Launcher definido como Início padrão**, launcher original desativado (com.htc.htclauncherhighenglishd08)
4. **DNS privado do AdGuard ativado** para bloqueio de anúncios

## Reativar um app
```sh
TV_HOST=<tv ip> tools/venv/bin/python tools/tv.py 'pm enable --user 0 <package>'
```

## Restaurar tudo (desfazer o debloat)
```sh
TV_HOST=<tv ip> tools/restore.sh examples/hy320/debloat.txt com.htc.htclauncherhighenglishd08
```
O launcher original é passado porque, sem ele, o `tools/restore.sh` devolve a tela Início para
`com.google.android.tvlauncher`, o padrão do Android TV, que este projetor não traz, então
o aparelho voltaria do desfazer sem Home nenhuma.

## Recompilar e reinstalar o launcher
```sh
cd launcher
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ANDROID_HOME=/opt/homebrew/share/android-commandlinetools \
  TV_HOST=<tv ip> STOCK_LAUNCHER=none bash build-and-install.sh
```
`STOCK_LAUNCHER=none` porque o launcher original deste aparelho, `com.htc.htclauncherhighenglishd08`, não é
um dos launchers que o `build-and-install.sh` reconhece: sem isso, o script para em "not a stock
launcher this script knows". A tela Início é então definida à mão, e o launcher original fica como reserva:

```sh
TV_HOST=<tv ip> tools/venv/bin/python tools/tv.py 'cmd package set-home-activity com.gathin.tvhome/.MainActivity'
```

## Mudar os apps do dock ou a ordem
Edite `launcher/app/src/main/res/values/config.xml`, o array `dock_apps`, e recompile.
Ou envie um tema: edite `examples/hy320/config.json` e execute:
```sh
TV_HOST=<tv ip> tools/theme.sh examples/hy320
```

## Mudar o papel de parede
Defina `wallpaper: true` no config.json e adicione uma imagem de papel de parede, ou use uma pasta de tema em `themes/`.

O DNS privado do AdGuard funciona nesta TV.

## Observação de firmware: HOME.JM
O firmware deste projetor encaminha a tecla Início por uma categoria personalizada
`android.intent.category.HOME.JM`, do launcher JM que veio pré-instalado. O launcher deste repositório não a
declara: a `MainActivity` responde a `android.intent.category.HOME`, `DEFAULT` e `LEANBACK_LAUNCHER`, e
`grep -rn HOME.JM launcher/` não encontra nada, então, a partir de um checkout limpo, a tecla Início não chega ao
launcher e cai no FallbackHome. A unidade desta pasta rodava com um filtro próprio adicionado ao
manifesto, que não está neste repositório. O pedido para que esse filtro fizesse parte do launcher, o #1799,
foi fechado como concluído com esta nota no lugar, então nada aqui está esperando por ele: neste firmware,
trate a tecla Início como uma que o launcher nunca vê, seja o que for que o `cmd package set-home-activity`
informe.

## Segurança
Esta TV tem `ro.adb.secure` não definido, o que significa que a porta 5555 aceita qualquer dispositivo na rede
sem aviso. O ADB foi deixado aberto durante a configuração. Quando terminar, desligue a Depuração USB e a
Depuração de rede/ADB na TV (Settings > Developer Options), revogue as autorizações de depuração USB e
reinicie. Verifique com:
```sh
tools/adb-closed.py <tv ip>
```
