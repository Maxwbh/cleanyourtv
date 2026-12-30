> Tradução para o português do Brasil de [docs/devices/skyworth-7t861-a23.md](../../devices/skyworth-7t861-a23.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 7T861_A23 (MediaTek MT9638, Coocaa OS no Android 10): debloat, shim de Início personalizado e segurança da inicialização

Relato de um proprietário sobre uma televisão Skyworth 7T861_A23 do mercado chinês rodando Coocaa OS no
Android 10. A lista de pacotes de debloat desta unidade está em [`examples/skyworth-7t861-a23/debloat.txt`](../../../examples/skyworth-7t861-a23/debloat.txt)
e a configuração do launcher (tela inicial) em [`examples/skyworth-7t861-a23/config.json`](../../../examples/skyworth-7t861-a23/config.json).

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo | `7T861_A23` |
| Produto / dispositivo | `mt9638` (`mt5872`) |
| Fabricante | `skyworth` |
| Android / API | `10` / `29` |
| Build display id | `QQ2A.200305.004.A1 release-keys` / `eng.nobody.20241225.120706` |
| ABIs de aplicativos | `armeabi-v7a, armeabi` (userspace de 32 bits) |
| `ro.adb.secure` | `0` |
| `service.adb.tcp.port` | `5555` |
| Início original | `com.skyworth.officehomepage` (OfficeMode) / `com.tianci.movieplatform` |
| Entradas de TV e gerenciador de fontes | `com.skyworth.tv` |

A porta 5555 abre por Wi-Fi sem aviso de pareamento (`ro.adb.secure=0`). `persist.service.adb.enable=1` e `persist.sys.openadb=1` mantêm o ADB por rede aberto entre reinicializações.

---

## Aviso de segurança: pacotes críticos a manter

> [!CAUTION]
> **Não desative nenhum destes pacotes críticos do sistema:**
> - **`com.skyworth.officehomepage`** & **`com.tianci.movieplatform`**: launchers originais do Office Mode (modo escritório) e do modo padrão. O fluxo de inicialização do Coocaa OS depende rigidamente deles; desativar qualquer um faz o sistema travar indefinidamente no logo de inicialização (a pilha de rede não sobe, o ADB cai).
> - **`com.loostone.tuning`**: ajuste de microfone e ponte do driver da HAL de áudio. Desativá-lo provoca timeouts no autoteste do `AudioService`/HAL e travamentos na inicialização.
> - **`com.tianci.user`**: provedor de autenticação de usuário e token, com fortes dependências de Binder IPC em daemons do framework do sistema.
>
> A recuperação exige entrar no modo Recovery por hardware e fazer uma redefinição de fábrica ("Wipe data / factory reset"). **Mantenha os quatro ativados o tempo todo.**

---

## Verificação do debloat: persistência após reinicialização a frio

Os pacotes em [`examples/skyworth-7t861-a23/debloat.txt`](../../../examples/skyworth-7t861-a23/debloat.txt) removem telemetria, daemons de anúncios, serviços de push da loja de apps e ferramentas de fábrica em segundo plano.

### Recomendado: debloat zero com o Office Mode nativo

> [!TIP]
> **O debloat é opcional neste firmware.**
> Se a TV for colocada em **办公模式 (Office Mode)** nas configurações nativas do sistema, o Coocaa OS suprime internamente todas as recomendações de streaming de vídeo, os banners de anúncios e o pré-carregamento de nuvem em segundo plano.
>
> Configurar o CleanYourTV no Office Mode nativo produz uma inicialização a frio instantânea, com **nenhuma tela de carregamento nativa** ("正在准备..."), deixando todos os pacotes do sistema totalmente intactos (`pm list packages -d` continua vazio), o que elimina qualquer risco de travamento na inicialização.

### Verificados como seguros para desativar (16 pacotes)

- **Telemetria e diagnóstico (4)**:
  `com.skyworth.performance.monitors`, `com.skyworth.testtime`, `com.skyworthdigital.stb.dataprovider`, `com.skyworth.device`
- **Anúncios e push do fabricante (4)**:
  `com.coocaa.tvmanager`, `com.coocaa.guide`, `com.tianci.de`, `com.tianci.ad`
- **Lojas e streaming pré-instalados (4)**:
  `com.coocaa.tvpitv`, `com.tianci.appstore`, `com.skyworth.skymarket`, `com.coocaa.app_browser`
- **Assistente de voz e microfone externo (2)**:
  `com.skyworth.angel.voice` (botão de voz do controle / assistente de IA XiaoWei), `com.skyworth.microphone` (app complementar de karaokê e microfone externo)
- **Temas originais e fábrica (2)**:
  `com.coocaa.theme_package_ccos_nine`, `com.coocaa.factory`

### Precisam continuar ativados (linhas vitais críticas do sistema)

| Pacote | Função / por que precisa continuar ativado |
|---|---|
| `com.skyworth.officehomepage` | Início original do Office Mode; desativá-lo quebra a cadeia de inicialização do sistema e trava indefinidamente no logo de inicialização |
| `com.tianci.movieplatform` | Base do Início original do modo padrão; dependência fixa da cadeia de inicialização, desativá-lo causa um travamento fatal na inicialização no logo COOCAA/SKYWORTH |
| `com.loostone.tuning` | Ajuste de microfone Loostone e ponte do driver da HAL de áudio; desativá-lo causa timeout do AudioService / HAL durante a inicialização |
| `com.tianci.user` | Serviço de conta de usuário e autenticação do Coocaa; dependência de Binder IPC do framework |
| `com.skyworth.tv` | Troca de entrada entre HDMI, AV e sintonizador de TV; ajustes de imagem e som |
| `com.tianci.localmedia` | Reprodutor de mídia USB integrado e acesso ao armazenamento local |

---

## Substituindo o Início: o mecanismo de inicialização e da tecla Início do Coocaa OS

O Coocaa OS não usa o seletor de atividades padrão do Android com `Intent.CATEGORY_HOME`.
Para uma inicialização a frio sem interrupções e sem sobreposições de transição nativas, siga esta sequência de
configuração:

### Passo 0: mude para o Office Mode nas Configurações da TV

Antes de instalar o CleanYourTV ou redirecionar propriedades, mude a área de trabalho da televisão para **办公模式 (Office Mode)** usando o controle remoto nas configurações/menu nativos do sistema. Isso garante que o firmware registre `OfficeMode` como a cena ativa no banco de dados persistente, silenciando o mecanismo de recomendação de vídeos.

### Passo 1: compile o launcher com o ID de pacote do Coocaa

Compile o launcher com o ID de aplicativo do Coocaa para que o gerenciador de processos o reconheça como um pacote OEM privilegiado:

```bash
cd launcher
./gradlew assembleRelease -PlauncherApplicationId=com.coocaa.tvhome
```

### Passo 2: instale o launcher e o coocaa-home-shim

Instale o launcher compilado e o complemento `coocaa-home-shim` (`com.ccos.tv.homepage`), que faz a ponte entre o despacho de Início do Coocaa OS e a atividade do CleanYourTV. O shim não faz parte deste repositório: é um projeto próprio, [coocaa-home-shim](https://github.com/VincentYe123/coocaa-home-shim), cuja página de releases traz o APK (ou compile-o a partir do código-fonte). O `tools/tv.py` não instala nada por conta própria, então um APK é enviado com o `tools/b64push.py` e o próprio `pm install` da TV o executa, como o [`examples/skyworth-7s60-a5`](../../../examples/skyworth-7s60-a5/README.md) faz no mesmo sistema:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/b64push.py launcher/app/build/outputs/apk/release/app-release.apk /data/local/tmp/tvhome.apk
TV_HOST=<tv ip> tools/tv.py 'pm install -r /data/local/tmp/tvhome.apk; rm -f /data/local/tmp/tvhome.apk'
TV_HOST=<tv ip> tools/venv/bin/python -I tools/b64push.py coocaa-home-shim.apk /data/local/tmp/shim.apk
TV_HOST=<tv ip> tools/tv.py 'pm install -r /data/local/tmp/shim.apk; rm -f /data/local/tmp/shim.apk'
TV_HOST=<tv ip> tools/tv.py 'cmd appops set com.ccos.tv.homepage SYSTEM_ALERT_WINDOW allow'
```

> [!NOTE]
> No Android 10, a restrição de início de atividades em segundo plano exige conceder a permissão `SYSTEM_ALERT_WINDOW` ao `com.ccos.tv.homepage` (`cmd appops set com.ccos.tv.homepage SYSTEM_ALERT_WINDOW allow`) para que o shim consiga trazer o CleanYourTV para o primeiro plano de forma confiável quando o botão Início do controle físico for pressionado de dentro de apps em segundo plano.

### Passo 3: redirecione as propriedades de Início do Coocaa (inicialização a frio direta + despacho da tecla do controle)

O Coocaa OS usa um mecanismo de despacho de Início de duas vias, regido por `/system/etc/bootintent.xml` no `system_server`:
- **Prioridade na inicialização a frio (`modelhome`)**: ao iniciar o sistema, o `sky_launcher` avalia `modelhome` primeiro:
  ```xml
  <home name="modelhome" relation="and" propcomp="persist.service.model.pkg/persist.service.model.cls">
      <prop name="persist.service.model.pkg" type="exists"></prop>
      <prop name="persist.service.model.cls" type="exists"></prop>
  </home>
  ```
  Apontar `persist.service.model.*` diretamente para o CleanYourTV (`com.coocaa.tvhome/com.gathin.tvhome.MainActivity`) permite que o `system_server` abra o CleanYourTV direto na inicialização, sem exibir layouts de área de trabalho OEM nem disparar telas de carregamento intermediárias "正在准备...".
- **Despacho da tecla Início do controle físico (`persist.service.homepage.*`)**: quando apps de terceiros estão rodando, os toques no botão Início do controle são encaminhados para `persist.service.homepage.*`. Apontar essas propriedades para `com.ccos.tv.homepage` permite que o `coocaa-home-shim` devolva o foco ao CleanYourTV instantaneamente.

Aplique as propriedades usando o `tools/tv.py`:

```bash
# 1. Cold boot: launch CleanYourTV directly via modelhome
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.model.pkg com.coocaa.tvhome'
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.model.cls com.gathin.tvhome.MainActivity'
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.model.name CleanYourTV'

# 2. Remote Home key: dispatch through shim
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.homepage.pkg com.ccos.tv.homepage'
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.homepage.cls com.ccos.tv.homepage.LaunchActivity'
```

> [!TIP]
> Definir `persist.service.model.name` como `CleanYourTV` substitui o identificador nativo do modo da área de trabalho. Nas Configurações do sistema, "系统模式 (System Mode)" aparecerá sem seleção, o que impede o sistema de disparar automaticamente os atrasos de inicialização de modo do OEM.

---

## Comportamento na inicialização a frio

Após uma inicialização a frio (energia desconectada e restabelecida):
- O `system_server` do Coocaa OS casa `modelhome` a partir de `/system/etc/bootintent.xml` e abre `com.coocaa.tvhome.MainActivity` diretamente.
- Inicia no CleanYourTV sem interrupções, com nenhuma tela de carregamento intermediária ("正在准备...") e nenhum flash da área de trabalho.
- `dumpsys window | grep mCurrentFocus` se estabiliza diretamente em:
  ```text
  mCurrentFocus=Window{... u0 com.coocaa.tvhome/com.gathin.tvhome.MainActivity}
  ```
- Os toques no botão Início do controle físico voltam imediatamente ao CleanYourTV, sem atraso nem tremulação.
- A porta ADB 5555 reconecta sem problemas por Wi-Fi.

---

## Como desfazer: restaurar o Início original

Para restaurar as propriedades originais de despacho da área de trabalho da TV:

```bash
# 1. Restore Coocaa Home system properties to stock components
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.homepage.pkg com.tianci.movieplatform'
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.homepage.cls com.coocaa.homepage.vast.HomePageActivity'
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.model.pkg com.skyworth.officehomepage'
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.model.cls com.skyworth.officehomepage.view.HomepageActivity'
TV_HOST=<tv ip> tools/tv.py 'setprop persist.service.model.name OfficeMode'
TV_HOST=<tv ip> tools/tv.py 'cmd appops set com.ccos.tv.homepage SYSTEM_ALERT_WINDOW default'

# 2. Launch stock desktop
TV_HOST=<tv ip> tools/tv.py 'am start -n com.skyworth.officehomepage/.view.HomepageActivity'
```

Se for remover completamente o launcher personalizado e o shim:

```bash
TV_HOST=<tv ip> tools/tv.py 'pm uninstall com.coocaa.tvhome'
TV_HOST=<tv ip> tools/tv.py 'pm uninstall com.ccos.tv.homepage'
```

---

## Entradas e troca de fonte

O `com.skyworth.tv` gerencia as fontes de entrada HDMI, AV e sintonizador de TV, além dos ajustes de imagem. Mantenha-o ativado.
No `config.json`:
- `"show_inputs_pill": true`
- `"coocaa_sources": true`

Isso faz a pílula Inputs da barra superior abrir diretamente o seletor de fontes nativo da Skyworth.
