> Tradução para o português do Brasil de [docs/devices/xiaomi-mi-box-4s-pro-frozen.md](../../devices/xiaomi-mi-box-4s-pro-frozen.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi Box 4S Pro (MiTV-AZFP0, frozen)

Box de streaming do mercado chinês, lida em 2026-10-30 antes de qualquer mudança. Esta página é
o relato de aparelho daquela única sessão; a lista em que ele se transformou é
[`examples/xiaomi-mi-box-4s-pro-frozen/`](../../../examples/xiaomi-mi-box-4s-pro-frozen/debloat.txt) -
mesma box, mesmo build, doze pacotes, com os relatos posteriores do proprietário por trás. É no README dela que
ficam a lista publicada, a linha de recuperação e o que ainda não foi testado.

## Aparelho e escopo

| Campo | Valor observado |
| --- | --- |
| Modelo | `MiTV-AZFP0` |
| Dispositivo / placa | `frozen` |
| Android | 9 / API 28 |
| ID de exibição do firmware | `23.5.10.1035` |
| Campos de build do fingerprint | Android 9, `PPR1.180610.011`, incremental `1035`, `user/release-keys` |
| ABI de aplicativos | `armeabi-v7a,armeabi` |
| Memória | `MemTotal: 2056184 kB` (cerca de 2 GB) |
| Rede usada nos testes | Wi-Fi |
| Home original | `com.mitv.tvhome/.MainActivityUserMode` |

Este não é o `MIBOX3` / `once` nem o `MIBOX4` / `oneday`. A principal referência para a
seleção de pacotes foi o [relato MFTP0 de firmware chinês](../../../examples/redmi-mitv-mftp0/debloat.txt),
com cada pacote proposto conferido nesta box. Nenhum firmware foi gravado, nenhum
pacote do sistema foi desinstalado e nenhum dado de app foi apagado.

## Pacotes desativados observados

Os estados a seguir foram lidos de volta depois de um reinício completo neste firmware.
Os quatro primeiros pacotes já estavam desativados no início da sessão;
os oito restantes foram aplicados usando `tools/disable.sh` em pequenos lotes.
Esta tabela registra observações, não uma instrução para aplicar a lista de outro modelo.

| Pacote | Motivo / limite da validação |
| --- | --- |
| `com.miui.tv.analytics` | Análise de dados da TV; já desativado antes desta sessão |
| `com.miui.analytics` | Host de análise de dados; já desativado antes desta sessão |
| `com.xiaomi.statistic` | Envio de estatísticas; já desativado antes desta sessão |
| `com.xiaomi.mitv.shop` | Compras na TV; já desativado antes desta sessão |
| `com.xiaomi.tvqs` | Relatórios de qualidade: receivers de log/envio/DropBox e um `performance.MitvPerfService` residente |
| `com.mitv.cloudcontrol` | Controle na nuvem: receivers de rede/boot e um `DownloadService` residente |
| `com.xm.webcontent` | Contêiner web promocional; o `FetchReceiver` dele trata os eventos de início da proteção de tela e de boot. Não é o Android WebView central |
| `com.mitv.shoplugin` | Plugin de compras do Taobao, versão `6.8.24`; ativado no início apesar de uma desativação anterior em uma versão diferente. A causa dessa mudança é desconhecida |
| `com.xiaomi.gamecenter.sdk.service.mibox` | SDK de jogos, não usado por este proprietário |
| `com.xiaomi.screenrecorder` | Gravador de tela, não usado por este proprietário |
| `com.xiaomi.mitv.calendar` | Calendário, não usado por este proprietário |
| `com.mitv.gallery` | Galeria da Xiaomi e o serviço de push dela, não usados por este proprietário; dados de fotos preservados |

Antes do primeiro lote, o TV QS usava cerca de 9,1 MiB de PSS e o controle na nuvem cerca de
4,7 MiB de PSS. O contêiner web e o plugin de compras não tinham processo rodando
nessa amostra. Depois da desativação, o dump de serviços deixou de listar os serviços de TV QS,
controle na nuvem e galeria. Nenhum benchmark repetível de latência/CPU geral
foi feito; estas observações não estabelecem uma economia fixa de memória nem um
percentual de aceleração.

## Mantidos ativados

- O serviço central do fabricante `mitv.service`, o Início original e `com.droidlogic`.
- Configurações da Xiaomi, Bluetooth, teclado Sogou, Android WebView, instalador de pacotes
  e diálogos de VPN.
- Controle por voz, TV Manager e TVPush. A lista de permissão de instaladores e as dependências
  de voz do relato MFTP0 foram um motivo para deixá-los como estavam, não uma prova de que a
  mesma dependência foi estabelecida neste firmware.
- A loja de apps da Xiaomi e `com.xiaomi.mitv.upgrade` (atualizações de firmware).
- Transmissão: `com.xiaomi.mitv.smartshare`, `com.xiaomi.miplay`,
  `com.duokan.airkan.tvbox` e `com.xiaomi.wfdsinkhelperservice`.
- Todos os apps de vídeo/streaming instalados e o Mi Home.

## Verificações e trabalho restante

- As Configurações da Xiaomi abriram; o proprietário confirmou que o controle por voz do Xiao AI funcionou.
- Um reinício real foi concluído (`sys.boot_completed=1`, uptime zerado); os doze
  pacotes acima continuaram desativados e o Início original era a janela em foco.
- `tools/check.py` não informou divergência nas oito mudanças feitas nesta sessão.
- Depois do reinício, o proprietário confirmou imagem e áudio de vídeo em um app de streaming
  habitual. A página inicial da loja de apps da Xiaomi carregou, mas instalar/baixar um app
  não foi testado.
- `tools/restore.sh` foi exercitado no primeiro lote (TV QS, controle na nuvem,
  contêiner web e plugin de compras), e depois esse lote foi reaplicado. Os estados
  dos pacotes foram lidos de volta; os quatro pacotes já desativados antes continuaram desativados.
  Os quatro pacotes posteriores, escolhidos pelo proprietário, foram registrados pelo mesmo mecanismo de
  recuperação, mas a restauração deles não foi exercitada separadamente.
- A transmissão e a espera/despertar com o controle físico foram confirmadas pelo proprietário em
  2026-11-05, e dois dias de uso intenso foram relatados sem problemas em
  2026-11-02; o README da pasta registra o que não foi: o aparelho de origem da transmissão,
  o app e o protocolo, a quantidade de ciclos de espera/despertar, o download de apps e a instalação
  de OTA. Manter um pacote ativado não é uma aprovação funcional dele.

## Home e ADB

O Início original nunca foi desativado. Uma instalação preexistente do Aerial 1.30 e os serviços de
acessibilidade/notificação dele foram mantidos, então esta sessão não
mediu o desempenho do launcher de referência nem estabeleceu a tomada do Home.
Antes, `set-home-activity` para o Aerial retornou `Success` enquanto o Início continuava
resolvendo para a Xiaomi; o proprietário também viu a tecla Início física voltar para a Xiaomi.
Nenhum build com ID de aplicativo da lista de permissão foi testado nesta box.

O transporte ADB padrão do Google estava offline enquanto a porta ADB TCP da box estava
acessível; o cliente Python do projeto conectou com sucesso. Desligue a depuração
de rede na box quando terminar.

Os backups e o registro de recuperação são privados. Mudanças futuras devem continuar
usando a mesma lista registrada com `tools/disable.sh` e `tools/restore.sh`, não uma
ativação geral de todos os pacotes nem o procedimento de desativação do Início de outro modelo.
