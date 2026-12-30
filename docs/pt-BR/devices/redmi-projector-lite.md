> Tradução para o português do Brasil de [docs/devices/redmi-projector-lite.md](../../devices/redmi-projector-lite.md). Em caso de divergência, prevalece a página em inglês.

# Redmi Projector Lite (Hi3751V350, ROM CVTE), Android 9

A partir do relato de @XucroYuri na #1178. Uma sessão, sem lista de pacotes. A principal descoberta é que o ADB
pela rede fica aberto e sem autenticação, o que importa antes de alguém começar o procedimento neste projetor.

| Campo | Valor observado |
|---|---|
| Modelo de varejo | Redmi Projector Lite (Redmi 投影仪 Lite 版) |
| Modelo / SoC | `Projector_10` / HiSilicon `Hi3751V350`, `ro.product.board=bigfish` |
| Fingerprint | `HiDPT/Hi3751V553_32_DMO_2layer_1024M` |
| ROM | compilada pela CVTE, `ro.product.rom.rommodelnumber=CVTE-PJ-DANGBEIOS-001` |
| Android / API | Android 9 / 28 |
| App de Configurações | `com.asu.settings` (sem Opções do desenvolvedor) |
| Home original | `com.mitv.tvhome.pub` |

## O ADB pela rede não pode ser fechado no próprio projetor

```
[ro.adb.secure]: [0]
[init.svc.adbd]: [running]
[persist.adb.tcp.port]: [5555]
[ro.CVT_DEF_ADB_DEFAULT_VALUE]: [0]
```

`ro.adb.secure=0`: qualquer aparelho na rede obtém um shell na porta 5555 sem nenhum pedido de autorização. O
passo de fechamento em [PROMPT.md](../PROMPT.md) não pode passar aqui, e `tools/adb-closed.py <tv ip>`
continua informando que a porta está aberta:

| Tentativa | Resultado |
|---|---|
| Settings > 账号与安全 (Conta e Segurança) > desligar a opção de ADB | A porta 5555 continua aberta, e a opção volta a ficar ligada depois de um reinício |
| Opções do desenvolvedor | Não existem: `com.android.settings/.Settings$DevelopmentSettingsDashboardActivity` não existe e `android.settings.APPLICATION_DEVELOPMENT_SETTINGS` não resolve |
| `setprop persist.adb.tcp.port -1` | Lê de volta `-1`, redefinido para `5555` no boot seguinte |
| `stop adbd` | `stop: must be root` |
| `ro.CVT_DEF_ADB_DEFAULT_VALUE` (ou um gêmeo persist) | Sem efeito: lido no boot, antes de o shell poder defini-lo |

Até haver um jeito de desligá-lo, mantenha o projetor em uma rede só dele (uma rede de convidados ou VLAN que
outros aparelhos não alcancem), e diga isso claramente no fim da sessão em vez de repetir a verificação.

### Uma chave no menu de fábrica da CVTE, de um aparelho com o mesmo SoC (não testado aqui)

A partir do comentário de @fgarciag97 na #1178: em uma Sankey SMART_TV, com firmware CVTE no mesmo
`Hi3751V350` / `bigfish` (Android 12, `Hi3751V352E_DMO`), o ADB pela rede é desligado pelo controle, como
[`examples/sankey-smart-tv-hi3751v350/README.md`](../../../examples/sankey-smart-tv-hi3751v350/README.md) descreve:

1. Mude primeiro para uma entrada (TV ou HDMI); o menu não abre a partir do launcher.
2. Pressione **MENU** e depois **1 1 4 7** rapidamente.
3. **DEBUG > ADB ENABLE > OFF**, depois saia com Voltar e não toque em mais nada.

`tools/adb-closed.py` então informou "closed: the TV refused the connection", duas vezes; a porta fechada não
foi conferida de novo depois de um reinício. Não se sabe se a ROM de projetor da Dangbei mantém esse menu. Só a
linha do ADB: no mesmo menu, SHIPPING INIT e BOARD INIT redefinem o aparelho. Isto é uma sequência de teclas do
controle; nada é iniciado por ADB.

## Home

- `cmd package set-home-activity` imprimiu `Success`, mas o Início continuou em `com.mitv.tvhome.pub`, e o
  `system_server` então forçou a parada do novo launcher:

  ```
  D kill    : 当前进程是用户进程:com.gathin.tvhome
  I ActivityManager: Force stopping com.gathin.tvhome appid=10046 user=0: from pid 1986
  ```

- O build com o ID de aplicativo `com.ts.launcher`, que funciona em TVs Xiaomi chinesas
  ([`xiaomi-mitv-aetp0-dofus.md`](xiaomi-mitv-aetp0-dofus.md)), não ajudou: a proteção aqui é da CVTE, não da
  Xiaomi.
- `ro.desktop.appwhitelist=com.cvte.tv.media,com.hisilicon.miracast,com.cvte.tv.pictorial` não filtrou os
  candidatos a HOME: um launcher de terceiros foi listado normalmente por `cmd package query-activities` para
  `category.HOME`.
- Quem relatou descobriu que o Início só passou para o substituto depois que `com.mitv.tvhome.pub` foi desativado,
  e que isso sobreviveu a um reinício. Esta é uma placa CVTE, então o [AGENTS.md](../AGENTS.pt-BR.md) mantém o
  launcher original ativado, a menos que uma pasta `examples/` para esta placa exata o desative, e pede um
  reinício com Home e ADB confirmados antes de qualquer outra coisa (#741). Ainda não existe essa pasta, então
  trate isto como o resultado de um único dono.
- No aparelho Sankey, a tecla Início e o boot enviam `MAIN` + `HOME` + `COMMON_HOME`
  (`ro.CVT_EN_COMMON_HOME_INTENT=1`). O filtro HOME da MainActivity lista `COMMON_HOME` ao lado de `HOME` desde a
  #2219, então a tecla Início chega ao launcher em um aparelho assim; ligar a TV ainda abre o launcher original,
  porque a `MainActivity` não é compatível com direct boot, que é a metade acompanhada pela #1448. Confira
  `getprop | grep CVT_EN` aqui antes de tirar conclusões sobre o Home.

A medição de distância ToF, o foco automático e a correção de trapézio continuaram funcionando após a sessão.
