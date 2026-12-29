> Tradução para o português do Brasil de [docs/devices/alwtniet-hy350max.md](../../devices/alwtniet-hy350max.md). Em caso de divergência, prevalece a página em inglês.

# Projetor Alwtniet HY350MAX

Testado em um HY350MAX com Android 14 (SDK 34), build `Projector_20260821.111618`.
O dono confirmou que a dock CleanYourTV com quatro apps apareceu automaticamente após reiniciar,
antes de alguém pressionar Home. Isso exigiu um [build personalizado com Direct Boot](https://github.com/9Droid/cleanyourtv/commit/96565756b974dc9fd1d7fcdf80c62bd40a9bc01b).

**Mantenha `com.htc.magcubicos` ativado.** A tela inicial azul original e as configurações do fabricante ficam
no mesmo pacote. Mantê-lo preserva o acesso aos controles manuais de trapézio (keystone), zoom e projeção.
O botão Settings deste build abre `com.htc.magcubicos/.activity.settings.MainSettingActivity`.

## Encontrar a Depuração sem fio

1. Verifique em **Settings → System information → About devices** o modelo e a versão da interface.
   O menu do fabricante em **Other settings → Developer mode** mostra **USB debug** e **ADB debug**.
   A tela de pareamento fica nas próprias Developer options (Opções do desenvolvedor) do Android.
2. Nesta unidade, o atalho **Quick Access Developer Options**
   (`com.invicttusx.developeroptions_v1_sca_ut_gtv`) abriu
   `com.android.tv.settings/.system.development.DevelopmentActivity`. Abra **Wireless debugging**
   (Depuração sem fio) ali e selecione **Pair device with pairing code** (Parear dispositivo com código).
3. Siga as [instruções do Google ADB pareado](../tools/native-adb.md). Digite o código quando o
   `adb pair` pedir. Use a porta de conexão da página principal de Wireless debugging para o
   `adb connect`. Esta unidade anunciou ADB criptografado na 5555. Verifique sempre a porta exibida.
4. Siga o [procedimento de backup](../PROMPT.md) antes de mudar a Home. Registre o componente Home
   original e verifique se o projetor aceita APKs. Nenhum pacote precisa ser desativado
   para a correção de inicialização.

## Por que a tela Início só funcionava depois de pressionar o botão

O build comum virou o padrão e a tecla física Home o abria. O log de boot mostrou o
MagcubicOS iniciando cerca de quatro segundos antes de o Android terminar de desbloquear o armazenamento do
usuário. Nesse ponto, as únicas atividades Home elegíveis eram o MagcubicOS e o fallback do Android. O
firmware também limpou a lista de serviços de acessibilidade pouco depois de o `HomeKeyService` se vincular.

O build abaixo torna a atividade Home disponível durante o Direct Boot. Ela mostra o fundo
preto da janela até o Android desbloquear o armazenamento do usuário e então recria a tela Início para carregar o
idioma, as preferências e a grade de apps. Os dois assistentes de acessibilidade estavam desligados no
reinício bem-sucedido.

## Compilar e verificar

Os comandos a seguir usam PowerShell, Git, JDK 17, Android SDK 34, as platform-tools do Google e
as [instruções de configuração do repositório](../../../README.pt-BR.md). Use um checkout separado para este build.
A propriedade do Gradle pertence à revisão de código-fonte vinculada. Mantenha a mesma chave de assinatura
para atualizações.

```powershell
git clone --branch hy350max-direct-boot --single-branch https://github.com/9Droid/cleanyourtv.git hy350max
Set-Location hy350max
git switch --detach 96565756b974dc9fd1d7fcdf80c62bd40a9bc01b
python -m venv tools/venv
tools/venv/Scripts/python.exe -m pip install -r tools/requirements.txt
$env:TV_ADB_BINARY = (Get-Command adb.exe).Source
$env:TV_HOST = '<tv ip>:<connection-port>'
& $env:TV_ADB_BINARY connect $env:TV_HOST
$env:ORG_GRADLE_PROJECT_directBootHome = 'true'
.\launcher\build-and-install.ps1 -TvHost $env:TV_HOST -StockLauncher none
```

Verifique o resolvedor de Home com o flag que considera Direct Boot (`524288`) e depois o resolvedor
comum. Ambos retornaram `com.gathin.tvhome/.MainActivity` no build testado.

```powershell
& $env:TV_ADB_BINARY -s $env:TV_HOST shell cmd package resolve-activity --brief --query-flags 524288 -a android.intent.action.MAIN -c android.intent.category.HOME
& $env:TV_ADB_BINARY -s $env:TV_HOST shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
tools/venv/Scripts/python.exe -I tools/tv.py --screenshot shots/home.png HOME
& $env:TV_ADB_BINARY -s $env:TV_HOST shell dumpsys activity activities | Select-String mFocusedApp
```

Confira a dock, a tecla física Home e as configurações do projetor. Reinicie e deixe o projetor
assentar sem pressionar Home. A Depuração sem fio foi fechada nesta unidade durante o reinício, então o
dono confirmou a tela de inicialização diretamente. Se a tela Início azul voltar, verifique o firmware e os
resultados dos dois resolvedores antes de mudar qualquer outra coisa.

## Entradas e limpeza opcional

O botão Inputs abre `com.softwinner.awsource/.MainActivity`. O seletor mostrou três entradas
HDMI e duas CVBS. A HDMI 2 abriu `com.softwinner.awlivetv/.MainActivity` nesta unidade.
A captura de tela saiu vazia e vídeo e áudio externos não foram verificados. Mantenha os pacotes de entrada.

Em uma limpeza separada, o dono desativou o limpador de memória (`com.htc.clearmemory`), o TCL Browser
(`com.tcl.browser`), o Office (`com.mobisystems.office`), o DLNA (`com.mphotool.dlna`) e dois
atualizadores (`com.hy.hyotaupdate` e `com.softwinner.update`). Todos os seis continuaram desativados após
reiniciar. Este foi um teste curto em uma unidade. Mantenha os atualizadores ativados para receber
atualizações de firmware e conserve o DLNA se você o usa. AirPlay, Miracast, pesquisa por voz, a loja do
fabricante, o Chrome e os apps de streaming continuaram ativados.

## Restaurar a tela Início e fechar o acesso

Para voltar atrás neste firmware, reconecte e execute os comandos a seguir. Use as
[instruções de restauração](../restore.md) para qualquer lista de pacotes separada que você tenha aplicado.

```powershell
& $env:TV_ADB_BINARY -s $env:TV_HOST shell cmd package set-home-activity --user 0 com.htc.magcubicos/.activity.MainActivity
& $env:TV_ADB_BINARY -s $env:TV_HOST shell input keyevent HOME
```

Depois da configuração ou recuperação, anote a porta de conexão com `adb mdns services`, esqueça o
computador pareado, desligue a Depuração sem fio, revogue as autorizações de depuração USB e desligue as
duas chaves de depuração do fabricante. Execute `tools/venv/Scripts/python.exe -I tools/adb-closed.py <tv ip> <port>`
antes de reiniciar. Depois de reiniciar, confirme que a Depuração sem fio continua desligada e execute
`tools/venv/Scripts/python.exe -I tools/adb-closed.py <tv ip>` para verificar a 5555. Somente uma recusa de
conexão confirma o fechamento.
