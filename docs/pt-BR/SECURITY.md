> Tradução para o português do Brasil de [SECURITY.md](../../SECURITY.md). Em caso de divergência, prevalece a página em inglês.

# Segurança

O CleanYourTV conversa com TVs via ADB e instala um launcher nelas, então uma falha de segurança aqui pode
chegar à sala de estar das pessoas. Relate de forma privada qualquer coisa que encontrar, não em uma issue pública.

## Como relatar

Use o relato privado de vulnerabilidades do GitHub: abra a
[aba Security](https://github.com/Gathin23/cleanyourtv/security) e escolha **Report a vulnerability**
(Relatar uma vulnerabilidade). Só o mantenedor vê o relato. Se isso não funcionar para você, escreva para
[hello@itsgathin.com](mailto:hello@itsgathin.com) com "Security" no assunto.

Inclua o que é afetado (o prompt, uma ferramenta em `tools/`, o launcher, uma lista de debloat),
os passos para reproduzir e o que um invasor poderia fazer com isso.

## O que conta

- O launcher (`com.gathin.tvhome`) fazendo algo que não deveria: acessando a rede, expondo
  dados a outros apps ou sendo induzido a abrir algo que não deveria.
- As ferramentas (`tools/tv.py`, `disable.sh`, `restore.sh`, `theme.sh`, `recovery.py`) executando comandos
  em um dispositivo ou computador para o qual não foram apontadas, ou tratando mal caminhos e entradas.
- Uma lista de debloat ou o prompt levando a uma TV que não pode ser restaurada com `tools/restore.sh`.
- Qualquer coisa em um pull request que execute código na máquina de um colaborador ou mantenedor.

O ADB em si é poderoso por concepção. Ativar a depuração USB ou de rede permite que qualquer computador da sua
rede peça para se conectar, e a TV pede que você autorize. Desative a depuração quando terminar.

## O que acontece depois

Você recebe uma resposta em poucos dias. As correções entram na `main` com crédito para você, a menos que
prefira ficar no anonimato. Dê à correção uma chance razoável de ser lançada antes de publicar os detalhes.
