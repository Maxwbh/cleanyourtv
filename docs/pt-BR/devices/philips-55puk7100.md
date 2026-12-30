> Tradução para o português do Brasil de [docs/devices/philips-55puk7100.md](../../devices/philips-55puk7100.md). Em caso de divergência, prevalece a página em inglês.

# Philips 55PUK7100/12 (2015, QV151E, Marvell, Android TV 5.1.1): `pm disable-user`, `pm hide` e device owner recusados

Este é um relato de proprietário sobre uma única TV, **não uma lista de debloat para as ferramentas do
repositório**. O shell do adb não consegue desativar, ocultar nem gerenciar pacotes neste firmware (próxima
seção), por isso não há, deliberadamente, nenhuma entrada em `examples/`. O que vem a seguir é o que o ADB
puro mostrou nesta unidade, para que o próximo proprietário de uma Philips Android TV de 2015 possa pular os
becos sem saída. A TV é uma unidade turca; a etiqueta traseira diz `55PUK7100/12`, mas o firmware se
autodenomina `49PUK7150/12` (nome em `/5/system` do JointSpace, nome mDNS e Cast), então os aparelhos 7100 e
7150 de 49/55 polegadas de 2015 parecem compartilhar este software `QV151E`. A etiqueta é o modelo em que se
deve confiar.

O [relato da 55PUS7150](philips-55pus7150.md) registra observações de um segundo aparelho com o mesmo
software, separadamente deste relato da 55PUK7100/12.

| Campo | Valor observado |
|---|---|
| Modelo comercial | 55PUK7100/12 (etiqueta traseira); o firmware informa `49PUK7150/12` |
| Modelo / device Android | `QV151E` / `QV151E` |
| Fingerprint | `PHILIPS/QV151E/QV151E:5.1.1/LMY48N/0538219:user/release-keys` |
| Android / API | 5.1.1 / 22 (`LMY48N`) |
| RAM | 940 MB (`MemTotal` 964304 kB); 58 MB livres (`MemFree`) na instalação original |
| Home original | `com.google.android.leanbacklauncher` |
| App de TV ao vivo | `org.droidtv.playtv` (sintonizador `org.droidtv.tunerservice`, HDMI `org.droidtv.hdmiService`) |
| ADB | A depuração USB sozinha abre a porta TCP 5555; o aviso de RSA aparece na primeira conexão |

## O que o shell do adb recusa

| Comando | Resultado |
|---|---|
| `pm disable-user <pkg>` (e `pm disable`) | `SecurityException: Permission Denial: attempt to change component state ... uid=2000` para todos os pacotes |
| `pm hide <pkg>` | `SecurityException: Neither user 2000 nor current process has android.permission.MANAGE_USERS` |
| `dpm set-device-owner` (sem contas na TV, `device_provisioned` brevemente em 0) | `Can't set package ... as device owner`: `pm list features` não tem `android.software.device_admin`, então o serviço de política de dispositivo não faz nada e `setApplicationHidden` fica fora de alcance |

Diferentemente do [XGIMI H1](xgimi-h1.md) na mesma versão do Android, o `pm hide` também está fechado, então
o `tools/disable.sh` não tem o que chamar. O `launcher/build-and-install.sh` para na verificação de SDK (o
launcher (tela inicial) precisa do Android 8.0).

## O que funciona: o botão Disable do próprio app de Configurações

A tela de Configurações no estilo de celular ainda vem no firmware e roda com o uid de sistema, e o botão
**Disable** (Desativar) dela funciona onde o shell não funciona. Ela abre pelo adb:

```bash
adb shell am start -a android.settings.APPLICATION_DETAILS_SETTINGS -d package:<pkg>
```

Nessa tela, Direita e depois OK no controle pressionam **Disable**, e Direita e depois OK confirmam a caixa
de diálogo. **Enable** (Ativar), na mesma tela, desfaz a ação. Os pacotes desativados continuaram desativados
após reiniciar.

O botão fica acinzentado para tudo o que é assinado com a chave de plataforma da Philips, o que inclui todos
os pacotes que mais importariam aqui: `org.droidtv.candeebug` (análise de uso), `org.droidtv.usagelogger`,
`org.droidtv.nettvadvert`, `org.droidtv.nettvrecommender`, `org.droidtv.sticker`,
`org.droidtv.nettvregistration`, `org.droidtv.demome`, `org.droidtv.nettv.market`, `org.droidtv.nettvapps`,
`org.droidtv.nettvbrowser` (HbbTV, o maior processo, com cerca de 56 MB), `org.droidtv.epg`,
`org.droidtv.dms`, e também `com.teamviewer.quicksupport.addon.tpvision2k15_v1`,
`com.google.android.exoplayer.demo` e `com.google.android.tv.remote`.

Estes foram desativados por esse botão nesta unidade, com a tela Início, a TV ao vivo, as entradas HDMI e uma
reinicialização conferidas depois:

```text
com.google.android.gms              com.google.android.gsf             com.google.android.gsf.notouch
com.android.vending                 com.google.android.apps.mediashell com.google.android.katniss
com.google.android.speech.pumpkin   com.google.android.tts             com.google.android.tv.voiceinput
com.google.android.sss              com.google.android.sss.authbridge  com.google.android.partnersetup
com.google.android.onetimeinitializer com.google.android.backuptransport com.google.android.feedback
com.google.android.music            com.google.android.play.games      com.google.android.videos
com.google.android.youtube.tv       com.google.android.syncadapters.calendar com.google.android.syncadapters.contacts
com.netflix.ninja                   com.teamviewer.quicksupport.market org.droidtv.nettv_launcherapp
com.android.camera                  com.android.inputmethod.pinyin     com.android.printspooler
com.android.musicfx                 com.android.dreams.basic           com.android.htmlviewer
```

Escolha do proprietário neste aparelho usado só para TV aberta: com.google.android.gms,
com.google.android.gsf, com.google.android.gsf.notouch e com.android.vending permanecem ativados em qualquer
TV que use apps do Google.

Desativar o Play services e a Play Store foi uma escolha para uma TV que só mostra canais de radiodifusão: a
Home leanback e a TV ao vivo continuaram funcionando, e uma reinicialização voltou direto para a TV ao vivo.
`MemFree` era de 58 MB na instalação original; depois das mudanças, `dumpsys meminfo` informou cerca de 330 a
390 MB de Free RAM, incluída a memória em cache (esse número não foi medido antes das mudanças). Deixe-os
ativados se você quiser qualquer app do Google na própria TV. A pilha de TV ao vivo da Philips não foi
mexida: `org.droidtv.playtv`, `tunerservice`, `channels`, `epg`, `teletext`, `mheg`, `ci`, `xtv`, `tvserver`,
`settings`, `GlobalKey`, os serviços de HDMI/SCART/componente e `tvcontentprovider`.

## Por que os apps pré-instalados não reproduzem mais

Sem atualizações pela Play Store desde a imagem de fábrica (uma redefinição de fábrica deixa builds de 2017),
os pré-instalados falham: o Netflix 3.3.2 mostra o erro `-121`, o YouTube 1.2.7 mostra "action not allowed".
Entre os apps atuais, a build mais nova do Netflix com minSdk 22 encontrada (8.3.11) instala por cima do app
de sistema, mas a última build de API 22 do Disney+ é recusada pelo servidor dele com "update required" (as
builds atuais precisam de API 23) e o Prime Video para em "temporary problem". Uma conta nova do Google
também não conseguiu fazer login com o Play services 8.3: a etapa na web pede verificação em duas etapas e
uma espera de sete dias. Um stick de streaming no HDMI é a maneira prática de continuar usando este painel.

## Como usá-la como tela para um stick

- As entradas HDMI abrem com a URI de passthrough, que troca o painel direto para aquela porta:
  `content://android.media.tv/passthrough/org.droidtv.hdmiService%2F.HdmiService%2FHW9`. `HW9` a `HW12` são
  HDMI 1 a 4 aqui (conferido com `dumpsys hdmi_control`, caminho de roteamento `0x1000` a `0x4000`).
- A tecla TV do controle (`KEYCODE_TV`) volta para o sintonizador. O CEC (EasyLink) vem ligado por padrão,
  então a tecla Início do próprio stick também troca o painel para ele.
- Um serviço de acessibilidade com `flagRequestFilterKeyEvents` recebe de fato as teclas do controle remoto
  físico neste Android 5.1, então uma tecla Philips sem outro uso (código de tecla Android 326 neste
  controle) pode ser mapeada para o intent de passthrough em um pequeno app seu. Eventos de tecla injetados
  com `adb shell input` não chegaram ao serviço; teste com o controle de verdade.
- O único serviço de acessibilidade ativado de fábrica é o da própria Philips,
  `org.droidtv.nettvadvert/.advertisementimpressions.AdvertisementImpressionAccessibilityService`, que
  informa impressões de anúncios. Definir `enabled_accessibility_services` como o seu próprio serviço o
  substitui.

## Outras notas

- O adb de rede travou uma vez (`offline`, sem resposta ao handshake) depois de reabrir um app; só desligar e
  religar na tomada o trouxe de volta.
- Uma perda total de áudio que exige desligar e religar na tomada foi relatada neste aparelho antes de
  qualquer mudança. O serviço de áudio (`ampservice`) registra `MV_OSAL_Mutex_Lock handle is null`
  continuamente; a causa não foi isolada.
- Situação: 2026-11-04, uma unidade, um dia de uso após as mudanças acima. A TV ao vivo foi conferida pelos
  logs do decodificador de vídeo e pelo caminho de roteamento, não fonte por fonte. Não conferidos: o menu
  Sources, HbbTV, reprodução por USB.
