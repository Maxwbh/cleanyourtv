> Tradução para o português do Brasil de [examples/sankey-smart-tv-hi3751v350/README.md](../../../../examples/sankey-smart-tv-hi3751v350/README.md). Em caso de divergência, prevalece a página em inglês.

# Sankey SMART_TV (CVTE, HiSilicon Hi3751V350), Android 12: notas

Um aparelho, um dia, debloat e o launcher (tela inicial) de referência. Settings → System info mostra só "Firmware version
20231115_180213_01", "Production model SMART_TV", Android 12, 4 núcleos e Mali-450; `tools/tv.py --probe` informa
`Hi3751V350` / `Hi3751V352E_DMO`, fabricante Hisilicon, e todos os apps ao redor da TV são `com.cvte.*`.

## Ligar o ADB

Não há tela de Developer options (Opções do desenvolvedor) nem número de Build para pressionar, e o Activity Launcher não encontra nenhuma activity
de desenvolvimento: os únicos apps de configurações são `com.cvte.settings` e `com.cvte.tv.setting`. O ADB está no menu de fábrica da CVTE:

1. Troque para uma fonte primeiro (TV ou HDMI). O menu não abre a partir do launcher.
2. Pressione **MENU** e depois **1 1 4 7** rapidamente.
3. **DEBUG → ADB ENABLE → ON**, depois saia com Voltar. Não toque em mais nada nesse menu.

`ro.adb.secure` está vazio: a porta 5555 responde sem o aviso "Allow USB debugging?", então qualquer pessoa na rede ganha um
shell enquanto ela está ligada. Desligue (**OFF**) no mesmo menu quando terminar e verifique com `tools/adb-closed.py <tv ip>`.

Abrir o menu desse jeito não ativou um modo de fábrica: `sys.factorymenu` continuou 0, `persist.sys.AgingMode` 0, e o
Play Services, a Play Store e o YouTube continuavam ativados após quatro reinicializações. O `com.cvte.fac.menu` roda desde o boot
de qualquer forma; ele aparece em `dumpsys meminfo`, com o menu aberto ou não. Nunca o inicie via ADB.

## Coisas que este firmware não tem

- **Sem página Informações do app e sem gerenciador de apps.** `android.settings.APPLICATION_DETAILS_SETTINGS` e
  `MANAGE_APPLICATIONS_SETTINGS` não resolvem para nada. O único jeito de desinstalar um app na TV é a grade Apps do
  launcher original, que é `com.stark.store/.ui.select.AppSelectActivity`, então mantenha o `com.stark.store` enquanto você
  usar o launcher original. Settings e Wi-Fi resolvem, para `com.cvte.settings`.
- **Sem FallbackHome.** `com.cvte.tv.launcher.space` é a única activity HOME: nunca a desative (as notas do Vision CVTE
  em `vision-2024vision43stv/` mostram o que acontece). `ro.crypto.state` é `unsupported`, mas o Android ainda inicia a tela Início
  antes do desbloqueio do usuário, então o launcher original (compatível com direct boot) é o que aparece ao ligar.
- **Dois intents de Home.** `ro.CVT_EN_COMMON_HOME_INTENT=1`: a tecla Início e o boot enviam `MAIN` + `HOME` +
  `COMMON_HOME`. `ro.CVT_EN_HOME_KEY_ENTER_TV=1`: Início pressionado na tela inicial original troca para a última fonte.

## O launcher de referência

Instale-o deixando o launcher original como está:
`launcher\build-and-install.ps1 -TvHost <tv ip> -StockLauncher none` (ou `STOCK_LAUNCHER=none`). Ele instala,
inicia e se torna o padrão para o `HOME` simples, e, desde a #2219, o filtro HOME dele lista `COMMON_HOME` ao lado de `HOME`,
então a tecla Início também chega a ele em um aparelho com `ro.CVT_EN_COMMON_HOME_INTENT=1`. Ao ligar, ainda abre o launcher
original, porque a activity Home do launcher não é compatível com direct boot.

No aparelho testado, a parte do ligar foi resolvida por um build local (uma activity Home compatível com direct boot
que espera em uma tela preta por `ACTION_USER_UNLOCKED` antes de ler as configurações) e depois escolhendo
o launcher com **Sempre** no seletor de tela inicial do Android uma vez. Isso é uma mudança no caminho da tela Início, acompanhada nas #1448
e #1201 em vez de estar aqui. A ausência da página Informações do app no firmware é a #1202.

O `config.json` desta pasta faz a pílula de **Entradas** abrir o seletor de fontes da própria TV (DTV, ATV, AV, HDMI 1-3):
as portas HDMI não estão registradas no TvInputManager, só a entrada de um app de IPTV está. Ele também oculta o System Tracing
(`com.android.traceur`), que aparece como um bloco e não pode abrir sem Developer options. Envie-o com
`TV_HOST=<tv ip> tools/theme.sh examples/sankey-smart-tv-hi3751v350`.

As capturas de tela funcionam também na tela inicial original, incluindo a pré-visualização da TV ao vivo.
