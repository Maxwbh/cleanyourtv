> Tradução para o português do Brasil de [docs/devices/xiaomi-mitv-axfu0.md](../../devices/xiaomi-mitv-axfu0.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi TV A Pro 32" / A 32 (`MiTV-AXFU0` / `arctictale`): perfil Android TV 14 / Google TV

Testado em uma **Xiaomi TV A Pro 32 polegadas** (modelo `MiTV-AXFU0`, codinome `arctictale`, placa `t6d`, Amlogic `AMLT950D5`, ~1,5 GB de RAM física / ~970 MB utilizáveis pelo sistema Android), rodando **Google TV sobre Android 14** (SDK 34, build `UKG3.241124.001.V816.0.9.0.UXFAATV`).

---

## 1. Detalhes de hardware e sistema

| Propriedade | Valor | Observações |
|---|---|---|
| Modelo comercial | Xiaomi TV A Pro 32" / A 32 (série 2025/2026) | Lançamento global / europeu |
| Modelo do sistema (`ro.product.model`) | `MiTV-AXFU0` | |
| Codinome do aparelho (`ro.product.device`) | `arctictale` | |
| Placa do produto (`ro.product.board`) | `arctictale` | |
| Plataforma da placa (`ro.board.platform`) | `t6d` | Identificador de plataforma da Amlogic |
| Chipset / hardware (`ro.hardware`) | `amlogic` (`AMLT950D5`) | ARM Cortex-A55 de quatro núcleos |
| Resolução da tela | 1280x720 física (`tvdpi`, 213 dpi) | Interface dimensionada para 720p; os painéis são HD/WXGA |
| RAM total | ~970 MB utilizáveis (`/proc/meminfo`) | 1,5 GB de memória física na placa com reserva para GPU/VPU |
| Versão do Android / SDK | Android 14 / API 34 | Experiência Google TV |
| Build do firmware (`ro.build.display.id`) | `UKG3.241124.001.V816.0.9.0.UXFAATV` | Base ATV derivada do Xiaomi HyperOS |
| Launcher (tela inicial) original | `com.google.android.apps.tv.launcherx` | Desativa sem problemas depois do setupwraith |
| App de TV ao vivo | `com.mitv.livetv` | Usa o sintonizador DVB de hardware da Amlogic |
| Provedor de entrada da TV ao vivo | `com.droidlogic.tvinput` | Provedor de entrada de TV por hardware |

---

## 2. Resolução de intents no Google TV 14 e peculiaridade do assistente de configuração

### Prioridades do intent Home
O Google TV no Android 14 trata `android.intent.category.HOME` de forma diferente das versões mais antigas do Android TV:
- Launcher original (`com.google.android.apps.tv.launcherx`): prioridade `2`
- Atividade de recuperação do assistente de configuração (`com.google.android.tungsten.setupwraith/.RecoveryActivity`): prioridade `1`
- Launchers instalados por sideload / do usuário (`com.gathin.tvhome`): prioridade `0`

Se o `launcherx` for desativado enquanto o `setupwraith` continua ativo, pressionar o botão **Início** resolve para `RecoveryActivity`. Essa atividade tenta abrir o fluxo de configuração inicial, falha porque a TV já está configurada e provoca um loop de falhas do `system_server` (reinicializações suaves a cada ~60 segundos, com o Wi-Fi caindo).

### Mitigação segura
1. Não desative o `launcherx` sem desativar também o `com.google.android.tungsten.setupwraith`.
2. **Aviso sobre a credencial do Wi-Fi**: no Android TV 14, se a televisão foi configurada usando o app móvel Google Home, o `com.google.android.tungsten.setupwraith` é o dono da configuração de rede Wi-Fi salva. Garanta que haja Ethernet conectada ou verifique a estabilidade da rede antes de desativá-lo.
3. Se algum dia você precisar fazer uma redefinição de fábrica pelo menu de configurações do sistema, restaure primeiro o `setupwraith` e o `launcherx` com `tools/restore.sh` para que o assistente de primeira execução funcione normalmente.

---

## 3. Controle remoto e peculiaridade do pareamento Bluetooth

A televisão usa um controle remoto Bluetooth com voz da Xiaomi, com teclas dedicadas para Liga/desliga, Entradas, Mi / Xiaomi TV+, Configurações, direcional, Voltar, Início, Volume e atalhos de streaming (Netflix, Prime Video, YouTube, Apps).

### Dependência crítica de serviço: `com.mitv.overseaservice`
- **Não desative** `com.mitv.overseaservice`.
- Apesar de se chamar "overseaservice", na `MiTV-AXFU0` esse serviço hospeda o daemon de Bluetooth Low Energy (BLE) em segundo plano responsável pelos handshakes de reconexão do controle depois de espera profunda (`suspend/resume`).
- Desativar o `com.mitv.overseaservice` faz o controle perder a conexão depois que a TV fica em espera, exigindo desligar e religar fisicamente ou parear de novo pelo botão de recuperação no painel traseiro.

### Mapa de códigos de tecla

| Tecla | Código de tecla / Ação | Integração com o CleanYourTV |
|---|---|---|
| Início | `KEYCODE_HOME` (3) | Abre a tela inicial do CleanYourTV |
| Voltar | `KEYCODE_BACK` (4) | Navegação padrão para voltar |
| Configurações | `KEYCODE_SETTINGS` (176) / `KEYCODE_MENU` (82) | Mapeia diretamente para as configurações rápidas da TV |
| TV ao vivo / Guia | `KEYCODE_GUIDE` (172) / `KEYCODE_TV` (170) | Abre o EPG / TV ao vivo nativo |
| Netflix | `KEYCODE_BUTTON_4` / intent do app | Reativada automaticamente pelo firmware |
| Prime Video | `KEYCODE_BUTTON_5` / intent do app | Atalho padrão de app |
| YouTube | `KEYCODE_BUTTON_6` / intent do app | Atalho padrão de app |
| Apps | `KEYCODE_ALL_APPS` (284) | Abre a gaveta de apps do launcher |

---

## 4. Integração de TV ao vivo e EPG

Nesta plataforma Amlogic, a televisão terrestre/a cabo nativa (DVB-T/T2/C) e as entradas externas são tratadas por:
- **App de sintonizador**: `com.mitv.livetv`
- **Atividade de EPG**: `com.mitv.livetv.epg.EpgActivity`
- **Intent de sintonia**: `android.intent.action.VIEW` `content://android.media.tv/program`
- **Provedor de hardware**: `com.droidlogic.tvinput/.services.TvInputService`

No `config.xml`, configure o app de TV ao vivo e as entradas de canal assim:
```xml
<string name="live_tv_package">com.mitv.livetv</string>
<bool name="show_inputs_pill">true</bool>
```

Manter o `com.droidlogic.tvinput` ativado garante a troca instantânea de HDMI e a decodificação do sinal por hardware sem sobrecarga.

---

## 5. Ajuste de desempenho para aparelhos com 1 GB de RAM

Com ~970 MB disponíveis para o sistema Android, uma redução agressiva de bloatware traz melhorias perceptíveis de fluidez:
1. **PatchWall e canais Fast**: desativar `com.mitv.tvhome.atv`, `com.mitv.tvhome.mitvplus`, `com.mitv.tvhome.michannel` e `com.mitv.tvhome.oemtab` libera mais de 200 MB de RAM contínua.
2. **Telemetria e daemons em segundo plano**: desativar `com.miui.tv.analytics`, `com.xiaomi.statistic`, `com.xiaomi.mitv.detection`, `com.xiaomi.tvqs.overseas.y24` e `com.xiaomi.mitv.tvmanager` elimina despertares constantes da CPU e pausas de coleta de lixo em segundo plano.
3. **Recomendações de configuração do launcher**:
   - Ative os botões só com ícone (`icon_only_buttons` e `icon_only_inputs` definidos como `true`) para uma barra superior minimalista e leve.
   - O fundo de céu (`sky_intensity` definido como `60`) é renderizado de forma limpa com aceleração por hardware sem afetar a taxa de quadros.
   - Use a proteção de tela minimalista do CleanYourTV em vez do `com.google.android.apps.tv.dreamx` para evitar downloads de rede em segundo plano de imagens 4K para a RAM.
