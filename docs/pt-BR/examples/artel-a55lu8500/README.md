> Tradução para o português do Brasil de [examples/artel-a55lu8500/README.md](../../../../examples/artel-a55lu8500/README.md). Em caso de divergência, prevalece a página em inglês.

# Artel A55LU8500 (Google TV 14): com debloat e o launcher no botão Início

Dispositivo MOKA `R3GS` (`ro.product.vendor.brand` é ACER, o produto é ARTEL), Realtek `rtd2841a`, Google TV no
Android 14 / SDK 34, build `UKR1.250314.001`, incremental `25052320`, cerca de 0,9 GB de RAM, Uzbequistão. Os
anúncios de lojas indicam este modelo como Android 11; o aparelho informa Android 14. Mesma plataforma que
[`kalley-43g200/`](../../../../examples/kalley-43g200/) e [`acer-ar32hdigu2841at/`](../../../../examples/acer-ar32hdigu2841at/) (dispositivo
`R3_GTV` lá), e se comporta do mesmo jeito: o firmware reativa um conjunto fixo de pacotes em toda inicialização
([`docs/devices/acer-r4g.md`](../../devices/acer-r4g.md)).

Feito por ADB por rede em um aparelho, em quatro lotes, com uma captura de tela do Início depois de cada um, e
depois duas reinicializações. Usado para YouTube, Kinopoisk e HDMI; nenhuma antena foi conectada.

## Conectar

As Opções do desenvolvedor (Settings > System > About, pressione Build sete vezes) têm a **Depuração por
Wi-Fi**. Ativá-la abriu o ADB comum na porta 5555 além da porta de Depuração sem fio, então o `tools/tv.py`
conectou sem pareamento depois que o aviso "Allow debugging?" da TV foi aceito (`ro.adb.secure=1`). A Depuração
por Wi-Fi se desliga sozinha a cada reinicialização e quando a TV entra em espera: ligue-a de novo depois de
cada uma.

## Debloat

```bash
TV_HOST=<tv ip> tools/disable.sh examples/artel-a55lu8500/debloat.txt
```

(Windows: `tools\disable.ps1 -TvHost <tv ip> examples\artel-a55lu8500\debloat.txt`.) A lista desativa 10
pacotes: telemetria, os serviços de anúncios do Android, o personalizador de parceiro da Realtek, as
instalações automáticas de parceiros da Google TV, o Health Connect, a impressão e o app de hotspot. Os 10
continuaram desativados após duas reinicializações; o app de HbbTV também estava desligado no aparelho testado
e fica como comentário, já que as listas compartilhadas mantêm os recursos de transmissão.

Outros dez são desativados sem problema, mas voltam depois da próxima inicialização, como nos aparelhos Kalley
e Acer: Netflix e seu gerenciador de tokens, YouTube Music, Play Games, modo ambiente, os apps de transmissão
SCast e FastScreen, o adesivo de demonstração de loja, o M Sign (sinalização digital) e o Audio Connect. Eles
são citados no cabeçalho da lista em vez de listados, e o [`config.json`](../../../../examples/artel-a55lu8500/config.json) oculta os blocos dos
que têm um. YouTube, o Assistente e o Chromecast integrado foram mantidos por escolha do proprietário.

## Launcher

`launcherx` e `setupwraith` continuam ativados (o cabeçalho da lista explica o motivo), então o novo launcher
(tela inicial) assume o botão Início por meio do `HomeKeyService` com `stock_home_redirect`, como no Acer
AR32HDIGU2841AT:

1. `STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh`
   (Windows: `launcher\build-and-install.ps1 -TvHost <tv ip> -StockLauncher none -HomeKeyService`). O script
   instala e inicia o launcher, depois para na verificação "Home resolves to launcherx" e sugere desativar o
   setupwraith: não faça isso neste aparelho. Ative o `HomeKeyService` em vez disso, em Settings >
   Accessibility ou com as linhas `enabled_accessibility_services` do script, como em
   [`panasonic-4ktv-3mup/`](../../../../examples/panasonic-4ktv-3mup/).
2. `TV_HOST=<tv ip> tools/theme.sh examples/artel-a55lu8500`.

[`config.json`](../../../../examples/artel-a55lu8500/config.json): YouTube e Kinopoisk na dock, TV ao vivo `com.realtek.tv` no menu Inputs, o
redirecionamento do Início, os blocos reativados ocultos e `key_filter` false. Com o filtro padrão ligado,
manter o Volume pressionado avançava só um passo; com ele desligado, o volume volta a subir continuamente e o
Início ainda funciona. Verificado no controle remoto real: o Início de dentro do YouTube volta para o launcher,
o menu Inputs lista as entradas HDMI e o D-pad e o Voltar funcionam. Depois das duas reinicializações, o
launcher voltou ao Início, o `HomeKeyService` continuava ativado e o `logcat` não mostrava
`RecoveryActivity`.

## Timer de desligamento

O timer de desligamento da própria TV está em Settings > System > Power & energy ("Device power-off timer"). O
[complemento Sleep Timer](../../addons/sleep-timer/README.md) também funciona neste aparelho, como um cartão no Início
do launcher.

## Feche o ADB depois

Desligue a Depuração por Wi-Fi e a Depuração USB nas Opções do desenvolvedor e revogue as autorizações de
depuração USB. Com a Depuração por Wi-Fi desligada, o `tools/adb-closed.py <tv ip>` informou a porta 5555
fechada.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/artel-a55lu8500/debloat.txt com.google.android.apps.tv.launcherx
TV_HOST=<tv ip> tools/theme.sh --reset
```
