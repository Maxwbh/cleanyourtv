> Tradução para o português do Brasil de [examples/rocktek-gx1/README.md](../../../../examples/rocktek-gx1/README.md). Em caso de divergência, prevalece a página em inglês.

# RockTek GX1

Testado em um RockTek GX1 (`UHD Google TV STB`), Google TV 14, firmware `UTT1.250214.001.C1.0.4_20251128`.

## Perfil do aparelho

- **Placa:** `HPR3A1325_4K` (plataforma Realtek RTD1325)
- **Fabricante:** SkyworthDigital (`SDT`)
- **RAM / armazenamento:** 4 GB LPDDR4 / 32 GB eMMC
- **Saída de vídeo:** 4K UHD físico (3840x2160) com tela de interface 1080p (1920x1080, densidade 320)

## Recursos preservados

- **Controle remoto do celular da Google TV:** `com.google.android.tv.remote.service` continua ativado. Você pode conectar o celular usando o app Google TV ou Google Home.
- **Indicador LED do painel frontal:** `com.sdt.demo.control` e `com.sdt.frontpanelledsservice` continuam ativados. A troca de modo e de cor do LED funciona normalmente.
- **Pareamento do controle:** `com.sdt.mecoolrcupair` e `com.sdt.globalkey` continuam ativados.
- **Dolby Audio:** `com.dolby.android.audio.service` continua ativado.

## Troca de Início

O launcher (tela inicial) original da Google TV é o `com.google.android.apps.tv.launcherx`.
O assistente de primeira configuração é o `com.google.android.tungsten.setupwraith`.
Os dois só foram desativados depois que o `com.gathin.tvhome` foi instalado e confirmado como o Início padrão ativo após uma reinicialização.

Antes de aplicar o `setupwraith`, verifique qual pacote é dono da rede Wi-Fi salva com `dumpsys wifi | grep -o 'cname=[^ ]*'`. O `tools/disable.sh` e o `disable.ps1` se recusam a desativá-lo enquanto ele for dono dessa rede; primeiro esqueça o Wi-Fi e conecte de novo nas Configurações da TV.

## Botões do controle

O botão de engrenagem das Configurações envia o keycode 83 do Android (`KEYCODE_NOTIFICATION`).
O `HomeKeyService` trata esse keycode e abre as Configurações da TV diretamente. Instale com `HOME_KEY_SERVICE=1` (ou `-HomeKeyService` no PowerShell) e depois envie o `config.json` desta pasta.
