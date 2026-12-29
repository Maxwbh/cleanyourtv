> Tradução para o português do Brasil de [docs/devices/skyworth-7t864-h5d.md](../../devices/skyworth-7t864-h5d.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth 7T864_H5D (MediaTek MT9638, Coocaa OS no Android 10): debloat, Office Mode e quais redirecionamentos da tela inicial sobrevivem a um reinício

Relato do dono de uma Skyworth 7T864_H5D do mercado chinês com Coocaa OS no Android 10. A lista de pacotes
de debloat desta unidade está em [`examples/skyworth-7t864-h5d/debloat.txt`](../../../examples/skyworth-7t864-h5d/debloat.txt).

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo | `7T864_H5D` |
| Product / device | `mt9638` |
| Fabricante | `skyworth` |
| Android / API | `10` / `29` |
| ID de exibição do build | `QQ2A.200305.004.A1 release-keys` — o mesmo build do relato da 7T861_A23, em outra placa |
| ABIs de aplicativo | `armeabi-v7a` (userspace de 32 bits) |
| `ro.adb.secure` | `0` |
| `service.adb.tcp.port` | `5555` |
| Tela inicial original | `com.skyworth.officehomepage` (OfficeMode) / `com.tianci.movieplatform` |
| Entradas da TV e gerenciador de entradas | `com.skyworth.tv` |
| Pacotes instalados | 69, `pm list packages -d` vazio de fábrica |

A porta 5555 abre pelo Wi-Fi sem pedir pareamento (`ro.adb.secure=0`).

Diferentemente da 7T861_A23, este aparelho **não tem `com.skyworth.device`** (o pacote de telemetria
SensorsData) nem `com.skyworth.skymarket`. Uma lista copiada daquela unidade tem duas linhas que
silenciosamente não fazem nada aqui.

---

## Aviso de segurança: pacotes a manter

> [!CAUTION]
> **Não desative nenhum destes:**
> - **`com.skyworth.officehomepage`** e **`com.tianci.movieplatform`**: os launchers do Office Mode e do
>   Standard Mode. O fluxo de boot do Coocaa OS depende deles de forma rígida; desativar qualquer um deles
>   trava o aparelho no logotipo de boot com a pilha de rede fora do ar, então o ADB também se vai. A
>   recuperação é um reset de fábrica por hardware.
> - **`com.loostone.tuning`**: ajuste de microfone e ponte do HAL de áudio (timeouts do `AudioService` no boot).
> - **`com.tianci.user`**: autenticação de usuário, com dependências de Binder entre daemons do framework.
> - **`com.skyworth.tv`**: troca de entradas HDMI, AV e sintonizador.
> - **`com.coocaa.teampresent`**: a pilha de apresentação do Office Mode.
> - **`com.cibn.tv`**: plataforma de controle de transmissão da CIBN. Neste aparelho é onde o app Youku está
>   (`com.youku.tv.home.activity.HomeActivity` fica dentro dele), então é conteúdo, não bloat.

---

## Office Mode primeiro

Colocar a televisão em **办公模式 (Office Mode)** nas configurações nativas suprime as recomendações de
vídeo, os banners de propaganda e o pré-carregamento na nuvem em segundo plano na origem, e faz isso sem
desativar um único pacote: `pm list packages -d` continua vazio. Nesta unidade, também interrompe a proteção
de tela de relógio e playlist que o Coocaa mostra quando o aparelho fica parado.

A propriedade que ele grava fica visível depois:

```
persist.service.model.pkg  = com.skyworth.officehomepage
persist.service.model.cls  = com.skyworth.officehomepage.view.HomepageActivity
persist.service.model.name = OfficeMode
```

---

## Resultado do debloat

7 pacotes desativados, todos verificados como sobreviventes a um boot a frio (`pm list packages -d`
inalterado depois de desligar e ligar): `com.tianci.ad`, `com.tianci.de`, `com.skyworth.performance.monitors`,
`com.skyworth.testtime`, `com.skyworthdigital.stb.dataprovider`, `com.skyworth.microphone`,
`com.coocaa.guide` (o guia EPG, que a lista compartilhada mantém como comentário).

Medido nesta unidade, pela própria leitura da tela inicial:

| | Antes | Depois |
|---|---|---|
| RAM livre | 37 % | 74 % |
| Armazenamento livre | 43.55 GB | 43.65 GB |
| Pacotes desativados | 0 | 7 |

O número de RAM é tirado logo após um reinício, então não é uma comparação equivalente a um aparelho que
está ligado há horas; o ponto é que um punhado de daemons em segundo plano sumiu, e não que o número
dobrou.

---

## Substituindo a tela inicial: o que sobrevive a um reinício neste firmware

Esta é a parte que custou mais tempo, e ela contradiz a sequência da
[nota da 7T861_A23](skyworth-7t861-a23.md) em um ponto importante.

**`persist.service.model.*` não é persistente aqui.** Ela é definida no boot por `com.tianci.system`, e neste
firmware foi observada voltando **vazia** depois de desligar e ligar, com `persist.service.homepage.*`
reescrita para `com.tianci.movieplatform` / `com.coocaa.homepage.vast.HomePageActivity`. Um launcher
iniciado por essas propriedades, portanto, só sobrevive até o próximo boot a frio.

**A configuração de tela inicial padrão do próprio Android sobrevive**, e é suficiente para iniciar em uma
tela inicial de terceiros:

```bash
cmd package set-home-activity com.coocaa.tvhome/com.gathin.tvhome.MainActivity
```

Com `persist.service.model.pkg` vazia, o Coocaa recorre à resolução HOME padrão, que responde
`com.coocaa.tvhome` depois desse comando e continua respondendo isso após reinícios. Note que, antes da
mudança, a única activity que declarava `android.intent.category.HOME` neste aparelho era
`com.android.packageinstaller/.FallbackHome`: as telas iniciais originais do Coocaa são iniciadas pelas
propriedades, não por um intent filter, e é por isso que o mecanismo padrão está livre para ser usado.

A **tecla** Início é um caminho separado, e ela segue `persist.service.homepage.*`. Apontá-la para um pacote
no estilo `coocaa-home-shim`
([`VincentYe123/coocaa-home-shim`](https://github.com/VincentYe123/coocaa-home-shim)) funciona enquanto o
valor se mantém, mas o valor é aquele descrito acima como reescrito no boot, então espere ter que
reafirmá-lo:

```bash
setprop persist.service.homepage.pkg com.ccos.tv.homepage
setprop persist.service.homepage.cls com.ccos.tv.homepage.LaunchActivity
cmd appops set com.ccos.tv.homepage SYSTEM_ALERT_WINDOW allow
```

Um launcher instalado neste aparelho precisa ser compilado com o application id do Coocaa
(`-PlauncherApplicationId=com.coocaa.tvhome`): o gerenciador de memória força a parada de pacotes de
terceiros pouco depois de saírem da tela, mas poupa `com.coocaa.*`, e um application id comum também é
recusado como Início por alguns builds do Coocaa.

### Desativando a proteção de tela do Coocaa

`com.coocaa.screensaver` é a proteção de tela com propaganda ("正在热播", um pôster com um aviso "press OK to
watch"). `pm disable-user --user 0 com.coocaa.screensaver` a remove. Duas coisas a saber:

- O pacote dela também traz `com.coocaa.screensaver.home.ScreenHomeActivity`, então tenha isso em mente
  quando o fluxo de boot estiver sendo alterado; em um boot depois de desativá-la, esta unidade subiu na
  tela inicial original `com.tianci.movieplatform` com as propriedades de tela inicial limpas.
- Com ela desativada e nenhum daydream configurado, o aparelho simplesmente fica no que estiver na frente
  quando ocioso: nenhuma proteção de tela.

### Daydream neste firmware

`screensaver_components` aceita um DreamService de terceiros, e o
[Aerial Views](https://github.com/theothernt/AerialViews) está instalado e selecionado aqui, mas ele não
inicia sozinho: o fabricante mantém o `dumpsys power` em `mStayOn=true` /
`mStayOnWhilePluggedInSetting=1`, apesar de `settings put global stay_on_while_plugged_in 0` e
`svc power stayon false`, então a tela nunca expira e o `DreamManagerService` nunca é solicitado a iniciar
um dream. Trate uma proteção de tela personalizada neste aparelho como apenas de início manual, a menos que
essa trava seja resolvida.

---

## Notas práticas

- O `adb-shell` do Python pela porta 5555 funciona; o `adb push` de um arquivo grande para
  `/sdcard/Android/data/<package>/files/` roda a cerca de 9-10 MB/s e é muito mais rápido que o
  `tools/b64push.py` para qualquer coisa acima de alguns MB.
- O `screencap` retorna listras em vez da camada de vídeo enquanto o composer continua no caminho de overlay
  (`hwcomposer: ... Final enableGLCompositor = 0`). O `dumpsys media.player` mostrando o arquivo aberto, e
  olhar para o aparelho, são as verificações confiáveis ali.
- Desligar a depuração USB de novo: a opção fica no menu de fábrica (本机信息 → `上上下下左右左右` →
  「工厂单键」开 + 「高级设置」→「adbd」= 1), e é esse mesmo menu que precisa ser revisitado se o ADB parar de
  responder depois de um boot.
