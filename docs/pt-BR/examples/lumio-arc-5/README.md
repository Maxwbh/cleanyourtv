> Tradução para o português do Brasil de [examples/lumio-arc-5/README.md](../../../../examples/lumio-arc-5/README.md). Em caso de divergência, prevalece a página em inglês.

# Projetor Lumio Arc 5 (Google TV em placa MediaTek)

Notas e lista de debloat para o **projetor Lumio Arc 5** (SDMC himalaya, MediaTek MT9630), rodando Google TV sobre Android 14 (build de firmware `UKNV.260904.001`). Testado no aparelho de verdade; todos os 16 pacotes desativados sobreviveram a uma reinicialização a frio sem nenhuma mudança.

A [lista de debloat](../../../../examples/lumio-arc-5/debloat.txt) desativa 16 pacotes: feedback e telemetria do Google, serviços de backup em segundo plano, atribuição de anúncios e pré-instalados não usados.

## Arquivos nesta pasta

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 16 pacotes que foram desativados, agrupados e comentados |
| `tv.json` | Metadados do modelo para as tabelas da lista de TVs |
| `README.md` | Esta página |

## Cuidados essenciais: projetor, apps instalados por sideload e USB

1. **Hardware e sensores do projetor**:
   **Não** desative pacotes que gerenciam as configurações do motor óptico, os sensores de distância ToF (Time-of-Flight), os motores de passo do foco automático, a correção automática de trapézio STR8, o desvio de obstáculos, o ajuste à tela ou a calibração de imagem. Sempre inspecione pacotes OEM/MediaTek desconhecidos com `dumpsys package` antes de mudá-los.
2. **Apps da Lumio e atualizações do sistema**:
   Mantenha ativos todos os pacotes oficiais da Lumio (incluindo o TLDR), os serviços de atualização OTA do sistema e os apps instalados pelo usuário ou por sideload (`pm list packages -3`).
3. **Armazenamento USB e reprodução de mídia**:
   Para tocar filmes e vídeos locais de pendrives ou HDs externos, preserve todos os componentes de armazenamento USB, OTG e indexação de mídia (`com.android.externalstorage`, `com.android.documentsui`, `com.android.providers.media`, `com.android.providers.downloads` e os gerenciadores de USB/arquivos da MediaTek).
4. **Restaurando a energia física do USB**:
   No fim da sessão de debloat, garanta que a Depuração USB e a Depuração sem fio/de rede ADB estejam completamente desligadas e reinicie. Alguns hardwares cortam a energia ou limitam a corrente do barramento USB enquanto a Depuração USB está ativa, o que pode desativar pendrives ou HDs externos conectados.

## Aplicando a lista de debloat

Conecte por ADB e aplique com `tools/disable.sh`:

```bash
TV_HOST=<tv ip> tools/disable.sh examples/lumio-arc-5/debloat.txt
```

Para reativar todos os pacotes desativados por esta lista:

```bash
TV_HOST=<tv ip> tools/restore.sh examples/lumio-arc-5/debloat.txt
```

## Instalando o launcher

Compile e instale o `com.gathin.tvhome` com o `launcher/build-and-install.sh`:

```bash
TV_HOST=<tv ip> launcher/build-and-install.sh
```

## Fechando o ADB depois

Depois de concluir a configuração, desative a Depuração USB e a Depuração sem fio nas Opções do desenvolvedor, reinicie o projetor e verifique que a porta 5555 está fechada com `tools/adb-closed.py`:

```bash
python3 tools/adb-closed.py <tv ip>
```

## Um Arc 7 no build `UKNV.260603.001`

O dono de um Lumio Arc 7 (a mesma placa SDMC himalaya, Google TV 14, build `UKNV.260603.001`,
mais antigo que o build do Arc 5 acima) desativou dezesseis pacotes no aparelho dele em três lotes com
`tools/disable.ps1`, uma captura de tela depois de cada um, e tudo o que ele enviou continuava desativado após
várias reinicializações. Catorze deles estão entre os dezesseis da lista desta pasta: ele adicionou dois por
conta própria (`com.google.android.syncadapters.calendar`, `com.google.android.play.games`) e deixou
`com.android.printspooler` e `com.google.android.videos` ligados, o que reflete o que ele usa e não uma
diferença de placa. Tudo nos cuidados acima também se confirmou: os pacotes SDMC, o player de entrada HDMI, o
TLDR e o atualizador da Lumio continuaram ligados, e os apps de fábrica (`com.dangs.factorytest`,
`com.sdmc.sdmcfactory`, `mediatek.factorymenu.ui`) nunca foram abertos. A instalação dele é a tomada suave
que esta lista pressupõe: `launcherx` e `setupwraith` ativos, `stock_home_redirect = launcherx`, instalado com
`-StockLauncher none -HomeKeyService`.

**O que uma tomada completa custa nesta placa.** Ele tentou (`FORCE_SETUPWRAITH=1` depois que o Wi-Fi
conectado se revelou de propriedade do sistema, e então o `launcherx`) e isso liberou cerca de 375 MB de RAM
(uso de 69% para 56%), mas com o `launcherx` desligado as teclas Settings, Guide e de todos os apps não fazem
nada, o painel do Google Home some e as configurações do Google Fotos da proteção de tela ambiente não podem
ser abertas. O encaminhamento por trás disso está no `dumpsys window policy` deste build:
`KEYCODE_NOTIFICATION` (83), `KEYCODE_GUIDE` e `KEYCODE_ALL_APPS` vão para o `GlobalKeyListener_Receiver` do
`launcherx`, `KEYCODE_SETTINGS` (176) vai para o `GlobalKeyReceiver` de `com.mediatek.tv.service`, que também
termina no `DashboardHandler` do `launcherx`, e a página da própria proteção de tela é inacessível porque o
`.settings.SettingsActivity` do `dreamx` não é exportado e `android.settings.DREAM_SETTINGS` não resolve. Ele
voltou para a tomada suave: nesta placa essas teclas valem mais que a memória.

**Um botão de Volume mantido pressionado sobe um passo só.** `key_filter = true` dá um passo por toque neste
aparelho, como no TCL G09 ([aquela nota](../../devices/tcl-55p71b-g09-key-repeat.md));
`key_filter = false` traz a rampa de volta.

**Reiniciar não pergunta nada.** Settings -> System -> Restart reinicia na hora neste build, então um script
que envie essas teclas não tem como parar. O broadcast `com.android.tv.settings.REBOOT_DEVICE` não faz
nada quando um app comum o envia, e `GLOBAL_ACTION_POWER_DIALOG` mostra um único botão sem rótulo.

**Desligar a imagem não tem handler aqui.** As configurações de TV pedem
`com.google.android.tv.BACKLIGHT` para o modo de imagem desligada do projetor (imagem desligada, som ligado) e
nada responde nesta placa; ele não encontrou pacote nem intent que faça isso. Vale uma linha aqui se alguém
descobrir.

O relato dele, com as leituras de `dumpsys` que esta seção cita, é o
[#4775](https://github.com/Gathin23/cleanyourtv/issues/4775).
