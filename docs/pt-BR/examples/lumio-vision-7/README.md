> Tradução para o português do Brasil de [examples/lumio-vision-7/README.md](../../../../examples/lumio-vision-7/README.md). Em caso de divergência, prevalece a página em inglês.

# Lumio Vision 7 (55" / 139 cm)

Primeira lista Lumio do repositório. Contribuição de **Subramanya GB**.

- **Modelo:** Lumio Vision 7, 55" / 139 cm, Índia
- **Fabricado por:** KTC (ODM), chipset Realtek
- **Device / product:** `khardi` / `KTC_LUMIO_4K_EU_23GV1`
- **SO:** Google TV 14 (Android 14, SDK 34), build `UKRA.251202.032`
- **RAM:** 2.7 GB

## Como entrar

Google TV, portanto **Depuração sem fio** (Opções do desenvolvedor). Nesta unidade a porta **5555** do
`adb tcpip` clássico já estava aberta, então depois do handshake de pareamento/`adb connect` o `tools/tv.py`
funcionou direto na 5555.

## A única coisa a saber: o launcher precisa do setupwraith desativado

No momento em que o launcher original (`com.google.android.apps.tv.launcherx`) é desativado, a tela Início cai em
`com.google.android.tungsten.setupwraith/.RecoveryActivity`, que reafirma o launcherx, então o launcher do
fork não segura a tela Início até que **o setupwraith também seja desativado**. Não dá para desativar só o componente
de Home (`pm disable-user … /.RecoveryActivity` retorna uma `SecurityException` para o shell), então vai o
pacote inteiro.

O setupwraith era dono de uma rede Wi-Fi salva aqui, mas a rede **ativa** era de propriedade do sistema
(`OwnerUid 1000`), então desativar o setupwraith **não** derrubou o Wi-Fi nem o ADB. A proteção do
`tools/disable.sh` é deliberadamente conservadora: ela pula o setupwraith sempre que o setupwraith é dono de
uma rede salva, usada ou não, então esta unidade precisou de `FORCE_SETUPWRAITH=1`. A linha de aplicação o
deixa de fora, então primeiro verifique em qual rede sua unidade está e quem é o dono dela:

```sh
tools/tv.py "dumpsys wifi | grep -oE 'Currently Connected: [a-z]*|cname=[^ ]*'"
```

Cada rede salva imprime a flag `Currently Connected:` e depois o dono, e o `dumpsys` as lista mais de uma vez.
Um `grep -o 'cname=[^ ]*'` simples imprime só os donos, então parece igual seja qual for a rede em uso. Se o
`cname=` depois de `Currently Connected: true` for
`com.google.android.tungsten.setupwraith`, esqueça essa rede e conecte-se a ela de novo nas Configurações
antes, para que passe a ser de propriedade do sistema, e verifique outra vez. Adicione `FORCE_SETUPWRAITH=1`
somente em Ethernet, ou depois que a entrada à qual você está conectado for `android.uid.system`, como era
aqui.

**Custo:** desativar o setupwraith pode quebrar o Chromecast (o receptor Cast `mediashell` lê informações do
aparelho por ele). Reative o setupwraith (`pm enable com.google.android.tungsten.setupwraith`) para ter a
transmissão de volta, mas então o roubo da tela Início volta, e você recorreria a um redirecionamento de Home em vez
de desativar o launcherx.

## Notas sobre o config.xml

- **App de TV ao vivo / sintonizador:** `com.realtek.tv` → defina como `live_tv_package` e adicione-o a
  `hidden_apps` para que ele não seja também um bloco na grade (o menu Entradas já o oferece).
- **Botões de apps do controle** (`app_keys`): o controle KTC LUMIO VISION envia **YouTube 190, Netflix 191,
  Prime Video 195, TL;DR 200**. Eles iam para o launcherx, então depois da troca precisam ser remapeados, por
  exemplo `190:org.smarttube.stable`. Compile com `INPUT_KEY_SERVICE=1` para que o InputKeyService os capture
  (e o botão Source abra o menu Entradas).
- O passthrough de HDMI/AV e as entradas de sintonizador ATSC/ATV/ISDB/DTMB são atendidos pelos pacotes
  `com.realtek.*`; nenhum está na lista.

## Outras observações

- O Netflix (`com.netflix.ninja`) veio **já desativado** nesta unidade.
- O pacote de fábrica `com.kgzn.tvfactory` está presente: deixado em paz, nunca aberto.
- Desativar `com.google.android.katniss` (assistente de voz) liberou ~100 MB de RAM; é opcional na lista.
