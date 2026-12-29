> Tradução para o português do Brasil de [addons/prayer-times/README.md](../../../../addons/prayer-times/README.md). Em caso de divergência, prevalece a página em inglês.

# Prayer Times

(Horários de oração) Os cinco horários de oração de hoje e o nascer do sol para uma cidade, em tela cheia na TV, com a
próxima oração em destaque e uma contagem regressiva até ela, além das datas de hoje nos calendários gregoriano e Hijri.
Cada oração traz o nome em árabe e em inglês. Para o launcher [Clean Your TV](../../../../README.pt-BR.md), ele declara um
[cartão de módulo](../../modules.md), então, depois que você responde **Mostrar cartão**, o bloco dele mostra
"Prayer Times" com um brilho verde; em qualquer outra tela inicial de Android TV, é um app comum.

![A página dos horários de oração](../../../../addons/prayer-times/screenshot.jpg)

- **Os dados** vêm do [Aladhan](https://aladhan.com/), que não precisa de conta nem de chave.
- **A cidade e o método de cálculo** são definidos antes de compilar, em `app/src/main/res/values/config.xml`:
  `latitude`, `longitude`, `place` (o nome exibido) e `method`, o
  [número do método](https://aladhan.com/calculation-methods) do Aladhan (2 ISNA, 3 Liga Mundial Muçulmana, 4 Umm al-Qura,
  5 Egípcio, 13 Turquia, 21 Marrocos...). O padrão é Casablanca com o método do Marrocos.
- **A escola do Asr** é `school`, a escola jurídica do Aladhan para o Asr: `0` Shafi (o padrão) ou `1` Hanafi.
  Quem usa Hanafi vê o horário mais tardio do Asr; deixe em `0` e nada muda.
- **Chave dos lembretes**: em `app/src/main/res/values/config.xml`, `reminders` controla se o app agenda
  cartões de alerta na tela e notificações quando chega um horário de oração. É `false` (desativado) por padrão. Quando
  ativado (`true`), um cartão compacto, discreto e sem moldura aparece no canto superior direito da tela
  com o nome localizado da oração, a escrita árabe, o horário e a cidade, acompanhado de um único toque de notificação.
  Ele se fecha sozinho depois de 10 segundos ou imediatamente ao apertar qualquer botão do controle.
- Ele consulta o Aladhan quando a página abre e de novo depois da meia-noite. A contagem regressiva é atualizada a cada minuto.
  Offline, os últimos horários continuam na tela.
- Horários em 24 horas, nomes das orações e textos localizados em inglês, indonésio (`values-in`), árabe (`values-ar`) e português do Brasil (`values-pt-rBR`).

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | Aladhan: os horários de hoje para as coordenadas configuradas. |
| `SCHEDULE_EXACT_ALARM` | Agendamento de alarmes exatos para os lembretes de oração. |
| `RECEIVE_BOOT_COMPLETED` | Reagenda os alarmes de oração automaticamente quando a TV inicia. |
| `WAKE_LOCK` | Acorda a tela brevemente para mostrar o cartão de alerta. |
| `SYSTEM_ALERT_WINDOW` | Mostra o cartão de alerta discreto no canto superior direito por cima de outros apps e da reprodução de vídeo no Android 10+. |

É só isso. O que é enviado: a data de hoje, a latitude e a longitude do `config.xml`, o número do método e o
número da escola do Asr. Nenhuma conta, nenhuma telemetria, nenhum anúncio, nenhum serviço em segundo plano, nenhuma permissão de localização. Os backups estão desativados.

## Compilar e instalar

JDK 17 e plataforma 34 do Android SDK com build-tools 34.0.0, como para o launcher:

```bash
cd addons/prayer-times && ./gradlew assembleRelease
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py --push app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Se `reminders` estiver definido como `true`, conceda a permissão de sobreposição para que o cartão de alerta possa aparecer por cima de vídeos em reprodução e de outros apps:

```bash
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py 'appops set com.majnioui.tv.prayer SYSTEM_ALERT_WINDOW allow'
```

No Android 14+ (API 34), os alarmes exatos vêm desativados por padrão. O complemento recorre com segurança a `setAndAllowWhileIdle`, ou o horário exato pode ser concedido explicitamente com:

```bash
TV_HOST=<tv ip> ../../tools/venv/bin/python -I ../../tools/tv.py 'appops set com.majnioui.tv.prayer SCHEDULE_EXACT_ALARM allow'
```

> **Observação:** forçar a parada do app (`am force-stop com.majnioui.tv.prayer`) remove todos os alarmes pendentes agendados no `AlarmManager` do Android. Ao testar alarmes de verdade, não force a parada do app.

Aperte Home: o launcher pergunta uma vez se deve mostrar o cartão. Mude a resposta depois mantendo OK pressionado em
Configurações e abrindo Cartões de módulo.

A build de release é assinada com a chave de depuração para poder ser instalada via ADB, como o launcher. Assine suas próprias builds
com a sua própria chave se for distribuí-las; o launcher vincula a resposta Mostrar à chave de assinatura.

## Créditos

Ícones das orações: [Lucide](https://lucide.dev) (ISC) e [Feather](https://feathericons.com) (MIT). Fonte: Outfit
(SIL Open Font License, `FONT-LICENSE-OFL.txt`).

## Testado em

- Xiaomi TV (MiTV-MOOR2), Google TV 11, RTM5.220609.003: a página, a contagem regressiva, a pergunta sobre o cartão e o cartão exibido no dock do launcher.
- TCL 43A50 (Smart TV Pro), Android 11 (build RP1A.200622.001): alarmes de oração em segundo plano, cartão de alerta discreto no canto superior direito por cima dos apps ativos e da tela inicial, e fechamento automático depois de 10 segundos.

## Mantenedor

[@majnioui](https://github.com/majnioui)
