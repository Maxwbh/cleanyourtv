> Tradução para o português do Brasil de [docs/devices/sony-x9000h-cn.md](../../devices/sony-x9000h-cn.md). Em caso de divergência, prevalece a página em inglês.

# Sony X9000H (firmware da China): passagem do launcher e notas de debloat

Relato do dono sobre um X9000H do mercado chinês. O modelo comercial foi informado pelo dono; o Android expõe
o modelo da plataforma, então um X9000H de outra região pode se comportar de forma diferente. Uma lista de pacotes testada para
esta unidade está em [`examples/sony-x9000h-cn/debloat.txt`](../../../examples/sony-x9000h-cn/debloat.txt).

![Launcher de referência no X9000H](../../devices/sony-x9000h-cn-home.png)

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo comercial informado pelo dono | Sony X9000H (família KD-55/65/75X9000H) |
| Fabricante | `Sony` |
| Modelo / produto Android | `BRAVIA VH1` / `BRAVIA_VH1` |
| Dispositivo | `BRAVIA_VH1` |
| Android / API | `12` / `31` |
| Fingerprint do build | `BRAVIA_VH1_CN-user 12 STT2.230505.001.S89 625561 release-keys` |
| Patch de segurança | `2025-09-01` |
| ABIs de aplicativos | `armeabi-v7a` |
| RAM | 2,997,592 kB (~2.9 GB) |
| ID de cliente do Google | `android-sonyfy20-tv` (firmware da China: sem GMS, sem Play Store) |
| SoC | MediaTek MT5895 (conforme relatado pelo dono) |

`ro.build.characteristics` é `nosdcard,tv`. O sufixo `_CN` aparece só no fingerprint e no ID de exibição
do build; `getprop ro.product.model` informa o genérico `BRAVIA VH1`.

## Tela inicial original e passagem

O componente da tela inicial original nesta unidade era:

```text
com.dangbei.TVHomeLauncher/com.dangbei.leard.leradlauncher.ui.sony.main.MainActivity
```

É o 当贝桌面 ("电视桌面"), um priv-app de sistema em
`/system/system_ext/priv-app/ChinaHome.apk`. Este firmware não traz launcher (tela inicial) do Google TV / Android TV;
应用中心 é `com.sony.dangbeimarket`, uma loja da Dangbei. Como o Dangbei não é um dos
`KNOWN_STOCK_LAUNCHERS` do `build-and-install.sh`, o script se recusaria a adivinhá-lo. O launcher
foi, portanto, compilado a partir da main e instalado com:

```sh
adb install -r launcher/app/build/outputs/apk/release/app-release.apk
adb shell am start -W -a android.intent.action.MAIN -c android.intent.category.HOME -n com.gathin.tvhome/.MainActivity      # Status: ok, cold start 926 ms
adb shell cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity
```

O Dangbei foi deixado ativado como fallback (`STOCK_LAUNCHER=none`). Após um `svc power reboot`:

- `cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME`
  ainda resolvia para `com.gathin.tvhome/.MainActivity`;
- o launcher era a janela em foco após o boot;
- a tecla Início voltava para ele a partir das Configurações do sistema e do painel de entradas.

O alvo de restauração é o componente Dangbei acima. Ele nunca foi desativado, então restaurar a tela inicial é uma
única chamada de `set-home-activity` depois que o launcher de referência for desinstalado.

## TV ao vivo e HDMI

- Pacote de TV ao vivo / player: `com.sony.dtv.tvx`, activity no launcher `com.sony.dtv.tvx/.MainActivity`.
- `KEYCODE_TV_INPUT` abriu uma janela de entradas do `com.android.systemui` e Início voltou ao launcher
  de referência, então o `InputKeyService` opcional do launcher não foi ativado.
- A própria estrutura de entradas não foi exercitada além disso: nenhuma fonte HDMI foi trocada e a recepção
  do sintonizador não foi verificada.

Mantenha `com.sony.dtv.tvinput.*`, `com.sony.dtv.tvapi`, `com.sony.dtv.sonysystemservice`,
`com.sony.dtv.sonyvendorservice`, `com.sony.dtv.settingsprovider`,
`com.sony.dtv.systemupdate`/`update`, `com.sony.dtv.braviasync*`, `com.sony.dtv.partnerkeycn` (ele
guarda chaves de enclave/DRM) e todos os `com.mediatek.*`. Eles controlam HDMI, o sintonizador, DRM, OTA, CEC e o
controle remoto.

## Notas de debloat

- 33 pacotes foram desativados com `pm disable-user` (nada foi desinstalado) e verificados com reinicialização; outros cinco
  já estavam desativados de fábrica (`mysony`, `livingfit`, `iot`, `b2b.vendorprotocol`,
  `b2b.softap`). A lista está em `examples/sony-x9000h-cn/`.
- Este build da China **não** tem Samba TV (`tv.samba.ssm`), nenhum pacote de feedback do Google e nenhum
  `com.sony.dtv.promos` / `sonyselect` / `sonytab`. Não há ACR da Sony nem ID de publicidade para
  remover aqui. As superfícies de anúncio são a tela inicial/loja da Dangbei, o HappyCast e os apps de conteúdo
  pré-instalados.
- Mantidos pelo dono: `com.sony.dangbeimarket` (应用中心), `com.hpplay.happyplay.aw` (乐播投屏 —
  o único caminho de transmissão sem Google Cast) e `com.dangbei.TVHomeLauncher`.
- `com.sony.dtv.b2b.hotelmode` é `PERSISTENT`. `pm disable-user` define `enabled=3` e os
  componentes dele param, mas o system_server ainda inicia o processo após uma reinicialização (~6 MB de PSS, medidos
  com `dumpsys meminfo`). Não espere que o processo desapareça; o pacote continua desativado.
- Desativar `com.sonyericsson.idd.agent` para o agente Java, mas os daemons nativos `iddd` e
  `idd-logreader` (vendor `vendor.semc.system.idd`) continuam rodando. Só o root os para.

## Escopo da validação

Verificado ao longo de vários dias de uso:

- instalação do APK, inicialização explícita do launcher (`Status: ok`), resolução da tela inicial preferida, retorno pela tecla Início
  a partir das Configurações e do painel de entradas;
- as 33 desativações sobreviveram a um `svc power reboot` (`pm list packages -d` ainda as mostrava);
- a loja da Dangbei, o HappyCast e o Dangbei Home mantidos continuavam ativados;
- nenhum novo travamento atribuível aos pacotes desativados apareceu em `logcat -b crash`. O
  log de boot contém travamentos preexistentes do firmware em `com.sonyericsson.dlna`,
  `com.android.statementservice` e `com.mediatek.dmagent`, sem relação com esta lista.

Não verificado: boot a frio depois de desligar da tomada, troca real de entrada HDMI, transmissão, entrada de voz,
recepção do sintonizador, reprodução DRM/Netflix, redefinição de fábrica.

Este relato omite o endereço de rede, números de série, Android ID e detalhes de conta.
