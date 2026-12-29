> Tradução para o português do Brasil de [docs/devices/skyworth-hp4416-tvplus.md](../../devices/skyworth-hp4416-tvplus.md). Em caso de divergência, prevalece a página em inglês.

# SkyworthDigital HP4416-TVplus / TVPLUS BOX

Relato de proprietário feito por [gggg-unit](https://github.com/gggg-unit), verificado em Android TV 14 /
API 34, device HP44H, firmware `UKG3.260404.001.C02.00.085_20260723`, patch de segurança 2026-06-05.
O box usa um Amlogic S905X4, cerca de 2 GB de RAM e Android `armeabi-v7a` de 32 bits.

Este é um relato curto feito no aparelho, não uma lista de debloat testada por vários dias. A marca da
operadora não torna a lista do SDMC DV6069Y com Android 10 aplicável a este firmware.

## Comportamento da Home

O launcher Google de fábrica reivindica HOME com prioridade 2; o Projectivy reivindica com 0. Um assistente de
acessibilidade pode exibir um launcher diferente do selecionado pelo resolvedor de pacotes do Android.
Depois que o launcher de referência foi instalado e o box reiniciado, o botão Início físico ainda abria a tela
de fábrica do Google. Mantenha o launcher de fábrica e o assistente de configuração ativados; abrir uma
activity explicitamente ou injetar uma tecla não comprova que o botão Início físico foi redirecionado.

## A gestão da operadora é mais do que um pacote Android

O APK `com.sdt.android.tr369` instalado é a versão 1.0.39 (versionCode 10039), em
`/system/app/SdtTr369/`, com o UID de sistema compartilhado. A pedido do proprietário, ele foi desativado
para o usuário Android 0 usando a ferramenta de desativação protegida existente, com o registro de recuperação
guardado. O APK e os dados foram mantidos para restauração. Este box tem apenas esse usuário Android.

Depois de um reinício, o pacote continuou desativado para o usuário, sem processo nem serviço ativo. O
proprietário confirmou funcionamento normal do controle físico, da reprodução, do som e do Wi-Fi. O launcher
de fábrica, os componentes de transmissão, os serviços do controle e o atualizador separado `com.sdt.ota`
foram mantidos ativados. Os fluxos de atualização e suporte remoto conduzidos pela operadora não foram
testados após a mudança.

Uma auditoria de processos somente leitura, mesmo assim, encontrou estes componentes independentes do firmware
ainda em execução:

- `skyworth_tr069_hidl`, um processo nativo rodando como root;
- o serviço Android `com.skyworth.android.tr069`;
- scripts de registro com nomes TR369, iniciados por `init.tr369.scripts.logcat.rc`, gravando arquivos logcat
  locais rotativos em `/data/tcpdump/`.

Portanto, desativar o APK TR369 não interrompe toda a gestão da operadora nem os registros do firmware.
O envio efetivo desses arquivos de log locais não foi demonstrado. Não foram usados acesso root, edições do
init, alterações de APKs de sistema nem encerramento de daemons nativos.

Um teste de rede externo também encontrou uma conexão TCP 8010 correlacionada ao nome de host do ACS, enquanto
a configuração do fabricante indicava TCP 8086 para o TR069. Uma regra temporária para a 8010 recebeu uma
tentativa de conexão natural; verificações controladas em IPv4 e IPv6 confirmaram a regra da 8086. Bloquear
apenas a 8086 teria deixado passar o tráfego observado na 8010. Essas observações não identificam todos os
canais de gestão nem decodificam seus comandos, e a filtragem no roteador não faz parte do procedimento de
limpeza deste repositório.

Desativar este agente é uma decisão opcional do proprietário para este firmware exato: isso remove o canal de
suporte, diagnóstico e coordenação de atualizações do agente. Manter o atualizador separado ativado não prova
que todo fluxo de OTA ainda funciona. Use o [procedimento de restauração](../restore.md) existente com a mesma
lista salva e o mesmo registro de recuperação para desfazer uma desativação; a ferramenta de restauração
também reaplica as configurações de Home e animação salvas naquele registro. Confira novamente o estado dos
pacotes após atualizações de firmware.

Nenhuma lista geral de desativação é fornecida. APKs brutos, capturas, credenciais e identificadores únicos
de aparelhos foram excluídos deste relato.
