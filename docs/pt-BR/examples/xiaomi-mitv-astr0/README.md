> Tradução para o português do Brasil de [examples/xiaomi-mitv-astr0/README.md](../../../../examples/xiaomi-mitv-astr0/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-ASTR0 (blueplanet): HyperOS TV 3, duas unidades

Esta pasta traz as listas de dois tamanhos do mesmo código de modelo, ambos com firmware chinês e apenas
por shell (sem root, nada desinstalado).

- `debloat.txt` é a Redmi Smart TV A Pro 55" 2025 Energy-saving de 55 polegadas na
  OS3.0.106.0.USTAATV.
- `debloat-50-2025.txt` é a Redmi Smart TV A Pro 50" 2025 Energy-saving de 50 polegadas na
  OS3.0.119.0.USTAATV. `debloat-50-2025.txt` desativa 18 pacotes.

O conjunto de apps pré-instalados da unidade de 50 polegadas difere do da de 55: ela não tem WPS, calendário,
saúde, clima, loja Xiaomi nem Pictorial, e vem com CIBN, Tencent, Bilibili, Xunlei, NetEase, Dangbei Market,
Shafa Market e Filmly/Yamby no lugar. Por isso precisa de lista própria; os pacotes que a lista de 55
polegadas desativa e que não existem aqui ficam de fora.

## Aplicar e desfazer

```sh
TV_HOST=<tv ip> tools/disable.sh examples/xiaomi-mitv-astr0/debloat-50-2025.txt
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-mitv-astr0/debloat-50-2025.txt com.mitv.tvhome

TV_HOST=<tv ip> tools/disable.sh examples/xiaomi-mitv-astr0/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-mitv-astr0/debloat.txt com.mitv.tvhome
```

O `tools/restore.sh` coloca o Início de volta em `com.mitv.tvhome` (PatchWall), que as duas listas deixam
ativado e que só a troca de launcher (tela inicial) abaixo desativa. A unidade de 50 polegadas também precisou
de `cmd periodic enable false`: na OS3.0.119, o limpador periódico do firmware reativa pacotes desativados e
encerra apps em segundo plano, e essa configuração sobrevive a reinicializações.

## Início: a identidade da lista de permissões faz parte da receita

Nas duas unidades, `cmd package set-home-activity` e `cmd role add-role-holder` respondem `Success` e não mudam
nada: o firmware filtra os candidatos a Início de terceiros por uma lista de permissões de nomes de pacote. A
sequência que funciona, nesta ordem, é a das
[notas do aparelho](../../devices/xiaomi-mitv-astr0-blueplanet.md):

1. Compile o launcher com a identidade permitida:
   `-PlauncherApplicationId=com.ts.launcher`, com as verificações prévias do `launcher/build-and-install.sh`
   (o mínimo do Android 8.0, `pm install` aceito).
2. Instale-o e inicie `com.ts.launcher/com.gathin.tvhome.MainActivity`.
3. Defina esse componente como Início e confirme com
   `cmd package resolve-activity -a android.intent.action.MAIN -c android.intent.category.HOME`.
4. Só então desative `com.mitv.tvhome`. A linha continua comentada nas duas listas.

O Início passa então a ser resolvido para `com.ts.launcher/com.gathin.tvhome.MainActivity` e continua assim
após uma reinicialização. A recuperação é `pm enable --user 0 com.mitv.tvhome` mais uma reinicialização. Não
desative o PatchWall primeiro: sem um Início da lista de permissões, o Início cai em
`com.xiaomi.mitv.settings/.entry.FallbackHome` com a imagem preta.

## Entradas: `EXTSRC_PLAY` e os números das portas

Nenhuma atividade neste firmware responde ao URI de canal passthrough padrão, então as fileiras de Inputs não
fazem nada de fábrica. A entrada do fabricante é `com.xiaomi.mitv.tvplayer/.ExternalSourceActivity` com o extra
inteiro `input`. O mapeamento da unidade de 50 polegadas, lido do `dumpsys tv_input`, é o que está no
`config.json` da pasta:

| Porta | Id de entrada do framework | `input` |
| --- | --- | --- |
| HDMI 1 | `com.droidlogic.tvinput/.services.Hdmi1InputService/HW5` | 23 |
| HDMI 2 | `com.droidlogic.tvinput/.services.Hdmi2InputService/HW6` | 24 |
| AV 1 | `com.droidlogic.tvinput/.services.AV1InputService/HW1` | 2 |

O `config.json` desta pasta também define a dock (Bilibili, CIBN, Dangbei Market, Tencent) e oculta o player de
TV da grade. O `tools/theme.sh` tem `com.gathin.tvhome` fixo no diretório de arquivos, então para esta
identidade envie o arquivo à mão:

```sh
TV_HOST=<tv ip> tools/tv.py --push examples/xiaomi-mitv-astr0/config.json /sdcard/Android/data/com.ts.launcher/files/config.json
TV_HOST=<tv ip> tools/tv.py 'am force-stop com.ts.launcher'
TV_HOST=<tv ip> tools/tv.py 'am start -W -a android.intent.action.MAIN -c android.intent.category.HOME -n com.ts.launcher/com.gathin.tvhome.MainActivity'
```

A configuração é a da unidade de 50 polegadas; a lista de 55 polegadas não precisa dela.

## O que a unidade de 50 polegadas manteve

Tencent, Bilibili, CIBN, Filmly, Yamby, as três lojas de apps (Xiaomi, Dangbei, Shafa), voz XiaoAI,
transmissão e Mi Home, TV Manager, o IME Sogou, Bluetooth e a pilha de entradas de TV. O atualizador de
firmware está desligado nesta unidade a pedido do proprietário, e a linha dele está comentada na lista, para
que aplicá-la deixe o OTA ligado em outros lugares; execute `pm enable --user 0 com.xiaomi.mitv.upgrade`
antes de verificar atualizações.

Se esta unidade for atualizada depois para o OS4.0.1.0, o PatchWall precisa continuar ativado: com ele
desativado, todo toque na tecla de volume derruba o SystemUI (veja as notas do aparelho). O caminho de Início
acima é para os builds OS3.0.106 / OS3.0.119.

## ADB

O ADB por TCP fecha em toda inicialização nas duas unidades: Settings > 账号与安全 > ADB 调试 o reabre.
Esta unidade também mantém `ro.adb.secure=1`, então um computador novo precisa aceitar o aviso RSA uma vez.

## O que foi testado

Uma unidade de 50 polegadas em 2026-11-17, por ADB por rede: os 18 pacotes desativados, mais o atualizador de
firmware desligado à mão a pedido do proprietário, uma reinicialização, o
`tools/venv/bin/python -I tools/check.py` não informou divergências, o Início e o relógio e a data foram
desenhados, a tecla Início voltou das Configurações, as teclas de volume não causaram falha do SystemUI, o
D-pad percorreu a barra superior, a dock e a grade, e o menu Inputs trocou para HDMI 1 e AV 1.
