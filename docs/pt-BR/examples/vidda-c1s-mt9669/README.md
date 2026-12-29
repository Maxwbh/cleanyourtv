> Tradução para o português do Brasil de [examples/vidda-c1s-mt9669/README.md](../../../../examples/vidda-c1s-mt9669/README.md). Em caso de divergência, prevalece a página em inglês.

# Vidda C1S e C1 (MT9669, Android 9, JuUI chinês)

| Arquivo | O que é |
|---|---|
| `debloat.txt` | A lista, testada em um C1S e em um C1 com o mesmo build; o cabeçalho tem as duas unidades |
| `config.json` | Painel de entradas, biblioteca de apps, Início ao ligar e sobras ocultas do AOSP, para a configuração de launcher do C1 abaixo |

## C1: o launcher de referência como Início, com o 聚好看 mantido ativado

Medido em um projetor laser tricolor Vidda C1 4K em 2026-11-01, build `PPR2.180905.006.A1`
(02.02.60.02), depois da lista desta pasta. O cabeçalho do C1S diz que o Início continuou com o 聚好看 naquela
unidade, fosse o que fosse que `set-home-activity` informasse; neste C1, com o mesmo build, não foi assim.

**Não desative `com.jamdeo.tv.vod`.** Nada abaixo precisa dele desligado. Em um aparelho Hisense com Android 9 e
o mesmo launcher (tela inicial) JuUI, desativá-lo deixou a inicialização travada, sem como voltar atrás sem root
(`docs/devices/hisense-70v1f-s-nova72691-android9.md`).

Instale o launcher deixando o original intocado e com o assistente de teclas ligado:

```bash
TV_HOST=<projector ip> STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh
```

O que aconteceu:

- `cmd package set-home-activity` exibiu `Success`, e `cmd package resolve-activity` para HOME então
  respondeu `com.gathin.tvhome/.MainActivity`. O único candidato a HOME antes da instalação era
  `com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity`.
- A tecla Início física do controle Bluetooth, pressionada de dentro de outro app, abriu o launcher:
  o logcat mostra `START u0 {act=android.intent.action.MAIN cat=[android.intent.category.HOME] ...
  cmp=com.gathin.tvhome/.MainActivity} from uid 1000`. Um `input keyevent HOME` injetado não foi usado como prova.
- A inicialização ainda cai no 聚好看: o firmware o inicia pelo nome do componente,
  `START u0 {... cat=[android.intent.category.HOME] ... cmp=com.jamdeo.tv.vod/com.ju.main.launcher.LauncherActivity} from uid 0`,
  seja qual for a resolução do Início. Com `power_on_home_always` e `HOME_KEY_SERVICE=1`, o assistente envia
  Início cerca de um segundo depois: após uma reinicialização, o logcat mostra esse segundo início de HOME, e
  `dumpsys activity` mostra o launcher à frente. Uma tecla pressionada antes disso vence.
- Com o assistente vinculado, manter volume + pressionado ainda sobe em rampa, e Início, Voltar e a tecla Input
  funcionam no controle real (verificado pelo proprietário).
- `dumpsys tv_input` não lista entradas, então a pílula Inputs usa o painel do fabricante (`source_panel_service`):
  ela abre 信号源 com HDMI 1/eARC, HDMI 2 e 投屏, e troca a partir dali.
- O 切换桌面 do próprio 聚好看 oferece apenas as áreas de trabalho 标准, 少儿 e 长辈, não um launcher de terceiros.

`config.json` contém as chaves que esta unidade usou. Elas foram compiladas dentro de
`launcher/app/src/main/res/values/config.xml` no C1; enviar o mesmo arquivo com
`tools/theme.sh examples/vidda-c1s-mt9669` não foi testado. Os apps da dock foram deixados de fora: escolha os
seus.

Para devolver o Início ao 聚好看: mantenha OK pressionado em Settings no launcher, depois Launcher settings,
depois Choose default home. Desligue o serviço de acessibilidade do CleanYourTV nas configurações de
acessibilidade da TV para parar o redirecionamento ao ligar.

## Fechando o ADB

Confira com `tools/adb-closed.py` depois de desligar a depuração. No C1, a porta 5555 ainda estava aberta
depois que o proprietário passou pelo menu (`settings get global adb_enabled` ainda respondia 1).
`settings put global adb_enabled 0` via ADB a fechou, e ela continuou fechada depois de uma reinicialização.
