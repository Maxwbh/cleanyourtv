> Tradução para o português do Brasil de [docs/REMOTE.md](../REMOTE.md). Em caso de divergência, prevalece a página em inglês.

# Ajudando alguém em outra casa

Tudo neste repositório supõe que seu computador e a TV estão no mesmo Wi-Fi. Quando a TV está na casa dos
seus pais ou de um amigo, coloque um link privado do [Tailscale](https://tailscale.com) entre o seu
computador e a casa deles. A TV então se comporta exatamente como se estivesse na sua rede: o prompt,
`tools/tv.py`, as capturas de tela e a instalação do launcher funcionam sem mudanças, com um endereço `100.x.y.z`
no lugar do local. O plano pessoal do Tailscale é gratuito.

**Nunca encaminhe a porta 5555 do roteador deles para a internet.** O ADB dá controle total da TV, e
bots varrem a internet o tempo todo em busca de portas ADB abertas.

## O que você precisa

- Tailscale no seu computador, com a conta conectada. Os aplicativos para Mac e Windows reconhecem rotas de sub-rede
  sozinhos; no Linux, execute também `sudo tailscale set --accept-routes`. Seu computador não pode ser um dispositivo
  [com tag](https://tailscale.com/kb/1068/tags), já que máquinas com tag não alcançam as compartilhadas.
- Alguém junto da TV com o controle, ao telefone com você por cerca de vinte minutos.
- Uma das duas configurações abaixo.

## Opção A: Tailscale na TV

A configuração mais simples, quando a TV consegue executá-lo:

- **Android TV e Google TV:** Tailscale pela Play Store.
- **Fire TV:** Tailscale pela Amazon Appstore, na maioria dos dispositivos de 2018 em diante. Não no Fire TV
  Stick 4K Select, que usa o Vega OS (e que, de qualquer forma, não aceita debloat por ADB).

Ao abrir, o aplicativo mostra um QR code. Então, uma destas duas:

1. **Eles ficam com a TV na própria tailnet e a compartilham com você** (recomendado para a família). Eles
   leem o código com o celular e entram com a própria conta gratuita. Depois, no console de administração
   (Machines → a TV → **Share**), enviam um convite, e você o aceita. Você vê aquela
   única TV e nada mais da casa deles, e eles podem revogar o acesso quando quiserem.
2. **Ela entra na sua tailnet.** Eles leem o código e você entra com a sua conta no celular deles.
   É mais rápido, mas a TV passa a ser um dos seus dispositivos até você removê-la.

O endereço `100.x.y.z` da TV aparece no aplicativo Tailscale na TV e na sua lista de máquinas.

## Opção B: um dispositivo auxiliar como roteador de sub-rede

Use esta quando o Tailscale não instala na TV, ou quando eles preferem não tê-lo ali. Outro dispositivo
da casa deles encaminha sua conexão para o endereço local normal da TV:

- um Mac, PC com Windows ou máquina Linux que fique ligado durante a sessão, ou um Raspberry Pi para uma
  configuração permanente;
- uma Apple TV, pela opção Subnet Router do aplicativo Tailscale dela;
- um NAS Synology, com o Tailscale do Package Center. A página do Tailscale nele (DSM ou porta 5252) tem uma
  seção Subnet router, mas ela é somente leitura quando aberta de um dispositivo com tag. Sem SSH, uma
  tarefa única do Task Scheduler (Control Panel → Task Scheduler → Create → Triggered Task →
  User-defined script, usuário root, depois Run e apague-a) executa
  `/var/packages/Tailscale/target/bin/tailscale set --advertise-routes=192.168.1.0/24`; a
  configuração persiste;
- não um celular: os aplicativos para Android e iOS não conseguem rotear a rede da casa.

O auxiliar precisa estar na **sua** tailnet, porque máquinas compartilhadas não levam as rotas de sub-rede
para outras tailnets. (Se eles já têm uma tailnet, em um escritório, por exemplo, o inverso também funciona: eles
adicionam você como usuário, você adiciona a tailnet deles como segunda conta no seu aplicativo Tailscale e muda para
ela durante a sessão.) Instale o Tailscale nele e envie para você mesmo o link de login que ele mostra; abra-o
com a sua conta conectada. Depois, anuncie a rede da casa deles (os três primeiros números do endereço
da TV, nas configurações de rede dela):

```bash
# Mac (app independente sem a CLI: /Applications/Tailscale.app/Contents/MacOS/Tailscale set ...)
sudo tailscale set --advertise-routes=192.168.1.0/24
# Windows, PowerShell como administrador, depois de ativar o encaminhamento de IP
tailscale set --advertise-routes=192.168.1.0/24
# Linux, depois de ativar o encaminhamento de IP (https://tailscale.com/kb/1019/subnets)
sudo tailscale set --advertise-routes=192.168.1.0/24
```

Aprove a rota no seu console de administração: Machines → o auxiliar → Subnets → Edit. Você passa a alcançar a
TV no endereço local dela, por exemplo `TV_HOST=192.168.1.50`.

**As duas redes não podem se sobrepor.** Se a casa deles usa a mesma faixa que a sua (ambas
`192.168.1.x`, digamos), seu computador não consegue distinguir a TV deles de um dispositivo da sua casa. Use a opção A
ou conecte-se de outra rede.

## Conectando

Peça que ativem a depuração exatamente como no [Início rápido](../../README.pt-BR.md#início-rápido) e então:

```bash
TV_HOST=100.x.y.z tools/tv.py --probe
```

Eles aceitam "Allow USB debugging?" ("Permitir depuração USB?") na TV enquanto você está ao telefone. O resto do prompt
segue normalmente; diga ao seu assistente que a TV é remota e passe este endereço, para que ele não
a procure na sua própria rede.

**TVs que só oferecem Depuração sem fio** (alguns aparelhos Google TV): a descoberta por mDNS não atravessa o
túnel, então eles leem para você três coisas em Opções do desenvolvedor > Depuração sem fio: o endereço IP
e a porta daquela tela e, em Parear dispositivo com código de pareamento, a porta de pareamento e o código.
Pareie e conecte uma vez com o `adb` padrão:

```bash
adb pair 100.x.y.z:<pairing port> <code>
adb connect 100.x.y.z:<connect port>
```

Dois caminhos levam à TV a partir daí, e só um deles abre a porta em texto puro. Pelo próprio
pareamento, sem mais nada escutando: aponte `TV_ADB_BINARY` para esse mesmo `adb`, mantenha `TV_HOST`
com a porta de conexão da tela, e as ferramentas funcionam pelo transporte pareado
([tools/native-adb.md](../../tools/native-adb.md)):

```bash
export TV_ADB_BINARY=/absolute/path/to/adb
TV_HOST=100.x.y.z:<connect port> tools/venv/bin/python -I tools/tv.py --probe
```

Ou abra a porta 5555 e use o caminho normal do cliente: `adb -s 100.x.y.z:<connect port> tcpip 5555`, depois
`TV_HOST=100.x.y.z tools/tv.py --probe`. A porta 5555 costuma fechar na próxima reinicialização e sempre que a
Depuração sem fio é desligada e ligada, e a sessão faz as duas coisas (a seção Depois, abaixo, reinicia a TV); então
essa linha `tcpip` volta a cada vez. O caminho pareado não tem nada para reabrir, nem nada escutando na
5555 para fechar antes de você sair.

Com a opção B, use o endereço local da TV no lugar de `100.x.y.z`.

## O que importa mais quando você não está lá

- **O Wi-Fi é sua única entrada.** Tudo o que derruba a TV do Wi-Fi derruba você também, e só
  alguém junto da TV pode resolver. No Google TV, verifique quem é o dono da rede salva antes de desativar o
  assistente de configuração (`dumpsys wifi | grep -o 'cname=[^ ]*'`, veja
  [TROUBLESHOOTING.md](TROUBLESHOOTING.md)). Se aparecer setupwraith, peça antes que esqueçam a rede e se conectem
  de novo a ela nas Configurações.
- **Pergunte, não adivinhe.** As perguntas da lista do prompt (quais aplicativos, o dock, transmissão, voz,
  atualizações) são para eles responderem, assim como o que está ligado nas portas USB.
- **Deixe o script de restauração com eles**, ou pelo menos guarde-o onde você possa executá-lo na próxima vez
  que estiver conectado.
- **Com a opção A, garanta que o Tailscale sobreviva a uma reinicialização** antes de fechar o ADB. O Google TV não tem
  tela de VPN nas Configurações, então torne o Tailscale a VPN sempre ativa por ADB, reinicie uma vez e confira se o
  endereço `100.x.y.z` volta a responder:

  ```bash
  TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure always_on_vpn_app com.tailscale.ipn'
  TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure always_on_vpn_lockdown 0'
  ```

  `lockdown 0` mantém a internet funcionando quando o Tailscale está fora do ar. Em uma
  [TCL 43P755](../../examples/tcl-g03-google-tv/debloat.txt) (Google TV 11, AR11), o Tailscale iniciava
  com a TV, mas não reconectava, mesmo com o app-op `APP_AUTO_START` da TCL permitido; com a VPN sempre ativa definida,
  ele voltou ao endereço da tailnet cerca de 90 segundos depois da inicialização seguinte. Para desfazer:
  `settings put secure always_on_vpn_app ""`.

## Depois

Feche o ADB como na pergunta "O acesso ADB não é uma falha de segurança?" do [README](../../README.pt-BR.md) e verifique
antes de remover o acesso: sem o túnel, ninguém consegue verificar de fora da casa deles.
`<tv ip>` é o endereço a que você se conectou: `100.x.y.z`, ou o endereço local da TV com a opção B.

1. Eles desativam **Depuração USB**, **Depuração de rede/ADB** e **Depuração sem fio** nas
   Opções do desenvolvedor, as que a TV tiver, e revogam as autorizações de depuração USB. O launcher
   continua funcionando. Se você se conectou pela Depuração sem fio, peça que leiam de novo a porta na tela
   Depuração sem fio logo antes de desativá-la; o mDNS não atravessa o túnel, então
   só eles podem vê-la. Não reaproveite a porta de conexão da seção Conectando: a Depuração sem fio usa uma
   porta nova cada vez que inicia e, em uma
   [TCL 65Q7D Pro](../../examples/tcl-q7c-google-tv/README.md#connecting-wireless-debugging-only-and-its-port-moves),
   ela mudou assim que `tcpip 5555` reiniciou o adbd. Verifique essa porta logo depois de a Depuração
   sem fio ser desativada, antes de reiniciar: `python3 tools/adb-closed.py <tv ip> <port>` precisa dizer que essa
   porta está fechada.
2. Eles reiniciam a TV. Quando ela estiver de volta no túnel, `python3 tools/adb-closed.py <tv ip>` precisa dizer que
   a porta está fechada, e a Depuração sem fio precisa continuar desativada nas Opções do desenvolvedor. Se ela
   voltou, eles a desativam e você verifica a nova porta como na etapa 1. Com a opção A, talvez eles precisem
   abrir antes o Tailscale na TV de novo: em um
   [XGIMI Horizon S Pro](../../examples/xgimi-horizon-s-pro/debloat.txt), ele não voltou sozinho depois de uma
   reinicialização. Até ele voltar, "did not answer" não prova nada.
3. Então remova o acesso: eles revogam o compartilhamento, ou você remove a TV ou o auxiliar da sua tailnet
   (ou desativa as rotas dele) no console de administração. Desinstale o Tailscale da TV, a menos que eles o usem.

Fez isso em uma TV em que algo funcionou de outro jeito? Acrescente uma linha aqui em um pull request e mantenha
`100.x.y.z` como o endereço: os números que o aplicativo Tailscale da TV mostra identificam aquele aparelho, e uma
página que os cita aponta todos os leitores para a casa de alguém. `tests/test_doc_addresses.py` recusa um endereço real
nas páginas, listas e guias que este repositório publica.
