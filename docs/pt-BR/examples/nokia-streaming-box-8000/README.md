> Tradução para o português do Brasil de [examples/nokia-streaming-box-8000/README.md](../../../../examples/nokia-streaming-box-8000/README.md). Em caso de divergência, prevalece a página em inglês.

# Nokia Streaming Box 8000

Build Sagemcom/NES, produto `SEI600NK4`, dispositivo `HND`, Amlogic, 2 GB de RAM, Android TV 14
(`UKG3.240613.001`), interface em alemão. Testado em uma unidade real em 2026-10-20.

A depuração de rede se desliga a cada reinicialização: depois de reiniciar, ligue-a de novo em
Developer options (Opções do desenvolvedor) antes de conectar. A box muda de endereço no DHCP; ela se anuncia por mDNS, então
`avahi-browse -rt _adb._tcp` (Linux) ou `dns-sd -B _adb._tcp` (macOS) a encontra.

## Por que o `tools/disable.sh` não funciona aqui

O firmware responde a todo `pm disable-user`, `pm disable` e `pm disable-until-used` com
`Warning! This command is illegal!`, recusa `pm hide` (o shell não tem `MANAGE_USERS`) e recusa
`pm uninstall --user 0` para os apps "core" dele. As Configurações da TV também não têm botão Desativar. O que ainda
funciona, por pacote:

- `pm suspend --user 0 <pkg>`: o app não pode ser aberto e as notificações dele ficam ocultas
- `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore`: sem serviços nem jobs em segundo plano
- `am force-stop <pkg>`

Os três sobrevivem a uma reinicialização (verificado). É mais fraco que desativar: um receiver de boot ainda pode despertar
por um instante.

## Aplicar

```bash
export TV_HOST=192.168.1.50
L=examples/nokia-streaming-box-8000/debloat.txt
tools/venv/bin/python -I tools/recovery.py --save "$L"   # record the box first, like tools/disable.sh
grep -vE '^\s*(#|$)' "$L" | awk '{print $1}' | while read -r p; do
  echo "pm suspend --user 0 $p"
  echo "cmd appops set $p RUN_ANY_IN_BACKGROUND ignore"
  echo "am force-stop $p"
done | tools/venv/bin/python -I tools/tv.py --batch
```

## Desfazer

Tudo da lista:

```bash
L=examples/nokia-streaming-box-8000/debloat.txt
grep -vE '^\s*(#|$)' "$L" | awk '{print $1}' | while read -r p; do
  echo "pm unsuspend --user 0 $p"
  echo "cmd appops reset --user 0 $p"
done | tools/venv/bin/python -I tools/tv.py --batch
```

Um app só, por exemplo o YouTube Music:

```bash
tools/venv/bin/python -I tools/tv.py 'pm unsuspend --user 0 com.google.android.youtube.tvmusic; cmd appops reset --user 0 com.google.android.youtube.tvmusic'
```

Depois, comente a linha no `debloat.txt` para que uma execução posterior a deixe como está. O Google Assistente é o
`com.google.android.katniss`; o botão de microfone do controle volta a funcionar quando ele é retirado da suspensão.

## Proteção de tela

A lista suspende a proteção de tela ambiente (`com.google.android.backdrop`). Comente a linha para mantê-la,
ou instale o launcher (tela inicial) e use o relógio dele:

```bash
STOCK_LAUNCHER=none launcher/build-and-install.sh   # the firmware refuses to disable the stock home anyway
tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components com.gathin.tvhome/.ClockDream; settings put secure screensaver_default_component com.gathin.tvhome/.ClockDream'
```

## Launcher original

O `com.google.android.tvlauncher` declara HOME com prioridade 2, que nenhum launcher instalado por sideload consegue igualar,
e ele não pode ser desativado nem desinstalado. Então o `set-home-activity` diz `Success`, mas não muda nada,
e o novo launcher ainda não consegue assumir o botão Início nesta box. `theme/config.json` guarda o
dock, os apps ocultos e a pílula de Wi-Fi oculta desta box para quando ele puder (envie com
`tools/theme.sh examples/nokia-streaming-box-8000/theme`).

Ainda não testado nesta box: no TiVo Stream 4K, que roda o mesmo middleware da NES, o
`com.nes.coreservice` (mantido ligado nesta lista) desinstala a cada boot todo app que não é de sistema e declara HOME,
e suspendê-lo ou forçar a parada dele não impede isso (#1062). Espere o mesmo aqui; então, antes de instalar
o launcher, leia [as notas do TiVo](../tivo-stream-4k/README.md#o-launcher) para saber o que funcionou lá: um
launcher sem a categoria HOME, aberto pela tecla Início por um serviço de acessibilidade.

## Antes de começar de novo

O ADB pela rede foi desligado no fim da primeira execução. Para trabalhar na box de novo: Configurações
da TV > Geräteeinstellungen > Info > pressione OK sete vezes em Build, depois Entwickleroptionen >
USB-Debugging ligado, e aceite o aviso na TV. Desligue de novo quando terminar; a porta 5555
é em texto puro.
