> Tradução para o português do Brasil de [docs/devices/hisense-amlogict963-android9.md](../../devices/hisense-amlogict963-android9.md). Em caso de divergência, prevalece a página em inglês.

# Hisense VIDAA_TV / AMLOGICT963 (China, Android 9): passagem da Home

Esta é uma nota sobre o launcher observada pelo dono: a passagem abaixo é a observação de uma sessão. A lista
de debloat para o mesmo build é separada, cinco pacotes de anúncios e telemetria em
[`examples/hisense-amlogict963-android9/debloat.txt`](../../../examples/hisense-amlogict963-android9/debloat.txt),
aplicada em 2026-10-27 e ainda desativada depois de uma semana de uso normal. O modelo comercial não pôde ser
determinado a partir do software da TV; use o device e o build abaixo para decidir se outro aparelho é
comparável. O launcher de referência do CleanYourTV não foi instalado neste aparelho.

| Campo | Valor observado |
|---|---|
| Modelo Android / device | `VIDAA_TV` / `AMLOGICT963` |
| Android / API | `9` / `28` |
| Build fingerprint | `Hisense/VIDAA_TV/AT963:9/PPR1.180610.011/07.02.70.02:user/release-keys` |
| Versão do software da TV | `V0011.00.01L.P0926` (tela Sobre) |
| ABIs de aplicativo | `armeabi-v7a,armeabi` (somente 32 bits) |
| Autorização do ADB | `ro.adb.secure=1`; o dono aceitou o aviso de depuração da TV |

## Home com o launcher original ainda ativo

O pacote original 聚好看, `com.jamdeo.tv.vod`, continuou ativo. Um launcher de terceiros foi escolhido como
Home. Em 2026-10-24, estas verificações somente de leitura confirmaram que o pacote original estava ativo e que
a tela Início resolvia para a activity do launcher substituto:

```text
adb shell pm list packages -e com.jamdeo.tv.vod
adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

Depois de uma reinicialização, o dono confirmou que a TV chegou ao launcher substituto e que pressionar a
**tecla Início do controle físico** a deixava nele. A mesma verificação da tela Início física foi repetida. A marca
聚好看 ainda apareceu brevemente durante a inicialização; só essa visão não determina se o app original foi
aberto ou se o firmware exibiu uma imagem de inicialização com a marca.

Isso difere do [Hisense 65D62QH em MT9653 / Android 11](hisense-65d62qh.md), em que deixar `com.jamdeo.tv.vod`
ativo retomava a Home. A lista de pacotes e o procedimento de launcher daquele aparelho não devem ser copiados
para este build do Android 9. O resultado aqui demonstra uma passagem da tela Início preferida com um launcher de
terceiros; não demonstra que o launcher do CleanYourTV, o painel de entradas, a voz, a transmissão ou o
HDMI-CEC funcionem da mesma forma.

Nenhum pacote do fabricante foi avaliado para uma lista de debloat nesta sessão. Em especial, não há aqui
nenhuma evidência para desativar `com.jamdeo.tv.vod` nem para recomendar pacotes de outra placa Hisense. Esta
nota omite o número de série da unidade, o ID do chip, os endereços de rede e as capturas de tela da página
Sobre.
