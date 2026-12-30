> Tradução para o português do Brasil de [docs/devices/tuvio-tm55ufbcv5.md](../../devices/tuvio-tm55ufbcv5.md). Em caso de divergência, prevalece a página em inglês.

# Tuvio TM55UFBCV5 (Changhong AI PONT, Google TV no Android 11): lido nas telas do Settings, um app desativado

Esta é uma nota observada pelo dono, **não uma lista de debloat testada** e não uma pasta `examples/`. Ela cobre uma
unidade de 55 polegadas com a Google TV Home original. Nada aqui foi lido pelo ADB: a TV está em uma casa diferente
da do computador, então todo fato abaixo vem de fotos das próprias telas do Settings da TV tiradas em 2026-11-07,
mais o relato do dono sobre o uso diário.

A outra pasta Tuvio, `examples/tuvio-td43ufbcv5`, é da mesma série `UFBCV5`, mas com firmware mais novo (Google TV 14,
`UKNV.260506.001`). Este aparelho roda a linha mais antiga com Android 11, então aquela lista não se aplica a ele como
está escrita. A lista mais próxima neste repositório é `examples/benq-e55-750` (Changhong AI PONT, Android 11,
`RTM8.240401.136`).

| Campo | Mostrado em Settings > System > About |
|---|---|
| Modelo | `AI PONT` |
| Android | `11`, patch de segurança de 1º de setembro de 2024 |
| Build | `RTM8.240401.221` |
| Kernel | `4.19.116`, compilado em 29 de setembro de 2024 |
| Versão de software | `V01.04023` |

## O que foi mudado

Settings > Apps > All apps lista uma entrada em "Disabled apps": **Prime Video**
(`com.amazon.amazonvideo.livingroom`), desativado no próprio Settings da TV. O dono usa a TV assim há
vários dias e relata que nada quebrou: a Google TV Home original, os apps da Yandex (Kinopoisk) e todo o resto
funcionam. Todo o restante do aparelho está intocado.

## Developer options

As Developer options têm **USB debugging** (Depuração USB), mas nenhuma entrada de Wireless debugging, o que bate
com o que `examples/benq-e55-750/debloat.txt` registra para a mesma linha de firmware. Aquela lista diz que só a
Depuração USB abre a porta 5555; nesta unidade a porta não foi verificada.

## Apps mostrados na lista do sistema, todos ainda ativados

Estes são os rótulos como o Settings em russo os mostra, para quem for escrever a lista deste aparelho. Só o
nome do pacote do Prime Video está confirmado acima; os outros precisam de `pm list packages` antes de entrar em uma
lista.

- Google: Google TV, Google Partner Setup, Google Play Games, Google Cast, a proteção de tela "Sleep mode"
  (`Спящий режим`, 42.5 MB), Android TV Remote Service.
- Changhong / Homwee: a loja (`Магазин`), MultiScreenShare, o serviço de atualização (`обновить сервис`),
  DynamicBacklight, LightSensorService, LED Service, SpeakerService, SyncKey, AutoPair.
- Yandex Market: um app de feedback (`Отзывы о Маркете`).
- Fábrica e teste: Factorymenu, Factory Key Service, TIF Test. Não abra estes, nem para olhar
  (veja a regra dos pacotes de fábrica em `PROMPT.md`).

## Não estabelecido

Os nomes do produto e da placa (`ro.product.name`, `ro.product.board`), a RAM, os nomes de pacotes por trás dos
rótulos acima, se a porta 5555 abre só com a Depuração USB nesta unidade e quais dos apps da Yandex vieram
pré-instalados. Uma lista de vários dias precisa de uma sessão ADB na casa onde está a TV.
