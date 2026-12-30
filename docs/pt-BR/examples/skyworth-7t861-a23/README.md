> Tradução para o português do Brasil de [examples/skyworth-7t861-a23/README.md](../../../../examples/skyworth-7t861-a23/README.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 7T861_A23 (Coocaa OS, Android 10)

Testado na Skyworth 7T861_A23 (MediaTek MT9638 / mt5872, Android 10, build `eng.nobody.20241225.120706`).

## Aviso de segurança: pacotes críticos a manter

> [!CAUTION]
> **Não desative nenhum destes pacotes críticos do sistema:**
> - **`com.skyworth.officehomepage`** e **`com.tianci.movieplatform`**: launchers originais do Modo Escritório e do Modo Padrão. O fluxo de boot do Coocaa OS depende rigidamente deles; desativar qualquer um faz a TV travar indefinidamente no logotipo de boot (a pilha de rede não inicia, o ADB cai).
> - **`com.loostone.tuning`**: ajuste de microfone e ponte do driver do HAL de áudio. Desativá-lo provoca estouros de tempo no autoteste do `AudioService`/HAL e travamentos no boot.
> - **`com.tianci.user`**: provedor de autenticação de usuário e de tokens, com fortes dependências de Binder IPC em daemons do framework do sistema.
>
> A recuperação exige entrar no Recovery Mode de hardware e fazer uma redefinição de fábrica ("Wipe data / factory reset"). Mantenha os quatro ativados o tempo todo.

## Debloat de telemetria e monitoramento em segundo plano

Mudar a TV para **办公模式 (Office Mode, Modo Escritório)** nas configurações nativas do sistema desliga na própria origem os feeds de streaming de vídeo, os banners de anúncio e o pré-carregamento em nuvem em segundo plano.

A [lista de debloat](../../../../examples/skyworth-7t861-a23/debloat.txt) desativa 5 pacotes por padrão:
- **`com.skyworth.device`**: informações do aparelho, envio de localização e SDK de análise SensorsData.
- **`com.tianci.de`**: daemons do Tianci Data Engine que escutam adições e atualizações de pacotes.
- **`com.tianci.ad`**: serviço de push em nuvem de publicidade da Tianci, que mantém conexões persistentes em segundo plano.
- **`com.coocaa.tvmanager`**: Coocaa TV Manager, que roda receptores em segundo plano de varredura de apps e de armazenamento/USB. Reative-o se os pendrives pararem de aparecer.
- **`com.coocaa.theme_package_ccos_nine`**: pacote de tema original do Coocaa OS (GoldenFaith); desnecessário ao usar o CleanYourTV.

Outros 12 pacotes opcionais (assistente de voz, microfone de karaokê, guia EPG, atualizador do sistema, lojas pré-instaladas e ferramentas de diagnóstico) continuam comentados em `debloat.txt` para um debloat seletivo:
- **Assistente de voz e microfone de karaokê**: `com.skyworth.angel.voice` (tecla de voz do controle / assistente de IA XiaoWei), `com.skyworth.microphone` (serviço complementar de karaokê e microfone externo; o `com.loostone.tuning` precisa continuar ativado para o áudio do sistema).
- **Guia EPG, atualizador e lojas pré-instaladas**: `com.coocaa.guide`, `com.coocaa.os.upgrade` (atualizador de firmware OTA; mantenha ativado se quiser atualizações do sistema), `com.coocaa.tvpitv`, `com.tianci.appstore`, `com.skyworth.skymarket`, `com.coocaa.app_browser`.
- **Ferramentas de diagnóstico e de fábrica**: `com.skyworth.performance.monitors`, `com.skyworth.testtime`, `com.skyworthdigital.stb.dataprovider`, `com.coocaa.factory`.

## Aplicar a lista de debloat (opcional)

Se você quiser explicitamente desativar a telemetria em segundo plano e as lojas não essenciais, descomente as respectivas linhas em [`debloat.txt`](../../../../examples/skyworth-7t861-a23/debloat.txt):

- **Aplicar a lista de debloat**:
  ```bash
  TV_HOST=<tv-ip> tools/disable.sh examples/skyworth-7t861-a23/debloat.txt
  ```
- **Restaurar a lista de debloat**:
  ```bash
  TV_HOST=<tv-ip> tools/restore.sh examples/skyworth-7t861-a23/debloat.txt
  ```

## Substituir o launcher da Home

No Coocaa OS, o launcher (tela inicial) original não pode ser substituído pelo seletor de Home padrão do Android sem causar loop de boot.
A sequência de troca mais limpa e segura:

1. **Mude primeiro para o Modo Escritório**: na TV, mude o modo da área de trabalho para **办公模式 (Office Mode)** nas configurações/menu nativos.
2. **Compile e instale o launcher**: compile com o ID de pacote da Coocaa (`com.coocaa.tvhome`) e instale o complemento `coocaa-home-shim`.
3. **Redirecione as propriedades da tela Início**: aponte `persist.service.model.*` diretamente para `com.coocaa.tvhome` (boot a frio direto) e `persist.service.homepage.*` para `com.ccos.tv.homepage` (despacho da tecla Início do controle).

Instruções detalhadas, observações de boot e comandos para desfazer as propriedades estão documentados em:
👉 [`docs/devices/skyworth-7t861-a23.md`](../../devices/skyworth-7t861-a23.md)

## A pílula Configurações do launcher

A pílula Configurações envia o intent padrão `android.settings.SETTINGS`. O app de configurações do próprio firmware pode ser
oferecido ao lado como **Configurações do fabricante** no menu do launcher: adicione
`com.skyworth.setting/com.skyworth.setting.module.main.MainProxyActivity` a `settings_fallback_components` em
`launcher/app/src/main/res/values/config.xml` e compile. Essa lista é lida apenas do `config.xml`, nunca do
`config.json` de um tema ([`themes/README.md`](../../themes/README.md), tabela Keys); na API 30 e posteriores, o pacote
também precisa estar em `<queries>` do launcher, e esta TV é Android 10, onde a visibilidade de pacotes não se aplica.
