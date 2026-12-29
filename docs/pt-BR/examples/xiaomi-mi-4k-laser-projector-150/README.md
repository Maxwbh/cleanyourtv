> Tradução para o português do Brasil de [examples/xiaomi-mi-4k-laser-projector-150/README.md](../../../../examples/xiaomi-mi-4k-laser-projector-150/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi 4K Laser Projector 150" (MiProjL1)

Testado no device `angleeUHD`, Android TV 9 (SDK 28), build `PQ3B.190705.003.3117`, com 2 GB de RAM.
Esta é uma placa diferente da MiProjM05 / `eva` em `examples/formovie-mprojm05`. Também não é o
Xiaomi Smart Projector L1 Pro (C045RGN / `tianshan`), um modelo MediaTek com Android 14 em
`examples/xiaomi-smart-projector-l1-pro-tianshan`.

A lista de debloat foi aplicada em pequenos lotes em 30 de novembro de 2026 e usada desde então; foi verificada
de novo em 2 de dezembro de 2026. A tela inicial, o Wi-Fi, a imagem por HDMI, o foco automático, o keystone
manual e os botões Início e Voltar do controle físico funcionaram, e nada se reativou sozinho após reinícios.

Uma segunda unidade, um projetor Xiaomi Mijia 4K no build mais antigo `PQ3B.190705.003.2978`, rodou a lista a
partir de 27 de novembro de 2026 por três semanas sem nada se reativar. O Wi-Fi salvo dela pertence a
`android.uid.system`, não ao setupwraith. Ela também tinha o serviço de acessibilidade do Projectivy Launcher
capturando a tecla Início, que precisa ser desligado antes da passagem do launcher (tela inicial). Os pacotes
extras que ela desativou, entre eles `com.fengmi.autofocustest`, estão comentados no fim do `debloat.txt`.

## Aplicar, passagem do launcher e desfazer

Aplique os pacotes primeiro. O launcher original de propósito não é uma linha ativa na lista:

```bash
TV_HOST=<projector ip> tools/disable.sh examples/xiaomi-mi-4k-laser-projector-150/debloat.txt
TV_HOST=<projector ip> launcher/build-and-install.sh
```

O script de instalação descobre `com.google.android.tvlauncher` como a tela inicial original, instala o
CleanYourTV e desativa a tela inicial original somente depois que o novo launcher responde pela tela inicial.
Mantenha `com.google.android.tungsten.setupwraith` ativado: o script verifica se ele é o dono da rede Wi-Fi salva
antes de fazer a passagem.

Desfaça a lista e a passagem do launcher original com:

```bash
TV_HOST=<projector ip> tools/restore.sh examples/xiaomi-mi-4k-laser-projector-150/debloat.txt com.google.android.tvlauncher
```

## Pacotes de que este projetor precisa

| Pacote | Por que fica |
|---|---|
| `com.google.android.tungsten.setupwraith` | Na unidade testada, ele é o dono da rede Wi-Fi salva ativa. Desativá-lo pode fazer a rede ser esquecida e remover o acesso ao Wi-Fi e ao ADB. |
| `com.fengmi.projector.imaging` | Activities de foco automático normal, keystone automático e keystone manual. |
| `com.fengmi.projector176FGN` | Um overlay do fabricante cujo alvo é `com.fengmi.projector.imaging`, não um app independente. |
| `com.fengmi.autofocustest` | Teste de foco automático de fábrica não testado; deixado ativado e nunca aberto. O foco automático normal não precisa que ele seja aberto. |
| `com.fengmi.platform`, `com.fengmi.fmsettings` | Plataforma e configurações do projetor. |
| `com.formovie.fmutils`, `com.formovie.launchboard` | Utilitários da Formovie e painel de abertura de apps. |
| `com.fengos.fmexplorer` | Gerenciador de arquivos e player de mídia USB da Formovie. |
| `com.droidlogic.tvinput`, `com.android.tv`, `com.google.android.tv` | Tratamento de HDMI/entradas e Live Channels. |
| `com.google.android.tv.remote.service` | Serviço de controle pelo celular; escolha do dono, mantido na unidade testada. |

Nenhum atualizador de firmware foi desativado, e os pacotes de configurações do Android e do projetor foram
mantidos. A instalação de uma atualização de firmware de verdade não foi testada.

`com.fengmi.testsuite` é desativado pela lista e nunca foi aberto. Activities de fábrica ou de teste podem
definir flags que o ADB não consegue desfazer; não as abra para ver o que fazem.
`com.google.android.leanbacklauncher` também é deixado em paz porque essa família de projetores pode reativá-lo
no boot.

## Foco automático e keystone

O app de imagem exporta estes aliases de activity:

| Componente | Resultado na MiProjL1 |
|---|---|
| `com.fengmi.projector.imaging/.alias.FocusActivity` | Foco automático normal; abriu com sucesso depois que o Camera2 foi desativado e depois de reiniciar. |
| `com.fengmi.projector.imaging/.alias.KeystoneActivity` | Keystone manual; abriu com sucesso depois de reiniciar. |
| `com.fengmi.projector.imaging/.alias.AutoKeystoneActivity` | Presente, mas não testado. |

Elas podem ser abertas diretamente sem um assistente de teclas:

```bash
TV_HOST=<projector ip> tools/tv.py 'am start -n com.fengmi.projector.imaging/.alias.FocusActivity'
TV_HOST=<projector ip> tools/tv.py 'am start -n com.fengmi.projector.imaging/.alias.KeystoneActivity'
```

A instalação testada **não** ativou `HOME_KEY_SERVICE=1`. Na MiProjM05, relacionada, vincular o assistente de
teclas faz uma tecla de volume mantida pressionada avançar apenas um passo em vez de repetir. Até essa troca ser
testada na MiProjL1, prefira a instalação normal e abra as activities de imagem sem assistente. As descobertas
sobre o controle do modelo relacionado estão em `examples/formovie-mprojm05/README.md`.

## HDMI e entradas

O menu Inputs padrão do launcher listou a entrada HDMI da DroidLogic e abriu uma fonte real com sucesso. Não foi
preciso nenhum `input_action` específico do aparelho, fallback de painel de fontes nem mapa de números de
entrada. Mantenha o serviço de entrada da DroidLogic e os dois pacotes de TV acima. Nenhum sintonizador de
transmissão foi testado.

## O ADB pela rede volta no boot com a depuração USB

Com a depuração USB ativada, este build define `service.adb.tcp.port=5555` e aceita conexões ADB pela rede,
inclusive depois de um reinício. Não basta fechar a conexão atual nem presumir que um reinício a feche.

Quando terminar, revogue as autorizações de depuração USB no projetor, desligue a depuração USB, reinicie e
verifique:

```bash
tools/adb-closed.py <projector ip>
```

Só o resultado `closed` dele conta. Essa verificação informou a porta 5555 fechada depois do último reinício na
unidade testada. Nenhum endpoint separado de Depuração sem fio foi encontrado neste build Android 9.

## Estatísticas do launcher neste firmware

Definir `show_stats` como `true` em `launcher/app/src/main/res/values/config.xml` mostra memória e armazenamento
aqui. O campo de CPU é omitido porque este firmware não deixa o app de launcher comum ler nem `/proc/stat` nem os
contadores de reserva do cpuidle. Esse é o comportamento esperado do Android, não um pacote removido pela lista
de debloat.
