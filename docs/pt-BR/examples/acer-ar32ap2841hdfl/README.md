> Tradução para o português do Brasil de [examples/acer-ar32ap2841hdfl/README.md](../../../../examples/acer-ar32ap2841hdfl/README.md). Em caso de divergência, prevalece a página em inglês.

# Acer P Series AR32AP2841HDFL 32" HD (Android TV 11)

Testado em uma Android TV HD Acer P Series de 32" (`ro.product.model=ATV R1`, `ro.product.device=R1`, fabricante SCBC) equipada com a placa Realtek RTD2841 (`rtd284o`, `rt41`), rodando Android TV 11 no build `RTT7.220308.001` (incremental `1014`, versão do software `V8-T841TNF-LF2V029`).

## O que esta pasta contém

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 16 pacotes que a lista desativa, agrupados e comentados; o dono também tinha os dois atualizadores, o Sony LIV e o YouTube Music desligados, comentados aqui |
| `config.json` | Configuração do dock com 4 apps de streaming e dock de vidro fosco |
| `tv.json` | Entrada no índice de modelos de TV suportados do CleanYourTV |

## Como aplicar

```sh
TV_HOST=<tv ip> tools/disable.sh examples/acer-ar32ap2841hdfl/debloat.txt
```
No Windows:
```powershell
tools\disable.ps1 -TvHost <tv ip> examples\acer-ar32ap2841hdfl\debloat.txt
```

## Como restaurar

```sh
TV_HOST=<tv ip> tools/restore.sh examples/acer-ar32ap2841hdfl/debloat.txt
```
No Windows:
```powershell
tools\restore.ps1 -TvHost <tv ip> examples\acer-ar32ap2841hdfl\debloat.txt
```

## Notas para esta TV

1. **Comportamento do launcher (tela inicial) e da tela inicial:**
   - O launcher original é `com.google.android.tvlauncher`.
   - O launcher original é desativado somente depois de instalar o launcher substituto.
   - A TV ao vivo e as entradas HDMI (`com.realtek.tv.passthrough`, `com.realtek.dtv`, `com.android.tv`) continuam totalmente funcionais.

2. **Wi-Fi e conectividade:**
   - As credenciais de redes Wi-Fi salvas pertencem a `android.uid.system`, não ao `setupwraith`.
   - Os manipuladores de teclas e o pareamento do controle Bluetooth (`com.realtek.keyinterceptserver`, `com.apps.smartkey`, `com.apps.virtualkey`, `com.apps.bluetoothremote`, `com.android.bluetooth`) são mantidos intactos.
   - O DNS privado do AdGuard (`dns.adguard-dns.com`) funciona no modo de nome de host sem problemas.
