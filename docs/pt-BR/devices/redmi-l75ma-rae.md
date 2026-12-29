> Tradução para o português do Brasil de [docs/devices/redmi-l75ma-rae.md](../../devices/redmi-l75ma-rae.md). Em caso de divergência, prevalece a página em inglês.

# Redmi Smart TV A75 2025 energy edition (L75MA-RAE): assumindo a tela Início no firmware de 2026

Testado em uma Redmi Smart TV A75 2025 energy edition, vendida na China como L75MA-RAE; modelo interno
`MiTV-ASTP0` (codinome `mulan`), Android 9 / API 28, firmware `26.3.17.OS3.0.101.0.PSTAATV`
(era HyperOS, 2026-03), Amlogic, 2 GB de RAM. **Somente 32 bits**: `ro.product.cpu.abilist` é
`armeabi-v7a,armeabi`, então apps só arm64 (Tubi, Red Bull TV, Rakuten TV) não instalam. A tela Início original
é `com.mitv.tvhome/.MainActivityUserMode`. Lista de debloat:
[`examples/xiaomi-mitv-astp0/debloat.txt`](../../../examples/xiaomi-mitv-astp0/debloat.txt) (este aparelho é a unidade com firmware 2026 dela).

Este registro cobre o debloat mais o que foi preciso para tornar um launcher (tela inicial) de terceiros
utilizável como a tela inicial de fato neste firmware de 2026. A metade do debloat sozinha funciona
exatamente como na mais antiga
[`examples/xiaomi-mitv-astp0`](../../../examples/xiaomi-mitv-astp0/debloat.txt).

## O que falhou e por quê

- `cmd package set-home-activity --user 0 com.ts.launcher/com.gathin.tvhome.MainActivity` imprime
  `Success`, mas HOME ainda resolve para `com.mitv.tvhome`. Diferente da MiTV-AETP0 e da MiTV-MFTP0
  (onde a build com o application ID `com.ts.launcher` virou a tela Início e sobreviveu a uma reinicialização),
  esta build de 2026-03 não aceita mais esse ID: resolver HOME para ele cai em
  `android/com.android.internal.app.ResolverActivity`.
- Deixar a tecla Início passar e redirecionar depois também não funciona: o framework adia qualquer
  abertura de activity de categoria HOME de terceiros (incluindo componente explícito) até o launcher
  original assentar por completo; foram medidos 4,5 s de PatchWall na tela antes de a abertura adiada
  rodar, com as animações desligadas. `window_animation_scale 0` não muda isso.
- O adiamento não é a restrição de abertura em segundo plano do MIUI: um `am start` pelo shell do mesmo
  componente no mesmo momento é instantâneo. Ele só se aplica a aberturas de categoria HOME (e foi visto
  uma vez em uma abertura explícita posterior enquanto a tela inicial original ainda estava assentando).
- O `appops` não tem operação `AUTO_START`, `APP_AUTO_START` nem `START_ANY_ACTIVITY` neste firmware,
  então as concessões no estilo MIUI de `launcher/build-and-install.sh` não fazem nada aqui.

## O que funciona: consumir a tecla, abrir por componente explícito

As mudanças em HomeKeyService, GlobalHomeActivity e ServiceRepair abaixo são patches locais do proprietário; não fazem parte do launcher deste repositório.

O `HomeKeyService` (HOME_KEY_SERVICE=1) recebe a tecla HOME do controle antes de o sistema resolvê-la.
Dois patches locais em `launcher/`:

1. O ramo `KEYCODE_HOME` consome a tecla (retorna true) e abre a `MainActivity` por **componente
   explícito** (`new Intent(this, MainActivity.class)` em vez da intent de categoria HOME). Se o serviço
   for desvinculado, a tecla passa para o sistema e a tela Início resolve para o launcher original, então a TV
   nunca perde o botão Início.
2. `openHome()` usa o mesmo componente explícito, sem um atraso por flag de animação.

O resultado: apertar Início cai no novo launcher na hora, sem o flash do PatchWall.

## Chegando ao launcher original quando quiser

Abrir `com.mitv.tvhome/.MainActivityUserMode` diretamente a partir de um app é negado:
ele exige a permissão de nível signature `com.mitv.tvhome.permission.HOME_STATE` (`dumpsys package`
mostra `prot=signature`), e a negação acontece igualmente para intents explícitas e implícitas, mesmo
com o chamador em primeiro plano. O `am start` pelo shell passa por cima (uid 2000); um app não consegue.

O caminho que funciona: um pequeno app-ponte (instalado como pacote próprio, sem ícone nem rótulo) abre
`com.ts.launcher/com.gathin.tvhome.GlobalHomeActivity`, uma activity `Theme.NoDisplay` que chama
`performGlobalAction(GLOBAL_ACTION_HOME)` na instância do serviço de acessibilidade. A ação global Home do
framework executa a resolução de HOME sozinha: não precisa da permissão HOME_STATE e cai no launcher
original, que o sistema ainda prefere. A partir do PatchWall, a tela Início volta por meio do serviço de teclas.
As duas direções são instantâneas.

## Mantendo o serviço de teclas vivo

- O Android tira os serviços de acessibilidade da lista de ativados quando o app sofre force-stop, e este
  firmware ainda por cima limpa `enabled_accessibility_services` ao longo da espera por meio de um
  desvínculo normal. Dois patches locais mantêm o `ServiceRepair` eficaz:
  1. `onUnbind` deixa de descartar o registro de reparo (a limpeza da espera chega como um desvínculo,
     então descartar o registro ali anula o reparo).
  2. `ServiceRepair.restore()` adiciona o `HomeKeyService` incondicionalmente em vez de confiar no
     registro das preferências.
- `pm grant com.ts.launcher android.permission.WRITE_SECURE_SETTINGS` mais
  `restore_key_services: true` no `config.json` do launcher ativam o reparo; abrir a
  `MainActivity` (à mão, pela lista de apps do launcher original, ou a partir de um receiver
  `BOOT_COMPLETED`) grava então o serviço de volta na lista de ativados.
- `dumpsys deviceidle whitelist +com.ts.launcher` e
  `am set-standby-bucket com.ts.launcher ACTIVE` reduzem as chances de o processo ser encerrado em
  primeiro lugar.

## Diversos

- Anúncio na inicialização: `settings put system boot_ad_switch 0` (veja o cabeçalho do debloat).
- A TV coloca o Wi-Fi para dormir na espera; o ADB de rede fecha a cada ciclo de energia e precisa ser
  reativado em 账号与安全 -> ADB 调试.
- `input keyevent 3` pelo shell **não** passa pela filtragem de teclas de acessibilidade, então cai no
  launcher original mesmo quando o serviço está vinculado; teste a tecla Início com o controle de verdade.
- Sideloads: o YouTube TV instala a partir do base + splits `config.armeabi_v7a` via
  `pm install-create`; a Netflix instala, mas o serviço rejeita o aparelho não certificado (tanto
  11.0.1 quanto 8.3.11); o Pluto TV precisa do XAPK completo (base + `armeabi_v7a` + splits de recursos);
  o APK só com o base trava ao inflar `androidx.media3.ui.PlayerView` com um
  `Resources$NotFoundException`. O Pluto TV funciona; a verificação de região passou em uma saída de
  datacenter fora dos EUA, então a disponibilidade regional é mais frouxa do que a tela de erro do app
  sugere, mas confira o seu próprio nó de saída.
