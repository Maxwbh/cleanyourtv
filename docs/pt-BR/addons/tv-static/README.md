> Tradução para o português do Brasil de [addons/tv-static/README.md](../../../../addons/tv-static/README.md). Em caso de divergência, prevalece a página em inglês.

# TV Static (Efeito de TV analógica)

Uma TV antiga ligando, toda vez que a tela acende: a imagem se abre a partir de uma linha brilhante, como um tubo de
imagem esquentando, depois vêm chuvisco e chiado, como se a TV estivesse fora do ar, e após alguns segundos tudo se
dissolve no que estava na tela. Qualquer tecla encerra o efeito na hora e não é repassada. Separado do launcher.

Pacote `io.github.luyzfernando08.tvstatic`. Em português do Brasil ele aparece como **Efeito de TV analógica** (em inglês: **TV Static**). Na
Home do cleanyourtv também é um cartão de módulo, **Efeito de TV analógica**, que abre suas configurações.

## Configurações

Abra o cartão (ou o bloco do próprio app). OK em uma linha muda o valor:

| Configuração | Opções |
|---|---|
| Efeito ao ligar | ligado (padrão), desligado |
| Estilo | chuvisco (padrão), barras coloridas, sem sinal, aleatório |
| Som | com som (padrão), sem som |
| Duração | 3 s (padrão), 5 s, 10 s |
| Testar agora | reproduz uma vez |

Os estilos: **chuvisco**, estática de contornos duros com uma faixa escura descendo e um chiado sonoro; **barras
coloridas**, um padrão de teste SMPTE 75% com um tom de 1 kHz; **sem sinal**, a tela azul de uma TV antiga com
textos em blocos (um "CANAL 03" verde no canto, "SEM SINAL" piscando no meio, linhas de varredura e cantos escuros de
tubo), sem som; e **aleatório**, um dos três a cada vez.

Uma TV com Android embutido mostra imagem assim que acorda, e 3 segundos são suficientes. Um box ligado por HDMI é
diferente: a tela dele acende antes de a TV ter ligado e trocado para aquela entrada. Em um Mi Box S, a TV só mostrou
imagem cerca de sete segundos depois que o box acordou, então ali 10 segundos é a configuração que mostra alguns
segundos de chuvisco.

Nada é reproduzido quando a tela *apaga*: quando um app fica sabendo disso, a tela já está escura, e a tecla de
energia vai primeiro para o sistema.

## Instalação

JDK 17 e Android SDK 34, como no launcher, e o `tools/venv` do README principal. Os scripts `gradlew`
reutilizam o wrapper do Gradle fixado do launcher com esta pasta como projeto.

```sh
TV_HOST=192.168.1.50 addons/tv-static/build-and-install.sh            # reproduz uma vez ao terminar
TV_HOST=192.168.1.50 addons/tv-static/build-and-install.sh --no-play  # alguém está assistindo
TV_HOST=192.168.1.50 addons/tv-static/build-and-install.sh --uninstall
```

```powershell
powershell -ExecutionPolicy Bypass -File addons\tv-static\build-and-install.ps1 -TvHost 192.168.1.50 [-NoPlay] [-Uninstall]
```

Depois pressione Home e responda **Mostrar cartão** se quiser o cartão; Manter oculto deixa um bloco de app comum.

## Memória

O chuvisco é um bitmap de 240x135 preenchido de novo a cada quadro e esticado sobre a tela sem suavização, para que
os pontos continuem sendo blocos duros. O chiado sonoro é ruído branco gerado em um único buffer estático de
`AudioTrack` (cerca de 130 KB em 10 segundos). O serviço que fica observando, sempre ativo, usou cerca de 8 MB em um Mi Box S.

## Permissões

- **Serviço em primeiro plano** (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`): o `WatchService` mantém
  registrado um receiver para `SCREEN_ON`, que o Android entrega apenas a receivers registrados em tempo de execução,
  nunca pelo manifesto. Ele não faz mais nada: sem polling, sem temporizador, sem wake lock. Sua notificação fica em
  um canal de importância mínima.
- **Iniciar com o sistema** (`RECEIVE_BOOT_COMPLETED`): para iniciar o serviço de novo depois de reiniciar e
  reproduzir o efeito uma vez nesse momento. Em aparelhos TCL, o script de instalação também permite o app-op `APP_AUTO_START`.
- **Exibir sobre outros apps** (`SYSTEM_ALERT_WINDOW`), concedida pelo script de instalação com `appops`: o Android 10
  e posteriores só deixam um app abrir uma tela em segundo plano quando ele tem essa permissão. O app não desenha
  nenhuma janela de sobreposição; ele só abre sua própria activity em tela cheia.
- Sem rede, sem permissão de armazenamento, nada coletado. As configurações ficam nas preferências privadas do app.
- **`WatchService`** é exportado apenas para quem tem `WRITE_SECURE_SETTINGS`, que o shell do adb tem e apps comuns
  não conseguem obter, então o script de instalação pode iniciá-lo e nada mais pode.
- **`SettingsActivity`** (exportada) é o bloco do app e o cartão de módulo.

## Testado em

- Xiaomi Mi Box S (MIBOX4, Android TV 9), com o launcher de referência 2.6: o efeito com som ao acordar do standby
  com o controle real (em 10 segundos, veja acima), a pergunta sobre o cartão e o cartão, a tela de configurações e
  Testar agora.
- Philco Smart TV da Skyworth (sunnyvale, MediaTek, Android TV 14): o efeito ao acordar do standby com o controle
  real, o que exige a permissão de exibir sobre outros apps.
