> Tradução para o português do Brasil de [docs/devices/qilive-fhd-android-tv-11.md](../../devices/qilive-fhd-android-tv-11.md). Em caso de divergência, prevalece a página em inglês.

# Qilive FHD Android TV (AiPlus2K, Android TV 11)

Relato observado pelo dono em 14 de novembro de 2026 em uma Qilive FHD Android TV. O CleanYourTV 3.5
foi instalado e usado neste aparelho. A mudança de pacote e a transferência do launcher foram verificadas
na mesma sessão e após reiniciar. Na época deste relato, não havia uma lista testada por vários dias.
Em 28 de dezembro de 2026, o dono relatou 44 dias de uso normal; uma nova verificação por ADB, somente de leitura,
confirmou o Anoki ainda desativado, o mesmo firmware e o mesmo CleanYourTV 3.5, e o HomeKeyService ativado e vinculado.
Veja a [lista testada e o acompanhamento](../../../examples/qilive-fhd-android-tv-11/README.md).

## Identidade do aparelho verificada

| Campo | Valor observado |
|---|---|
| Modelo de varejo / Android | Qilive FHD Android TV |
| Produto / device | `Qilive_FHD_ATV` / `tamachi` |
| Fabricante / placa | Expressluck / MediaTek `m5621` |
| Android TV / API | 11 / 30 |
| Build | `RTO3.260823.001` |
| Patch de segurança | 2025-11-01 |
| ABI de aplicativos | `armeabi-v7a` (32 bits) |
| Home original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo | `com.mediatek.wwtv.tvcenter` |

O firmware também contém pacotes `com.cvte.*`, incluindo configurações da TV e overlays de TV ao vivo.
Os pacotes de fábrica e de teste dele não foram abertos. Vale a precaução das placas CVTE:
mantenha o launcher original ativado, a menos que uma lista testada na placa exata estabeleça que é
seguro desativá-lo. O launcher original desta unidade foi mantido ativado.

## Mudança de pacote e componentes mantidos

`tv.anoki.acr.controller` (reconhecimento automático de conteúdo da Anoki) foi desativado para o usuário 0
com o fluxo reversível de desativação do projeto. O estado ativado original foi registrado
para restauração. A mudança foi verificada nesta sessão e após reiniciar; o relato inicial
cobriu apenas a sessão de instalação.
O primeiro lote rascunhado localmente também citava uma configuração de instalação automática de parceiro e
o feedback do Google, mas esse rascunho não é uma lista pública testada.

A tela Início original, `com.google.android.tungsten.setupwraith`, os componentes de TV/entrada/HDMI da MediaTek,
os componentes da CVTE, os serviços de controle e Bluetooth, o teclado, a Play Store e o
Play Services foram mantidos de propósito. Chromecast, apps de streaming e os componentes de atualização de
firmware também foram mantidos. Nenhum pacote foi desinstalado.

## Home neste firmware

Os métodos convencionais de seleção de HOME não fizeram o CleanYourTV virar a tela persistente
aberta pela tecla Início física nesta unidade. O dono testou a transferência normal de Home
antes de usar o `HomeKeyService` do CleanYourTV. Desativar o launcher original foi
evitado neste firmware CVTE.

Com o launcher original ainda ativado, o `HomeKeyService` redirecionou a tela inicial dele para o
CleanYourTV. As configurações de tema específicas do aparelho que funcionaram foram:

```json
{
  "stock_home_redirect": "com.google.android.tvlauncher",
  "key_filter": true,
  "live_tv_package": "com.mediatek.wwtv.tvcenter"
}
```

`stock_home_redirect` nomeia o pacote de Home original realmente presente nesta TV. A
configuração `key_filter` reflete a configuração testada; ela não é proposta como padrão
para outras TVs. O dono verificou o redirecionamento da tela Início, a navegação no launcher e o acesso à TV ao
vivo após reiniciar. Foi uma checagem funcional recente, não um teste de estabilidade de vários dias.

Com o `HomeKeyService` filtrando teclas, segurar um botão de volume não repetia os passos de
volume normalmente: um toque longo podia mover só um passo. Toques curtos de volume continuavam
funcionando. Esta é uma limitação da configuração testada. Mudar `key_filter` pode afetar o
tratamento de teclas do assistente e não foi documentado aqui como uma correção testada nesta unidade.

Os backups anteriores à mudança, os registros de recuperação, os logs e as capturas de tela permanecem
locais; eles podem conter informações privadas do aparelho ou da rede e não fazem parte desta contribuição.
