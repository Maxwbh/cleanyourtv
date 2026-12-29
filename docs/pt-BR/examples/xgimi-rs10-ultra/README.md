> Tradução para o português do Brasil de [examples/xgimi-rs10-ultra/README.md](../../../../examples/xgimi-rs10-ultra/README.md). Em caso de divergência, prevalece a página em inglês.

# Projetor XGIMI RS10 Ultra (Android 9)

Testado em um projetor XGIMI RS10 Ultra (`ro.product.model=XGIMI TV`, `ro.product.device=pig_chivalrous`)
na placa MediaTek m7642, Android 9 / SDK 28, build `PPR2.180905.006.A1` (`xgimi10101741`), firmware
GMUI 6 da China. 4 GB de RAM (`dumpsys meminfo` informa 3,714,636 kB no total), 106 pacotes, nenhum desativado
de fábrica.

**Quanto teste há por trás:** uma sessão em 2026-10-31 com quatro reinicializações, não os vários dias que o
[CONTRIBUTING](../../CONTRIBUTING.md) pede. Todos os pacotes foram aplicados em cinco lotes com uma
captura de tela entre eles; o launcher (tela inicial), HDMI 1/2, Configurações, Wi-Fi e a biblioteca de apps foram verificados após
a reinicialização.

## O que esta pasta contém

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 21 pacotes que foram desativados, agrupados e comentados; `com.xgimi.upgrade` está comentado para que a lista padrão mantenha o OTA |
| `config.json` | O dock do autor (SmartTube, Netflix, VidHub), 4 colunas, sem preenchimento, `stock_home_redirect`, `key_filter` false, a ação de entrada HDMI e os dois blocos somente LAUNCHER |
| `tv.json` | Entrada no índice de TVs suportadas |
| `README.md` | Notas para este firmware: ADB, Configurações, passagem da tela inicial, dock |

## Notas críticas para esta TV

1. **Não há chave do ADB que funcione.** As Developer options (Opções do desenvolvedor) e o menu de fábrica não expõem uma chave
   do ADB que funcione neste build. O ADB foi aberto com um assistente local executando os dois comandos `setprop` abaixo.
   Não inicie os pacotes de fábrica (`mediatek.factorymenu.ui`, `com.xgimi.minitvfactory`) para procurar
   uma; as regras do repositório proíbem iniciar pacotes de fábrica/teste. O firmware informa
   `ro.adb.secure=0`: enquanto o adbd roda, qualquer dispositivo na rede local tem um shell. Pare-o com
   `setprop ctl.stop adbd` ou uma reinicialização quando terminar.
2. **A tela inicial original volta.** O `com.xgimi.xrmservice` reativa o `com.xgimi.home` nas teclas dele no
   controle. `stock_home_redirect=com.xgimi.home` com `HOME_KEY_SERVICE=1` manda a tela inicial dele de volta para
   o novo launcher; o launcher original em si é desativado pelo `launcher/build-and-install.sh`.
3. **O `HomeKeyService` é removido a cada boot.** `restore_key_services: true` não o colocou de volta
   (quatro reinicializações); o assistente BOOT_COMPLETED do autor o adiciona de novo. Sem esse assistente, adicione-o de novo via
   ADB após uma reinicialização (comando abaixo).
4. **As Configurações são uma janela de serviço, não uma Activity.** A pílula Configurações do launcher precisa de uma pequena
   activity auxiliar em `settings_fallback_components`; essa chave existe só no `config.xml`, então um envio de tema
   não consegue levá-la.
5. **HDMI:** `input_action=com.xgimi.action.hdmiPlayer` abre
   `com.xgimi.xhplayer/.InputActivity`. O `xhplayer` está oculto da tela inicial em `config.json`, mas o
   menu de Entradas ainda o abre.
6. **Apps somente LAUNCHER:** 极米投屏 e File Manager têm uma entrada LAUNCHER, mas não uma entrada LEANBACK;
   `library_apps` os inclui, ou o launcher não os lista.
7. **OTA:** `com.xgimi.upgrade` está comentado para que a lista padrão mantenha as atualizações; a TV do autor
   o desativa por escolha (descomente para ficar igual).
8. **Proteção de tela:** `com.xgimi.atmosphere` está desativado na lista; o autor usa o Aerial Views, com
   a proteção de tela de relógio do launcher como reserva.

## Aplicar

```sh
TV_HOST=<tv ip> tools/disable.sh examples/xgimi-rs10-ultra/debloat.txt
```

Windows:

```powershell
tools\disable.ps1 -TvHost <tv ip> examples\xgimi-rs10-ultra\debloat.txt
```

## Launcher e tela inicial

Instale o launcher depois da lista. A tela inicial original é desativada pelo script de instalação, não pela lista:

```sh
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1 STOCK_LAUNCHER=com.xgimi.home launcher/build-and-install.sh
```

`stock_home_redirect=com.xgimi.home` em `config.json` e `HOME_KEY_SERVICE=1` seguram a Home:
o `com.xgimi.xrmservice` reativa o `com.xgimi.home` nas teclas dele no controle, e o redirecionamento manda a tela
inicial dele de volta para o novo launcher. A tela inicial original é
`com.xgimi.home/com.xgimi.module.cellview.home.ui.HomeActivity`.

## ADB neste firmware

As Developer options e o menu de fábrica não expõem uma chave do ADB que funcione neste build. O ADB foi
aberto executando estes dois comandos a partir de uma pequena activity auxiliar local (não faz parte deste repositório):

```sh
setprop service.adb.tcp.port 5555
setprop ctl.start adbd
```

A unidade então responde a `adb connect <projector ip>:5555` e a `tools/tv.py`. Não inicie os pacotes de
fábrica (`mediatek.factorymenu.ui`, `com.xgimi.minitvfactory`) para procurar uma chave; as regras do
repositório proíbem iniciar pacotes de fábrica/teste. O firmware informa `ro.adb.secure=0`: enquanto o adbd está
rodando, qualquer dispositivo na rede local tem um shell. Pare-o com `setprop ctl.stop adbd` ou uma reinicialização quando
terminar.

## As Configurações são uma janela de serviço

O `com.android.newsettings` não tem activity `android.settings.SETTINGS`; a interface de Configurações dele é uma janela de
serviço flutuante:

```sh
am startservice -n com.android.newsettings/com.xgimi.newsettings.SettingService \
  -a com.xgimi.settings.SETTINGS -d 'Settings://com.xgimi.settings/main'
```

A pílula Configurações do launcher recorre a `settings_fallback_components`; essa chave existe só no `config.xml`,
então defina-a como uma pequena activity auxiliar que inicie o serviço acima antes de compilar. O autor usou uma
auxiliar local; a biblioteca de apps ainda lista o app Settings, e a entrada de configurações da XGIMI também pode ser
aberta pela biblioteca de apps.

## HomeKeyService a cada boot

A GMUI 6 remove `com.gathin.tvhome/.HomeKeyService` de `enabled_accessibility_services` a cada boot.
`restore_key_services: true` não o colocou de volta (testado em quatro reinicializações); o assistente do autor
o adiciona de novo a partir de um receiver BOOT_COMPLETED. Sem esse assistente, após uma reinicialização, reative-o via ADB:

```sh
settings put secure enabled_accessibility_services "com.xgimi.duertts/com.xgimi.duertts.MonitorService:com.gathin.tvhome/.HomeKeyService"
settings put secure accessibility_enabled 1
```

O `com.xgimi.duertts` é o serviço de voz/TTS existente; mantenha-o na lista.

## Entradas e o dock

- HDMI 1 (conectada) e HDMI 2 abrem em `com.xgimi.xhplayer/.InputActivity`;
  `input_action=com.xgimi.action.hdmiPlayer`.
- O `config.json` fixa SmartTube, Netflix e VidHub; `fill_dock=false` deixa o quarto espaço das 4 colunas
  vazio. O Dangbei Market não está no dock.
- `library_apps` inclui 极米投屏 (`com.xgimi.wirelessscreen`) e File Manager
  (`com.xgimi.filemanager`): os dois têm uma entrada LAUNCHER, mas não uma entrada LEANBACK, então, de outra forma, o launcher
  não os listaria.
- O autor usa o Aerial Views como proteção de tela do sistema; `com.xgimi.atmosphere` está desativado na
  lista. A proteção de tela de relógio do próprio launcher continua como reserva.

## OTA

`com.xgimi.upgrade` está comentado no `debloat.txt` para que a lista padrão mantenha as atualizações de firmware. A
TV do autor o desativa por escolha; descomente a linha e execute `tools/disable.sh` de novo para fazer o mesmo. Os
pacotes de loja/conta/pagamento da XGIMI são desativados por escolha do dono na lista.

## Restaurar

```sh
TV_HOST=<tv ip> tools/restore.sh examples/xgimi-rs10-ultra/debloat.txt com.xgimi.home
```

Windows:

```powershell
tools\restore.ps1 -TvHost <tv ip> examples\xgimi-rs10-ultra\debloat.txt -Stock com.xgimi.home
```

A linha Undo no `debloat.txt` passa o mesmo `com.xgimi.home`.
