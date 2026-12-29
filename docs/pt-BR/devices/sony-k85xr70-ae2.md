> Tradução para o português do Brasil de [docs/devices/sony-k85xr70-ae2.md](../../devices/sony-k85xr70-ae2.md). Em caso de divergência, prevalece a página em inglês.

# Sony K-85XR70 (`BRAVIA 4K AE2`, China): uma interface em 1080p e uma densidade que volta como 640

Dois relatos da mesma pessoa, sobre o mesmo aparelho: o relato de compatibilidade do launcher na
[#29](https://github.com/Gathin23/cleanyourtv/issues/29) (fechada) e o relato sobre a densidade da tela na
[#590](https://github.com/Gathin23/cleanyourtv/issues/590). Não há lista de debloat aqui e isto não é
uma entrada de `examples/` - é a metade da história que trata da tela, que merece uma nota própria porque
o sintoma (uma interface ampliada e cortada) parece uma grade de launcher quebrada.

## Identifique o firmware

| Campo | Valor relatado |
|---|---|
| Modelo de varejo | Sony K-85XR70 |
| Modelo Android | `BRAVIA 4K AE2` / `BRAVIA_AE2` |
| Android / SDK | Android 14 / 34, firmware chinês, sem GMS |
| Id do build | `114.602.170.1` (China/CNA), da [#29](https://github.com/Gathin23/cleanyourtv/issues/29) |
| Painel | 3840×2160, densidade física informada 320 |
| Resolução da interface | 1920×1080 |
| HOME original | `com.dangbei.TVHomeLauncher/com.dangbei.leard.leradlauncher.ui.sony.main.MainActivity` |
| Pacote de TV ao vivo | `com.sony.dtv.tvlin` |

## A interface em 1080p é do firmware, não uma configuração que você estragou

Da [#29](https://github.com/Gathin23/cleanyourtv/issues/29): o painel é 4K, mas a interface do Android roda
em 1920×1080, e pedir uma interface em 4K não mudou nada. O firmware diz isso nas próprias propriedades:
`ro.surface_flinger.max_graphics_width=1920`, `ro.surface_flinger.max_graphics_height=1080` e
`ro.vendor.mtk.ui.resolution=2K`. Esse é o estado normal deste modelo, então uma interface em 1080p não é
evidência de dano nem algo a "consertar" em um aparelho que não é seu. A reprodução de vídeo e a entrada HDMI
são caminhos separados, e a #29 não afirma nada sobre eles.

A continuação na [#590](https://github.com/Gathin23/cleanyourtv/issues/590) é um problema diferente no
mesmo lugar: o tamanho lógico continuou 1920×1080 e a densidade em tempo de execução foi para 640, **o dobro
do tamanho pretendido**.

## O que a #590 mediu

Três boots confirmados. Quem é dono já tinha uma substituição de tamanho 1920×1080 na TV antes de isso começar
(de experimentos anteriores com resolução, segundo o relato; nunca se determinou quem a gravou) e uma densidade
de 320 funcionando.

| Boot | `wm size` | `wm density` | `settings get secure display_density_forced` |
|---|---|---|---|
| Sessão funcionando | Override size 1920×1080 | Override density 320 | vazio |
| Depois de reiniciar, duas vezes | Override size 1920×1080 | **Override density 640** | vazio |
| Depois da solução alternativa abaixo | Override size 1920×1080 | Override density 320 | 320 |

Ou seja, a densidade salva estava vazia nos três boots, inclusive no bom. Não é um valor que quem é dono definiu
e perdeu: a mesma configuração vazia produziu 320 em uma sessão e 640 depois de um reinício, que é a divergência
que a #590 relata. Algo no caminho do boot escolhe 640 e o relato não conseguiu determinar o quê.

`wm density reset` trouxe de volta uma sessão utilizável em 320, e o boot seguinte voltou a 640. Rodar
apenas `wm density 320` fez o mesmo: neste firmware ele deixa a densidade salva vazia, então nada é
mantido. Essa é a parte que custa uma hora - o primeiro comando parece ter consertado a TV
até você reiniciar.

## A solução alternativa e como conferi-la

Os dois comandos, nesta ordem, e depois um reinício de verdade:

```sh
tools/tv.py 'wm density 320'
tools/tv.py 'settings --user 0 put secure display_density_forced 320'
tools/tv.py --reboot               # returns once ADB accepts it; wait for the TV to come back
tools/tv.py 'wm size; wm density; settings --user 0 get secure display_density_forced'
```

Depois do reinício, quem é dono leu de volta 1920×1080, densidade 320 e um 320 salvo, e o HOME, o estado de
ativação do launcher original, o conjunto de pacotes desativados, o horário da primeira instalação e as escalas
de animação coincidiram com a linha de base anterior ao boot. Nada foi limpo, e nenhuma falha de launcher
apareceu no buffer de falhas.

Dois cuidados que importam mais que o conserto:

- **Anote os três valores antes de mudar qualquer coisa**, porque uma densidade salva vazia é um padrão válido
  do Android e o estado original aqui *era* vazio. Desfaça com `wm density reset` e
  `settings delete secure display_density_forced`.
- **Não copie 320 para outra TV.** É o valor que este painel quer em 1080p. Um painel diferente ou
  outra substituição de tamanho precisa do próprio número, e um launcher nunca deve forçar uma densidade global.

## O que não está estabelecido

- O ramo exato do framework do fabricante que escolhe 640 quando o valor salvo está vazio. O código genérico do
  AOSP não explica, e o `DisplayDeviceRepository` ainda informa 3840×2160 nativo a 640 dpi
  *depois* da solução alternativa bem-sucedida - então 640 nativo por si só não é prova de um driver quebrado.
- Uma reprodução com o padrão de fábrica: a substituição de tamanho 1080p já estava lá quando o relato começou.
- Estabilidade: dois boots com falha e um boot bom depois da solução alternativa, sem espera longa e sem
  ciclos repetidos.
- A Depuração sem fio precisou de uma nova porta de conexão após cada reinício; o pareamento em si sobreviveu.

Também foram lidos `ro.sf.lcd_density=320`, `vendor.mtk.sf.lcd.density=320`, `ro.config.density_override` vazio
e `config_maxUiWidth=3840`, e é por isso que o valor que funciona é 320 e não 640.

## Compatibilidade do launcher (da #29)

Mantido aqui porque é o mesmo aparelho: o launcher dangbei acima é o Início original, o launcher do
projeto pôde ser escolhido como HOME com o original ainda ativado, ele rodou sem nenhum serviço do Google Play,
e o antigo caminho de conexão em Python não estabeleceu uma sessão nessa configuração,
enquanto o `adb` oficial pelo pareamento da Depuração sem fio estabeleceu. Esses são os resultados daquela TV,
não uma afirmação sobre o Android 11+ em geral.

O diagnóstico e os comandos também estão em
[docs/TROUBLESHOOTING.md](../TROUBLESHOOTING.md), porque o sintoma aparece depois de um reinício sem nenhum
relato para comparar.
