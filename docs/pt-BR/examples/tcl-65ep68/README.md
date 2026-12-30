> Tradução para o português do Brasil de [examples/tcl-65ep68/README.md](../../../../examples/tcl-65ep68/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 65EP68

Android TV 11 (API 30), firmware `V8-R851T02-LF1V722` / build `AR06`. Um aparelho Realtek RTD2851, a mesma
plataforma de `tcl-43ep660/`, `tcl-50ep680/` e `tcl-55ep640/`, em uma build de firmware mais nova (AR06 em
vez de AR04/AR05). `ro.product.model` e `ro.product.device` são os dois `BeyondTV`, então um
`tools/tv.py --probe` só nomeia a plataforma; o modelo comercial é o do próprio aparelho.

O `config.json` daqui é o que `tools/theme.sh` envia (dock, apps ocultos, Live TV, cor do papel de parede):

```sh
TV_HOST=<tv ip> tools/theme.sh examples/tcl-65ep68
```

## Coisas que vale saber

- **`com.tcl.tv` precisa continuar ativado.** É o único app deste firmware que responde a
  `android.intent.action.VIEW` com `vnd.android.cursor.item/channel`, que é o que o menu de entradas do
  launcher envia para abrir uma porta HDMI ou AV. Desative-o e as portas continuam listadas, mas abrir uma
  não faz nada. Ele é ocultado da grade no lugar disso, porque o menu de entradas já o cobre.
- **`com.tcl.tvinput` leva as duas entradas.** `.passthroughinput.TvPassThroughService` atende HDMI e
  AV, `.TDTVInputService` atende o sintonizador. Não há como manter um e descartar o outro, e descartar o
  pacote leva as portas HDMI junto.
- **O launcher original é `com.google.android.tvlauncher`** com prioridade de Home 2. Um `FallbackHome`
  do fornecedor (`com.tcl.keycustomfunctionservice/.FallbackHome`) e
  `com.android.tv.settings/.system.FallbackHome` também reivindicam a HOME com prioridades negativas; os dois
  são placeholders, então a proteção de Home do `tools/disable.sh` continua se recusando a deixar o aparelho
  sem launcher.
- **`com.google.android.tungsten.setupwraith` é dono da rede Wi-Fi salva**, então a lista não mexe nele e
  `tools/disable.sh` o pularia de qualquer forma. Esqueça a rede e conecte-se de novo nas Configurações se
  você quiser que ele saia.
- **O atualizador de firmware é mantido, mas não há nada para baixar.** Os hosts OTA da TCL para esta
  plataforma (`eu-update.cedock.com`, `na-update.cedock.com`, `as-update.cedock.com`) não respondem, e a
  comunidade distribui builds mais novas pelos próprios canais. Um flash por USB de uma IMG completa apaga
  `/data`, então a lista e o launcher precisam ser aplicados de novo depois.
- **Os botões de apps dedicados do controle são configurações globais, não pacotes.** O firmware os mapeia
  com entradas `CustomKey_*` (`KEYCODE_TCL_IQIYI`, `KEYCODE_TCL_PLUTOTV` e similares) que abrem um app
  pré-instalado ou um link da Play Store. Desativar esses apps deixa os botões sem fazer nada, que é o que
  esta lista faz.
- **Entradas vistas por `dumpsys tv_input`:** HDMI 1-4 como `hdmi_port=1..4` e o sintonizador como
  `com.tcl.tvinput/.TDTVInputService`, com o roteamento HDCP/áudio em `com.tcl.tvinput`.
