> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-mffu1.md](../../devices/xiaomi-mitv-mffu1.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MFFU1 no HyperOS 3 (`OS3.0.120.0.UFFMAMN`, Android 14): perda do redirecionamento do Início e ID na lista de permissões

A partir do relato e da continuação de @Fantasy-liudd na [#3313](https://github.com/Gathin23/cleanyourtv/issues/3313).
Neste `MiTV-MFFU1` (`beekeeper`) com HyperOS 3, manter o Início da Xiaomi ativado e redirecionar com o
`HomeKeyService` não se manteve depois de um reinício, enquanto compilar o launcher com a identidade
`com.ts.launcher`, que está na lista de permissões, e desativar `com.mitv.tvhome` passou no Início físico, na
espera/despertar e em um reinício completo.

| Campo | Valor observado |
|---|---|
| Modelo do sistema / codinome | `MiTV-MFFU1` / `beekeeper` |
| Android / API | Android 14 / 34 |
| Build | `OS3.0.120.0.UFFMAMN` (HyperOS 3, Wi-Fi) |
| Home original | `com.mitv.tvhome/.MainActivityUserMode` |
| Launcher testado | Launcher 3.3 (`versionCode` 12, commit `04aec4b7c7`), compilado localmente como `com.ts.launcher` |

As mudanças locais no build testado se limitaram a `config.xml`, `AndroidManifest.xml` e `AppAdapter.java`
(entradas da dock, mais visibilidade de pacotes e alternativa de activity exportada para o Mi Home e o player de
mídia); o `HomeKeyService.java` não foi modificado. Não houve um teste A/B separado com o upstream limpo.

## O que falhou com o Início original mantido ativado

### 1. `stock_home_redirect` + `HomeKeyService`

A primeira tentativa manteve `com.mitv.tvhome` ativado, definiu `"stock_home_redirect": "com.mitv.tvhome"` com
`"key_filter": false` e ativou `com.ts.launcher/com.gathin.tvhome.HomeKeyService` junto com o
`com.xiaomi.voicecontrol/.VoiceAccessibilityService` já existente da Xiaomi (`restore_key_services` e
`WRITE_SECURE_SETTINGS` não foram usados):

- **Home físico antes do reinício:** um `KEYCODE_HOME` injetado chegou a
  `com.ts.launcher/com.gathin.tvhome.MainActivity`, mas apertar o botão Início físico mostrava o novo launcher
  brevemente e depois retomava `com.xiaomi.mitv.tvplayer/.ExternalSourceActivity` cerca de 3,6 segundos depois
  (`wm_set_resumed_activity`). Não se determinou quem abriu a `ExternalSourceActivity`.
- **Entrada do assistente sumiu depois do reinício:** após um reinício feito por quem é dono, a TV abriu o Início
  original da Xiaomi. Um instantâneo tirado antes de reverter mostrou somente
  `com.xiaomi.voicecontrol/.VoiceAccessibilityService` em `enabled_accessibility_services`; o `HomeKeyService`
  tinha sumido, enquanto `com.ts.launcher` continuava ativado e os quatro pacotes desativados antes nessa sessão
  (`com.miui.tv.analytics`, `com.miui.misightservice`, `com.xiaomi.tvqs`, `com.mitv.shoplugin`) continuavam
  desativados. O HOME resolvia para `android/com.android.internal.app.ResolverActivity`.

### 2. Apenas definir o Início preferido

Com `com.mitv.tvhome` ainda ativado e os quatro pacotes do teste reativados, `cmd package set-home-activity`
retornou `Success`, mas o HOME resolvia para `android/com.android.internal.app.ResolverActivity` e um toque em
Home injetado abria o Início da Xiaomi sem seletor.

A inspeção, somente leitura, do `services.jar` deste firmware mostrou o porquê: o `ResolveIntentHelper` admite
candidatos a HOME de terceiros que estejam na lista de permissões da Xiaomi (veja
[`xiaomi-mitv-aetp0-dofus.md`](xiaomi-mitv-aetp0-dofus.md) e
[`xiaomi-mitv-mffu0`](../../../examples/xiaomi-mitv-mffu0/debloat.txt)), mas o
`PreferredActivityHelper.addPreferredActivity` verifica `isSystem()` no alvo do HOME, registra
`addPreferredActivity: Don't set 3-app default home` para um pacote que não é do sistema e retorna sem salvar a
preferência (o `updateDefaultHomeNotLocked` aplica uma verificação equivalente). Passar pelo filtro de
candidatos, portanto, permite que o pacote resolva o HOME quando é o único launcher, sem permitir um padrão
salvo enquanto `com.mitv.tvhome` continuar ativado.

## O que funcionou: `com.ts.launcher` na lista de permissões + `com.mitv.tvhome` desativado

Com os quatro pacotes da limpeza reativados, para que nenhuma mudança de debloat continuasse ativa, o teste
seguinte usou uma configuração sem assistentes:

```json
{
  "stock_home_redirect": "",
  "key_filter": false,
  "restore_key_services": false,
  "power_on_home": false,
  "power_on_home_always": false,
  "boot_to_live_tv": false
}
```

1. Confirme que `com.ts.launcher` ainda não está instalado (`pm path com.ts.launcher` precisa não imprimir nada),
   compile com `-PlauncherApplicationId=com.ts.launcher`, instale e verifique que
   `am start -W -n com.ts.launcher/com.gathin.tvhome.MainActivity` aparece em primeiro plano **antes** de mexer
   no launcher original (veja [`xiaomi-mitv-aetp0-dofus.md`](xiaomi-mitv-aetp0-dofus.md) para os comandos de
   compilação e instalação).
2. Desative o launcher original (`pm disable-user --user 0 com.mitv.tvhome`) sem nenhum serviço de
   acessibilidade do launcher e sem concessão de `WRITE_SECURE_SETTINGS`. As Configurações nativas da Xiaomi
   (`com.xiaomi.mitv.settings`) continuaram ativadas e acessíveis.

`resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME` então respondeu:

```text
priority=0 preferredOrder=0 match=0x108000 specificIndex=-1 isDefault=true
com.ts.launcher/com.gathin.tvhome.MainActivity
```

### Verificações feitas na TV

- **Home físico a partir de um app:** ficou em `com.ts.launcher`, sem voltar para a `ExternalSourceActivity`.
- **Espera / despertar (tecla física de energia):** voltou para `com.ts.launcher`; o ID de boot, a contagem de
  boots e o uptime confirmaram suspensão/retomada e não um boot a frio. Os já existentes
  `mitv.short.power.action=2` e `com.xiaomi.voicecontrol/.VoiceAccessibilityService` continuaram intactos. Não
  estenda este resultado ao [`xiaomi-mitv-mffu0`](../../../examples/xiaomi-mitv-mffu0/debloat.txt), que documenta
  um caminho diferente da tecla de energia no `finch`.
- **Reinício completo do sistema (`tools/tv.py --reboot`):** iniciou direto no `com.ts.launcher`; a releitura
  confirmou um novo ID de boot, a contagem de boots acrescida de um, o HOME ainda resolvendo para
  `com.ts.launcher/com.gathin.tvhome.MainActivity` e `com.mitv.tvhome` ainda desativado. Depois do boot a frio,
  a opção de ADB da Xiaomi ainda aparecia ligada enquanto as conexões eram recusadas, até a depuração ADB ser
  desligada e ligada de novo em Conta e Segurança.

### Recuperação

Reativar `com.mitv.tvhome` restaura o Início original:

```bash
PY=tools/venv/bin/python
"$PY" -I tools/tv.py 'pm enable --user 0 com.mitv.tvhome'
"$PY" -I tools/tv.py 'cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME'
```

Na unidade testada, o Início original, os estados dos pacotes e a configuração do launcher foram restaurados e
relidos, a TV voltou à interface normal da Xiaomi depois de um reinício, e `tools/adb-closed.py` confirmou que a
porta de depuração recusava conexões.

## Escopo e limitações

- Teste de uma única unidade, revertido a pedido de quem é dono, não uma instalação de vários dias nem uma lista
  de debloat testada.
- Este caminho contorna a configuração do `HomeKeyService`; ele não identifica o que removeu o `HomeKeyService`
  de `enabled_accessibility_services` no reinício nem o que abriu a `ExternalSourceActivity` quando
  `com.mitv.tvhome` estava ativo.
- Teclas de entrada, repetição com o volume mantido, comandos de voz do XiaoAI ao vivo, transmissão pelo celular
  e espera de vários dias não foram testados de novo exaustivamente nesta configuração.
