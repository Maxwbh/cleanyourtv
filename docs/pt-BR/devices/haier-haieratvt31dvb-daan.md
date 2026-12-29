> Tradução para o português do Brasil de [docs/devices/haier-haieratvt31dvb-daan.md](../../devices/haier-haieratvt31dvb-daan.md). Em caso de divergência, prevalece a página em inglês.

# Haier Android TV PRO (CVTE `daan`, Android 14): o app deixa a troca de Home bloqueada, e o que o aparelho traz

Lido do relatório Clean Your TV do próprio dono em 2026-12-12 (app 0.4.8, completo),
[registrado como #4953](https://github.com/Gathin23/cleanyourtv/issues/4953). O relatório é uma leitura do
aparelho, não uma limpeza: ele não registra nenhuma tentativa de `pm disable-user`, então não traz recusa nem
evidência de persistência, e não há pasta em `examples/` para este modelo.

## Identifique o aparelho

| Campo | Valor observado |
|---|---|
| Modelo comercial | `Haier Android TV PRO`, marca e fabricante Haier |
| Device / product | device `daan`, product `HaierATVT31DVB` |
| Android / SDK | 14 / 34, build `Haier/HaierATVT31DVB/daan:14/UKNV.260410.001/15184903:user/release-keys` |
| Plataforma | middleware CVTE (`com.cvte.*`) sobre a pilha de TV da MediaTek (`com.mediatek.tv.*`, `com.mediatek.wwtv.tvcenter`) |
| Google Play services | presente, como diz o relatório |
| Home que veio de fábrica | Android TV (Leanback) |
| Apps de sistema lidos | 146 |
| Relatório lido em | 2026-12-12 |

O título da issue diz Android 16; a própria linha do aparelho diz Android 14 (SDK 34) com o build acima, que é
o que esta página registra. O título é o único lugar em que aparece 16.

## O que o app fez neste aparelho

- `Profile: brand set Haier` - a correspondência pela marca, e não um perfil por modelo, então o app não tinha
  nada registrado para desligar neste build.
- `Home switch: blocked WIZARD_WIFI`, então o passo de troca não rodou. Esse token é o nome que o app dá ao
  caso que [a entrada de Wi-Fi na página de solução de problemas](../TROUBLESHOOTING.md) descreve: a rede salva
  durante a configuração inicial pertence a `com.google.android.tungsten.setupwraith`, e desativar esse
  assistente então tira a TV do Wi-Fi. O `tools/disable.sh` pula uma linha de `setupwraith` pelo mesmo motivo
  até que a rede salva pertença a `android.uid.system`.
- A tela Início resolveu para `com.google.android.tvlauncher/.MainActivity` com prioridade 2. O único outro
  candidato na leitura é `com.android.tv.settings/.system.FallbackHome` com -1000, que é a activity de
  recuperação e não uma tela inicial.
- `com.google.android.feedback` está `disabled-user`, e a própria linha do relatório diz que este app o
  desligou.

## O que isso significa para uma lista aqui

- Nada nesta página diz quais dos 146 pacotes o aparelho pode perder. Não há lista, nem lote aplicado com
  capturas de tela entre eles, nem verificação após reinício, então o primeiro passo numa unidade deste build
  continua sendo `dumpsys package <name>` por pacote, e depois `pm disable-user --user 0` um de cada vez.
- A vaga de Home não tem nada utilizável atrás do `tvlauncher`: instale o launcher, confirme que ele é a tela Início
  com `dumpsys activity activities | grep mFocusedApp`, e só então desative o launcher original. O
  `tools/disable.sh` já pula uma linha de launcher original até que isso seja verdade.
- O assistente de configuração fica ligado até o Wi-Fi salvo ser verificado com
  `dumpsys wifi | grep -o 'cname=[^ ]*'`. Se aparecer `setupwraith`, esqueça a rede e conecte-se a ela
  novamente nas Configurações antes, ou use Ethernet.

## O que o aparelho informa sobre si mesmo

- Já desligados quando o relatório foi lido: `com.haier.apps.evoSmart`, `com.haier.launcher.haiermatrix`
  e `ru.haier.evo`, todos `disabled`. O relatório não diz quem os desativou.
- Middleware da CVTE: `com.cvte.haier.tv.appmanager`, `com.cvte.r_agent_overlay`, `com.cvte.tv.at`.
- Pacotes de fábrica e de teste, que o AGENTS.md manda nunca iniciar, nem para olhar:
  `com.cvte.tv.hkcfac`, `com.cvte.tv.fac.aging`, `com.cvte.tv.fac.menu`, `mediatek.factorymenu.ui`,
  `com.at.factory.factorymanager` e `com.at.factory.androidtvaidlservice`. Uma lista deixa todos eles
  intocados.
- Apps da própria Haier: `com.haier.apps`, `com.haier.gamingbar`, `com.haier.tv.hmagicboard`,
  `com.haier.tvhousekeeper`, `com.haierubic.usmartdevice`. A configuração de pré-carga é
  `android.autoinstalls.config.haier.hanyang`.
- Pilha de TV da MediaTek: `com.mediatek.tv.service`, `com.mediatek.tvinput`,
  `com.mediatek.wwtv.tvcenter` (o app de TV ao vivo nestes aparelhos), `com.mediatek.wwtv.mediaplayer`,
  `com.mediatek.wwtv.setupwizard`, `com.mediatek.androidbox`, `com.mediatek.autopair`,
  `com.mediatek.android.leanbacklauncher.partnercustomizer` e
  `com.mediatek.android.tv.globalkeyoverlay`.
- Dois nomes que sugerem medição ou canais FAST, ambos no estado padrão nesta leitura:
  `tv.anoki.acr.anokiacroptin` (`default`) e `com.cltv.fast` (`enabled`). O relatório não mostra versão,
  componente nem tráfego de nenhum dos dois, então esta página não afirma o que eles fazem neste build; leia
  `dumpsys package` antes que uma lista inclua um deles.
- Também presentes: `fusion.android.tv.demo` e `com.example.bt_pair_tips`, ambos `default`, e
  `com.mstar.android.tv.disclaimercustomization`.

## O que esta nota não é

Um relatório feito pelo app do celular, só do lado do dono; nenhuma sessão no aparelho do nosso lado, nenhum
pacote desativado, nenhum reinício, nenhuma lista. Uma lista para `daan` espera por uma unidade aplicando
pacotes em lotes pequenos, com uma captura de tela entre eles e uma verificação após reinício, como
[o fluxo de listas de TV](../workflows/tv-list.md) pede.
