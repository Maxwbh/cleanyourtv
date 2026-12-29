> Tradução para o português do Brasil de [docs/devices/xgimi-mogo-pro-android9.md](../../devices/xgimi-mogo-pro-android9.md). Em caso de divergência, prevalece a página em inglês.

# XGIMI MoGo Pro (original, Android TV 9): o launcher funciona, sem lista própria

Observado em um MoGo Pro original (#3813): dispositivo `xgimiapollo`, Chengdu XGIMI Technology, Android TV 9 /
SDK 28, build `PI.2.9.122 release-keys`. O launcher (tela inicial) 3.1 (versionCode 10) foi instalado em 28 de outubro de 2026.
Este é um relato de compatibilidade, e não uma lista de debloat testada: fora o launcher original, nenhum
pacote foi desativado, então não há nada aqui para aplicar em outro aparelho. As tabelas de TVs suportadas são
geradas a partir de uma pasta em `examples/` com a própria lista, que um relato que não mexe em pacotes ainda não
pode carregar — por isso esta é uma nota, e a lista é o que enviar quando alguém tiver uma.

Ele não é o [MoGo 2](../../../examples/xgimi-mogo-2/debloat.txt), que é Android TV 11, nem o
[MoGo 3 Pro](../../../examples/xgimi-mogo-3-pro/debloat.txt) (Google TV 14, dispositivo `altai`), e o
[Horizon S Pro](../../../examples/xgimi-horizon-s-pro/debloat.txt) também é Android 11. Não copie as
linhas de pacotes deles para esta unidade.

## O que funcionou

- O ADB pela rede alcançou o aparelho.
- O launcher compilado do código-fonte com JDK 17 em um Mac com Apple Silicon foi instalado e abriu.
- Navegar pela tela inicial, abrir apps com o controle e voltar para ela com o botão Início
  do controle funcionaram.
- Um tema foi aplicado pelo `set` do `tools/manage.py`.

## A passagem da tela inicial

A tela inicial nesta unidade era `com.google.android.tvlauncher/.MainActivity`. A primeira instalação usou
`STOCK_LAUNCHER=none`, e a tela inicial continuou resolvendo para `com.google.android.tvlauncher/.MainActivity` depois dela —
que é para isso que esse modo serve: o [`launcher/build-and-install.sh`](../../../launcher/build-and-install.sh)
deixa o launcher original como Início nesse modo, para que as aberturas por teclas do controle continuem funcionando (o
comportamento `stock_home_redirect` da #1274). Não é sinal de que a instalação deu errado.

A passagem que funcionou, depois de o novo launcher ter sido aberto e com a concordância do dono:

```bash
tools/venv/bin/python -I tools/tv.py 'pm disable-user --user 0 com.google.android.tvlauncher'
tools/venv/bin/python -I tools/tv.py 'cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity'
```

`com.google.android.tvlauncher` é um dos launchers originais que o instalador já conhece pelo nome
(`KNOWN_STOCK_LAUNCHERS` naquele script), então uma execução simples do instalador roda esses dois comandos
sozinho depois de confirmar que o novo launcher inicia; eles são escritos aqui porque essa foi a
rota pela qual este aparelho de fato fez a passagem. As duas metades são necessárias: no Android 9,
`cmd package set-home-activity` quer um componente (`package/activity`) e não apenas um pacote,
e é por isso que o desfazer do próprio instalador primeiro resolve o componente na TV.

O caminho de volta, de que um aparelho sem lista precisa igualmente:

```bash
tools/venv/bin/python -I tools/tv.py 'pm enable --user 0 com.google.android.tvlauncher'
tools/venv/bin/python -I tools/tv.py 'cmd package set-home-activity --user 0 com.google.android.tvlauncher/.MainActivity'
```

## O que não foi verificado

Persistência após reiniciar, espera e despertar, o launcher original de fato recolocado e lido (os comandos acima
são o plano, não um ensaio), HDMI, o sintonizador, áudio e os botões do controle além de Início e do
direcional (D-pad), e as chaves de depuração: nada no relato diz que a Depuração USB ou de rede foi desligada
depois, então essa etapa de fechamento ainda está pendente neste aparelho.
