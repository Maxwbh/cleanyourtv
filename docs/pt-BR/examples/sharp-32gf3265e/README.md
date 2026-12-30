> Tradução para o português do Brasil de [examples/sharp-32gf3265e/README.md](../../../../examples/sharp-32gf3265e/README.md). Em caso de divergência, prevalece a página em inglês.

# Sharp 32GF3265E

Isto leva a TV de uma interface lenta e entulhada para uma rápida e responsiva. A diferença é da água para o vinho!

Testado em um Sharp 32GF3265E ("SHARP 2K Smart TV", device umeda, placa Skyworth), Google TV no Android 11
(SDK 30), firmware RTM9.241015.004, ao longo de vários dias em novembro de 2026.

## Aplicar

Execute estes comandos a partir da raiz do repositório:

```bash
TV_HOST=<tv ip> tools/disable.sh examples/sharp-32gf3265e/debloat.txt
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1 launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/sharp-32gf3265e
```

A segunda linha instala o launcher do repositório como Início (o próprio script desativa o launcher original
quando o novo passa a ser dono da tela Início); a terceira envia a configuração desta pasta (dock, faixa de vidro,
tecla de engrenagem, Home ao ligar).

Desfazer:

```bash
TV_HOST=<tv ip> tools/restore.sh examples/sharp-32gf3265e/debloat.txt com.google.android.apps.tv.launcherx
```
(o launcher original continua desativado; o launcher do repositório é a tela Início)

## Observações

- O botão de engrenagem do controle é mapeado para o keycode 83 no receptor IR desta placa; com
  settings_key_keycodes e settings_key_panel em examples/sharp-32gf3265e/config.json, ele abre o painel de
  configurações rápidas do launcher. Via Bluetooth, o mesmo botão físico pode ser mapeado para um keycode
  diferente: capture-o com getevent -lt e adicione-o à lista.
- O key_filter precisa estar ligado para esse mapeamento, e neste firmware uma tecla mantida pressionada então
  não recebe repetição automática do Android (manter a tecla de Volume pressionada sobe um passo por toque). Via
  Bluetooth, o próprio controle repete os relatórios da tecla enquanto ela está pressionada, o que nenhum filtro
  de teclas consegue distinguir de toques de verdade; use o controle no modo IR para um comportamento calmo.
- O DNS privado funciona neste aparelho (o dono usa dns.adguard-dns.com); defina-o nas configurações de rede
  da TV. Esta pasta não o configura.
- Consumo em espera: o botão de energia do controle só suspende o aparelho (espera), nunca corta a energia da
  rede elétrica. Configure por ADB se quiser: tela apagada após 10 min (system screen_off_timeout 600000) e
  suspensão completa após 1 h (secure sleep_timeout 3600000).
- Os pacotes de teste de fábrica continuam ativos e nunca podem ser abertos.
- O firmware reativou o Assistente (com.google.android.katniss) uma vez ao ligar. A linha dele continua
  comentada, então aplicar esta lista deixa o Assistente ligado (neste aparelho ele está desligado por escolha
  do dono); descomente-a para desligar o Assistente de novo, botão de microfone incluído.
