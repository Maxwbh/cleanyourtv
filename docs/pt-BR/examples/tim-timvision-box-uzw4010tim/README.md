> Tradução para o português do Brasil de [examples/tim-timvision-box-uzw4010tim/README.md](../../../../examples/tim-timvision-box-uzw4010tim/README.md). Em caso de divergência, prevalece a página em inglês.

# TIM TIMVISION Box (uzw4010tim)

Set-top box Android TV 8.0 Oreo da Technicolor para a Telecom Italia (TIM) (`uzw4010tim`, placa `skipper_tim`, SoC Marvell Berlin BG4CT, 2 GB de RAM, 8 GB de Flash, sintonizador DVB-T/T2 integrado), com debloat e rodando o CleanYourTV.

Tudo é desativado com segurança com `pm disable-user`; nada é desinstalado das partições do sistema.

---

## Modos de operação: debloat completo vs. DTT híbrido

No TIM Box, `timvision.launcher` cumpre dois papéis distintos:
1. É o launcher (tela inicial) original do sistema da operadora (registrado com `category.HOME` em `priority=2`).
2. Ele hospeda o player de vídeo de TV ao vivo com aceleração por hardware para os canais digitais terrestres por antena (`com.canal.player.ui.tv.dvb.BoxPlayerV2Activity`).

O CleanYourTV oferece duas configurações:

### Opção 1: debloat completo (limpeza pura)
* **Como funciona:** `timvision.launcher` é desativado junto com todos os outros pacotes da operadora.
* **Tecla Início:** o CleanYourTV é o único launcher do sistema. O botão HOME do controle físico abre o CleanYourTV em 0ms.
* **TV ao vivo:** use apps de IPTV por streaming como o **OpenTV** (`app.opentv`, pré-configurado na posição 3 da dock) para assistir a canais de TV italianos pela internet.

### Opção 2: configuração DTT híbrida (manter a TV terrestre por antena)
* **Como funciona:** `timvision.launcher` continua ativado, para que o sintonizador de hardware e os canais DTT sintonizados funcionem normalmente.
* **Tecla Início:** como `timvision.launcher` tem prioridade HOME 2 no Android 8.0 Oreo, o botão Início abre o TIMVISION, a menos que seja redirecionado por um serviço de acessibilidade.
* **Abrir a TV:** a 4ª posição da dock abre a TV ao vivo diretamente (`timvision.launcher`).
* **Sintonia de canais:** o bloco **Sintonia DTT** (`com.technicolor.android.dtvscan.project`) permite sintonizar de novo os canais da antena.

---

## Configuração rápida

### 1. Ative o ADB no TIM Box
1. Abra *Impostazioni (Configurações)* → *Informazioni (Sobre)*.
2. Vá até *Build* e pressione **OK** no controle 7 vezes até o modo de desenvolvedor ser ativado.
3. Volte para *Opzioni sviluppatore (Opções do desenvolvedor)* e ligue **Debug USB**.
4. Encontre o endereço IP do box em *Impostazioni* → *Rete*.

### 2. Aplique a lista de debloat

A partir da raiz do repositório, no Linux ou macOS:
```bash
TV_HOST=<tv ip> tools/disable.sh examples/tim-timvision-box-uzw4010tim/debloat.txt
```

No Windows (PowerShell):
```powershell
tools\disable.ps1 examples/tim-timvision-box-uzw4010tim/debloat.txt -TvHost <tv ip>
```

### 3. Instale o launcher CleanYourTV

Para a **Opção 1 (debloat completo)**, desative o launcher original durante a instalação:
```bash
TV_HOST=<tv ip> STOCK_LAUNCHER=timvision.launcher launcher/build-and-install.sh
```

Para a **Opção 2 (DTT híbrido)**, mantenha `timvision.launcher` ativado para a reprodução pela antena:
```bash
TV_HOST=<tv ip> launcher/build-and-install.sh
```

---

## Desfazer tudo (restaurar)

Para restaurar todos os pacotes de fábrica e voltar ao launcher original da TIMVISION:

No Linux ou macOS:
```bash
TV_HOST=<tv ip> tools/restore.sh examples/tim-timvision-box-uzw4010tim/debloat.txt timvision.launcher
```

No Windows (PowerShell):
```powershell
tools\restore.ps1 examples/tim-timvision-box-uzw4010tim/debloat.txt -Stock timvision.launcher -TvHost <tv ip>
```

---

## Nota sobre instaladores automáticos em segundo plano

O firmware do TIM Box inclui `com.technicolor.app.ota` (ApplicationOta) e `com.google.android.partnersetup`. Esses serviços baixam de novo, silenciosamente e à noite, apps comerciais pré-instalados (Disney+, Mediaset Infinity, Paramount+/CBS, Hayu etc.) em segundo plano. A lista de debloat desativa os dois para manter o sistema limpo.
