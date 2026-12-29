> Tradução para o português do Brasil de [examples/tcl-43p7l/README.md](../../../../examples/tcl-43p7l/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 43P7L (G10, Google TV 12)

Uma **TCL 43P7L** vendida na Eslováquia: dispositivo `G10`, produto `G10_4K_GB_32BIT`, firmware
`STT2.230203.001 AS50`, software `V8-R75PT01-LF1V534`, controle IR, no Wi-Fi. Ela rodou `debloat.txt` com o
launcher do Clean Your TV como Início por dois dias, através de três reinícios e um corte de energia. O dono
também tinha ttvs, Netflix, Prime Video e o controle pelo celular desligados; essas linhas estão comentadas na
lista porque cada dono decide sobre elas.

A lista desativa 20 pacotes.

## Ordem que funcionou

1. Instale o launcher e confirme a Home: `launcher/build-and-install.sh`, sem assistente de teclas (veja
   Botões do controle).
2. `tools/disable.sh` com a lista, em pequenos lotes, com uma captura de tela depois de cada um.
3. Antes do último bloco, verifique quem é o dono do Wi-Fi salvo:
   `tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"`. Nesta unidade era o setupwraith, então a rede foi
   esquecida e conectada de novo nas Configurações primeiro. Depois disso, setupwraith e launcherx saíram em
   uma única execução, e a tela Início e o Wi-Fi voltaram sozinhos depois de cada reinício.

## AirPlay e ttvs

Esta unidade veio sem a chave do Apple AirPlay. `com.tcl.ttvs` a baixa da TCL por meio do provider dele
(`com.tcl.xian.StartandroidService.MyContentProvider`), então com o ttvs desativado primeiro,
**Settings > System > Apple AirPlay and HomeKit** mostra o erro 903 e o AirPlay fica desligado. O que
funcionou:

1. Reative o ttvs: `TV_HOST=<tv ip> tools/tv.py 'pm enable com.tcl.ttvs'`.
2. Abra a página do AirPlay nas Configurações uma vez e espere até ela mostrar o AirPlay ligado.
3. Desative o ttvs de novo.

A chave permaneceu através de todos os reinícios depois disso, com o ttvs desativado. Uma redefinição de
fábrica exigiria os mesmos passos. O ttvs também guarda o atualizador de firmware da TCL
(`SystemUpdateActivity`), que é o outro motivo pelo qual a lista o deixa comentado: com ele desligado,
reative-o para uma atualização e desative-o de novo depois.

## Botões do controle

O próprio launcher atende estes enquanto está na tela, a partir de `app_keys` e `settings_key_keycodes` no
`config.json` desta pasta (envie-o com `tools/theme.sh`, ou copie as chaves para
`launcher/app/src/main/res/values/config.xml` antes de compilar). Verificado com o controle real:

| Botão | Keycode | O que faz aqui |
|---|---|---|
| YouTube | 4065 | YouTube |
| Netflix | 4062 | HDMI 1 (o Netflix está desativado neste aparelho) |
| Prime Video | 4099 | HDMI 1 (o Prime Video está desativado neste aparelho) |
| Configurações (engrenagem) | 83 | Configurações da TV |

- **Só na tela inicial.** Dentro de um app ou em uma entrada HDMI esses quatro não fazem nada; Home primeiro.
- **Nenhum assistente de teclas neste aparelho.** Com `INPUT_KEY_SERVICE=1` (e o mesmo com
  `HOME_KEY_SERVICE=1`) os botões funcionariam em qualquer lugar, mas Volume Mais/Menos mantido pressionado
  passava a andar um passo por aperto em vez de subir continuamente, e os botões YouTube e engrenagem pararam
  de funcionar. O assistente foi removido e as configurações de acessibilidade foram restauradas, o que trouxe
  a subida de volta. A mesma troca está descrita para a G09 em `docs/devices/tcl-55p71b-g09-key-repeat.md`.
- Apertar a engrenagem várias vezes rapidamente abre o diálogo "Contact us" da própria TCL: isso é o
  firmware.
- Home, Input (o painel de fontes da TCL, `com.tcl.suspension`), D-pad e volume funcionam em qualquer lugar sem
  assistente.

## Dock e ao ligar

- `config.json` coloca o **HDMI 1** primeiro: `com.tcl.tv` com uma ação de abertura `input:`, então o bloco
  alterna direto para o HDMI 1 (`HW15` neste aparelho; encontre o seu com `tools/tv.py 'dumpsys tv_input'`). Os
  blocos dashboard, quick panel e MagiConnect da TCL ficam ocultos, não desativados: Input e T-Cast precisam
  deles.
- HDMI-CEC ligado, com **CEC auto wake-up** ligado (`hdmi_control_auto_wakeup_enabled` 1): a set-top box no
  HDMI 1 desperta a TV.
- A partir da espera, a TV volta para a última entrada (HDMI 1). Depois de um corte de energia ela inicia na
  tela inicial; `boot_to_live_tv` com a ação de abertura do HDMI 1 abriria o HDMI 1 no lugar.
- O AirPlay funcionou com a lista aplicada, depois que a chave estava lá. Miracast e T-Cast foram mantidos;
  não testados.

## Segunda unidade

Uma segunda **TCL 43P7L**, vendida na Tchéquia (modelo EPREL `43P7LX1`), com o mesmo produto e firmware e
software `V8-R75PT01-LF1V558`, na Ethernet. O dono manteve o **launcher original do Google TV como Início** e não
instalou assistente de teclas, então rodou a lista sem o último bloco (setupwraith e launcherx), mais as linhas
no fim de `debloat.txt` marcadas para ela. Uma verificação após reinício: todos os pacotes que ela desativou
continuaram desligados, a tela Início continuou no launcherx e o HDMI 1 (`HW15`) ainda alternava.

Botões do controle com a tela Início original, depois que `com.tcl.partnercustomizer` foi desativado (verificado com o
controle real):

| Botão | Keycode / scancode | O que faz aqui |
|---|---|---|
| YouTube | scancode 245 | YouTube, ainda |
| Netflix | 4062 / scancode 242 | nada |
| Prime Video | 4099 / scancode 752 | nada |
| TCL Channel | 4020 / scancode 227 | nada |
| Disney+ | scancode 762 | nada |
| Botão de mídia sem rótulo | scancode 236 | nada (ele abre `com.tcl.ui_mediaCenter`, desativado aqui) |
| Input, microfone, volume, Home | | sem mudança |

- Com o partnercustomizer ativado, os botões Netflix, Prime Video, Disney+ e TCL Channel abrem o app, ou a
  página dele na Play Store quando o app está ausente ou desativado. Este dono queria que não fizessem nada;
  reative o partnercustomizer para tê-los de volta.
- Nesta unidade o botão YouTube continuou funcionando com o partnercustomizer desativado, então na tela Início
  original ele não depende dele.
- O dono manteve o YouTube, o Assistente e `com.google.android.tv.remote.service` (botão do microfone, controle
  pelo celular), `com.tcl.ttvs` (atualizações de firmware) e a proteção de tela ambiente.
