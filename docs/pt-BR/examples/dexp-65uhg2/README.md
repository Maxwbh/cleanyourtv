> Tradução para o português do Brasil de [examples/dexp-65uhg2/README.md](../../../../examples/dexp-65uhg2/README.md). Em caso de divergência, prevalece a página em inglês.

# DEXP 65UHG2

Vendida no varejo russo como **DEXP 65UHG2**; o próprio aparelho informa o product `HKC_4K_GTV_PA`, o device
`lakeside` e a string de modelo "4K PA Google TV", com a HKC como ODM e pacotes da CVTE ao lado.
É um aparelho Google TV 14 em uma placa MediaTek m7332. A lista ao lado desta página é o
`debloat.txt`; o cabeçalho dele traz a string do modelo, o build do firmware e as peculiaridades encontradas no
aparelho.

## Antes de o launcher original sair

Neste firmware, o `cmd package set-home-activity` pelo shell é aceito, mas não se mantém enquanto o
`com.google.android.apps.tv.launcherx` ainda está ativado: o Início continua sendo resolvido para o launcherx.
Desativar só ele também não basta, porque o `com.google.android.tungsten.setupwraith/.RecoveryActivity` atende
HOME com prioridade 1 e assume o lugar. Um filtro HOME de terceiros é limitado à prioridade 0, então nenhum dos
dois pretendentes pode ser superado pelo shell.

O setupwraith também guarda redes Wi-Fi salvas, e desativar o pacote apaga as que ele possui. Neste aparelho, a
rede conectada pertencia a `android.uid.system:1000`, enquanto o setupwraith era dono de uma rede salva que não
estava em uso, então esta ordem funcionou e deixou a conexão, e o ADB remoto, intactos:

1. Instale o novo launcher (tela inicial) e abra-o: `launcher/build-and-install.ps1 -TvHost <tv ip>` no Windows,
   ou `launcher/build-and-install.sh` no Linux e no macOS.
2. Na TV, esqueça a rede Wi-Fi e conecte-se a ela de novo, para que a rede pertença ao sistema e não ao
   setupwraith.
3. Confira antes de prosseguir: `adb shell cmd wifi list-networks` nomeia a rede em uso, e
   `adb shell dumpsys wifi | grep -o 'cname=[^ ]*'` não pode nomear o setupwraith para ela.
4. Aplique a lista, que desativa o setupwraith e depois o launcherx, e defina o Início de novo:
   `adb shell cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity`
5. Reinicie uma vez e confirme que o Início e o ADB voltam.

O `tools/disable.sh` pula o launcher original enquanto nenhum outro launcher atende HOME, e pula o setupwraith
enquanto ele é dono de uma rede salva; por isso o passo 2 é o que permite aplicar a lista como está escrita.

## O que foi verificado no aparelho

- O Início abre o novo launcher, sobrevive a uma reinicialização, e a tecla Início volta para ele.
- A pílula Inputs lista HDMI 1, HDMI 2, HDMI 3, Composite e os canais de TV; o aplicativo de TV abre.
- A tecla de volume anda um passo por toque.
- O serviço de teclas de atalho do controle, `com.hkc.globalkey`, continua vinculado e rodando.
- Nada do que foi desativado fornece um `TvInputService`.

## O que não foi verificado

- Um teste de vários dias: a lista foi aplicada e verificada no mesmo dia.
- A transmissão a partir de um celular e o assistente de voz depois que o setupwraith sai. Em outros aparelhos
  Google TV daqui, a perda do setupwraith custa as credenciais do Chromecast, e a busca de conteúdo do Assistant
  quer a tela inicial original, então considere ambos como possíveis perdas.
- Os botões do próprio controle, que precisam de um toque no controle de verdade, e não de uma tecla injetada.

## O botão de engrenagem

`dumpsys window policy` mostra a engrenagem desviada de qualquer aplicativo:

```
KEYCODE_NOTIFICATION=com.google.android.apps.tv.launcherx/...remotecontrol.GlobalKeyListener_Receiver
KEYCODE_GUIDE=com.google.android.apps.tv.launcherx/...remotecontrol.GlobalKeyListener_Receiver
```

Assim, depois que o launcherx é desativado, a engrenagem não faz absolutamente nada: nenhuma activity inicia e
nenhum aplicativo é consultado. O `getevent -lt` mostra o toque chegando no receptor IR como o código Linux
`0x00f9` (249), e o framework o transforma em `KEYCODE_NOTIFICATION` (83).

A correção é o assistente de teclas opcional do launcher, e exige uma nova compilação, porque
`settings_key_scancodes` é lido apenas do `config.xml`:

- instale com `HOME_KEY_SERVICE=1` (`-HomeKeyService` no Windows), que vincula
  `com.gathin.tvhome/.HomeKeyService`;
- `settings_key_keycodes` `[83]` e `settings_key_scancodes` `[249]` em
  `launcher/app/src/main/res/values/config.xml`;
- `settings_key_panel` `true`, para que o toque abra o painel de configurações rápidas do launcher (configurações
  da TV, Tela, Rede, Apps, Configurações do launcher) em vez das Configurações da própria TV.

Verificado no aparelho: a engrenagem do controle de verdade abre esse painel, o `logcat` mostra o código IR e
depois `START ... com.gathin.tvhome/.QuickSettingsActivity`, e uma tecla de volume continua andando um passo por
toque. Um `input keyevent 83` injetado **não** reproduz isso: o toque precisa vir do controle, como o
`AGENTS.md` diz para tudo que um assistente de acessibilidade atende.

### O preço e a escolha com que este aparelho terminou

O assistente filtra as teclas do controle, e neste firmware isso acaba com a repetição automática do volume.
Medido dos dois jeitos no aparelho: com o assistente vinculado, manter Volume Up pressionado por 4 segundos moveu o
volume exatamente um passo; com `key_filter` desligado (ou o assistente sem registro), o mesmo tempo pressionado
faz a rampa.

O `consume_volume_keys` não a recupera aqui. Essa chave existe para firmwares que aplicam uma tecla de volume duas
vezes e repetem a mantida dentro do serviço, mas o caminho de áudio deste aparelho pega as teclas de volume antes
que qualquer serviço de acessibilidade seja consultado: manter pressionado por 4 segundos com
`consume_volume_keys` ligado não deixou nada de `com.gathin.tvhome` no `logcat` e ainda assim moveu um passo,
enquanto a repetição própria da chave teria disparado a cada 60 ms depois de 500 ms.

Portanto, nesta placa é o botão de engrenagem ou a rampa de volume, não os dois. O dono ficou com a engrenagem: o
painel dela abre sobre o que estiver passando, que é o propósito do botão (imagem, brilho e som são ajustados
enquanto um filme passa, não a partir do Início). O volume de um passo foi aceito em troca. Por isso, o build a
partir do qual esta pasta foi escrita roda com o assistente de teclas ligado (`HOME_KEY_SERVICE=1`),
`settings_key_panel` ligado e 83/249 em `settings_key_keycodes`/`settings_key_scancodes`; o `key_filter`
continua ligado, e uma tecla de volume mantida pressionada move um passo.

Quem preferir a rampa pode compilar com `key_filter` falso e pular o assistente; nesse caso a engrenagem não faz
nada: o mKeyMapping acima a entrega a um launcher que já não existe.

Não verificado: se `KEYCODE_GUIDE` (também direcionado ao launcherx) ainda abre o guia de programação a partir da
TV ao vivo.

## Bluetooth, e por que ele não pode ter um atalho

O aparelho não tem uma tela separada de Bluetooth. `android.settings.BLUETOOTH_SETTINGS` não é resolvido para
nada, e o pareamento de acessórios fica no **fim da lista de Configurações**, como "Remotes & accessories"
(`com.android.tv.settings/.MainSettings` com seu `accessories.AccessoriesFragment`), e não em uma activity
própria. Vale saber disso porque a engrenagem costumava abrir o painel do próprio launcherx, onde o Bluetooth
ficava a um toque.

Tentado aqui, tudo no aparelho, e nada disso levou a um atalho:

- `-e ':settings:show_fragment' …AccessoriesFragment` e a variante `:settings:show_fragment_args` abrem o
  `MainSettings` no topo da lista. O APK carrega o nome do fragmento, então o extra simplesmente não é lido por
  este build.
- `com.android.tv.settings/.accessories.BluetoothDevicePickerActivity` inicia e imediatamente diz
  "This action is not supported": ela espera um resultado de quem a chamou.
- `com.android.tv.settings/.accessories.BluetoothAccessoryActivity` não inicia pelo shell.
- `com.android.tv.settings/.accessories.AddAccessoryActivity` inicia, a partir da ação
  `com.google.android.intent.action.CONNECT_INPUT`, e mostra a busca para parear. Um bloco do launcher ou um botão
  da barra superior não pode usá-la: iniciá-la exige `BLUETOOTH_CONNECT`, que um aplicativo sem essa permissão não
  recebe, e o `logcat` diz isso: `Permission Denial: starting Intent { act=
  com.google.android.intent.action.CONNECT_INPUT … } from … com.gathin.tvhome … requires
  android.permission.BLUETOOTH_CONNECT`. O launcher não tem permissão de Bluetooth de propósito, então o botão foi
  removido em vez de deixado sem funcionar.

Assim, o caminho mais curto neste aparelho continua sendo «Настройки» → quatro toques para baixo →
«Пульты и аксессуары».

## Desfazer

```
TV_HOST=<tv ip> tools/restore.sh examples/dexp-65uhg2/debloat.txt com.google.android.apps.tv.launcherx
```
