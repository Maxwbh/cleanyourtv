> Tradução para o português do Brasil de [examples/skyworth-swtv-20sa-pro/README.md](../../../../examples/skyworth-swtv-20sa-pro/README.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth SWTV-20SA-PRO (Android TV 10, SW4H_FF)

Aparelho Skyworth, product `SW4H_FF_B`, device `SW4H_FF`, placa SW4, MediaTek m7332.
Firmware `QTG3.200617.002`, patch de segurança 2022-02-05. Cerca de 1.6 GB de RAM, armeabi-v7a de 32 bits.
Mesmo build de firmware do [karbonn-swtv-20ae](../../../../examples/karbonn-swtv-20ae/), cujo device é `SW4H`.
Não é o build `SW4H_FF` de Android 11 do [tornado-65ua1400e](../../../../examples/tornado-65ua1400e/).

Testado em um aparelho em 4 de novembro de 2026, incluindo uma reinicialização. Teste no mesmo dia, não um teste
de vários dias.
Depois da reinicialização, o launcher novo continuava sendo a tela Início e todos os pacotes do `debloat.txt`
continuavam desativados.

Só a Depuração USB já abriu a porta 5555. O Android 10 não tem tela de Depuração sem fio.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Anúncios do fabricante, ACR, demonstração de loja, feedback e as fileiras de recomendações originais |
| `config.json` | Pacote de TV ao vivo para o menu Entradas; envie com `tools/theme.sh` |

O `com.google.android.tungsten.setupwraith` era dono de uma rede Wi-Fi salva neste aparelho, então a lista o
deixa ativo. Esqueça essa rede e conecte-se a ela de novo nas Configurações antes de desativar o assistente.

O `com.smartdevice.tvworkwithalexa` já estava desativado e não está na lista. Ele pede
`TV_INPUT_HARDWARE`. Se o HDMI ou o AV mostrar uma imagem preta, reative-o.

O `fusion.android.tv.demo` continua comentado. Na lista do Tornado SW4H ele recebe a tecla Input do controle.
Aqui o menu Entradas do launcher ainda listava as portas HDMI, AV e Live TV com esse pacote desligado, e a
tecla Input física não foi pressionada.

## Instalar

```bash
TV_HOST=<tv ip> tools/disable.sh examples/skyworth-swtv-20sa-pro/debloat.txt
TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/skyworth-swtv-20sa-pro
HOME_KEY_SERVICE=1 SKIP_BUILD=1 TV_HOST=<tv ip> launcher/build-and-install.sh
```

O botão de nove pontos é `KEYCODE_APPS` (390), uma tecla global que antes abria a visão de apps do
`com.google.android.tvlauncher`. Com esse launcher desativado, ele não faz nada.
`app_keys` `390:home` mais o `HomeKeyService` abre este launcher a partir de qualquer app. Neste
firmware, um assistente de teclas vinculado faz uma tecla de volume mantida dar um passo por toque.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/skyworth-swtv-20sa-pro/debloat.txt com.google.android.tvlauncher
```
