> Tradução para o português do Brasil de [examples/coocaa-p9-projector/README.md](../../../../examples/coocaa-p9-projector/README.md). Em caso de divergência, prevalece a página em inglês.

# Projetor Coocaa P9 (MediaTek mt5862, Android 9 / Coocaa OS)

Notas sobre o projetor inteligente LCD Coocaa P9 (酷开 P9) rodando Coocaa OS sobre Android 9 (plataforma MediaTek mt5862).
Verificado após reinícios a frio com 28 pacotes desativados.

## Informações do aparelho

| Campo | Valor |
|---|---|
| Modelo | `Projector` (Varejo: Coocaa P9 / 酷开 P9) |
| Marca / Fabricante | MediaTek / Coocaa (Skyworth) |
| SoC / Placa | MediaTek `mt5862` (`mt5862_bga_1g`) |
| Android / SDK | `9` / `28` (PPR2.180905.006.A1 dev-keys) |
| ABI do userspace | `armeabi-v7a` (32 bits) |
| SELinux | `permissive` |
| RAM | 1 GB (~823 MB utilizáveis) |

## Como ativar o ADB (passo essencial)

A sequência secreta para revelar as Opções do desenvolvedor no Coocaa P9 é diferente das TVs Skyworth comuns:

1. Abra **设置 (Configurações)** ➔ **通用 (Geral)**.
2. Mova o cursor para colocar o foco em **关于本机 (Sobre esta TV)**.
3. Com o foco em 关于本机, pressione **LEFT** no controle **7 vezes** (`LEFT LEFT LEFT LEFT LEFT LEFT LEFT`).
4. Volte ao menu 通用 (Geral): **开发者选项 (Opções do desenvolvedor)** agora aparece abaixo de 关于本机.
5. Entre em 开发者选项 e ligue **USB 调试 (Depuração USB)**.
6. Conecte por ADB na porta 5555 (`adb connect <ip>:5555`) e aceite o pedido de autorização na tela projetada.

## Avisos críticos

- **NUNCA desative `com.tianci.movieplatform`:** No Coocaa OS, a cadeia de boot está fixada neste pacote de launcher. Desativá-lo resulta em um travamento no logotipo COOCAA. Mantenha-o ativado.
- **NUNCA desative `com.coocaa.home.plug.projection`:** Este é o serviço de hardware específico do projetor, responsável pelo foco automático, foco elétrico e correção de trapézio.

## Pular os anúncios em vídeo do boot

O anúncio de boot de 15 segundos pode ser pulado permanentemente sem root:

```bash
tools/tv.py 'setprop persist.sys.bootvideo.time 1'
```

*O valor original antes da modificação estava não definido / vazio (o sistema usa por padrão um vídeo de 15s em `/vendor/stream/bootvideo.mp4`).*

## Troca do launcher e como desfazer

O launcher de referência funciona sem problemas quando compilado com o ID de aplicativo `com.coocaa.tvhome`:

1. Compile o launcher:
   ```bash
   (cd launcher && ./gradlew assembleRelease -PlauncherApplicationId=com.coocaa.tvhome)
   ```
2. Instale o APK por ADB.
3. Mude as propriedades da página inicial padrão e a activity Home:
   ```bash
   tools/tv.py 'setprop persist.service.homepage.pkg com.coocaa.tvhome'
   tools/tv.py 'setprop persist.service.homepage.cls com.gathin.tvhome.MainActivity'
   tools/tv.py 'cmd package set-home-activity com.coocaa.tvhome/com.gathin.tvhome.MainActivity'
   ```
4. A tecla Início do controle agora abre normalmente o launcher CleanYourTV.

### Desfazer a troca do launcher

Para restaurar o launcher original da Coocaa:

```bash
tools/tv.py 'setprop persist.service.homepage.pkg com.tianci.movieplatform'
tools/tv.py 'setprop persist.service.homepage.cls com.coocaa.homepage.vast.projector.ProjectorHomeActivity'
tools/tv.py 'cmd package set-home-activity com.tianci.movieplatform/com.coocaa.homepage.vast.projector.ProjectorHomeActivity'
```

*Nota: Diferente da placa Realtek em `skyworth-8r40-k5c`, modificar `persist.service.homepage.*` nesta placa MediaTek mt5862 NÃO impediu o `adbd` de iniciar após um reinício a frio.*
