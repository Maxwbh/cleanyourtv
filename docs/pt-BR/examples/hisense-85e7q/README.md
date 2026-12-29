> Tradução para o português do Brasil de [examples/hisense-85e7q/README.md](../../../../examples/hisense-85e7q/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense 85E7Q: ADB e a troca do Início em um aparelho MT9655

O [debloat.txt](../../../../examples/hisense-85e7q/debloat.txt) ao lado deste arquivo é a lista testada; o comportamento de firmware por trás dela
está em [`docs/devices/hisense-85e7q.md`](../../devices/hisense-85e7q.md). Aqui está apenas
o que você precisa fazer antes e depois de aplicá-la.

## Modelo

| Item | Valor |
|---|---|
| Modelo de varejo | Hisense 85E7Q, 85 polegadas, China |
| Modelo Android / plataforma | `VIDAA_TV` / MediaTek `MT9655` (placa `mt5877`) |
| Android | 14 / API 34 |
| Build | `UQ1A.240105.004.A1` / `07.02.70.202605250010` |
| Patch de segurança | `2024-08-05` |
| RAM | 3,7 GB |

`ro.product.model` é `VIDAA_TV` nesta família; o nome de varejo só está em `ro.build.description`
(`E7Q-user ...`), então confira o id do build antes de aplicar a lista.

## ADB

Só a opção Depuração USB abre a **porta 5555**, e `ro.adb.secure=0` significa que a TV nunca mostra
o pedido "Allow USB debugging?" (Permitir depuração USB?): qualquer aparelho na LAN obtém um shell. Não há uma
linha separada de Depuração sem fio para usar no lugar.

Quando o trabalho terminar, desligue essa opção e confirme que a porta fecha (`tools/adb-closed.py <tv ip>`).
Mantenha aparelhos com `ro.adb.secure=0` fora de redes não confiáveis enquanto a depuração estiver ligada.

## A troca do Home

Três coisas neste firmware precisam estar certas ao mesmo tempo, e só a terceira é uma surpresa:

1. **`cmd package set-home-activity` não faz nada.** Ele responde `Success` e não grava nenhuma chave
   `home_activity` em `settings list secure` nem em `settings list global`. Não conte com ele.
2. **O Início é resolvido por `intent-filter android:priority`.** O `com.jamdeo.tv.vod` original declara `50`,
   os dois homes de segunda tela da JuUI, `com.keylab.speech.view.vidaa` e `com.hisense.widget.pro`, declaram
   `-150`, e um launcher que não declara nada é `0`. O valor não aparece depois na saída do `pm`,
   então um launcher que já atende ao Início ainda informa `priority=0` aqui.
3. **A activity principal precisa de `android:directBootAware="true"`.** Sem isso o resolvedor pula o
   launcher durante um boot a frio, porque o usuário ainda está bloqueado naquele ponto, e cai em
   `com.keylab.speech.view.vidaa/com.ju.secondscreen.HomeActivity` — a segunda tela da JuUI com uma
   fileira promocional. O Início apertado *depois* do boot funciona, então isto parece um bug de tempo e não é.

`launcher/build-and-install.sh` recebe pelo ambiente o launcher original que ele substituiu:

```
STOCK_LAUNCHER=com.keylab.speech.view.vidaa TV_HOST=<tv ip> launcher/build-and-install.sh
```

A lista também desativa `com.jamdeo.tv.vod`, o terceiro candidato a Home. Isso é seguro aqui e somente
aqui porque o keylab e o widget.pro continuam ativados: dois launchers atendem ao Início o tempo todo. Mantenha os
dois se você pretende poder voltar a um Home sem um computador — eles são o caminho de recuperação quando uma
atualização do launcher dá errado.

## Validação

Uma única sessão em **2026-11-02**, no modelo e firmware acima.

| Recurso | Resultado |
|---|---|
| Boot a frio até o Início substituto | Funcionando, 16 s a partir do botão de energia |
| Home após o boot e de dentro de apps | Funcionando |
| Controle físico, volume mantido | Funcionando |
| Painel de entradas, todas as linhas HDMI alternando | Funcionando |
| Wi-Fi, ADB, instalação de APKs por uma loja instalada por sideload | Funcionando |
| TV ao vivo / sintonizador | Não testados (sem antena nesta unidade) |
| HDMI-CEC, transmissão a partir de um celular | Não testados |
