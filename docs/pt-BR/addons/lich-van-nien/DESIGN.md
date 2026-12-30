> Tradução para o português do Brasil de [addons/lich-van-nien/DESIGN.md](../../../../addons/lich-van-nien/DESIGN.md). Em caso de divergência, prevalece a página em inglês.

# Complemento Lịch Vạn Niên: projeto

Situação: implementado (03/11/2026); o resumo voltado ao usuário está no README.md.

## Intenção

O dono quer olhar de relance para a tela inicial, da cama, e saber se hoje é um dia bom (hoàng đạo) ou um
ruim (hắc đạo) e quais horas são boas, sem pressionar nada. Pressionar OK no bloco abre
uma tela cheia tranquila com a data lunar, o can chi do dia/mês/ano, as 12 horas duplas com as boas
marcadas e o que combina com o dia ou deve ser evitado nele.

Sucesso: o bloco sempre mostra o veredito de hoje e as horas boas em vietnamita com diacríticos, muda
sozinho depois da meia-noite no horário do Vietnã, os números batem com os lịch vạn niên vietnamitas publicados, e a
tela é legível da cama e controlada só pelo direcional.

## Objetivos

- Bloco da tela inicial: o "Hoàng đạo" / "Hắc đạo" de hoje mais as seis horas duplas boas, visíveis sem foco.
- Tela de detalhes (layout aprovado: "Bản phác 3", veja a parte visual abaixo).
- Totalmente offline, UTC+7, sem permissão INTERNET, sem serviço em segundo plano.
- Testes unitários para can chi, dia hoàng đạo, giờ hoàng đạo e trực, conferidos com dias publicados.

## Fora do escopo

- Nenhuma mudança em `launcher/`, `config.xml`, `work/theme-*`; nada de `tools/theme.sh`; nada de reinstalar ou
  forçar a parada de `com.gathin.tvhome`. A posição do bloco na tela inicial cabe à sessão do tema.
- Nenhum serviço de acessibilidade (neste firmware, um que filtra teclas quebra o volume contínuo ao manter pressionado).
- Sem proteção de tela, sem notificações, sem tela de configurações, sem outros idiomas (interface só em vietnamita).
- Sem 28 sao (nhị thập bát tú), sem tuổi xung/hợp, sem horóscopo pessoal.
- Upstream: uma pasta em `addons/`, uma linha em `addons/README.md`; nenhuma mudança em `launcher/`.

## O que não pode acontecer

- Vereditos errados. Um dia mostrado como hoàng đạo que os calendários publicados chamam de hắc đạo é uma falha, mesmo
  que todo o resto funcione.
- Um bloco desatualizado (o veredito de ontem) depois que o dono acorda.
- Qualquer coisa que desperte a TV, rode continuamente ou gaste RAM enquanto não está na tela (a TV tem 1.8 GB).
- Interface carregada, com cara de barata. O dono rejeitou os dois primeiros esboços por serem feios; o visual aprovado
  é contido.

## Restrições (do contrato do launcher, verificadas no código-fonte)

- Regras do cartão (`docs/specs/card.md`): um cartão por pacote; rótulo de 1–24 e legenda de ≤32 caracteres, apenas de
  `A-Z a-z 0-9 space . & + ' -` (sem diacríticos, sem dois-pontos). Mudar o rótulo faz o launcher perguntar de novo ao
  dono, então o rótulo é fixo: **`Lich Van Nien`**. A decisão é indexada por pacote + assinante + rótulo normalizado,
  não por componente, então trocar qual alias carrega o cartão não gera nova pergunta.
- O cartão precisa ficar em uma activity exportada e ativada, com `MAIN` + `LEANBACK_LAUNCHER`; um
  `activity-alias` serve (a consulta ao gerenciador de pacotes o devolve como uma activity).
- A legenda só aparece enquanto o bloco está em foco e é cortada em ~26 caracteres junto com o rótulo, então a
  informação fica no **banner**. O launcher carrega o banner por activity
  (`AppAdapter.loadBanner`: `ri.activityInfo.banner`, senão o banner do aplicativo), então cada alias pode
  ter o próprio banner.
- O launcher escuta `PACKAGE_CHANGED` e reconstrói os blocos; ativar/desativar um alias com
  `PackageManager.setComponentEnabledSetting(..., DONT_KILL_APP)` o envia. A verificar na TV.
- Projeto Gradle próprio, como `addons/jewish-calendar`: minSdk 26, target/compile 34, Java 17,
  AGP 8.5.2, JAVA_HOME openjdk@17.
  Copie `gradlew`, `gradlew.bat`, `gradle/`, `.gitignore` de `addons/jewish-calendar`.

## Como o bloco muda a cada dia

- 12 entradas `activity-alias`, todas apontando para `CalendarActivity`, cada uma com os dois filtros de intent
  (`LEANBACK_LAUNCHER`, `com.gathin.tvhome.category.DOCK_CARD`), o `meta-data` do cartão e o próprio
  `android:banner`. Variante = (dia bom/ruim) × (conjunto de horas). Giờ hoàng đạo depende só do chi do dia,
  e pares de chi separados por seis posições compartilham um conjunto, então há 6 conjuntos de horas:
  - Tý/Ngọ: Tý Sửu Mão Ngọ Thân Dậu
  - Sửu/Mùi: Dần Mão Tỵ Thân Tuất Hợi
  - Dần/Thân: Tý Sửu Thìn Tỵ Mùi Tuất
  - Mão/Dậu: Tý Dần Mão Ngọ Mùi Dậu
  - Thìn/Tuất: Dần Thìn Tỵ Thân Dậu Hợi
  - Tỵ/Hợi: Sửu Thìn Ngọ Mùi Tuất Hợi
- Exatamente um alias ativado por vez (estado em tempo de execução). A `CalendarActivity` em si não tem filtro de
  launcher (só os aliases), então nunca há um segundo bloco. **Todos os 12 aliases são declarados `enabled="true"` no
  manifesto** e o app desativa 11 em tempo de execução. Motivo (verificação de quem construiu): `Cards.java:293` rejeita
  um cartão cujo `ActivityInfo.enabled` seja falso, e esse campo pode trazer o valor do manifesto em vez do estado em
  tempo de execução; declarar todos como true faz a verificação passar em qualquer dos casos, enquanto a consulta ao
  gerenciador de pacotes (flags 0) continua ignorando os aliases desativados em tempo de execução. Custo: logo após a
  instalação, antes da primeira execução, todos os 12 correspondem; o launcher elimina blocos duplicados por pacote +
  rótulo e lê só o primeiro cartão, então, no pior caso, aparece o banner do primeiro da lista até o app rodar uma vez.
  A etapa de instalação abre o app uma vez com `am start` para que os receivers e o alarme sejam armados (um app nunca
  iniciado fica no estado parado).
- Limitação conhecida (verificação de quem construiu): o launcher indexa por componente a ordem salva dos blocos, a
  posição na dock e o retorno do foco (`Order.compare`, chamado em `AppAdapter.java:321`; a posição salva que ele lê é a
  chave `component.flattenToShortString()` em `:605`). O alias muda todo dia, então uma posição definida com
  "Di chuyển" não se mantém; o bloco depende da posição padrão do launcher (cartões logo depois dos
  apps da dock). Se `uniform_tiles` fosse ativado algum dia, os banners não apareceriam; o tema atual não o define.
- Ordem das operações na troca: ative primeiro o novo alias, depois desative o antigo, para que o
  pacote nunca fique com zero entradas no launcher (o que removeria o bloco por um instante ou o faria perder o lugar).
- Quando roda (`DayUpdater`, idempotente; calcula o dia de hoje em UTC+7 e ativa o alias correspondente):
  1. um `BroadcastReceiver` para `BOOT_COMPLETED`, `TIME_SET`, `TIMEZONE_CHANGED`, `DATE_CHANGED`,
     `MY_PACKAGE_REPLACED`;
  2. um `AlarmManager.set(RTC, nextMidnightUtc7 + 1 min)` (inexato, sem permissão de alarme exato, não
     desperta a TV) rearmado a cada execução;
  3. `CalendarActivity.onResume`.
  Alguns minutos de atraso depois da meia-noite são aceitáveis; o dono olha de manhã.
- Legenda por alias (opcional, ASCII): `Hoang dao` / `Hac dao`. Precisa de 2 arquivos XML de cartão.

## Regras do calendário

Todas as datas são datas civis em UTC+7. O dia (com seu can chi, veredito e trực) muda à meia-noite, como nos
calendários vietnamitas impressos; veja "Deixado para quem construir" sobre como 23:00–24:00 é desenhado. Data lunar e
meses intercalares vêm do algoritmo do launcher (Hồ Ngọc Đức), copiado para o complemento, não vinculado
(`launcher/.../Lunar.java`, MIT, mesmo repositório).

- **Can chi do dia**: baseado no JDN. can = (JDN + 9) mod 10, chi = (JDN + 1) mod 12 (Giáp=0, Tý=0).
  Conferência: 03/11/2026 → Tân Tỵ.
- **Can chi do ano lunar**: can = (Y + 6) mod 10, chi = (Y + 8) mod 12. 2026 → Bính Ngọ.
- **Can chi do mês lunar**: chi = (mês + 1) mod 12 (mês 1 = Dần); can = (Y·12 + mês + 3) mod 10.
  Mês intercalar: o mesmo can chi do mês que ele repete. 9/2026 → Mậu Tuất.
- **Dia hoàng đạo / hắc đạo**: 12 estrelas na ordem Thanh Long, Minh Đường, Thiên Hình, Chu Tước,
  Kim Quỹ, Kim Đường (Bảo Quang), Bạch Hổ, Ngọc Đường, Thiên Lao, Huyền Vũ, Tư Mệnh, Câu Trận; as
  boas são Thanh Long, Minh Đường, Kim Quỹ, Kim Đường, Ngọc Đường, Tư Mệnh. Índice da estrela =
  (dayChi − start) mod 12, em que Thanh Long começa em Tý para os meses lunares 1 e 7, Dần para 2/8, Thìn para 3/9,
  Ngọ para 4/10, Thân para 5/11, Tuất para 6/12. Indexado pelo **número do mês lunar** (o mês intercalar usa o próprio
  número), que é o que a maioria dos calendários vietnamitas online faz. Decisão minha. Fonte de verdade para os testes:
  dois sites vietnamitas publicados de lịch vạn niên; onde eles discordam sobre uma data, essa data é retirada
  dos testes e anotada, e a regra segue a maioria das datas conferidas.
  Conferência: 03/11/2026, mês 9, Tỵ → Minh Đường → hoàng đạo.
- **Giờ hoàng đạo**: o mesmo ciclo de 12 estrelas ao longo das 12 horas, com Thanh Long começando em Thân para os dias
  Tý/Ngọ, Tuất para Sửu/Mùi, Tý para Dần/Thân, Dần para Mão/Dậu, Thìn para Thìn/Tuất, Ngọ para Tỵ/Hợi. Resulta
  nos seis conjuntos acima.
- **12 trực** (para nên/kiêng): Kiến, Trừ, Mãn, Bình, Định, Chấp, Phá, Nguy, Thành, Thu, Khai, Bế.
  índice = (dayChi − solarMonthChi) mod 12, em que o mês solar segue os 12 tiết (Lập Xuân 315° inicia
  Dần, Kinh Trập 345° Mão, Thanh Minh 15° Thìn, … Tiểu Hàn 285° Sửu). O tiết é o que está em vigor no
  início do dia civil em UTC+7 (longitude do Sol às 00:00 locais; a fórmula de baixa precisão de Meeus basta).
  Isso faz o trực se repetir no dia em que um tiết começa, como dizem os livros.
- **Nên / kiêng**: uma tabela fixa por trực, com frases curtas em vietnamita (3–5 "nên", 2–4 "kiêng"), escritas
  como um resumo das descrições usuais dos trực, não citadas de um livro. A tela não diz nada mais
  categórico do que "theo trực".

## Tela de detalhes (visual aprovado: "Bản phác 3")

O esboço era uma página de rascunho desenhada fora do repositório e não é guardado aqui; [`screenshot.jpg`](../../../../addons/lich-van-nien/screenshot.jpg)
nesta pasta é essa tela na TV testada, e os itens abaixo são o que a construção segue.

- Fundo: escuro, suave (no visual aprovado, foto desfocada escurecida a ~35 % com uma vinheta). O complemento
  não consegue ler o papel de parede do launcher; ele inclui **um** fundo próprio (um gradiente escuro
  ou um JPEG pequeno e desfocado de < 150 KB de uma foto de natureza cujos direitos o dono tenha, por exemplo de
  `work/theme-nature-calm/wallpapers`, se o CREDITS dele permitir; caso contrário, gradiente).
- Tipografia: serifada (`serif` do Android = Noto Serif, tem vietnamita) para as palavras e os números do calendário;
  sem serifa leve (`sans-serif-light`) em maiúsculas espaçadas para legendas pequenas, como o cabeçalho do launcher. Uma
  cor de destaque, dourado discreto `#E8C77D`; vermelho discreto `#D99A8A` só para "Kiêng".
- Coluna esquerda: legenda "THỨ BA · 3 THÁNG 11 · 2026"; dia lunar enorme "25" com "tháng Chín" e legenda
  "ÂM LỊCH · `<moon phase word>`"; fio dourado fino; "Ngày Hoàng đạo" (dourado) ou "Ngày Hắc đạo" (prateado)
  com "sao `<star>` chiếu"; três colunas Ngày / Tháng / Năm com o can chi.
- Direita: um anel de 12 segmentos como o mostrador de um relógio, Tý no topo, cada segmento rotulado com o chi e a
  hora de início por fora; horas boas preenchidas em dourado, as outras esmaecidas; um ponto na hora atual; texto central
  "BÂY GIỜ / giờ `<chi>` / giờ tốt|giờ xấu · đến `<h>`:00". Desenhado com uma `View` própria em `Canvas`.
- Animais do zodíaco (pedido do dono, 03/11/2026): cada segmento do anel mostra um animal fofo de desenho animado acima
  do nome do chi, no conjunto vietnamita 🐭 Tý, 🐃 Sửu, 🐯 Dần, 🐱 Mão, 🐲 Thìn, 🐍 Tỵ, 🐴 Ngọ, 🐐 Mùi, 🐵 Thân,
  🐔 Dậu, 🐶 Tuất, 🐷 Hợi; o animal da hora atual é desenhado grande no centro do anel. A arte é a
  própria fonte Noto Color Emoji da TV (`/system/fonts/NotoColorEmoji.ttf`, presente nesta TV), desenhada com
  `Canvas.drawText`, então nada é incluído no pacote. Os animais das horas ruins são desenhados com alfa reduzido.
- Linha inferior: "Nên …" e "Kiêng …" do trực, com "trực `<name>`"; à direita, a dica
  "◀ ▶ đổi ngày · OK về hôm nay".
- Teclas: Esquerda/Direita = dia anterior/seguinte (o anel então não tem o ponto "bây giờ" e o centro mostra a data);
  OK/Centro = volta para hoje; Voltar = sair. Cima/Baixo não fazem nada. Sem widgets focáveis, a activity trata as teclas.
- Tamanhos para ver a 3 m em uma superfície de 1920×1080: menor texto ≥ 24 px, dia lunar ~280 px, veredito ~100 px.
  Rótulos das horas no anel ≥ 30 px. Atualize o ponto da hora atual a cada minuto enquanto visível (Handler, para em
  onPause).
- Palavra da fase da lua a partir do dia lunar: 1 Sóc, 2–7 trăng non, 8 thượng huyền, 9–14 trăng khuyết, 15 rằm/vọng,
  16–22 trăng khuyết, 23 hạ huyền, 24–30 trăng tàn (mapeamento simples, decisão minha).

## Banners (as 12 imagens do bloco)

- Visual aprovado: gradiente escuro quente (bom) ou cinza frio (ruim); legenda pequena e espaçada "HÔM NAY";
  "Hoàng đạo" grande e serifado em dourado `#ECD08E` ou "Hắc đạo" em prateado `#C2C7D2`; fio fino; as seis horas
  boas "Sửu · Thìn · Ngọ · Mùi · Tuất · Hợi" em uma linha abaixo. Sem data e sem lua no bloco
  (os banners são fixos por variante).
- Gerados como PNGs (640×360, `res/drawable-nodpi/banner_<good|bad>_<0..5>.png`) por um pequeno script na
  pasta do complemento (`tools/make_banners.py`, Pillow, uma fonte serifada/sem serifa com suporte a vietnamita do macOS
  ou a Noto Serif do Google Fonts). Os arquivos gerados são versionados na pasta do complemento para que a compilação do
  Gradle não precise de Python.
- Ícone do app: um drawable simples (segmento de anel dourado sobre fundo escuro) para a página de informações do app /
  biblioteca.

## Pacote e arquivos

- Pacote `com.tungpv.lichvannien` (decisão minha), rótulo do app "Lịch Vạn Niên" (o rótulo do app pode ter diacríticos;
  só o rótulo do cartão é ASCII).
- `addons/lich-van-nien/`: `settings.gradle`, `build.gradle`, `gradle.properties`, `gradlew*`, `gradle/`,
  `.gitignore`, `local.properties`, `app/` (manifesto, `CalendarActivity`, `RingView`, `DayUpdater`,
  `DayReceiver`, `VnCalendar` (Java puro, sem imports do Android, contém todas as regras), cópia de `Lunar`, res),
  `README.md` com uma seção de permissões (apenas `RECEIVE_BOOT_COMPLETED`), `DESIGN.md`.
- Build de release assinada com a chave de debug, como os vizinhos.

## Testes (JUnit, `VnCalendarTest`)

Os valores esperados precisam vir de um lịch vạn niên vietnamita publicado (por exemplo, os sites lichvannien / xemngay,
ou um lịch bloc impresso), registrado no teste com a fonte e a data da conferência. Pelo menos 6 datas espalhadas
por 2025–2027, incluindo: hoje, 03/11/2026 (Tân Tỵ, Mậu Tuất, Bính Ngọ, Minh Đường hoàng đạo, giờ Sửu
Thìn Ngọ Mùi Tuất Hợi), um dia de Tết, um dia em um mês intercalar (06/2025), um dia em que um tiết começa (o trực se
repete). Mais testes estruturais exaustivos: todo dia de 2026 corresponde a exatamente um dos 12 aliases; exatamente seis
horas boas por dia; o can chi do dia avança um a cada dia.

## Verificação na TV

Compile com `./gradlew --no-daemon testReleaseUnitTest assembleRelease`, `adb -s <tv ip>:5555 install -r`,
pressione Home, responda "Show card" (Mostrar cartão) (ou Configurações, manter OK pressionado → Cartões de módulo →
Visível), capture a tela em `shots/lvn-home.png` e a tela de detalhes em `shots/lvn-detail.png` e envie as duas ao dono.
Simule a troca da meia-noite transmitindo a ação do receiver via adb (componente explícito) e confirme que o bloco
muda sem reinstalar. Verifique se há rejeições em `adb logcat -s TvHomeCards`. Acrescente uma seção curta no
final de `work/README.md`.

## Deixado para quem construir

- A redação exata das 12 listas nên/kiêng (mantenha-as curtas, simples, sem superstição além das tabelas de trực).
- Se giờ Tý 23:00–24:00 conta no anel da data atual (padrão: o anel mostra as horas da data
  civil; 23–24 pertence ao segmento Tý da mesma data).
- Ajuste fino da tipografia, do espaçamento e das cores do gradiente, dentro do visual aprovado.
- Se o fundo é um gradiente ou uma foto incluída (prefira o gradiente se os direitos da foto não estiverem claros).
