> Tradução para o português do Brasil de [docs/devices/philips-r8g.md](../../devices/philips-r8g.md). Em caso de divergência, prevalece a página em inglês.

# Philips R8G Google TV: desligando a luz de espera

Verificado em um Philips R8G fabricado pela MOKA/TPV (dispositivo `whitefield`), Google TV 14 / API 34, Realtek
`rtd2851f`, build `UKRE.260524.058`, fingerprint
`PHILIPS/PHILIPS/whitefield:14/UKRE.260524.058/16139055:user/release-keys`.
Sua lista de debloat é [`examples/philips-r8g-google-tv`](../../../examples/philips-r8g-google-tv/debloat.txt).
Estas são observações em um único aparelho, não uma afirmação de compatibilidade de firmware.

A luz vermelha abaixo da tela fica acesa enquanto a TV está em espera, e os menus da TV não têm opção para ela.
Ela é controlada por um serviço de fabricante da Realtek, `com.realtek.power.ILedManager/default`, que o shell
ADB pode chamar e os aplicativos não (é um HAL de fabricante, então nenhum complemento consegue fazer isso).

## A chamada

A interface dele (das classes AIDL `com.realtek.power` em `com.realtek.energymode`) tem a chamada 1,
`setPowerLedConfiguration(int state, int setting)`. Os estados são `LedState`:

| estado | significado |
|---|---|
| 0 | `PANEL_ON`: a TV está ligada |
| 1 | `PANEL_OFF` |
| 2 | `STR`: espera (suspensão para a RAM) |
| 3 | `LPM`: espera de baixo consumo |
| 4 | `BLINKING` |

O parâmetro setting não é documentado. 0 desliga a luz para aquele estado; supõe-se que 1 seja a luz normal (os
valores antigos não podem ser lidos de volta: não há um método de leitura). Desligada quando ligada e nas duas
esperas:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'for s in 0 2 3; do service call com.realtek.power.ILedManager/default 1 i32 $s i32 0; done'
```

Cada chamada responde `Result: Parcel(NULL)`. `service call com.realtek.power.ILedManager/default 16777215`
(`getInterfaceVersion`) respondendo `1` é uma primeira verificação inofensiva de que o serviço existe.

## O que ela faz

Com a TV ligada, a luz já estava apagada. Ao apertar a tecla de energia, a luz acende por alguns segundos
enquanto a TV desliga (essa sequência não é coberta por esses estados), depois apaga e continua apagada em
espera. Para desfazer, envie o setting 1 em vez de 0 para os mesmos estados (a reversão ainda não foi
testada). Ainda não verificado: se isso sobrevive a um corte total de energia ou a uma atualização de firmware;
se a luz voltar, execute a linha novamente.

Outros aparelhos baseados em Realtek podem ter o mesmo serviço com o mesmo nome (`service list | grep -i led`);
os números de estado acima vêm deste firmware.
