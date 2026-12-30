> Tradução para o português do Brasil de [docs/devices/hyundai-ai-pont-co-osaka.md](../../devices/hyundai-ai-pont-co-osaka.md). Em caso de divergência, prevalece a página em inglês.

# Hyundai AI PONT CO / Changhong `osaka` (Android 14): redirecionamento para o launcher e uma limpeza na mesma sessão

Esta é uma nota observada por um proprietário, **não uma lista de debloat testada ou reutilizável**. A
TV é vendida como Hyundai AI PONT CO, mas o Android informa
a Changhong como fabricante. Cada afirmação abaixo foi observada em uma unidade, em uma
única sessão de manutenção e depois de um reinício; ela não foi usada pelos
vários dias exigidos para uma lista reutilizável. Confira o build antes de copiar
qualquer decisão sobre pacotes para outra TV.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo comercial | Hyundai AI PONT CO |
| Fabricante / produto | `Changhong` / `DVB86HY` |
| Modelo / dispositivo no Android | `DVB86HY` / `osaka` |
| Android / API | `14` / `34` |
| Placa | `mt5867` |
| ID de exibição do build | `UKNV.260604.001` |
| Fingerprint do build | `HYUNDAI/DVB86HY/osaka:14/UKNV.260604.001/15566512:user/release-keys` |
| Patch de segurança | `2026-06-01` |
| Home original | `com.google.android.apps.tv.launcherx/.home.HomeActivity` |
| Pilha de entradas da TV | `com.mediatek.tvinput` (sintonizador, composto e entradas HDMI) |

## Alterações de pacotes na mesma sessão

Os oito pacotes a seguir foram desativados com `pm disable-user --user 0`, em três
pequenos lotes, e continuavam desativados depois do reinício. Nada foi
desinstalado:

```text
tv.anoki.acr.anokiacroptin
com.google.android.feedback
com.apple.atve.androidtv.appletv
com.iqiyi.i18n.tv
com.mercadolibre.android.mplay_tv
com.rcntv.rcntv
com.esaba.downloader
com.google.android.play.games
```

Esta foi uma limpeza escolhida pelo proprietário para esta unidade, não uma recomendação para
aplicar às cegas. O `launcherx` original e o `setupwraith` do Google TV foram mantidos,
junto com os componentes de voz, Cast, espelhamento, atualização, arquivos, entradas, Bluetooth, Play
Store e Play Services. O Help/Store do fabricante e o middleware MediaTek/Homwee
também foram mantidos porque as dependências deles não foram estabelecidas.

Os apps de streaming mantidos e verificados foram YouTube/YouTube Music, Netflix, Prime
Video, Disney+ e Max.

## Tela inicial e launcher

`cmd package set-home-activity` e a função Home (role) informavam o launcher
substituto, mas o aparelho continuava resolvendo o Início para
`com.google.android.apps.tv.launcherx/.home.HomeActivity`. Desativar o launcher
original não foi usado como contorno porque ele faz parte da pilha de TV
e de configuração que funciona neste firmware.

O launcher de referência foi instalado e usado com o `HomeKeyService` dele
redirecionando a tela inicial original do Google TV para ele. O redirecionamento foi verificado
depois do reinício. O assistente foi configurado sem filtragem de teclas, então o
comportamento de volume ao manter pressionado do controle físico foi preservado. Home, repetição de volume,
Settings, botões de apps, Inputs, reprodução de HDMI/TV, voz e Cast foram verificados
com o controle real durante a sessão; a reprodução foi verificada de novo depois que o
DNS privado foi ativado.

O layout pessoal do launcher usava cinco posições na dock, nesta ordem:

```text
YouTube → Netflix → Prime Video → Disney+ → Max
```

Esse layout não faz parte desta nota de aparelho nem é uma proposta de tema padrão.

## Estado do ADB e recuperação

Depois do trabalho, a Depuração sem fio, a Depuração de rede/ADB e a Depuração USB
foram desativadas, e as autorizações foram revogadas. Antes do reinício final,
`tools/adb-closed.py` informou que a porta da conexão TLS sem fio ativa estava fechada;
depois do reinício, informou que a porta 5555 em texto puro também estava fechada. O estado
original dos pacotes e das configurações foi salvo localmente antes da primeira alteração; esses
backups e as capturas de tela intencionalmente não estão incluídos aqui.

## Limitações

- Isto é uma TV, um build e uma sessão de manutenção mais um reinício.
- Os oito pacotes não foram usados por vários dias, então nenhuma
  lista em `examples/` é publicada.
- Outro AI PONT CO ou outro build `osaka` pode ser diferente; compare
  primeiro o `ro.build.display.id` e o estado dos pacotes.
- O redirecionamento para o launcher foi observado neste firmware, mas o Início original
  continua ativado, e o redirecionamento não substitui o teste da
  tecla Início física em outra unidade.
