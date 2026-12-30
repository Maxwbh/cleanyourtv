> Tradução para o português do Brasil de [docs/sky.md](../sky.md). Em caso de divergência, prevalece a página em inglês.

# Céu

Um fundo opcional que acompanha o relógio: azuis noturnos até o amanhecer, um dia azul suave e depois um
horizonte quente que atinge o auge às sete da noite. Vem desativado na configuração embutida, então um
launcher compilado a partir deste repositório se comporta exatamente como antes até que um tema o ative.

```json
{ "sky_intensity": 60 }
```

![O fundo ao anoitecer](../sky-sunset.jpg)

Envie isso como o `config.json` de um tema e reinicie a tela inicial:

```bash
TV_HOST=192.168.1.50 tools/theme.sh themes/your-theme
```

## O que ele desenha

Um degradê de tela cheia em três faixas — topo, meio, base — com um brilho quente e suave perto do horizonte
cuja posição horizontal acompanha o sol: à esquerda no nascer, à direita no pôr. `sky_intensity` é a
opacidade dele, de 0 a 100; as cores em si são interpoladas entre alguns pontos de referência ao longo do
dia, e é isso que o faz deslizar em vez de trocar em horários fixos.

Ele fica atrás de tudo, por cima do papel de parede quando há um, e a paleta foi escolhida escura de
propósito: o relógio branco, a saudação, o nome em destaque e a faixa do dock mantêm o contraste em
60, o valor do exemplo acima.

## Onde está o sol

Sem nada definido, o dia em que o céu é desenhado é um dia fixo de clima temperado: nascer do sol às 07:30, pôr do
sol às 19:00, contados no relógio da própria TV. O brilho quente, portanto, atinge o auge às sete da noite onde quer
que a TV esteja, e a posição dele vai da esquerda para a direita ao longo desse dia — o que, na maior parte da Europa,
cai umas duas horas antes do pôr do sol real no verão e depois dele no inverno.

Para fixar o céu ao sol real, defina `latitude` e `longitude` em graus decimais (sul e oeste
negativos) em `launcher/app/src/main/res/values/config.xml`, antes de compilar o launcher:

```xml
<string name="latitude" translatable="false">54.69</string>
<string name="longitude" translatable="false">25.28</string>
```

O céu então estica os mesmos pontos de referência sobre o nascer e o pôr do sol reais daquele lugar: as equações de
posição solar da NOAA em `Sun.java`, executadas na TV com a data de hoje e o fuso horário do sistema. Sem
rede, sem permissão de localização, nada a consultar; e um décimo de grau só desloca o pôr do sol em
cerca de meio minuto, então as coordenadas de uma cidade são mais que suficientes.

Dois tipos de dia mantêm aquele dia fixo: um sem nascer nem pôr do sol (noite polar ou
sol da meia-noite) e um cujo pôr do sol a conta coloca depois da meia-noite, como em Reykjavik em junho.
Nada é deduzido do fuso horário: ele só decide em qual relógio os minutos são contados.

**Um tema não pode definir isso.** `sky_intensity` vem do `config.json` de um tema, mas o lugar é uma
configuração de compilação do launcher — `SkyView` lê esses dois recursos de string e `Config` nunca os procura
em um tema. Um tema que queira o sol certo diz isso no próprio README, com as duas linhas acima.

## Custo

`Sky` é pura matemática — sem tipos do Android, sem relógio próprio; quem chama passa os minutos desde a
meia-noite, e é por isso que a paleta tem testes unitários na JVM. `SkyView` desenha um bitmap de 480×270
e o redesenha uma vez por minuto, no mesmo tique de minuto que atualiza o relógio. Nada é animado
e nada é solicitado: o fundo é a única mudança, e uma TV com 1 GB de RAM não tem nada para
acompanhar.

Desativar a chave restaura o fundo simples (ou o `wallpaper`/`background_color` do tema)
na próxima vez que a tela inicial iniciar.
