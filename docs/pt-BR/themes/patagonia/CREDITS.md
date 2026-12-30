> Tradução para o português do Brasil de [themes/patagonia/CREDITS.md](../../../../themes/patagonia/CREDITS.md). Em caso de divergência, prevalece a página em inglês.

Os oito papéis de parede são fotos da Patagônia chilena do Wikimedia Commons, cada uma sob a própria licença (CC BY 2.0,
CC BY-SA 3.0 ou CC BY-SA 4.0), não sob a licença MIT do repositório. O `prepare_wallpapers.py` os recria a partir dos
originais listados nele (ele confere o SHA-256 de cada arquivo). Alterações feitas nas fotos: convertidas para sRGB
quando o original traz outro perfil de cor, recortadas em 16:9 (a caixa está no script), redimensionadas para 1920x1080,
escurecidas na direção da parte de baixo, no canto superior esquerdo e um pouco sob os botões do canto superior direito
para que a dock, o relógio e os botões continuem legíveis, e salvas de novo como JPEG sem o EXIF nem outros metadados do
original. As adaptações das imagens CC BY-SA continuam sob CC BY-SA. O `wallpapers/captions.txt` guarda o lugar e o
crédito de cada imagem; o tema deixa `wallpaper_captions` desligado, então nada é escrito embaixo dos botões.

- `01-paine-sunrise.jpg`: "Sunrise at the End of the Earth (15628242938).jpg", de Christopher Michel, CC BY 2.0
  https://commons.wikimedia.org/wiki/File:Sunrise_at_the_End_of_the_Earth_(15628242938).jpg
- `02-towers-at-sunrise.jpg`: "Torres del paine at sunrise.jpg", de Winky from Oxford, UK, CC BY 2.0
  https://commons.wikimedia.org/wiki/File:Torres_del_paine_at_sunrise.jpg
- `03-lake-pehoe.jpg`: "Amancer en Lago Pehoé.jpg", de Mpazmarzolo, CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Amancer_en_Lago_Peho%C3%A9.jpg
- `04-grey-glacier.jpg`: "Glaciar Grey tras desprendimiento en 2017.jpg", de Luchomunozm, CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Glaciar_Grey_tras_desprendimiento_en_2017.jpg
- `05-marble-chapel.jpg`: "Capilla de Marmol 2017.jpg", de Sissssou, CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Capilla_de_Marmol_2017.jpg
- `06-marble-cathedral.jpg`: "Catedral de Mármol en Lago General Carrera.jpg", de Nicolás Lara, CC BY-SA 3.0
  https://commons.wikimedia.org/wiki/File:Catedral_de_M%C3%A1rmol_en_Lago_General_Carrera.jpg
- `07-cerro-castillo.jpg`: "Cerro Castillo, Aysén..JPG", de Felipe.Alarcon, CC BY-SA 3.0
  https://commons.wikimedia.org/wiki/File:Cerro_Castillo,_Ays%C3%A9n..JPG
- `08-laguna-amarga.jpg`: "Amanecer en Laguna Amarga 1.jpg", de Mpazmarzolo, CC BY-SA 4.0
  https://commons.wikimedia.org/wiki/File:Amanecer_en_Laguna_Amarga_1.jpg
