> Tradução para o português do Brasil de [docs/devices/impex-evoq-2k.md](../../devices/impex-evoq-2k.md). Em caso de divergência, prevalece a página em inglês.

# Impex evoQ 2K (`dangni`): ainda sem perfil no app, e o assistente de configuração é dono do Wi-Fi salvo

Lido a partir de um relato de um proprietário, o próprio relatório de TV do app Clean Your TV em
2026-11-12 (app 0.4.8, completo). Nada foi desativado e nenhum launcher (tela inicial) foi instalado: esta
é uma nota sobre o estado observado, não uma lista, e a evoQ 4K que já tem uma pasta em `examples/` é um
produto diferente.

| Campo | Valor observado |
|---|---|
| Modelo comercial | `IMPEX evoQ 2K`, informado pelo proprietário |
| Marca / fabricante | `Impex` / `Changhong` |
| Produto | `GTVU65IP` |
| Dispositivo | `dangni` |
| Android / SDK | Google TV em `14` / `34` |
| Build | `Impex/GTVU65IP/dangni:14/UKN6.260116.054/15121168:user/release-keys` |
| Apps de sistema lidos | 141 |

## Não é a evoQ 4K que já está no repositório

[`impex-evoq-4k/`](../../../examples/impex-evoq-4k/debloat.txt) é a mesma marca em outro produto:
`GTVU64IP` / placa `alimos` / MediaTek mt5896 em `UKN3.250415.053`, vendida na Índia. A 2K aqui informa
`GTVU65IP` / `dangni` em `UKN6.260116.054`, portanto produto, placa, SoC e build diferentes. A lista
dela não é evidência para este aparelho, e nada abaixo diz quais pacotes uma 2K pode perder.

## O que o app fez neste aparelho

- `Profile: none`, respondido como "Nothing to switch off": nenhum pacote foi desativado pelo app.
- `Home switch: blocked WIZARD_WIFI`.
- A tela Início resolvia para `com.google.android.apps.tv.launcherx/.home.HomeActivity`.

## Por que a troca da tela Início está bloqueada

O aparelho informa três candidatos a HOME: `com.google.android.apps.tv.launcherx/.home.HomeActivity` com
prioridade 2, `com.google.android.tungsten.setupwraith/.RecoveryActivity` com prioridade 1 e
`com.android.tv.settings/.system.FallbackHome` com -1000. A tela inicial original do Google TV vence
(prioridade maior), mas o mesmo assistente é dono da rede Wi-Fi salva na primeira configuração:
desativá-lo apaga essa rede e tira a TV do Wi-Fi, do ADB e do controle pelo celular junto. Esse é o par de
que trata a resposta `WIZARD_WIFI` do app, e o motivo de `tools/disable.sh` recusar
`com.google.android.tungsten.setupwraith` em um aparelho assim.

O caminho para um proprietário cuja rede em uso pertence a outra coisa é o que está na
[solução de problemas](../TROUBLESHOOTING.md): leia o dono com
`dumpsys wifi | grep -o 'cname=[^ ]*'` e, quando não for o assistente, esqueça a rede e conecte-se de
novo antes da troca. Nada aqui verificou isso nesta unidade: a propriedade descrita acima é a leitura do
app, não um `dumpsys` do aparelho.

## O que o aparelho informa sobre si mesmo

- Já desativados: `com.netflix.ninja` (`disabled-user` por um proprietário) e
  `com.mediatek.wwtv.tvcenter.plus` (`disabled`).
- Ativados: `com.android.vending`, `com.cltv.hybrid`, `com.google.android.katniss`.
- A TV ao vivo não está identificada: `com.mediatek.wwtv.tvcenter`, `com.cltv.hybrid`,
  `com.gdch.android.tv.inputplayer` e `com.google.android.tv.inputplayer` estão todos ativados, enquanto o
  modelo irmão 4K aponta `com.cltv.hybrid` como seu app de TV ao vivo.
- A pilha do fabricante é da Changhong: `com.homwee.*` (loja, ajuda, fábrica, atualização, `dmt.upgrade`,
  `dynamicbacklight`, `mmp.screenshare`, `multiscreenshare`, `overlay.tvservice`), `com.gdch.*`,
  `com.mstar.android.tv.disclaimercustomization` e os serviços MediaTek que a lista do modelo irmão 4K já
  cita.

Nada disso é uma recomendação. Registra de onde uma futura lista para esta pasta parte, para que quem a
escrever não precise pedir o mesmo relatório ao proprietário outra vez.

## Não verificado

Nenhum pacote foi desativado, então nada aqui foi usado no dia a dia: nenhuma instalação de launcher,
nenhuma reinicialização, nenhum despertar da espera, nenhuma verificação de entrada, sintonizador ou
transmissão (casting) e nenhuma verificação de áudio ou de teclas do controle. Uma lista para este
aparelho deve ficar em `examples/impex-evoq-2k/` quando alguém tiver aplicado uma e puder dizer o que uma
reinicialização traz de volta; [`docs/workflows/tv-list.md`](../workflows/tv-list.md) é como essa pasta
chega.
