> Tradução para o português do Brasil de [examples/philips-55oled707/README.md](../../../../examples/philips-55oled707/README.md). Em caso de divergência, prevalece a página em inglês.

# Família Philips OLED: observações do 65OLED806/12

Observado em um aparelho europeu de varejo em 2026-11-01, no Wi-Fi e sem dispositivos USB externos.
**Situação: uma sessão, conferida após uma reinicialização completa; sem lista de debloat de vários dias.**

| Campo | Valor observado |
|---|---|
| Modelo comercial, `ro.boot.device_name` | `65OLED806/12` |
| `ro.product.model` | `2021/22 Philips UHD Android TV` |
| Produto / placa | `PH1M_EA_9970A` / `TP1M_EA_9970A` |
| Android / SDK | 11 / 30 |
| Build exibido / incremental | `RTT2.211108.001 release-keys` / `21029` |
| Patch de segurança | 2025-10-01 |
| Início original | `com.google.android.tvlauncher/.MainActivity` |
| TV ao vivo | `org.droidtv.playtv` |

Checkout do código-fonte: `e62aa10a033f715a8ac7116efcf91e01b145adbd`.
A [lista compartilhada](../../../../examples/philips-55oled707/debloat.txt) já registra um
77OLED806/12 neste produto e build. Estas observações acrescentam a variante comercial de 65 polegadas;
elas não validam todas as escolhas daquela lista compartilhada. A lista compartilhada inteira não foi aplicada
a esta unidade, e nenhuma entrada de pacote é adicionada ou alterada aqui. Ainda são necessários vários dias de
uso normal antes de propor qualquer atualização da lista para esta variante.

## Alterações de pacotes e funções mantidas

As listas de pacotes originais, propriedades, configurações, o Início e os registros de entradas foram salvos
em backup privado. A inspeção de pacotes e as ferramentas existentes do repositório foram usadas em lotes
pequenos. Estes pacotes foram desativados nesta unidade, sem desinstalar nada:

- Análise/logs: `org.droidtv.candeebug`, `org.droidtv.gel`,
  `org.droidtv.tv.frameworklogger`, `org.droidtv.usagelogger`.
- Auxiliares de feedback/configuração concluída: `com.google.android.feedback`,
  `com.google.android.partnersetup`, `com.google.android.onetimeinitializer`.
- Fileira de recomendações e depois o backend: `org.droidtv.nettvrecommender`, `org.droidtv.recommendation`.
- Loja/instaladores de parceiros: `org.droidtv.nettv.market`, `org.droidtv.nettvapps`,
  `android.autoinstalls.config.tpv.device`.
- Demonstração de loja: `org.droidtv.demome`.

Isto é um registro de observações, não uma lista para aplicar sem inspeção. O registrador de uso e a
demonstração pedem `TV_INPUT_HARDWARE`, mas nenhum deles fornecia um `TvInputService` nesta unidade. Só o
lote separado desses dois pacotes usou `TVINPUT_ALLOW=1`, depois dessa inspeção. Os registros de entradas de
hardware continuaram inalterados e o proprietário confirmou a imagem HDMI após reiniciar. Essa exceção
precisa ser conferida em cada unidade; só o nome de uma permissão não estabelece a função de um pacote.

O launcher (tela inicial) de referência foi compilado deste repositório apenas com mudanças de configuração, e
sua atividade de Início em foco/em execução foi verificada. O instalador desativou o Início original
separadamente, depois dessa troca. Todos os quatorze novos estados de desativado sobreviveram a uma
reinicialização completa. Dezessete pacotes, incluindo os apps Aurora e Freeview regionais, já estavam
desativados e foram deixados como estavam.

Voz/Alexa, Chromecast, AirScreen/Miracast, os dois atualizadores de firmware (`org.droidtv.oad`,
`com.easy.oad`), Play Store/Services, controle remoto/Bluetooth, Ambilight/Hue e os serviços de
imagem/som/entradas foram mantidos. Setupwraith, EUM, XTV, a gaveta de opções da Philips e
`com.google.android.tvrecommendations` foram deixados como estavam. O DNS não foi alterado. Manter não é
afirmar que todos os caminhos de transmissão, sintonizador ou áudio foram exercitados.

## Entradas, controle remoto e inicialização

- A placa informa entradas analógicas HW1 a HW4 que este aparelho não oferece fisicamente.
  A configuração existente `input_sources`, com `HW1=-` até `HW4=-`, ocultou essas fileiras;
  o menu passou então a mostrar HDMI 1-4 e Live TV. Isso filtra o menu do launcher, não os serviços de TV.
- O proprietário confirmou o Início físico, a seleção de fonte com imagem HDMI, as Configurações, os botões
  de apps, a repetição do volume mantido pressionado e a reprodução de Plex/Netflix/Prime após as mudanças.
- A voz falhou durante a verificação posterior às mudanças, inclusive sem o LED de microfone no controle.
  Parear o controle de novo restaurou tanto o botão de microfone quanto a busca por voz do YouTube. Nenhum
  pacote desativado foi reativado; a causa do problema de pareamento não foi estabelecida.
- O firmware abriu a TV ao vivo na reinicialização completa medida. O proprietário manteve o comportamento de
  inicialização da Philips. Nenhum assistente de acessibilidade de Início/teclas foi ativado; a retomada da
  espera não foi testada separadamente.
- A proteção do OLED continuou ativada. O logotipo móvel da Philips dela foi dispensado pelo controle
  físico; teclas injetadas por ADB não o dispensavam de forma confiável.
- Depois de revogar as autorizações, desativar a depuração e reiniciar a TV, o verificador de porta fechada do
  repositório confirmou uma conexão recusada na porta 5555. Timeouts enquanto o Wi-Fi reconectava não foram
  contados como prova de fechamento.

## Limitações

Uma unidade e uma sessão. Não houve uso de vários dias, implantação em uma segunda unidade, execução completa
da restauração, matriz ampla de sintonizador/CEC/eARC, teste universal de transmissão nem medição de
desempenho. Registre o uso normal ao longo de vários dias e quaisquer pacotes que precisem ser reativados
antes de propor uma lista regular.
