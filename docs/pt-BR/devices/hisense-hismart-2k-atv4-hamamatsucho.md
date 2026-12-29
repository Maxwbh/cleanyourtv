> Tradução para o português do Brasil de [docs/devices/hisense-hismart-2k-atv4-hamamatsucho.md](../../devices/hisense-hismart-2k-atv4-hamamatsucho.md). Em caso de divergência, prevalece a página em inglês.

# Hisense HiSmart 2K ATV4 (hamamatsucho): notas de debloat em uma sessão e de troca do Home

Conferido na TV real de quem é dono, em uma única sessão ADB em 2026-10-27, seguida de um reinício a frio.
Esta **não é uma lista de debloat testada**: nenhum teste de estabilidade de vários dias foi concluído, então os
oito pacotes desta sessão não são uma lista comprovada.

A lista que `examples/` traz para este modelo é
[`examples/hisense-hismart-2k-atv4-hamamatsucho/debloat.txt`](../../../examples/hisense-hismart-2k-atv4-hamamatsucho/debloat.txt):
14 pacotes da sessão de 2026-10-30, aplicados em cinco lotes com uma captura de tela após cada um e
dois reinícios a frio, e os oito abaixo estão todos entre eles. O cabeçalho dela informa o status (uma sessão
até agora, ainda não usada no dia a dia por vários dias) e o `config.json` da pasta traz o bloco Set-top box.
Esta página guarda o que aquela lista não consegue mostrar: a resposta NOCHK da proteção em quatro dos oito, e a
troca do Home.

## Identifique o firmware exato

| Campo | Valor observado |
|---|---|
| `ro.product.model` | `HiSmart 2K ATV4` |
| `ro.product.device` | `hamamatsucho` |
| `ro.product.manufacturer` | `Hisense` |
| Android / SDK | Android TV 11 / 30 |
| Firmware (`ro.build.display.id`) | `RTO6.250817.001` |
| RAM | 924 MB |
| ABI | somente armeabi-v7a |
| ADB | rede, porta 5555, `ro.adb.secure=1` |

Este aparelho é o irmão com Android 11 do Vu Premium FHD 43 polegadas (`Smart 2K ATV4`,
`examples/vu-premium-fhd-43-hamamatsucho/`, firmware Android 9 `PTO4.200424.001`), na mesma placa
`hamamatsucho`. A lista existente `hisense-hismarttv-a4-android11/` não serve para este firmware:
10 dos 16 pacotes dela não existem aqui (sem `com.hisense.evservice`, `service.message`, `tv.b2b`,
canais VIDAA, HiAlexa ou `hitvinput`).

## O que foi desativado nesta sessão

Launcher original: `com.google.android.tvlauncher`. App de TV ao vivo: `com.mediatek.wwtv.tvcenter`.
Oito pacotes foram desativados para o usuário 0, todos mantidos após um reinício a frio (~85 s até
boot_completed):

| Pacote | O que é |
|---|---|
| `tv.anoki.acr.controller` | ACR / rastreamento de hábitos de visualização; priv-app com um receptor de boot |
| `fusion.android.tv.demo` | modo de demonstração de loja |
| `com.google.android.leanbacklauncher.partnercustomizer` | fileiras promocionais de parceiros do launcher original |
| `com.android.printspooler` | framework de impressão; sem uso em um aparelho desses |
| `com.mstar.android.tv.disclaimercustomization` | tela de aviso legal da loja |
| `android.autoinstalls.config.hisense.laoshan` | configuração de instalação automática silenciosa de apps de parceiros |
| `com.cvte.startpartnertv` | app vitrine de parceiros da CVTE (marcado TEST_ONLY) |
| `com.cvte.startpartnertvvod` | loja de VOD de parceiros da CVTE |

A unidade já chegou à sessão com vários pacotes desativados por quem é dono:
`com.google.android.marvin.talkback`, `com.cltv.fast`, `com.google.android.tvrecommendations`,
`com.google.android.partnersetup`, `com.google.android.feedback`,
`com.google.android.syncadapters.calendar` e `com.netflix.ninja`. Esses são histórico de quem é dono, não uma
recomendação. Depois da sessão, `pm list packages -d --user 0` conta 16 pacotes desativados: os oito acima, os
sete de quem é dono e o launcher original.

## A proteção de drivers de entrada deu falso positivo em quatro deles

`tools/disable.sh` segurou `com.mstar.android.tv.disclaimercustomization`,
`android.autoinstalls.config.hisense.laoshan`, `com.cvte.startpartnertv` e
`com.cvte.startpartnertvvod` como NOCHK: a saída de `dumpsys package` deste firmware não contém um bloco
`requested permissions:`, então a proteção não consegue responder à própria verificação. A consulta decisiva
executada no aparelho foi:

```
pm query-services --components -a android.media.tv.TvInputService
```

que retorna somente `com.mediatek.tvinput` (Component, Composite, HDMI, SCART, Tuner, VGA) e
`com.mediatek.tv.service` - nenhum dos quatro candidatos atende a uma entrada de TV.
`disclaimercustomization` tem de fato `android.permission.TV_INPUT_HARDWARE: granted=true`, mas não
implementa nenhuma entrada; a permissão sozinha não é motivo para mantê-lo. Os quatro foram então desativados
com `TVINPUT_ALLOW=1` após essa verificação manual.

## Troca do Home

Antes da troca, o Início era `com.google.android.tvlauncher/.MainActivity`, e um `com.spocky.projengmenu`
(Projeng Menu) instalado por quem é dono também reivindicava HOME, então três pacotes tinham a categoria,
junto com `com.android.tv.settings`. `launcher/build-and-install.sh` (compilado a partir do código-fonte,
`INPUT_KEY_SERVICE=1`) deu certo em uma execução: o novo launcher abriu (`Status: ok`),
`pm disable-user --user 0 com.google.android.tvlauncher` rodou, e o Início passou a resolver para
`com.gathin.tvhome/.MainActivity`. Depois do reinício a frio o Início continuou resolvendo para lá, os oito
pacotes desativados continuaram desativados, os sete provedores de `TvInputService` estavam intactos e o
`InputKeyService` estava vinculado (depois de limpar e regravar uma vez `enabled_accessibility_services`, como
descrito em `docs/TROUBLESHOOTING.md`).

## Limitações da validação

- Uma sessão e um reinício a frio. Sem estabilidade de vários dias, sem varredura de antena, sem troca de HDMI,
  sem transmissão (casting) nem teste completo com o controle físico após as alterações.
- `screencap` por ADB pela rede produziu imagens corrompidas neste aparelho; a verificação foi feita com
  consultas `dumpsys` e `settings` em vez de capturas de tela.
- Desligue a depuração e revogue as autorizações do ADB quando a manutenção terminar.
