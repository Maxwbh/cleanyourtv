> Tradução para o português do Brasil de [examples/xgimi-mogo-4-laser/README.md](../../../../examples/xgimi-mogo-4-laser/README.md). Em caso de divergência, prevalece a página em inglês.

# XGIMI MoGo 4 Laser (projetor portátil Google TV 14)

Modelo `WK03K`, device `altai`, MediaTek, 1.8 GB de RAM, firmware `UKNV.260910.001.16312074`, unidade
francesa. As duas metades funcionam: a lista de debloat e o launcher Clean Your TV como Home.

**Testado em 25 de outubro de 2026, uma sessão de algumas horas, depois uma reinicialização**, não os vários
dias que o [CONTRIBUTING](../../CONTRIBUTING.md) pede. Toda entrada foi aplicada e conferida na unidade de
verdade; o que não está provado é que nada apareça depois de dias de uso.

Esta é a versão laser do [`xgimi-mogo-4`](../../../../examples/xgimi-mogo-4/) (WK08K, LED): mesma placa, um build mais novo, os
mesmos pacotes e a mesma lista, exceto por
`com.mstar.android.tv.disclaimercustomization`, mantido aqui caso seja o aviso de segurança do laser. A
unidade chegou no Android 11 (`RTMA.250416.085`) e recebeu a atualização para o Google TV 14 antes da lista.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 17 pacotes que ela desativa (a unidade testada também tinha o serviço de controle pelo celular desligado), agrupados e comentados, com o que manter e por quê |
| `config.json` | Ordem do dock, 5 colunas, sem sintonizador, `stock_home_redirect` e `key_filter` false; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP do projetor em `TV_HOST`.

## O laser

Nada na lista de pacotes é específico do laser: os únicos pacotes XGIMI que a lista do MoGo 4 não
cita são overlays de recursos. A fonte de luz, a proteção ocular, o foco automático e a correção de trapézio
rodam nos serviços XGIMI listados em "DO NOT DISABLE", e nenhum dos pacotes desativados estava rodando um
serviço (`dumpsys activity services`). Depois da reinicialização, o dono colocou a mão na frente da lente com
a proteção ocular ligada, e a imagem escureceu como deveria.

## Instalar

1. Verifique quem é o dono da rede Wi-Fi em uso antes de o setupwraith sair:

   ```bash
   TV_HOST=<projector-ip> tools/tv.py "dumpsys wifi | grep -E 'Currently Connected|cname='"
   ```

   Nesta unidade, a entrada conectada pertencia a `com.google.android.tungsten.setupwraith`. Esqueça a
   rede no projetor e conecte-se a ela de novo; a entrada então mostra `android.uid.system` e o
   `tools/disable.sh` desativa o setupwraith sem derrubar o Wi-Fi. Depois, pode ser preciso ligar de novo a
   Depuração sem fio.

2. Execute:

```bash
TV_HOST=<projector-ip> tools/disable.sh examples/xgimi-mogo-4-laser/debloat.txt
TV_HOST=<projector-ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<projector-ip> tools/theme.sh examples/xgimi-mogo-4-laser
```

O `build-and-install.sh` desativa o launcherx, vê-o voltar na hora (`com.xgimi.xrmservice`, como no
MoGo 4) e para com "launcherx owns Home again" antes de ativar o assistente. O launcher já está instalado nesse
ponto; ligue o assistente à mão:

```bash
TV_HOST=<projector-ip> tools/tv.py "settings put secure enabled_accessibility_services com.gathin.tvhome/.HomeKeyService; settings put secure accessibility_enabled 1"
```

Depois pressione o botão Início **de verdade**: um `input keyevent HOME` injetado caiu no launcher original todas
as vezes, o botão do controle abriu o novo.

## `key_filter` false: a rampa de volume volta

Com o assistente filtrando teclas, manter o volume mais pressionado move um passo, como o README do MoGo 4
descreve. O `consume_volume_keys` não ajuda aqui: o `dumpsys audio` registra cada passo como
`adjustSuggestedStreamVolume ... from android/WindowManager`, então as teclas de volume são tratadas antes de
o assistente sequer vê-las, como no TCL G08 em
[`docs/devices/tcl-55p71b-g09-key-repeat.md`](../../devices/tcl-55p71b-g09-key-repeat.md).

`"key_filter": false` limpa o `FLAG_REQUEST_FILTER_KEY_EVENTS` enquanto o assistente continua vinculado. A tela Início
é segurada pelo `stock_home_redirect`, que observa mudanças de janela, não teclas, então continua funcionando.
Testado no controle de verdade com essa configuração:

| Verificação | Resultado |
| --- | --- |
| Manter volume mais / menos | sobe/desce em rampa continuamente |
| Home | abre o launcher novo |
| Botões YouTube, Netflix, Prime Video | abrem o app |
| Engrenagem / Settings | funciona |
| Home depois de reiniciar | o launcher novo |

Os botões de apps e de engrenagem são tratados pelo firmware ali, já que o launcherx e o `xrmservice` continuam
ativos, então `app_keys` e `settings_key_keycodes` ficam de fora do `config.json`: com o filtro desligado, o
assistente nunca os vê. Os códigos brutos de `getevent -lt`, para quem religar o filtro:
YouTube `KEY_RED`, Netflix `KEY_GREEN`, Prime Video `KEY_BLUE`, engrenagem `KEY_F8`; os keycodes do Android
para os quais eles são mapeados não foram verificados.

## Memória

Medida com `dumpsys meminfo` na mesma sessão: o launcher novo em cerca de 57 MB de PSS, o launcherx
em cerca de 125 MB depois de aberto. Não há número do sistema inteiro de antes da lista.

## Notas sobre o `config.json`

O dock é Netflix, YouTube, Disney+ e Prime Video; com `columns` 5, o quinto espaço se preenche sozinho
a partir da grade. Reordene pelo projetor com um toque longo na pílula de Configurações.
