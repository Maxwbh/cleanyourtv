> Tradução para o português do Brasil de [examples/google-tv-streamer-4k-kirkwood/README.md](../../../../examples/google-tv-streamer-4k-kirkwood/README.md). Em caso de divergência, prevalece a página em inglês.

# Google TV Streamer: mantenha o Cast e o Início original ativados

Testei isto no meu Google TV Streamer, dispositivo `kirkwood`, Google TV 14, SDK 34, build
`UTTK.260317.003`, de 20 a 28 de outubro de 2026. Não tive problemas de estabilidade no uso diário
nesse período. Esta [lista que preserva o Cast](../../../../examples/google-tv-streamer-4k-kirkwood/debloat-keep-cast.txt), com cinco pacotes, é um subconjunto da
[lista original](../../../../examples/google-tv-streamer-4k-kirkwood/debloat.txt). Mantive o launcher e o assistente de configuração do Google ativados.

## Escolha a lista

Use `debloat-keep-cast.txt` para desativar feedback, registro de uso remoto e serviços de publicidade,
mantendo ativados os serviços de transmissão e de atualização de firmware. Ela também deixa ativados os apps de streaming,
o Assistente, o modo ambiente, o controle pelo celular, o Bluetooth, o teclado, a Play Store e o Play Services.

O `debloat.txt` original documenta uma passagem de Home diferente, incluindo desativar o setupwraith
e restaurar as credenciais do Cast depois de reinícios do receptor, e o loop de crash do `com.google.android.audioproxy`
que a desativação do assistente traz junto (o cabeçalho dele tem o trace e a saída).
Não usei essa passagem neste teste. Não aplique as duas listas se quiser manter o
setupwraith ativado.

Os comandos de aplicar e desfazer estão no cabeçalho de cada lista. Só desative pacotes que estavam ativados no
seu backup. Deixei como estava o stub de recomendações desativado de fábrica; ele não está nesta lista.

## Comportamento do Início na minha unidade

Quando desativei `com.google.android.apps.tv.launcherx`, a `RecoveryActivity` do setupwraith assumiu o
HOME, embora `cmd package set-home-activity` informasse sucesso. Reativei imediatamente o
launcher original e nunca desativei o setupwraith. Manter os dois ativados preservou o Cast e os botões
originais do controle, sem o ritual de ativar/esperar/desativar para as credenciais.

Só esta lista deixa o Google TV como Início padrão.

## Verificação

Inspecionei os pacotes e suas activities/serviços antes de desativá-los. Apliquei as mudanças
em pequenos lotes, um comando de pacote por chamada de shell, e conferi capturas de tela e a navegação no
aparelho. Testei os botões físicos Home, Netflix, YouTube, Settings/painel e Input,
e a transmissão do YouTube do celular para a TV depois do reinício. Todos funcionaram.

Em 28 de outubro, conferi que os cinco pacotes continuavam desativados e que o receptor Cast e os dois
pacotes de Home originais estavam ativados.
