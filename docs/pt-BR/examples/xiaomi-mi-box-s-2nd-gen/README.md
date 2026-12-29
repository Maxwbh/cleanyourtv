> Tradução para o português do Brasil de [examples/xiaomi-mi-box-s-2nd-gen/README.md](../../../../examples/xiaomi-mi-box-s-2nd-gen/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi Box S 2ª geração (MiTV-AFKR0) — variantes validadas

Lista padrão: [`debloat.txt`](../../../../examples/xiaomi-mi-box-s-2nd-gen/debloat.txt) (desative `launcherx` e `setupwraith` somente depois que o CleanYourTV for dono do Início).

## RTT0.211222.001.683 (mapa do controle europeu)

Validado em **MiTV-AFKR0** / **jaws**, **Google TV 11**, build **`RTT0.211222.001.683`**, 2 GB de RAM, controle Xiaomi
(`Vendor_2717_Product_32b9.kl`). As entradas **737/772** no cabeçalho de `debloat.txt` documentam o keycode **190**
para o YouTube; no **683** o mesmo controle usa **scancodes** — não copie às cegas as linhas `app_keys` do 737.

### Pacotes extras (típicos para SmartTube + mapa de controle personalizado)

| Pacote | Por quê |
| --- | --- |
| `com.xiaomi.android.tvsetup.partnercustomizer` | Tratador de atalhos original; desative ao usar `app_keys` do CleanYourTV com **InputKeyService** / **HomeKeyService** |
| `com.google.android.youtube.tv` | Opcional: desative ao usar o SmartTube (`org.smarttube.stable`) |
| `com.netflix.ninja` | Opcional: desative se não usar |

### Instalação do launcher

```powershell
$env:TV_HOST = '<box-ip>'
cd launcher
powershell -ExecutionPolicy Bypass -File .\build-and-install.ps1 -TvHost $env:TV_HOST -InputKeyService -HomeKeyService
```

O mapeamento do controle para este build está em [`launcher-config.example.json`](../../../../examples/xiaomi-mi-box-s-2nd-gen/launcher-config.example.json). Envie os
mesmos `app_keys` na **sua própria** pasta de tema (copie antes um tema de `themes/` — o `manage.py` se recusa a gravar
em `examples/`), ou embuta as teclas em `launcher/app/src/main/res/values/config.xml` antes do `build-and-install`.

### Controle (`app_keys` — build 683, `Vendor_2717_Product_32b9.kl`)

| Botão | Scancode(s) | Exemplo de destino |
| --- | --- | --- |
| Netflix | 240, 416 | Crunchyroll (`com.crunchyroll.crunchyroid`) |
| YouTube | 425, 426 | SmartTube estável (`org.smarttube.stable`) |
| Prime | 207 | Max (`com.wbd.stream`) |

Confirme os scancodes na sua unidade: `tools/tv.py 'getevent -lt'` (aperte antes OK no controle se ele estava dormindo).

Ordem de instalação: **primeiro o launcher**, depois desative `com.google.android.apps.tv.launcherx` e
`com.google.android.tungsten.setupwraith` (veja `debloat.txt`). Se o `disable.sh` pular o setupwraith porque o Wi‑Fi foi
salvo durante a configuração, reconecte a rede nas Configurações ou use `FORCE_SETUPWRAITH=1` sabendo que a senha pode
ser pedida de novo.

Aplique a lista com `TV_HOST=<box-ip> tools/disable.sh examples/xiaomi-mi-box-s-2nd-gen/debloat.txt` (mesmas regras de
ordem do cabeçalho do arquivo).

### Continuam funcionando após uso prolongado (683)

Wi‑Fi, Chromecast, Google Assistente, SmartTube, atalhos por scancode com o partnercustomizer desativado.

## RTT0.211222.001.767 (unidade adicional)

Testado no Xiaomi TV Box S (2ª geração), **MiTV-AFKR0 / jaws**, **Android 11 (SDK 30)**,
build **`RTT0.211222.001.767 release-keys`**, a partir do Windows 11. A configuração inicial foi testada em
2026-10-24, com verificações dos atalhos do controle físico em 2026-11-11. Veja o [relato de compatibilidade #1459](https://github.com/Gathin23/cleanyourtv/discussions/1459).
Este relato não valida cada pacote opcional da lista de debloat compartilhada.

### Home e Wi-Fi salvo

O novo launcher só passou a ser dono do Início depois que `com.google.android.apps.tv.launcherx` e
`com.google.android.tungsten.setupwraith` foram ambos desativados. Antes de desativar o assistente, uma rede salva
antiga que pertencia ao setupwraith foi esquecida; a rede ativa pertencia a Configurações/sistema e continuou
disponível. Confira **todas** as redes salvas, não só a ativa, e mantenha a proteção do assistente de
configuração. Home, Wi-Fi e o estado dos pacotes desativados aplicado sobreviveram ao teste inicial de reinício.

### Botões dedicados do controle

Depois de um reinício posterior, o Início ainda funcionava, mas os quatro atalhos dedicados de apps não. O log
GlobalKey da Xiaomi recebeu os toques em Netflix e Prime e depois informou que `startAppByLauncherX()` não
conseguiu tratar o destino. O launcher original estava desativado.

| Botão | Keycode Android ou scancode Linux observado | Tratamento testado |
| --- | --- | --- |
| Netflix | Keycode 193 (`BUTTON_6`) | Abertura direta do app com `app_keys` |
| Prime Video | Keycode 194 (`BUTTON_7`) | Abertura direta do app com `app_keys` |
| YouTube | Scancode 425 (`KEY_PRESENTATION`) | Abertura direta do app com `app_keys` |
| Todos os apps | Scancode 216 (`KEY_CHAT`, mapeado para `ALL_APPS` no layout de teclas do aparelho) | Não mapeado no CleanYourTV do upstream (testado apenas com um build local do launcher) |

Apenas o **InputKeyService** foi ativado neste teste; o HomeKeyService não foi necessário. O pacote
partnercustomizer da Xiaomi continuou ativado. Os quatro botões foram confirmados com o controle físico.
Para os três primeiros botões, use os mapeamentos de pacote existentes em `app_keys`, com
`scan:425:<target-package>` para o YouTube. Confirme os códigos na unidade real antes de copiá-los.

O destino de Todos os apps foi implementado em uma **personalização local**. Este relato não afirma que o
upstream aceite essa ação personalizada nem que um mapeamento apenas por pacote abra a biblioteca de apps do
upstream. Mantenha o assistente de teclas ativado em Acessibilidade, confira se está vinculado e teste de novo
os botões reais depois de um reinício ou de atualizações do launcher. Uma parada forçada pode desativar o
assistente de acessibilidade do launcher. Confira também a repetição ao manter a tecla pressionada ao ativar um
serviço de filtragem em outra unidade.

### Ethernet por USB

Ativar a Depuração USB deixou o adaptador Ethernet USB indisponível nesta unidade, então a configuração usou
Wi-Fi com o adaptador desconectado. Depois de desativar a depuração, reiniciar e reconectar o adaptador, a
reprodução pela Ethernet funcionou com o Wi-Fi desativado. Verifique a Ethernet de novo depois da manutenção e
feche o ADB pela rede conforme descrito no prompt principal.

A reprodução por streaming e a busca por voz foram confirmadas. O Chromecast foi mantido ativado na
configuração inicial, mas **não foi testado** nesta unidade.

## UKG3.250107.001.V816.0.1.0.UZFAABX (observação do controle no Android 14)

Uma unidade MiTV-AFKR0 / `jaws` informou Android 14 (SDK 34), build
`UKG3.250107.001.V816.0.1.0.UZFAABX`, em 2026-12-20. Foi uma única sessão de configuração
com um reinício, não um uso prolongado de vários dias, e não valida a lista de debloat
compartilhada neste firmware.

O botão físico YouTube do controle Xiaomi produziu `KEY_PRESENTATION`, mapeado por esta
unidade para o keycode Android 190 (`BUTTON_3`). Antes do reinício, com o InputKeyService
ativado, a entrada `190:com.google.android.youtube.tv` de `app_keys` abria o YouTube.
Depois do reinício, o serviço continuava ativado e vinculado. Com o InputKeyService ativo,
manter uma tecla de volume pressionada avançava o volume apenas um passo. O botão físico
Netflix funcionou. Prime Video e outros botões dedicados não foram conferidos neste build do
Android 14.
