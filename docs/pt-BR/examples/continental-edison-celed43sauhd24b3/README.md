> Tradução para o português do Brasil de [examples/continental-edison-celed43sauhd24b3/README.md](../../../../examples/continental-edison-celed43sauhd24b3/README.md). Em caso de divergência, prevalece a página em inglês.

# Continental Edison CELED43SAUHD24B3

Testado em um aparelho fabricado pela Vestel com Android TV 11 / SDK 30, firmware
`RTM7.230903.141`. A configuração inicial e as verificações com reinício aconteceram em
2026-11-15. Depois o dono confirmou que tudo continuou funcionando.

## Hardware observado

| Item | Valor observado |
|---|---|
| Modelo de varejo | Continental Edison CELED43SAUHD24B3 |
| Placa / dispositivo | BODRUM / finch |
| Plataforma | MediaTek m7332 |
| CPU | Quatro núcleos ARM Cortex-A53, frequência máxima relatada de 1.55 GHz |
| GPU | ARM Mali-G52, OpenGL ES 3.2 |
| RAM exposta ao Android | 1,405,164 KiB, aproximadamente 1.34 GiB |
| ABI de aplicativos | armeabi-v7a |
| Sistema de arquivos de apps/dados | Aproximadamente 4 GiB |
| Interface do Android | 1920 x 1080 a 60 Hz, com um modo de 50 Hz também anunciado |
| Rede | Conexão Wi-Fi de 5 GHz observada |

## Aplicar e restaurar

Leia o `PROMPT.md` e faça o backup obrigatório antes de aplicar a lista.

```sh
TV_HOST=<tv ip> tools/disable.sh examples/continental-edison-celed43sauhd24b3/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/continental-edison-celed43sauhd24b3/debloat.txt com.google.android.tvlauncher
```

Usuários de Windows podem usar as versões PowerShell existentes com a mesma lista e
`-TvHost <tv ip>`. A restauração usa `-Stock com.google.android.tvlauncher`.
Guarde o registro de recuperação criado pelas ferramentas.

As entradas ativas desativam os relatórios da Vestel e o feedback do Google. O Google Play Movies
and TV também foi desativado por escolha no aparelho testado, e a entrada opcional dele está
comentada para que cada dono escolha se quer mantê-lo.

## Home e HDMI

A tela Início original é `com.google.android.tvlauncher`. O substituto testado foi o
`com.gathin.tvhome` do repositório, compilado a partir do código-fonte.

Durante a passagem, `set-home-activity` retornou `Success` enquanto a tela Início original ainda
era resolvida. O substituto foi iniciado explicitamente e verificado como a atividade em
foco antes de a tela Início original ser desativada pelas ferramentas protegidas do repositório.
A tela Início passou então a resolver para o substituto. Nenhum override de segurança foi usado.

`com.google.android.tungsten.setupwraith` não apareceu na lista observada de candidatos a HOME
e continuou ativado.

Mantenha `com.mediatek.wwtv.tvcenter` ativado porque a reprodução HDMI também o usa.
Uma configuração `live_tv_package` vazia no launcher pode ocultar a linha Live TV em Sources
enquanto as entradas HDMI continuam disponíveis.

O middleware de TV/entradas, o manipulador de teclas do fabricante, o pareamento Bluetooth, o teclado,
a Play Store e os Play Services, as atualizações do sistema, o Chromecast, o assistente de voz, o player de
mídia USB, `fusion.android.tv.demo` e a proteção de tela original do Google continuaram
ativados. Nenhum assistente de teclas de acessibilidade foi ativado.

## Verificação

- Home substituta, dock, grade, navegação direcional e Sources verificados na TV.
- A HDMI 1 abriu a atividade de TV e a tela Início voltou ao launcher substituto.
- Após reiniciar, o reporter e o feedback continuaram desativados, a tela Início substituta voltou
  e o Wi-Fi/ADB retornaram automaticamente.
- O dono confirmou que Home, Input, Settings, volume mantido pressionado, os atalhos de aplicativo
  que usa e o Chromecast funcionaram.
- O dono confirmou que o AirPlay funcionou nesta TV usando o receptor AirPlay instalado
  separadamente (`io.github.jqssun.airplay`).
- Depois da limpeza, o dono pareou fones Bluetooth com a TV e confirmou
  que o áudio tocou por eles. O dono então selecionou "Forget" na TV
  e pareou os fones novamente com sucesso.
- A reprodução de vídeo da Arte foi verificada, e a proteção de tela original do Google foi
  observada funcionando após as mudanças.
- Mais tarde o dono relatou operação continuada sem problemas.

O Google Play Movies foi desativado após o reinício registrado. O estado desativado dele não
foi verificado separadamente após reiniciar. A reprodução em HDMI 2/3, o HDMI-CEC, a reprodução pelo
sintonizador e uma atualização de firmware real não foram verificados individualmente.
A depuração de rede foi mantida a pedido do dono, então o fechamento do ADB não foi
verificado. Siga o `PROMPT.md` para fechar a depuração e verificar as portas ao terminar.
