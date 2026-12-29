> Tradução para o português do Brasil de [docs/devices/philips-55pus7150.md](../../devices/philips-55pus7150.md). Em caso de divergência, prevalece a página em inglês.

# Philips 55PUS7150 (QV151E, Android TV 5.1.1): limites do controle de pacotes e comportamento da tela inicial

Este é o relato de um dono sobre uma TV, **não uma lista de debloat testada**. O relato identifica o aparelho como um Philips
55PUS7150; ele não registra um sufixo regional. O software corresponde ao do Philips 55PUK7100/12 de 2015 documentado
na [nota sobre a unidade relacionada](philips-55puk7100.md), mas os resultados daquele aparelho são indicados separadamente abaixo.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Philips `55PUS7150` (sufixo regional não registrado) |
| Modelo / dispositivo Android | `QV151E` / `QV151E` |
| Fingerprint informado | `PHILIPS/QV151E/QV151E:5.1.1/LMY48N/0538219` |
| Android / API | 5.1.1 / 22 (`LMY48N`) |
| Tela inicial original | `com.google.android.leanbacklauncher` |
| Segurança do ADB | `ro.adb.secure=1` |

## O que foi verificado no 55PUS7150

- `pm disable-user` falhou com a mesma `SecurityException` vista no 55PUK7100/12 relacionado; `pm list
  packages -d` continuou vazio.
- A TV tinha 134 pacotes no total: 118 de sistema e 16 de terceiros, incluindo SVT Play, Facebook e pacotes
  da loja de apps da Philips chamados `org.droidtv.nettvapp*`.
- O dono usou as Configurações para desativar seis pacotes em segundo plano e depois reativou um; cada estado foi conferido
  com `pm list packages -d`, e a tela inicial continuou no `leanbacklauncher`. Essas mudanças históricas não são
  recomendadas: elas incluíam pacotes `com.android.*`, que as regras de segurança atuais do repositório protegem.
- As fileiras de recomendações da tela inicial original vinham do SVT Play (sete cartões, com pôsteres em `dumpsys notification`) e
  do `org.droidtv.leanbackcustomizer` (a fileira App Gallery, de três blocos). Desativar as notificações do SVT Play removeu
  a fileira dele. O controle de notificação do LeanbackCustomizer, assinado pela Philips, estava acinzentado, assim como Disable para
  `nettvrecommender`, `nettvadvert` e `sticker`, então a fileira App Gallery permaneceu.

TV ao vivo, entradas HDMI e uma reinicialização após essas mudanças não foram verificadas neste 55PUS7150. Não houve
validação de vários dias. Não trate este relato nem o procedimento da unidade relacionada como uma lista de debloat reutilizável.

## Limites do procedimento da unidade relacionada

O [relato do Philips 55PUK7100/12 relacionado](philips-55puk7100.md) descreve o mesmo software QV151E, mas o
procedimento passo a passo de desativação de pacotes dele não é reproduzido aqui: ele inclui desativar pacotes do Android que
as regras de segurança atuais do repositório protegem. As observações dele sobre apps de streaming, TV ao vivo, HDMI, teclas do controle e
outros comportamentos de pacotes não foram verificadas neste 55PUS7150.

O launcher (tela inicial) de referência não pode ser instalado: o Android 5.1.1/API 22 está abaixo do `minSdk` 26 dele. O relato do
55PUK7100/12 relacionado diz que o FLauncher (`me.efesser.flauncher`, `minSdk` 21) foi instalado e rodou lá, mas não pôde
se tornar a tela inicial; esse comportamento não foi verificado separadamente no 55PUS7150.

O relato não verificou TV ao vivo, HDMI nem o comportamento na reinicialização após as mudanças de pacotes. Também não verificou
o fechamento do ADB após essas mudanças. Quando a manutenção terminar, desligue a Depuração USB, revogue as autorizações,
reinicie, e então `tools/venv/bin/python -I tools/adb-closed.py <tv ip>` precisa informar a porta 5555 fechada.
