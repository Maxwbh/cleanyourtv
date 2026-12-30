> Tradução para o português do Brasil de [docs/devices/samsung-c71kw-200.md](../../devices/samsung-c71kw-200.md). Em caso de divergência, prevalece a página em inglês.

# C71KW-200 (AT&T Osprey): ressalva sobre atualização da operadora e verificação do launcher

Verificado em um set-top box Android TV físico em 2026-10-21. O box já tinha
uma tela Início substituta funcionando e pacotes desativados por escolha do dono. Este relatório cobre
uma atualização no lugar para a main do upstream
[`3e996739`](https://github.com/Gathin23/cleanyourtv/commit/3e996739ce0b470b51c1c438bf5d0559d1c9e7eb),
incluindo um reinício. Ele não fornece uma lista de pacotes a desativar nem estabelece a
passagem inicial do launcher da operadora no firmware de fábrica.

## Dispositivo

| Campo | Valor observado |
|---|---|
| Hardware | Samsung C71KW-200 / AT&T TV Osprey |
| Android / API | `11` / `30` |
| ABI | `armeabi-v7a` |
| Firmware | `RTT4.250301.001.release-r-sam-25Q3.2-refresh-cert-1` |
| Patch de segurança | `2025-06-05` |

Os detalhes do dispositivo e do firmware já foram compartilhados na
[discussão #254](https://github.com/Gathin23/cleanyourtv/discussions/254).
A validação anterior do launcher está registrada no
[PR #412](https://github.com/Gathin23/cleanyourtv/pull/412); as verificações abaixo
descrevem o código-fonte mais novo e não modificado do app do upstream.

## Tomada de controle pela atualização da operadora na configuração anterior

Como registrado na [discussão #254](https://github.com/Gathin23/cleanyourtv/discussions/254),
a atualização da operadora instalou a interface DIRECTV `34.4.9.255`, retomou a preferência de Home
e reiniciou o box depois que as verificações anteriores de Home/reinício haviam passado.
O atualizador e o instalador observados foram `com.att.ngc.swdl.service` e
`com.directv.tv.vplinstaller`.

O dono aprovou a desativação desses dois pacotes, mantendo desativada a tela Início da operadora
`com.directv.tv.dtvlauncher`. A tela Início substituta persistiu no reinício
seguinte. O Google Play continuou ativado.

**Contrapartida:** essa escolha pausa as atualizações automáticas de firmware do fabricante. Ela registra
uma decisão informada neste firmware, não uma recomendação universal para o Osprey
nem um perfil de debloat testado por vários dias. As verificações de atualização do launcher abaixo
preservaram a política de pacotes existente.

A configuração anterior manteve `com.att.ngc.remote.service`,
`com.att.ngc.remote.settings`, `com.uei.quicksetsdk.directv`, serviços de Bluetooth/HDMI,
teclado, Play e os serviços obrigatórios do Google. Outra interface da operadora,
`com.att.tv.openvideo`, foi observada; o nome sozinho não estabelece que seja
seguro desativá-la.

## Build e configuração

O código-fonte e os recursos do app do launcher eram byte a byte os do upstream. Apenas o
`versionCode` local foi elevado acima do build instalado anteriormente, e a
chave de assinatura existente foi mantida. O pacote continuou `com.gathin.tvhome`;
não houve desinstalação nem redefinição de dados do app. Nenhum PR de desempenho não mesclado nem correção
local do launcher entrou neste build.

Seis favoritos na dock e a ordem salva nativa colocam 25 apps na grade. O
layout e os efeitos foram definidos pelo `config.json` externo do tema, usando
estas chaves suportadas; os padrões compartilhados não precisam de mudanças:

```json
{
  "columns": 6,
  "rows_below_dock": 2,
  "fill_dock": false,
  "animations": true,
  "reduced_motion": true,
  "advanced_effects": false,
  "dock_title": true,
  "dock_row": true,
  "reorder_button": true,
  "show_stats": true,
  "sky_intensity": 100,
  "wallpaper": false,
  "module_cards": false,
  "app_library": false
}
```

Os valores de `dock_apps` e `hidden_apps` específicos do app também foram mantidos. Nenhum
serviço de teclas de acessibilidade nem novo mapeamento de botão do controle foi ativado nesta execução.

## Verificações no box

- Todas as 25 posições esperadas de apps, os limites esquerdo e direito da dock e
  pressionamentos repetidos de Home foram verificados com eventos de D-pad injetados.
- O Reorder apps nativo moveu o VLC uma posição, salvou e manteve essa mudança
  após uma reinicialização a frio do launcher. A mudança então foi desfeita e salva. Todas as 25
  posições originais foram verificadas novamente após o reinício completo.
- Abrir o VLC pelo bloco e voltar com Home funcionou.
- Com o VLC na frente, uma notificação artificial de redução de memória `RUNNING_LOW` foi
  enviada ao launcher. A tela Início voltou com os blocos. Isto
  verifica o caminho de recuperação, não o desempenho sob pressão natural de memória.
- Após reiniciar, a tela Início ainda era resolvida para `com.gathin.tvhome/.MainActivity`.
  O APK instalado correspondia ao build assinado, o tema externo e o conjunto de pacotes
  desativados estavam inalterados, e o buffer de crashes não tinha crash do launcher.

Para verificações automatizadas de reordenação, use entrada de D-pad. Nesta sessão, um toque
injetado na pílula Reorder deixou o foco na grade; um evento de D-pad seguido de
Home restaurou o foco nos blocos. As verificações de reordenação concluídas acima usaram eventos de D-pad
do começo ao fim, inclusive para selecionar a pílula Reorder.

O Settings do Android deixou a tela Início classificada como processo em primeiro plano nesta unidade, então o
ActivityManager recusou um pedido de trim `BACKGROUND`. A verificação de trim concluída
usou `RUNNING_LOW` com o VLC na frente.

Na automação de reinício, `sys.boot_completed=1` veio antes de uma janela Home em foco.
Espere também o launcher ser retomado e a janela dele ganhar foco. Não houve
comparação pareada da latência de boot a frio.

O mesmo código-fonte do app passou em 134 testes JVM de release, no lint de release com zero erros
e no build de release; a suíte Python do upstream passou em todos os 206 testes.

## Acompanhamento do dono (21 de outubro)

- O dono confirmou que trocar as pilhas do controle restaurou o comportamento esperado
  de volume e energia. O problema anterior e não resolvido com o controle normal está
  resolvido; isso não valida de forma independente o controle por HDMI-CEC.
- No uso normal, o dono relatou exibição confiável do painel por AirPlay com
  áudio simultâneo pela TV. Este é um relato do dono daquela sessão,
  não um teste de resistência medido nem um teste de reprodução de conteúdo protegido.

## Escopo

Esta foi uma verificação de atualização do launcher neste firmware e configuração. Pressionamentos longos
no controle físico, reprodução/DRM de provedores de streaming, voz, CEC, transmissão (casting),
mudanças de pacotes durante uma reordenação ativa e os caminhos opcionais de papel de parede, cartão de
módulo e biblioteca de apps não foram retestados durante as verificações automatizadas do
launcher. Observações posteriores do dono estão identificadas separadamente acima. As escolhas
existentes de operadora e pacotes foram preservadas; nenhuma nova orientação sobre desativar pacotes
decorre destas verificações.

Feito com ajuda de IA (Codex); as verificações em execução foram feitas no box físico.
