> Tradução para o português do Brasil de [docs/devices/sony-kd-55x9000h.md](../../devices/sony-kd-55x9000h.md). Em caso de divergência, prevalece a página em inglês.

# Sony KD-55X9000H (firmware PA): notas de compatibilidade

Este é o relato de um proprietário, de um único dia, em 2026-10-21, não uma lista de debloat testada.
O modelo comercial foi informado pelo proprietário; o Android expõe um modelo de plataforma
genérico. Os testes usaram um launcher (tela inicial) personalizado localmente, derivado do
commit upstream `9071ec8d2f41826778f6b4c7f5f42dadc22f5b22`, em vez de uma
compilação sem modificações da branch main atual do upstream.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo comercial informado pelo proprietário | Sony `KD-55X9000H` |
| Fabricante | `Sony` |
| Modelo Android | `BRAVIA VH1` |
| Dispositivo | `BRAVIA_VH1` |
| Android / API | `12` / `31` |
| Build do firmware | `BRAVIA_VH1_PA-user 12 STT2.230505.001.S137 626241 release-keys` |

Esta unidade tem o Início original `com.google.android.tvlauncher` do Google e pacotes
Samba. Ela difere do [relato do X9000H com firmware chinês](sony-x9000h-cn.md),
que usa um pacote de Início da Dangbei. Compartilhar o nome X9000H não estabelece
que as escolhas de pacotes ou os passos de troca de launcher valham para outras variantes de firmware.

## Início original e troca

O componente original do Início era:

```text
com.google.android.tvlauncher/.MainActivity
```

O `com.gathin.tvhome/.MainActivity` personalizado foi instalado e iniciou
com sucesso. Durante a troca de Início, o pacote do Início original foi desativado com
`pm disable-user`. O resolvedor de HOME e a atividade em primeiro plano passaram então a
identificar o launcher personalizado. Isso registra a configuração testada, sem
estabelecer que desativar o Início original era necessário.

Uma reinicialização da TV manteve o Início personalizado e todos os estados de pacotes registrados. O
proprietário também confirmou que o Início personalizado apareceu depois de revogar as autorizações
de depuração, desligar a depuração e reiniciar a TV. Os assistentes de acessibilidade opcionais
de Início/Input não foram ativados.

Registre o componente do Início original e os estados de ativação dos pacotes antes de
alterá-los. A restauração do Início original no aparelho não foi exercitada
neste relato.

## Entradas de TV da Sony

O pacote de TV/player da Sony é o `com.sony.dtv.tvx`, com a atividade
`com.sony.dtv.tvx/.MainActivity`. A configuração local do launcher o usou como
`live_tv_package` e ocultou o bloco duplicado dele na grade de apps.

O menu Inputs listou HDMI 1-4, Video e Live TV. Selecionar HDMI 3 trouxe o
player de TV da Sony para o primeiro plano. Essa verificação de atividade estabelece o roteamento
da entrada; a captura de tela preta não estabelece a qualidade de imagem ou áudio.
A verificação agrupada posterior do proprietário, de apps/reprodução/HDMI/transmissão, foi relatada como
bem-sucedida, sem detalhar cada entrada ou protocolo de transmissão. A recepção do sintonizador
não foi testada separadamente.

## Alterações de pacotes registradas

Três pacotes opcionais de limpeza foram desativados com `pm disable-user`:

- `tv.samba.ssm`
- `tv.samba.ssm.ui`
- `com.google.android.feedback`

O pacote do Início original, `com.google.android.tvlauncher`, foi uma quarta
alteração à parte. Nenhum pacote foi desinstalado. As quatro alterações e os 11 pacotes
já desativados antes deste trabalho mantiveram seus estados após a reinicialização, sem
pacotes desativados inesperados nem pacotes originalmente desativados reativados.
O Sony IDD e os componentes existentes de transmissão, voz e atualização de firmware foram
mantidos.

Estas são observações de uma unidade ao longo de um dia, e não uma recomendação geral
de desativação segura. Não é fornecida uma lista de debloat de vários dias em `examples/`.

## Alterações no launcher e limites da validação

- A compilação local usou padrões de recursos específicos da Sony e um SDK mínimo de
  31. Ela também mudou o tratamento do Início para manter o app em foco e depois
  acrescentou uma opção `ambient_glow` para ocultar o halo de fundo.
- O proprietário relatou que os botões testados do controle remoto físico funcionaram e que as
  verificações agrupadas de apps/reprodução/HDMI/transmissão passaram. Esses relatos são anteriores às
  atualizações de retenção de foco e do halo. A retenção de foco foi verificada depois com
  teclas injetadas e capturas de tela do launcher.
- O APK posterior sem halo e o tema local de papel de parede/calendário foram instalados;
  os arquivos do tema foram relidos e a aparência do papel de parede foi conferida. As
  verificações anteriores de reinicialização e do proprietário não estabelecem uma validação nova
  deste build mais recente. O painel do calendário de corridas estava fora da sua janela de exibição.
- Estabilidade por vários dias, espera/despertar, protocolos individuais de transmissão, entrada de
  voz, atualizações de firmware, periféricos USB e recepção do sintonizador não foram
  verificados de forma independente.

Este relato omite endereços de rede, números de série de hardware, Android IDs, dados de
contas, preferências de apps instalados, capturas de tela e dumps brutos.

## Acompanhamento posterior das teclas do controle (24 de outubro de 2026)

Estas verificações usaram um fork pessoal v2.6.0 posterior no mesmo firmware Android 12 acima; elas não estabelecem o comportamento em um build upstream atual sem modificações.

- Com o HomeKeyService do fork, restrito a Apps, ativado, manter o Volume pressionado avançava apenas um passo. Desativar somente esse assistente restaurou o ajuste contínuo em uma verificação física A/B, com InputFilterEnabled=false. Retornar false no assistente para teclas não relacionadas não evitou o efeito colateral do filtro da plataforma.
- A captura simultânea no kernel e nos callbacks registrou o Volume - mantido pressionado por aproximadamente 1,98 segundo, enquanto o assistente recebeu Apps e Voltar, mas nenhuma direção de Volume. Um temporizador de repetição por software dentro desse serviço não poderia funcionar sem os callbacks de pressionar/soltar; a alternativa malsucedida foi removida.
- A tecla Apps do Sony TV VRC 001 foi observada como Android ALL_APPS (284), scan 580, uso HID 0x000c0544, vendor 054c/product 0c99. São dados do modelo de controle remoto, não um identificador único do aparelho.
- Um provedor de layout de teclado instalado à parte passou então a mapear apenas essa tecla Apps para uma categoria de abertura de aplicativo, com um alias direto para a Biblioteca no fork. O proprietário confirmou Apps a partir do Início e de outro app, Voltar e o Volume mantido nativo, e depois confirmou que o flash intermediário do Início tinha sumido. A posse do Início e o tema externo não mudaram, o assistente de filtro de teclas continuou desativado e nenhum vigia residente permaneceu após o teste delimitado.

O [código-fonte, as notas de configuração e de reversão do fork](https://github.com/Lzchyi/cleanyourtv/blob/v2.6.0-redesign/companions/sony-apps-layout/README.md) descrevem essa alternativa opcional. Ela reserva a categoria Calculator e precisa de uma configuração única pelo shell; não é uma opção do launcher original nem uma recomendação geral para outras TVs. A restauração automática do estado inicial foi praticada antes do teste aceito. A persistência após reinicialização, suspensão/despertar e reconexão do Bluetooth não foi testada para esse mapeamento.

Sobre o dilema geral entre filtro e repetição e como preservar serviços de acessibilidade existentes, veja [o guia de solução de problemas](../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir). Nenhuma limpeza adicional de pacotes é proposta.
