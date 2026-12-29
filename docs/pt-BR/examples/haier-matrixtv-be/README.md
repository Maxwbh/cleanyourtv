> Tradução para o português do Brasil de [examples/haier-matrixtv-be/README.md](../../../../examples/haier-matrixtv-be/README.md). Em caso de divergência, prevalece a página em inglês.

# Haier MatrixTV BE (Google TV 14)

Um Haier MatrixTV BE no firmware `UKNV.260313.001` foi verificado de 31 de outubro a 1º de novembro de 2026.
Foi um teste curto com uma reinicialização, não um teste de vários dias. O proprietário relatou que a tela Início,
o streaming, a TV ao vivo, o HDMI, o Wi-Fi e os botões físicos do controle usados abaixo estavam
funcionando depois da limpeza. A lista de pacotes e o launcher (tela inicial) CleanYourTV funcionaram neste
aparelho.

| Arquivo | Finalidade |
|---|---|
| `debloat.txt` | Os oito pacotes da TV que ela desativa, e a linha do HaiCast deixada comentada para o espelhamento; escolhas e notas de restauração |
| `config.json` | Quatro apps no dock e os dois mapeamentos de botões físicos do controle |

A tela Início original é `com.google.android.apps.tv.launcherx`; a TV ao vivo é
`com.mediatek.wwtv.tvcenter`. O script de instalação só desativa a tela Início original depois que o launcher
substituto inicia. A lista não desativa a TV ao vivo, os serviços de HDMI/entrada, o pareamento do
controle, a Play Store, a busca por voz, o Chromecast nem as atualizações de firmware.
O proprietário manteve o TV Housekeeper. O HaiCast/Miracast foi desativado por escolha do proprietário
e está comentado na lista; descomente-o se você nunca espelha uma tela. O Chromecast ficou ativado,
mas a transmissão (casting) em si não foi testada separadamente.

## Aplicar e desfazer

Execute os comandos a partir da raiz do repositório. Primeiro, verifique se
`com.google.android.tungsten.setupwraith` é dono de alguma rede Wi-Fi salva: desativá-lo
pode remover essa rede e cortar o ADB. O Wi-Fi conectado continuou utilizável no aparelho testado.
Mantenha o caminho de recuperação da própria TV disponível antes de mudar a Home.

```bash
TV_HOST=YOUR_TV_IP tools/disable.sh examples/haier-matrixtv-be/debloat.txt
INPUT_KEY_SERVICE=1 TV_HOST=YOUR_TV_IP launcher/build-and-install.sh
TV_HOST=YOUR_TV_IP tools/theme.sh examples/haier-matrixtv-be
```

A última linha envia o dock e os mapeamentos de teclas de exemplo. Um tema enviado substitui o tema
anterior; o proprietário usou uma cópia particular de `themes/scenes` com esses mapeamentos e
`dock_glass: true` para o visual final.

Para restaurar o estado registrado dos pacotes e da tela Início, desligue o InputKeyService do CleanYourTV nas
configurações de Acessibilidade da TV e depois execute:

```bash
TV_HOST=YOUR_TV_IP tools/restore.sh examples/haier-matrixtv-be/debloat.txt com.google.android.apps.tv.launcherx
```

A tela Início original é passada explicitamente porque é desativada por `launcher/build-and-install.sh`, não por
`debloat.txt`. Caso contrário, o serviço pode continuar filtrando teclas mesmo depois que a tela Início original
voltar. O registro de recuperação particular do aparelho de teste também cobre os poucos apps escolhidos
pessoalmente que não estão nesta lista compartilhável.

## Teclas físicas do controle

Estes resultados vieram do controle real e de um observador de teclas temporário do Android, que foi
removido depois da medição. Só os eventos Linux não bastavam: dois botões têm o mesmo scancode do Android,
mas keycodes do Android diferentes.

| Botão | Evento bruto neste aparelho | Tecla Android | Resultado testado |
|---|---|---|---|
| TV | `MSC_SCAN 000c006f`, Linux `KEY_BRIGHTNESSUP` / scan 225 | Scan 225 no mapeamento do launcher | Abre `com.mediatek.wwtv.tvcenter` (TV ao vivo) |
| Engrenagem de Configurações | `MSC_SCAN 000c009f`, Linux `KEY_UNKNOWN` | `KEYCODE_NOTIFICATION` (83), scan 240 | Abre o painel de configurações rápidas do CleanYourTV |
| Botão de três linhas | `MSC_SCAN 000c0071`, Linux `KEY_UNKNOWN` | `KEYCODE_3D_MODE` (206), scan 240 | Diferente da engrenagem; deixe sem mapear aqui |

**Não** mapeie o scan 240 do Android para Configurações ou TV ao vivo: a engrenagem e o botão de três linhas
o usam. A configuração que funciona mapeia o keycode 83 para
`com.gathin.tvhome/.QuickSettingsActivity` e o scan Linux 225 para a TV ao vivo em
`app_keys`. `settings_key_panel: true` também está definido. Um mapeamento para a ação
`settings` abria as Configurações completas da TV em vez do painel rápido enquanto o
InputKeyService era o assistente ativo.

Com o InputKeyService filtrando teclas, manter o Volume + ou − pressionado movia o volume
apenas um passo neste aparelho. `consume_volume_keys: true` foi testado e não
restaurou a repetição ao manter pressionado. O proprietário escolheu manter os atalhos de TV e
Configurações funcionando e apertar o Volume repetidamente. Desligar o assistente de teclas restaura
a repetição, mas remove esses dois atalhos.

O chip Home Settings na tela foi corrigido separadamente na build local do launcher do proprietário para
respeitar `settings_key_panel`. Essa correção de uma linha no launcher não
está nesta pasta de lista de TV; no launcher upstream sem modificações, o chip
ainda abre as Configurações completas da TV. O mapeamento da engrenagem física acima funciona com
o launcher upstream e a configuração de exemplo.

## Outras observações

- A nova tela Início continuou selecionada depois de uma reinicialização. O Haier TV+ /
  `com.haier.launcher.haiermatrix` foi reativado pelo firmware durante essa
  reinicialização e foi desativado de novo a pedido do proprietário. Pode ser preciso conferir de novo
  depois de futuras reinicializações; ele não é a tela Início original do Google TV.
- O launcher abriu o YouTube e a Netflix pelo dock, o HDMI 1 e a TV ao vivo
  pelas Entradas, e as Configurações e o Wi-Fi pela barra superior.
- `com.release.aryzaptv` foi desativado na execução inicial, mas apareceu ativado
  em uma verificação posterior, então sua persistência é desconhecida e ele é excluído aqui.
  Um jogo instalado pelo usuário também foi desativado por escolha pessoal e excluído.
- O TalkBack já estava desativado antes da limpeza e não está nesta lista.

## Segunda unidade testada: HRT31EUF / jordan

Um segundo Haier MatrixTV BE, produto HRT31EUF, dispositivo jordan, rodando Android 14 / API 34
e firmware UKNV.260313.001 foi limpo em 27 de outubro de 2026. Depois de vários dias de uso,
o proprietário confirmou em 2 de novembro que a tela Início, a TV ao vivo/HDMI, os botões do controle e os apps
mantidos estavam funcionando. Estas observações se aplicam a esta unidade; elas não substituem as medições
de teclas do controle da primeira unidade nem as escolhas de recursos preferidas acima.

- A tela Início substituta continuou selecionada ao longo de uma reinicialização e abriu ao ligar.
  Início, Input/fonte, Configurações, o atalho do YouTube e o Volume + mantido pressionado funcionaram sem
  nenhum assistente de teclas de acessibilidade ativado ou vinculado. Isso difere da configuração com
  assistente da primeira unidade; não ative os mapeamentos dela automaticamente em todo aparelho.
- Uma rede salva sem uso pertencente ao setupwraith foi esquecida pelas Configurações antes
  de desativá-lo. A conexão Wi-Fi ativa, pertencente ao sistema, foi mantida. Verifique antes o dono de
  cada rede salva; desativar o setupwraith apaga as redes que são dele.
- `com.haier.oemtabprovider` voltou ativado depois da reinicialização e foi deixado ativado.
  `com.google.android.katniss` também foi encontrado ativado depois; a causa não foi estabelecida
  e ele foi deixado ativado. Nenhum dos dois deve ser descrito como persistentemente desativado aqui.
- `com.haier.launcher.haiermatrix` e `com.google.android.marvin.talkback` já estavam
  desativados antes desta limpeza. O estado inicial deles foi preservado, em vez de contados
  como pacotes recém-desativados. Isso difere da observação do Haier TV+ da primeira unidade.
- As atualizações de firmware, as atualizações do controle, a Play Store/Services, o teclado, o
  pareamento Bluetooth, os serviços de TV/entrada e o HaiCast foram mantidos. Outras escolhas de
  apps/recursos diferiram da primeira unidade e não são adicionadas à lista de desativação compartilhada
  por este relato.
- A TV ao vivo, `com.mediatek.wwtv.tvcenter/.nav.TurnkeyUiMainActivity`, nunca foi desativada.
  O bloco dela estava inicialmente escondido pela configuração `hidden_apps` do launcher substituto;
  removê-la dali restaurou o bloco. A TV ao vivo abriu tanto pelo bloco quanto pelas Entradas;
  o HDMI abriu o player de passthrough do sistema. Conteúdo de TV/HDMI protegido pode produzir
  capturas de tela vazias, então a activity em foco/retomada foi conferida em vez disso.
- O Reezn (`com.rmedia.rplayer`) parou de funcionar enquanto o DNS privado do AdGuard estava ativado.
  Depois que o filtro de DNS foi removido em 28 de outubro, o catálogo carregou e o proprietário
  confirmou que o app voltou a funcionar. O Reezn continuou instalado e ativado o tempo todo.
  Nenhuma análise de domínios bloqueados nem teste controlado de reativação foi feito, então a causa
  exata não está confirmada. Esta é uma observação de compatibilidade, não um procedimento de
  configuração de DNS.

A depuração foi desativada e a TV reiniciada depois do trabalho. Recusas explícitas de conexão
foram verificadas na porta do ADB e na porta anterior da Depuração sem fio. Este relato da segunda
unidade não inclui identificadores pessoais, nomes de rede, endereços, logs brutos nem capturas de tela.
