> Tradução para o português do Brasil de [docs/devices/amazon-fire-tv-stick-aftt.md](../../devices/amazon-fire-tv-stick-aftt.md). Em caso de divergência, prevalece a página em inglês.

# Amazon Fire TV Stick AFTT (tank), Fire OS 5.2.9.5: o launcher não pode ser instalado e o shell recusa alterações de pacotes

Um relato do dono de um Fire TV Stick `AFTT` (`tank`), Fire OS 5.2.9.5, Android 5.1.1, a partir da
[#5121](https://github.com/Gathin23/cleanyourtv/issues/5121). **Isto não é uma lista de debloat.** As duas
metades do projeto não funcionam neste aparelho - o launcher de referência precisa do Android 8.0 e o shell ADB
não consegue desativar um pacote sem root - por isso, de propósito, não há entrada em `examples/`. Todos os fatos
abaixo são de quem relatou, da própria sessão dessa pessoa no stick; nada aqui foi executado ou medido com as
ferramentas deste repositório.

## Identidade do aparelho

| Campo | Valor relatado |
|---|---|
| Modelo / device | `AFTT` / `tank` (chamado no relato de Fire TV Stick, 2ª geração) |
| Fire OS | 5.2.9.5 |
| Android / API | 5.1.1 / 22 |
| RAM | 895 MB |
| Builds testados | `288.6.8.8_user_688805020`, `288.6.8.8_user_688806320` |

## Por que não há lista

**O launcher não pode ser instalado.** O `adb install` do APK de release responde
`Failure [INSTALL_FAILED_OLDER_SDK]`: o Android 5.1.1 (API 22) está abaixo do `minSdk` 26 do launcher, que é o
Android 8.0 ([`launcher/app/build.gradle`](../../../launcher/app/build.gradle)) - o resumo do relato diz
"Android 9", e o mínimo é 26, não 28.

**O `pm disable-user` é recusado pelo shell ADB.** Neste firmware ele retorna `SecurityException` a partir do
uid do shell, a mesma recusa que um Fire TV Box 2015 (`sloane`, Fire OS 5) encontrou na
[#577](https://github.com/Gathin23/cleanyourtv/issues/577), onde os outros comandos de pacotes também não
ajudaram. Esse caso é o item "Every way of disabling a package is refused" em
[Working on the TV](../TROUBLESHOOTING.md#trabalhando-na-tv), na página de solução de problemas. A execução de
quem relatou alterou pacotes depois de obter root, o que este projeto não usa nem documenta; sem um caminho pelo
shell sem root, nenhuma lista é publicada aqui.

**O `cmd` não existe no Android 5.1**, então `cmd package set-home-activity` não pode ser usado para definir um
novo launcher como Home. A outra nota sobre Fire OS 5.2.9.5 aqui, a do
[AFTM (montoya)](amazon-fire-tv-stick-aftm.md), registra o mesmo `cmd: not found`.

## Pacotes que a lista do Fire OS 7 tem e este build não

Essa pessoa adaptou a lista do Fire TV Stick Lite (Fire OS 7) para o Fire OS 5 e encontrou estes quatro ausentes
no stick, citados para que o próximo dono de Fire OS 5 não os entenda como divergência:

- `com.amazon.alexashopping`
- `com.amazon.imdb.tv.android.app`
- `com.amazon.kor.demo`
- `com.imdb.livingroom.firetv`

## O que a execução dessa pessoa mostrou

Os números dela, com root: 51 pacotes desativados, e o `MemAvailable` subindo de cerca de 138 MB para cerca de
232 MB no aparelho de 895 MB. Nenhum dos dois valores passou pelas ferramentas deste repositório, e nenhum foi
medido para esta nota.

## Launchers alternativos que essa pessoa testou

A tabela dela com dois launchers que instalou e usou neste aparelho. Ambos são outros projetos, nenhum foi
testado com as ferramentas deste repositório, e nenhum é recomendado aqui - o launcher de referência não pode
ser instalado de forma alguma na API 22.

| Launcher | Pacote | Versão | Origem |
|---|---|---|---|
| Leanback Launcher | `com.amazon.tv.leanbacklauncher` | v1.63 | [tsynik/LeanbackLauncher](https://github.com/tsynik/LeanbackLauncher) |
| Aura TV | `app.aura.home` | v8.0 | [cookedzera/aura-tv](https://github.com/cookedzera/aura-tv) |

## O que não foi verificado aqui

Nenhuma sessão ADB foi feita para esta nota: nenhum pacote foi desativado ou reativado por nós, nenhum reinício
foi conferido, e nenhuma lista para a API 22 foi testada. Uma futura entrada em `examples/` para um aparelho com
Fire OS 5 precisaria de um caminho pelo shell que hoje não existe; o trabalho útil que resta neste são as
próprias opções de privacidade da TV e o bloqueio por DNS, que é o que o item de solução de problemas acima diz
para o box `sloane`.
