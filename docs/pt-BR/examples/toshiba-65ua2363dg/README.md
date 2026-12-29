> Tradução para o português do Brasil de [examples/toshiba-65ua2363dg/README.md](../../../../examples/toshiba-65ua2363dg/README.md). Em caso de divergência, prevalece a página em inglês.

# Segunda unidade: Toshiba BODRUM_Toshiba, Bulgária

O mesmo produto, dispositivo e firmware da lista ao lado desta nota, comprado na Bulgária. O número do modelo
comercial não foi anotado. Limpo em seis lotes em 2026-10-22, verificado com reinicialização, depois em uso
diário até 2026-11-17 sem nada reativado.

| Campo | Valor observado |
|---|---|
| Modelo comercial | não anotado; Bulgária |
| Modelo / produto / dispositivo Android | `Android TV` / `BODRUM_Toshiba` / `finch`, MediaTek `m7332` |
| Android / API | Android TV 14 / 34 |
| Firmware | `UKNV.260428.001`, patch de segurança 2026-05-01 (o mesmo da unidade do cabeçalho) |
| RAM | 1,4 GB, `ro.config.low_ram=true` |
| Rede | Wi-Fi |
| Início original | `com.google.android.tvlauncher` |
| App de TV ao vivo | `com.mediatek.wwtv.tvcenter` |

## O que difere da unidade do cabeçalho

- **O setupwraith era dono da rede Wi-Fi salva** (`dumpsys wifi` mostrava
  `cname=com.google.android.tungsten.setupwraith`); na unidade do cabeçalho ela pertencia a `android.uid.system`.
  A lista não mexe no setupwraith, e ele continuou ativado aqui. Confira `dumpsys wifi | grep -o 'cname=[^ ]*'`
  antes de desativá-lo: o `tools/disable.sh` se recusa a desativá-lo enquanto ele é dono da rede.
- **Não testado aqui:** os dois shims do CTS, `com.android.settings.intelligence` e `com.android.se`
  continuaram ativados.
- **Também desativados aqui, sem falta de nada em quatro semanas:**
  - `com.android.providers.calendar`: o provedor de calendário, com seu adaptador de sincronização já na lista.
  - `com.mstar.android.tv.disclaimercustomization`: os pop-ups de avisos legais do fabricante.
  - `android.autoinstalls.config.vestel.malin`: o `tools/disable.sh` de 2026-10-22 o desativou. O cabeçalho
    explica por que o de hoje o pula.
- **Desligados por escolha do proprietário:** Prime Video, YouTube Music, Play Games, Google Assistente
  (`katniss`), Serviços de voz do Google (`tts`) e o controle remoto pelo app do celular
  (`com.google.android.tv.remote.service`). Eles estão comentados no fim da lista. Netflix, YouTube, Spotify,
  Chromecast integrado e o player de mídia USB ficaram.
- **Proteção de tela:** o `addons/photo-screensaver` assumiu antes de o `com.google.android.backdrop` ser
  desativado, em vez do relógio do launcher (tela inicial).
- **AirPlay:** o `io.github.jqssun.airplay` 0.0.36, compilado do código-fonte para `armeabi-v7a`, instala e
  roda. É um serviço em primeiro plano de cerca de 35 a 42 MB que inicia na inicialização, e um iPhone
  transmite para ele.

## O que é igual à unidade do cabeçalho

- A porta 5555 abriu só com a depuração USB e voltou depois de uma reinicialização.
- Capturas de tela funcionam.
- O Início permaneceu no novo launcher entre reinicializações; o launcher original foi desativado pelo
  `launcher/build-and-install.sh` depois que o Início foi transferido.

# Terceira unidade: JVC BODRUM_Jvc, Itália

A mesma placa, dispositivo e firmware da lista ao lado desta nota, vendida com a marca JVC. As Configurações
mostram apenas "Android TV", e o número do modelo comercial não foi anotado. Limpo em cinco lotes em
2026-11-30 com a lista desta pasta, verificado duas vezes com reinicialização. **Horas de uso, não dias**: trate
o que segue como um primeiro relato.

| Campo | Valor observado |
|---|---|
| Modelo comercial | não anotado; Itália |
| Modelo / produto / dispositivo Android | `Android TV` / `BODRUM_Jvc` / `finch`, MediaTek `m7332` |
| Android / API | Android TV 14 / 34 |
| Firmware | `UKNV.260428.001`, patch de segurança 2026-05-01 (o mesmo da unidade do cabeçalho) |
| RAM | 1,4 GB |
| Rede | Wi-Fi |
| Início original | `com.google.android.tvlauncher` |
| App de TV ao vivo | `com.mediatek.wwtv.tvcenter` |

## O que difere da unidade do cabeçalho

- **O setupwraith era dono de uma das redes Wi-Fi salvas** (`dumpsys wifi` mostrava tanto
  `cname=android.uid.system:1000` quanto `cname=com.google.android.tungsten.setupwraith`), como na segunda
  unidade. Ele continuou ativado.
- **Desligados por escolha do proprietário:** YouTube Music, Play Games e AirScreen (`com.ionitech.airscreen`,
  pré-instalado como app de usuário nesta unidade). Netflix, Prime Video, YouTube, RaiPlay, Mediaset Infinity,
  Chromecast integrado, Google Assistente, Serviços de voz do Google e o controle remoto pelo app do celular
  ficaram.
- Todas as linhas ativas da lista do cabeçalho foram aplicadas; nada foi pulado por não estar instalado.

## O que é igual à unidade do cabeçalho

- A porta 5555 abriu só com a depuração USB. Para fechá-la: Developer options > Revoke USB debugging
  authorisations (Opções do desenvolvedor > Revogar autorizações de depuração USB), a chave Developer options
  desligada, depois Settings > Device Preferences > About > Restart (Configurações > Preferências do
  dispositivo > Sobre > Reiniciar); o `tools/adb-closed.py` então informou a 5555 recusada.
- Capturas de tela funcionam.
- Depois de uma reinicialização com a lista aplicada (e de novo com `tvrecommendations` e `backdrop` desligados
  e o novo launcher como Início): todo pacote continuou desativado, o Início subiu em `com.gathin.tvhome`
  (primeiro o FallbackHome por um momento), o firmware não abriu a TV ao vivo sozinho, e o Wi-Fi voltou por
  conta própria.
- No controle remoto real: Início, Input, os botões Netflix, Prime Video e YouTube, o microfone e o volume
  mantido pressionado (ainda em rampa, sem nenhum assistente de teclas ativado) funcionam.

## Novidades aqui

- **O botão Google Play do controle** abre a Play Store (`com.android.vending`), iniciada pelo sistema
  (uid 1000), então continua funcionando com o launcher original desativado. `logcat`: `START u0
  {act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] pkg=com.android.vending ...} from uid 1000`.
