> Tradução para o português do Brasil de [examples/indurama-google-tv-4k-ktc-hongkong/README.md](../../../../examples/indurama-google-tv-4k-ktc-hongkong/README.md). Em caso de divergência, prevalece a página em inglês.

# Indurama Google TV 4K (KTC `hongkong`, ISDB) — notas

Indurama Google TV 4K fabricada pela KTC, `KTC_INDURAMA_4K_ISDB_22GV1`, dispositivo `hongkong`, MediaTek
m7632, Google TV 14 (SDK 34), build UKNV.260610.001. Mesma placa de `../ktc-4k-smart-tv-hongkong/` (firmware de
Taiwan UKNV.260626.001); esta é a variante equatoriana ISDB-Tb.

## A lista

`debloat.txt` desativa **40 pacotes**. Aplicada por ADB de rede com as ferramentas do repositório, conferida
após reinício, nada reativado pelo firmware no boot. Netflix e Max estavam fora da lista de itens a manter do
dono: no aparelho testado eles estão desativados (comentados nesta lista compartilhada, para que cada dono
opte por isso) e, de qualquer forma, já tinham chegado aqui desativados de fábrica, assim como o YouTube
Music, que a lista envia.

Mantidos: os apps de streaming do dono (YouTube, Prime Video, Disney+, Spotify, DirecTV Go, TuneIn), o Google
Assistente (katniss), Chromecast, Miracast (`com.mediatek.androidbox`), Xuper/Magis TV
(`com.android.mgstv`) e Mercado Play (os pré-instalados da América Latina), o app Apple TV e
`flar2.homebutton` (escolha do dono), Live TV e o firmware do sintonizador ISDB.

## Launcher e Início

- `com.google.android.apps.tv.launcherx` é o launcher original; o launcher do CleanYourTV tirou a tela Início dele.
  `com.google.android.tungsten.setupwraith` responde à HOME à frente de um launcher instalado no Google TV
  (o `.RecoveryActivity` dele), então foi desativado na mesma passagem que o launcherx.
- O Wi-Fi ativo pertencia ao usuário, não ao assistente de configuração
  (`networkCreator=CREATOR_USER`), então desativar o setupwraith não apagou a rede e o ADB sobreviveu.
  Verifique o seu com `dumpsys wifi | grep -o 'cname=[^ ]*'` primeiro.
- Aplicada com `HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1 RESTORE_KEY_SERVICES=1`; a repetição automática do
  volume continuou intacta com os assistentes ligados.

## Teclas do controle (medidas neste aparelho)

`getevent` não é permitido para o usuário shell neste firmware, então os keycodes foram lidos com um `Log.d`
temporário nos serviços de teclas do launcher (`docs/TROUBLESHOOTING.md` cobre a alternativa):

| Botão | Keycode | Scancode | Mapeado para |
|---|---|---|---|
| Configurações (engrenagem) | 80 | 240 | `settings_key_keycodes` (o launcher original costumava atendê-lo) |
| Netflix | 265 | 423 | `app_keys` `265:com.android.mgstv` → abre o Xuper/Magis TV (pedido do dono) |

As pílulas Inputs, Wi-Fi e Settings na nova tela Início funcionam sem assistentes; os botões Input e de apps do
controle (YouTube, Prime Video, Disney+) continuaram funcionando por meio dos serviços de teclas.

## Atualizações de firmware

Uma atualização OTA vai reativar os pacotes listados e devolver a tela Início ao launcherx. Execute a lista de novo
com `tools/disable.sh` depois de reabrir o ADB, e
`tools/venv/bin/python -I tools/check.py examples/indurama-google-tv-4k-ktc-hongkong/debloat.txt`
mostra o que voltou.
