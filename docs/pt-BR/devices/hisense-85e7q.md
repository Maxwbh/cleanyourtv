> Tradução para o português do Brasil de [docs/devices/hisense-85e7q.md](../../devices/hisense-85e7q.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 85E7Q (China, VIDAA sobre Android 14): como a tela Início é resolvida em um aparelho MT9655

Relato do dono de um Hisense 85E7Q do mercado chinês. A lista de pacotes testada está em
[`examples/hisense-85e7q/debloat.txt`](../../../examples/hisense-85e7q/debloat.txt); o que está aqui é o
comportamento do firmware em volta dela, em especial as quatro coisas que decidem qual app responde à tela Início
neste aparelho. Nenhuma delas pode ser contornada com uma lista de pacotes.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo comercial | Hisense 85E7Q (85", 4K) |
| Fabricante | `Hisense` |
| `ro.product.model` / `.name` / `.device` | `VIDAA_TV` / `VIDAA_TV` / `MT9655` |
| Placa | `mt5877` (MediaTek MT9655) |
| Android / API | `14` / `34` |
| Build display id | `UQ1A.240105.004.A1 release-keys` |
| Build fingerprint | `Hisense/VIDAA_TV/MT9655:14/UQ1A.240105.004.A1/07.02.70.202605250010:user/release-keys` |
| Descrição do build | `E7Q-user 14 UQ1A.240105.004.A1 07.02.70.202605250010 release-keys` |
| Patch de segurança | `2024-08-05` |
| ABI | `arm64-v8a` |
| RAM | 3.7 GB (`MemTotal` 3887968 kB) |
| `ro.adb.secure` | `0` |
| `service.adb.tcp.port` | `5555` |
| Pacotes instalados | 139 |
| Desativados de fábrica | nenhum |

`ro.product.model` é `VIDAA_TV` e não diz nada sobre o tamanho nem o ano do modelo: nesta família, o único
lugar onde o nome comercial sobrevive é `ro.build.description`, então diferencie dois aparelhos pelo id do
build ou pelo fingerprint.

## Acesso ao ADB

A **chave de Depuração USB também abre a porta TCP 5555**, e `ro.adb.secure=0` significa que nenhum aviso
"Allow USB debugging?" jamais aparece: qualquer dispositivo na rede local ganha um shell. Desligue essa chave
quando o trabalho terminar e confirme que a porta recusa conexões (`tools/adb-closed.py <tv ip>`). Não há uma
linha separada de depuração de rede em que se possa confiar, e `adb tcpip` é desnecessário.

## Home: quatro candidatos, e só um deles vence na inicialização

`cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME`
listou quatro activities de Home utilizáveis antes da troca, e o nome de mercado de cada uma importa:

| Pacote | Activity | Prioridade |
|---|---|---|
| `com.jamdeo.tv.vod` (聚好看, o launcher original) | `com.ju.main.launcher.LauncherActivity` | `50` |
| `com.keylab.speech.view.vidaa` (JuUI "second screen") | `com.ju.secondscreen.HomeActivity` | `-150` |
| `com.hisense.widget.pro` (Home em cartões, mesma activity de segunda tela) | `com.ju.secondscreen.HomeActivity` | `-150` |
| `com.android.settings` (reserva) | `.FallbackHome` | `-1000` |

`com.meetingroom/.MeetingRoomActivity` também responde à tela Início, em `-100`, até que a lista a desative.

### `cmd package set-home-activity` é aceito e ignorado

```
$ adb shell cmd package set-home-activity <package>
Success
$ adb shell settings list secure | grep -i home
$
$ adb shell settings list global | grep -i home
$
```

`Success`, e nenhuma chave `home_activity` em lugar nenhum depois. Uma reinicialização resolve a tela Início de novo
do zero, e é por isso que o mesmo comando parecia funcionar em outras TVs e não fez nada aqui. Não construa
uma passagem com base no código de saída dele.

### A resolução é pura ordem de prioridade, a partir do manifesto

Sem chave para ler, o framework ordena os candidatos pelo `android:priority` do `intent-filter` que declara
`MAIN` + `HOME`. O padrão é `0`, então um launcher que não declara nada perde para `com.jamdeo.tv.vod` em `50`
e para mais nada. A correção é um atributo no manifesto, e o valor não aparece depois na saída de `pm` ou de
`dumpsys package`: o launcher que responde à tela Início informa `priority=0` mesmo quando o filtro dele diz outra
coisa.

### A activity principal precisa ter `android:directBootAware="true"`

É esta que custa uma tarde inteira. Com a prioridade do filtro corrigida e todo o resto certo, uma
**inicialização a frio** (energia da tomada cortada, não despertar da espera) ainda subia em
`com.keylab.speech.view.vidaa/com.ju.secondscreen.HomeActivity`, a tela Início de segunda tela da JuUI, com uma
fileira de promoções em alta no topo da tela. A tecla Início pressionada depois da inicialização ia corretamente
para o launcher novo, então parecia um problema de tempo e não era: nesse ponto da inicialização o usuário
ainda está bloqueado, uma activity que não é compatível com inicialização direta não pode ser aberta, e o
resolvedor passa ao próximo candidato. Adicionar `android:directBootAware="true"` à activity principal do
launcher corrigiu a inicialização a frio sem nenhuma outra mudança. Um launcher que faz isso precisa funcionar
sem acesso ao armazenamento criptografado por credencial durante essa janela.

### Os outros dois candidatos à tela Início não podem ser desativados um componente por vez

`pm disable-user com.keylab.speech.view.vidaa/com.ju.secondscreen.HomeActivity` é recusado com uma
`SecurityException` ("Shell cannot change component state ... to 3"), e `pm hide` falha por falta de
`android.permission.MANAGE_USERS`. É o pacote inteiro ou nada, e neste aparelho o pacote inteiro também leva
junto o assistente de voz. É por isso que `keylab` e `hisense.widget.pro` continuam ativos na lista de
exemplo: sempre restam dois launchers, então a lista não pode deixar a TV sem uma tela Início, mesmo que o launcher
novo seja desinstalado depois.

## O app de configurações que não é o app de configurações

`com.android.tv.settings/com.hisense.systemsettings.MainActivity` é exportado e inicia, depois se encerra
imediatamente: um quadro preto e de volta para onde você estava, sem nenhum erro no `logcat` que valha a pena
ler. Ele não é o app de configurações neste build. O `com.android.settings` é, e tem as páginas comuns do
Android (apps, rede, sobre). Um atalho montado sobre o primeiro componente parece funcionar até alguém
pressioná-lo.

## A animação de inicialização não pode ser removida sem root

`/system/media/default_bootanimation.zip` tem 86 quadros, cerca de 6.6 s, e `/system` é erofs e somente
leitura. Não há root neste aparelho, `/data/local` não aceita escrita, nenhum pacote é dono da animação, e
`persist.sys.str_on` é `0`. Nada alcançável pelo ADB a encurta, e apagar o zip só deixaria os mesmos 6.6 s
pretos. As opções honestas são a própria chave de inicialização rápida/espera do fabricante nas configurações
da TV, ou conviver com isso: nesta unidade, uma inicialização a frio chegou à tela Início nova 16 s depois do botão
de energia.

## Lista

[`examples/hisense-85e7q/debloat.txt`](../../../examples/hisense-85e7q/debloat.txt): 19 pacotes, aplicados e
usados no dia a dia, com os pacotes que precisam ficar citados no fim do arquivo, e o motivo.
