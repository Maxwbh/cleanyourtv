> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-aetp0-dofus.md](../../devices/xiaomi-mitv-aetp0-dofus.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-AETP0: lista de permissão do Início por nome de pacote

Testado no MiTV-AETP0 (`dofus`, Amlogic, cerca de 2 GB de RAM), Android 9 / API 28,
firmware `22.9.2.851`. O Início original é `com.mitv.tvhome/.MainActivityUserMode`.
Este é um registro apenas sobre o launcher (tela inicial); nenhuma lista de debloat foi aplicada.

## O que falhou e por quê

O APK padrão `com.gathin.tvhome` abria normalmente, mas, ao defini-lo como Início, era informado
`Success` enquanto o HOME continuava sendo resolvido para a Xiaomi. Desativar o Início da Xiaomi selecionou
`com.android.tv.settings/.system.FallbackHome`; reativar a Xiaomi restaurou o uso normal.
Um redirecionamento por acessibilidade funcionou na sessão atual, mas a entrada dele nos serviços ativados
foi removida na reinicialização.

A análise somente de leitura do framework deste aparelho mostrou que o `chooseBestActivity` mantém
os candidatos HOME do sistema ou os pacotes permitidos por `MitvSettings.isThirdpartyHomeAllowed`
antes de considerar a preferência salva. A consulta à lista de permissão compara o nome exato
do pacote e os sinalizadores de recurso, sem verificação de certificado de assinatura nessa consulta.
O XML genérico da central de segurança retornado pelo serviço de controle em nuvem da Xiaomi listava
`com.ts.launcher` em `third_party_home` e em `boot_autostart`.
O XML protegido no aparelho não pôde ser lido diretamente; são as verificações de instalação
e de Início a seguir, e não apenas a resposta da nuvem, que estabelecem a compatibilidade aqui.

## Compile e instale a identidade opcional

Use isto somente depois de verificar o comportamento e a lista de permissão do firmware específico.
Mantenha o launcher original ativado. Confira `pm path com.ts.launcher` primeiro:
se esse pacote já estiver instalado, pare em vez de sobrescrever outro aplicativo.
O ID alternativo pertence a outro aplicativo; mantenha este build de compatibilidade local
e espere um conflito de assinatura se o APK daquele aplicativo for instalado depois.

Na raiz do repositório, com os pré-requisitos normais de Java/SDK e Python instalados:

```bash
export TV_HOST=192.168.1.50
PY=tools/venv/bin/python
"$PY" -I tools/tv.py 'pm path com.ts.launcher'
"$PY" -I tools/tv.py 'cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME'
(cd launcher && ./gradlew assembleRelease -PlauncherApplicationId=com.ts.launcher)
"$PY" -I tools/b64push.py launcher/app/build/outputs/apk/release/app-release.apk /data/local/tmp/tvhome-allowlist.apk
"$PY" -I tools/tv.py 'pm install -r /data/local/tmp/tvhome-allowlist.apk'
"$PY" -I tools/tv.py 'am start -W -n com.ts.launcher/com.gathin.tvhome.MainActivity'
```

Depois de inspecionar a nova tela, selecione e verifique o Início:

```bash
"$PY" -I tools/tv.py 'cmd package set-home-activity --user 0 com.ts.launcher/com.gathin.tvhome.MainActivity'
"$PY" -I tools/tv.py 'cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME'
```

O componente esperado é `com.ts.launcher/com.gathin.tvhome.MainActivity`. O namespace
Java continua `com.gathin.tvhome`, então `com.ts.launcher/.MainActivity` está incorreto.
Os scripts normais de instalação/tema/restauração ainda apontam para `com.gathin.tvhome`; use estes
comandos manuais para este build. A sobreposição de tema opcional dele vai em
`/sdcard/Android/data/com.ts.launcher/files/config.json`. A instalação original e
a configuração dela continuam separadas. Sem a propriedade do Gradle, os builds mantêm o
ID de aplicativo padrão.

## Validação e recuperação

O teste no aparelho usou os fontes do launcher 2.0 com o ID alternativo: a instalação,
a resolução do HOME padrão e o Início a partir das Configurações passaram, com o Início da Xiaomi ainda ativado
e nenhum serviço de acessibilidade do launcher ativado. Jellyfin e Synology DS Video foram
mantidos no dock. O dono confirmou que o substituto funcionou depois da reinicialização. O ADB
abriu brevemente durante a reinicialização e depois fechou, então a inspeção do primeiro plano após o boot não foi capturada.
O build dos fontes atuais é verificado separadamente no PR; ele não foi instalado como parte
daquele teste de reinicialização. Outras versões de firmware, a persistência após OTA e o uso diário prolongado
continuam não verificados.

Para restaurar o Início original registrado neste firmware:

```bash
"$PY" -I tools/tv.py 'pm enable --user 0 com.mitv.tvhome'
"$PY" -I tools/tv.py 'cmd package set-home-activity --user 0 com.mitv.tvhome/.MainActivityUserMode'
"$PY" -I tools/tv.py 'input keyevent KEYCODE_HOME'
"$PY" -I tools/tv.py 'cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME'
```

Reative o ADB em Account & Security se ele fechar na reinicialização. Iniciar diretamente a
`MainActivityUserMode` pelo shell exige a permissão `HOME_STATE` da Xiaomi; use a
tecla Início depois de restaurar a preferência. O procedimento bem-sucedido não exige root, mudanças de
propriedades, instalação de aplicativo de sistema nem remoção do Início original.

![Launcher com ID alternativo na TV testada](../../devices/xiaomi-mitv-aetp0-home.png)
