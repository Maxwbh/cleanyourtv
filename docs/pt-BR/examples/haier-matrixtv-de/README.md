> Tradução para o português do Brasil de [examples/haier-matrixtv-de/README.md](../../../../examples/haier-matrixtv-de/README.md). Em caso de divergência, prevalece a página em inglês.

# Haier MatrixTV DE (Google TV 14, omonia)

Produto `HR9676EUF`, firmware `UKN2.241219.053` (MediaTek, placa da família CVTE, a placa da
[AQUA MatrixTV EE 50](../aqua-matrixtv-ee-50/README.md)). As duas metades funcionam neste aparelho: a lista de debloat
e o launcher como Home. Testado em 31 de outubro de 2026 em um aparelho, ao longo de vários reinícios, com o
controle real. Teste no mesmo dia, não uma prova de vários dias.

| Arquivo | O que é |
|---|---|
| `debloat.txt` | Os 14 pacotes que a lista desativa, agrupados e comentados (outros quatro estavam desligados neste aparelho por escolha do dono e estão comentados) |
| `config.json` | App Live TV e animações desligadas; acrescente os seus próprios `dock_apps` |

Todos os comandos rodam a partir da raiz do repositório, com o IP da TV em `TV_HOST`.

## Conexão

A porta 5555 estava fechada de fábrica, então a Depuração sem fio foi o caminho: `adb pair`, `adb connect`,
depois `adb tcpip 5555`. Tanto a 5555 quanto a Depuração sem fio somem depois de cada inicialização completa,
então cada inicialização precisa de um novo código de pareamento da TV.

## Instalar, do zero ou de novo

Veja primeiro a nota sobre Wi-Fi em `debloat.txt`, depois a lista enquanto a tela Início do Google TV ainda é dona
da tela Início, e então o launcher.

```bash
TV_HOST=<tv-ip> tools/disable.sh examples/haier-matrixtv-de/debloat.txt
TV_HOST=<tv-ip> launcher/build-and-install.sh
TV_HOST=<tv-ip> tools/theme.sh examples/haier-matrixtv-de
```

## Desfazer tudo

```bash
TV_HOST=<tv-ip> tools/restore.sh examples/haier-matrixtv-de/debloat.txt com.google.android.apps.tv.launcherx
```

## Peculiaridades deste firmware, todas verificadas na TV

- A engrenagem envia `KEYCODE_NOTIFICATION` (83), uma tecla global para o `GlobalKeyListener` do launcherx,
  então não faz nada depois que o launcherx é desativado, e as Configurações abrem pela barra superior do
  launcher. `settings_key_keycodes` `[83]`, `consume_volume_keys` e `HOME_KEY_SERVICE=1` a trouxeram de volta
  com a subida contínua do volume intacta, verificado pelo dono no controle real. Isso é o oposto da troca
  anotada para a AQUA e a [MatrixTV GE](../haier-hr9216eu/README.md). Mas o dono achou a TV lenta com o assistente
  ligado e melhor com ele desligado, então este aparelho roda sem ele. Foi a sensação, não uma medição, e a
  primeira verificação veio logo depois de um reinício.
- As animações do launcher custam muito aqui: 49% dos quadros atrasaram, com mediana de 57 ms, ao percorrer a
  dock com elas ligadas, e nenhum, a 12 ms, com `animations` desligado. O papel de parede quase não fez
  diferença.
- `com.netflix.ninja` volta ativado a cada boot, e se iniciou sozinho por um job agendado. Oculte-o com
  `hidden_apps`. `cmd appops set com.netflix.ninja RUN_ANY_IN_BACKGROUND ignore` foi aceito e sobreviveu a um
  reinício.
- Buscas por voz de uma música ou vídeo respondem "Google Assistant is having trouble processing your request"
  depois que o launcherx é desativado (`docs/TROUBLESHOOTING.md`).
- O botão liga/desliga do controle é uma suspensão leve sem boot, então "Abrir ao iniciar" não dispara a partir
  dele.
- `input keyevent 26` ou `KEYCODE_SLEEP` por ADB tirou o aparelho da rede em segundos, e ele então precisou do
  controle real para acordar.
- Ao despertar da suspensão, a tela "Who's watching" do próprio YouTube pode aparecer em uma conta com vários
  canais.
