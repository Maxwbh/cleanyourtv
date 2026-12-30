> Tradução para o português do Brasil de [examples/tcl-75p635/README.md](../../../../examples/tcl-75p635/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 75P635: TV ao vivo em Entradas

Neste aparelho BeyondTV4 (Android TV 11, build `RP1A.200622.001 release-keys`, device G07),
o app do sintonizador é `com.tcl.tv`. O `live_tv_package` embutido no launcher aponta para outro,
então a TV ao vivo ficaria fora de Entradas sem esta correção.

O [config.json](../../../../examples/tcl-75p635/config.json) define `live_tv_package` como `com.tcl.tv` e oculta o ícone do app de TV
bruto na grade (ele continua acessível pela pílula Entradas). A partir da raiz do repositório,
aplique-o a um launcher instalado com:

```sh
TV_HOST=<tv ip> tools/theme.sh examples/tcl-75p635
```

Se você já usa um tema personalizado, adicione estas duas chaves ao `config.json` desse tema:

```json
"live_tv_package": "com.tcl.tv",
"hidden_apps": ["com.tcl.tv"]
```

## Observação sobre reinicialização

`com.tcl.notereminder` volta a ficar ativo depois de uma reinicialização neste firmware
(`com.tcl.usercenter` continua desativado). Desative-o de novo depois de cada reinício:

```sh
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py "pm disable-user --user 0 com.tcl.notereminder"
```

## Troca da tela Início para o launcher

Nesta TV, o `cmd package set-home-activity` precisa ser chamado enquanto o launcher novo já está
em primeiro plano, e depois o `setupwraith` precisa ser desativado imediatamente em seguida.
A versão de sistema /product do setupwraith renasce a cada keyevent HOME até ele ficar
totalmente disabled-user. O `launcher/build-and-install.sh` executa o set-home-activity, mas não desativa o
setupwraith, então desative-o à mão logo depois da instalação, como o cabeçalho da lista diz.
