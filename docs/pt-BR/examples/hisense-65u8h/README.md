> Tradução para o português do Brasil de [examples/hisense-65u8h/README.md](../../../../examples/hisense-65u8h/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 65U8H: a lista, a troca do Início e o que foi testado

O [debloat.txt](../../../../examples/hisense-65u8h/debloat.txt) ao lado deste arquivo é a lista testada; o comportamento de firmware por trás dela
está em [`docs/devices/hisense-65u8h.md`](../../devices/hisense-65u8h.md). Esta página é a ordem
de aplicação e os resultados após três semanas.

## Modelo

| Item | Valor |
|---|---|
| Modelo de varejo | Hisense 65U8H, EUA |
| Modelo Android / device | `SmartTV 4K FFM` / `wuyishan` |
| Placa | MediaTek MT9900 (`mt5895`), `armeabi-v7a`, 2 GB de RAM |
| Android | Google TV / Android 11, SDK 30 |
| Build | `RTT2.211209.001` / `00.00.00.56` |
| Home original | `com.google.android.apps.tv.launcherx/.home.HomeActivity` |
| TV ao vivo e HDMI | `com.mediatek.wwtv.tvcenter/.LiveTVMainActivity` |
| Menu de entradas | `com.vt.tv.input/.view.activity.MainActivity` |

`ro.product.model` é `SmartTV 4K FFM` em várias placas Hisense em `examples/`; confira o
`ro.product.device` (`wuyishan`) e o id do build antes de aplicar esta lista.

## Antes de aplicar

1. Faça backup da lista de pacotes, da lista de desativados, do `getprop` e das configurações, como o
   `PROMPT.md` diz.
2. Esqueça e reconecte a rede Wi-Fi salva em Configurações > Rede e Internet. O `setupwraith` era dono dela
   neste aparelho, e desativá-lo antes da reconexão apaga a rede e leva o ADB junto. Confira que
   `dumpsys wifi | grep -o 'cname=[^ ]*'` aponta `android.uid.system:1000`, não `setupwraith`.
3. Aplique a lista com `FORCE_SETUPWRAITH=1`, que a verificação exige depois que o Wi-Fi muda de dono:

   ```
   TV_HOST=<tv ip> FORCE_SETUPWRAITH=1 tools/disable.sh examples/hisense-65u8h/debloat.txt
   ```

   O `launcherx` continua ativado neste passo, então o Início continua funcionando. Os seis apps de streaming
   estão comentados porque este aparelho já os tinha desligados; descomente os que você não usa antes de rodar.
4. Instale o launcher substituto. Ele abre o launcher, confirma o Início e então desativa o `launcherx`:

   ```
   TV_HOST=<tv ip> launcher/build-and-install.sh
   ```

5. Reinicie duas vezes e confirme que o Início e o ADB voltam.

A lista de debloat desativa 20 pacotes por padrão: rastreamento e PAI, modos de loja e de primeiro uso,
pré-instalados, os três assistentes de voz, DLNA e `setupwraith`. Seis apps de streaming estão comentados
porque este aparelho os tinha desligados; descomente os que você não usa. O que ela mantém, e por quê, está no
fim da lista.

## Desfazer

```
TV_HOST=<tv ip> tools/restore.sh examples/hisense-65u8h/debloat.txt com.google.android.apps.tv.launcherx
```

Isso reativa os 20 pacotes e o launcher original. Não desinstala o launcher substituto; defina o `launcherx`
como Início de novo ou desinstale o `com.gathin.tvhome` você mesmo. Os seis apps de streaming estão
comentados, então o restore os deixa como estão.

## Validação

Aplicado em **2026-11-02**, reiniciado duas vezes e usado no dia a dia até **2026-11-21**. O aparelho testado
tinha 26 pacotes desligados, incluindo os seis apps de streaming; a lista compartilhada traz 20 ativos e esses
seis comentados.

| Recurso | Resultado |
|---|---|
| Home após dois reinícios | Funcionando, `com.gathin.tvhome/.MainActivity` |
| Controle físico, volume mantido | Funcionando; sem assistente de teclas, que custaria a rampa de volume |
| Botão Input | Abre o menu de Entradas do launcher pelo `com.vt.tv.input` |
| Wi-Fi e ADB | Funcionando depois de a rede ser esquecida e reconectada |
| AirPlay nativo | Funcionando, testado a partir de um aparelho Apple |
| Chromecast, Miracast, proteção de tela do Google TV | Funcionando |
| YouTube TV, Twitch, Jellyfin | Funcionando |
| Reprodução de sinal HDMI, CEC | Não testados além de o menu de Entradas listar as portas |
| Transmissão a partir de um celular | Não testada |
| Restauração completa | Não testada |
