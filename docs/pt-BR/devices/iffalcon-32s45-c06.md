> Tradução para o português do Brasil de [docs/devices/iffalcon-32s45-c06.md](../../devices/iffalcon-32s45-c06.md). Em caso de divergência, prevalece a página em inglês.

# iFFALCON 32S45 QLED (2025), TCL C06, Android TV 11

Do relato de @edman01 em #1031: uma sessão de teste em uma única unidade, dois pacotes desativados. Não é
uma lista de vários dias. A mesma plataforma C06 tem listas testadas em
[`tcl-40s5400a`](../../../examples/tcl-40s5400a/debloat.txt) e
[`tcl-32s5400a`](../../../examples/tcl-32s5400a/debloat.txt), em outras builds de firmware; quem relatou
desaconselha copiá-las por inteiro sem conferir cada pacote nesta build.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | iFFALCON 32S45 QLED (2025) |
| Fabricante / modelo | `TCL` / `Smart TV` |
| Device / produto / hardware | `C06` / `C06_2K_GB` / `mt5867` |
| Android / API | Android TV 11 / 30 |
| Build | `AR2101` / `AR21`, software TCL `V8-T221T05-LF1V363` |
| Home original | `com.google.android.tvlauncher/.MainActivity` (prioridade 2) |
| TV ao vivo | `com.tcl.tv/.TVActivity` |

## Desativados

```text
com.tcl.waterfall.overseas
com.google.android.feedback
```

Os dois continuaram desativados depois de reiniciar. Mantidos: o launcher original, o assistente de
configuração, `com.tcl.ttvs` (o atualizador de firmware, com atualizações automáticas ainda ligadas),
`com.tcl.messagebox`, `com.tcl.partnercustomizer`, os serviços de TV e de entrada, o Play services, voz e
Cast.

## Home

`cmd package set-home-activity` mostrou `Success`, mas o launcher original manteve a tela Início na prioridade 2
enquanto estava ativado. Quem relatou usou um launcher **modificado localmente**: `HomeKeyService`
redirecionando os eventos de janela do launcher original, com a filtragem de teclas desligada e vários
pacotes originais como alvos. Essa mudança não está neste repositório, então este relato não mostra como se
comporta uma build sem modificações. O caminho do próprio repositório para um launcher original que mantém a
Home é `stock_home_redirect` com `HOME_KEY_SERVICE=1` (veja [themes/README.md](../themes/README.md)), que
aceita um único pacote; ele não foi testado aqui.

Com a build local, o Início injetado a partir de Configurações, da TV ao vivo e da tela de atualização da TCL
voltou ao launcher, e depois de reiniciar o launcher estava na frente antes de qualquer tecla ser injetada,
com o assistente vinculado.

## Notas

- Abrir Settings > About por `DEVICE_INFO_SETTINGS` (`AboutActivity`) bateu em um `ClassCastException` no
  `SoftwareUpdateFragment` da TCL; entrar pelos menus normais de Configurações funciona, e a tela de
  atualização (`com.tcl.ttvs/.versionUpdateApp.core.UI.NetworkUpdateActivity`) abriu a partir de lá.
- Com `reduced_motion: true`, o tempo de quadro p95 em uma execução de navegação no launcher caiu de
  32-34 ms para 7 ms (três execuções cada). Isso é um único fluxo de navegação, não a velocidade geral.
- Não verificado: manter pressionada uma tecla do controle, imagem HDMI, transmissão (casting), voz e
  pareamento, reprodução longa, instalação de firmware e uma restauração completa.
