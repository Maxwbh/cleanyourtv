> Tradução para o português do Brasil de [docs/devices/sharp-32fi4ea.md](../../devices/sharp-32fi4ea.md). Em caso de divergência, prevalece a página em inglês.

# Sharp 32FI4EA / AQUOS-TVE19G (Android TV 11)

Relato inicial de dispositivo para duas televisões Sharp 32FI4EA informadas pelo dono. Ambas informam `AQUOS-TVE19G` e Android 11 pelo ADB.

- Aparelho A: build `RTOB.250806.001`, incremental `13890547`.
- Aparelho B: build `RTOB.240311.001`, incremental `11556578`.
- Data do teste: 2026-10-21. O dono confirma que os dois aparelhos foram reiniciados e os apps testados.

Vários dias de uso normal ainda não foram documentados. Estas são notas iniciais do dispositivo, não uma lista de debloat reutilizável e verificada.

## Launcher e pacotes da TV

- HOME original: `com.google.android.tvlauncher/.MainActivity`.
- HOME substituta: `com.gathin.tvhome/.MainActivity` (launcher de referência v2.4, compilado com SDK alvo 34).
- TV ao vivo: `com.mediatek.wwtv.tvcenter`.
- Entrada de TV: `com.mediatek.tvinput`.
- Serviço de TV: `com.mediatek.tv.service`.

No aparelho A, selecionar a HOME substituta não bastou para sobrepor o launcher original. O substituto foi instalado e aberto com sucesso antes de desativar o launcher original. Mantenha o launcher original instalado, com os dados dele, para recuperação. O `com.google.android.setupwraith` foi mantido; ele não apareceu como manipulador de HOME durante a inspeção.

A dock foi configurada com YouTube, Netflix, Plex, Prime Video e TV 2 Play. A resolução da HOME, o acesso a Settings e o menu de entradas foram verificados nos dois aparelhos. O menu de entradas listava HDMI 1-3, Component, Composite e Live TV; isso não estabelece o funcionamento do sinal HDMI nem do HDMI-CEC. Nenhum assistente de acessibilidade foi necessário para a HOME.

## Pacotes de fato desativados nesta configuração

Os seguintes foram desativados com `pm disable-user --user 0`, não desinstalados:

- Os dois aparelhos: `com.google.android.tvlauncher` - launcher original, só depois de verificar o substituto.
- Os dois aparelhos: `fusion.android.tv.demo` - app de loja/demonstração em `/system/app/UMCShopMode`.
- Os dois aparelhos: `com.google.android.feedback` - componente de feedback.
- Só o aparelho A: `tv.anoki.acr.controller` - controlador de ACR; ausente no aparelho B.

Estes nomes de pacotes registram o que foi mudado, não são uma recomendação para rodar um comando de desativação em massa em outro firmware. Os componentes do Freeview já estavam desativados antes destas mudanças e não são atribuídos a esta configuração. `com.google.android.tvrecommendations` foi mantido, inclusive suas atividades relacionadas a notificações.

## Funcionalidades preservadas e limites do teste

Os apps de streaming, a Google Play Store e os serviços, o Chromecast, o Assistant, os componentes de atualização do sistema, os serviços de TV/entradas, o teclado e os componentes de Bluetooth foram mantidos. Manter não implica que transmissão (casting), controle por voz ou instalação de firmware tenham sido testados de forma independente.

O dono confirmou a reprodução de streaming e os botões físicos Home, Input, Netflix e YouTube no aparelho A e depois confirmou o reinício e o teste de apps nos dois aparelhos. Os botões físicos de atalho não foram confirmados separadamente no aparelho B. Nenhuma falha que exigisse reativar pacotes foi relatada nestas verificações iniciais. Não se afirma nenhuma melhoria de desempenho medida nem estabilidade de longo prazo.

O DNS privado do AdGuard também foi configurado e validado pelo Android nos dois aparelhos como preferência doméstica opcional. Não faz parte das mudanças de pacotes nem é requisito para este launcher.

## Recuperação

Salve as configurações originais e o estado de pacotes ativados/desativados de cada aparelho antes de fazer mudanças. Reative um pacote alterado com `adb shell pm enable --user 0 PACKAGE`. Para restaurar a tela inicial original, reative `com.google.android.tvlauncher` e selecione `com.google.android.tvlauncher/.MainActivity` como HOME. Prefira o estado original registrado a ativar todos os pacotes indiscriminadamente.

Uma lista testada em `examples/` pode vir depois de vários dias de uso normal e de mais confirmações dos recursos de TV mantidos.
