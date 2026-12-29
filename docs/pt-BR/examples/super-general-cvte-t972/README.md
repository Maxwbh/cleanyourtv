> Tradução para o português do Brasil de [examples/super-general-cvte-t972/README.md](../../../../examples/super-general-cvte-t972/README.md). Em caso de divergência, prevalece a página em inglês.

# Super General (CVTE TP.SK708D.PC821, Android 9): notas

Feito remotamente em um aparelho. Debloat a partir de `debloat.txt`; a tela Início é um launcher de terceiros, o
[Afnon](https://github.com/egyjs/afnon-android-tv-launcher), não o launcher de referência.

## 1. Ligue o ADB de rede

Não há tela de Opções do desenvolvedor. O ADB está no menu de fábrica da CVTE:

1. Primeiro troque para uma fonte (TV ou HDMI). O menu de fábrica não abre a partir do launcher.
2. No controle, aperte **MENU** e depois **1 1 4 7** rapidamente. O Factory Menu abre.
3. **DEBUG → ADB ENABLE → ON.**
4. Saia do menu com Voltar. Não mexa em mais nada lá: algumas entradas restauram a TV para os padrões de fábrica.
5. No computador: `adb connect <tv ip>:5555`.

O ADB de rede fica ligado entre reinícios (`persist.service.adb.enable=2`) até ser desligado no mesmo menu.
O firmware é `userdebug`, então `run-as` e a maioria das chamadas `settings put` funcionam.

Nunca inicie os pacotes de fábrica (`com.cvte.fac.menu`, `com.cvte.factory.*`) por ADB; eles são mantidos, não
desativados.

## 2. Acesso remoto (opcional)

O aparelho foi configurado de outro país pelo [Tailscale](https://tailscale.com) (instala-se pelo Google Play no
Android 9), depois `adb connect <tailscale ip>:5555`.

- Torne-o a VPN sempre ativa para que ele volte depois de um reinício:
  `adb shell settings put secure always_on_vpn_app com.tailscale.ipn` (desfazer:
  `settings delete secure always_on_vpn_app`).
  Verificado após reinício: o Tailscale e o ADB de rede voltaram cerca de um minuto depois do boot.
- Nunca o desative nem force a parada dele de forma permanente se ele for o seu único caminho de acesso.
- O [scrcpy](https://github.com/Genymobile/scrcpy) (v5.0.1) mostra e controla a tela pela mesma conexão ADB.
  O AnyDesk instala, mas só consegue visualizar: este firmware não tem o plugin de controle do AnyDesk.

## 3. Debloat

`TV_HOST=<tv ip> tools/disable.sh examples/super-general-cvte-t972/debloat.txt`, e depois:

- **O Google Play Services vem desativado pelo sistema** (`enabled=3`), então o Google Play não faz nada:
  `adb shell pm enable com.google.android.gms`. Ele continuou ligado depois de um reinício.
- Verifique a RAM depois com `adb shell dumpsys meminfo | head -40` (aparelho low_ram, ~1 GB).

## 4. Launcher

- Existe uma FallbackHome neste build, então desativar o launcher original (`com.cvte.tv.launcher.highend` e
  `.skin`) depois que a nova tela Início for definida é seguro. Desfaça com
  `TV_HOST=<tv ip> tools/restore.sh examples/super-general-cvte-t972/debloat.txt com.cvte.tv.launcher.highend`.
- Idioma do sistema: Configurações → Idioma (o árabe funcionou; launchers RTL o seguem).
- **Nome do Wi-Fi**: o Android 9 esconde o nome da rede de apps sem localização. Um launcher que o mostra precisa
  de `adb shell pm grant <launcher package> android.permission.ACCESS_FINE_LOCATION`.

## 5. Teclas do controle

As teclas de app estão ligadas ao serviço de atalhos da CVTE (`com.cvte.tv.api.impl`), que lê o arquivo
somente leitura `/vendor/menu_config_xml/hotkey.xml`. Elas funcionam a partir de qualquer app e não precisam de
serviço de acessibilidade:

| Tecla | Keycode | Abre |
|---|---|---|
| SETTING | 1110 | `com.cvte.settings` |
| YouTube | 1111 | YouTube |
| NFX | 1112 | `com.netflix.mediaclient`, senão `com.stark.store` |
| ESHARE | 1113 | `com.ecloud.eshare.server` |
| SOURCE | `KEYCODE_TV_INPUT` | nada: o firmware a passa para o app em primeiro plano |

- **SOURCE**: o launcher original abria `com.cvte.tv.globalui/.InputSourceActivity`. Uma tela Início substituta precisa
  fazer o mesmo, ou a tecla não faz nada na tela inicial. Dentro de outros apps, aperte Home antes.
- **Volume mantido pressionado**: um serviço de acessibilidade que filtra teclas
  (`FLAG_REQUEST_FILTER_KEY_EVENTS`) faz o Android reinjetá-las, e teclas injetadas nunca se repetem, então o
  Volume move um passo por pressão mantida. Neste firmware, o serviço de atalhos já responde às teclas, então o
  filtro de teclas de um launcher não é necessário; deixe-o desligado.
- **Testes**: `adb shell input keyevent 1112` chega ao serviço de atalhos, então as teclas de app podem ser
  testadas por ADB.
- **NFX sem Netflix**: a tecla está ligada diretamente ao nome do pacote. Desinstalar a Netflix (um app comum
  aqui) e instalar um app minúsculo com o mesmo nome de pacote, cuja única activity abre outro app, redireciona
  a tecla.
- **ESHARE**: o EShare é um app de sistema assinado pela CVTE, então não pode ser substituído desse jeito. O
  serviço de acessibilidade de um launcher pode observar a janela do EShare e abrir outro app no lugar (a opção
  `redirects` do Afnon faz isso).

## 6. Transmissão (cast)

- O EShare (v6.4.17, 2020) é um app de sistema e não pode ser atualizado; apps de celular mais novos do EShare
  param de se conectar a ele.
- O receptor Miracast embutido (`com.droidlogic.miracast`) funciona a partir do bloco Cast / Smart View de um
  celular Android.
- O nome dele vem de `settings put global wifi_p2p_device_name "<name>"` e só aparece depois de um reinício.
  Defina `settings put global device_name` e `settings put secure bluetooth_name` com o mesmo nome.

## Solução de problemas

| Problema | Causa | Correção |
|---|---|---|
| O menu de fábrica não abre | MENU 1147 apertado no launcher, ou devagar demais | Troque para TV/HDMI antes, depois MENU 1 1 4 7 rapidamente |
| O Google Play não faz nada / não abre | Play Services desativado pelo firmware | `pm enable com.google.android.gms` |
| O volume move um passo por pressão mantida | O serviço de acessibilidade do launcher filtra teclas | Desligue o filtro de teclas dele (veja Teclas do controle) |
| SOURCE não faz nada | O firmware a deixa para o app em primeiro plano | Aperte Home antes; o app de Home precisa abrir `InputSourceActivity` |
| NFX não faz nada | Ela abre a Netflix (ou a loja Stark) e ela está desativada | Reative-a, ou instale um substituto com o mesmo pacote |
| O launcher não mostra o nome do Wi-Fi | Sem permissão de localização (Android 9) | `pm grant <pkg> android.permission.ACCESS_FINE_LOCATION` |
| YouTube "carregando para sempre", Play Store `ERR_NAME_NOT_RESOLVED`, depois de um reinício | O DNS do Tailscale (100.100.100.100) parou de encaminhar; IP puro ainda funciona | Reinicie o Tailscale: `am force-stop com.tailscale.ipn`, depois abra-o. Desligar "Use Tailscale DNS" deixou o Android 9 sem DNS nenhum. Definir um nameserver no console de administração do Tailscale talvez resolva de vez (não testado) |
| O DNS privado (por exemplo, AdGuard) não tem efeito | O Tailscale manda todo o DNS para o próprio resolvedor enquanto está ativo | Use as configurações de DNS do Tailscale em vez disso |
| O serviço de acessibilidade de um launcher para de funcionar depois de `pm install -r` e `am force-stop` | O Android 9 deixa o vínculo morto (`dumpsys activity services <pkg>` mostra) | Reinicie. Da próxima vez não force a parada logo depois de instalar |
| Depois de uma atualização, o serviço de acessibilidade roda com configurações antigas (por exemplo, filtro de teclas ainda ligado) | O Android 9 mantém as capacidades antigas do serviço | `settings put secure enabled_accessibility_services com.example.none/.X`, espere um segundo e depois volte para o serviço real |
| `adb install` / `install-multiple` morre no meio numa conexão lenta | O stream é derrubado | `adb push` dos APKs para `/data/local/tmp` (repita cada um), depois `pm install-create -r -S <total>`, `pm install-write -S <size> <id> <n> <path>` por APK, `pm install-commit <id>` |
| Um app de sites de Play/APK não instala | Só 32 bits (armeabi-v7a), Android 9 | Escolha um build com Android mínimo 9 (API 28) ou menor e um split `armeabi-v7a`; muitas versões de apps de 2026 exigem Android 12 |
| `adb exec-out screencap` trava | Conexão lenta | `screencap -p /data/local/tmp/s.png`, depois `adb pull` |
| O AnyDesk mostra a tela, mas não consegue controlá-la | Sem plugin OEM do AnyDesk neste firmware | Use o scrcpy por ADB |
