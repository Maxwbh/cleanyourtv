> Tradução para o português do Brasil de [examples/sony-bravia-vu1/README.md](../../../../examples/sony-bravia-vu1/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA VU1 (Android TV 11, Realtek)

Produto Android `BRAVIA_VU1_UC`, build `RTT7.210105.001` / `366.60436`. A lista em `debloat.txt` veio de uma
KD-43X7500H. Uma segunda unidade com o mesmo produto e build foi configurada em 26 de outubro de 2026 com o
launcher de referência, e as notas abaixo são sobre ela. Uma terceira unidade, uma KD-65X750H, está em
[Terceira unidade](#terceira-unidade-kd-65x750h) no final.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | A lista testada; ela desativa o launcher original por último, depois que o novo launcher é dono da tela Início |
| `config.json` | TV ao vivo para o menu Entradas do launcher, com os apps de sintonizador ocultos da grade |

**Quanto teste há por trás:** a segunda unidade teve uma sessão com um reinício, depois dois dias de uso normal.
O proprietário conferiu Home, Input, o botão de configurações e a subida de volume no controle real, e a
transmissão a partir do celular ainda funcionou com o setupwraith mantido.

## Passagem do launcher

`set-home-activity` sozinho não faz nada aqui, porque `com.google.android.tvlauncher` tem prioridade sobre
qualquer outro app de HOME. O `launcher/build-and-install.sh` cuida disso: ele inicia o novo launcher, depois
desativa o original com `pm disable-user --user 0` e confirma a Home. Depois de um reinício, a TV iniciou
direto em `com.gathin.tvhome/.MainActivity` (`wm_set_resumed_activity` passou de
`com.realtek.tv.settings/.FallbackHome` para ele). Ela não iniciou a TV ao vivo, então nem `power_on_home` nem
`boot_to_live_tv` são necessários.

## Mantendo a transmissão: o setupwraith pode ficar

Na primeira unidade, a `.MainActivity` do setupwraith respondia à HOME enquanto estava ativada. Na segunda
unidade ele foi mantido ativado e, com o tvlauncher desativado, não reivindicou a HOME.
`cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.HOME` listou apenas
`com.gathin.tvhome/.MainActivity`, `com.realtek.tv.settings/.FallbackHome` e
`com.android.tv.settings/.system.FallbackHome`. O receptor Cast lê as credenciais do setupwraith, e na segunda
unidade a transmissão pelo celular continuava funcionando dois dias depois. Portanto, se você transmite do
celular:

1. Comente a linha do setupwraith no `debloat.txt` antes de aplicá-lo.
2. Depois de `launcher/build-and-install.sh`, execute o mesmo comando `query-activities`. Se o setupwraith
   aparecer na lista, desative-o como a lista manda (a transmissão então para após o próximo reinício).

O Wi-Fi salvo da segunda unidade pertencia a `android.uid.system`, como na primeira.

## TV ao vivo e entradas

`com.android.tv` (Live Channels) é o app de TV ao vivo, mas não tem item de abertura leanback neste build,
então, com `live_tv_package` definido para ele, o launcher deixa a linha TV ao vivo fora do menu Entradas.
`com.realtek.tv.atv` é o bloco "TV" original e abre o sintonizador Realtek (`com.realtek.dtv`), então o
`config.json` usa ele. Sem canais sintonizados, ele abre a configuração de canais. HDMI 1–3 e AV vêm do
framework de entradas de TV, e trocar para HDMI executou `com.android.tv/.MainActivity`, como esperado.

## Controle remoto

Os botões Input e de configurações enviam teclas do fabricante (`getevent` EV_KEY `0x225` e `0x254`) que o
próprio firmware trata. Ambos continuaram funcionando com o launcher original desativado e sem assistente de
teclas ativado, então esta TV não precisa de `INPUT_KEY_SERVICE` nem de `HOME_KEY_SERVICE`. Manter o Volume
pressionado ainda sobe progressivamente.

## Terceira unidade (KD-65X750H)

Uma KD-65X750H (EUA/Canadá) com o mesmo produto `BRAVIA_VU1_UC` e build `366.60436`, via Ethernet,
configurada em 22 de outubro de 2026 e usada por 8 dias, sem nada reativado. Ela aplicou parte do
`debloat.txt`. Manteve o Assistente, a proteção de tela Ambient, TTS, `tvrecommendations`, setupwraith, o
armazenamento de calendário, a galeria, o visualizador de HTML e o seletor de papel de parede animado, e
acrescentou o Play Games e a configuração de instalação automática da Play da Sony (hoje na lista), além de
YouTube Music e Disney+ (comentados, escolha do proprietário). O `launcher/build-and-install.sh` desativou o
launcher original depois que o novo se tornou dono da tela Início, e um reinício manteve tudo como estava.

- **setupwraith** novamente não reivindicou HOME com o tvlauncher desativado. Ele é dono de uma rede Wi-Fi
  salva nesta unidade, então, em uma TV que usa Wi-Fi, execute a verificação de `cname` do `debloat.txt` antes
  de desativá-lo.
- **Controle remoto:** Netflix, YouTube, Prime Video, Input e o botão do microfone foram apertados no controle
  real com o launcher original desativado: todos funcionam, sem assistente de teclas. A tecla Ajuda abre
  `com.sony.dtv.smarthelp`, então não faz nada depois que aquela linha é aplicada.
- **Seletor de HDMI:** `com.android.tv` e `com.realtek.tv.atv` respondem a um URI passthrough de HDMI, então as
  linhas de HDMI do launcher abrem uma caixa "Open with: TV / TV", e "Always" nunca é aplicado. Qualquer das
  escolhas reproduz a entrada. A tecla Input do controle passa pelo `smartui` e não tem caixa.
- **TV ao vivo no dock:** `hidden_apps` também mantém um app fora do dock, então, para colocar a TV ao vivo no
  dock, tire `com.realtek.tv.atv` de `hidden_apps` e acrescente-o a `dock_apps`, com `app_labels`
  `com.realtek.tv.atv=Live TV` e `app_banners` `com.realtek.tv.atv=banner_tv`.
