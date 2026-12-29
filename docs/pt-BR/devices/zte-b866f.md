> Tradução para o português do Brasil de [docs/devices/zte-b866f.md](../../devices/zte-b866f.md). Em caso de divergência, prevalece a página em inglês.

# ZTE ZXV10 B866F V1.1 (Amlogic `oppen`, Android TV 14): desativar todos os launchers do sistema dispara uma restauração de fábrica na inicialização seguinte

Android TV 14 (SDK 34), build `EBS.UKG3.250115.001` na placa ZTE `oppen`, relatado no
[#2318](https://github.com/Gathin23/cleanyourtv/pull/2318). Esta é uma nota de perigo, não uma lista de
`examples/`: nesta box, desativar todo launcher com `FLAG_SYSTEM` faz o watchdog `com.control.device` da ZTE
enviar o broadcast `android.intent.action.FACTORY_RESET` cerca de um minuto depois da inicialização seguinte.

## Identifique o firmware

| Campo | Valor observado |
|---|---|
| Modelo comercial | ZTE ZXV10 B866F V1.1 |
| `ro.product.manufacturer` / `ro.product.model` | `ZTE` / `ZXV10 B866F` |
| `ro.product.device` / placa | `oppen` (Amlogic, `armeabi-v7a` de 32 bits) |
| Android / SDK | 14 / 34 |
| `ro.build.display.id` | `EBS.UKG3.250115.001` |
| Pacotes `HOME` do sistema (`FLAG_SYSTEM`) | `com.google.android.tvlauncher`, `com.ebsproject.drawer` |
| Dono do Wi-Fi salvo | `com.google.android.tungsten.setupwraith` (`cname=com.google.android.tungsten.setupwraith` em `dumpsys wifi`) |

Builds originais de operadora no mesmo chassi `oppen` vêm com `com.google.android.tvlauncher` (ou uma tela Início de
iptv da ZTE) sem o `com.ebsproject.drawer`; o framework da ZTE e as verificações do `ControlDevice` abaixo vêm
da partição vendor e de `/system_ext` e valem para os dois.

## Nunca desative ao mesmo tempo `com.google.android.tvlauncher` e `com.ebsproject.drawer`

`/system_ext/app/ControlDevice/ControlDevice.apk` (pacote `com.control.device`, rodando como
`android.uid.system`) registra `com.control.device.receiver.ZteKeyInterceptorReceiver` (e um receiver wrapper
`com.control.device.recevier.ZteKeyInterceptorReceiver`) para
`android.intent.action.BOOT_COMPLETED`.

Ao concluir a inicialização, o `ZteKeyInterceptorReceiver` agenda um `TimerTask`
(`com.control.device.receiver.A.run()`) que roda cerca de 60 segundos depois da inicialização e chama
`ZteKeyInterceptorReceiver.Q(Context)`:

1. `Q(Context)` consulta `PackageManager.queryIntentActivities(new Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_HOME), 0)`.
2. Ele ignora `com.google.android.tungsten.setupwraith` e `com.android.tv.settings`, e verifica se alguma
   activity `HOME` ativa restante tem `ApplicationInfo.FLAG_SYSTEM` (`(flags & 1) != 0`).
3. Um launcher instalado por sideload (`com.gathin.tvhome`) fica em `/data/app` sem `FLAG_SYSTEM`. Se tanto
   `com.google.android.tvlauncher` quanto `com.ebsproject.drawer` (ou só `com.google.android.tvlauncher`, em
   firmware onde ele é o único launcher do sistema) tiverem sido desativados com
   `pm disable-user --user 0`, `Q(Context)` retorna `null`.
4. O `A.run()` registra `"[Broadcast] null is normal? false"` e envia imediatamente um broadcast de restauração
   de fábrica para o `system_server`:

```java
Intent intent = new Intent("android.intent.action.FACTORY_RESET");
intent.setPackage("android");
intent.addFlags(268435456);
intent.putExtra("android.intent.extra.REASON", "ResetButon");
context.sendBroadcast(intent);
```

O `MasterClearReceiver` aceita o broadcast e reinicia a box no recovery
(`boot.reason = reboot,factory_reset`), apagando `/data`.

## Por que o `com.control.device` não pode ser desativado sem root, e como o `HOME` é resolvido

`/system/framework/FrameworkCustomization.jar` (`com.zte.framework.services.pm.PMSImpl`, carregado no
`system_server` via `android.content.FrameworkAdapter`) acrescenta duas outras restrições:

- **Proteção contra desativação no nível do pacote.** O `PMSImpl` intercepta o `pm disable-user --user 0` para
  `com.control.device`, `com.ztestb.basecomp` e `tv.upgrade.service` e força o estado do pacote deles de volta
  para `default`. Desativar diretamente o componente receiver
  (`pm disable com.control.device/.receiver.ZteKeyInterceptorReceiver`) é recusado ao `shell` sem root
  (`Shell cannot change component state`).
- **Substituição da resolução do `HOME` (`PMSImpl.getBestActivity()`).** Sempre que
  `PMSImpl.isSetupComplete(Context)` retorna `true`
  (`Settings.Secure.tv_user_setup_complete == 1 && Settings.Secure.user_setup_complete == 1`),
  `PMSImpl.getBestActivity()` substitui as `PreferredActivities` padrão do Android e força o `HOME` a resolver
  exclusivamente para uma activity com `FLAG_SYSTEM` (recorrendo a
  `com.android.tv.settings/.system.FallbackHome` se nenhum launcher do sistema estiver ativo).

## O que isso significa para um debloat sem root

- **Mantenha ativo pelo menos um launcher com `FLAG_SYSTEM`** (`com.google.android.tvlauncher`, ou
  `com.ebsproject.drawer` em um build EBS), para que `ZteKeyInterceptorReceiver.Q(Context)` encontre um
  launcher do sistema ativo em toda inicialização e nunca dispare o `FACTORY_RESET`.
- **Mantenha o `com.google.android.tungsten.setupwraith` ativo**, a menos que a rede Wi-Fi salva tenha sido
  esquecida e conectada de novo nas Configurações antes (`dumpsys wifi` mostra
  `cname=com.google.android.tungsten.setupwraith`).
- **Deixe intocado o middleware protegido da ZTE** (`com.control.device`, `com.ztestb.basecomp`,
  `tv.upgrade.service`, `com.zte.TVDaemon`, `com.zte.tv.ydaemon` e `com.BluetoothRemote.Service`).
- Em um teste de sessão única nesta unidade, estes 16 pacotes que não são launchers foram desativados sem
  afetar Ethernet/Wi-Fi, o pareamento do controle Bluetooth nem a reprodução de áudio/vídeo:

```text
com.android.printspooler
com.android.providers.calendar
com.android.providers.contacts
com.android.tv.feedbackconsent
com.EBS.boot
com.google.android.feedback
com.google.android.katniss
com.google.android.marvin.talkback
com.google.android.play.games
com.google.android.syncadapters.calendar
com.google.android.tts
com.google.android.tvrecommendations
com.google.android.videos
com.google.android.youtube.tv
com.limit.NetSpeed
com.valor.mfc.droid.tvapp.generic
```

O dono foi além da regra sem root deste projeto para desativar o `ZteKeyInterceptorReceiver` e rodar um
launcher substituto como `FLAG_SYSTEM` em firmware personalizado; esses passos não podem ser desfeitos pelo
`tools/restore.sh` e não são documentados aqui.
