> Tradução para o português do Brasil de [docs/devices/sony-bravia-4k-vh22-settings-key.md](../../devices/sony-bravia-4k-vh22-settings-key.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA 4K VH22: tecla Configurações do controle sem um assistente que filtra teclas

Este é um relato de um proprietário de 2026-10-26, com releitura em 2026-10-27. Não é uma lista de debloat
nem uma opção do launcher upstream. Ele registra uma sobreposição de layout de teclado que dá uma função de
novo à tecla Configurações do controle em um aparelho onde o `HomeKeyService` quebra a repetição do volume
mantido pressionado ([#1680](https://github.com/Gathin23/cleanyourtv/issues/1680)).

## Firmware observado

| Campo | Valor observado |
|---|---|
| Fabricante | `Sony` |
| Modelo Android | `BRAVIA 4K VH22` |
| Dispositivo | `BRAVIA_VH22` (firmware da UE) |
| Android / API | `12` / `31` |
| Build do firmware | `BRAVIA_VH22_EU-user 12 STT2.230505.001.S136 682241 release-keys` |
| Controle | `SONY TV VRC 001`, fabricante `054c`, produto `0x0eae` (Bluetooth) |

O modelo comercial não foi registrado. O launcher (tela inicial) é o CleanYourTV v3.0.0 como Início, sem
nenhum serviço de acessibilidade ativado.

## O problema que isto contorna

Com o `HomeKeyService` vinculado, manter o Volume pressionado neste aparelho move um passo em vez de subir
continuamente, como na [#1680](https://github.com/Gathin23/cleanyourtv/issues/1680) e na
[seção sobre repetição de teclas](../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir)
do guia de solução de problemas; a issue também relata que `consume_volume_keys` não ajuda. Com o
assistente desligado, o volume volta a subir continuamente, mas a tecla Configurações não faz nada.

## A sobreposição

O Android permite que um app forneça layouts de teclado extras, e um layout do tipo `OVERLAY` muda só as
teclas que ele cita. Este transforma a tecla Configurações em `CALENDAR`; o Android então envia
`APP_CALENDAR`, ao qual uma pequena activity responde abrindo as Configurações. Nenhuma tecla passa por um
app, então o filtro de entrada fica desligado.

O arquivo de layout (`res/raw/settings_key.kcm`):

```text
type OVERLAY
map key 646 CALENDAR
map key usage 0x000c0586 CALENDAR
```

O scancode 646 e o usage HID `0x000c0586` são a tecla Configurações deste controle; confira os seus com
`getevent -t` antes de copiá-los: o código é o hexadecimal depois de `0001` na linha do toque, em decimal
(`0286` é 646), e o usage é o valor na linha `0004` (`MSC_SCAN`) acima dela. O `-l` imprimiria o nome da
tecla no lugar desse código, o que nenhuma linha de `.kcm` aceita.

O app provedor precisa de dois componentes e de nenhuma permissão:

- um receiver para `android.hardware.input.action.QUERY_KEYBOARD_LAYOUTS` com metadata
  `android.hardware.input.metadata.KEYBOARD_LAYOUTS` apontando para um arquivo XML que lista o layout acima
  (`<keyboard-layout android:name="settings_key" ...>`);
- uma activity com `Theme.NoDisplay` para `MAIN` + `DEFAULT` +
  `APP_CALENDAR` que inicia `Settings.ACTION_SETTINGS` e encerra.

## Selecionando o layout

O layout precisa ser selecionado para o controle. Aqui a seleção foi feita como `shell` com um pequeno dex
executado via `app_process`. Ele chama os métodos públicos do `IInputManager` com o
`InputDeviceIdentifier` do controle (descriptor, vendor, product):

```text
addKeyboardLayoutForInputDevice(identifier, "<package>/<package>.<Receiver>/settings_key")
setCurrentKeyboardLayoutForInputDevice(identifier, same descriptor)
```

```sh
adb push layoutctl.dex /data/local/tmp/
adb shell 'CLASSPATH=/data/local/tmp/layoutctl.dex app_process / LayoutCtl apply'
```

Nenhum arquivo do sistema é gravado. `getCurrentKeyboardLayoutForInputDevice` leu o layout de volta no dia
seguinte.

Para desfazer: `removeKeyboardLayoutForInputDevice` com os mesmos argumentos e depois desinstale o app
provedor.

**Pegadinha:** logo após a inicialização, o controle Bluetooth não é um dispositivo de entrada até que uma
tecla seja pressionada, então um passo de configuração precisa pedir um toque de tecla primeiro, ou não vai
encontrar o controle.

## O que o proprietário verificou

No controle físico:

- As Configurações abrem a partir da tela inicial e do YouTube.
- O Volume mantido pressionado sobe continuamente.
- O mapeamento sobreviveu a uma reinicialização.

Um segundo proprietário de VH22 na [#1680](https://github.com/Gathin23/cleanyourtv/issues/1680)
usou a mesma ideia também para a tecla TV e relata que ela se manteve após uma espera/despertar e uma
reconexão do controle.

Em uma VH2 (XR-55X90JK, firmware latino-americano), a mesma sobreposição trouxe de volta a tecla Apps, que
não faz nada depois que o launcherx é desativado; veja a
[nota sobre as teclas do controle da VH2](sony-bravia-4k-vh2-remote-keys.md).

## O que isto não corrige

- Só as teclas citadas na sobreposição mudam. Todo o resto que o `HomeKeyService` tratava continua sem
  tratamento.
- Ele reserva a categoria Calendar: um app de calendário de verdade disputaria a tecla e o Android mostraria
  um seletor.
- O layout é selecionado por dispositivo de entrada. Espera/despertar, um controle pareado de novo ou novo e
  atualizações de firmware não foram testados nesta unidade.
- O app provedor e o dex são compilados a partir do código-fonte pelo proprietário; nada é distribuído
  aqui.

Este relato omite endereços de rede, números de série, IDs do Android e dados de conta.
