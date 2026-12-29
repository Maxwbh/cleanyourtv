> Tradução para o português do Brasil de [docs/devices/xiaomi-l43m7-ea-antl0.md](../../devices/xiaomi-l43m7-ea-antl0.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi L43M7-EA (MiTV-ANTL0): propaganda de inicialização desativada com uma única configuração

Nesta TV, `settings put system boot_ad_switch 0` removeu a propaganda de inicialização de 15 segundos,
verificado depois de um reinício completo. O launcher (tela inicial) original permanece; nada é desativado
nem instalado.

| Modelo comercial | Modelo interno | Android | Firmware | Launcher original |
| --- | --- | --- | --- | --- |
| Xiaomi L43M7-EA, 43" | MiTV-ANTL0 / starwars | 5.1.1 (SDK 22) | 23.2.4.2225 | `com.mitv.tvhome` 3.38.1017 |

O launcher lê essa configuração, então a versão dele importa tanto quanto o firmware. Nesta configuração, o
método antigo `persist.bootvideo.bootanim false` da [lista ANTL0](../../../examples/redmi-mitv-antl0/debloat.txt)
sobreviveu a um reinício, mas não removeu a propaganda.

```sh
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings get system boot_ad_switch'   # save it; null here
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put system boot_ad_switch 0'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings delete system boot_ad_switch' # undo, if it was null
```

Se a chave tinha um valor antes, devolva esse valor em vez de apagá-la. O logotipo da Xiaomi de ~10 segundos
ainda aparece. O ADB pela rede fechou depois do reinício; desligar e ligar a depuração ADB o trouxe de volta.

Limitações: o padrão da chave no launcher é 1, e a tela de permissão de propaganda dele
(`AuthManageActivity`) pode voltá-la para 1, então mudar aquele controle pode desfazer isto. Um temporizador
separado de sete dias usa as chaves Global `mitv.settings.advertise.*`, não esta. Atualizações do launcher e
do firmware, resets de fábrica e o launcher substituto não foram testados.
