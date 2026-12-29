> Tradução para o português do Brasil de [docs/devices/philips-32e1s5900.md](../../devices/philips-32e1s5900.md). Em caso de divergência, prevalece a página em inglês.

# Philips 32E1S5900

Android TV de 32 polegadas do mercado chinês, vendida na China como 飞利浦 32E1S5900. Mesma família de placa da
[50PUF7099/T3](philips-50puf7099-t3.md) já listada, com uma imagem de software bem menor.

| | |
|---|---|
| Propriedade do modelo | `V560V2_CPDP1_0_5900` |
| Dispositivo / fabricante | `EBONY_V560` / `TPV` |
| SoC | HiSilicon Hi3751V560 (`Hi3751V560_TPV_EBONY`), armeabi-v7a, sem 64 bits |
| SO | Android TV 9, API 28, build `PPR1.180610.011` |
| Build | `Hi3751V560_TPV_EBONY-userdebug 9 PPR1.180610.011 eng.crossr.20251023.083343 dev-keys` (2025-10-23) |
| Fingerprint | `PHILIPS/Hi3751V560_TPV_EBONY/EBONY_V560:9/PPR1.180610.011/10230833:userdebug/dev-keys` |
| RAM / armazenamento | 2 GB / 32 GB (11 GB `/data`) |
| Serviços do Google | nenhum, nenhum pacote `com.google.*` instalado |
| Início original | `com.bestv.ott` (BestV / 百视通) |
| Pacotes | 116 no total, 0 desativados antes do trabalho |
| ADB | `ro.adb.secure` vazio, `service.adb.tcp.port=5555`, um único usuário |

## O que funcionou

Tudo passou pelos próprios scripts do repositório; nada foi feito à mão, exceto a leitura do estado.

1. `tools/disable.ps1` para os lotes de debloat (Windows, PowerShell 5.1, `adb` nativo via
   `TV_ADB_BINARY`; o `adb-shell` às vezes descartava saídas muito curtas, o binário nativo não).
2. `launcher/build-and-install.ps1 -TvHost <ip> -StockLauncher com.bestv.ott`, compilado do código-fonte com
   JDK 17 + Android SDK platform 34 + Gradle 8.9. A verificação do próprio script passou: o md5 do APK enviado
   coincidiu, `pm install -r` retornou `Success`, um `am start -W` separado retornou `Status: ok`,
   `cmd package compile -m speed` teve sucesso, `com.bestv.ott` foi desativado, e
   `cmd package set-home-activity` deixou o Início resolvendo para `com.gathin.tvhome/.MainActivity`.
3. Uma reinicialização com o launcher (tela inicial) como Início: a TV iniciou direto no novo launcher,
   `mResumedActivity = com.gathin.tvhome/.MainActivity`, o Wi-Fi reconectou sozinho, e
   `logcat -b crash` continuou vazio.

O proprietário então usou o controle remoto físico: Início, Settings, Voltar e Inputs funcionaram todos, então
nenhum assistente de teclas (`InputKeyService` / `HomeKeyService`) é necessário neste aparelho.

## Peculiaridades

1. **`com.bestv.ott` não está em `KNOWN_STOCK_LAUNCHERS`**, exatamente como na 50PUF7099/T3. A instalação
   precisa de `-StockLauncher com.bestv.ott` (`STOCK_LAUNCHER=com.bestv.ott` na versão em shell), caso
   contrário o launcher original continua ativado e pode voltar.
2. **Uma terceira tela inicial já estava instalada**: `com.glasstv.tvhome` v4.0.7, em `/data/app`, que é o
   launcher do cleanyourtv com um id de aplicativo antigo (o atual do repositório é `com.gathin.tvhome`
   v3.8). Ele foi desinstalado com `pm uninstall --user 0 com.glasstv.tvhome` (retornou `Success`) antes de o
   novo launcher ser instalado, então o seletor de HOME nunca apareceu.
3. **`com.dfm` reivindica HOME** (`/system/app/DFM`, v2.04, `ACCESS_SUPERUSER`, `CAMERA`, `RECORD_AUDIO`).
   É do tipo de fábrica: só foi lido com `dumpsys package`, nunca iniciado. Ele não tomou o Início depois da
   troca, mas quem desativar o launcher original deste aparelho deve esperar vê-lo no seletor de HOME.
4. 4. **O ES File Explorer é quem abre as entradas aqui.** O script de debloat se recusa a desativar o ES File
   Explorer (`com.estrongs.android.pop`) por padrão, e a própria mensagem dele diz por quê: "the TV opens its
   HDMI/AV inputs and channels with it, so with it disabled the launcher's input tiles do nothing" (a TV abre
   as entradas HDMI/AV e os canais com ele, então, desativado, os blocos de entrada do launcher não fazem
   nada). Confirmado nesta unidade: com ele mantido ativado, a pílula Inputs do
   launcher lista HDMI 1, HDMI 2 e HDMI 3. `HANDLERS_ALLOW=1` o desativa mesmo assim; espere uma pílula
   Inputs sem função.
5. **`power_on_home` e `boot_to_live_tv` não existem** como configurações neste firmware
   (`settings get global power_on_home` retorna `null`, o mesmo para `boot_to_live_tv` e
   `hdmi_one_touch_play`). Não há nenhuma opção "iniciar na TV ao vivo" para combater; o aparelho inicia no
   Início.
6. **O build é `userdebug` com `dev-keys` e `ro.adb.secure` vazio**, então a 5555 é um shell para
   qualquer coisa na rede local, sem nenhum aviso. Desligar o ADB pela rede no final não é opcional aqui.
7. **A pílula Settings abre o menu da Philips, não o do Android.** `android.settings.SETTINGS` resolve para
   `org.droidtv.settings/.setupmenu.SetupMenuActivity` (Picture / Sound / Connection / ECO / General /
   About), e o `com.android.settings` declara apenas `MAIN` + `LAUNCHER`, sem `LEANBACK_LAUNCHER`, então a
   grade do launcher nunca consegue listá-lo. As configurações do dispositivo (Developers options, idioma,
   data/hora, apps) são acessíveis com `adb shell am start -n com.android.settings/.Settings`, ou por um app de
   atalho de 19 KB que declara `LEANBACK_LAUNCHER` e encaminha para ele; foi o que esta unidade acabou tendo,
   então as configurações nativas são um bloco no Início. Nada no repositório precisa mudar por causa disso.
8. **O 当贝市场 (`com.dangbeimarket`) desinstalou o launcher pelo próprio gerenciador de apps.** Às 20:54 ele
   enviou `ACTION_DELETE` para `com.gathin.tvhome` (uid 10050), o que deixou o aparelho sem Início:
   `FallbackHome`, tela preta, `User unlocked but no home`, e todo `adb install` / `pm install` travava na
   etapa de commit (a sessão de instalação nunca terminava) até a TV ser reiniciada. A recuperação que
   funcionou: `pm enable --user 0 com.bestv.ott` para ter de volta uma imagem utilizável, `adb reboot`,
   `adb install -r` do launcher (retorna `Success` logo após a reinicialização),
   `cmd package set-home-activity` e depois `pm disable-user --user 0 com.bestv.ott` novamente. Os arquivos de
   tema ficam em `/sdcard/Android/data/com.gathin.tvhome/` e vão embora com a desinstalação, então é preciso
   enviar o tema de novo. Se um aparelho deste modelo mantiver o 当贝市场 para instalar APKs, fique longe das
   páginas 应用管理 / 卸载 / 一键清理 dele.

## Limites do que foi verificado

- Apenas uma reinicialização, e os três pacotes de loja/grade (`tv.fun.appstore`, `tv.fun.children`,
  `com.shafa.market`) foram desativados depois dessa reinicialização: foram verificados por captura de tela,
  não por reinicialização.
- O aparelho não foi usado por dias. Nada foi reativado porque nada quebrou.
- Dois caminhos de atualização foram abandonados de propósito (`tv.fun.tvupgrade`, `com.tpv.xmic.ota`); as
  atualizações de firmware agora precisam ser instaladas por sideload, e o `tv.fun.tvupgrade` é o que traria
  de volta a tela inicial da BestV.
- Temas: um tema de papel de parede foi enviado com `tools/theme.ps1` e removido do mesmo jeito, então o
  caminho dos temas está confirmado neste aparelho também. Um tema de quatro chaves do próprio proprietário
  (coleção de papéis de parede, dock fosca, botões só com ícone, biblioteca ligada) foi enviado por cima e
  aplicado (`md5` MATCH, `applied`); enviar um tema também limpa as escolhas de colunas/movimento feitas na TV,
  o que é esperado.
- A App library foi ligada tarde na mesma noite (`app_library: true` no tema) e verificada: a pílula
  "App library" aparece depois da última fileira da grade, e manter OK pressionado (ou a tecla Menu do
  controle) sobre um bloco agora oferece **Add to dock / Move / Remove from Home / App info**. Remover e
  adicionar de volta um app por ela não foi testado nesta unidade; só o menu em si.
- Não testado: os assistentes de teclas (`HOME_KEY_SERVICE` / `INPUT_KEY_SERVICE`),
  `power_on_home_always` e qualquer coisa que precise de root. Não existe nenhum pacote `com.google.*` aqui,
  então as opções relacionadas à Play são irrelevantes.
