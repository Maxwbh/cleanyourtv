> Tradução para o português do Brasil de [docs/devices/xgimi-z9x-dohko-android14.md](../../devices/xgimi-z9x-dohko-android14.md). Em caso de divergência, prevalece a página em inglês.

# XGIMI Z9X 4K (旗舰版) China, `horse_popular`: a tela Início original precisa continuar ativa

Uma unidade, China continental, lida no projetor pelo dono e publicada como
[#4478](https://github.com/Gathin23/cleanyourtv/issues/4478) em 2026-11-25. Isto registra o que aquela unidade
fez; nada aqui foi medido por este repositório, e não é uma lista de debloat.

**Não** é o aparelho de [`examples/xgimi-z9x-china`](../../../examples/xgimi-z9x-china/README.md). Aquela unidade
é `Product_raptor` / `snake_deep` no Android 12 `v6.13.113`, e o comando de instalação dela passa
`com.xgimi.home` para o `launcher/build-and-install.sh`, que o desativa. Mesmo nome comercial, placa, produto e
firmware diferentes: não aplique aquela lista aqui.

## Identifique este firmware

| Campo | Valor observado |
|---|---|
| Modelo comercial | XGIMI Z9X 4K (旗舰版), China continental |
| Fabricante / marca | `XGIMI` |
| `ro.product.model` / `.name` / `.device` | `XGIMI TV DOHKO` / `Product_dapeng` / `horse_popular` |
| Android / API | Android 14 / SDK 34, GMUI |
| Build | `v6.15.62` |
| Fingerprint | `XGIMI/Product_dapeng/horse_popular:14/UQ1A.240105.004.A1/v6.15.62:user/test-keys` |
| Home original | `com.xgimi.home` |
| Também reivindica a tela Início | `com.android.newsettings/com.xgimi.newsettings.base.FallbackHome` (priority -1000) |

## O sintoma: tela preta em toda inicialização a frio

Seguindo o [`PROMPT.md`](../PROMPT.md), o `com.xgimi.home` foi desativado e o launcher de referência virou a
Home, com `HOME_KEY_SERVICE` e `stock_home_redirect=com.xgimi.home`. Funcionou na hora. Depois disso, o
projetor só foi acordado da espera rápida da XGIMI com o botão de energia do controle, o que não reinicia, então
passaram cerca de três semanas até a primeira inicialização a frio de verdade, e essa inicialização, e todas as
seguintes, pararam no logo da XGIMI em fundo azul seguido de uma tela preta. O projetor nunca se conectou ao
Wi-Fi, então o ADB de rede ficou inacessível, e o modo de segurança não ajudou.

## Por quê: `com.xgimi.home` é a única Home que consegue iniciar antes de a inicialização terminar

Lido depois que o ADB foi alcançado por USB:

- `dumpsys user` informa `State: BOOTING` indefinidamente e `getprop sys.boot_completed` está vazio.
- A tarefa raiz de home existe, mas está vazia (`Task{… #1 type=home … sz=0}`), `mCurrentFocus` é null e nenhum
  processo de home está em execução.
- Enquanto o usuário está em `BOOTING`, o único candidato a HOME é
  `com.android.newsettings/com.xgimi.newsettings.base.FallbackHome` (priority -1000), que nunca inicia;
  `am start -a android.intent.action.MAIN -c android.intent.category.HOME` responde "unable to resolve".
- O `com.xgimi.home` é `DIRECT_BOOT_AWARE` nos `privateFlags`. É a única Home de verdade que consegue iniciar
  antes de a inicialização terminar; a `MainActivity` do launcher de referência não é. Com ele desativado, nada
  inicia a tela Início, então a inicialização nunca termina e o usuário 0 nunca sai de `BOOTING`.

Descartados pelo relato: criptografia (`ro.crypto.state=unsupported`), armazenamento (13 % de `/data` usado) e
um loop de falhas (`system_server` estável, buffer de falhas vazio). O `logd` é interrompido por este firmware,
então o `logcat` imprime apenas `Logcat read failure`.

```shell
$ dumpsys user | grep State:
    State: BOOTING
$ getprop sys.boot_completed
(empty)
$ cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
    com.android.newsettings/com.xgimi.newsettings.base.FallbackHome
$ dumpsys package com.xgimi.home | grep -o 'DIRECT_BOOT_AWARE'
DIRECT_BOOT_AWARE
```

## O caminho de volta, sem gravar firmware

`pm enable com.xgimi.home` e depois iniciar o HOME recuperaram o aparelho na hora:
`boot_completed=1`, `RUNNING_UNLOCKED`, Wi-Fi de volta, e duas inicializações a frio posteriores subiram
normalmente. Espere cerca de 20 segundos depois da mudança antes de reiniciar (o mesmo atraso de gravação que o
[`docs/TROUBLESHOOTING.md`](../TROUBLESHOOTING.md) descreve): uma reinicialização 3 s depois voltou com o pacote
ainda desativado (`enabled=3`).

```shell
TV_HOST=<tv ip> tools/tv.py 'pm enable com.xgimi.home'
TV_HOST=<tv ip> tools/tv.py 'am start -W -a android.intent.action.MAIN -c android.intent.category.HOME'
```

O motivo de o aparelho não responder nada pela rede é não ter endereço, não é não ter shell, então o
`adb connect` não tem nada a alcançar. Nesta unidade, `persist.sys.usb.config=adb` já estava definido, o que
faz a porta USB-A do projetor aparecer como um dispositivo ADB antes de o Wi-Fi subir e, como `ro.adb.secure`
não está sendo exigido aqui, sem chave: qualquer host que o enumere ganha um shell. É o mesmo aviso que o
`tools/disable.sh` imprime para um aparelho assim, não uma via de acesso com a qual planejar.

## Uma configuração que funciona nesta placa, com inicialização a frio verificada

- O `com.xgimi.home` continua ativo e permanece como o único HOME. Isso exigiu um build local do launcher sem o
  intent-filter de HOME da `MainActivity`: com os dois apps reivindicando o HOME, o seletor da própria XGIMI
  (`com.xgimi.xgimiframeworkui/.resolver.ResolverActivity`) abre na tela Início e ignora o `set-home-activity`.
- O launcher vem para a frente por meio do `HomeKeyService` e de `stock_home_redirect=com.xgimi.home`.
- O firmware bloqueia `BOOT_COMPLETED` para apps de terceiros: o histórico de broadcasts mostra `FAILURE` para
  todo receiver de manifesto fora de `com.xgimi.*`. Ele também descarta serviços de acessibilidade de terceiros
  na inicialização. O sistema ainda vincula o listener de notificações `GuardRevival` depois da inicialização,
  então fazê-lo recolocar o `HomeKeyService` na lista (com `WRITE_SECURE_SETTINGS` concedida) traz o launcher
  de volta. Um receiver que manteve `goAsync()` por cerca de 60 s teve o processo morto como ANR, então a
  reativação precisa ser rápida.
- Com o launcher original ativo, as Configurações da XGIMI
  (`com.android.newsettings/com.xgimi.newsettings.SettingService`) aparecem de novo; enquanto o
  `com.xgimi.home` estava desativado, esse serviço iniciava, mas não exibia nada.

## O que isto muda em qualquer projetor

Um projetor que só é acordado da espera rápida nunca é inicializado a frio, então uma mudança de Home pode
parecer certa por semanas. A verificação de reinicialização depois de uma mudança de Home precisa ser um
`reboot` de verdade ou desligar e ligar a energia, não espera e despertar.

O relato também pede um aviso no próprio `PROMPT.md`; as regras de segurança daquela página são do mantenedor,
então esta nota fica como registro.
