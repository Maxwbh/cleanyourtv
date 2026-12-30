> Tradução para o português do Brasil de [examples/tivo-stream-4k/README.md](../../../../examples/tivo-stream-4k/README.md). Em caso de divergência, prevalece a página em inglês.

# TiVo Stream 4K

SEI Robotics `IPA1104HDW` (SKU `RA2400`, dispositivo `SEI400TV`), Amlogic S905Y2, 2 GB de RAM, Android TV 12, build `SC.1272`,
patch de segurança 2025-07-05, middleware NES. Testado em uma unidade real em 2026-10-22.

## Por que o `tools/disable.sh` não funciona aqui

O firmware responde a todo `pm disable-user`, `pm disable`, `pm disable <component>` e `pm hide` com uma recusa
("This command is illegal!", ou "Shell cannot change component state"), e recusa `pm uninstall --user 0` para os
apps essenciais dele. O que funciona, por pacote: `pm suspend --user 0`, `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore` e
`am force-stop`, e tudo isso sobrevive a um reinício. Um pacote suspenso ainda recebe os broadcasts de boot e os
vínculos dele, então alguns processos voltam após todo boot e precisam de outro `am force-stop`.

## Aplicar

```bash
export TV_HOST=192.168.1.50
L=examples/tivo-stream-4k/debloat.txt
tools/venv/bin/python -I tools/recovery.py --save "$L"   # record the box first, like tools/disable.sh
grep -vE '^\s*(#|$)' "$L" | awk '{print $1}' | while read -r p; do
  echo "pm suspend --user 0 $p"
  echo "cmd appops set $p RUN_ANY_IN_BACKGROUND ignore"
  echo "am force-stop $p"
done | tools/venv/bin/python -I tools/tv.py --batch
```

O último grupo (o launcher original) está comentado na lista: descomente-o somente depois que outro launcher responder à tecla Início, veja abaixo.

## Desfazer

```bash
L=examples/tivo-stream-4k/debloat.txt
grep -vE '^\s*(#|$)' "$L" | awk '{print $1}' | while read -r p; do
  echo "pm unsuspend --user 0 $p"
  echo "cmd appops reset --user 0 $p"
done | tools/venv/bin/python -I tools/tv.py --batch
```

## O launcher

O launcher original declara HOME com prioridade 2: `set-home-activity` responde `Success` e não muda nada.
`com.nes.coreservice` (`EvoBlackListAppsFun`) desinstala, a cada boot, todo app que não seja do sistema e que declare
`android.intent.category.HOME`, além de uma lista fixa de 53 pacotes (launchers alternativos, Downloader, Magisk,
variantes de IPTV) vinda de `array/evo_black_list_to_uninstall_pkgs` no `resources.arsc` dele.

O que funcionou nesta unidade, em vários reinícios com o `coreservice` rodando: remover a categoria HOME do
intent filter da `MainActivity` deste launcher (ele continua listado como launcher Leanback) e abri-lo por
componente a partir de um pequeno serviço de acessibilidade na tecla Home. O launcher original não pode ser
suspenso enquanto detém a função HOME: primeiro mova-a com
`cmd package set-home-activity --user 0 com.android.tv.settings/.system.FallbackHome`.

O botão Assistant do controle é tratado pelo Android antes do filtro de teclas de acessibilidade, então `app_keys`
não consegue capturá-lo.

Botões do controle (`0471:1207`): TiVo `DVR` (173), Guide `GUIDE` (172), Live keycode `5124`, Skip `MEDIA_SKIP_FORWARD` (272). Eles não
fazem nada no firmware original depois que `com.nes.tvglobalkeyhandler` é removido; mapeie-os com `app_keys` e
`settings_key_keycodes` em um tema, com `HOME_KEY_SERVICE=1`. `theme/config.json` só contém a dock.

Um relato mais completo, os patches e as medições: https://github.com/lucaswotta/tivo-stream-4k-debloat
