> Tradução para o português do Brasil de [examples/vstv-mt9255t/README.md](../../../../examples/vstv-mt9255t/README.md). Em caso de divergência, prevalece a página em inglês.

# VSTV MT9255T / MT5862 (MediaTek)

Android 9 (SDK 28), build `TVOS-04.16.031.01.12` (2022-09-05), ~1 GB de RAM. A placa é um design CVTE
MediaTek mt5862 vendido como "VSTV"; a interface original é a pilha de fornecedor `com.vstv.*`, e a tela Início é o
launcher Talkies (`com.techpp.glass`), instalado por sideload.

`debloat.txt` é a lista. A lista de debloat desativa 18 pacotes: telemetria do fornecedor e ferramentas
de fábrica, componentes do AOSP que uma TV nunca usa e o caminho de voz/assistente. O caminho de OTA, a pilha
Play Store/Services e o controle pelo celular também estavam desligados na unidade testada (só sideload, sem OTA);
a lista compartilhada os mantém como comentários. Tudo é desativado com `pm disable-user --user 0`, nunca desinstalado, então
qualquer linha pode ser comentada e o pacote volta com o desfazer.

## Aplicar e desfazer

```bash
TV_HOST=<tv ip> tools/disable.sh examples/vstv-mt9255t/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/vstv-mt9255t/debloat.txt com.vstv.mercurylauncher
```

O desfazer passa `com.vstv.mercurylauncher` de propósito: é o launcher (tela inicial) original que este aparelho traz, e o
`tools/restore.sh` precisa dele para apontar a tela Início de volta para um pacote que resolve.

## O que é desativado

- **Diagnósticos do fornecedor e ferramentas de fábrica** - `com.vstv.diagnosis`, `com.vstv.factory`,
  `com.vstv.factory.test`. Nenhum recurso do dia a dia é perdido.
- **O caminho de OTA (comentado)** - `com.vstv.upgradecenter`, `com.vstv.ota`. Desligado na unidade testada;
  a lista compartilhada mantém os dois ligados para que as atualizações de firmware continuem chegando.
- **Peso morto do AOSP** - o spooler de impressão, o backup de papel de parede, o daydream básico, o gravador de som,
  o visualizador de HTML, a confirmação de backup, o backup de armazenamento compartilhado, o manipulador de proxy e os dois shims de CTS.
- **O caminho de voz/assistente** - `com.vstv.tv.assistant`, `com.google.android.katniss`,
  `com.vs.phone.remote.search.assistants` (o `com.google.android.tv.remote.service`, o pareamento do
  controle pelo celular, estava desligado na unidade testada e é um comentário aqui). O botão de
  microfone do controle não faz nada enquanto eles estão desligados; nada mais no aparelho depende deles.
- **A pilha Play (comentada)** - `com.android.vending`, `com.google.android.gms`, `com.google.android.gsf` e
  `com.vs.phoneremote.google`. Nada instalado aqui vem da Play, e todo app em uso inicia
  sem o Play Services. O `com.vs.phoneremote.google` é `android:persistent` e roda como uid 1000, então
  o processo ocioso dele continua rodando mesmo com o pacote desativado. Eles são comentários na lista
  compartilhada: descomente-os somente em um aparelho só de sideload como este.

## Nunca desativar

`com.vstv.fbhome` é o `VsFallbackHome`, a única tela inicial deste firmware declarada
`android:directBootAware="true"`. Enquanto o usuário 0 ainda está bloqueado, o framework só consegue abrir uma
Home compatível com direct boot, então desativá-la (junto com o launcher original) faz o `systemReady()`
informar "No home screen found": o usuário 0 nunca sai de `BOOTING` e a TV fica presa no logotipo do Android
até ela ser reativada por USB. Também mantenha `com.vstv.mercurylauncher`,
`com.vstv.input` (as entradas DTV/HDMI), `com.vstv.septembersettings` (o app Settings),
`com.vstv.global.service` (a superfície de OSD/volume/toast) e todos os pacotes `com.mediatek.*`.

## Peculiaridades do firmware

- **O Wi-Fi fica desligado após cada boot.** `wlan0` é um módulo USB que só é detectado sob demanda, e o
  `WifiService` faz uma única tentativa cerca de 8 s depois do boot, antes de o módulo existir, então o rádio
  continua desligado até as Configurações serem abertas e a chave ser acionada.
- **Não há tela de Acessibilidade.** Nenhuma activity neste build trata
  `android.settings.ACCESSIBILITY_SETTINGS`, então a acessibilidade é configurada via adb:

  ```bash
  adb shell settings put secure enabled_accessibility_services com.techpp.glass/.SleepService
  adb shell settings put secure accessibility_enabled 1
  ```

  **Nunca execute `am force-stop com.techpp.glass`.** Isso apaga as duas configurações acima, e a tecla Início,
  o "Turn off" e o tratamento de energia pelo controle do Talkies vivem nesse serviço de acessibilidade. Se acontecer, execute
  os dois comandos de novo.
- **O controle parece lento por causa da animação de foco do Talkies**, não por atraso de entrada. Um movimento do DPAD
  redesenha o anel de foco por cerca de meio segundo, e os pressionamentos que chegam durante a animação são
  engolidos. Em Control Center -> Talkies settings -> Effects do Talkies há um valor `Lite` que reduz isso mais ou menos
  pela metade (cerca de 265 ms); mude-o ali, porque o launcher reescreve o próprio `home.xml` e um
  valor editado à mão não permanece.
- **Apps instalados por sideload não recebem compilação AOT** (`status=run-from-vdex-fallback`), então os inícios a frio
  dependem de JIT. `cmd package compile -m speed -f <package>` corrige um app por vez, e uma reinstalação
  o redefine.
