> Tradução para o português do Brasil de [examples/haier-oled-tv-ae/README.md](../../../../examples/haier-oled-tv-ae/README.md). Em caso de divergência, prevalece a página em inglês.

# Haier OLED TV AE (Google TV 14, irvine)

Product `HRT51EUOL`, device `irvine`, firmware `UKNV.260720.004`, MediaTek mt5889, cerca de 2,7 GB de RAM. As
duas metades funcionam nesta TV: a lista de debloat e o launcher (tela inicial) do CleanYourTV como Home.
Testado em 8 de dezembro de 2026 em uma TV, com uma reinicialização, o controle de verdade e uma verificação
de reprodução em 4K. Teste no mesmo dia, não uma prova de vários dias. É o irmão, no mercado russo, da
[MatrixTV BE](../haier-matrixtv-be/README.md): mesma família de firmware UKNV, com o app Evo da Haier a mais.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | A lista desativa 12 pacotes; cinco apps de escolha do proprietário estão nela comentados |
| `config.json` | As teclas de engrenagem e TV, a configuração de volume abaixo e o bloco Evo oculto; acrescente seu próprio `dock_apps` |

Todos os comandos são executados a partir da raiz do repositório.

## Conexão

A Depuração sem fio é o caminho de entrada. Ative Developer options > Wireless debugging (Opções do
desenvolvedor > Depuração sem fio), pareie uma vez com o código de "Pair device with pairing code", conecte-se
à porta mostrada nessa tela e aponte as ferramentas para o adb do Google (`tools/native-adb.md`):

```bash
adb pair <tv ip>:<pairing port>
adb connect <tv ip>:<port>
export TV_ADB_BINARY=adb TV_HOST=<tv ip>:<port>
```

Enquanto a Depuração sem fio está ligada, o adbd também responde na 5555 (o firmware define
`service.adb.tcp.port` como 5555). Desligar a Depuração sem fio fechou as duas portas; o
`tools/adb-closed.py` informou que elas foram recusadas antes e depois de uma reinicialização. A Depuração sem
fio também se desliga sozinha a cada reinicialização, então cada sessão precisa que ela seja ligada de novo.

## Instalar, do zero ou de novo

Confira primeiro a nota sobre Wi-Fi abaixo, depois aplique a lista enquanto a tela inicial do Google TV ainda
é a dona da tela Início, e então o launcher:

```bash
tools/disable.sh examples/haier-oled-tv-ae/debloat.txt
HOME_KEY_SERVICE=1 launcher/build-and-install.sh
tools/theme.sh examples/haier-oled-tv-ae
```

A última linha envia o `config.json`; um tema enviado substitui o anterior, então, para manter um tema como
`themes/aerial`, copie-o para fora do repositório e acrescente estas chaves ao `config.json` dele.

## Desfazer tudo

Primeiro desative o assistente do launcher (Settings > Accessibility, ou seja, Configurações >
Acessibilidade) e depois:

```bash
tools/restore.sh examples/haier-oled-tv-ae/debloat.txt com.google.android.apps.tv.launcherx
```

## Peculiaridades deste firmware, todas conferidas na TV

- **O setupwraith era dono da única rede Wi-Fi salva**, então desativá-lo teria tirado a TV do Wi-Fi e do
  ADB. A rede foi esquecida e conectada de novo nas Configurações (ela passa então a pertencer a
  `android.uid.system`), a Depuração sem fio foi ligada de novo, e só então o setupwraith foi desativado.
- **A transmissão continua funcionando com o setupwraith desativado.** O receptor Cast assina com
  credenciais do MediaDRM (`jni_client_auth_creds_mediadrm` no logcat), não através do `CastInfoProvider` do
  setupwraith; um celular transmitiu para a TV depois da troca. Se o seu disser "Untrusted device", o
  `docs/TROUBLESHOOTING.md` mostra o caminho de volta.
- **Três pacotes voltam a cada boot**: `ru.haier.evo`, `com.haier.apps.evoSmart` e
  `com.haier.oemtabprovider`, mais ou menos como o firmware da MatrixTV BE trazia o Haier TV+ de volta. Rodar
  o `tools/disable.sh` com a lista os desativa de novo; o `config.json` oculta o bloco Evo, e
  `cmd appops set ru.haier.evo RUN_ANY_IN_BACKGROUND ignore` (desfazer: `allow`) o impede de rodar em segundo
  plano quando o firmware o traz de volta. A aba da Haier só alimenta a tela inicial original, que está
  desativada.
- **O `com.at.factory.factorymanager` pisca na tela por menos de um segundo no boot.** É uma etapa de boot do
  próprio firmware, também vista na [H75S5UG](../haier-h75s5ug/README.md). Nada foi aberto à mão.
- **Sem TV ao vivo ao ligar**: a TV voltou para a nova tela Início após a reinicialização, então nem
  `boot_to_live_tv` nem `power_on_home` são necessários.

## Teclas do controle

Rastreadas com `getevent -lt` e logcat enquanto o controle de verdade era pressionado. Sem o launcherx, as
teclas de engrenagem e TV não fazem nada; o `config.json` as traz de volta através do `HomeKeyService`
(`HOME_KEY_SERVICE=1`).

| Tecla | O que a TV vê | Tratada por | Depois da limpeza |
|---|---|---|---|
| Engrenagem | `MSC_SCAN 000c009f`, `KEY_UNKNOWN`, código de tecla 83 | listener de teclas globais do launcherx | Painel de configurações rápidas (`settings_key_keycodes` `[83]`, `settings_key_panel`) |
| TV | `MSC_SCAN 000c008d`, `KEY_PROGRAM`, scan 362 | launcherx | TV ao vivo (`app_keys` `scan:362:...`) |
| YouTube | `MSC_SCAN 000c00b7`, `KEY_STOPCD`, scan 166 | o firmware | YouTube, sem mudança; `scan:166:<package>` a aponta para outro lugar |
| Netflix | `MSC_SCAN 000c00b6`, código de tecla 265 | `com.mediatek.tv.service` (NetflixKeyReceiver) | Netflix, sem mudança; `265:<package>` a aponta para outro lugar |
| Kinopoisk | - | `com.haier.apps` | Kinopoisk, sem mudança |
| Evo / casa | `KEYCODE_MEDIA_EJECT` | `com.haier.apps/.EvoSmartActivity` | Nada enquanto o Evo está desativado |
| Wink | `KEYCODE_BUTTON_13` | `com.haier.apps/.WinkActivity` | Wink, ou a página dele na Play Store |

A tecla YouTube não é o código 190 neste controle: uma entrada `190:...` em `app_keys` a deixava abrindo o
YouTube, e `scan:166:...` a capturou. A engrenagem chega como `KEY_UNKNOWN` (scan 240), e outra tecla também
(`MSC_SCAN 000c00a8`), então identifique a engrenagem pelo código de tecla 83, nunca pelo scan 240.

Com o `HomeKeyService` filtrando teclas, uma tecla de volume mantida pressionada movia um passo por toque, e
`consume_volume_keys` não mudava isso. `volume_pauses_filter` mudou: o primeiro toque move um passo, e manter
pressionado logo depois faz a rampa como de costume. Desativar o assistente traz de volta a repetição comum do
volume mantido e leva embora os mapeamentos da engrenagem e da TV.

## Desempenho

O SmartTube reproduziu o YouTube em VP9 a 1440p e depois 2160p (3840x1920, 25 fps, cerca de 41 Mbit/s) por
cerca de dez minutos após a limpeza: sem falhas, sem ANR, sem encerramento por pouca memória e sem quadros
perdidos depois que a troca para 4K se estabilizou (os pulos registrados a cada troca de qualidade são o
player recuperando o atraso). A memória disponível ficou entre 667 e 971 MB, com 741 MB dela em cache. O
launcher desenhou 4,4% de quadros com engasgos (percentil 90 de 20 ms, GPU 8 ms) e usou de 35 a 48 MB com os
temas testados. Uma média de carga em torno de 60 é normal aqui: ela conta threads de drivers do kernel da
MediaTek esperando no estado D enquanto a CPU está cerca de 75% ociosa.
