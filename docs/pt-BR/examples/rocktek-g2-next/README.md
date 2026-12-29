> Tradução para o português do Brasil de [examples/rocktek-g2-next/README.md](../../../../examples/rocktek-g2-next/README.md). Em caso de divergência, prevalece a página em inglês.

# RockTek G2 Next (RT-G2 Next, Google TV 14)

Testado em um RockTek G2 Next, que se identifica como `RT-G2 Next`, com Google TV 14 (SDK 34),
firmware `URO4.260304.046.15466781` e Ethernet integrada em 2026-12-08.
Foi uma única sessão com verificações após reinício. A [lista do RockTek G2](../../../../examples/rocktek-g2/debloat.txt)
cobre o RT-G2 mais antigo em um firmware diferente.

## O que há nesta pasta

| Arquivo | Finalidade |
|---|---|
| `debloat.txt` | As seis desativações padrão, com cinco apps de mídia escolhidos pelo dono comentados |
| `tv.json` | Notas de modelo e firmware para as tabelas de TVs geradas |

## Seleção da tela inicial

O launcher (tela inicial) de referência foi instalado e iniciado com sucesso. O Android registrou
`com.gathin.tvhome` como o detentor da função Home e `com.gathin.tvhome/.MainActivity` como a activity HOME
preferida para o usuário 0. A consulta HOME retornou estes candidatos:

| Componente | Prioridade |
|---|---:|
| `com.google.android.apps.tv.launcherx/.home.HomeActivity` | 2 |
| `com.google.android.tungsten.setupwraith/.RecoveryActivity` | 1 |
| `com.gathin.tvhome/.MainActivity` | 0 |
| `com.android.tv.settings/.system.FallbackHome` | -1000 |

Com o redirecionamento pausado, um toque injetado na tecla Início trouxe o Google TV para o primeiro plano na
tarefa Home do sistema. O Android 14 verifica as prioridades dos candidatos antes de consultar a activity
preferida salva. O assistente de configuração também está à frente do CleanYourTV nesta consulta.
[Resolução de intents do Android 14](https://github.com/aosp-mirror/platform_frameworks_base/blob/android-14.0.0_r1/services/core/java/com/android/server/pm/ResolveIntentHelper.java)

## Alternativa que funciona

Mantenha a tela inicial do Google TV e o assistente de configuração ativados. Rode o instalador a partir da raiz
do repositório com `HOME_KEY_SERVICE=1` para ativar o serviço de acessibilidade da tecla Início.

```bash
TV_HOST=<tv ip> STOCK_LAUNCHER=none HOME_KEY_SERVICE=1 launcher/build-and-install.sh
```

Salve o `config.json` a seguir em uma pasta de tema local. Aplique o tema com
`TV_HOST=<tv ip> tools/theme.sh <theme folder>`.

```json
{
  "stock_home_redirect": "com.google.android.apps.tv.launcherx",
  "key_filter": false
}
```

O HomeKeyService observa a janela da tela inicial do Google TV e traz o CleanYourTV para a frente. Com a
filtragem de teclas desligada, o Android continua tratando os eventos de tecla do controle. Depois de um
reinício, o serviço estava vinculado, o CleanYourTV veio para o primeiro plano e a tecla Início voltava para
ele. O dono relatou que as verificações iniciais no controle físico funcionaram, incluindo atalhos de apps,
volume mantido pressionado e o comando do Assistente “Open YouTube”. Desligar o serviço Home do CleanYourTV em
Accessibility (Acessibilidade) faz a tecla Início abrir o Google TV de novo.

A consulta por `com.google.global_button.ACTION_LAUNCH_APP` retornou um receiver para o usuário 0, na tela
inicial do Google TV. O mesmo pacote trata links de resultados do Google TV como `https://tv.google.com/show/`.
As verificações no controle foram feitas com o Google TV ativado.

## Observações sobre pacotes

As seis entradas ativas e os cinco apps de mídia comentados foram todos desativados para o usuário 0 na unidade
testada. As onze desativações se mantiveram após o reinício.

- Google Feedback (`com.google.android.feedback`) e TV Feedback Consent
  (`com.android.tv.feedbackconsent`).
- Serviços de propaganda e personalização do Android 14 (`com.android.adservices.api`,
  `com.android.ondevicepersonalization.services` e `com.android.federatedcompute.services`).
- O stub de instalação automática de apps de parceiros (`android.autoinstalls.config.google.gtvpai`).
- Cinco apps de mídia escolhidos pelo dono.

São observações de uma única sessão. Uma lista reutilizável precisa de vários dias de uso normal.

Depois de mexer no box, siga os [passos para desligar a depuração](../../PROMPT.md) e verifique a porta 5555 com
`tools/adb-closed.py <tv ip>`.
