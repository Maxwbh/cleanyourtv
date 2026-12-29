> Tradução para o português do Brasil de [docs/devices/redmi-l65r6-a-mttp0.md](../../devices/redmi-l65r6-a-mttp0.md). Em caso de divergência, prevalece a página em inglês.

# Redmi TV L65R6-A (MiTV-MTTP0, hugo), China, Android 9

Do relato de @xxb26553663-star em #1063: uma sessão no mesmo dia em um aparelho, seis pacotes desativados.
Não é uma lista de vários dias; a persistência após reinicialização completa e OTA ainda não foi verificada.
Este **não** é o aparelho [`redmi-mitv-mftp0`](../../../examples/redmi-mitv-mftp0/debloat.txt) (`alita`).

| Campo | Valor observado |
|---|---|
| Modelo comercial | Redmi TV L65R6-A |
| Modelo / codinome do sistema | `MiTV-MTTP0` / `hugo` |
| Android / API | Android 9 / 28, firmware do mercado chinês |
| Build | `21.4.9.2585` (incremental `2585`), MiTV OS 2.9.4 |
| Home original | `com.mitv.tvhome/.MainActivityUserMode` (PatchWall 3.50.1621), deixada ativada |

## Desativados

Um `pm disable-user --user 0` por pacote, cada um conferido por releitura:

```text
com.miui.tv.analytics
com.miui.analytics
com.xiaomi.statistic
com.xm.webcontent
com.mitv.shoplugin
com.xiaomi.mitv.shop
```

Mantidos: a tela Início original, os serviços de TV e de entradas, voz e transmissão, a loja de apps, o atualizador
de firmware e os apps de streaming. `com.mitv.care` já estava desativado antes da sessão e não faz parte
deste conjunto.

## Home: a identidade da lista de permissão

A build comum de `com.gathin.tvhome` foi instalada e abriu, mas `set-home-activity` imprimiu `Success` e a
Home continuou sendo resolvida para o PatchWall: a mesma lista de permissão de HOME por nome de pacote da
MiTV-AETP0 e da MiTV-MTEQ0
([`xiaomi-mitv-aetp0-dofus.md`](xiaomi-mitv-aetp0-dofus.md),
[`xiaomi-mitv-mteq0-baymax.md`](xiaomi-mitv-mteq0-baymax.md)). Uma build do mesmo código-fonte com
`-PlauncherApplicationId=com.ts.launcher` tornou-se a tela Início resolvida, com o PatchWall ainda instalado e
ativado.

- Verifique que `pm path com.ts.launcher` não imprime nada antes de instalar com essa identidade.
- Instale-a com `STOCK_LAUNCHER=none` (ou à mão, como na nota da MTEQ0): o
  `launcher/build-and-install.sh` padrão desativa o launcher (tela inicial) original, o que este relato não
  fez.

## Entradas e anúncio de boot

- O menu Entradas listou HDMI 1/2/3 e Composto. HDMI 1 abriu a atividade de fonte externa da Xiaomi, e a
  tecla Início voltou para o launcher substituto.
- `settings put system boot_ad_switch 0` foi relido como `0`, e o proprietário não viu anúncio de
  inicialização depois de desligar e ligar a TV (um ciclo de energia feito pelo proprietário, não uma
  reinicialização completa verificada). A mesma chave funciona em outras builds chinesas da Xiaomi
  ([`xiaomi-l43m7-ea-antl0.md`](xiaomi-l43m7-ea-antl0.md)); desfaça com
  `settings delete system boot_ad_switch`.

O proprietário confirmou a imagem, o controle remoto físico, o HDMI e o uso normal durante verificações em
etapas.
