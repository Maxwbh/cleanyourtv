> Tradução para o português do Brasil de [docs/devices/oppo-k9-55-oppocnm632.md](../../devices/oppo-k9-55-oppocnm632.md). Em caso de divergência, prevalece a página em inglês.

# OPPO K9 55 (OPPOCNM632): lista de nomes de pacote permitidos como Início na ColorOS TV

Testado em um OPPO K9 55 (`OPPOCNM632`), Android 9 / ColorOS TV. O id de build exibido não foi
registrado. O Início original é `com.heytap.tv.launcher/com.oneplus.tv.launcher2.HomeLauncher`.
As listas de pacotes desta unidade estão em
[`examples/oppo-k9-55-oppocnm632/debloat.txt`](../../../examples/oppo-k9-55-oppocnm632/debloat.txt)
e
[`examples/oppo-k9-55-oppocnm632/debloat-extra.txt`](../../../examples/oppo-k9-55-oppocnm632/debloat-extra.txt).

A lista de permissões foi descrita primeiro para um K9 65 (`OPPOCNM652`, ColorOS TV 2.4) na
[nota de aparelho do aerial-tv](https://github.com/pengchujin/aerial-tv/blob/main/docs/devices/oppo-coloros-tv.md).
As verificações abaixo são deste aparelho de 55". Como compilar um launcher (tela inicial) que a ColorOS
aceite iniciar, e o que não indicar como `STOCK_LAUNCHER`, está no item sobre a ColorOS em
`docs/TROUBLESHOOTING.md`.

## Os três ids de pacote permitidos

A ColorOS aceita a instalação de um HOME apenas para três nomes de pacote:

| Pacote | Papel neste aparelho |
|---|---|
| `com.heytap.tv.launcher` | Início original. Não compile por cima dele e não o desative |
| `com.oneplus.tv.launcher2` | A identidade que foi instalada e virou o Início aqui |
| `com.oppo.tv.launcher2` | Também permitido. Não é a identidade usada neste aparelho |

`pm path com.heytap.tv.launcher` já responde: esse nome é o launcher do sistema. Não compile por
cima dele. Pare se `pm path com.oneplus.tv.launcher2` (ou `com.oppo.tv.launcher2`, caso você precise usar
esse) já apontar para algum outro aplicativo.

A compilação padrão `com.gathin.tvhome` teve a instalação como HOME bloqueada neste aparelho. A mesma recusa
é citada na nota do K9 65 como
`INSTALL_FAILED_DUPLICATE_PERMISSION: App installation is banned, because of launcher categories`.

Não execute `launcher/build-and-install.sh` aqui. Ele sempre compila e instala `com.gathin.tvhome` e
depois aponta o Início para `com.gathin.tvhome/.MainActivity`. Indicar `com.heytap.tv.launcher` como
`STOCK_LAUNCHER` desativaria o Início original. Deixe esse pacote ativado.

## O que este aparelho confirmou

A instalação informou Success para versionName 3.0 / versionCode 9, assinada com o keystore de depuração.
O Início foi definido como `com.oneplus.tv.launcher2/com.gathin.tvhome.MainActivity`. `com.heytap.tv.launcher`
continuou ativado. O proprietário confirmou a tela inicial. O Android 9 é a API 28, acima do minSdk 26
do launcher.

A nota do K9 65 desativou a área de trabalho original e ele ainda assim iniciou. Era outro tamanho, outro
código de produto e outro launcher. Este aparelho não desativou `com.heytap.tv.launcher`, e esta
lista também não desativa. Uso por vários dias, inicialização a frio com o Início original desativado e
persistência após OTA não fizeram parte da verificação.

## Desfazer

```bash
PY=tools/venv/bin/python
"$PY" -I tools/tv.py 'cmd package set-home-activity --user 0 com.heytap.tv.launcher/com.oneplus.tv.launcher2.HomeLauncher'
"$PY" -I tools/tv.py 'pm uninstall com.oneplus.tv.launcher2'
```

O `pm uninstall` aqui remove apenas o launcher instalado por sideload. As listas de debloat desativam, e
o `tools/restore.sh` restaura esses pacotes. A atividade do Início original neste firmware é
`com.heytap.tv.launcher/com.oneplus.tv.launcher2.HomeLauncher`.
