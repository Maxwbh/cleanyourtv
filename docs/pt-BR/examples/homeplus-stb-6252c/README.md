> Tradução para o português do Brasil de [examples/homeplus-stb-6252c/README.md](../../../../examples/homeplus-stb-6252c/README.md). Em caso de divergência, prevalece a página em inglês.

# Home+ STB-6252C

A caixa de TV a cabo e OTT que a China Network Systems (Home+, 中嘉寬頻, Taiwan) aluga, fabricada pela
Inspur: `STB-6252C`, MediaTek MT5221, 1.85 GB de RAM, userspace de 32 bits, Android TV 11 (API 30, Operator
Tier), build `Homeplustv/STB6252C/STB6252C:11/MAIN/2.22.12`. Com debloat feito e rodando o launcher deste
repositório no lugar do launcher da operadora. Tudo é desativado, nada é desinstalado; `debloat.txt` diz por
que cada pacote saiu e lista o que foi mantido de propósito.

Todos os comandos rodam a partir da raiz do repositório no Windows. O ADB precisa estar ligado para qualquer
um deles: Opções do desenvolvedor > Depuração USB, depois aceite o aviso na caixa. A porta 5555 abre só com
isso.

## Instalar

```powershell
tools\disable.ps1 -TvHost <box ip> examples\homeplus-stb-6252c\debloat.txt
launcher\build-and-install.ps1 -TvHost <box ip> -StockLauncher com.inspur.isoc.launcher
```

`-StockLauncher` é obrigatório: o launcher da operadora não é um que o script reconheça.

Execute `build-and-install.ps1` em uma janela de console. Com as command-line tools 15859902, o SDK grava XML
versão 4, o Gradle imprime um aviso inofensivo sobre isso no stderr, e o Windows PowerShell 5.1 transforma
essa linha em um erro de término quando o stderr é redirecionado. O script para antes de tocar na caixa.

## Desfazer tudo

```powershell
tools\restore.ps1 -TvHost <box ip> examples\homeplus-stb-6252c\debloat.txt -Stock com.inspur.isoc.launcher
```

## TV ao vivo

O app Live TV é o `com.android.tv` (a build LiveTv_CNS da operadora) no sintonizador DVB-C
`com.inspur.tang.mwtvinput/.MWTvInputService/HW28`. Coloque-o na dock e defina-o como `live_tv_package`.

O menu de entradas do launcher envia ao Live TV uma URI de canal passthrough. O LiveTv_CNS não consegue
interpretá-la em uma partida a frio, e a janela dele se fecha de novo, o que parece uma falha. No
`config.json` de um tema:

```json
"live_tv_package": "com.android.tv",
"live_tv_input_id": "none",
"input_sources": ["HW28=-"]
```

`live_tv_input_id` nomeia uma entrada que não existe, então a fileira Live TV recorre a iniciar o app
normalmente, o que funciona. `input_sources` remove a fileira do próprio sintonizador, que envia a mesma URI.

## Notas

- `screencap` retorna um arquivo vazio. Verifique a tela Início com `dumpsys window | grep mCurrentFocus`.
- Não há launcher do Google. O único outro pacote que reivindica a HOME é
  `com.android.tv.settings/.system.FallbackHome`.
- `com.inspur.android.daemon` continua ativado. Ele controla o LED frontal, um encerrador de processos por
  pouca memória, as teclas globais do controle (o botão YouTube) e algumas configurações de boot. Ele não
  reativa pacotes nem redefine a tela Início, e não encerrou o launcher em segundo plano.
- A caixa geralmente fica no Wi-Fi. Desativar um pacote `com.inspur.*` com o uid de sistema registra
  "Remove all networks for app", mas as redes salvas pertencem ao sistema e sobreviveram. Confira
  `cmd wifi list-networks` antes e depois.
- A caixa não é certificada para Netflix, e a Play Store informa que o Netflix é incompatível.
