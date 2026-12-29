> Tradução para o português do Brasil de [docs/devices/xiaomi-mi-box-s-2nd-gen-android14.md](../../devices/xiaomi-mi-box-s-2nd-gen-android14.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi TV Box S (2nd Gen, `MiTV-AFKR0` / `jaws`): notas sobre o Android 14

Notas de solução de problemas e testes sem root coletadas no **Xiaomi TV Box S (2nd Gen)** (`MiTV-AFKR0` / `jaws`, 2 GB de RAM) rodando Android 14 (build `UKG3.250107.001.V816.0.1.0.UZFAABX`).

Estas notas cobrem a troca do launcher (tela inicial), a ordem dos serviços de acessibilidade e os limites dos testes com shell sem root. Para a lista de pacotes, veja [`examples/xiaomi-mi-box-s-2nd-gen/`](../../../examples/xiaomi-mi-box-s-2nd-gen/).

## 1. Manter o `launcherx` ativado para o acesso a notificações

No Android 14, desativar `com.google.android.apps.tv.launcherx` remove o `NotificationListenerService` vinculado dele (`TvNotificationListenerService`), o que pode fazer o sistema mostrar a caixa de diálogo de acesso a notificações ausente ao voltar para a Início ou ao despertar.

Se você quer manter o acesso a notificações ativo e ainda usar o CleanYourTV como tela inicial do dia a dia, deixe o launcher original ativado e instale com os dois serviços de teclas:

```powershell
launcher\build-and-install.ps1 -TvHost <tv-ip> -StockLauncher none -HomeKeyService -InputKeyService
```

Depois defina `stock_home_redirect` na configuração do seu launcher como `"com.google.android.apps.tv.launcherx"`, para que o `HomeKeyService` redirecione as aberturas da tela Início original de volta para o CleanYourTV.

## 2. Confira de novo a ordem de `enabled_accessibility_services` depois de reinstalar

Reinstalar `com.gathin.tvhome` por cima de serviços de acessibilidade em execução pode inverter a ordem das entradas em `settings get secure enabled_accessibility_services` (foi observada a inversão de `HomeKeyService:InputKeyService` para `InputKeyService:HomeKeyService`).

Depois de qualquer reinstalação ou atualização, verifique se os dois serviços estão ativados, vinculados com `capabilities=8` e na ordem esperada:

```sh
settings get secure enabled_accessibility_services
settings get secure accessibility_enabled
dumpsys accessibility
```

Esperado:

- `enabled_accessibility_services` = `com.gathin.tvhome/.HomeKeyService:com.gathin.tvhome/.InputKeyService`
- `accessibility_enabled` = `1`
- Os dois serviços listados em `Bound services:` com `Crashed services:{}`

## 3. Limites dos testes no Android 14 sem root

- **`cmd dreams start-dreaming` exige root.** Chamar `adb shell cmd dreams start-dreaming` como shell (`uid 2000`) falha com `SecurityException: Must be root to call Dream shell commands`. Para testar a reprodução ao vivo da proteção de tela e o comportamento de despertar para HOME com o Aerial Views sem root, abra a activity de pré-visualização do próprio Aerial Views (`Test screensaver settings` / `.ui.screensaver.TestActivity`) a partir da tela principal dele.
- **A `DispatchActivity` do launcher original não é exportada para o shell.** No Android 14, `com.google.android.apps.tv.launcherx/.coreservices.bootmode.DispatchActivity` não pode ser iniciada diretamente via `adb shell am start` a partir do `uid 2000`. Em vez disso, verifique o comportamento de redirecionamento ao despertar por transições reais de despertar/HOME e pelo `logcat`.
