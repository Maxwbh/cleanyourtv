> Tradução para o português do Brasil de [examples/skyworth-swtv-22ae-fhd-android11/README.md](../../../../examples/skyworth-swtv-22ae-fhd-android11/README.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth SWTV-22AE-FHD (umeda), Android 11

Lista de debloat para o firmware Android 11 deste modelo. O firmware Android 14 é tratado em
`examples/skyworth-swtv-22ae-fhd/`; o conjunto de pacotes é diferente, então esta lista foi filtrada para o que
existe no Android 11.

## Informações do aparelho
- **Modelo:** SWTV-22AE-FHD (marca Motorola)
- **Codinome:** umeda
- **Fabricante:** skyworth
- **SO:** Google TV, Android 11 (SDK 30)
- **Firmware:** RTM7.230903.221
- **Launcher (tela inicial) original:** `com.google.android.apps.tv.launcherx`

## Testado
- Tempo de uso: cerca de um mês de uso diário, em 2026-11-21.
- A primeira execução de `launcher/build-and-install.sh` falhou na verificação do Início: o Início resolvia para
  `com.google.android.tungsten.setupwraith/.RecoveryActivity`. Depois de desativar o `setupwraith`, a instalação
  teve sucesso e o Início resolveu para `com.gathin.tvhome`.
- A rede Wi-Fi salva pertencia a `android.uid.system`, então desativar o `setupwraith` não derrubou a
  conexão.
- Controle remoto: o botão de apps, o botão de engrenagem e o volume mantido pressionado funcionaram.
- Reinicialização: Início, Wi-Fi e apps voltaram como esperado.
- ADB fechado depois (`tools/adb-closed.py` informou a porta fechada).

## Presença dos pacotes
Esta lista foi montada a partir da lista do Android 14 e de outras listas Skyworth deste repositório, mantendo
apenas os pacotes instalados neste firmware. Não instalados aqui: os componentes do Android 14 (`adservices`,
`ondevicepersonalization`, `federatedcompute`, Health Connect).

## Aplicar / Restaurar
```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --probe
TV_HOST=<tv ip> tools/disable.sh examples/skyworth-swtv-22ae-fhd-android11/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/skyworth-swtv-22ae-fhd-android11/debloat.txt com.google.android.apps.tv.launcherx
```
