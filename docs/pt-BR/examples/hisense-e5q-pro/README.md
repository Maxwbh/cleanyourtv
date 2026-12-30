> Tradução para o português do Brasil de [examples/hisense-e5q-pro/README.md](../../../../examples/hisense-e5q-pro/README.md). Em caso de divergência, prevalece a página em inglês.

# Hisense E5Q Pro: configuração de ADB e notas de firmware

O [debloat.txt](../../../../examples/hisense-e5q-pro/debloat.txt) existente mantém a tela Início original, a TV ao vivo e a OTA ativadas.

## Modelo

| Item | Valor |
|---|---|
| Modelo de varejo | Hisense 55E5Q-PRO, 55 polegadas, China |
| Modelo Android / plataforma | `VIDAA_TV` / MediaTek `MT9653` |
| Android | 11 / API 30 |
| Firmware incremental | `02.02.70.01` |
| Versão da System UI / atualizador | `V0000.00.01A.Q0702` |
| Patch de segurança | `2022-09-05` |

Relato do aparelho: [#1436](https://github.com/Gathin23/cleanyourtv/issues/1436).
Fontes originais da configuração:
[instruções no Toutiao](https://www.toutiao.com/zixun/7522310789718607891/) e
[vídeo no Bilibili](https://www.bilibili.com/video/BV1WRSMBHEEP/).

## Antes de começar

- Tenha o controle original e um **mouse USB conectado à TV**. O mouse é obrigatório:
  o controle não consegue navegar nas configurações de sistema do Android neste firmware.
- Conecte o computador e a TV a uma rede local confiável. Prepare um cliente ADB usando o
  [fluxo manual](../../../../README.pt-BR.md#fazendo-manualmente). Mantenha o ADB pela rede fora da Internet.
- Antes de mudar pacotes ou a tela Início, salve em particular as listas de pacotes, as listas de pacotes desativados,
  as propriedades e as configurações, e prepare as
  [ferramentas de restauração](../../../../README.pt-BR.md#fazendo-manualmente).
  Mantenha ativados os serviços nativos de configurações, rede, áudio, entrada, controle, teclado e atualização.

No menu de fábrica, mude **somente o ToFac**. Deixe calibração, inicialização, reset e as outras
opções como estão. Pare se o menu for diferente; não abra pacotes de fábrica/teste por ADB.

## Ativar o ADB

### 1. Entre no modo M temporariamente

1. Abra **OEM Settings > Sound settings > Sound Balance**. Se efeitos Dolby deixarem o Sound Balance
   indisponível, desligue esses efeitos antes.
2. Alterne os botões **OK** e **Settings/Menu** do controle até aparecer a tela de fábrica com um
   **M** grande. A contagem inicial de teclas alternadas varia conforme o controle e o firmware.
3. Aperte **Menu** para abrir o menu de fábrica. Selecione **Options > ToFac** e mude **U para M**.
4. **Reinicie** a TV.

### 2. Abra as configurações do Android

1. Volte às **OEM Settings** e abra a **página de informações de versão/aparelho**.
2. Aperte o **botão Menu do controle CINCO vezes** para abrir as configurações de sistema do Android.
3. Use o **mouse USB** para abrir **About / device status > Build number**. Clique em Build number
   repetidamente até as Developer options (Opções do desenvolvedor) serem ativadas.
4. Abra **Developer options**, ative **USB debugging** (Depuração USB) e aceite o aviso.

### 3. Autorize o computador

1. Conecte o cliente ADB ao endereço atual da TV na rede local; o cliente do repositório usa por padrão a
   porta TCP **5555**.
2. Aceite na TV o aviso de autorização de depuração para o seu computador confiável. Confira a impressão
   digital RSA quando for mostrada; use autorização persistente só para um computador que você pretende manter
   como confiável.
3. Se o acesso continuar não autorizado, verifique o aviso na TV, a chave de Depuração USB, o endereço e a
   conectividade da rede local. Veja [solução de problemas de conexão](../../TROUBLESHOOTING.md#conexão).

### 4. Restaure o modo U

Reabra o menu de fábrica, mude **Options > ToFac de M para U** e **reinicie**.
O cliente ADB autorizado consegue se reconectar neste firmware.
Restaure quaisquer configurações de som mudadas temporariamente ao ativar o Sound Balance.

**O modo M bloqueia a verificação OTA:** o atualizador fica em “Checking for updates”. No modo U, depois de
reiniciar, ela termina com **“Current version is up to date”**, versão `V0000.00.01A.Q0702`.
Mantenha ativados `com.jamdeo.updateservice`, `com.hisense.usbupgrade` e `com.hisense.playerupdate`.

Após a manutenção, desligue a depuração USB e quaisquer chaves de depuração pela rede/sem fio, revogue as
autorizações de depuração e reinicie. Siga a
[orientação sobre fechar o ADB](../../TROUBLESHOOTING.md#conexão)
para conferir que a porta está fechada. A porta 5555 é em texto puro e continua acessível no modo U enquanto a
depuração estiver ativada.

## Configuração nativa das entradas

O `TvInputManager` não retorna nenhuma entrada neste firmware. Use o painel nativo da Hisense pela
entrada Inputs do launcher. O [config.json](../../../../examples/hisense-e5q-pro/config.json) contém estas configurações de roteamento:

```json
{
  "live_tv_package": "",
  "live_tv_action": "",
  "source_panel_service": "com.hisense.tv.inputs/com.hisense.tv.InputsUIService",
  "source_panel_action": "com.hisense.tv.start_inputs"
}
```

Mescle estas chaves na sua [configuração do launcher](../../themes/README.md).
O painel lista HDMI 1 (Apple TV), DLNA e HDMI 2–4. Mantenha ativados `com.hisense.tv.inputs` e
`com.jamdeo.tv.livetv`. Deixe os dois campos `live_tv_*` vazios: o caminho disponível usa o
serviço Inputs. Coloque a action dele somente em `source_panel_action`.

## Inicialização a frio e recuperação da Home

Com a tela Início original desativada, um substituto sem suporte a Direct Boot pode deixar a TV travada
durante a inicialização a frio: o usuário 0 fica em `BOOTING`, `sys.boot_completed` continua vazio e nenhuma
Home aparece.

Antes de substituir a tela Início original, exija uma **activity HOME compatível com Direct Boot** que use
armazenamento disponível antes do desbloqueio, adie as leituras externas de tema/configuração até o desbloqueio
e atualize apps e configuração em `ACTION_USER_UNLOCKED`. Verifique uma reinicialização completa além de
espera/despertar.

Mantenha o pacote original instalado e o acesso ADB autorizado disponível durante a transferência.
Para se recuperar dessa falha de inicialização, reative `com.jamdeo.tv.vod` e abra
`com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity`; a inicialização e o desbloqueio do usuário podem
então terminar.
Trate a tela Início original separadamente ao restaurar uma transferência de launcher: a lista conservadora desta
pasta a deixa ativada.

## Apps restaurados pelo firmware

O firmware reinstala automaticamente estes apps depois da remoção para o usuário 0:

- `com.audiocn.karaoke.micmanager`
- `com.ju.miguvideoTV.cmcc`
- `com.hisense.tv.videochat.social`

Mantê-los instalados e desativados para o usuário 0 impediu o ressurgimento em uma reinicialização posterior.
Para apps indesejados, use a abordagem reversível de desativar/restaurar do repositório. Mantenha
`com.hisense.vidaaassistant` ativado: ele gerencia instalação, permissões e inicialização de apps.

## Validação

Uma única sessão de validação em **2026-10-24**, no modelo e firmware acima.

| Recurso | Resultado |
|---|---|
| Botão Início do controle físico | Funcionando |
| Apple TV por HDMI | Imagem e som funcionando |
| Inputs nativo, central de mídia, interface de casting e configurações | Abrem a partir do launcher substituto |
| Inicialização a frio com a correção do Direct Boot | A tela Início aparece sem apertar tecla nem abrir manualmente |
| Recuperação da tela Início original | A inicialização e o desbloqueio do usuário terminam |
| Verificação OTA depois de restaurar U e reiniciar | A versão atual está atualizada |
| Reprodução por casting do telefone | Não testada |
