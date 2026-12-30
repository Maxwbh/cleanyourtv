> Tradução para o português do Brasil de [docs/devices/sony-kd-49x755f.md](../../devices/sony-kd-49x755f.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA KD-49X755F (`BRAVIA_ATV3_4K_BR`, Android TV 9 `PTT1.190515.001.S52`): uma nota de compatibilidade, sem lista

Do relato de @6p6xyjmscq-tech na [#5111](https://github.com/Gathin23/cleanyourtv/issues/5111),
2026-12-19. Esta **não** é uma lista de debloat testada: o relato diz que o launcher e o procedimento
guiado funcionaram no aparelho, e declara com as próprias palavras que os pacotes desativados, a
verificação após o reinício e os números de memória depois da mudança não estavam disponíveis. Os campos
de firmware abaixo são os do relato; nada nesta página foi medido aqui.

## Identifique o firmware

| Campo | Valor relatado |
|---|---|
| Modelo comercial | Sony BRAVIA KD-49X755F, série X750F, 2018, Brasil |
| String de modelo | `BRAVIA 4K GB ATV3` |
| Product | `BRAVIA_ATV3_4K_BR` |
| Plataforma | MediaTek MT5891 |
| Android | Android TV 9 |
| Build | `PTT1.190515.001.S52`, incremental `672101` |
| Patch de segurança do Android | 2022-01-05 |
| RAM | 1.956 MiB; `MemAvailable` 482 MiB antes de qualquer mudança |
| `/data` | 8,2 GB no total, 4,9 GB disponíveis antes de qualquer mudança |

## As listas testadas para este produto são de um build mais novo

[`examples/sony-xbr-55x805g-br/`](../../../examples/sony-xbr-55x805g-br/debloat.txt) é a outra
entrada `BRAVIA_ATV3_4K_BR` em `examples/`: um XBR-55X805G de 2019 no `PTT1.190515.001.S54` / `672201`, o
build S54 que o cabeçalho dele compartilha com [`sony-kd-55xf7596/`](../../../examples/sony-kd-55xf7596/debloat.txt)
(`BRAVIA_ATV3_4K_EU`, série X75F) e [`sony-xbr-x805g-sa/`](../../../examples/sony-xbr-x805g-sa/debloat.txt).
Este relato é de uma unidade S52 (`672101`), um build anterior a essas, e um X755F de 49 polegadas em vez do
X805G de 55 polegadas. A nota do ATV3 de Taiwan ([`sony-kd-65a8f-tw.md`](sony-kd-65a8f-tw.md),
`BRAVIA_ATV3_4K_TW`) também está no S54 `672201`. Se alguma dessas listas se comporta do mesmo jeito no
`PTT1.190515.001.S52` é, portanto, uma pergunta que elas não respondem, nem este relato: ele não indica nenhum
pacote.

## O que o relato diz que foi executado

- O launcher foi compilado a partir do código upstream na tag `v3.7.0` (commit `e48b61303`) e instalado
  por ADB de rede a partir do Windows; sem root e sem substituir firmware.
- Antes da instalação, HOME resolvia para `com.google.android.tvlauncher/.MainActivity` com
  prioridade 2 - a prioridade do `tvlauncher` que as listas ATV3 registram
  ([`examples/sony-kd-55xf7596/README.md`](../../../examples/sony-kd-55xf7596/README.md)). O relato
  não diz qual activity resolveu depois, nem se o `tvlauncher` estava entre os pacotes
  desativados.
- O procedimento guiado mostrou o launcher antes de mudar a HOME e usou comandos reversíveis
  `pm disable-user` para o que o relato chama de "a conservative subset of the EU X75F and
  Brazilian ATV3 device lists" (um subconjunto conservador das listas de aparelhos X75F da UE e ATV3
  do Brasil); as funções da Sony e do Google e os apps de streaming do dono foram mantidos.
- O dono confirma que a configuração resultante funciona neste modelo.

## Limites da validação

- Nenhum pacote é indicado e nenhuma contagem de pacotes desativados é dada.
- Nenhuma releitura de pacotes após o reinício, nenhuma verificação de reprodução por HDMI ou sintonizador,
  nenhum número de memória depois da mudança e nenhuma captura de tela.
- Nada aqui diz que alguma lista existente seja segura ou testada neste build; quem tem um KD-49X755F tem
  nesta página só a identidade do firmware e o resultado do launcher.
- O ADB foi usado na configuração: desligue a depuração e revogue as autorizações quando o trabalho
  terminar.
