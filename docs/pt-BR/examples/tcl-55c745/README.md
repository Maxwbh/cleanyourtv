> Tradução para o português do Brasil de [examples/tcl-55c745/README.md](../../../../examples/tcl-55c745/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55C745 (2023, Google TV, Android 14)

TCL 55C745, dispositivo `G08`, modelo "Smart TV Pro", produto `G08_4K_GB`, firmware `UTT2.250416.001 AU02`,
MediaTek `tcl9618`, cerca de 2.4 GB de RAM. A mesma build de firmware de examples/tcl-q7c-google-tv e
examples/tcl-85rm7l-google-tv, e a mesma placa G08 das listas C755, QM6K e 75T7 (EUA). Configurada em
Ethernet; uma casa da França/Reino Unido (apps de TV sob demanda franceses e britânicos ao lado do Stremio e
de um cliente de YouTube de terceiros). As duas metades funcionam neste aparelho: a lista de debloat e o
launcher do Clean Your TV como Home.

Nem toda 65C745 é uma G08: uma 65C745 da França informa `G05_4K_GB` (Google TV 11, build `AR2101`). Verifique
`ro.product.name` primeiro; um aparelho G05 pertence a examples/tcl-65c735.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 48 pacotes de apps desativados, agrupados e comentados (mais o launcher original e o assistente de configuração) |
| `config.json` | Dock (só Stremio + um cliente de YouTube de terceiros), blocos ocultos e o app Live TV; envie-o com `tools/theme.sh` |

**Quanto teste há por trás:** um aparelho, 21 de outubro de 2026. Desativados à mão com
`pm disable-user --user 0`, uma chamada por pacote, em cinco lotes mais dois pequenos complementares, com uma
captura de tela depois de cada lote. Todos os 50 pacotes (48 pacotes de apps, o launcher original e o
assistente de configuração) sobreviveram a dois reinícios. YouTube (pelo cliente de terceiros), Live TV, a
lista de entradas HDMI/AV, o QuickPanel da tecla Source, a navegação pelo D-pad e os botões Início e Input do
controle físico foram todos verificados no aparelho real. Isto é cerca de uma noite de uso, não semanas.

## Instalar

A ordem importa: o setupwraith sai enquanto a própria Home do Google TV ainda é dona da tela Início, depois
`build-and-install.sh` inicia o novo launcher e só então desativa o launcherx. `disable.sh` pula o launcherx
na primeira execução (a proteção da tela Início dele), que é o que você quer aqui.

```bash
FORCE_SETUPWRAITH=1 TV_HOST=<tv-ip> tools/disable.sh examples/tcl-55c745/debloat.txt
INPUT_KEY_SERVICE=1 TV_HOST=<tv-ip> launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/tcl-55c745
```

`FORCE_SETUPWRAITH=1` é só para um aparelho em Ethernet sem Wi-Fi salvo: ali `dumpsys wifi` não mostra dono de
rede, e o `disable.sh` então joga seguro e pula o setupwraith. No Wi-Fi, execute
`tools/tv.py "dumpsys wifi | grep -o 'cname=[^ ]*'"` primeiro. Se a rede pertencer ao setupwraith, esqueça-a e
conecte-se de novo nas Configurações antes de desativar o assistente.

`build-and-install.sh` precisa do JDK 17 para o Gradle 8.9, e de um Android SDK com platform 34 e build-tools
34.0.0 (`sdkmanager "platform-tools" "platforms;android-34" "build-tools;34.0.0"` em `~/Android/Sdk` se você
ainda não tiver um). Em um Mac onde `java_home -v 17` responde com um JDK mais novo, passe `JAVA_HOME`
explicitamente.

## Desfazer tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/tcl-55c745/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv-ip> tools/theme.sh --reset
```

## Notas sobre este aparelho

- **com.tcl.eva foi desativado aqui**, ao contrário de examples/tcl-q7c-google-tv, que o deixou intocado por
  causa das permissões de câmera e TCL BI. Ele sobreviveu a dois reinícios sem problema visível, batendo com
  examples/tcl-g08-eu-android12, que também o desativa - mas nenhum recurso que dependa da câmera foi
  exercitado em nenhum dos dois aparelhos, então trate esse risco específico como ainda não verificado, e não
  como descartado.
- **com.tcl.guard, com.tcl.usercenter e com.tcl.ui_mediaCenter** foram desativados depois de conferir
  examples/tcl-q7c-google-tv, que os testou como seguros na mesma build de firmware; eles não fizeram parte da
  primeira passagem de debloat aqui e foram acrescentados em um lote complementar.
- O menu de entradas ("Sources") lista HDMI 1-4, AV e "TV en direct" (Live TV, `com.tcl.tv`) corretamente sem
  o launcher original.
- A tecla Source abre o QuickPanel da própria TCL (`com.tcl.suspension`) corretamente; não desative
  `com.tcl.suspension`, `com.tcl.interactive` nem `com.tcl.ttvs` - veja debloat.txt e
  examples/tcl-g08-eu-android12 para o que quebra.
- `com.tpa.kb` tem as permissões `RECOVERY`, `MASTER_CLEAR` e `CHANGE_COMPONENT_ENABLED_STATE` apesar do nome
  genérico; deixado intocado, não avaliado mais a fundo.
- Mantidos por escolha explícita do dono, diferente de examples/tcl-q7c-google-tv: a busca por voz do Google
  Assistente (`com.google.android.katniss`), Miracast (`com.tcl.miracast`) e o espelhamento MagicConnect da
  TCL (`com.tcl.magiconnectfree`).
- Os apps de TV sob demanda franceses (France.tv, 6play, TF1+, Arte) foram mantidos por escolha e não foram
  exercitados além de aparecerem na tela inicial; os apps britânicos (ITVX, My5) e Rakuten TV/Wuaki foram
  desativados por escolha, também sem teste além de ficarem ocultos.

## Segunda unidade: 65Q6C, Ethernet

TCL 65Q6C, modelo "Smart TV Pro", dispositivo `G08`, produto `G08_4K_GB`, o mesmo `UTT2.250416.001 AU02`, em
Ethernet. Relato do dono de 28 de outubro de 2026: o debloat e o launcher do Clean Your TV funcionaram, a tela Início
continuou em `com.gathin.tvhome` depois de um reinício, e as teclas Início e Settings funcionaram.
