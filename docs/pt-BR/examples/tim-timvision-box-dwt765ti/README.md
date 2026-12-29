> Tradução para o português do Brasil de [examples/tim-timvision-box-dwt765ti/README.md](../../../../examples/tim-timvision-box-dwt765ti/README.md). Em caso de divergência, prevalece a página em inglês.

# TIM TIMVISION Box (Technicolor DWT765TI)

Box Android TV da TIM para o TIMVISION na Itália: Technicolor DWT765TI, codinome `dwt765ti`, placa `skipper_tim`
(Marvell Berlin), Android TV 8.0, firmware OTT1.201231.001 (6.0.5.0421). Só tem saída HDMI, então a
pílula de Entradas do launcher não tem para onde alternar; a unidade testada a oculta com `show_inputs_pill` em false.

## Mesma placa do UZW4010TIM

[`../tim-timvision-box-uzw4010tim/`](../../../../examples/tim-timvision-box-uzw4010tim/) é a mesma linha de firmware do TIMVISION na
mesma placa `skipper_tim` (6.0.5.0412 lá), sob outro código de produto. As duas listas concordam sobre o que é
telemetria e o que o box precisa. Esta unidade tinha mais alguns apps enviados pela operadora (Disney+, Apple TV,
DAZN, Mediaset Infinity) e nenhum pacote de casa inteligente ou espelhamento da TIM.

## Launcher

A tela Início original é o app TIMVISION (`timvision.launcher`, prioridade HOME 2). Com ele desativado, o launcher de
referência assumiu a tela Início de imediato e a manteve após reiniciar:

```bash
STOCK_LAUNCHER=timvision.launcher TV_HOST=<tv ip> launcher/build-and-install.sh
```

Home, Voltar e o volume do controle (o volume mantido pressionado continua repetindo) funcionaram sem nenhum
assistente de teclas. Os botões TIMVISION e de apps não fazem nada depois que os apps deles são desativados.

## Desfazer

```bash
TV_HOST=<tv ip> tools/restore.sh examples/tim-timvision-box-dwt765ti/debloat.txt timvision.launcher
```
