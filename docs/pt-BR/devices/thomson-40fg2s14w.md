> Tradução para o português do Brasil de [docs/devices/thomson-40fg2s14w.md](../../devices/thomson-40fg2s14w.md). Em caso de divergência, prevalece a página em inglês.

# Thomson 40FG2S14W (Expressluck `nagata`, placa CVTE, Android TV 14): o launcher roda, a tela Início continua com o Google TV

Duas sessões ADB relatadas por um proprietário em uma unidade: a primeira
([#1035](https://github.com/Gathin23/cleanyourtv/issues/1035)) instalou e rodou o launcher (tela inicial),
a segunda ([#1350](https://github.com/Gathin23/cleanyourtv/issues/1350)) fez as verificações de
inicialização somente leitura abaixo e não mudou nada. O launcher substituto instalou e abriu, e o dock de
cinco apps e a navegação pelo D-pad funcionaram. O que não funcionou foi a Home: nesta placa, a tela Início
continua com o Google TV enquanto o launcher original estiver ativado, que é o estado que a regra da CVTE
pede. Esta **não é uma lista de debloat testada** (seis pacotes de privacidade e feedback foram desativados
e relidos depois de uma reinicialização, e não se seguiram vários dias de uso) e também não é um perfil de
Home testado.

| Campo | Valor observado |
|---|---|
| Modelo comercial | Thomson `40FG2S14W`, string de modelo do Android `Thomson TV` |
| Fabricante / ODM | Expressluck (placa CVTE), dispositivo `nagata` |
| Sistema | Android TV 14 (SDK 34) |
| Firmware | build `UKNV.260317.001` |
| Home original | `com.google.android.apps.tv.launcherx` |
| Componentes CVTE | `com.cvte.tv.at` presente, então a placa conta como CVTE para a [regra no PROMPT.md](../PROMPT.md), embora o launcher original seja do Google |

## Home

- `cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity` imprimiu `Success`, e o
  resolvedor de Home ainda selecionou `com.google.android.apps.tv.launcherx`: apertar Início abria o Google
  TV.
- Desativar `com.google.android.tungsten.setupwraith` sozinho não mudou isso; o resolvedor ainda escolheu o
  `launcherx`. (Antes de desativar esse pacote em qualquer aparelho Google TV, leia
  `dumpsys wifi | grep -o 'cname=[^ ]*'`: uma rede salva na primeira configuração pertence a ele e vai
  embora junto.)
- A função Home do sistema informava `com.gathin.tvhome` enquanto a tecla Início ainda abria o Google TV,
  então o detentor da função não é o resolvedor. O que a tela Início faz é
  `cmd package resolve-activity --brief -a android.intent.action.MAIN -c
  android.intent.category.HOME`, que também é o que o guarda de Home de `tools/disable.sh` lê.
- A troca em si não está quebrada neste firmware: `launcher/build-and-install.sh`, que inicia o novo
  launcher e desativa o original, de fato deixou o launcher como a tela Início resolvida. Em uma placa CVTE sem
  perfil testado, o launcher original permanece ativado ([o aparelho JVC que travou na animação de
  inicialização sem ADB, #741](../TROUBLESHOOTING.md)), então o `setupwraith` e o launcher original foram
  ambos reativados e a tela Início voltou para o Google TV.
- As duas verificações do [TROUBLESHOOTING.md](../TROUBLESHOOTING.md) que decidem se o launcher original
  pode ser desativado sem uma inicialização que nunca termina foram feitas depois
  ([#1350](https://github.com/Gathin23/cleanyourtv/issues/1350),
  [abaixo](#as-duas-verificações-de-inicialização-feitas-depois)). Elas respondem a metade do fallback (esta placa tem dois),
  não a metade da tela Início antes do desbloqueio, e a inicialização em si ainda não foi tentada nesta placa.
  Trate o aparelho como apenas debloat.

## As duas verificações de inicialização, feitas depois

Uma sessão posterior no mesmo aparelho ([#1350](https://github.com/Gathin23/cleanyourtv/issues/1350)) fez
as duas verificações somente leitura que o [item sobre CVTE](../TROUBLESHOOTING.md) pede, e não mudou nada
na TV: nenhum fallback foi aberto, o launcher original não foi desativado e nenhuma troca foi tentada.

`cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME`
respondeu cinco activities HOME nesta placa:

| Activity HOME | Prioridade |
|---|---|
| `com.google.android.apps.tv.launcherx/.home.HomeActivity` | 2 |
| `com.google.android.tungsten.setupwraith/.RecoveryActivity` | 1 |
| `com.gathin.tvhome/.MainActivity` | 0 |
| `com.express.at.factory.factorymanager/.FallbackHome` | -999 |
| `com.android.tv.settings/.system.FallbackHome` | -1000 |

Então esta placa não é um dos aparelhos sem fallback: o gerenciador de fábrica do ODM e o TvSettings da
plataforma declaram um cada. O launcher original também tem a maior prioridade HOME dos cinco, que é o que
as tentativas de `set-home-activity` acima encontraram.

`dumpsys package com.gathin.tvhome | grep -o "[A-Z_]*DIRECT_BOOT_AWARE"` imprimiu
`PARTIALLY_DIRECT_BOOT_AWARE`, duas vezes. Essa é a resposta para o pacote, não para a activity em que a
Home começa: no manifesto do launcher, o `HomeKeyService` é o único componente marcado
`android:directBootAware="true"`, e `com.gathin.tvhome/.MainActivity` não está marcada, então a linha não
diz se a tela Início pode iniciar antes do primeiro desbloqueio.

O que aquela sessão deixa em aberto é a inicialização de que trata a regra da CVTE: com o launcher
original desativado, este aparelho termina de inicializar, e a tela Início sobrevive à próxima reinicialização?
Nenhuma das duas foi tentada, então o aparelho continua apenas debloat.

Apenas debloat não é o mesmo que inutilizável. O proprietário relata depois
([#1350](https://github.com/Gathin23/cleanyourtv/issues/1350), 24 de outubro de 2026) que o uso normal do
launcher neste aparelho, com o launcher original mantido ativado, funciona: ele abre e roda, e a tela Início ainda
vai para o Google TV. Nenhuma das activities `FallbackHome` foi aberta para isso e uma inicialização com o
launcher original desativado ainda não foi tentada, então esse relato diz que a configuração apenas com
debloat é utilizável no dia a dia, não que a troca seja segura aqui.

## Desativados e relidos depois de uma reinicialização

`pm disable-user --user 0`, relidos depois de uma reinicialização, nada desinstalado:

- `tv.anoki.acr.anokiacroptin`: o reconhecimento automático de conteúdo da Anoki.
- `com.android.adservices.api`, `com.android.ondevicepersonalization.services`,
  `com.android.federatedcompute.services`: os serviços de anúncios e de ML no dispositivo do Privacy
  Sandbox do Android 14.
- `com.google.android.feedback`, `com.android.tv.feedbackconsent`: o enviador de relatórios de erro e a
  caixa de diálogo de consentimento da TV para ele.

## Mantidos ativados de propósito

Os apps de streaming do proprietário, o assistente de voz, o Chromecast, o Miracast e o atualizador de
firmware. Os seis pacotes acima são toda a mudança; esta nota não traz nenhuma lista além deles.

## O que esta nota não estabelece

- Uma unidade, um firmware, duas sessões: sem inicialização a frio, sem reinicialização depois das
  tentativas de Home, sem captura de tela e sem verificação de HDMI, TV ao vivo, transmissão (casting), voz
  ou controle físico.
- O resultado sobre a tela Início pertence à `UKNV.260317.001` em `nagata`. Uma placa cujo launcher original é
  `com.cvte.tv.launcher.*`, ou uma build posterior, pode trocar a tela Início de forma diferente, e um relato de
  proprietário em um aparelho assim merece uma seção aqui em vez de uma cópia deste parágrafo.
- Não há pasta em `examples/` para este modelo: uma lista precisa de vários dias de uso antes
  (CONTRIBUTING).
- O ADB foi desligado após a sessão.
