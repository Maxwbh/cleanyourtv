> Tradução para o português do Brasil de [docs/devices/hisense-55u8g.md](../../devices/hisense-55u8g.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 55U8G (Q0506): identificadores e handler original de Entradas

Uma Hisense 55U8G dos EUA, identificada pelo dono, foi inspecionada em outubro de 2026. Isto acrescenta
identificadores de varejo/fornecedor ao relato de plataforma relacionado; não é uma lista de desativação
de pacotes testada por vários dias.

| Identificador | Valor observado |
|---|---|
| Modelo de varejo | Hisense 55U8G |
| Modelo / dispositivo do produto no ADB | `SmartTV 4K FFM` / `huangshan` |
| Android | Android TV 10 / SDK 29; build `QTG3.200902.001` |
| System Message Software / Extended Version | `V0000.01.00U.Q0506` / `D01` |
| Prefixo do código de serviço em System Message | `55U6FUA`, não o modelo de produto do ADB |
| Home original inspecionada | `com.google.android.tvlauncher`, `7.7.15-968255986-f`, código `1010943512` |

A versão do software do fornecedor e o ID de build do Android são campos separados. Leia o primeiro
nas configurações normais de System Message, não em um menu de fábrica/serviço; não publique o código
de serviço completo.

A tela Início original era `com.google.android.tvlauncher/.MainActivity`. A ação
`com.android.tv.action.VIEW_INPUTS` resolvia para
`com.google.android.tvlauncher/.inputs.InputsPanelActivity`. A tela Início original continuou
ativada/padrão na configuração inspecionada. Isso corrobora a dependência de provedor de entradas do
perfil existente; não prova que outro launcher não consiga fornecer o próprio handler.

Uma troca comum da tela Início preferida não manteve o botão Início físico no substituto durante testes
anteriores da v2.6 modificada localmente. É uma observação de escopo limitado, não uma reprodução
contra o upstream atual.

O [perfil huangshan SmartTV 4K FFM / US U9DG](../../../examples/hisense-smarttv-4k-ffm/debloat.txt)
compartilha identificadores de plataforma. A lista completa de desativação e os apps pré-instalados
regionais dele não foram validados nesta 55U8G. Mantenha o aviso existente sobre SmartSense/AIoT
atribuído àquele relato; nenhuma falha de recuperação foi reproduzida aqui.

Nesta unidade, a inspeção de pacotes associou `com.hisense.remoteupgrade` à integração de conexão
Bluetooth do controle remoto e `com.vt.tv.usbota` a um serviço de atualização por arquivo local. Essas
observações não provam que os papéis de atualizador pela rede da TV sejam intercambiáveis nem
justificam desativar qualquer um dos pacotes.
