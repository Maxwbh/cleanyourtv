> Tradução para o português do Brasil de [examples/jvc-uk-4k-sadang/README.md](../../../../examples/jvc-uk-4k-sadang/README.md). Em caso de divergência, prevalece a página em inglês.

# JVC UK 4K Android TV: relato de um firmware mais novo

Um segundo firmware foi verificado em 2026-12-13 em uma única sessão. O Android informa
`UK 4K Android TV`; o proprietário confirmou a marca JVC, mas não conseguiu identificar o
modelo comercial. Este relato não estabelece que se trata de outro LT-58CA810.

| Campo | Valor observado |
|---|---|
| Plataforma | MTC `MTCMSD6886UK` / `sadang`, MediaTek `m7322` |
| Android / SDK | Android TV 11 / 30 |
| Firmware | `RTO8.260819.001`, incremental `16120097` |
| Código-fonte do launcher testado | `095b71ad`, apenas com configuração de recursos específica do aparelho |

A [lista de debloat](../../../../examples/jvc-uk-4k-sadang/debloat.txt) existente descreve um firmware anterior. O conjunto
completo de pacotes dela não foi aplicado a esta unidade, e isto não são vários dias de testes.

## Conexão e alterações de pacotes

Só a Depuração USB já anunciou o ADB de rede na porta 5555; nenhuma opção separada de Depuração
sem fio foi encontrada. Foi necessário um pedido de autorização na TV. O
timeout inicial da conexão desapareceu depois das verificações de Tailscale/rede do proprietário;
a causa exata não foi isolada.

Apenas o Feedback do Google (`com.google.android.feedback`), as fileiras de recomendações
(`com.google.android.tvrecommendations`) e o Início original
(`com.google.android.tvlauncher`) foram desativados. Essas mudanças sobreviveram a reinícios.
O TalkBack já estava desativado e não foi tocado. Os apps de streaming, o Chromecast, o
Assistente, o Freeview e o middleware da TV continuaram ativados.

A inspeção dos pacotes confirmou que `fusion.android.tv.demo` recebe
`TV_INPUT_BUTTON` e `CONNECT_INPUT` e inclui o pareamento de acessórios Bluetooth;
ele continuou ativado. O partner customizer expõe `tvlauncher.widget`, então também
continuou ativado. Os pacotes de fábrica/teste nunca foram abertos e foram ocultados
da grade do launcher substituto.

## Passagem do Início e ligar a TV

O launcher substituto foi instalado com sucesso e exibiu seis apps na dock:
Prime Video, Netflix, Disney+, ITVX, BBC iPlayer e Channel 4. O Início original
tinha prioridade 2. `cmd package set-home-activity` informou sucesso enquanto o HOME continuava
resolvendo para o launcher original; depois de confirmar que o substituto conseguia iniciar,
desativar o launcher original permitiu que o substituto fosse dono do Home.
O `setupwraith` estava instalado, mas não assumia o HOME, e continuou ativado.

O firmware abria `com.mediatek.wwtv.tvcenter` no boot mesmo com o substituto
definido como Home. Ativar só `power_on_home` não o redirecionou no reinício
testado, apesar de o HomeKeyService estar vinculado. As configurações de recursos que funcionaram em
`launcher/app/src/main/res/values/config.xml` foram:

```xml
<bool name="power_on_home">true</bool>
<bool name="power_on_home_always">true</bool>
<bool name="boot_to_live_tv">false</bool>
<bool name="key_filter">false</bool>
```

O HomeKeyService foi ativado com `HOME_KEY_SERVICE=1` ao rodar
`launcher/build-and-install.sh`; o InputKeyService não foi ativado. No reinício
seguinte, o log de eventos de activities mostrou primeiro a TV ao vivo, seguida automaticamente por
`com.gathin.tvhome/.MainActivity` sem tecla Início injetada. O proprietário também
confirmou a persistência após um reinício posterior com a depuração desligada. A retirada de energia a frio
não foi testada.

## Verificação e limitações

Capturas de tela da TV conferiram a dock, a grade de apps e o menu suspenso Inputs (HDMI 1-4,
Composite e Live TV). Listar uma entrada não é prova de um sinal HDMI ativo;
a reprodução física por HDMI não foi verificada. A TV ao vivo inicialmente mostrava No Signal.
O proprietário não relatou botões do controle com falha, confirmou que o volume mantido pressionado continuava
repetindo com o assistente ativado e relatou que o YouTube funcionou depois de um breve
crash. Nem todos os apps de streaming nem a reprodução por Chromecast foram testados individualmente.

Uma captura do launcher após o boot mostrou brevemente texto faltando e depois um quadro cinza em branco;
reiniciar o launcher restaurou a interface completa. A causa não foi isolada, então a
estabilidade da tela a longo prazo continua sem verificação. O build de release do
launcher testado, os testes unitários e o lint passaram antes do ajuste final dos recursos de inicialização.

No final, o proprietário revogou as autorizações de depuração e desligou a
depuração. `tools/adb-closed.py <tv ip>` confirmou que a porta 5555 recusava conexões tanto
antes quanto depois do reinício do proprietário. Nenhum serviço ADB era anunciado na
verificação de descoberta antes do reinício.
