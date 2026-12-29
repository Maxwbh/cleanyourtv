> Tradução para o português do Brasil de [examples/vu-vibe-tv/README.md](../../../../examples/vu-vibe-tv/README.md). Em caso de divergência, prevalece a página em inglês.

# Vu VIBE TV

- **Modelo:** Vu VIBE TV (`ro.product.model` = `Vu VIBE TV`), device `bandra`, fabricante KONKA, SoC Realtek
- **Sistema:** Google TV / Android 14 (SDK 34), firmware `UKRC.260302.018`
- **Região:** Índia
- **RAM:** ~1,3 GB

## Notas

- **Sideload:** APKs instalam por ADB com `pm install -r`; sem `INSTALL_FAILED_VERIFICATION_FAILURE`, sem
  bloqueio de assinatura de HOME. O SDK 34 está acima do `minSdk` 26 do launcher.
- **Tomada do Home:** o launcher original é `com.google.android.apps.tv.launcherx`. Neste build, o assistente
  de configuração `com.google.android.tungsten.setupwraith` também reivindica o Início e o toma quando o
  launcherx é desativado, então o `build-and-install.sh` informa isso e ele também precisa ser desativado. A
  rede Wi-Fi salva dele pertence ao sistema (uid 1000), não ao setupwraith, então desativá-lo não derruba o
  Wi-Fi neste aparelho. `set-home-activity` sozinho não desalojou o launcherx (prioridade mais alta); tanto o
  launcherx quanto o setupwraith precisam ser desativados.
- **Entradas:** HDMI 1-4 e AV são registradas no `TvInputManager` por `com.realtek.tv.passthrough`, então o
  menu de Entradas do launcher as lista nativamente. O app de TV ao vivo é `com.realtek.tv` (definido como
  `live_tv_package`).
- **Bloco do HDMI 1:** este aparelho traz `com.mpiero.android.tvhdmi1`, um atalho que pode ser aberto pelo
  leanback e abre o HDMI 1 diretamente. O `config.json` daqui o fixa como o primeiro bloco da dock, com o
  rótulo "HDMI 1". Apontar `live_tv_package` para ele e definir `boot_to_live_tv` faz um boot a frio cair no
  HDMI 1 (não está nesta configuração compartilhada; isso tira a linha de Entradas do sintonizador real, o
  que só é aceitável se você nunca assiste à TV aberta).
- **Voz para texto:** o Google Assistente / busca por voz (`com.google.android.katniss`) está desativado, mas
  o ditado por voz do teclado é um serviço separado (o IME de voz `com.google.android.tts`) e continua
  funcionando; defina `voice_recognition_service` como o reconhecedor de TTS do Google se um campo de texto
  não oferecer microfone.
- **Botões de apps do controle:** o controle tem botões YouTube e Netflix. O tratador da Realtek
  (`com.realtek.globalkeyhandler`) os captura e reenvia ao launcherx (`GlobalKeyListener_Receiver`), então,
  quando o launcherx é desativado, eles param de funcionar. Eles enviam YouTube = keycode 190 (scancode 569),
  Netflix = 191 (scancode 758); `app_keys` no `config.json` daqui os remapeia, instalado com
  `INPUT_KEY_SERVICE=1`.
- **Troca do filtro de teclas:** este firmware perde a repetição automática do volume sempre que qualquer
  serviço de acessibilidade que filtre teclas está vinculado (o caso do TCL G09 em `docs/devices/`). Com o
  `InputKeyService` ligado e `key_filter` true, os botões de apps funcionam, mas manter o volume anda um passo
  por toque; `key_filter` false traz a rampa de volta, mas os botões de apps param de funcionar. Aqui é tudo ou
  nada; esta configuração mantém `key_filter` true (botões em vez da rampa).
- **Ligar na energia:** nenhuma opção que funcione foi encontrada. `settings put global boot_power_on_key 0`
  não teve efeito; o aparelho ainda precisa de um toque no botão de energia do controle depois que a energia é
  aplicada. Deixado no padrão.
- **DNS privado:** um resolvedor que bloqueia anúncios funciona (Android 14). Um Pi-hole na LAN cobre isso sem
  mudar a TV.

## Manter / restaurar o launcher original do Google TV

O launcherx é deixado instalado, mas desativado. Para voltar a ele:

```bash
TV_HOST=<tv ip> tools/tv.py "pm enable com.google.android.apps.tv.launcherx"
TV_HOST=<tv ip> tools/tv.py "cmd package set-home-activity com.google.android.apps.tv.launcherx/.home.HomeActivity"
```
