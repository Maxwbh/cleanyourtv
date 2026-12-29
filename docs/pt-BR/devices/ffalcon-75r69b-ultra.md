> Tradução para o português do Brasil de [docs/devices/ffalcon-75r69b-ultra.md](../../devices/ffalcon-75r69b-ultra.md). Em caso de divergência, prevalece a página em inglês.

# FFalcon 75R69B Ultra (T966D5, Android 14): o anúncio de boot sai, o launcher não instala

Um relato de dono, 2026-11-17 ([#4122](https://github.com/Gathin23/cleanyourtv/issues/4122)), de uma
única unidade de varejo na China. A string de build dele é a que o
[registro da TCL / FFalcon MT9655 China](tcl-mt9655-cn-android14.md) traz em um produto diferente, então leia
aquela nota para saber o que é o bloqueio de instalação e esta para o que o leitor *deste* modelo obtém: um
ADB de rede funcionando e um launcher que o firmware recusa.

## Identifique a unidade

| Campo | Valor relatado |
|---|---|
| Modelo de varejo | FFalcon (雷鸟) 75R69B Ultra, China |
| Nomes de produto | `T966D5`, `T966D5_4K_CN`; aparece na interface como `Smart TV Pro` |
| Android | 14 (API 34) |
| Build | `V8-0018T11-LF1V060.000666` |
| Fingerprint | `bu30a6_aosp-user 14 UTT2.250416.001 AU01 release-keys` |
| Home original | `com.tcl.cyberui/.MainActivity` |

`T966D5` já era o nome em [#402](https://github.com/Gathin23/cleanyourtv/pull/402); nenhuma pasta de
exemplo cobre este produto, e este relato é o primeiro vindo de um 75R69B Ultra de varejo.

## O que funcionou

- **ADB de rede.** Esta unidade responde pela rede, então o caminho por cabo de que o registro MT9655 precisa
  não foi usado aqui. O dono ativou a depuração e as ferramentas alcançaram o aparelho normalmente.
- **O anúncio de boot.** `com.tcl.bootadservice` - o anúncio em tela cheia antes da tela Início, que as listas da TCL
  e da FFalcon já trazem ([a lista MT9655](../../../examples/tcl-mt9655-cn-android14/debloat.txt) linha 94) - foi
  desativado com `pm disable-user --user 0` e continuava desativado depois de um reinício completo, com o
  processo ausente.
- **O restante do aparelho.** Um teste da tecla Início voltou para o CyberUI original, e o Android continuou
  listando as entradas da TV.

## O que não funcionou: o launcher

Um launcher compilado a partir deste repositório - a tag v3.5.0, `d11bd68`, `assembleRelease` - foi instalado
com um `adb install` simples, e o firmware o recusou antes de qualquer troca de Home:

```
INSTALL_FAILED_VERIFICATION_FAILURE: Install not allowed
verifier: signature not match for tcl com.gathin.tvhome, will not be installed !
```

A unidade informa sua configuração de instalação como `launcherStrategy` ativada com uma lista de pacotes
permitidos vazia. O app está ausente depois da recusa e a tela Início padrão continua sendo `com.tcl.cyberui`, então
neste firmware o debloat é tudo o que este repositório consegue fazer. O dono perguntou se existe um jeito
suportado de instalar e selecionar o launcher; esta nota registra a recusa em vez de um caminho para
contorná-la, porque contornar a verificação de instalação de um fabricante é uma das coisas que este
repositório deixa de fora.

## Desfazer

Um pacote foi desativado à mão e nenhuma lista foi aplicada, então ele volta do mesmo jeito:

```bash
tools/tv.py 'pm enable --user 0 com.tcl.bootadservice'
```

## O que não foi verificado

- A tela de boot em si não foi observada, então "o anúncio de boot sumiu" se apoia no estado do pacote e do
  processo depois do reinício, não em um boot visto.
- Um pacote e um reinício: isto não é uma lista de vários dias, por isso nenhuma pasta `examples/` foi criada
  para ela e o restante da lista MT9655 não foi testado neste modelo.
- Nada foi tentado para a recusa de instalação além do `adb install` simples, e nada aqui deve ser lido como
  uma tentativa.
