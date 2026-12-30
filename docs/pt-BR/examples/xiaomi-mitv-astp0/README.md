> Tradução para o português do Brasil de [examples/xiaomi-mitv-astp0/README.md](../../../../examples/xiaomi-mitv-astp0/README.md). Em caso de divergência, prevalece a página em inglês.

# MiTV-ASTP0 (mulan): configuração das entradas HDMI e AV

A [configuração de entradas](../../../../examples/xiaomi-mitv-astp0/config.json) registra uma segunda unidade: Xiaomi A55, `MiTV-ASTP0`
(`mulan`), Android 9 / API 28, firmware da China `24.7.4.3982`, testada em
2026-10-28. A [lista de debloat](../../../../examples/xiaomi-mitv-astp0/debloat.txt) existente é do firmware
`22.12.2.1630`; nenhum pacote daquela lista foi desativado durante este teste de entradas.
Isto não é uma nova verificação daquela lista nem da configuração do Início dela.

## Sintoma e correção

Selecionar HDMI 2 na tela inicial na `v2.5.0` deixava a tela inicial na frente e mostrava
“此电视不支持该功能” (“Not available on this TV”, ou seja, não disponível nesta TV). A URI padrão de passthrough
`ACTION_VIEW` com o tipo MIME `vnd.android.cursor.item/channel` não era resolvida para
nenhuma activity nesta unidade.

O reprodutor da Xiaomi, em vez disso, aceita `com.xiaomi.mitv.tvplayer.EXTSRC_PLAY` com
um extra **inteiro** chamado `input`. Neste firmware, essa ação é resolvida
para `com.xiaomi.mitv.tvplayer/.ExternalSourceActivity`.

| Porta | ID de entrada do framework | `input` inteiro |
| --- | --- | --- |
| HDMI 1 | `com.droidlogic.tvinput/.services.Hdmi1InputService/HW5` | 23 |
| HDMI 2 | `com.droidlogic.tvinput/.services.Hdmi2InputService/HW6` | 24 |
| HDMI 3 | `com.droidlogic.tvinput/.services.Hdmi3InputService/HW7` | 25 |
| AV 1 | `com.droidlogic.tvinput/.services.AV1InputService/HW1` | 2 |

O AV é **HW1 nesta unidade**, não o HW2 usado por alguns outros registros de
Xiaomi/Redmi. Não copie o mapeamento de entradas de um modelo irmão sem conferir
o `dumpsys tv_input`. A configuração não oculta nenhuma entrada nem adivinha mapeamentos de sintonizador.

Um PS5 apareceu como uma entrada filha CEC sob HDMI 2, rotulada
`Playback_1 · HDMI2`. O pai dela é `Hdmi2InputService/HW6`. O número de fonte
do fabricante pertence a esse pai físico; o número do filho CEC não é o valor
`input` do reprodutor. A tela inicial atual já resolve o pai para
`input_sources`, mantendo o ID filho para o caminho da URI padrão.

## Aplicando as duas chaves

Use uma revisão do launcher (tela inicial) que suporte tanto `input_action` quanto `input_sources`,
como a `main` atual. A `v2.5.0` sem modificações **não** implementa
`input_sources`, então enviar esta configuração só a essa versão não consegue corrigir.
Definir apenas `input_action` envia uma URI sem o número de porta exigido.

Mescle as duas chaves de [config.json](../../../../examples/xiaomi-mitv-astp0/config.json) na configuração de tema existente
da TV, mantendo as outras opções. Veja o [guia de chaves de tema](../../themes/README.md)
para o pacote padrão. Reinicie o Início depois de atualizar a sobreposição dele.

Para desfazer apenas essa substituição de entradas, restaure os valores anteriores dessas duas
chaves, ou remova-as se não existiam. Mantenha o resto do tema existente.

## Validação e limites

- Antes da correção, clicar em HDMI 2 reproduzia o aviso, deixava a tela inicial na frente
  e não criava nenhuma sessão de entrada de TV.
- A ação nativa e cada inteiro acima abriram a porta física correta.
- Com um patch local de compatibilidade na `v2.5.0` enviando esses mesmos extras inteiros,
  clicar em HDMI 1, HDMI 2 (incluindo a linha CEC do PS5), HDMI 3 e AV 1 a partir da
  tela inicial entrou no reprodutor nativo e estabeleceu sessões em HW5, HW6, HW7
  e HW1, respectivamente. O HOME voltou para o launcher substituto.
- O dono confirmou imagem e som do PS5 no HDMI 2.
- O APK exato da main atual com esta sobreposição JSON não foi instalado sobre
  aquela configuração que funcionava. Esta contribuição reaproveita a implementação de
  `input_sources` existente na main atual; ela não adiciona roteamento Java específico de modelo.
- Imagem/som nas outras portas, uma reinicialização depois da correção, comportamento de longo prazo e
  outros firmwares continuam não verificados. A captura de tela do HDMI não retornou
  imagem, então não é oferecida como evidência de imagem/som.

O launcher original da Xiaomi e todos os pacotes do sistema continuaram ativados nesta
unidade. Nenhuma mudança de Início/boot nem de debloat faz parte desta correção de entradas.

## Verificação adicional: MiTV-ASTP0, firmware 23.2.15.1886

Testado em Xiaomi MiTV-ASTP0 (`mulan`), Android 9, firmware `23.2.15.1886`.

### Launcher de Início padrão

Neste firmware, definir `com.gathin.tvhome` como a activity de Início padrão retornava sucesso, mas o Android continuava resolvendo o Início para `com.mitv.tvhome/.MainActivityUserMode`.

Compilar o CleanYourTV com um ID de aplicativo alternativo resolveu o problema:

```bash
./gradlew assembleDebug -PlauncherApplicationId=com.ts.launcher --no-daemon
```

Depois de instalar o APK, o comando a seguir atribuiu com sucesso o CleanYourTV como o aplicativo de Início padrão:

```bash
adb shell cmd package set-home-activity --user 0 com.ts.launcher/com.gathin.tvhome.MainActivity
```

A nova seleção de Início sobreviveu a uma reinicialização. O launcher original da Xiaomi continuou instalado e ativado.

### Comportamento do controle remoto

Ativar o `HomeKeyService` com filtragem de teclas de acessibilidade permitiu a interceptação direta da tecla Início, mas manter Volume Up/Down pressionado deixava de repetir. Toques individuais de volume continuavam funcionando.

Desativar a filtragem de teclas de acessibilidade restaurou o ajuste de volume mantido pressionado. Com `com.ts.launcher` registrado como o aplicativo de Início padrão, a navegação direta ao Início e o controle normal de volume funcionaram, sem redirecionamento por acessibilidade nem um observador do lado do servidor.

### Troca de HDMI

O método padrão do Android para abrir entradas produzia a mensagem "Not available on this TV."

A ação específica da Xiaomi funcionou quando testada diretamente:

```bash
adb shell am start -a com.xiaomi.mitv.tvplayer.EXTSRC_PLAY -n com.xiaomi.mitv.tvplayer/.ExternalSourceActivity --ei input 23
```

Os valores a seguir foram configurados no launcher:

```json
{
  "input_action": "com.xiaomi.mitv.tvplayer.EXTSRC_PLAY",
  "input_sources": ["HW5=23", "HW6=24", "HW7=25", "HW1=2"]
}
```

O HDMI 1 foi confirmado funcionando com um Nintendo Switch 2. HDMI 2, HDMI 3 e AV 1 foram configurados, mas não verificados individualmente.

### Atualizando para um build posterior

A mesma placa foi atualizada do launcher `3.2` para o `3.6`, compilado com
`-PlauncherApplicationId=com.ts.launcher` e instalado sobre o build em execução com
`adb install -r`. O Início padrão, as configurações salvas do launcher e o controle de volume sobreviveram.

A troca de HDMI não: o APK 3.6 não levava as duas chaves de entrada que o build anterior tinha.
Restaurar `input_action` e `input_sources` de [config.json](../../../../examples/xiaomi-mitv-astp0/config.json) em `config.xml` e
recompilar corrigiu: o HDMI 1 foi confirmado funcionando no build 3.6 corrigido, com o controle de volume
e a navegação ao Início ainda corretos. HDMI 2, HDMI 3 e AV 1 não foram conferidos de novo nesse build.

O `config.xml` é compilado dentro do APK, então um build feito a partir de um código-fonte sem essas chaves
leva os padrões. O `config.json` de um tema é um arquivo que o launcher lê como sobreposição do
`config.xml` na inicialização ([chaves](../../themes/README.md#chaves)), então as chaves próprias de um aparelho
mantidas ali não se perdem quando o APK é recompilado.

Testado em Xiaomi MiTV-ASTP0 (`mulan`), Android 9, firmware `23.2.15.1886`, relatado pelo dono da
unidade em [#3703](https://github.com/Gathin23/cleanyourtv/issues/3703).

### Debloat

Sete pacotes da Xiaomi foram desativados com sucesso por ADB sem fazer root no aparelho. Em especial, observou-se que o `com.xiaomi.wakeupservice` consumia cerca de 60% de um núcleo da CPU antes de ser desativado.

Os sete pacotes a seguir foram desativados com `pm disable-user --user 0`:

```text
com.xiaomi.wakeupservice
com.miui.analytics
com.miui.tv.analytics
com.xiaomi.statistic
com.mitv.cloudcontrol
com.xiaomi.mitv.tvpush.tvpushservice
com.mitv.shoplugin
```

O launcher original da Xiaomi (`com.mitv.tvhome`) continuou ativado. Os sete pacotes foram confirmados como desativados para o usuário 0, mas a estabilidade de longo prazo ainda não foi verificada.

Não foi necessário gravar firmware nem acesso root.
