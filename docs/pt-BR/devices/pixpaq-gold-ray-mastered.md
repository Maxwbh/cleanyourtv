> Tradução para o português do Brasil de [docs/devices/pixpaq-gold-ray-mastered.md](../../devices/pixpaq-gold-ray-mastered.md). Em caso de divergência, prevalece a página em inglês.

# Projetor Pixpaq Gold Ray-Mastered Edition

Notas de configuração de uma única unidade, de outubro de 2026, não uma lista de debloat testada. Nenhum pacote
foi desativado. O launcher de referência não foi testado: o dono escolheu o Projectivy no lugar.

## Aparelho e escopo

- Nome do modelo informado pelo dono: **Pixpaq Gold Ray-Mastered Edition**.
- O Android informa o modelo `ADT-3`, Android 13 / SDK 33, e um userspace ARM de 32 bits
  (`armeabi-v7a,armeabi`). Não identifique o produto comercial só pelo `ADT-3`.
- Build do firmware: `mt5873_cd-userdebug 13 TP1A.220624.021.A1 eng.swpubl.20260811.110446 dev-keys`.
- Conectado por Wi-Fi, sem periféricos USB nem adaptador Ethernet USB durante a sessão.

Essas observações se aplicam a esta unidade e a este firmware; elas não estabelecem que outros modelos Pixpaq
se comportem da mesma forma. Siga o [PROMPT.md](../PROMPT.md) para backups, pacotes protegidos,
verificações da tela Início e fechamento da depuração.

## Chegue às Configurações do Android e às Developer options antes de o ADB estar disponível

A entrada comum de Settings do projetor abre a interface da Joyar:
`com.joyar.general.settings/.ui.activity.SettingsActivity`. As Configurações do Android TV também
estão instaladas, mas a tela principal delas precisa de uma abertura explícita da activity.

1. Instale o **Activity Launcher** (`de.szalkowski.activitylauncher`). O dono baixou o APK,
   copiou-o para um pendrive USB e instalou no projetor. Se você estiver conectado a uma conta, o
   Google Play é outra forma de obter o Activity Launcher; esse caminho de instalação
   não foi testado nesta sessão.
2. Abra o Activity Launcher, selecione **All** e procure por **`DevelopmentActivity`**
   no campo de texto de pacote/ação.
3. Expanda **Settings** pertencente a **`com.android.tv.settings`**, depois selecione
   **`.system.development.DevelopmentActivity`** e escolha **Launch activity**.
   O nome completo da activity é
   `com.android.tv.settings.system.development.DevelopmentActivity`.
   Este componente foi resolvido e aberto no projetor real e mostrou as
   **Developer options** (Opções do desenvolvedor); não é um menu de fábrica/teste.
4. Nas Opções do desenvolvedor, role até **Debugging**. Este firmware mostra tanto
   **USB debugging** (Depuração USB) quanto **Wireless debugging** (Depuração sem fio). O dono relata ter
   ativado a Depuração sem fio aqui para a configuração inicial. Se as próprias Opções do desenvolvedor
   estiverem desligadas, ligue primeiro a chave principal delas; o desbloqueio pela primeira vez não foi
   repetido de forma independente nesta unidade já configurada.
5. Siga o procedimento de conexão no [PROMPT.md](../PROMPT.md), aceitando a
   autorização de depuração na tela quando ela for pedida. Se a Depuração sem fio mostrar
   detalhes de pareamento, use essas portas e esse código em vez de presumir a porta 5555.

Para o menu normal de Configurações do Android, procure por **`MainSettings`**, expanda o
mesmo pacote Settings e abra **`com.android.tv.settings.MainSettings`**.
Procurar só por `settings` produz muitos resultados sem relação.

Depois que o ADB estiver disponível, os comandos diretos equivalentes são:

```sh
tools/tv.py 'am start -n com.android.tv.settings/.system.development.DevelopmentActivity'
tools/tv.py 'am start -n com.android.tv.settings/.MainSettings'
```

Defina `TV_HOST` e use o ambiente Python como descrito no README principal.
A ação padrão `android.settings.APPLICATION_DEVELOPMENT_SETTINGS` também resolveu
para a activity de Opções do desenvolvedor nesta unidade.

**Distinção de conexão:** esta sessão usou ADB sobre TCP na porta 5555, inclusive depois
de um reinício. Numa inspeção posterior, a linha **Wireless debugging** real dizia **Disabled**.
A sequência inicial de ativação foi relatada pelo dono, não observada pelo agente; uma sessão
de pareamento sem fio com TLS não foi testada. Não trate uma porta 5555 disponível como se
a chave Depuração sem fio estivesse ligada. Ainda é preciso fechar a depuração e verificar
que as portas estão fechadas na hora de entregar o aparelho.

## Um atalho separado para as Configurações do Android no Projectivy

A entrada **Android settings** embutida do Projectivy abriu o menu do fabricante neste
firmware. Um atalho fixado separado funcionou com o Projectivy 4.72 e o Activity
Launcher 2.5.0-dev:

1. No Activity Launcher, procure por **`MainSettings`** e selecione a activity acima.
2. Em **Edit shortcut**, mude o nome para **Android Settings** e escolha
   **Create shortcut**.
3. Na tela inicial do Projectivy, encontre **Android Settings** na fileira **Shortcuts**. O atalho
   testado tinha um ícone de engrenagem e abria `com.android.tv.settings/.MainSettings`.

Mantenha o Activity Launcher instalado: o atalho fixado usa a `ShortcutActivity` dele
para abrir o destino. Isso não substitui nem desativa as Configurações do fabricante.

## Home e a tela de papel de parede do fabricante

O componente Home original nesta unidade era:

```text
com.zeasn.whale.saas/com.zeasn.whale.open.launcher.technical.ui.WelComeActivity
```

O Projectivy 4.72 foi instalado com sucesso e selecionado com
`cmd package set-home-activity com.spocky.projengmenu/.ui.home.MainActivity`.
O launcher original continuou ativado o tempo todo.

No começo, a tecla Início física abria
`com.joyar.commonx/com.joyar.commx.daydream.DaydreamActivity`; Voltar revelava o Projectivy.
Naquele momento, `dumpsys dreams` mostrava **nenhum dream ativo**: uma activity com cara de
papel de parede não era prova de que a proteção de tela normal do Android tinha começado.

O serviço de acessibilidade do Projectivy foi ativado pelas Configurações do Android como um teste.
O dono então confirmou que a tela Início e o volume mantido pressionado funcionavam. Depois de um reinício,
o Projectivy continuou sendo a tela Início padrão, mas o serviço de acessibilidade dele não estava mais
ativado nem vinculado. Mesmo assim, o dono confirmou que a tela Início a partir do YouTube agora
abria o Projectivy diretamente. A causa dessa mudança não foi isolada; não
prescreva o assistente nem afirme que ele persiste após um reinício. Nenhum Button Remapper foi
necessário, e o serviço de acessibilidade Siviton existente não foi mexido. O projetor
inicialmente focava o app de TV/entrada depois do reinício, então a tela Início padrão não era prova de que
o Projectivy apareceria imediatamente no boot.

## Seleção da proteção de tela

A pedido do dono, o Aerial Views 1.8.5 foi instalado a partir da
[versão oficial](https://github.com/theothernt/AerialViews/releases/tag/1.8.5).
A ação genérica `android.settings.DREAM_SETTINGS` não tinha resolvedor, mas
**Aerial Views → Open system screensaver options** abriu um seletor do sistema que funcionava
(apesar de um aviso "Unable to open").

Selecione **Screen saver → Aerial Views** para substituir o **CommonX**. O tempo de espera existente era
**After 5 minutes of inactivity** e foi preservado. **Start now** abriu o
serviço de dream do Aerial Views e mostrou as paisagens com sucesso. A ativação automática por
inatividade e a persistência após outro reinício não foram testadas. Para desfazer, volte
a esse seletor e selecione **CommonX**. Nenhum pacote do CommonX foi desativado.

## Outras limitações observadas

- `settings list global` retornou **Must be root**. Um `dumpsys settings` somente leitura
  forneceu o backup das configurações no lugar; nenhum root foi usado. Isso não
  estabelece que os comandos `settings put` do shell funcionem. Mantenha esse dump privado.
- O Google Play abriu uma tela de login. Instalar o Projectivy e o Aerial Views a partir
  dos releases dos desenvolvedores no GitHub deu certo, mas isso não estabelece que
  todo APK seja compatível ou aceito.
- O Google Android TV Remote Service (`com.google.android.tv.remote.service`) estava
  ausente, inclusive em `pm list packages -u`, e as portas 6466/6467 não estavam escutando.
  Não se pode presumir que clientes do protocolo de controle remoto funcionem. Instalar o serviço não
  foi testado; a ausência sozinha não é prova de que a instalação seja impossível.
- Um retrato dos processos ociosos não encontrou processo do WPS Office, cerca de 46 MiB de memória
  proporcional (PSS) para `zeasn.open.technical.tv.store` e cerca de 9 MiB para
  `com.zeasn.whale.saas`. São observações passageiras, não economias garantidas
  por desativar algo. O dono escolheu manter os três ativados.
