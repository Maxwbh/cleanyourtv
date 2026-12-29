> Tradução para o português do Brasil de [examples/tcl-43s450f-ca/README.md](../../../../examples/tcl-43s450f-ca/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 43S450F-CA (TCL S4 Fire TV Edition, Fire OS 8.1.8.5)

TCL 43" S4 Fire TV Edition, modelo Amazon `AFTDEC012E`, codinome `ginza`, Fire OS 8.1.8.5 (RS8185/3885) sobre
Android 11 (SDK 30), MediaTek, sintonizador ATSC, 1,8 GB de RAM. Aparelho canadense com a interface em espanhol.
Feito por Wi-Fi em 21 de outubro de 2026 com `tools/tv.py` (adb-shell, sem o binário adb; a porta 5555 abre assim
que a depuração ADB é ligada, sem pareamento). A primeira lista TCL Fire TV Edition daqui; mesma linha de
firmware de `amazon-fire-tv-stick-4k-2023/` e `hisense-fire-tv-aftcibfbd1/`.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 45 pacotes que foram desativados, agrupados e comentados, mais os 7 que o Fire OS protege |

Todos os comandos são executados na raiz do repositório com o IP da TV em `TV_HOST`.

## O que funcionou e o que não

**Debloat: sim.** Telemetria, ACR, leilão de anúncios e fileiras patrocinadas, Fire TV Channels, Shopping,
conteúdo de demonstração, pop-ups, Amazon Photos, Kids, miniTV, Silk, tutoriais, configuração de outros
aparelhos da Amazon, o controlador Matter, a proteção de tela e os apps de streaming sem uso (Crave,
Paramount+, Max, Apple TV). Aplicado em quatro lotes com uma captura de tela depois de cada um, depois
reiniciado: todos os 45 continuaram desativados, e o Início, o YouTube e as configurações de TV ao vivo abrem.
Sete pacotes são protegidos (`Cannot disable a protected package`), o mesmo conjunto da lista do Stick 4K 2023:
device.metrics, device.logmanager, device.crashmanager, diode, usagestats.proxy, ftvads.deeplinking, tv.csapp.

**Launcher: não.** Isto é Fire OS, não Google TV. `com.amazon.tv.launcher` é dono do Início com prioridade 950 e
é um pacote protegido, então `launcher/build-and-install.sh` não se aplica. O banner de destaque no topo da tela
inicial é o feed do próprio launcher (tela inicial) e permanece; as fileiras de recomendação abaixo dele somem
quando `media.recommendations` e `kso.blackbird` estão desligados.

## Aplicar e desfazer

```
TV_HOST=<tv ip> tools/disable.sh examples/tcl-43s450f-ca/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/tcl-43s450f-ca/debloat.txt com.amazon.tv.launcher
TV_HOST=<tv ip> tools/tv.py "pm enable --user 0 com.cbs.ca"      # one app back
```

## Notas

- A voz da Alexa foi mantida neste aparelho, então nenhum dos assistentes da Alexa que voltam a cada
  inicialização em outros aparelhos com Fire OS 8 (`vizzini` e companhia) estava na lista; nada voltou depois
  da reinicialização.
- A barra de favoritos da tela inicial mantém blocos de apps que agora estão desativados (Max, Internet,
  Photos, Kids+) e marcadores de posição (DAZN, Twitch): destaque um, pressione o botão ☰ e remova-o.
- Configurações > Preferências > Configurações de privacidade (Settings > Preferences > Privacy Settings; dados
  de uso do aparelho e de apps, anúncios baseados em interesses) e a reprodução automática de conteúdo em
  destaque (Featured Content autoplay) são opções sincronizadas com a conta: desligue-as no menu, não com
  `settings put`.
- Fechando o ADB pelo shell: `settings put global adb_enabled 0` fecha a porta 5555 na hora (a conexão cai, como
  esperado). Um `nohup ... reboot` em segundo plano morre com a sessão do shell neste firmware, então
  reinicie pelo menu da TV depois.
- Mantidos de propósito: Prime Video, Amazon Music, Luna, Alexa, AirPlay, Miracast, transmissão DIAL,
  atualizações OTA, TV ao vivo e o sintonizador, Tubi, Pluto TV, Netflix, YouTube, Spotify e os apps que o
  próprio proprietário instalou por sideload.
