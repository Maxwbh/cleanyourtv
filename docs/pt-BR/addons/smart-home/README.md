> Tradução para o português do Brasil de [addons/smart-home/README.md](../../../../addons/smart-home/README.md). Em caso de divergência, prevalece a página em inglês.

# Smart Home

(Casa inteligente) Seu [Home Assistant](https://www.home-assistant.io) na TV: um resumo do clima e dos preços de
combustível no topo e, depois, cenas, luzes e interruptores, climatização, sensores de temperatura e umidade, portas
e janelas, e fechaduras, em seções que você usa com o controle. OK executa uma cena ou liga e desliga uma luz; ◀ ▶
regula o brilho de uma luz em 10 % ou muda um termostato em meio grau. É um complemento da comunidade, não feito pelo
projeto Home Assistant nem afiliado a ele. Para o launcher [Clean Your TV](../../../../README.pt-BR.md), ele declara um
[cartão de módulo](../../modules.md): depois que você responde **Mostrar cartão**, o bloco dele mostra
"Smart Home" com um brilho azul. Em qualquer outra tela inicial de Android TV, é um app comum.

![Smart Home em uma TV, com o cabeçalho de resumo](../../../../addons/smart-home/screenshot.jpg)

| Seção | Mostra | Com o controle |
|---|---|---|
| Resumo | temperatura e ícone da condição de `weather.*`; sensores cuja unidade é `€`, `EUR`, `€/L` ou `EUR/L` (Tankerkönig e similares) | Só exibição |
| Cenas | `scene.*` | OK executa |
| Luzes e interruptores | `light.*`, `switch.*`, `fan.*`, `input_boolean.*`, ligado ou desligado, com o brilho | OK alterna, ◀ ▶ regula o brilho de uma luz |
| Climatização | `climate.*`: temperatura do ambiente → temperatura definida | ◀ ▶ muda a temperatura definida |
| Sensores | `sensor.*` com classe de dispositivo temperatura ou umidade | Só exibição |
| Portas e janelas | `binary_sensor.*` com classe de dispositivo porta, janela, porta de garagem ou abertura | Só exibição |
| Fechaduras | `lock.*`, trancada ou destrancada | **Só exibição: um controle de TV nunca destranca uma porta** |

No máximo 80 entidades, ordenadas por nome dentro de cada seção; as indisponíveis ficam esmaecidas. Uma cena que nunca
foi executada aparece como `unknown` no Home Assistant e ainda pode ser executada. Os preços de combustível aparecem como o
Home Assistant os informa, com todas as casas decimais (1.689 €/L). O cabeçalho de resumo usa a
primeira entidade de clima disponível e até seis sensores de preço de combustível, a menos que você indique as entidades na configuração (abaixo).
Ele lê `GET /api/states` a cada 10 segundos enquanto a tela está aberta, e nada quando ela está fechada.

## Configuração

Você precisa do endereço do servidor (por exemplo, `http://192.168.1.50:8123`) e de um token de acesso de longa duração: no Home
Assistant, abra seu perfil, depois Security (Segurança), Long-lived access tokens (Tokens de acesso de longa duração), Create token (Criar token). Depois, escolha uma opção:

- abra o app e preencha **Home Assistant address** (Endereço do Home Assistant) e **Access token** (Token de acesso) com
  o teclado da TV (ou o do controle no celular), ou
- coloque os dois em um arquivo e envie-o de um computador, para que o token nunca seja digitado na TV nem apareça em uma linha de comando:

  ```bash
  echo '{"url": "http://192.168.1.50:8123", "token": "eyJ...", "glance": ["weather.home", "sensor.station_e10", "sensor.station_diesel"]}' > backup/smart-home.json
  TV_HOST=<tv ip> addons/smart-home/install.sh backup/smart-home.json
  ```

  `glance` é opcional: sem ele, o app escolhe a primeira entidade de clima e até seis sensores de preço de combustível em euros.
  `show`, `hide` e `hide_unavailable` também são opcionais, veja [Como escolher as linhas](#como-escolher-as-linhas).
  O app leva o arquivo para o próprio armazenamento e o apaga. Mantenha o arquivo fora do repositório (`backup/` é
  ignorada pelo git).

### Como escolher as linhas

Com muitas entidades, a lista fica longa. Três chaves opcionais no arquivo enviado escolhem o que ela mostra:

| Chave | O que faz |
|---|---|
| `show` | Só estes ids de entidade, nesta ordem dentro de cada seção. Vazia ou ausente: todas as entidades compatíveis. |
| `hide` | Deixa estes de fora: ids de entidade, ou um prefixo terminado em `*`, como `scene.office_*`. |
| `hide_unavailable` | `true` deixa de fora o que o Home Assistant informa como indisponível (e desconhecido, exceto cenas). |

```json
{"show": ["scene.living_room_bright", "light.floor_lamp", "climate.living_room"], "hide_unavailable": true}
```

Só mudam as chaves presentes no arquivo enviado, então um arquivo apenas com estas chaves mantém o endereço e o token. Uma lista vazia
desativa aquele filtro. As linhas são filtradas antes do limite de 80 linhas, e o cabeçalho de resumo não é filtrado.

Dica: para listar as entidades de um cômodo, abra Developer tools > Template (Ferramentas de desenvolvedor > Modelo) no Home Assistant e digite
`{{ area_entities('Living room') | join(', ') }}`; os ids que ele mostra vão direto para `show`.

## Permissões

| Permissão | Por quê |
|---|---|
| `INTERNET` | Seu servidor do Home Assistant, e nada mais: nenhuma telemetria, nenhuma verificação de atualizações, nenhum anúncio. |

`http://` simples é permitido para a rede de casa (`res/xml/network.xml`); use `https://` com um certificado de uma
autoridade pública (Nabu Casa, Let's Encrypt). O token fica no armazenamento do próprio app (os backups estão desativados) e é
enviado somente ao endereço que você informou, como `Authorization: Bearer`. O `ConfigProvider` recebe um arquivo enviado, e só
o shell do ADB pode usá-lo (ele exige `WRITE_SECURE_SETTINGS`, como o do Frigate Glance). Nenhum serviço em primeiro plano,
conta ou biblioteca.

## Compilar e instalar

JDK 17 e plataforma 34 do Android SDK com build-tools 34.0.0, como para o launcher:

```bash
TV_HOST=<tv ip> addons/smart-home/install.sh [config.json]
```

Para apenas compilar: `cd addons/smart-home && ./gradlew assembleRelease`; os testes de JVM rodam com
`./gradlew testReleaseUnitTest`.

Um novo `screenshot.jpg` de uma TV de verdade (16:9, menos de 300 KB, endereço e token desfocados) deve acompanhar qualquer mudança
visual no cabeçalho de resumo.

## Limitações

- Certificados **HTTPS autoassinados** são recusados. Use `http://` na rede de casa ou um certificado público.
- Nomes **`homeassistant.local`** só são resolvidos onde a rede da TV faz consultas de nomes por mDNS; use o endereço IP
  se ela não fizer.
- **Quais entidades** podem aparecer é fixo, por domínio e classe de dispositivo; dentro disso, `show` e `hide` escolhem as linhas
  e a lista do resumo pode ser indicada, tudo no `config.json`. Ainda não há um seletor na TV.

## Testado em

MOKA R8G (Android 14), em um app de tela inicial que implementa a especificação de cartão de módulo, com um servidor substituto na rede de casa respondendo nos formatos de resposta documentados do Home Assistant: a configuração enviada pelo `ConfigProvider`, a leitura dos estados, a execução de uma cena e a regulagem do brilho de uma luz (as requisições chegaram como a API REST as documenta). A captura de tela mostra o cabeçalho de resumo na Sony BRAVIA, com o endereço desfocado. Também experimentado em uma Sony BRAVIA (Android 9) com um Home Assistant de verdade: clima e um sensor de preço de combustível em euros no cabeçalho de resumo (com a unidade). Os testes de JVM cobrem a análise dos dados, as chamadas de serviço, os cabeçalhos das requisições com um substituto local e os erros.

## Mantenedor

[@maxhayim](https://github.com/maxhayim)
