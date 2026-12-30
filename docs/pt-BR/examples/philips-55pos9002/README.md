> Tradução para o português do Brasil de [examples/philips-55pos9002/README.md](../../../../examples/philips-55pos9002/README.md). Em caso de divergência, prevalece a página em inglês.

# Philips 55POS9002/12 (TPM171E, Android TV 8.0)

Notas de um único aparelho, no firmware `TPM171E_R.107.001.143.000` (build 4718). A lista e o cabeçalho dela estão
em [`debloat.txt`](../../../../examples/philips-55pos9002/debloat.txt).

## Conectando

A Depuração USB sozinha abre o ADB na TCP 5555. O aviso "Allow USB debugging?" não apareceu no início: o
`tools/tv.py` chegou à etapa da chave pública RSA do handshake, mas nada apareceu na tela. Revogar as
autorizações de Depuração USB, desligar e ligar a depuração e apertar Início não bastaram. Um ciclo de energia na
tomada (não o modo de espera) fez o aviso aparecer, e então o `tools/tv.py` conectou. Este é o mesmo passo do
[65PUS8102](../../../../examples/philips-65pus8102/debloat.txt).

## Botão Netflix

O botão Netflix envia o scancode 632 (`key 632 NETFLIX` em `/system/usr/keylayout/TPV_MutilRC.kl`), que o
`org.droidtv.GlobalKey` transforma em um broadcast `NETFLIX_KEY`. Com a Netflix desativada, o botão não faz nada.
O `HomeKeyService` enxerga a tecla, então uma entrada `app_keys` por scancode a envia a outro aplicativo, a partir
do Início e de dentro de outros aplicativos:

```json
"app_keys": ["scan:632:org.jellyfin.androidtv"]
```

Instale com `HOME_KEY_SERVICE=1` (`-HomeKeyService` no Windows). O `InputKeyService` não é necessário; neste
aparelho, ele também tiraria o botão Source do menu de fontes da Philips, que funciona por conta própria. Com o
assistente vinculado, manter o volume para cima pressionado ainda fazia rampa.

## O teclado QWERTY do controle

O controle tem um teclado no verso. Quando é virado, a TV registra `KEYBOARD SIDE` e os scancodes
246/245 por infravermelho, e o controle se conecta como um teclado HID Bluetooth chamado `PHLRC`, que usa
`/system/usr/keylayout/TPV_SMTRC.kl` com um layout completo de letras. Neste aparelho, as teclas de letras não
enviaram nenhum evento nesse dispositivo (o `getevent` no nó dele ficou em silêncio durante a digitação), então
nada era digitado. Isso aponta para o pareamento do controle, não para os keymaps nem para o método de entrada. O
novo pareamento do controle fica em Configurações > Rede sem fio e redes > Controle remoto. Isso não foi causado
pela lista: ele já tinha parado de funcionar depois de uma atualização de firmware anterior.

## Uma entrada de acessibilidade obsoleta

`enabled_accessibility_services` já nomeava
`org.droidtv.nettvadvert/...AdvertisementImpressionAccessibilityService` antes de qualquer mudança, mas nenhum
pacote `org.droidtv.nettvadvert` está instalado neste firmware. A entrada não faz nada. Um assistente de teclas do
launcher é adicionado depois dela na mesma configuração.
