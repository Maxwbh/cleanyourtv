> Tradução para o português do Brasil de [themes/retro/README.md](../../../../themes/retro/README.md). Em caso de divergência, prevalece a página em inglês.

# Retro

Uma tela inicial minimalista com sabor retrô: fundo preto puro, um dock sem nenhuma faixa nem borda
(os apps flutuam sobre o papel de parede), um destaque de foco só no contorno em vez da placa de vidro brilhante, nenhum
gradiente de cor ambiente e um papel de parede que acompanha a hora do dia.

![Tema Retro](../../../../themes/retro/screenshot.jpg)

**Autor:** REGT-URRED (GitHub) · [@yulrred](https://instagram.com/yulrred) (Instagram)

## O que ele muda

| Chave | Valor | Efeito |
|---|---|---|
| `background_color` | `#000000` | Preto puro atrás de tudo |
| `dock_band` | `false` | Sem faixa no dock e sem borda: os blocos flutuam sobre o papel de parede |
| `glass_style` | `rim` | Foco desenhado só como um contorno nítido, sem placa, sem reflexo, sem brilho |
| `dock_title` | `false` | Sem o nome grande do app acima do dock enquanto você se move |
| `ambient_glow` / `app_glow` | `false` | Sem gradiente de cor em tela cheia atrás do app em foco |
| `columns` | `5` | Cinco blocos por fileira |
| `icon_only_buttons` / `icon_only_inputs` | `true` | Entradas, Wi-Fi e Configurações como ícones redondos |
| `wifi_status_color` | `true` | Ícone de Wi-Fi verde enquanto está online |
| `tile_menu` | `true` | Mantenha OK pressionado em um bloco para Adicionar ao dock, Mover, Remover e Informações do app |
| `wallpaper_rotation_minutes` | `60` | Alterna somente quando muda o grupo da hora do dia |
| `wallpaper_moods` | manhã/fim de tarde/noite | Veja abaixo |
| `wallpaper_dim` | `10` | Um leve escurecimento para que a imagem mantenha a cor |
| `reduced_motion` | `true` | Movimento mais calmo, menos quadros |

`glass_style` e `dock_band` funcionam os dois no launcher principal. Um build mais antigo que um deles ainda aplica
o resto do tema e ignora essa chave.

## Apps: você escolhe

Este tema **não** fixa nenhum app. Os seus apps instalados preenchem o dock (`fill_dock` está ativado), e você
pode definir a sua própria ordem com `dock_apps` em `themes/retro/config.json` ou nas Configurações do launcher
na TV.

**Recomendado:** instale o [SmartTube](https://github.com/yuliskov/smarttube) (quem instala é o usuário, por
sideload ou loja) como substituto do YouTube, sem anúncios e sem rastreamento. É opcional: se você
mantiver o app original do YouTube, deixe-o como está.

## Papéis de parede: hora do dia ou uma única imagem

O tema traz três imagens em `wallpapers/`:

| Arquivo | Aparece |
|---|---|
| `6am_4pm.jpg` | Da manhã à tarde |
| `4pm_9pm.jpg` | Da tarde à noite |
| `9pm_6am.jpg` | Da noite à manhã |

O launcher escolhe o grupo que corresponde ao relógio, então o mesmo tema muda de cara ao longo do dia.
Os horários são os que o autor usa (Peru); edite `wallpaper_moods` para mudá-los.

Para usar **uma única imagem fixa** no lugar delas:

1. Copie a sua imagem para `themes/retro/wallpaper.jpg` (1920x1080, menos de cerca de 300 KB).
2. Em `config.json`, defina `"wallpaper_rotation_minutes": 0` e remova `"wallpaper_moods"`.
3. Envie o tema de novo.

Para trocar as imagens, qualquer JPEG de 1920x1080 com menos de cerca de 300 KB funciona. Mantenha os nomes se quiser
os grupos por hora do dia, ou renomeie os arquivos e atualize `wallpaper_moods`. As imagens que vêm com o tema são
do próprio autor; veja `CREDITS.md`.

## Instalar

```bash
TV_HOST=<tv ip> tools/theme.sh themes/retro
# Windows
powershell -ExecutionPolicy Bypass -File tools\theme.ps1 -TvHost <tv ip> themes\retro
```

Desfaça com `tools/theme.sh --reset`.

## Testado em

Philips Google TV TA7 (PH3M_AL_T32, Android 14, Google TV), launcher 2.6.

## Crédito e forks

Você pode copiar, alterar e reutilizar este tema. Mantenha o crédito do autor acima. Se publicar uma versão
modificada, use outro nome de pasta e outro identificador para o seu tema, para que as pessoas consigam diferenciá-los.
