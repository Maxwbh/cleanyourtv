> Tradução para o português do Brasil de [docs/devices/kenwood-k32m15g6.md](../../devices/kenwood-k32m15g6.md). Em caso de divergência, prevalece a página em inglês.

# Kenwood K32M15G6: notas de um mesmo dia com Google TV

Observado em uma única televisão em 2026-11-05. Este é um relato de uma única sessão com uma reinicialização, não uma lista de debloat de vários dias. O modelo comercial é K32M15G6; o Android o identifica como uma SMART TV 2K fabricada pela KTC. Compare com o [relato anterior da Master-G KTC](master-g-2k-smart-tv.md), mas não presuma que o firmware ou as escolhas de pacotes dele se aplicam a este aparelho.

| Campo | Valor observado |
|---|---|
| Marca comercial / fabricante | KENWOOD / KTC |
| Modelo Android / placa | 2K SMART TV / jagalchi, MediaTek mt5867 |
| Sistema | Google TV no Android 14, SDK 34, armeabi-v7a |
| Build do firmware | UKN6.260116.001 |
| Superfície do launcher | 1280 × 720, 213 dpi |

## Tela inicial e Wi-Fi salvo

A rede Wi-Fi salva pertencia inicialmente ao `com.google.android.tungsten.setupwraith`. O dono a esqueceu e reconectou primeiro pelas Configurações do Android. Só depois de o dono da rede passar a ser o sistema é que o setupwraith foi desativado com as ferramentas protegidas do repositório. Desativar o `com.google.android.apps.tv.launcherx` depois de confirmar a nova tela inicial permitiu então que o CleanYourTV assumisse a tela inicial. Uma reinicialização manteve a tela inicial e os estados desativados.

Use as [proteções da tela inicial e ferramentas de recuperação](../CONTRIBUTING.md) existentes; esta nota não adiciona flags de força nem instalador. Mantenha as Configurações do Android, os serviços de entrada, o teclado, o Play Services e as atualizações de firmware ativados.

## Pacotes alterados nesta sessão

Estes oito pacotes de cliente/serviço foram desativados em lotes pequenos, além dos dois pacotes da passagem da tela inicial acima. Nada foi desinstalado. Isto é uma observação, não uma lista compartilhada validada ao longo de vários dias.

- Cliente de adesão ao ACR e feedback: `tv.anoki.acr.anokiacroptin`, `com.google.android.feedback`. Desativar o app da Anoki não é evidência de que todos os componentes de ACR do fabricante pararam.
- Serviços de anúncios/personalização do Android: `com.android.adservices.api`, `com.android.federatedcompute.services`, `com.android.ondevicepersonalization.services`.
- Recomendações/demonstração: `com.android.tv.feedbackconsent`, `com.mediatek.android.leanbacklauncher.partnercustomizer`, `fusion.android.tv.demo`.

Todos os apps de streaming, o reprodutor de mídia e o manual foram mantidos. O assistente de voz `com.google.android.katniss`, o receptor Cast `com.google.android.apps.mediashell`, o Miracast `com.mediatek.androidbox` e o atualizador foram mantidos. `com.cltv.hybrid` já estava desativado antes da sessão; as ferramentas não o desativaram. Pacotes de fábrica/teste nunca foram iniciados.

## Controle: serviços auxiliares e volume mantido pressionado

Sem um assistente de teclas, manter qualquer botão de volume pressionado repete normalmente. Os botões físicos Settings e User não abriram suas telas a partir da tela inicial substituta. Os scan codes observados foram 397 e 156.

O HomeKeyService restaurou os dois botões, mas manter Volume + ou Volume − pressionado passou a mudar apenas um passo. A opção `consume_volume_keys` não restaurou a repetição neste firmware. Desligar o assistente restaurou a repetição nativa; o dono confirmou isso com o controle físico. A configuração final deixa os dois serviços de acessibilidade de teclas desligados e abre Configurações e Contas pela tela inicial. Não ative um assistente por padrão neste modelo nem afirme que teclas de volume injetadas provam o comportamento de pressionamento longo físico.

## Entradas, transmissão e reprodução

- `live_tv_package` foi definido como `com.mediatek.wwtv.tvcenter.plus`. A activity normal dele no launcher delega para o centro de TV nativo da MediaTek. HDMI 1, HDMI 2, composta e TV ao vivo estavam presentes em Entradas. A imagem/o áudio de HDMI externo não foram verificados fisicamente.
- A reprodução nativa no YouTube e a repetição do volume mantido pressionado foram confirmadas pelo dono.
- O Cast continuou ativado após as mudanças na tela inicial. A descoberta e uma conexão pelo protocolo Cast funcionaram; o dono então transmitiu o YouTube de um celular e confirmou imagem e som. Nenhum nome de dispositivo, detalhe de rede ou credencial está incluído aqui.
- Uma busca de RF encontrou três serviços digitais, mas os serviços selecionados não produziram imagem nem som. A recepção e a saúde do sintonizador continuam sem solução; isto não é uma alegação de conserto do sintonizador.
- O Android anunciava HDR10 e HLG, sem SDR forçado. Um fluxo HDR ativo e uma fonte HDMI HDR não foram verificados.

O dock usou sete apps, com os apps restantes na biblioteca. O dock translúcido e a troca de papéis de parede usaram chaves de tema existentes, sem mudar o código do launcher, as permissões ou o comportamento padrão em outras TVs.
