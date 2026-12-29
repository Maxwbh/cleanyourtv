> Tradução para o português do Brasil de [examples/koryo-smart-tv-hi3751v553/README.md](../../../../examples/koryo-smart-tv-hi3751v553/README.md). Em caso de divergência, prevalece a página em inglês.

# Koryo 55" 4K Smart TV (CVTE TP.HV553.PC821B, HiSilicon Hi3751V553)

Notas sobre o debloat e a otimização de uma Koryo Smart TV 4K de 55 polegadas montada em uma placa da Guangzhou Shirui (CVTE) com um chipset HiSilicon "bigfish".

```
Model:              SMART_TV (Koryo 55" 4K LED, model ID CS343254)
Board:              CVTE TP.HV553.PC821B
SoC:                HiSilicon Hi3751V553 (ARM Cortex-A53 quad-core, Mali-450 GPU)
Panel:              BOE HV550QUB-N5A (3840x2160, 60 Hz)
RAM:                850 MB usable / 1 GB physical (low_ram)
Storage:            8 GB eMMC flash
Android:            7.0 (API 24, NRD90M release-keys, build 20190306_160824, display 20180808_165024)
Stock Launcher:     com.cvte.tv.launcher.fall (NebulaFallActivity)
Live TV / Inputs:   com.cvte.tv.setting/.TvSettingActivity
```

---

## Resumo de desempenho

Antes do debloat, a TV tinha engasgos severos na interface e encerramentos em segundo plano por falta de memória, com apenas **67 MB a 75 MB** de RAM livre.

Depois de aplicar esta lista de debloat:
- **A RAM livre subiu para ~200 MB a 220 MB** (um aumento de ~300% na memória disponível).
- A navegação na interface do sistema e a resposta ao controle ficaram instantâneas.
- A Google Play Store oficial funciona sem esgotar a memória do sistema.

---

## Comandos de otimização

### 1. Backup completo do aparelho
Antes de modificar o estado dos pacotes, crie um registro completo de todos os pacotes e configurações:
```bash
adb shell pm list packages -f > backup/packages.txt
adb shell pm list packages -d > backup/disabled.txt
adb shell getprop > backup/getprop.txt
```

### 2. Aplique a lista de debloat
Use o script de desativação do repositório para desativar o bloatware em segundo plano por meio de chamadas seguras `pm disable-user --user 0`:
```bash
# Linux / macOS
TV_HOST=<tv ip> tools/disable.sh examples/koryo-smart-tv-hi3751v553/debloat.txt

# Windows PowerShell
.\tools\disable.ps1 -TvHost <tv ip> examples\koryo-smart-tv-hi3751v553\debloat.txt
```

### 3. Google Play Store oficial
A Google Play Store oficial (`com.android.vending`) vem pré-instalada como pacote de sistema (`/system/priv-app/Google_Play_Store/Google_Play_Store.apk`). Se ela não estiver visível de imediato na tela inicial, abra-a uma vez para iniciar o login na conta Google:
```bash
adb shell am start -n com.android.vending/com.google.android.finsky.tvmainactivity.TvMainActivity
```
Digite suas credenciais do Google na tela usando o controle da TV para baixar ou atualizar apps de TV diretamente.

---

## O que fazer e o que não fazer (crítico)

### NÃO FAÇA
- **NÃO tente gravar Android 8, 9 ou ROMs customizadas**: esta placa CVTE usa drivers de kernel HiSilicon V553 personalizados e parâmetros de painel LVDS/V-by-One para o T-CON BOE `HV550QUB_N5A`. Gravar firmware Android TV genérico ou ROMs de terceiros vai inutilizar permanentemente o controlador de vídeo.
- **NÃO desative `com.cvte.tv.ucservice` nem `com.cvte.tv.appstore`**: o launcher original depende de `com.cvte.tv.ucservice` para verificação de pacotes e abertura de intents de aplicativos. Desativar qualquer um desses pacotes faz o launcher travar com uma exceção não tratada sempre que qualquer bloco de app é selecionado.
- **NÃO desative `com.cvte.tv.launcher.fall` nem `com.cvte.directboot.application`**: 
  - Nesta placa, `com.android.server.policy.TVWindowManagerBase` fixa o envio dos botões físicos do controle (Home e Source) através do framework personalizado da CVTE.
  - Se o launcher original for desativado, o botão físico Source do controle deixa de abrir o seletor de entradas HDMI/AV, e a seleção de entrada fica inacessível.
  - Mantenha o launcher original ativado; a economia de memória vem de desativar os daemons em segundo plano, não a casca do launcher.
- **NÃO inicie nem desative pacotes de teste de fábrica** (`com.cvte.fac.menu`, `com.cvte.gaochuang.factory.at`): iniciá-los pode ligar uma flag persistente de modo burn-in de fábrica na NVRAM que não pode ser facilmente redefinida pelo ADB.
- **NÃO use `pm uninstall`**: use sempre `pm disable-user --user 0`. Pacotes de sistema desinstalados não podem ser restaurados sem uma restauração de fábrica ou uma regravação de partição.

### FAÇA
- **MANTENHA os serviços de hardware intactos**: mantenha `com.cvte.tvservice` e `com.cvte.tv.setting` ativados; eles controlam a troca entre HDMI 1/2, as entradas AV, a proporção de imagem e os drivers de hardware de áudio.
- **TROQUE de entrada pela tela inicial original**: use o bloco Source na tela ou a tecla Source do controle físico para escolher entradas HDMI, e use o botão **Back** (Voltar) para fechar o menu de entradas.
- **INSTALE APKs ARMv7 de 32 bits**: o SoC HiSilicon Hi3751V553 roda em modo de 32 bits (`armeabi-v7a`). APKs de 64 bits (`arm64-v8a`) vão falhar na instalação com `INSTALL_FAILED_NO_MATCHING_ABIS`.
