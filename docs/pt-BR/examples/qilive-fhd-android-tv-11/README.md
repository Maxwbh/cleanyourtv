> Tradução para o português do Brasil de [examples/qilive-fhd-android-tv-11/README.md](../../../../examples/qilive-fhd-android-tv-11/README.md). Em caso de divergência, prevalece a página em inglês.

# Qilive FHD Android TV

Testado em uma unidade Expressluck Smarttech AiPlus2K, produto `Qilive_FHD_ATV`, device `tamachi`,
MediaTek `m5621`, Android TV 11 (API 30), firmware `RTO3.260823.001`, ARM de 32 bits (`armeabi-v7a`)
e cerca de 907 MiB de RAM. O CleanYourTV 3.5 foi instalado em 14 de novembro de 2026.

## Limpeza testada e acompanhamento

Somente o `tv.anoki.acr.controller` (reconhecimento automático de conteúdo da Anoki) foi desativado de propósito.
O estado original foi registrado pelo fluxo reversível de desativação do projeto. Ele continuou desativado
no reinício da instalação, e o redirecionamento da Home e a navegação funcionaram. A reconexão automática do Wi-Fi
não foi registrada separadamente. Em 28 de dezembro de 2026, o dono relatou 44 dias de uso normal desde a
instalação, sem problemas novos. É um acompanhamento feito pelo dono, não um monitoramento automatizado contínuo.
Os três pacotes que já estavam desativados antes da intervenção ficam fora desta lista.

O launcher original e o setupwraith foram mantidos, assim como os serviços de TV/entrada/HDMI da CVTE e da MediaTek,
o controle e o Bluetooth, o teclado, o Chromecast, os apps de streaming, a Play Store, o Play Services e as
atualizações de firmware. Nenhum componente de fábrica ou de teste foi aberto. Veja [debloat.txt](../../../../examples/qilive-fhd-android-tv-11/debloat.txt)
para os comandos reversíveis de aplicar e desfazer.

## Acompanhamento somente de leitura em 28 de dezembro de 2026

O ADB confirmou o mesmo modelo, device, fabricante, placa, versão do Android, API, firmware,
patch de segurança (2025-11-01), ABI de 32 bits e RAM (929000 KiB). O CleanYourTV continuava na versão
3.5 (version code 14). O Anoki continuava desativado para o usuário 0, a Home original e o setupwraith estavam
ativados, e a Home original ainda resolvia para `com.google.android.tvlauncher/.MainActivity`.
O HomeKeyService estava ativado e vinculado, e as três configurações de tema abaixo correspondiam à configuração
instalada. A pilha de TV/entrada da MediaTek, os componentes da CVTE ativados inicialmente, Bluetooth, controle,
teclado, Play Store, Play Services, Cast, System UI e Configurações da TV continuavam ativados.

O inventário de pacotes desativados também continha os três pacotes que já estavam desativados antes da
instalação e o Google Play Games (`com.google.android.play.games`), que estava ativado no registro original.
Dois apps antes instalados (`fr.francetv.pluzz` e
`com.google.android.videos`) não apareciam no inventário atual do usuário 0. A causa e o momento
dessas mudanças independentes são desconhecidos; nenhuma faz parte desta lista de debloat.
Nenhuma configuração da TV, estado de pacote ou configuração de app foi alterada durante o acompanhamento.

## Comportamento da Home e do controle

Neste firmware baseado em CVTE, o `cmd package set-home-activity` e o RoleManager do Android não
substituíram de fato a Home original do Android TV. Mantenha o `com.google.android.tvlauncher` ativado.
O `HomeKeyService` do launcher de referência redirecionou o botão Home físico para o CleanYourTV,
inclusive depois do reinício da instalação. As configurações de tema que funcionaram na 3.5 foram:

```json
{
  "stock_home_redirect": "com.google.android.tvlauncher",
  "key_filter": true,
  "live_tv_package": "com.mediatek.wwtv.tvcenter"
}
```

Com a filtragem de teclas ativa, manter o volume pressionado não repete normalmente; toques curtos sucessivos
funcionam. O dono aceita essa limitação. As observações originais da instalação e do firmware estão na
[nota técnica do aparelho](../../devices/qilive-fhd-android-tv-11.md), contribuída na #3928.
