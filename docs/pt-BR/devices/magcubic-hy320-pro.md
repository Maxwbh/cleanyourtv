> Tradução para o português do Brasil de [docs/devices/magcubic-hy320-pro.md](../../devices/magcubic-hy320-pro.md). Em caso de divergência, prevalece a página em inglês.

# Magcubic HY320 Pro

Observado na unidade de um dono: **Android 14 (SDK 34)**, firmware **`Projector_20260713.153921`**.
O código-fonte do launcher mantido à parte também reconhece **`Projector_20261014.163241`**.
Essa entrada na lista de permitidos não estabelece testes físicos equivalentes de todos os controles nem do
caminho inicial de depuração no firmware mais novo; as observações abaixo se referem à build original.
Os relatos de HY320, HY320 Mini, HY300 e HY300 Pro, de nomes parecidos, não estabelecem compatibilidade
com este firmware. Não é fornecida nenhuma lista testada de pacotes a desativar; streaming, casting, lojas de
apps, atualizações de firmware e componentes não identificados do projetor foram mantidos.

## Home e controles do projetor

A instalação comum de APK de usuário e um tratador de HOME de terceiros funcionaram com o launcher
personalizado do dono, baseado no CleanYourTV. Home/Voltar físicos, volume incluindo repetição ao segurar,
acesso aos controles do projetor, imagem/áudio HDMI e reprodução de streaming foram confirmados pelo dono
durante o desenvolvimento. A reinicialização normal nessa Home personalizada também foi confirmada. Essas
observações não são uma validação física de cada build upstream atual nem da nova divisão em edições sem
assistente, que ainda aguarda verificação física.

Mantenha o MagcubicOS original instalado e ativado. O componente Home dele é
`com.htc.magcubicos/com.htc.magcubicos.activity.MainActivity`; ele fornece os caminhos normais de
configurações do fabricante e de controle do projetor. Não o desative com base na lista de um modelo não
relacionado.

## Depuração e implementação separada do launcher

A página comum do fabricante de Developer mode (modo desenvolvedor) expõe chaves separadas de depuração USB
e de depuração ADB; elas não são a mesma coisa que a página de Depuração sem fio pareada do Android. Antes
de instalar o launcher personalizado, o dono usou o **Activity Launcher** (pacote instalado
`de.szalkowski.activitylauncher.oss`) para abrir a página normal de Opções do desenvolvedor do Android. Este
é um caminho de instalação/configuração de uma única vez, não uma recomendação para deixar a depuração pela
rede ativada. A base de referência salva registra exatamente este caminho:

1. No Activity Launcher, encontre o pacote de Configurações do Android **`com.android.tv.settings`** e a
   activity **`com.android.tv.settings.system.development.DevelopmentActivity`** dele.
   O componente completo é `com.android.tv.settings/.system.development.DevelopmentActivity`.
2. Abra essa activity, depois **Wireless debugging** (Depuração sem fio) e
   **Pair device with pairing code** (Parear dispositivo com código de pareamento).
   Aceite no projetor os avisos normais de consentimento de rede/depuração do Android.
3. Use o endpoint de pareamento exibido com `adb pair <projector-ip>:<pairing-port>` e digite o
   código no prompt do terminal. Depois use `adb connect <projector-ip>:<connection-port>` com o
   endpoint de conexão separado mostrado pela Depuração sem fio. Não publique códigos nem endpoints.
4. Após instalar e verificar, desligue a **Depuração sem fio**, remova o pareamento do computador
   e revogue as autorizações de depuração. Desative qualquer depuração ADB/USB do fabricante ativada para a
   configuração. Verifique a porta de Depuração sem fio usada com
   `tools/adb-closed.py <projector-ip> <port>` antes de uma reinicialização normal, depois verifique a porta
   5555 com `tools/adb-closed.py <projector-ip>`.
   Somente uma recusa explícita de conexão estabelece o fechamento; um timeout é inconclusivo.
   `adb disconnect` sozinho não desliga o serviço de depuração do projetor.

O Activity Launcher é a ferramenta de abrir activities usada nesta unidade, não um cliente ADB nem um
requisito para substituir a Home. Instalar apenas o Projectivy ou o Bare launcher não expôs a página de
pareamento. Não substitua por uma activity de fábrica/serviço se esta activity não existir ou não estiver
acessível. A depuração USB não é necessária para este caminho por Wi-Fi pareado; em alguns firmwares ela
pode afetar o funcionamento de host USB. Mantenha a autenticação e feche o acesso de depuração depois de
usar. Nenhum menu de fábrica, root, gravação de firmware ou modificação de partição de sistema foi usado.

O [Magcubic HY320 Pro Launcher](https://github.com/KeyErrorFinn/cleanyourtv-magcubic-hy320pro-launcher),
mantido à parte, oferece uma tela Início personalizada com configurações originais simples ou páginas reestilizadas
que abrem os controles originais onde as operações diretas não estão disponíveis. Essas edições da branch
padrão funcionam com a depuração desligada após a configuração. O código-fonte, as permissões, os limites de
compatibilidade e as instruções de recuperação estão documentados nesse projeto. Não copie a calibração nem
o estado privado de outro dono.
