> Tradução para o português do Brasil de [docs/devices/nettv-sei700ntv.md](../../devices/nettv-sei700ntv.md). Em caso de divergência, prevalece a página em inglês.

# NetTV SEI700NTV (SEI Robotics, Android 14): `pm disable*` é recusado, Início assumido via RoleManager e HomeKeyService

Relato de uma única sessão, conferido com boot a frio e reinicialização.

## Identifique o aparelho

| Campo | Valor |
|---|---|
| Tipo de aparelho | Smart Set-Top Box (STB de IPTV via WorldLink Nepal) |
| Nome de varejo | NetTV (`ro.product.model` `NETTV`) |
| Fabricante | SEI Robotics (`ro.product.manufacturer`), device `SEI700NTV`, hardware `amlogic` |
| Android | 14 (SDK 34), build `UKG3.250826.001.8426` |
| Launcher original | `np.com.geniussystems.android.atv.launcher` (`np.com.geniussystems.android.stb.launcher.MainActivity`, prioridade 3) |
| Pacote da TV ao vivo | `np.com.geniussystems.android.atv.livetv` |
| Rede | Wi-Fi (`wlan0`, RSSI -42 dBm); o Wi-Fi pertence a `android.uid.system:1000` |
| ADB | Porta TCP 5555 após um aviso; `ro.adb.secure=1` |

## O `pm disable-user` é recusado

Como no [waipu.tv Stick](waipu-tv-stick.md) e no Nokia Streaming Box 8000, o firmware SEI Robotics / Amlogic
recusa todo `pm disable-user --user 0`, `pm disable` e `pm disable-until-used` com
`Warning! This command is illegal!`.

O `/system/bin/pm` encaminha os comandos para `cmd package "$@"`, e a recusa é imposta dentro do
`PackageManagerService` modificado pelo fabricante.

O que funciona para restringir a telemetria em segundo plano sem desinstalar componentes do sistema:
`cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore`, seguido de `cmd appops write-settings`.

Aplicado a:
- `com.nes.bugreportsender` (telemetria de erros/falhas do fabricante)
- `com.nes.skywayclient` (gerenciamento remoto do aparelho pela SEI)
- `com.google.android.feedback` (feedback do Google)
- `com.google.android.tvrecommendations` (fileiras patrocinadas/de recomendação do Google TV)
- `com.nes.leanbacklauncher.partnercustomizer`
- `com.google.android.tvsetup.partnercustomizer`

Reverta com: `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND allow; cmd appops write-settings`.

Mantidos ativados:
`com.sei.hdmi.services` (entradas HDMI), `com.nes.blerc` (controle Bluetooth), `com.nes.tvglobalkeyhandler`,
`com.nes.remoteota.xihao`, `com.standard.irtvcontrol`, `com.dolby.android.audio.service`,
`np.com.geniussystems.android.atv.livetv` (NetTV Live TV) e `com.utsmta.app` (instalador de teste de fábrica,
compartilha o UID 1000, deixado intocado).

## Troca do Início

O launcher (tela inicial) original da operadora (`np.com.geniussystems.android.atv.launcher`) declara
`android:priority="3"` no seu intent-filter de HOME. Como o `pm disable-user` está bloqueado, ele não pode ser
desativado diretamente.

Caminho para assumir o Início:
1. **RoleManager:** o Android 14 gerencia o papel de Início padrão pelo RoleManager:
   ```sh
   cmd role add-role-holder android.app.role.HOME com.gathin.tvhome
   cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity
   ```
2. **`HomeKeyService` com `stock_home_redirect`:**
   Em `launcher/app/src/main/res/values/config.xml`:
   ```xml
   <string name="stock_home_redirect">np.com.geniussystems.android.atv.launcher</string>
   <bool name="restore_key_services">true</bool>
   ```
3. Ative o serviço de acessibilidade e conceda as permissões:
   ```sh
   settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService
   settings put secure accessibility_enabled 1
   pm grant com.gathin.tvhome android.permission.WRITE_SECURE_SETTINGS
   cmd notification allow_listener com.gathin.tvhome/.GuardRevival
   ```

**Teste de boot a frio:**
No boot, o `np.com.geniussystems.android.atv.launcher` inicializa brevemente a tela de abertura, e o
`HomeKeyService` o intercepta, trocando o foco em primeiro plano para `com.gathin.tvhome/.MainActivity` em cerca
de 1,3 segundo. Verificado via `logcat -b events -d | grep wm_set_resumed_activity`.

## Sensibilidade do clique dos botões do controle

A duração padrão de um toque nos botões do controle da TV (~400 ms por Bluetooth) fazia o `long_press_timeout`
padrão do Android (400 ms) interpretar cliques simples como toques longos, abrindo a Informação do app do sistema.

Corrigido por:
1. Aumentar o limite do toque longo:
   ```sh
   settings put secure long_press_timeout 600
   ```
2. `tile_menu`, para que um toque longo abra o menu de reordenação em vidro em vez das configurações do sistema. O
   launcher 3.3 e posteriores já vêm com ele ligado (`<bool name="tile_menu">true</bool>` no `config.xml`, e esta
   nota foi escrita dois dias antes daquela versão); em um build mais antigo, ative-o no `config.xml`, e em ambos
   os casos um tema pode desligá-lo com `"tile_menu": false` (`themes/README.md`, a tabela Keys).

## Barra superior e entradas

Como um Set-Top Box de IPTV sem portas físicas de entrada HDMI, o Android TV Input Framework só registra a
transmissão de TV ao vivo da operadora (`np.com.geniussystems.android.atv.livetv`). Em
`launcher/app/src/main/res/values/config.xml`:
- Defina `<bool name="show_inputs_pill">false</bool>` para ocultar o botão Inputs, redundante.
- Defina `<bool name="date_below_clock">true</bool>` para empilhar a data organizadamente abaixo do relógio ao usar o texto completo dos botões.

## DNS privado

O DNS privado do AdGuard funciona sem problemas:
```sh
settings put global private_dns_specifier dns.adguard-dns.com
settings put global private_dns_mode hostname
```
Sobrevive à reinicialização. Desfazer: `settings put global private_dns_mode opportunistic`.
