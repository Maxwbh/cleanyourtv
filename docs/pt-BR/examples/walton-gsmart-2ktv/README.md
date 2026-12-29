> Tradução para o português do Brasil de [examples/walton-gsmart-2ktv/README.md](../../../../examples/walton-gsmart-2ktv/README.md). Em caso de divergência, prevalece a página em inglês.

# WALTON GSMART 2KTV: notas do dispositivo

Testado no Android TV 14, firmware `UKNV.260911.001` / `16321925`. O dono relata usar este conjunto de pacotes há cerca de duas semanas sem travamentos nem problemas no uso normal, inclusive após reiniciar.

## Tomada da tela Início e recuperação

A atividade Home original é `com.google.android.apps.tv.launcherx/.home.HomeActivity`. Instale e defina o launcher substituto como Início antes de aplicar a lista; o launcher original continua ativado até a proteção da tela Início confirmar o novo. Restaure com:

```sh
TV_HOST=<tv ip> tools/restore.sh examples/walton-gsmart-2ktv/debloat.txt com.google.android.apps.tv.launcherx
```

O assistente de primeira configuração, `com.google.android.tungsten.setupwraith`, era o dono do perfil de Wi-Fi salvo nesta unidade. O dono esqueceu as redes salvas e entrou de novo na atual antes de desativá-lo. Verifique quem é o dono do Wi-Fi em outra unidade antes de aplicar esta lista.

## Entradas, transmissão e controle

Os serviços de entrada ativos ficam em `com.mediatek.tvinput`; nenhum pacote desta lista atende `TvInputService`. O manipulador de Settings da TV continua sendo `com.android.tv.settings`. O dono relata que o sintonizador/HDMI e o uso normal do controle ainda funcionam com este aparelho.

`com.smartdevice.dtv.icast` fornece os serviços de AirPlay e DLNA; o dono o desativou porque não usa AirPlay/iCast. Os pacotes do Google Cast e do assistente de voz continuam ativados, mas desativar o setupwraith ainda pode custar a transmissão no Google TV. `com.smartdevice.dailyshortcut` recebe eventos `GLOBAL_BUTTON` do Android, e `com.smartdevice.myapp` recebe o evento da tecla My App do fabricante; o dono desativou os dois, mas a lista os deixa comentados para que os botões dedicados do controle continuem funcionando.

O launcher do dono usa o `HomeKeyService` para encaminhar o botão Settings do controle. Neste firmware, manter Volume Up pressionado com esse assistente ativado muda o volume um passo por pressionamento em vez de repetir. Ative o assistente só se essa troca for aceitável.

O Gboard é o teclado na tela ativo; `org.liskovsoft.androidtv.rukeyboard` é apenas o teclado alternativo. Os pacotes com nome de fábrica na lista foram desativados sem serem abertos; nunca os abra para inspecionar as telas.
