> Tradução para o português do Brasil de [addons/winter-cabin/README.md](../../../../addons/winter-cabin/README.md). Em caso de divergência, prevalece a página em inglês.

# Winter Cabin

Uma sala de inverno silenciosa (Winter Cabin = Cabana de inverno) com neve caindo, uma lareira tremeluzente, luzes
de árvore cintilantes e uma poltrona com uma manta. Desenhada na TV com o Canvas do Android; sem recursos externos.

Abra o bloco do app **Cabana de inverno** ou aceite o cartão de módulo dele no CleanYourTV e aperte **OK** para
ver a cena em tela cheia. **Voltar** fecha a prévia. Para torná-la a sua proteção de tela de inatividade,
selecione **Cabana de inverno** nas configurações de proteção de tela do Android TV (geralmente em **Preferências do
dispositivo**). Use as configurações de inatividade e suspensão que a sua TV já tem. Isto não é um papel de parede da
tela inicial, não altera o launcher e não se define sozinho como a sua proteção de tela.

## Permissões

Nenhuma. O manifesto não solicita permissões. A `android.permission.BIND_DREAM_SERVICE`
no serviço de proteção de tela limita o vínculo ao Android; o app não solicita essa
permissão. Não há receptor de inicialização, polling em segundo plano, sobreposição, coleta de dados nem
acesso à rede. A prévia mantém a tela acesa só enquanto está aberta; a proteção de tela roda
só quando iniciada pelo Android. A animação para quando a visualização deixa de estar visível ou ativa.

## Compilar

A partir desta pasta, com o JDK 17 e o Android SDK 34, execute
`./gradlew testReleaseUnitTest lintRelease assembleRelease` (`gradlew.bat` no Windows).
Veja o [guia de complementos](../README.md#como-funciona-um-complemento) para os passos de compilação a partir do código-fonte
e de instalação. Android 8.0 (API 26) é o SDK mínimo declarado, não uma afirmação de teste em todas as versões.

## Testado em

Hisense SmartTV 4K FFM (Android TV 11, firmware 00.00.01.38): o cartão de módulo foi
descoberto, o destino dele exibiu a prévia animada, e a proteção de tela selecionada no Android
iniciou a frio, sem o processo do complemento em execução. A neve, o fogo e as luzes da árvore se moveram
nos dois modos, e Voltar os fechou. A TV não foi reiniciada nem deixada até atingir o tempo de inatividade durante
este teste.

## Atribuição

MIT, sob a [licença](../../../../LICENSE) do repositório. Cena procedural original de
[TylerBuza](https://github.com/TylerBuza) com assistência de IA para programação. A Activity e o
DreamService seguem os padrões dos complementos do CleanYourTV; o wrapper do Gradle mantém a licença
Apache 2.0 original dele. Contexto: [proposta do Winter Cabin](https://github.com/Gathin23/cleanyourtv/discussions/4010).
