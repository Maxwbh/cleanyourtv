> Tradução para o português do Brasil de [examples/sharp-2t-c43gh3000x/README.md](../../../../examples/sharp-2t-c43gh3000x/README.md). Em caso de divergência, prevalece a página em inglês.

# SHARP 2T-C43GH3000X

Testado em um SHARP 2T-C43GH3000X ("SHARP 2K Smart TV", device umeda, product SW7_SHARP_PH, placa
Skyworth, MediaTek mt5867), Google TV no Android 11 (SDK 30), firmware RTM9.241015.159, Filipinas, novembro
de 2026. É a mesma família de placa e firmware do `examples/sharp-32gf3265e/debloat.txt`, que desativa alguns
pacotes a menos. Apesar do nome, `examples/sharp-2t-c32gh3000i/` é uma placa diferente (beomil, Google TV 14).

## Aplicar

1. Debloat: `TV_HOST=<tv ip> tools/disable.sh examples/sharp-2t-c43gh3000x/debloat.txt`
2. Instale o launcher do repositório como Home. O script desativa o launcher original sozinho assim que o novo
   assume a Home:
   `TV_HOST=<tv ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh`
3. A primeira instalação para na RecoveryActivity do setupwraith, como em outros aparelhos com Google TV.
   Desative o setupwraith (as últimas linhas da lista, depois da verificação de Wi-Fi no cabeçalho dela) e rode
   a instalação de novo.

Desfazer: `TV_HOST=<tv ip> tools/restore.sh examples/sharp-2t-c43gh3000x/debloat.txt com.google.android.apps.tv.launcherx`

## Teclas do controle

- A **engrenagem** chega como o HID usage 0x0C009F, que o kernel informa como `KEY_UNKNOWN`; o Android vê o
  keycode 83. Com o launcherx desativado, ela não faz nada até o assistente de tecla Início do launcher a
  assumir: defina `settings_key_keycodes` como 83 em `launcher/app/src/main/res/values/config.xml` (ou em um
  tema) e instale com `HOME_KEY_SERVICE=1`. `settings_key_panel` true abre o painel de configurações rápidas do
  launcher em vez das Configurações em tela cheia.
- **Profile** (ícone de pessoa) é uma tecla global de `com.smartdevice.global.service`, cujo
  `SkwGlobalKeyReceiver` inicia o Daily Key (`com.smartdevice.myapp`). Com o Daily Key desativado, o receiver
  trava (`ActivityNotFoundException ... com.smartdevice.myapp/...ui.MainActivity` em `logcat -b crash`) e a
  tecla não faz nada. Ou deixe `com.smartdevice.myapp` ativado, ou dê outro destino à tecla com `app_keys`: o
  assistente de tecla Início vê o toque antes do receiver de teclas globais.
- **Input, Netflix, Prime Video, YouTube e o microfone** continuaram funcionando com o launcherx desativado e
  sem assistente extra.

## Notas

- Volume mantido pressionado: com o assistente de tecla Início vinculado, uma tecla de Volume mantida dá um passo
  por toque, como em outros aparelhos com Android 11 e 12 (`docs/devices/tcl-55p71b-g09-key-repeat.md`).
  `volume_pauses_filter` true traz isso de volta para um toque seguido de uma pressão mantida dentro de 4 s; a
  engrenagem e as teclas de app voltam a funcionar quando a pausa acaba. O Spotify, enquanto toca, grava o
  volume um passo atrás do controle, então manter pressionado engasga nele; é o app, não o assistente.
- Voz: o Assistant abriu apps, respondeu perguntas e passou "play ... on YouTube" para o YouTube com o
  launcherx desativado. O primeiro comando depois da configuração uma vez falhou com
  `provider.OPEN ... UNKNOWN_ERROR` (`docs/TROUBLESHOOTING.md`) e funcionou ao ser repetido.
- Depois de uma reinstalação do launcher, o assistente de tecla Início uma vez ficou vinculado e marcado como
  travado em `dumpsys accessibility`, e não recebia teclas. Reescrever `enabled_accessibility_services`
  (limpar, desligar a acessibilidade, gravar de volta) o vinculou de novo.
- Wi-Fi: o setupwraith era dono de um hotspot de celular salvo durante a configuração inicial; a rede de casa
  pertencia ao sistema. Esquecer o hotspot permitiu que o `tools/disable.sh` desativasse o setupwraith sem
  mexer na conexão.
- O DNS privado funciona neste aparelho: `dns.adguard-dns.com` foi validado, domínios de anúncios resolveram
  para 127.0.0.1, e a Netflix e o YouTube continuaram resolvendo. Configure nas configurações de rede da TV;
  esta pasta não o configura.
- O aparelho tem cerca de 1,4 GB de RAM com muito pouco livre; a proteção de tela ambiente do Google foi
  substituída pelo relógio do launcher e depois desativada.
