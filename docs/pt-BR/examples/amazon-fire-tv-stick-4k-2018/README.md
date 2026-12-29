> Tradução para o português do Brasil de [examples/amazon-fire-tv-stick-4k-2018/README.md](../../../../examples/amazon-fire-tv-stick-4k-2018/README.md). Em caso de divergência, prevalece a página em inglês.

# Fire TV Stick 4K (2018): notas adicionais de configuração

Testado em AFTMM (`mantis`), Fire OS 6.7.1.1 (NS6711), Android 7.1.2,
SDK 25. Estas notas descrevem a sessão de outro proprietário, encerrada em 2026-11-12;
elas não substituem os testes mais longos das unidades anteriores em [debloat.txt](../../../../examples/amazon-fire-tv-stick-4k-2018/debloat.txt).
Não se afirma nada sobre persistência após reinício ou vários dias nesta sessão.

## Limpeza conservadora

Apenas o subconjunto a seguir da lista existente foi desativado, em pequenos lotes.
O proprietário conferiu o Início físico, a navegação direcional e a reprodução de vídeo
entre os lotes e confirmou funcionamento normal depois que todos os 13 estavam desligados.
As descrições seguem a lista existente, não medições em nível de pacotes de rede.

| Pacote | Finalidade registrada na lista |
|---|---|
| `com.amazon.client.metrics.api` | API de métricas do cliente |
| `com.amazon.metrics.api` | API de métricas |
| `com.amazon.tv.fw.metrics` | Métricas do framework do Fire TV |
| `com.amazon.wirelessmetrics.service` | Métricas de rede sem fio |
| `com.amazon.perfcollection` | Coleta de desempenho |
| `com.amazon.dp.logger` | Registro de logs |
| `com.amazon.ceviche` | Pipelines de coleta de dados |
| `com.amazon.tv.developer.dataservice` | Dados de personalização de conteúdo |
| `com.amazon.kso.blackbird` | Sincronização de publicidade |
| `com.amazon.sneakpeek` | Prévias patrocinadas |
| `com.amazon.hybridadidservice` | Serviço de ID de publicidade |
| `com.amazon.tv.easyupgrade` | Promoções de upgrade de aparelho |
| `com.amazon.device.sale.service` | Campanhas de venda |

O Início original, a Appstore (`com.amazon.venezia`, `com.amazon.tigris`),
`com.amazon.hedwig`, `com.amazon.franktvinput`, `com.amazon.tifobserver` e
`com.amazon.imp` continuaram ativados. Voz, transmissão, serviços de entradas/controle remoto,
apps de streaming e atualizações de firmware foram mantidos. Este é um relato de sessão,
não uma nova lista testada por vários dias. A lista existente inteira faz escolhas
mais amplas, incluindo apps e serviços opcionais; não a aplique esperando apenas
o subconjunto acima.

Use as ferramentas existentes de desativação/restauração com a lista que você escolher e guarde o
registro de backup. Os comandos Apply e Undo da lista existente estão no cabeçalho dela.
Para recuperar um pacote relatado individualmente:

```sh
TV_HOST=<tv ip> python3 tools/tv.py 'pm enable --user 0 com.amazon.client.metrics.api'
```

Substitua apenas o pacote que está sendo restaurado. Espere pelo menos 10 segundos depois de uma
ativação/desativação antes de qualquer reinício combinado separadamente.

O launcher deste repositório precisa de SDK 26 e não é instalado neste stick com SDK 25; não reduza o minSdk dele.

## Falhas de conexão ADB

Algumas novas conexões ADB em Python fecharam antes da autenticação, incluindo os erros de
socket 10053/10054 do Windows. Desligar e ligar a depuração ADB no stick restaurou o
acesso durante esta sessão. Uma conexão autenticada então conseguiu fazer várias
operações. Evite loops rápidos de reconexão; mantenha a conexão para operações
relacionadas quando o cliente permitir.

A instalação manual bem-sucedida de um app não estabelece que o transporte ADB está
saudável. Pedidos de captura de tela foram omitidos durante o diagnóstico, mas não se
comprovou que capturas de tela causavam as falhas. Em vez disso, foram usadas a inspeção da hierarquia da interface e verificações
com o controle físico. Nenhuma atualização do sistema nem contorno de proteção foi necessário.
Pare se as permissões ou a compatibilidade do aparelho recusarem uma operação.
