> Tradução para o português do Brasil de [docs/devices/toshiba-55m550.md](../../devices/toshiba-55m550.md). Em caso de divergência, prevalece a página em inglês.

# Toshiba 55M550 (Índia): Android 11, Hisense songshan, MediaTek m7632 — o que o firmware faz

Uma unidade, observada durante uma única sessão de configuração em 2026-12-28, com várias reinicializações por
software. Isto registra o comportamento do firmware, não uma lista de debloat testada por vários dias; a lista de
pacotes deste aparelho está em [`examples/toshiba-55m550/`](../../../examples/toshiba-55m550/debloat.txt), e nada aqui
a substitui.

O Android identifica o aparelho como `Toshiba TV with MIC`, Android 11 / SDK 30, device `songshan`
(`songshan_emT_FFM`), SoC `m7632` (MediaTek MT9612, quad Cortex-A55, Mali-G52), kernel 4.19.116+,
firmware `RTT2.220118.001` / `01.03.05.04`, ~1,8 GB de RAM utilizável. A
[Toshiba 55M550LP](../../../examples/toshiba-55m550lp/README.md) (Malásia) e as unidades Hisense FFM compartilham a placa
`songshan_emT_FFM` em outros firmwares — trate as notas abaixo como o comportamento deste build, não da placa.

O bootloader informa estar bloqueado (`ro.boot.flash.locked=locked`, `ro.boot.verifiedbootstate=green`,
`ro.boot.veritymode=enforcing`), então este é um aparelho só de `pm disable-user`; não há elevação de privilégio
suportada neste firmware.

## O limite de processos em segundo plano é fixo em "No máximo 4" e volta a cada inicialização

Depois de um debloat completo, o aparelho ainda abre todo app a frio (2–4 s) em vez de retomá-lo, e o
`logcat -b events` mostra `am_kill` para `com.google.android.gms` e `com.android.vending` a cada poucos segundos. O
`dumpsys activity settings` mostra `CUR_MAX_CACHED_PROCESSES=4` enquanto `max_cached_processes=16`, de modo que o
Android mantém só ~2 apps em cache.

A causa está no framework do fabricante: o `ActivityManagerConstants` do `services.jar` define
`mOverrideMaxCachedProcesses` como `4` por padrão (o AOSP usa `-1`). Há também um hook
`com.vt.hisensehook.BootVtImp.amsReady()` que chama `setProcessLimit(4)` e zera as escalas de animação quando
`persist.sys.hi_perf_mode == 1`; nesta unidade essa propriedade era `0`, então o padrão 4 do construtor é a causa ativa.

**Correção pela própria TV:** Configurações → Sistema → Opções do desenvolvedor → **Limite de processos em segundo
plano → Limite padrão**. Isso devolve o valor de sobrescrita a −1, para que o valor do `device_config` (16) valha;
voltar a um app passou a ser uma retomada quente de ~0,2 s em vez de uma abertura a frio de 2–4 s.

**Não persiste, e um app não consegue reaplicar.** O limite volta a 4 a cada inicialização. Um app de terceiros que
chame `ActivityManager.setProcessLimit(-1)` falha: `setProcessLimit` → `updateMaxCachedProcesses` lê o `device_config`
com o uid de quem chamou e lança `SecurityException: requires android.permission.READ_DEVICE_CONFIG`, que é
`signature|preinstalled` e não pode ser concedida com `pm grant`. Só as Opções do desenvolvedor integradas (um app de
sistema) conseguem mudá-lo, e `device_config put activity_manager max_cached_processes <n>` não altera
`CUR_MAX_CACHED_PROCESSES` enquanto a sobrescrita for ≥ 0.

## O detector de palavra de ativação do microfone embutido roda continuamente (~28% de CPU ociosa)

Este aparelho tem um microfone embutido de longo alcance (`getprop vendor.mtk.voc.mic_status` = 1), separado do
microfone do controle. Com o Google Assistente ligado, o `com.google.android.katniss:interactor` mantém uma thread
`AudioInputProcessor` gravando para a palavra de ativação "Hey Google": ela mediu ~43% de um núcleo continuamente e,
com o HAL de áudio da MediaTek (`mstar.hardware.audio.service`) e o `midaemon`, ~60% de um núcleo — a maior parte da
CPU gasta com o aparelho ocioso.

**Correção:** Configurações → Contas e login → (conta) → Google Assistente → desligue o **Google Assistente**.
A CPU do aparelho inteiro em ociosidade caiu de ~28% para ~4% e se manteve após um reinício. A busca por voz do próprio
YouTube continua funcionando depois (o botão de microfone do controle e o microfone dentro dos apps usam o mesmo
serviço de fala); só o "Hey Google" sem as mãos se perde.

**O que não funcionou:** a activity `am start -a com.google.android.assistant.HOTWORD_DISABLE` não teve efeito, e não
há chave de microfone em Configurações → Privacidade neste build do Android 11. Só a chave de ligar e desligar o Google
Assistente parou a gravação.

## Configurações e serviços que voltam, ou que o `pm disable-user` não para

- **As escalas de animação voltam a 1.0 a cada inicialização** (como já anotado para outras placas MediaTek, como
  `aipro4k` e `tornado`). A rota com WRITE_SECURE_SETTINGS pode reaplicá-las a partir de um contexto de sistema, mas
  não sozinha após um boot a frio.
- **`cached_apps_freezer` não faz nada aqui.** `settings put global cached_apps_freezer enabled` deixa
  `dumpsys activity settings` em `use_freezer=false` após um reinício: o kernel 4.19 expõe o layout `/dev/freezer` do
  cgroup v1, não o caminho que o `CachedAppOptimizer` do Android 11 verifica.
- **AirPlay e DLNA voltam apesar de desativados.** Após um reinício, `com.mediatek.partner.airplay` e
  `com.hisense.tv.dlna` aparecem como `disabled-user`, mas os processos deles estão rodando de novo (o firmware os
  inicia diretamente), então desativá-los não libera memória. `com.mediatek.AirplayAPK` e `com.vt.miracast` continuam
  parados.

## Contexto de saúde (sem gargalo de E/S ou térmico)

Leitura sequencial da eMMC ~198 MB/s; `dumpsys thermalservice` status 0 (sem redução de desempenho); 4× Cortex-A55 até
1,5 GHz no governador `ondemand` (o shell não consegue gravar `scaling_governor` — o SELinux nega). O aparelho não é
limitado por armazenamento nem por calor; os ganhos de resposta vêm todos de cortar CPU e RAM em segundo plano: os dois
itens acima (limite de processos, microfone de ativação) mais o debloat padrão.

## Movimento do launcher na Mali-G52 (benchmark de tempo de quadro, `tools/venv/bin/python -I tools/bench.py --frame-time`, 24 teclas ×2)

| Tema | quadros com engasgo | p50 do deslizar do foco | abertura a frio da Home |
|---|---|---|---|
| glass (todos os efeitos) | 8,7% | 724 ms | 753 ms |
| glass-lite (efeitos desligados) | 0,31% | 406 ms | 736 ms |
| ambient-glass | 0,09% | 405 ms | 766 ms |
| minimal | 0,0% | 372 ms | 651 ms |
| pure-black | 0,08% | 723 ms | 646 ms |

Nesta GPU, o `ambient_glow` mais o salto do foco respondem por quase todo o engasgo; `ambient_glow:false`,
`focus_overshoot:false` e `glow_snap:true` levam os quadros com engasgo de ~8,7% para <0,3% sem custo de memória.
Temas com papel de parede em rotação não acrescentaram engasgo nem custo de abertura mensurável em relação a um estático.
