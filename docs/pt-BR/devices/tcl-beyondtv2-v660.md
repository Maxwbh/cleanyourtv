> Tradução para o português do Brasil de [docs/devices/tcl-beyondtv2-v660.md](../../devices/tcl-beyondtv2-v660.md). Em caso de divergência, prevalece a página em inglês.

# TCL BeyondTV2 (RTD2851, R851T02 V660): notas de renderização

Verificado em uma TV real em 2026-10-21, uma sessão, com um launcher (tela inicial) derivado deste projeto
(Eddy TV, fork só para TCL). Estas são propriedades da GPU e do firmware, não de um launcher específico,
então são registradas para quem estiver ajustando uma tela inicial nesta placa.

## Identificadores do aparelho

| Campo | Valor observado |
|---|---|
| Modelo / device | `BeyondTV2` / `BeyondTV` |
| Placa | `RTD2851` |
| Android / API | Android TV 9 / 28, userspace de 32 bits |
| Fingerprint do build | `TCL/BeyondTV2/BeyondTV:9/PPR1.180610.011/AP08:user/release-keys` |
| Firmware | `V8-R851T02-LF1V660` (client `TCL-LA-RT2851-S1`, América Latina) |
| Memória informada | 2 GB (`2097152 kB`), zRAM ~800 MB |
| Controle remoto | `TCL_RC802VLA` (Bluetooth, microfone) + IR |

Este é o firmware V660, o mesmo build, client e fingerprint da lista em
[`examples/tcl-beyondtv2-latin-america/`](../../../examples/tcl-beyondtv2-latin-america/debloat.txt): use essa
lista para o debloat. Esta nota cobre apenas o custo do desenho do launcher nesta GPU.

## Por que esta nota

Ao adicionar um banner de notícias opcional (1680x500) à tela inicial, algumas escolhas de desenho comuns
custaram muito mais do que deveriam nesta placa. Cada linha abaixo é um A/B no mesmo APK com uma única coisa
alterada, medido em **quadros com engasgo** (`dumpsys gfxinfo`, quadros acima de 16.7 ms) durante 20 toques
no direcional depois que a tela inicial se estabilizou.

| O quê | Custo nesta placa | O que o substituiu |
|---|---:|---|
| `canvas.clipPath` (retângulo arredondado) sobre o banner | ~8 pontos de quadros com engasgo | preencher um `Path` arredondado pré-montado com um `BitmapShader` |
| `setClipToOutline(true)` na mesma view | 83% de quadros com engasgo | não usado: força uma camada por quadro |
| Gradiente `<shape>` de borda a borda, 1700x250, redesenhado a cada quadro | ~42 pontos | película (scrim) constante gravada no bitmap uma única vez |
| `android:shadowRadius` em quatro TextViews | ~34 pontos | removido; a película dá o contraste |
| Dois objetos `LinearGradient` criados dentro de `onDraw` | ~1.5 ms por quadro | criados em `onSizeChanged` |
| Um banner estático atrás da animação de mola da grade | ~2-3 ms por quadro da mola | camada de hardware no banner (`setLayerType`) |

Duas conclusões que nos surpreenderam:

- **`clipPath` é um fallback por software aqui.** Um recorte arredondado em uma view grande transformava cada
  quadro em uma rasterização pela CPU do banner inteiro, foto incluída. Parecia que "a foto é cara" até a
  foto ser testada sem foto nenhuma: o custo permaneceu.
- **Uma camada é mais barata do que ser redesenhado.** O banner estático era regravado a cada quadro da mola
  de foco da grade, embora nada nele mudasse; `LAYER_TYPE_HARDWARE` fez esses quadros voltarem aos mesmos
  números de quando o banner estava ausente.

## Método

- Estado estável, não "desde o início do processo": `force-stop`, abrir a tela inicial, esperar 20 s pela
  decodificação/cache/layout, `dumpsys gfxinfo reset`, 20 toques no direcional a cada 0.4 s, ler depois de
  3 s.
- Os quadros são casados com as teclas por meio do `framestats`; as colunas começam em 1 no `awk` (`$1`
  Flags, `$2` IntendedVsync, `$14` FrameCompleted). `OldestInputEvent` é `INT64_MAX` para eventos de tecla e
  não pode ser usado como o início do quadro.
- Cinco ou mais execuções por lado. Uma única execução pode pegar uma rotação/atualização e marcar 10 pontos
  a mais; os quadros atrasados se agrupam em rajadas, e é assim que se distingue uma transição de um custo por
  quadro.

## Uma peculiaridade do firmware

`am send-trim-memory <pid> <level>` recusa níveis de segundo plano neste firmware quando um serviço de
acessibilidade mantém o processo do launcher em `curProcState=2`, mesmo com outro app na frente. Então o
`onTrimMemory` para níveis de segundo plano só pode ser exercitado aqui por pressão real do sistema, não pelo
comando de shell.

Números completos, o código e as sete correções:
<https://github.com/eddysangalli/CleanMyTCL-Android9/blob/main/benchmarks/results/2026-10-21-rss-row.md>
