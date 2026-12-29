> Tradução para o português do Brasil de [docs/devices/coocaa-14k-8s61.md](../../devices/coocaa-14k-8s61.md). Em caso de divergência, prevalece a página em inglês.

# Coocaa 14K / 8S61 (mercado interno da China, Android 4.4.2): trava contra desativação, debloat inviável

Relato sobre o firmware Coocaa da China continental no membro mais antigo da família visto até agora. Fonte: [#1261](https://github.com/Gathin23/cleanyourtv/issues/1261). Relatos de parentes da família — #417 (8R145 / K3 Pro, Android 11), #692 (8R40_K5C, Android 8), #537 (7S60_A5, Android 8) — **não** se aplicam: esta placa é quatro versões do Android mais antiga, usa um SoC MStar em vez de um Realtek, e é a única com uma trava ativa contra debloat.

> **Aviso:** o `pm disable-user` falha em todos os pacotes com uma exceção do framework, e o `pm block`, que de fato executa, pode travar o boot (system_server sem responder, adbd preso em offline, só o interruptor da tomada recupera). Se um boot travar, a janela de recuperação são os primeiros ~40 segundos do boot seguinte, enquanto o system_server ainda está se arrastando: conecte e faça `pm unblock` em tudo.

## Aparelho

| Campo | Valor |
| :--- | :--- |
| Modelo de varejo | Coocaa 14K (酷开), mercado interno da China; o getprop mostra "Skyworth 8S61 14K" |
| Product / device | `sky628_8s61` (plataforma "madison", SoC MStar) |
| Android / SDK | 4.4.2 / 19 |
| Build | `full_sky628_8s61-userdebug 4.4.2 KOT49H 018.010.130 test-keys`, datado de 2018-10-13 |
| Tipo de build | userdebug + test-keys, mas `ro.secure=1`, então `adb root` é recusado |
| Pacotes | 47 no total |

## Entrada no ADB

- Não há Opções do desenvolvedor nas Configurações. O menu de fábrica abre pela página **本机信息** (informações do aparelho): aperte as setas direcionais do controle **cima cima baixo baixo esquerda direita esquerda direita** e depois deixe o controle parado por cerca de dois segundos.
- A chave do ADB é menu de fábrica → 其他设置 (outras configurações) → **Adbd Enable** 0→1. Todo o resto no menu de fábrica é calibração do painel (ADC, balanço de branco, Panel Timing e afins): não mexa.
- Diferente das opções em #417 e #692, esta é **persistente entre reinicializações**: o adbd volta sozinho depois de um ciclo de energia.
- O adb por TCP conecta sem pedir autorização.
- **O `adb reboot` desliga a TV** nesta placa em vez de reiniciar. Todo teste de reinicialização precisa ser feito pelo controle remoto ou pelo interruptor da tomada.

## A trava contra desativação

`pm disable` e `pm disable-user --user 0` falham em **todos** os pacotes, tianci ou não:

```
java.lang.RuntimeException: i am here
	at android.os.Process.killProcess(Process.java:943)
```

O framework lança a exceção a partir de `Process.killProcess` e a operação é abortada, então o estado de ativação nunca muda. Não é um efeito colateral de "o processo está rodando": o problema se reproduziu depois de um `am kill` no alvo. `pm hide` não existe neste pm do 4.4. A trava parece intencional: um freio contra debloat deixado no framework personalizado.

## `pm block`: executa, depois quebra

`pm block --user 0` funciona (estado bloqueado confirmado via `dumpsys package`, reversível com `pm unblock`). Dois problemas apareceram:

1. **Poluição da interface:** o "My Apps" do launcher (tela inicial) original da Coocaa passa a listar cada pacote bloqueado como um ícone com o nome cru do pacote (`com.tianci`, `com.skyw`, ...).
2. **Boots travados.** Depois de bloquear 15 candidatos a lixo identificados por inspeção ao vivo (`com.tianci.ad`, `com.tianci.push`, `com.tianci.autoinstaller`, `com.tianci.ipc`, `com.tianci.user`, `com.coocaa.mall`, `com.coocaa.messageprovider`, `com.coocaa.tvpitv`, `com.icoolme.tv.weather`, `com.android.mcastdemo`, `com.js.litchi`, `com.skyworth.tv_browser`, `com.skyworth.miracast`, `com.coocaa.remotectrlservice`, `com.skyworth.simplehomepage`):

   - o primeiro boot sobreviveu, mas a tela inicial não iniciou sozinha (`am start -n com.tianci.movieplatform/com.coocaa.homepage.vast.RealHomePageActivity` a abriu sem problemas);
   - os boots seguintes **travaram** de forma intermitente: a tela de fontes visível, mas o system_server sem responder, o controle morto, o adbd preso em `offline`. Mesmo estado de bloqueio, resultado diferente a cada boot: uma corrida contra a cadeia de boot, que neste firmware parece rodar fonte de sinal → anúncio de boot → tela inicial;
   - `com.gzads.tvac` (SDK de anúncios de terceiros, `/system/app/TVAC.apk`) já vinha desativado de fábrica.

Tudo foi revertido com `pm unblock --user 0`; os boots voltaram a ser estáveis no sistema de fábrica.

**Janela de recuperação:** quando um boot trava, o adbd ainda sobe cerca de 40 segundos depois do início do boot seguinte, enquanto o system_server se arrasta. Conecte imediatamente e desbloqueie tudo; isso funcionou na primeira tentativa.

## Notas sobre os pacotes

- 47 pacotes, namespace `com.tianci.*` / `com.skyworth.*` / `com.coocaa.*`, serviços da plataforma MStar (`com.mstar.*`).
- O aplicativo "iQiyi/银河奇异果" visível para o usuário nesta TV é `com.js.litchi` (um APK instalado pelo usuário em `/data/app`); o próprio framework do reprodutor GITV está embutido no launcher original `com.tianci.movieplatform` (`com.tianci.framework.player.iqiyi.*`, receivers para `com.gitvdemo.video.action.*`). Manter o launcher original mantém o aplicativo de vídeo.
- A saída de `pm list packages` neste pm é completa, mas o `dumpsys package` é a conferência cruzada mais confiável.

## Conclusão

O debloat no nível de pacotes é **inviável** neste firmware: a trava contra desativação é intencional, e a cadeia de boot está acoplada aos componentes de anúncios/push de forma tão estreita que bloqueá-los trava os boots. O lado do launcher também nunca poderá ser aplicado: o `minSdk` 26 exige Android 8.0. Para este modelo, o estado final honesto é o firmware original com o conhecimento sobre ADB acima; outros donos de 8S61 / "madison" não devem repetir o experimento de bloqueio.

## Questões em aberto

- Não foi testado se o bloqueio de um único pacote (por exemplo, só `com.tianci.ad`) inicializa de forma estável; o dono parou depois dos travamentos.
- O root no MStar "madison" 4.4.2 não foi explorado; `ro.secure=1` descarta `adb root` sem um exploit.
