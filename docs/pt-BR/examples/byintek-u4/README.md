> Tradução para o português do Brasil de [examples/byintek-u4/README.md](../../../../examples/byintek-u4/README.md). Em caso de divergência, prevalece a página em inglês.

# BYINTEK Love U4, 1080P (projetor com Android 9)

Placa Skyworth `RG_HS352_D1E8_SW_B10` (HiSilicon Hi3751V350, 1 GB de RAM), firmware 1.01.08 (build
2025-09). Os números de série desta versão começam com `BYU4B01C`. As duas metades funcionam: a lista de
debloat e o launcher Clean Your TV como Início. Testado em 19 de outubro de 2026.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 15 pacotes que foram desativados, agrupados e comentados |
| `config.json` | Ordem da dock, apps ocultos, painel Inputs, colunas; envie com `tools/theme.sh` |

Todos os comandos são executados a partir da raiz do repositório, com o IP do projetor em `TV_HOST`.

## Ligar o ADB

As Opções do desenvolvedor do Android estão bloqueadas neste firmware: desbloqueá-las funciona (About →
Build, 7 vezes), mas a tela fecha assim que abre. Em vez disso, o app de configurações da própria BYINTEK
esconde uma chave de ADB:

1. Abra Settings, a tela cheia com as categorias (Network, Projector, Image and Sound…).
2. Pressione **Menu, Menu, Cima, Cima, Baixo, Baixo, Esquerda, Esquerda, Direita, Direita** no controle
   remoto. Uma mensagem diz "Developer BackDoor key match! Toggle ON" (OFF significa que já estava exibido;
   repita).
3. Abra o novo item **Developer** no fim da lista e ligue **ADB**.

Isso define `persist.sys.usb.config=adb`, e o firmware já define `service.adb.tcp.port=5555`, então o ADB
passa a escutar no Wi-Fi na hora e continua assim depois de reiniciar. Aceite o aviso "Allow USB debugging?"
com "Always allow" na primeira conexão. Desligue-o no mesmo lugar quando terminar.

O firmware é um build `userdebug` (`ro.debuggable=1`, SELinux permissive), então o ADB também pode rodar como
root, sem gravar nada. Isso dura até a próxima reinicialização:

```bash
TV_HOST=<projector-ip> tools/venv/bin/python -I -c "import sys; sys.path.insert(0, 'tools'); import tv; tv.connect().root()"
```

O firmware tem outras sequências de teclas no mesmo app (calibração do projetor, telas de fábrica). Deixe-as
em paz: elas mudam a correção trapezoidal, o foco e a calibração do painel.

## Instalar, do zero ou de novo

```bash
TV_HOST=<projector-ip> tools/disable.sh examples/byintek-u4/debloat.txt
TV_HOST=<projector-ip> STOCK_LAUNCHER=com.zeasn.whale.saas launcher/build-and-install.sh
TV_HOST=<projector-ip> tools/theme.sh examples/byintek-u4
```

Essa é a instalação inteira: tudo na lista é desativado com `pm disable-user`, como no resto deste
repositório.

### Opcional, só neste firmware: ocultar o serviço de anúncios da Zeasn

O serviço de anúncios da Zeasn é um app de sistema persistente que pode instalar apps silenciosamente, e o
Android inicia apps persistentes na inicialização mesmo quando estão desativados. Ocultá-lo impede que ele
inicie. Isso vai além do resto do repositório: precisa de root (acima), e só o `pm unhide`, de novo como root,
desfaz. Pule se preferir não fazer:

```bash
TV_HOST=<projector-ip> tools/venv/bin/python -I tools/tv.py 'pm hide com.zeasn.deviceportal.asdprovider.skyworth_hisi352'
```

Reinicie o projetor uma vez para que ele pare.

## Desfazer tudo

```bash
TV_HOST=<projector-ip> tools/restore.sh examples/byintek-u4/debloat.txt com.zeasn.whale.saas
TV_HOST=<projector-ip> tools/venv/bin/python -I tools/tv.py 'pm unhide com.zeasn.deviceportal.asdprovider.skyworth_hisi352'
```

A segunda linha só é necessária se você ocultou o serviço de anúncios, e precisa de root, como o `pm hide`. O
launcher continua instalado, mas não é mais o Início.

## O que permanece

Tudo o que o projetor precisa: as configurações da BYINTEK (`com.sdt.app.skysettings`, que também é o seletor
de entrada e a chave do ADB), o serviço de projeção (correção trapezoidal e foco), todos os pacotes HiSilicon
(HDMI, Miracast, mídia), a central de mídia da Skyworth e os apps de teste de fábrica, que podem guardar dados
de calibração. `com.android.toofifi` também permanece: é o receptor de AirPlay, Chromecast e DLNA. Apenas os
dois serviços de transmissão por cabo USB são desativados.

A RuStore (`ru.vk.store.tv`) é desativada, não desinstalada: o `/system/bin/sk_install_yingke_apps.sh`
a reinstala, junto com YouTube, Netflix e Chrome, a partir de `/system/bak` em toda inicialização em que
estiverem faltando.

## Entradas

A lista de entradas de TV do Android neste firmware mostra HDMI1, HDMI2, HDMI3 e CVBS (AV); só o HDMI1 existe,
e trocar por essa lista não faz nada. Marcar as sobrando como ocultas (`tv_input_hidden_inputs`) dura até a
próxima reinicialização, quando o firmware limpa a marcação. Em vez disso, o `config.json` aponta
`source_panel_service` para o seletor da própria BYINTEK (`QuickSourceActivity`, HDMI / Media), e a pílula
Inputs o abre diretamente. Isso exige um launcher que consiga iniciar uma activity como painel de fontes.

## Mudar a ordem da dock

Edite `dock_apps` no `config.json` e envie de novo com a linha do `theme.sh` acima, sem precisar recompilar.
Apps que não estão instalados são ignorados, então Globoplay e Prime Video aparecem assim que instalados pelo
Google Play. O Netflix neste projetor (`com.netflix.mediaclient`) é o app de celular: ele não tem entrada de
TV, então o launcher não o mostra.

## Recuperação do firmware

A BYINTEK publica o firmware na [página do U4](https://www.byintek.com/u4/) (pastas 1080P e 720P). O arquivo
1080P é o `usb_update_RG_PAI_RG_HS352_D1E8_SW_B10.bin` (1.7 GB), dentro do zip. Copie o `.bin`, sem renomear,
para a raiz de um pendrive em FAT32, conecte-o e mantenha o botão liga/desliga pressionado enquanto conecta a
energia, até aparecer uma barra de progresso. "Invalid data" no meio do processo significa que a cópia no
pendrive está danificada: compare-a com o original (`shasum -a 256`) ou use outro pendrive.
