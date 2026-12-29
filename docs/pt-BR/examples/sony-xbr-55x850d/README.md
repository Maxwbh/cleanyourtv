> Tradução para o português do Brasil de [examples/sony-xbr-55x850d/README.md](../../../../examples/sony-xbr-55x850d/README.md). Em caso de divergência, prevalece a página em inglês.

# Sony BRAVIA XBR-55X850D

Testada pelo dono em **Android TV 8.0.0 (API 26), firmware Sony 6.827**. O Android informa
o nome genérico de modelo `BRAVIA 4K 2015`; não use esse rótulo sozinho para identificar um aparelho.
Um **Roku Ultra LT no HDMI** fornece o streaming nesta montagem.

A [lista de debloat](../../../../examples/sony-xbr-55x850d/debloat.txt) contém exatamente os **19 pacotes de fato
desativados para o usuário 0**. Nada foi desinstalado nem teve os dados de app apagados.
Use-a como um ponto de partida específico de firmware, não como uma lista universal da Sony. A
janela de observação é curta: cerca de dois dias de uso, uma reinicialização controlada
da TV, um início após tirar e recolocar na tomada e um início posterior depois de mais de 24 horas desligada.
Nenhum pacote desta lista precisou ser reativado nessa janela.

## Configuração da tela Início e das entradas

A build testada foi o CleanYourTV **v2.3**, compilado do commit
`6bcd649bfd6fb4ed0e448c369a258b672a0a1a0b`. Somente a configuração do launcher específica do aparelho
foi mudada; nenhum código Java do launcher foi mudado:

- `live_tv_package`: `com.sony.dtv.tvx`.
- Primeira entrada de `dock_apps`: `com.sony.dtv.tvx`, seguida de Netflix, Prime Video
  e YouTube na build deste dono.
- `module_cards`: `false`.
- `reduced_motion`: `true`.

**Mantenha `com.sony.dtv.tvx` ativado. Ele cuida da reprodução HDMI além da TV ao vivo.**
Selecione o Roku pelo menu Inputs real em vez de copiar o ID de entrada de hardware de outra TV.
O pacote da tela Início original é `com.google.android.tvlauncher`; o substituto é `com.gathin.tvhome`.

Compile, instale, abra e verifique a tela Início substituta enquanto a tela Início original ainda está
ativada. Só então conclua a transferência da tela Início e desative o launcher original.
Por isso a entrada do launcher é a última desta lista. Mantenha as proteções de
Home/entradas do upstream; não as contorne para forçar a lista.

## O que foi testado

- A nova tela Início renderizou; Settings abriu; a tela Início e a navegação de foco com o D-pad funcionaram
  por teclas injetadas/checagens de interface.
- O menu Inputs real identificou o Roku Ultra LT. A imagem/reprodução HDMI
  e o som audível foram confirmados pelo dono.
- Uma reinicialização controlada só da TV preservou a nova tela Início padrão e os 19 estados
  de desativação. Todos os outros estados originais de ativação de pacotes e os IDs físicos
  de entrada registrados foram preservados.
- A build do launcher e os **42 testes unitários** dele passaram no código-fonte testado acima.
  Isto é evidência histórica do aparelho/build, não uma afirmação de que o
  launcher upstream atual foi recompilado como parte desta submissão de exemplo.
- Os botões físicos Home/Input da Sony não foram confirmados pelo dono separadamente. Casting,
  DLNA e funções de voz foram deixados ativados, sem teste de ponta a ponta independente.

Os provedores de TV/entrada da Sony, CEC/BRAVIA Sync, controle/pareamento, teclado, Settings,
Google Play Services/Store, serviços MediaTek, atualização/recuperação de firmware e o
monitor de boot da Sony foram preservados. Os opcionais Smart Help, i-Manual, player nativo de música USB
e os apps Google/Crackle desta lista não eram necessários para este dono;
mantenha os que você usa. Reative `com.sony.dtv.b2b.vendorprotocol` se o seu
sistema de automação residencial precisar da descoberta Control4/SDDP dele.

## Observações de inicialização relatadas pelo dono

São observações individuais de botão do controle até a imagem ficar pronta, não
benchmarks instrumentados repetidos:

- **Antes da limpeza:** cerca de **100 segundos** após umas 24 horas desligada
  pelo controle, ainda ligada na tomada. Nessa ocorrência apareceu a animação de inicialização
  da Sony/Android, e foi confirmado à parte que houve um novo boot.
- **Depois da limpeza, início a frio com tirar/recolocar na tomada:** **48 segundos**.
- **Depois da limpeza, teste posterior de longa espera:** **26 segundos** após mais de
  **24 horas desligada**, relatado em 21 de outubro de 2026 depois do teste planejado
  de desligar pelo controle/ligada na tomada. Compare com a observação anterior de longa
  espera de 100 segundos, não com a condição de tirar/recolocar na tomada.

A espera mais curta é um resultado observado desta montagem, não uma prova de que um
pacote desativado específico causava a reinicialização anterior, nem de que não houve reinicialização
no teste posterior. Nenhuma medição de boot-ID posterior ao teste foi feita para o
relato de 26 segundos. Um experimento anterior separado com `remote_start=On` **não** tinha
impedido a ocorrência anterior de 100 segundos; essa configuração continuou ligada, e a
limpeza não mudou as configurações de energia nem de animação do Android. A opção
`reduced_motion` do launcher muda o movimento do launcher, não as configurações de energia do sistema.

Não se afirma nenhum percentual de economia de RAM: as amostras únicas de PSS do processo Home
não demonstraram redução.

## Recuperação e depuração

Use o registro de backup/recuperação do upstream para restaurar os estados originais dos pacotes e
a tela Início original. Restaure a tela Início original antes de desativar o substituto. Não
desinstale apps do sistema, não apague dados nem desative os serviços TVX/de entrada.

Neste firmware, a configuração de desenvolvedor se chama **ADB debugging**, não USB
debugging. Autorize somente o seu computador confiável e siga a orientação de segurança/encerramento
do ADB do repositório quando terminar.
