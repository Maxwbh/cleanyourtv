> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv3s-48-hancock-follow-up.md](../../devices/xiaomi-mitv3s-48-hancock-follow-up.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi TV 3S 48: entradas nativas, recuperação do estado de pacotes e transmissão

Observações do aparelho em 2026-10-21 em um Xiaomi `MiTV3S-48` / `hancock`, Android
4.4.4 (API 19), firmware `7.7.21.1653`. Estas conclusões valem para este firmware,
não para toda variante da Mi TV 3S. Veja as [listas e notas de aparelhos](../../../examples/README.md)
para outros modelos. O launcher de referência exige API 26; esta nota não estabelece
compatibilidade com a API 19 nem oferece um launcher alternativo.

## Abra o popup nativo de fontes

O seletor nativo de fontes continuou funcionando com o `com.mitv.tvhome` oculto. A entrada
dele é um broadcast explícito para o receiver de configurações da Xiaomi:

```sh
adb -s <tv-ip>:5555 shell am broadcast \
  -a com.xiaomi.mitv.settings.INPUTSOURCE_POPUP \
  -n com.xiaomi.mitv.settings/.SettingsBroadcastReceiver
```

O dono confirmou a navegação pelas teclas direcionais e a escolha de HDMI com o
controle físico. Mantenha `com.xiaomi.mitv.settings`, `com.mstar.tv.service` e
`com.xiaomi.mitv.tvplayer`. Um app que use esta rota deve verificar se o
receiver existe, está ativo/exportado e não exige uma permissão que o app
não tem. Em firmware desconhecido, recorra às configurações nativas.

## Abra o HDMI 1 pelo player do fabricante

A rota de HDMI 1 testada usa a activity de fonte externa da Xiaomi:

```sh
adb -s <tv-ip>:5555 shell am start \
  -a com.xiaomi.mitv.tvplayer.EXTSRC_PLAY \
  -n com.xiaomi.mitv.tvplayer/.ExternalSourceActivity --ei input 23
```

O extra `input` é um **inteiro**, não uma string. O valor `23` identificava o HDMI 1
neste firmware, e a imagem nativa do HDMI 1 foi verificada. Mantenha o player
nativo e os serviços de TV; IDs de fonte ou rotas padrão de entrada do Android de
outro modelo não são estabelecidos por esta verificação.

## Ocultação reversível de pacotes e como desfazê-la

A operação comum de desativar pacotes foi recusada neste firmware. O gerenciador de
pacotes dele aceita `pm block --user 0` e o `pm unblock --user 0` correspondente,
sem apagar o APK nem limpar dados. Registre o estado original antes de fazer uma
mudança e confira-o depois:

```sh
adb -s <tv-ip>:5555 shell dumpsys package com.miui.systemAdSolution
```

Para aquele pacote, a operação de ocultar testada e a forma de desfazê-la são alternativas:

```sh
# Hide, only after reviewing the package and saving its original state:
adb -s <tv-ip>:5555 shell pm block --user 0 com.miui.systemAdSolution
# Undo that change if it was originally unblocked:
adb -s <tv-ip>:5555 shell pm unblock --user 0 com.miui.systemAdSolution
```

Verifique tanto `blocked` quanto `enabled`: o resultado observado foi `blocked=true`
enquanto `enabled` podia continuar sem mudança. Restaure o estado original em vez de
desbloquear pacotes em massa. Em especial, o `com.xiaomi.mitv.advertise` já estava
`enabled=2` antes da sessão e não foi tocado.

Se o desktop original foi ocultado depois que um substituto foi instalado,
aberto e confirmado como Início, restaure-o **antes de remover o substituto**:

```sh
adb -s <tv-ip>:5555 shell pm unblock --user 0 com.mitv.tvhome
adb -s <tv-ip>:5555 shell am start -n com.android.settings/.Settings \
  --es :android:show_fragment com.android.settings.HomeSettings
```

Selecione o desktop original e verifique o botão Início físico. Preserve as
configurações da Xiaomi/AOSP, o player de TV, os serviços de TV da MStar, o
teclado, o Bluetooth, a rede, mídia/providers e o instalador. Esta nota não é
uma lista de limpeza em lote nem uma instrução para ocultar o desktop original
em uma configuração não testada.

## Mantenha a pilha de transmissão

Estes componentes estavam no inventário de pacotes e foram preservados:

- `com.xiaomi.mitv.smartshare`
- `com.duokan.airkan.tvbox`
- `com.xiaomi.dlnatvservice`
- `com.xiaomi.upnp`

Em 2026-10-23, o dono relatou que o AirPlay e a transmissão pelo Android voltaram a
funcionar depois de vários dias de uso em casa. Mantenha a pilha do receptor ao limpar
o desktop de conteúdo. Este é o retorno do dono, não uma prova de que algum pacote
desativado específico tenha corrigido a transmissão, nem um teste de todo dispositivo
emissor, protocolo de transmissão e app com DRM.
