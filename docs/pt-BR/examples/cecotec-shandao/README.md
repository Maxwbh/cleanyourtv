> Tradução para o português do Brasil de [examples/cecotec-shandao/README.md](../../../../examples/cecotec-shandao/README.md). Em caso de divergência, prevalece a página em inglês.

# Vestel shandao (Android TV 14): Cecotec, Toshiba e Turbo-X

A Cecotec VQU10065S e a Toshiba 65QA7D63DG compartilham o [debloat.txt](../../../../examples/cecotec-shandao/debloat.txt). A Turbo-X TXV-AU4395SMT,
vendida pela Plaisio na Grécia sobre a mesma placa e a mesma build (`UKNV.260304.001`), tem a própria lista,
[debloat-turbo-x-txv-au4395smt.txt](../../../../examples/cecotec-shandao/debloat-turbo-x-txv-au4395smt.txt). Esta página cobre o que difere nessa
unidade e a tela inicial que o dono dela usa.

## O app de demonstração de loja e a tecla Input

O `debloat.txt` desativa o `fusion.android.tv.demo`, o app de demonstração de loja, e o dono da Cecotec relata
que o botão Input funciona sem ele. Na Turbo-X o mesmo pacote declara um receiver para
`com.mstar.android.intent.action.TV_INPUT_BUTTON`, a action que os aparelhos menlo da Vestel enviam no botão
Input ([turbo-x-40as60t](../turbo-x-40as60t/README.md)), então a lista dela mantém o app em vez de testar o
botão sem ele. Com ele ligado, Input, Settings, Netflix e YouTube funcionam todos no controle real depois que o
`launcher/` assume a tela Início, sem nenhum assistente de teclas instalado. Para ver se a sua unidade declara o
receiver:

```bash
TV_HOST=<tv ip> tools/tv.py 'dumpsys package fusion.android.tv.demo' | grep TV_INPUT_BUTTON
```

## TV ao vivo primeiro, para espectadores mais velhos

A casa da Turbo-X assiste primeiro à TV aberta, então o dono coloca o app de TV ao vivo na primeira posição do
dock e faz a TV voltar para a TV ao vivo sempre que ligar. No `config.json` de um tema:

```json
{
  "dock_apps": ["com.mediatek.wwtv.tvcenter", "gr.cosmote.cosmotetv.androidtv", "gr.antenna.ant1.screen",
                "com.netflix.ninja", "com.google.android.youtube.tv"],
  "hidden_apps": [],
  "boot_to_live_tv": true,
  "open_on_start_choice": true,
  "open_on_start_on_wake": true,
  "show_stats": true
}
```

- `hidden_apps` é esvaziado porque a lista embutida do launcher esconde o app de TV ao vivo dos blocos.
- `boot_to_live_tv` abre a TV ao vivo na primeira Home depois de uma inicialização. A tecla de energia do
  controle é uma espera sem inicialização, então `open_on_start_choice` com `open_on_start_on_wake` cobre o
  despertar: escolha o app de TV ao vivo uma vez na TV (mantenha OK pressionado em Settings, Launcher settings,
  Open on start), e toda vez que a tela ligar ele é aberto.
- `show_stats` adiciona a linha embaixo do relógio. Os apps não conseguem ler `/proc/stat` neste firmware, então
  ela mostra memória e armazenamento livre sem número de CPU.

Envie com `tools/theme.sh` e a pasta de tema em que você o guarda.

## Entradas

A TV registra o sintonizador e três portas HDMI no framework de entradas de TV e nada mais, então o menu Inputs
do launcher lista HDMI 1, HDMI 2, HDMI 3 e Live TV, sem fileira AV.
