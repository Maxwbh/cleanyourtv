> Tradução para o português do Brasil de [examples/strong-leap-s3/README.md](../../../../examples/strong-leap-s3/README.md). Em caso de divergência, prevalece a página em inglês.

# Strong LEAP-S3 (Skyworth YDA, Google TV 14)

Um set-top box da mesma família de firmware Skyworth do [`wanbo-x5-pro`](../../../../examples/wanbo-x5-pro/debloat.txt), no build
`C3.0.12`, e mantido durante as atualizações `C3.0.13` e `C3.0.14`. A ordem que evita uma tela preta, os keycodes do controle e o que foi mantido estão na
[nota do aparelho](../../devices/strong-leap-s3.md); a lista aqui é o que foi aplicado e usado no dia a dia.
A mesma nota tem um [acompanhamento de sessão única do LEAP-S3+](../../devices/strong-leap-s3.md#acompanhamento-do-leap-s3-google-tv-14)
que cobre a passagem de Home em etapas e a configuração do controle dele, não uma lista de vários dias.

- `debloat.txt`: 10 pacotes, incluindo `setupwraith` e `launcherx`. A unidade do autor também tem o Assistente,
  o receptor Cast e o app oficial do YouTube desligados por escolha (13 no total); esses três não estão listados.
- `config.json`: o botão de engrenagem do controle envia `KEYCODE_NOTIFICATION` (83), então ele abre as
  Configurações depois que o `launcherx` some. O botão YouTube do controle envia `KEYCODE_STEM_2` (266):
  adicione `"app_keys": ["266:<your YouTube replacement package>"]` para apontá-lo para o app que você usa.
- O `HomeKeyService` precisa estar ativado para esses dois botões, e uma tecla injetada com
  `adb shell input keyevent` não chega a ele: teste com o controle de verdade.
- Sem botão físico de reset. Pareie a Depuração sem fio antes de desativar qualquer coisa.
