> Tradução para o português do Brasil de [examples/telekom-tv-sdmc-dv8519b/README.md](../../../../examples/telekom-tv-sdmc-dv8519b/README.md). Em caso de divergência, prevalece a página em inglês.

# Box de TV da Magyar Telekom (SDMC DV8519B)

O set-top box de IPTV de operadora da Magyar Telekom: SDMC DV8519B, Amlogic, 2 GB de RAM, Android TV 12
(SDK 31), firmware `TelekomTV/TelekomTV-STB/DV8519B-Telekom:12/ST/12.1.153`. Ethernet integrada. ADB pela rede
na porta 5555, ativado pelas Opções do desenvolvedor.

## Somente em um box que seja seu

Este é hardware de operadora: a Magyar Telekom fornece o box aos assinantes em vez de vendê-lo. Se o box não é
seu para ficar, modificá-lo pode violar o seu contrato de assinatura, e a operadora pode responsabilizar você por
hardware devolvido danificado ou fora do estado original. Faça o debloat apenas de um box que seja totalmente
seu. Tudo aqui é desativado, nunca desinstalado, e
`tools/restore.sh examples/telekom-tv-sdmc-dv8519b/debloat.txt` devolve tudo; faça backup do box primeiro e
restaure-o por completo antes de devolver hardware alugado. Isto não é aconselhamento jurídico.

## Aplicar

```sh
TV_HOST=<tv ip> tools/disable.sh examples/telekom-tv-sdmc-dv8519b/debloat.txt
```

Desfaça a qualquer momento:

```sh
TV_HOST=<tv ip> tools/restore.sh examples/telekom-tv-sdmc-dv8519b/debloat.txt
```

Tudo é desativado, nunca desinstalado.

## O que ele desativa

As fileiras de feedback e recomendação do Google, o Play Games, o spooler de impressão, as proteções de tela
Ambient e básica, a sincronização de agenda e o provider dela, o instalador automático de parceiros da SDMC e os
extras da Telekom: o testador de TV, o app de autoatendimento e o `com.tataelxsi.icx` (gerenciamento de
dispositivo e telemetria iCX via Firebase/Kinesis).

## Mantidos

- Todos os serviços de hardware `com.sdmc.*`: controle remoto e pareamento Bluetooth, LED, espera, EDID, teclas
  globais.
- `com.dt.onetv.hook`, o hook de configuração da primeira vez.
- Os atualizadores de firmware e de apps da Telekom (`com.dt.dmsapps.updater` pode reativar um app da Telekom
  desativado).
- Chromecast.
- YouTube Music e o Assistente: deixados comentados na lista (o autor os tem desativados por escolha).
- `com.telekom.onetv.tv` — este é ao mesmo tempo o app de TV ao vivo (TV ao vivo, guia, gravações) e o launcher
  (tela inicial) original. A lista o deixa comentado: desative-o apenas em um box só de streaming, já que
  desligá-lo deixa você sem TV ao vivo e sem tela inicial original para a qual voltar.

## Notas

- Verificado após reinício: nada se reativou sozinho em um reinício.
- O DNS privado do AdGuard funciona neste box.
