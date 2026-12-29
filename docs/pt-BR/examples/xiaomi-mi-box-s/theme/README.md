> Tradução para o português do Brasil de [examples/xiaomi-mi-box-s/theme/README.md](../../../../../examples/xiaomi-mi-box-s/theme/README.md). Em caso de divergência, prevalece a página em inglês.

# LumiFlow (tema para Mi Box S)

Um tema de aparelho para a Xiaomi Mi Box S (MIBOX4, Android TV 9, 2 GB): dock de vidro fosco sobre fotos em
rotação, um botão de biblioteca de apps, uma linha de estatísticas sob o relógio e movimento mais calmo. É apenas
um `config.json`: não há mudanças no código do launcher (tela inicial) e nenhuma imagem é distribuída. "LumiFlow"
é só o nome desta pasta, não uma marca registrada.

![LumiFlow on a Mi Box S: glass dock, a darkened photo, stats line](../../../../devices/xiaomi-mi-box-s-lumiflow.jpg)

*Uma captura de tela da TV. O nome da rede Wi-Fi está borrado. A imagem atrás dela é uma foto do próprio dono e não está incluída; há mais capturas no [guia da Mi Box](../../../devices/xiaomi-mi-box-s.md).*

| Chave | Por quê |
|---|---|
| `dock_apps` | YouTube, Netflix, Hotstar e Zee5 primeiro. Troque pelos seus quatro apps (`pm list packages -3`). |
| `live_tv_package: ""` | O box não tem sintonizador, então o menu Inputs não tem nada a oferecer. |
| `wallpaper`, `wallpaper_rotation_minutes: 1`, `wallpaper_order: shuffle` | Faz rodízio das imagens em `wallpapers/`. O intervalo é em minutos inteiros: 1 é o mais rápido, e `0.25` é lido como `0`, o que para o rodízio. |
| `dock_glass`, `dock_opacity: 75` | A faixa da dock como vidro fosco, para a imagem aparecer atrás dos blocos. |
| `app_library` | Uma pílula App library depois da última fileira da tela inicial. |
| `show_stats` | CPU, memória e armazenamento livre sob o relógio. |
| `reduced_motion` | Menos saltos e esmaecimento; mais gentil com um box de 2 GB. |

## Suas próprias fotos

Imagens não estão incluídas. Crie uma pasta `wallpapers/` ao lado do `config.json` e coloque nela arquivos JPEG,
PNG ou WebP, depois envie a pasta:

```powershell
tools\theme.ps1 -TvHost <tv ip> examples\xiaomi-mi-box-s\theme
```

Sem imagens o tema continua funcionando: a tela inicial mantém sua cor lisa.

Em um box de 2 GB, uma foto em cores completas é pesada, e uma foto clara afoga o relógio e os blocos. Salve cada
imagem como um JPEG de 1280×720 com menos de cerca de 300 KB e escureça-a na própria imagem, para que
`wallpaper_dim` possa ficar em 0. Use imagens que você tenha o direito de mostrar.

Remova-o com `tools\theme.ps1 -TvHost <tv ip> -Reset`.
