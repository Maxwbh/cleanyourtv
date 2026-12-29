> Tradução para o português do Brasil de [addons/sleep-timer/README.md](../../../../addons/sleep-timer/README.md). Em caso de divergência, prevalece a página em inglês.

# Sleep Timer

Um temporizador de desligamento para Android TV: escolha 15, 30, 60, 90 ou 120 minutos, e a TV entra em espera quando ele
acaba. Um minuto antes, uma pequena contagem regressiva aparece por cima do que estiver tocando, com **Mais 15 minutos** e
**Desligar agora**; se ninguém responder, a TV entra em espera. Voltar fecha o aviso, mas não cancela o temporizador.

Pacote `io.github.luyzfernando08.sleeptimer`. Ele aparece como **Sleep Timer** (em português do Brasil: **Temporizador**). Na tela
inicial do cleanyourtv, ele também é um cartão de módulo, **Sleep Timer**, que abre o seletor. Um botão do controle
mapeado para sua barra rápida (o `app_keys` do launcher: `hold:178:io.github.luyzfernando08.sleeptimer/.QuickActivity`)
abre uma pequena barra na parte de baixo, por cima do que estiver tocando: Esquerda/Direita escolhem o tempo, OK a fecha.
`.BedtimeActivity` no lugar dela é a hora de dormir em um só toque: um temporizador de 30 minutos mais o modo noturno do
complemento Brightness, quando ele está instalado, ambos desligados de novo no toque seguinte. O seletor mostra quando a
TV vai desligar e pode cancelar o timer.

## Programação semanal

Abra **Horários** no seletor do timer. Adicione vários eventos de ligar ou desligar e escolha quaisquer dias da semana e
um horário de 24 horas para cada um. Os horários pertencem ao dia real do calendário: segunda-feira 01:00 significa a
madrugada de segunda-feira. **Salvar** aplica a lista e sua chave Ativados/Desativados; Voltar descarta as edições. A tela
de horários mantém Salvar visível abaixo da lista rolável de eventos. As entradas de ligar e desligar usam cores de
destaque diferentes.

Os horários e as datas de exclusão usam campos numéricos pelo direcional, sem teclado nem botões de número.
Esquerda/Direita selecionam um campo, Cima/Baixo mudam seu valor (segurar acelera), OK vai para o próximo campo e depois
para Salvar. Voltar cancela o seletor. Horas e minutos dão a volta de forma independente; os campos de data ajustam dias
inválidos ao mudar o mês ou o ano. Selecione Salvar na tela principal de horários para aplicar as edições concluídas. As
configurações de desligamento de dias úteis/fim de semana já existentes são migradas para eventos de segunda a sexta e de
sábado e domingo.

Adicione quantos intervalos de datas sem ligar automaticamente quiser, por exemplo durante fechamentos, manutenção
ou qualquer pausa planejada no uso. As duas datas das pontas estão incluídas; intervalos sobrepostos funcionam. Esses
intervalos suprimem apenas os eventos programados de ligar, deixando disponíveis os eventos de desligar e o uso manual do
controle para ligar. Os eventos de desligar entram em espera imediatamente no horário escolhido, sem a contagem regressiva
do timer.

Ligar exige energia e o Android em espera; não é possível ligar uma TV fora da tomada ou totalmente desligada.
**Ligar no horário programado depende do firmware:** um wake lock do Android só pode pedir que a tela acorde quando
a TV entrega o alarme programado. A espera profunda pode atrasar alarmes ou impedir que a tela acorde, mesmo
com acesso a alarmes exatos. Teste desligar e ligar separadamente no aparelho de destino.
Os horários são restaurados após a inicialização, atualizações do app e mudanças de relógio/fuso horário. Um evento é
ignorado quando está mais de dez minutos atrasado. Sem acesso a alarmes exatos, o Android pode atrasar um evento.

## Como ele desliga a TV

Um app comum não consegue colocar o Android para dormir: não existe permissão para isso. O `lockNow()` de um administrador
do dispositivo é ignorado em boxes sem o recurso de administrador do dispositivo (um Xiaomi Mi Box S é um deles). O que
funciona é a ação global de acessibilidade "lock screen" (bloquear tela), que desde o Android 9 coloca o aparelho para
dormir; por isso, o app tem um serviço de acessibilidade que faz essa única coisa e nada mais.

Em um box ligado por HDMI, dormir também desliga a TV quando o box está com o HDMI-CEC ligado: o Android envia
`<Inactive Source>`, espera as ações CEC pendentes terminarem e então envia `<Standby>` para a TV, exatamente como
na tecla liga/desliga do controle. Um detalhe, visto no Mi Box S: por alguns segundos depois de acordar, o box executa uma
ação de "one touch play" (reprodução com um toque) que segura o `<Standby>`, então só o box dorme. Um temporizador de 15 minutos
ou mais nunca passa por isso.

## Instalar

JDK 17 e Android SDK 34, como no launcher, e o `tools/venv` do README principal. Os scripts `gradlew`
reutilizam o Gradle wrapper de versão fixada do launcher com esta pasta como projeto. Android 9 ou mais recente.

```sh
TV_HOST=192.168.1.50 addons/sleep-timer/build-and-install.sh
TV_HOST=192.168.1.50 addons/sleep-timer/build-and-install.sh --uninstall
```

```powershell
powershell -ExecutionPolicy Bypass -File addons\sleep-timer\build-and-install.ps1 -TvHost 192.168.1.50 [-Uninstall]
```

Depois, pressione Home e responda **Mostrar cartão** se quiser o cartão; Manter oculto deixa um bloco de app comum. Para
testar sem esperar, as primeiras linhas de `build-and-install.sh` têm um comando adb para um temporizador de 70 segundos.

## Permissões

- **Serviço de acessibilidade** (`SleepService`), ativado pelo script de instalação: só para a ação global de
  bloquear a tela. Ele não pede eventos (só `typeAnnouncement`, que ignora), não consegue ler o conteúdo das janelas
  e não lê teclas. A desinstalação o tira da lista de serviços ativados e não mexe em nenhum outro serviço.
- **Exibir sobre outros apps** (`SYSTEM_ALERT_WINDOW`), concedida com `appops`: o Android 10 e mais recentes só deixam um
  app abrir seu aviso em segundo plano quando ele tem essa permissão. O app não desenha nenhuma janela sobreposta.
- **Wake lock** (`WAKE_LOCK`): acorda a tela brevemente para um evento programado de ligar; nenhum wake lock fica retido
  continuamente.
- **Iniciar com o sistema** (`RECEIVE_BOOT_COMPLETED`): restaura os alarmes salvos depois de reiniciar.
- **Alarmes exatos** (`SCHEDULE_EXACT_ALARM`), concedida com `appops` onde existe (Android 12+), para que o
  temporizador dispare no minuto certo; sem ela, o alarme pode chegar alguns minutos atrasado.
- **Início automático** (`AUTO_START` ou `APP_AUTO_START`, só TCL), concedida com `appops` e salva com
  `appops write-settings`: sem isso, o TclAppBoot da TCL se recusa a vincular o `SleepService` enquanto o app não está
  em execução, e o temporizador termina sem colocar a TV em espera. Outras TVs não têm essa operação e a ignoram.
- Nenhuma permissão de rede ou armazenamento. Alarmes conduzem o temporizador; o complemento não executa um serviço de app em
  primeiro plano nem fica consultando configurações.
- **`AlarmReceiver`** é exportado apenas para quem tem `WRITE_SECURE_SETTINGS`, que o shell do adb tem e
  apps comuns não conseguem obter, para a ação de teste acima. **`TimerActivity`** (exportada) é o bloco e o cartão; `QuickActivity` e `BedtimeActivity` (exportadas) respondem a um botão do controle.

Para testar o despertar a partir da espera usando o receptor de teste protegido por ADB:

```sh
# Programe a tela para acordar uma única vez em 60 segundos e depois coloque a TV em espera com o controle.
tools/venv/bin/python -I tools/tv.py 'am broadcast -a io.github.luyzfernando08.sleeptimer.TEST -n io.github.luyzfernando08.sleeptimer/.AlarmReceiver --ez wake true --ei seconds 60'
```

Esse teste não altera a programação semanal salva.

## Verificações do cálculo de horários

[tests/ScheduleCheck.java](../../../../addons/sleep-timer/tests/ScheduleCheck.java) verifica dias da semana, limites exatos, períodos de
exclusão sobrepostos, a virada do ano, o horário de verão, listas vazias e eventos simultâneos de desligar/ligar.
Execute com o JDK 17 a partir da raiz do repositório (a saída fica na pasta work, ignorada pelo git):

```sh
mkdir -p work/schedule-check
javac -d work/schedule-check addons/sleep-timer/app/src/main/java/io/github/luyzfernando08/sleeptimer/ScheduleRules.java addons/sleep-timer/tests/ScheduleCheck.java
java -cp work/schedule-check io.github.luyzfernando08.sleeptimer.ScheduleCheck
```

## Testado em

Xiaomi Mi Box S (MIBOX4, Android TV 9) com o launcher de referência 2.6: o cartão, o seletor, o aviso com
um minuto restante, a espera no segundo exato e a TV desligada junto por HDMI-CEC.

O autor do complemento também testou este PR em um Xiaomi Mi Box S (MIBOX4, Android 9, launcher 3.3): a
tela Horários, a caixa de diálogo de evento, a lista de dias da semana e os textos em português do Brasil funcionaram com um
direcional; a contagem regressiva avulsa ainda colocou o box para dormir pela acessibilidade, e o Open on wake foi
instalado e iniciou. Nesse box, um alarme avulso programado para acordar foi adiado durante a espera e disparou 272 ms
depois que o controle acordou o box. Os períodos de exclusão e a reinicialização não foram testados nesse box.
