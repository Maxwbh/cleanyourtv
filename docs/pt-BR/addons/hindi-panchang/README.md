> Tradução para o português do Brasil de [addons/hindi-panchang/README.md](../../../../addons/hindi-panchang/README.md). Em caso de divergência, prevalece a página em inglês.

# Hindi Panchang (`हिंदी पंचांग · विक्रम संवत`)

Um complemento moderno, de tema sagrado, em cartão de módulo para Android TV, com o panchang lunar hindu e o calendário Vikram Samvat (`com.gathin.hindipanchang`).

![Hindi Panchang em uma TV](../../../../addons/hindi-panchang/screenshot.jpg)

## Recursos

1. **12 artes mensais sagradas em alta resolução (`SacredBackdropView`):**
   - Cada mês lunar hindu (de `चैत्र` a `फाल्गुन`) exibe um fundo 16:9 próprio, de festival e estação (como os ghats do Ganges em Varanasi iluminados por milhares de diyas em **Kartik**, picos nevados do Himalaia em **Shravana** e pipas em **Pausha**).
   - **`सुविचार` (Suvichar):** abre sobre um **manuscrito Bhojpatra / de folha de palmeira antiga** envelhecido, em tela cheia, com bordas de lótus pintadas à mão e detalhes em filigrana dourada.
2. **Esferas lunares 3D realistas (`LunarDayCellView`):**
   - As datas do calendário flutuam dentro de esferas lunares 3D peroladas que mostram texturas precisas dos mares da superfície lunar, a iluminação do limbo voltado para o Sol, uma coroa dourada brilhante em **Purnima** e um anel sutil em **Amavasya**.
   - Setas elegantes **`‹`** e **`›`** de navegação entre meses, para uma troca suave com o D-pad.
3. **Dock circular de vidro e ícones de ação:**
   - Três ícones circulares no dock abaixo do calendário: **`सुविचार`** (Pensamento do dia), **`पंचांग`** (Panchang completo: Tithi, Nakshatra, Yoga, Karana, Rahu Kaal) e **`व्रत/पर्व`** (Jejuns e festivais do mês).
   - Botões circulares mínimos com ícone (`✕` Fechar, `↻` Atualizar), que mantêm a interface limpa e sem excessos.
   - As janelas modais abrem como sobreposições de vidro fosco, com o foco do D-pad preso dentro do cartão ativo.
4. **Seleção de local offline:**
   - Seletor de cidades por categoria com 55 cidades indianas, 20 grandes cidades dos EUA e 9 polos internacionais (mais busca/filtro offline) e entrada manual de latitude, longitude e rótulo de cidade personalizado (usando o fuso horário do sistema da TV), para horários locais precisos de nascer do sol, pôr do sol e Tithi.
5. **Proteção de tela ambiente opcional:**
   - `DreamService` Leanback (`PanchangDream`) que faz deslizar a data hindu, o ano Vikram Samvat e citações sagradas durante a espera da TV.

## Configuração

Compile a partir desta pasta com o JDK 17 e o Android SDK 34:

```sh
cd addons/hindi-panchang && ./gradlew --no-daemon assembleRelease
```

Instale por ADB:

```sh
adb install -r app/build/outputs/apk/release/app-release.apk
```

Na tela inicial, aprove **Calendário hindu (Panchang)** quando o launcher perguntar sobre o cartão dele, ou ative-o em Configurações → Cartões de módulo.

## Permissões

Nenhuma é solicitada. Roda totalmente offline na TV, sem acesso à rede, serviços em segundo plano, análise de uso ou rastreamento do usuário. A proteção de tela opcional exige a restrição de vínculo `BIND_DREAM_SERVICE` do Android, que não é uma permissão concedida ao app.

## Artes e licença

As 12 artes mensais (`bg_month_0.jpg` a `bg_month_11.jpg`) e o pergaminho do manuscrito Suvichar (`bg_suvichar.jpg`) são feitos por IA: gerados para este complemento com o Google Imagen e publicados sob [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

## Testado em

Hisense 65U8G (Android TV 10), verificado com navegação completa pelo D-pad do controle em uma TV física.

## Mantenedor

[@anujmishra11](https://github.com/anujmishra11)
