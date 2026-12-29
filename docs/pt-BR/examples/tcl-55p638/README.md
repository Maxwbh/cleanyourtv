> Tradução para o português do Brasil de [examples/tcl-55p638/README.md](../../../../examples/tcl-55p638/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 55P638: Live TV nas entradas

Neste aparelho BeyondTV4 (Android TV 11, build `RP1A.200622.001 release-keys`),
o app do sintonizador é `com.tcl.tv`, com a activity de abertura `.TVActivity`. O `live_tv_package`
embutido no launcher aponta para `com.mediatek.wwtv.tvcenter`, então Live TV fica
ausente das entradas mesmo com `com.tcl.tv` e `com.tcl.tvinput` ativados.

[config.json](../../../../examples/tcl-55p638/config.json) define `live_tv_package` como `com.tcl.tv`. A partir da raiz do repositório,
aplique-o a um launcher instalado com:

```sh
TV_HOST=<tv-ip> tools/theme.sh examples/tcl-55p638
```

Isso substitui a configuração de tema e os papéis de parede atuais. Se você já usa um tema
personalizado, acrescente `"live_tv_package": "com.tcl.tv"` ao `config.json` desse tema e aplique-o no lugar.

Verificado em 24 de outubro de 2026: o ADB confirmou o serviço do sintonizador e a activity de abertura da
Live TV; depois de aplicar essa configuração e reiniciar o launcher, o dono confirmou que Live TV
aparece nas entradas e abre corretamente. Nenhum pacote precisa ser reativado ou desativado para esta
correção.
