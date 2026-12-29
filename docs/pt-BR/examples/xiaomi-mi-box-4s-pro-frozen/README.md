> Tradução para o português do Brasil de [examples/xiaomi-mi-box-4s-pro-frozen/README.md](../../../../examples/xiaomi-mi-box-4s-pro-frozen/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi Mi Box 4S Pro (MiTV-AZFP0 / frozen)

Android 9 / API 28 do mercado chinês, firmware `23.5.10.1035`. Este box é diferente
do Mi Box S global (`MIBOX4` / `oneday`) e do Mi Box 3 (`MIBOX3` / `once`).

Isto segue o [relato inicial do aparelho](../../devices/xiaomi-mi-box-4s-pro-frozen.md)
e a [PR #2691](https://github.com/Gathin23/cleanyourtv/pull/2691).
A primeira sessão no aparelho foi em 2026-10-30. Em 2026-11-02 quem é dono relatou dois
dias de uso intenso no fim de semana sem problemas; em 2026-11-05 essa pessoa também
confirmou testes bem-sucedidos de transmissão (casting) e de espera/despertar pelo controle físico.

## Escopo e recuperação

A lista contém 12 pacotes: quatro já estavam desativados antes da sessão, e oito foram
desativados em pequenos lotes com as ferramentas do projeto. O SDK de jogos, o gravador,
o calendário e a galeria são escolhas de quem é dono; comente qualquer recurso de que você
precise. Nenhum pacote foi desinstalado e nenhum dado de app foi apagado.

Execute a partir da raiz do repositório:

```sh
TV_HOST=<tv ip> tools/disable.sh examples/xiaomi-mi-box-4s-pro-frozen/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/xiaomi-mi-box-4s-pro-frozen/debloat.txt com.mitv.tvhome
```

Guarde a lista aplicada e o registro de recuperação. O restore devolve a linha de base
registrada: um pacote que já estava desativado antes de aplicar esta lista continua
desativado. Uma sessão anterior precisa usar a lista e o registro originais dela; esta
lista cumulativa não substitui o registro de recuperação da sessão original de oito pacotes.

O Início original `com.mitv.tvhome/.MainActivityUserMode` foi mantido ativado. Xiao AI,
loja de apps da Xiaomi, OTA, serviços de transmissão, Bluetooth, teclado Sogou, Android
WebView, instalador de pacotes, TV Manager, TVPush e apps de reprodução instalados também
foram mantidos ativados. Esta lista não precisa de launcher substituto. Uma instalação
pré-existente do Aerial 1.30 continuou presente, mas a tomada do Início não foi estabelecida e
o launcher de referência do projeto não foi instalado nem testado.

## O que foi conferido

- Os doze estados de pacotes desativados foram relidos depois de um reinício completo em
  2026-10-30. O Início da Xiaomi voltou; quem é dono confirmou o Xiao AI, imagem e áudio de
  vídeo. O verificador do projeto não informou nenhum desvio nas oito novas mudanças.
- As configurações da Xiaomi e a página inicial da loja de apps abriram.
- A restauração/reaplicação foi exercitada para o TV QS, o controle na nuvem, o conteúdo web
  e o plugin de compras. Os quatro pacotes desativados antes continuaram desativados. Os
  quatro apps de escolha de quem é dono, posteriores, foram registrados, mas a restauração
  deles não foi exercitada separadamente.
- Quem é dono relatou dois dias de uso intenso sem problemas em 2026-11-02, depois
  confirmou que a transmissão e a espera/despertar funcionaram em 2026-11-05. Não foram
  registrados o aparelho/app/protocolo de origem da transmissão nem a contagem de ciclos de
  espera/despertar; nenhuma afirmação mais ampla sobre cobertura de protocolos ou ciclos
  repetidos é feita.

## Limitações e atualizações

A evidência do estado dos pacotes é do reinício de 2026-10-30; uma conexão de
acompanhamento somente leitura em 2026-11-06 foi redefinida antes da releitura do estado.
Não se afirma nenhuma nova releitura de estado ou de firmware para aquele dia. O
download/instalação de apps e a instalação OTA não foram testados. Não se afirma nenhum
benchmark geral de desempenho nem percentual de aceleração.

O plugin de compras estava ativado quando a versão `6.8.24` foi inspecionada, apesar de uma
desativação anterior em outra versão; a causa é desconhecida. Ele foi desativado de novo e
continuou desligado após o reinício testado. Confira de novo depois de uma atualização de app
ou firmware em vez de presumir que os estados de desativação persistem. Desligue a depuração
de rede quando terminar.
