> Tradução para o português do Brasil de [examples/hotack-l018/README.md](../../../../examples/hotack-l018/README.md). Em caso de divergência, prevalece a página em inglês.

# HOTACK L018 Smart Projector (Android 11, Allwinner H713)

O L018 da Chengdu Hotack, vendido como "Smart Projector". O firmware se identifica como `ADT-3`, build
`Projector.20260530.1707`, com o launcher LuminaOS (`com.htc.luminaos`). As duas metades funcionam: a lista de
debloat e o launcher do Clean Your TV como Home. Aplicado em 24 de outubro de 2026.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 18 pacotes que foram desativados, agrupados e comentados, com o que manter e por quê |
| `config.json` | Blocos ocultos e movimento mais calmo; envie com `tools/theme.sh` |

## Instale

Todos os comandos são executados a partir da raiz do repositório.

1. Desative a lista:
   `TV_HOST=<projector ip> tools/disable.sh examples/hotack-l018/debloat.txt`
2. Aponte a pílula Configurações para as configurações do projetor. Este firmware não responde a nenhum
   `ACTION_SETTINGS`, então acrescente a entrada `settings_fallback_components` e a linha `<queries>` que o
   cabeçalho do `debloat.txt` informa.
3. Compile e instale o launcher, mantendo o LuminaOS ativado:
   `TV_HOST=<projector ip> STOCK_LAUNCHER=none launcher/build-and-install.sh`
   O LuminaOS fica porque as configurações do próprio projetor (rede, Bluetooth, projeção, keystone) só existem
   dentro dele.
4. Envie a configuração: `TV_HOST=<projector ip> tools/theme.sh examples/hotack-l018`

Está pronto quando a HOME mostrar o launcher do Clean Your TV e a pílula Configurações dele abrir a tela de
configurações do LuminaOS.

## config.json

Ele guarda apenas o que este projetor precisa:

- `hidden_apps`: o LuminaOS, que continua ativado por causa das configurações dele e é acessado pela pílula
  Configurações, e `com.softwinner.tv.factorymenu`, oculto para que ninguém abra o menu de fábrica sem querer.
- `reduced_motion` ligado e `focus_overshoot` desligado. Com o movimento de mola padrão, a mudança de foco
  levava cerca de 0,8 s e a maioria dos quadros perdia o prazo: a GPU não dá conta.

O dock e o número de colunas são questão de gosto, então ficam nos padrões do launcher. Acrescente `dock_apps`
e `columns` ao arquivo para os seus próprios apps.

## Notas

- **Configurações do projetor via ADB.**
  `am start -n com.htc.luminaos/com.htc.luminaos.activity.MainSettingActivity` as abre sem trocar a tela Início; a
  HOME continua voltando para o launcher do Clean Your TV.
- **`tools/bench.py`.** Este firmware registra `TvWindowManager: key event key = <KEYCODE>` em vez de
  `injectKeyEvent`. Por isso o `bench.py` não mede o retorno à tela Início aqui, e cronometra a resposta às teclas a
  partir de logo antes do envio da tecla.
