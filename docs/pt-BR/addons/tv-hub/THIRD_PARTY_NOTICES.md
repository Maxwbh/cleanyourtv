> Tradução para o português do Brasil de [addons/tv-hub/THIRD_PARTY_NOTICES.md](../../../../addons/tv-hub/THIRD_PARTY_NOTICES.md). Em caso de divergência, prevalece a página em inglês.

# Avisos de terceiros

O TV Hub tem licença MIT. O APK inclui estas bibliotecas, todas sob a
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0):

| Biblioteca | Versão | Copyright |
| :- | :- | :- |
| AndroidX Media3: exoplayer, exoplayer-hls, ui (e os módulos common, datasource, extractor, container e decoder deles) | 1.4.1 | The Android Open Source Project |
| AndroidX RecyclerView | 1.3.2 | The Android Open Source Project |
| AndroidX Core, Annotation, Collection, Lifecycle (trazidas pelas anteriores) | várias | The Android Open Source Project |
| Kotlin standard library | 2.0.21 | JetBrains s.r.o. and Kotlin contributors |
| kotlinx.coroutines | 1.8.1 | JetBrains s.r.o. and Kotlin contributors |

Dependências só de teste, não distribuídas: JUnit 4 (EPL 1.0), kXML 2 (estilo MIT), org.json (Public Domain / licença JSON).

O mesmo aviso vem no app em Settings > About and licences (`app/src/main/assets/licenses.txt`).

## O que não está incluído

- Nenhum código do [OpenTV](https://github.com/opentvproject/opentv) (GPL-3.0), do
  [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr) (AGPL-3.0) ou do
  [Kodi](https://github.com/xbmc/xbmc) (GPL-2.0-or-later). Eles foram lidos para entender como se comportam e
  o que publicam; o player, os parsers e o guia do TV Hub foram escritos de forma independente sobre o Media3.
  O TV Hub só se comunica com o Dispatcharr pelos endereços documentados `/output/m3u` e `/output/epg`,
  então a AGPL não alcança este app.
- Nenhuma playlist, canal, logotipo ou credencial. Os arquivos de demonstração em `fixtures/` são gerados por
  `tools/make_fixtures.py`: programação inventada, logotipos de cor sólida desenhados pelo script e um
  stream público de teste, Big Buck Bunny (c) Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- O banner e o ícone são desenhados por `tools/make_art.py`; o logotipo em texto foi composto em Outfit (SIL Open
  Font License 1.1). Nenhum arquivo de fonte vem no app.

Pluto TV, Tubi, Plex, Kodi, HDHomeRun, Dispatcharr, Fire TV e Google TV são marcas registradas de seus
donos, citadas apenas para descrever o que o TV Hub consegue abrir ou ler. O TV Hub não é afiliado a elas nem ao CleanYourTV.
