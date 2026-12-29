> Tradução para o português do Brasil de [examples/formovie-mprojm05/README.md](../../../../examples/formovie-mprojm05/README.md). Em caso de divergência, prevalece a página em inglês.

# Formovie / Fengmi MiProjM05 (Xiaomi Mi Smart Projector 2): o controle remoto e o foco automático

Três unidades, Android TV 9 (`eva`, Amlogic), builds `PQ3B.190705.003.2102` e `PQ3B.190705.003.1912` (a
segunda e a terceira unidades compartilham o build mais antigo). A lista de debloat e o que manter estão em
[`debloat.txt`](../../../../examples/formovie-mprojm05/debloat.txt). Esta página trata do controle remoto: qual botão envia o quê, e como executar o
foco automático a partir dele, verificado na segunda unidade (`.1912`) em 25 de outubro de 2026. Os modos de
imagem no final são os da terceira unidade, acessada por depuração USB somente em 21 de novembro de 2026.

## O controle remoto

"Xiaomi RC" (`/vendor/usr/keylayout/Vendor_2717_Product_32b9.kl`), o mesmo controle do
[Mi Box S](../../../../examples/xiaomi-mi-box-s/debloat.txt). Notas anteriores sobre este modelo chamavam o botão de apps de
botão de engrenagem; o controle não tem botão de engrenagem.

| Botão | Scancode | Tecla Android | Depois que o launcher (tela inicial) original é desativado |
|---|---|---|---|
| Início (um círculo) | 172 | `KEYCODE_HOME` | Abre o novo Início |
| Apps (uma grade de quadrados) | 580 | `KEYCODE_ALL_APPS` (284) | Nada: só o launcher original respondia a ele |

## Foco automático em um botão do controle

`com.fengmi.projector.imaging` (mantenha-o ativado) exporta aliases de atividade para suas telas, todos apontando
para `.access.ImagingFeatureActivity`:

| Alias | Ação | Abre |
|---|---|---|
| `.alias.FocusActivity` | `com.fengmi.projector.imaging.action.START_FOCUS` | Foco automático (自動對焦中…), depois Esquerda/Direita fazem o ajuste fino e Voltar o fecha |
| `.alias.AutoKeystoneActivity` | `...action.START_AUTO_KEYSTONE` | Trapézio automático (não testado) |
| `.alias.KeystoneActivity` | `...action.START_KEYSTONE` | Trapézio manual (não testado) |

Os aliases são exportados sem permissão, e a atividade escolhe a tela pelo alias, então o
`app_keys` do launcher consegue abrir um deles só pelo componente. Em
`launcher/app/src/main/res/values/config.xml`, para fazer o botão de apps executar o foco automático:

```xml
<string-array name="app_keys" translatable="false">
    <item>KEYCODE_ALL_APPS:com.fengmi.projector.imaging/.alias.FocusActivity</item>
</string-array>
```

depois `HOME_KEY_SERVICE=1 launcher/build-and-install.sh` (`-HomeKeyService` no Windows). Pressionado no controle
real, o botão de apps executou o foco automático a partir do Início e de dentro de um app.

O proprietário da segunda unidade trocou os botões: Início executa o foco automático, e o botão de apps vai para
o Início, o que o HomeKeyService faz sozinho para `KEYCODE_ALL_APPS` quando nenhuma entrada de `app_keys` o
reivindica:

```xml
<item>KEYCODE_HOME:com.fengmi.projector.imaging/.alias.FocusActivity</item>
```

No controle real, Início executou o foco automático a partir do Início e de dentro de um app, e o botão de apps
foi para o Início a partir de um app; depois de uma reinicialização o assistente estava vinculado de novo.
Voltar, Netflix e o botão de voz continuaram funcionando. Se o assistente for desligado (um force stop do
launcher faz isso), Início volta a ser o Início comum.

## Quanto custa

O HomeKeyService filtra teclas, e neste projetor um filtro de teclas vinculado impede que uma tecla de volume
mantida pressionada suba em rampa: um passo por pressionamento (as notas da primeira unidade em
[`debloat.txt`](../../../../examples/formovie-mprojm05/debloat.txt)). Na segunda unidade, com o assistente vinculado e `consume_volume_keys` true,
manter Volume + pressionado ainda movia um passo, então essa opção não traz a rampa de volta aqui. Uma
reinstalação sem `HOME_KEY_SERVICE=1` desliga o assistente: a rampa volta e o botão de apps volta a não fazer
nada. É a mesma troca do Mi Box S com este controle e a da
[nota sobre repetição de tecla](../../devices/tcl-55p71b-g09-key-repeat.md).

## Modos de imagem (terceira unidade, build `.1912`)

O menu Image Parameters do próprio projetor (Sport, Children, Standard, Movie, Showy, Custom) é um broadcast,
não uma atividade, e abre por cima de qualquer app com:

```bash
tools/tv.py 'am broadcast -a com.xiaomi.mitv.settings.DISPLAY_SETTINGS_POPUP -n com.formovie.gsettings/.ui.receiver.PatchwallPlayMenuReceiver'
```

Cima/Baixo e OK escolhem um modo; o foco começa em Sport, seja qual for o marcado. A escolha é guardada no
provedor de configurações da Formovie, legível com `tools/tv.py 'content query --uri content://fmsettings/system'`
como `display_picture_adjustment` (número do modo, depois cinco valores em 50 por padrão). Números de modo
vistos: Standard 1, Custom 2, Sport 3, Showy 4, Movie 7, Children 10. O prefixo `34:` é a fonte à qual o valor
pertence. Movie era a escolha de fábrica nesta unidade, e seu proprietário a achou avermelhada demais; Standard
ficou melhor na parede.

Duas limitações neste build:

- O bloco Image nas configurações da Formovie (`com.formovie.gsettings/.ui.activity.MainActivity`) trava com
  `ActivityNotFoundException`: ele inicia `com.formovie.fmsettings/.MainRootView`, um pacote que este firmware
  não tem (ele já não existia antes de qualquer debloat). Portanto, os controles deslizantes de Custom
  (saturação, temperatura de cor) não têm tela.
- A escrita no provedor via ADB é recusada: `content update` em `content://fmsettings/system` exige
  `fengmi.permission.WRITE_SETTINGS`. `display_color_adjustment` ("1.0 1.0 1.0") não pôde ser alterado.
