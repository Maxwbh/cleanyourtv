> Tradução para o português do Brasil de [examples/formuler-z10-neo/README.md](../../../../examples/formuler-z10-neo/README.md). Em caso de divergência, prevalece a página em inglês.

# Formuler Z10 Neo

**Android TV 10**, firmware `QT 2606261306 release-keys` (patch de segurança de junho de 2026).

## O que foi desativado

A lista de debloat desativa **7 pacotes**: launcher original da Formuler (já desativado), central de ajuda da Formuler, serviço de armazenamento em rede, dreams/wallpaper/userdictionary do AOSP, feedback do Google.

**Mantidos (fora da lista):**
- `tv.formuler.real.upgrade` e `tv.formuler.remoteupgrade.z`: atualizadores de firmware, comentados na lista e deixados ativos
- `tv.formuler.mytvonline.real`: MyTVOnline (app de IPTV), mantido como item do dock
- `tv.formuler.mytvonline.tunerservice.real`: serviço de sintonizador do MyTVOnline
- `tv.formuler.service.real`: o MyTVOnline se vincula ao TVService dele. Desativado, o sintonizador informa `tvservice_not_connected`
- `tv.formuler.productservice`: o MyTVOnline se vincula ao serviço de AFR dele. Desativado, o MyTVOnline falha ao abrir com `failed to bind afr service`
- `com.mediatek.wwtv.tvcenter`: TV ao vivo / sintonizador para antena/HDMI (se presente)
- Google Play Store, Play Services, Gboard, Chromecast, Assistente

## Resultados

- Liberou **~1 GB** de armazenamento interno
- As atualizações do sistema podem prosseguir (antes podiam falhar por pouco espaço)
- Todos os pacotes desativados se mantiveram após reinicializações
- O controle de verdade funciona sem assistente de teclas por acessibilidade
- Launcher (`com.gathin.tvhome`) confirmado como Início via `dumpsys activity activities`

## Aplicar / Desfazer

```bash
# Apply
TV_HOST=<tv ip> tools/disable.sh examples/formuler-z10-neo/debloat.txt

# Undo
TV_HOST=<tv ip> tools/restore.sh examples/formuler-z10-neo/debloat.txt
```

## Configuração do launcher

O [`config.json`](../../../../examples/formuler-z10-neo/config.json) coloca MyTVOnline, YouTube e Play Store no dock, abre o app escolhido em Open on start na inicialização e ao despertar (depois de esperar a rede por até 30 s) e manda o launcher original (`tv.formuler.siptv.leanbacklauncher.real`) de volta para este por meio de `stock_home_redirect`. Envie-o com `TV_HOST=<tv ip> tools/theme.sh examples/formuler-z10-neo`.

## Observação

Este aparelho roda **Android TV 10** (SDK 29), não Android TV 14. Muitos apps de streaming comuns (Netflix, Prime Video, Disney+ etc.) não vêm pré-instalados neste firmware. A lista contém apenas pacotes realmente presentes neste aparelho.
