> Tradução para o português do Brasil de [docs/devices/coop-cotv-0001.md](../../devices/coop-cotv-0001.md). Em caso de divergência, prevalece a página em inglês.

# COOP COTV-0001 (Realtek rtd298x, Android 4.4.2, Argentina)

Relato de um aparelho da era KitKat vendido pela Cooperativa RENACER (Ushuaia) como "TV LED HD SMART". Origem:
issue [#795](https://github.com/Gathin23/cleanyourtv/issues/795). O primeiro relato terminou com a causa
desconhecida e o aparelho dado como perdido; a mesma pessoa depois isolou a causa, recuperou a TV e reaplicou a
lista em lotes. Essa segunda parte é o motivo desta nota existir — o item incorporado em
`docs/TROUBLESHOOTING.md` dizia que um aparelho travado desse jeito era irrecuperável.

> **Aviso:** `com.haiersoft.launcherproject2995hk` é o único app de Home neste build, e o launcher do
> repositório precisa do Android 8.0 (minSdk 26), enquanto este aparelho é SDK 19, então nada pode substituí-lo.
> Se você o desativar, todo boot para em `INICIALIZANDO`. `com.tsb.tv` parece não ter relação e é uma
> dependência desse launcher: desativá-lo faz o launcher entrar em loop de falhas.

## Aparelho

| Campo | Valor |
| :--- | :--- |
| Modelo de varejo | COOP COTV-0001 ("TV LED HD SMART") |
| Produto / placa | `rtd298x_tv001` |
| SoC | Realtek `rtd298x` |
| Kernel | 3.7.2-298x |
| Android / SDK | 4.4.2 / 19 |
| Build | `rtd298x_tv001-eng 4.4.2 KOT49H eng.yeh.20180522.224300 test-keys` (build eng, test-keys) |
| Bootloader | 0000.0000.0002 |
| SELinux | Enforcing |
| Pacotes | 58 |
| Portas | 2× USB-A host, Ethernet, Wi-Fi; sem botão de recuperação ou porta de serviço visível |
| Opções do desenvolvedor | Somente Depuração USB (o KitKat não tem opção de ADB pela rede) |

O número de série da unidade não é citado aqui, e nem o endereço dela na LAN: o modelo, a string do build, a
contagem de pacotes e as portas são o necessário para seguir de novo os passos abaixo.

## Como o aparelho foi acessado

- Wi-Fi: porta 5555 fechada, `nmap -Pn -p 1-65535` não encontrou nenhuma porta TCP aberta.
- Ethernet: 5555 aberta, e essa é a única entrada. `tools/tv.py` foi usado porque não havia nenhum binário
  `adb` instalado na máquina de quem relatou.
- A primeira conexão levantou `ConnectionResetError`; uma nova tentativa alguns segundos depois funcionou. O
  aparelho parece aceitar uma sessão ADB por vez, então uma conexão que falha não é o fim.

## O que deu errado

17 pacotes foram desativados com `pm disable-user --user 0`, cada um respondendo `new state: disabled-user`,
e `pm list packages -d` mostrou todos os 17. O launcher de fábrica
`com.haiersoft.launcherproject2995hk` estava entre eles e nenhum substituto foi instalado, porque o launcher do
repositório não roda abaixo do Android 8.0. Depois de desligar e ligar, o aparelho ficou no robô verde do Android
com `INICIALIZANDO` por mais de 20 minutos, e continuou assim mesmo após um corte de energia e outro
desligar/ligar pelo controle.

## A causa, isolada

Desativar somente `com.haiersoft.launcherproject2995hk` reproduz o travamento; reativá-lo e reiniciar traz o
aparelho de volta. O corte de energia durante o primeiro boot **não** foi a causa, e o tamanho do lote também
não: 15 dos mesmos 17 pacotes estão desativados hoje em um aparelho que funciona.

## A segunda armadilha: `com.tsb.tv`

Desativar `com.tsb.tv` faz o launcher falhar em loop com "Se ha detenido la aplicación
lancherProject", e reativá-lo faz o diálogo sumir. Nada em uma lista de pacotes diz que um pacote do fabricante
aparentemente sem relação é a base sobre a qual o launcher roda, e esse é o argumento para aplicar uma lista em
lotes, com um reinício e uma olhada na tela entre eles, e não por causa de um nome de pacote específico.

## Recuperação a partir de `INICIALIZANDO`

- **A tela travada ainda pode responder ao ADB.** Depois de o aparelho ter sido dado como inacessível, o ping e
  a porta 5555 voltaram a responder no endereço Ethernet enquanto a tela ainda mostrava `INICIALIZANDO`. Quem
  relatou suspeita que o cabo Ethernet estava solto nas verificações anteriores e não conseguiu confirmar, mas
  confira o link e tente de novo antes de concluir que um aparelho KitKat está perdido.
- Reative todos os pacotes a partir do backup feito antes das alterações, confirme que a lista de desativados
  está vazia e então reinicie:

  ```sh
  tools/tv.py 'pm list packages -d'
  tools/tv.py 'pm enable com.haiersoft.launcherproject2995hk'
  # ...once per package that was disabled, or once per package in the backup
  tools/tv.py 'pm list packages -d'      # must print nothing
  tools/tv.py --reboot                   # returns once ADB accepts it; wait for the TV to come back
  ```

  Este aparelho mostrou `INICIALIZANDO` mais uma vez no reinício e depois ligou normalmente. Os boots levam
  33–73 s.
- Não há teclado USB nem porta de serviço disponível nesta placa, e não existe firmware público, então
  `tools/restore.sh` só é alcançável enquanto o ADB responde — e é exatamente por isso que os dois minutos gastos
  conferindo de novo o link Ethernet importam.

## A lista que funcionou

15 dos 17 originais, aplicados em quatro grupos com um reinício e uma conferência da tela depois de cada um, e
os dois últimos testados separadamente depois que o aparelho ficou estável por um tempo:

| Grupo | Pacotes | Resultado |
| :--- | :--- | :--- |
| 1 | `com.android.galaxy4`, `com.android.noisefield`, `com.android.dreams.phototable`, `com.android.dreams.basic`, `com.android.soundrecorder`, `com.android.speechrecorder` | liga |
| 2 | `com.realtek.camera`, `com.rtk.android.miracast`, `com.svox.pico` | liga |
| 3 | `com.adups.fota`, `com.adups.fota.sysoper`, `cn.haiqin.realtek.other.vstoresubclient` | liga, menu e reprodução de mídia funcionam |
| 4 | `com.cvte.taskmanager` | liga |
| depois | `com.rtk.mediabrowser`, `com.hikeen.xymenu` | liga; a reprodução de mídia e o menu da TV continuam funcionando |

**Precisam continuar ativados:** `com.haiersoft.launcherproject2995hk` (o único app de Home) e `com.tsb.tv`
(a base sobre a qual esse launcher roda). Nenhum dos dois tem substituto no SDK 19.

Uma ideia anterior do relato — pular `com.adups.*` em builds antigos — foi retirada por quem relatou: os dois
pacotes adups foram desativados sem problemas e o aparelho ligou, então a armadilha é o pacote de Home, não o
atualizador.

## Limitações

- Uma unidade, um build eng/test-keys, uma noite. Os grupos foram conferidos com um reinício e uma olhada no
  menu e na reprodução de mídia, não pacote por pacote; somente o launcher e `com.tsb.tv` foram isolados
  individualmente.
- Nenhum boot a frio depois da lista final, e nenhum segundo ciclo de energia, então uma falha tardia ainda é
  possível.
- Nada aqui diz que outros builds `rtd298x` se comportam igual, e nada foi testado sobre os pacotes
  `com.realtek.*` além dos dois acima.
- `com.rtk.engmenu` foi deixado intocado de propósito.
- A metade do launcher é impossível neste aparelho: minSdk 26 contra SDK 19. Baixar o minSdk é uma alteração no
  código-fonte, e um APK recompilado em outro lugar não é algo que este repositório verifique.

## O que fazer de forma diferente

- Mantenha o launcher original. `tools/disable.sh` pula o pacote que é dono do Início quando nenhum outro app
  instalado consegue responder a HOME e, no Android 6 e anteriores, consulta `dumpsys activity` quando
  `cmd package` não existe (veja `docs/TROUBLESHOOTING.md`). Neste aparelho essa verificação teria que
  identificar `com.haiersoft.launcherproject2995hk` pelo `dumpsys activity`; quem relatou desativou os pacotes à
  mão, então ela nunca rodou, e não foi verificado se ela identifica esse launcher aqui.
- Mantenha o caminho do ADB vivo: Ethernet, já que este firmware não tem opção de depuração de rede, e uma
  sessão por vez.
- Lotes com um reinício entre eles, não uma lista longa: foi assim que o `com.tsb.tv` foi descoberto.
