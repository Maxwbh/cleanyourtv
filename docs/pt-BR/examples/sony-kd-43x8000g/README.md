> Tradução para o português do Brasil de [examples/sony-kd-43x8000g/README.md](../../../../examples/sony-kd-43x8000g/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KD-43X8000G

- **Modelo:** Sony BRAVIA KD-43X8000G (região APAC, `BRAVIA_ATV3_4K_PA`)
- **Placa / SoC:** MediaTek quad-core (família MT5891 / MT5893)
- **Build do firmware:** `BRAVIA_ATV3_4K_PA-user 9 PTT1.190515.001.S54 672201 release-keys`
- **Versão do Android:** Android TV 9 (API 28, Pie)

## Notas

- **Launcher original:** `com.google.android.tvlauncher`.
- **Fallback embutido:** `com.sony.dtv.settings.system.FallbackHome` em `SonySystemSettings.apk` reivindica `android.intent.category.HOME` com prioridade -1000. Se algum launcher de terceiros não iniciar, o Android cai direto nas configurações do sistema, sem bootloop.
- **Dono do Wi-Fi:** `dumpsys wifi` confirma `cname=android.uid.system:1000`. O Wi-Fi pertence ao sistema Android, então desativar o assistente de configuração ou fazer o debloat não derruba a conectividade de rede.
- **Entradas de TV e HDMI:** todas as entradas HDMI 1-4, o canal de retorno de áudio (ARC) e o sintonizador são tratados por `com.sony.dtv.tvx` e `com.sony.dtv.tvinput.*`, que ficam intocados. O menu Inputs do launcher de referência lê a lista de entradas do hardware e os rótulos HDMI-CEC diretamente.
- **Tecla Action Menu do controle:** `com.sony.dtv.scrums.action` (`TvDotAction.apk`) fica ativado. Ele registra o `TvDotActionKeyReceiver` para tratar o botão físico ACTION MENU do controle e desenhar a sobreposição de configurações de imagem e som.
- **Teclado:** o Gboard original (`com.google.android.inputmethod.latin`) pode ser desativado se um IME Leanback alternativo (como o LeanKey Keyboard, `org.liskovsoft.androidtv.rukeyboard`) estiver instalado.
- **Impacto na memória:** cerca de 100 MB de RAM disponível recuperados depois de desativar o launcher original e os daemons comerciais B2B em segundo plano.
