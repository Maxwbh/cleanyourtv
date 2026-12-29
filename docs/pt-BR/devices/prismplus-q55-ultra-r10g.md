> Tradução para o português do Brasil de [docs/devices/prismplus-q55-ultra-r10g.md](../../devices/prismplus-q55-ultra-r10g.md). Em caso de divergência, prevalece a página em inglês.

# PRISM+ Q55 Ultra 2026 (R10G): redirecionamento da tela Início original e verificações de reinicialização

A configuração de um dono, verificada em 2026-10-31 e depois de uma reinicialização normal em 2026-11-01. Isto
é uma nota de aparelho, não uma lista de debloat testada por vários dias.

| Item | Observado neste aparelho |
|---|---|
| Modelo comercial | PRISM+ Q55 Ultra 2026, série Q-Ultra |
| Modelo informado | `R10G` |
| Fabricante | MOKA |
| SO | Google TV / Android 14, API 34 |
| Build do firmware | `UKR1.260612.001` |
| Conexão | Wi-Fi |
| Home original | `com.google.android.apps.tv.launcherx/.home.HomeActivity` |

A [lista do Q65 Ultra R10G](../../../examples/prismplus-q65-ultra-r10g/debloat.txt) descreve um modelo irmão no
`UKR1.251010.001`. Ela não foi aplicada por inteiro a este Q55. Em especial,
`com.google.android.apps.tv.launcherx` e `com.google.android.tungsten.setupwraith` continuaram ativos durante
toda esta configuração. Nenhum dos dois foi desativado para testar se este firmware inicializaria sem ele.

## Home e o controle físico

A consulta da tela Início original continuou resolvendo para a tela Início do Google TV. O CleanYourTV funcionou pelo
redirecionamento `HomeKeyService` que já existe, em vez de se tornar o componente HOME original resolvido.
Estas configurações já existentes foram usadas juntas:

```json
{
  "stock_home_redirect": "com.google.android.apps.tv.launcherx",
  "key_filter": true,
  "power_on_home_always": true
}
```

Veja a [orientação sobre launcher e teclas do controle](../launcher.md#teclas-do-controle) para ativar o assistente; a
configuração sozinha não ativa o serviço de acessibilidade. O `InputKeyService` não foi ativado. O tratamento
de entrada original da TV foi mantido.

Com o filtro de teclas inicialmente desligado, a tela Início parecia funcionar antes da reinicialização, mas os
toques do dono na tela Início física voltaram para a tela Início original do Google depois dela. Depois de ativar o filtro de
teclas e `power_on_home_always`, o dono abriu o YouTube e confirmou que um toque na tela Início, e depois mais dois,
continuavam no CleanYourTV. Manter Volume Up pressionado ainda aumentava o volume continuamente. Essas
configurações foram mudadas juntas, então o teste não isola qual delas corrigiu a volta para a original.

A configuração inicial usou o launcher de referência em `57c00a4`, compilado a partir do código-fonte. Mudanças
posteriores de clima e qualidade do ar foram feitas em um launcher pessoal separado. A verificação final de
reinicialização usou esse build pessoal com as mesmas configurações de Home, não um APK upstream sem
modificações. Nenhum código nem binário do launcher pessoal faz parte desta nota.

## Observações da limpeza

Os seguintes pacotes selecionados foram desativados pelas ferramentas protegidas do repositório e continuaram
desativados depois da reinicialização inicial:

```text
com.android.adservices.api
com.android.federatedcompute.services
com.android.ondevicepersonalization.services
com.google.android.feedback
com.android.tv.feedbackconsent
com.realtek.leanbacklauncher.partnercustomizer
android.autoinstalls.config.google.gtvpai
```

São observações de sessão, não uma lista recomendada de vários dias. Uma limpeza posterior escolhida pelo dono
também desativou apps não usados. Depois da reinicialização, o firmware reativou AI Caption
(`com.mk.tv.caption`), Meeting Mode (`com.apps.biz.mt`), Gallery (`com.mk.tv.gallery`), YouTube Music
(`com.google.android.youtube.tvmusic`) e FastCast (`com.creative.fastscreen.tv`). Ocultar os blocos deles no
launcher não determinou que esses pacotes continuassem desativados.

Os serviços de TV/entrada/sintonizador, Play Store e Play services, suporte a Bluetooth/controle, voz,
transmissão/AirPlay e atualizações de firmware foram mantidos. Manter um pacote não significa que a função dele
tenha sido testada.

## Resultados verificados e limitações

- O dono confirmou a tela Início, o botão físico Input/source e a imagem e o som da TV ao vivo pela antena depois da
  última reinicialização normal. A antena usava uma porta USB.
- Toques repetidos na tela Início física e Volume Up mantido pressionado foram verificados como descrito acima.
- Nenhuma falha do launcher aparecia no buffer de falhas na verificação final da instalação.
- A depuração foi fechada antes da reinicialização, e a porta TCP 5555 voltou a recusar conexões depois. O
  dono informou ter concluído os passos pedidos de revogação de autorização e reinicialização.
- A reprodução por HDMI, o HDMI-CEC, o ARC, a transmissão de ponta a ponta, a operação por voz e vários dias de
  uso normal não foram verificados. Nada é afirmado sobre outro firmware.

Os backups originais de pacotes/configurações e o registro de recuperação gerado pela ferramenta foram
guardados em privado. Para desfazer o redirecionamento da tela Início, desligue o assistente de Home do CleanYourTV
nas configurações de acessibilidade do Android, sem mexer em outros serviços de acessibilidade; os pacotes de
Home original e de configuração já estão ativos. Use a lista registrada com o
[procedimento de restauração](../restore.md) do repositório para desfazer as mudanças nos pacotes.
