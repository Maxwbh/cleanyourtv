> Tradução para o português do Brasil de [docs/devices/skyworth-7t634-p3h.md](../../devices/skyworth-7t634-p3h.md). Em caso de divergência, prevalece a página em inglês.

# Skyworth / Coocaa K3 (创维/酷开 K3, 7T634_P3H, Android 13)

Notas sobre o launcher em uma única unidade do Skyworth / Coocaa K3 do mercado chinês, limitadas ao modelo de
sistema e ao firmware abaixo. O K3 Pro e outras placas ou firmwares do K3 não são cobertos.

## Aparelho e build testado

| Campo | Valor |
| :--- | :--- |
| Modelo comercial | Skyworth / Coocaa K3 (创维/酷开 K3) |
| Modelo de sistema | `7T634_P3H` |
| Produto / device | `sky_mt9633_7T631` / `mt9633` |
| Strings de plataforma | `mt9633` / `mt9952` |
| Android / SDK | 13 / 33, firmware Coocaa |
| Firmware | `TP1A.220624.021.A1 / eng.www-da.20260902.162554 / user / release-keys` |
| Tela física / interface do Android | 3840 x 2160 / 1920 x 1080, 240 dpi |
| Código do launcher testado | `v3.1.0`; nome de versão no Android `3.1`, código de versão `10` |
| ID de aplicativo testado pelo proprietário | `com.coocaa.cleanhome` (build local histórico, não é um ID recomendado) |
| Activity principal testada pelo proprietário | `com.coocaa.cleanhome/com.gathin.tvhome.MainActivity` |
| Data do teste principal | 2026-10-29 |

Sem root, gravação de firmware ou alterações em `/system`. O launcher original da Coocaa continuou ativado e
as propriedades de Home do fabricante não foram alteradas. Esta configuração do launcher não desativou nenhum
pacote; `com.tianci.ad` já estava desativado antes do teste. Não há lista de debloat testada para este modelo.

## Resultado

| Verificação | Resultado observado |
| :--- | :--- |
| Exibição e entrada do launcher | Área de trabalho visível, uma camada de saída do SurfaceFlinger visível e foco atual do InputDispatcher `OK` |
| Home no controle físico | Voltou para o CleanYourTV |
| Retorno do app de clima | Voltar retornou à área de trabalho |
| Abrir a tela Início original da Coocaa | O Início on Fire redirecionou para o CleanYourTV |
| Um reinício da TV | O CleanYourTV apareceu sem pressionamento de Home injetado nem abertura manual do launcher; a imagem na TV física também foi conferida |
| Data em chinês e data lunar | Exibidas com os ajustes locais de texto em chinês |
| Item Entradas | HDMI1, HDMI2, AV e TV ao vivo listados com `coocaa_sources=true` |
| Complemento opcional de clima | Build local em chinês: busca de cidade, atualização e exibição em Celsius funcionaram; a escala de qualidade do ar é o US AQI |
| Tema de fotos `nature-calm` | Fotos e legendas exibidas, depois o fundo padrão foi restaurado |

Os resultados de Home e reinício valem para o launcher **mais os dois auxiliares externos abaixo**, e não
apenas para a definição da preferência de Home do Android. Espera/despertar, boot a frio após desligar da
tomada e uso de longo prazo não foram testados. A verificação de Entradas cobriu o item e a lista, não a troca
efetiva de HDMI, o mapeamento das portas, CEC ou ARC. A verificação do tema não comprovou a rotação de fotos
por longos períodos.

## Observações do build local do proprietário

O launcher testado foi compilado a partir do código `v3.1.0` deste repositório com a propriedade Gradle
existente `launcherApplicationId` definida como `com.coocaa.cleanhome`. O nome da activity Java continuou
`com.gathin.tvhome.MainActivity`. Eles identificam o build testado pelo proprietário. Para um novo build
personalizado, mantenha o ID de aplicativo original ou escolha o seu próprio ID neutro, e não um prefixo de
fabricante como `com.coocaa.*`.

O proprietário também adicionou `HOME` ao intent filter `MAIN + LEANBACK_LAUNCHER` existente no manifesto
local, mantendo o filtro separado `HOME + DEFAULT`. O Início on Fire enviava ao alvo um intent com as duas
categorias, e esse filtro combinado correspondeu a esse caminho de abertura no Android 13. O mesmo arranjo já
tinha permitido ao auxiliar abrir o build do FreeTV do proprietário. Isto é uma observação sobre esses builds
locais, não uma receita de edição de manifesto para outras instalações.

Também foram usados uma string local de saudação matinal em chinês simplificado e recursos em chinês do
complemento de clima. Foram mudanças de texto, não uma correção comprovada de exibição ou de tomada da Home.

A renomeação do pacote e o filtro combinado não foram removidos separadamente e testados de novo com este
build do CleanYourTV, portanto nenhum dos dois está estabelecido como requisito para todo K3. Nenhum benefício
de usar um prefixo de fabricante foi estabelecido. O APK testado continuava sendo um app de usuário assinado
localmente, sem assinatura do fabricante nem privilégios de app de sistema.

## Confirmação da instalação

Uma instalação por ADB abre a caixa de confirmação da Coocaa na própria TV. Selecione **继续安装** (Continuar
instalando) antes que a contagem regressiva termine. Deixar a caixa expirar ou manter a recusa padrão
selecionada pode gerar `INSTALL_FAILED_USER_RESTRICTED`; esse resultado não é uma instalação bem-sucedida.

Depois da instalação, o proprietário abriu explicitamente o launcher local e confirmou uma área de trabalho
operável na TV física, e então selecionou esse build instalado como Início padrão do Android via ADB.

A tecla Início física e o caminho de boot deste firmware também usam lógica do fabricante. A configuração que
funcionou manteve o launcher original ativado e usou os auxiliares externos abaixo; um comando bem-sucedido ou
o nome de uma activity em foco, por si só, não verifica esses caminhos.

## Auxiliares de Home e boot usados nesta unidade

| Auxiliar | Configuração testada |
| :--- | :--- |
| [Home on Fire](https://github.com/toolicious/home-on-fire), 1.5.2 | Serviço de acessibilidade ativado; o alvo era o launcher local do proprietário listado acima; **Map custom buttons** ligado; o mapeamento Launcher corresponde ao `com.tianci.movieplatform` original |
| Outras chaves do Início on Fire | **Replace Amazon Home** desligado; o próprio **Launch on boot** desligado |
| [Launch on Boot](https://github.com/ITVlab/Launch-On-Boot), 1.4.0 | **Enabled** ligado; o alvo era o mesmo launcher local; **Live channels** e **Wakeup** desligados |
| Política de processos da Coocaa | Os dois auxiliares mantiveram a permissão de inicialização automática por app e as configurações de retenção em segundo plano já usadas com o FreeTV |

O Início on Fire observa a tela Início original e abre o launcher substituto. O Launch on Boot inicia o alvo depois do
boot. O botão **TEST** dele não foi a verificação de reinício: um reinício real da TV foi verificado
separadamente, sem abrir a tela Início manualmente depois.

O mapeamento do Início on Fire corresponde ao pacote `com.tianci.movieplatform` inteiro. Outras páginas de vídeo
do fabricante nesse pacote, portanto, também podem ser redirecionadas. A navegação comum com Voltar dentro de
um app mantém o comportamento daquele app; o auxiliar age quando a página original correspondente aparece.

### O volume continua mudando depois de um único toque

Em um acompanhamento posterior, um único toque em Volume + ou Volume - podia deixar o volume aumentando ou
diminuindo continuamente. O proprietário rastreou isso até o app auxiliar de Home/acessibilidade que observava
e redirecionava o launcher.

## Data em chinês e Entradas da Coocaa

A configuração local é `/sdcard/Android/data/<application-id>/files/config.json`, usando o ID do launcher
instalado. As configurações relevantes nesta unidade foram:

```json
{
  "locale": "zh-CN",
  "lunar_date": true,
  "lunar_utc_offset": 8,
  "coocaa_sources": true
}
```

Mescle essas chaves na configuração existente em vez de substituir as configurações pessoais de apps/layout.
`hidden_apps` apenas oculta ícones; ocultar os ícones dos auxiliares não pode desativá-los.

Neste firmware, a lista padrão do `TvInputManager` estava vazia. `coocaa_sources=true` expôs o suporte
existente a fontes do fabricante: o botão Entradas listou HDMI1, HDMI2, 视频 (AV) e 电视直播 (TV ao vivo).
Não foi necessário um complemento separado de entradas. A troca efetiva de fonte continua sem verificação.

## Observações opcionais de interface

- No layout padrão testado, um toque curto em Settings abria as configurações da TV; manter OK pressionado
  abria o menu do launcher, incluindo as configurações do launcher, os cartões de módulo, a edição do dock e a
  ordenação dos apps.
- Um cartão de módulo de clima era um atalho para o complemento, não um widget de clima ao vivo embutido na
  tela inicial. Ocultar o cartão não removia o ícone comum do app de clima.
- No estilo comum de dock, a porcentagem rotulada como transparência do dock controlava a opacidade do fundo
  longo do dock: 100% era opaco; 30% ficava cerca de 30% opaco. Ela não esmaecia os ícones dos apps nem a área
  de trabalho inteira.
- Com um ID de aplicativo personalizado, o envio de temas, o diretório de configuração e o ThemeProvider
  precisam usar o ID instalado (`content://<application-id>.theme/`). Preserve o idioma, a data lunar e
  `coocaa_sources` ao aplicar a configuração de um tema. O tema de fotos testado depois deixou de ser usado;
  temas de fotos não comprovam suporte a proteção de tela em vídeo.

Estas observações cobrem um firmware e um launcher `v3.1.0` adaptado localmente. Outras unidades K3/K3 Pro,
versões mais novas do launcher, espera/despertar, complementos Bluetooth e estabilidade por vários dias
precisam das próprias verificações.
