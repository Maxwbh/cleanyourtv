> Tradução para o português do Brasil de [docs/devices/tvision-hub.md](../../devices/tvision-hub.md). Em caso de divergência, prevalece a página em inglês.

# TVision Hub (SEI Robotics, S905X2): um relato de uma sessão com uma lista que funciona

Relato de [#577](https://github.com/Gathin23/cleanyourtv/issues/577): uma única sessão, resultados só do
mesmo dia. Por isso os sete pacotes são registrados aqui em vez de em `examples/` - o CONTRIBUTING pede alguns
dias de convivência com uma lista, e ninguém ainda reiniciou, colocou em espera nem restaurou esta.

## Identifique o aparelho

| Campo | Valor informado |
|---|---|
| Nome de varejo | TVision Hub (o dongle Google TV da T-Mobile) |
| Fabricante | SEI Robotics |
| SoC | Amlogic S905X2 |
| Android | Google TV, com uma camada da operadora T-Mobile |
| Fingerprint da build | não registrado no relato |

A linha de identidade é escassa de propósito: o relato não traz `ro.build.fingerprint`,
`ro.product.device` nem o nível de patch do Android, então compare os pacotes abaixo com a saída de
`dumpsys package` antes de aplicar qualquer coisa daqui a outra unidade TVision, e não presuma que
uma atualização OTA os tenha deixado no mesmo lugar.

## O que o dono desativou

Sete pacotes, com `pm disable-user --user 0`, na mesma sessão:

| Pacote | O que é |
|---|---|
| `com.nes.tvbugtracker` | rastreador de bugs |
| `com.nes.tv.bugreportsender` | envio de relatórios de bug |
| `com.google.android.tvrecommendations` | fileiras de recomendações |
| `com.sei.hitv.explore` | app de navegação de conteúdo da SEI |
| `com.google.android.videos` | Play Movies |
| `com.android.camera2` | app de câmera (o dongle não tem câmera) |
| `com.google.android.play.games` | Play Games |

Nada é desinstalado, então `tools/restore.sh` consegue devolver todos os sete. O relato não cita o
pacote da tela Início original: leia-o antes de desfazer uma transferência, porque o `restore.sh` precisa dele como
argumento de launcher em um aparelho cujo launcher original não seja `com.google.android.tvlauncher`:

```sh
TV_HOST=<hub ip> tools/venv/bin/python -I tools/tv.py \
  'cmd package resolve-activity -c android.intent.category.HOME'
```

## Home

O launcher foi compilado, instalado e confirmado como Início neste hub, com uma tela inicial limpa
depois - então a camada da operadora neste dongle não bloqueia uma tela Início de terceiros do jeito que algumas
builds de operadora fazem. O relato não diz se o `com.google.android.tungsten.setupwraith` precisou sair
primeiro (no onn 4K Pro do mesmo relato precisou, e o instalador desfez a transferência até que ele fosse
desativado), então verifique o dono da tela Início com `dumpsys activity activities | grep
mFocusedApp` após assumir, em vez de confiar na linha de sucesso do instalador.

## Duas peculiaridades de conexão

- **O ADB não conectou até o hub ser reiniciado.** Nada mudou do lado do computador; o mesmo
  `adb connect` funcionou depois de reiniciar.
- **A primeira execução da build travou na etapa de conexão com a TV do `launcher/build-and-install.sh`.** Um
  `adb disconnect` seguido de uma nova execução terminou normalmente. Se o script de build parar em um dongle
  Amlogic, desconecte e reconecte antes de tratar isso como falha de build.

## Limitações

Uma sessão, sem ciclo de reinicialização ou de espera, sem execução de restore, sem capturas de tela. Trate a
lista como um ponto de partida que foi visto funcionando uma vez.
