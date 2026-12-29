> Tradução para o português do Brasil de [docs/devices/philips-49pus8303.md](../../devices/philips-49pus8303.md). Em caso de divergência, prevalece a página em inglês.

# Philips 49PUS8303/12: troca do launcher, não uma lista de debloat

Conferido no aparelho do proprietário, na Europa. Esta **não é uma lista de debloat testada**. O único pacote desativado foi o launcher (tela inicial) original, e somente depois que o launcher substituto já era a Home. Nenhum outro pacote foi desativado, e o aparelho não passou vários dias em uso como uma limpeza. Não copie as listas da 55PUS7503 nem da 65PUS8102 para este modelo comercial.

## Identifique o firmware exato

| Campo | Valor observado |
|---|---|
| Modelo comercial | Philips `49PUS8303/12`, Europa |
| Placa | `TPM17XE_96` |
| Produto | `PH7M_EU_5596` |
| SoC | MediaTek MT5891 |
| Android / SDK | Android TV 8.0.0 / 26 |
| Build | `OC` incremental `4718` |
| Patch de segurança do Android | 2021-01-05 |
| Fingerprint | `Philips/PH7M_EU_5596/PH7M_EU_5596:8.0.0/OC/4718:user/release-keys` |

O modelo comercial vem do próprio nome do modelo no aparelho, não de `ro.product.model`. A família do fingerprint é a mesma de [`philips-55pus7503`](../../../examples/philips-55pus7503/debloat.txt) e [`philips-65pus8102`](../../../examples/philips-65pus8102/debloat.txt): TPM171E, `PH7M_EU_5596`, Android TV 8.0, patch de segurança 2021-01-05, MediaTek MT5891. Este é um modelo comercial diferente, então essas listas não foram aplicadas.

## Home

A activity Home original era `com.google.android.tvlauncher/.MainActivity`. O launcher de referência `com.gathin.tvhome` foi compilado a partir do checkout `575d73f0` (antes do Launcher 3.0, versionCode 9), com configurações da casa que não estão no upstream e não fazem parte desta nota. Depois que esse launcher foi instalado e o launcher original foi desativado para o usuário 0, a tela Início passou a resolver para `com.gathin.tvhome/.MainActivity`. O proprietário confirmou a tela inicial.

`pm list packages -d` mostrou apenas `com.google.android.tvlauncher`. A TV ao vivo (`org.droidtv.playtv`), a voz, o Chromecast, as atualizações de firmware, o Ambilight/Hue, a Play Store, o Play Services e os apps de streaming do proprietário continuaram ativados. Esta não é uma placa CVTE. Nenhum menu de fábrica foi aberto.

## Limites da validação

- O modelo e o firmware acima foram lidos do aparelho.
- O launcher substituto foi instalado e confirmado como Home. Um pacote foi desativado: o launcher original.
- Sem verificação de uma lista de pacotes após inicialização a frio, sem verificação de reprodução por HDMI ou sintonizador e sem debloat de vários dias.
- Esta nota não valida o Launcher 3.0.
- O ADB foi usado na configuração. Desligue a depuração e revogue as autorizações de depuração quando a manutenção terminar.
