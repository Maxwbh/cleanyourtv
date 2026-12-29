> Tradução para o português do Brasil de [docs/devices/tuvio-tq55ufgsv1.md](../../devices/tuvio-tq55ufgsv1.md). Em caso de divergência, prevalece a página em inglês.

# Tuvio TQ55UFGSV1 (Yandex TV, CVTE CV9632, Android 11): ADB atrás do menu de fábrica, um aparelho de 32 bits e o que o Início da Yandex mantém

Esta é uma nota com observações do dono, **não uma lista de debloat testada** nem uma pasta de `examples/`. Ela
cobre uma unidade de 55 polegadas em uso diário pela família desde meados de 2026. A outra pasta Tuvio daqui,
`examples/tuvio-td43ufbcv5`, é uma máquina diferente (Changhong AI PONT no Google TV 14); nenhum dos pacotes dela
se aplica a esta. A troca do Início deliberadamente não foi feita. Os fatos abaixo foram lidos da TV por ADB em
2026-10-25, salvo quando marcados como anteriores.

| Campo | Valor observado |
|---|---|
| Modelo Android / marca | `TQ55UFGSV1` / `TUVIO` |
| Android / API | `11` / `30`, patch de segurança `2021-03-05` |
| Build | `RP1A.200720.011`, compilado em 2026-05-25 |
| Fingerprint | `TUVIO/TQ55UFGSV1.HV550QUB-E1D/TQ55UFGSV1.HV550QUB-E1D:11/RP1A.200720.011/4179333235:user/release-keys` |
| Placa | `ro.product.board=m7332_eu` (MediaTek MT9632), chassi CVTE `CV9632xx` |
| ABIs de aplicativo | `armeabi-v7a,armeabi`: **somente 32 bits**, um APK `arm64-v8a` falha com `INSTALL_FAILED_NO_MATCHING_ABIS` |
| RAM / armazenamento | `MemTotal` cerca de 1,4 GB; `/data` cerca de 2,7 GB, 56 % usado |
| Rede | Ethernet; a TV sai totalmente da rede quando desligada (sem link, portanto sem wake-on-LAN) |

## Ligando o ADB

As Opções do desenvolvedor neste build do Yandex OS não têm a chave do ADB. O que funcionou foi o menu de serviço
da CVTE: mantenha **Menu** pressionado por cerca de um segundo, aperte **Esquerda, Cima, Esquerda, Cima**, depois
**Voltar** e, no menu azul-acinzentado, ligue **ADB / USB debugging**. A porta 5555 abriu e "Allow USB
debugging?" apareceu na tela. Não mexa nas entradas de painel e de retroiluminação desse menu. A TV não tem modo
de dispositivo USB, então ADB por USB não é uma opção. Depois de um ciclo de energia, a porta voltou sozinha nas
ocasiões verificadas; se não voltar, repita os passos do menu.

Não abra `mediatek.factorymenu.ui` nem `com.ctv.autotest.helper` pelo shell, nem mesmo para olhar (veja a regra
sobre pacotes de fábrica no `PROMPT.md`).

## O que foi alterado e até onde confiar nisso

| Mudança | Estado |
|---|---|
| `com.yandex.android.advid`, `com.yandex.tv.bugreportsender`, `com.yandex.tv.daydream` e `com.yandex.launcher.updaterapp` removidos com `pm uninstall --user 0` (setembro de 2026) | Funcionando desde então. Podem ser trazidos de volta com `cmd package install-existing <pkg>`. Listados aqui apenas para informação: as listas deste repositório desativam e nunca desinstalam, e estes quatro não foram testados de novo com `pm disable-user`. |
| `com.cultraview.screensaver` desativado com `pm disable-user --user 0` (2026-10-25) | Apenas uma sessão. O Início e o reprodutor de vídeo continuaram funcionando; este não é um resultado de vários dias. |
| `pm trim-caches` | Liberou cerca de 1 GB de cache em `/data` uma vez. |

Todo o resto está intocado, inclusive o Início da Yandex.

## O Início da Yandex fica

O `com.yandex.tv.home` é o único Início com janela; o `FallbackHome` do framework em `com.android.tv.settings` é o
outro candidato. A busca por voz no controle (Alice) e o feed infantil estão embutidos nesse launcher (tela
inicial) e nos seus serviços (`com.yandex.tv.services*`, `com.yandex.io.sdk`), então um launcher de terceiros perde
os dois. O preço é que as fileiras patrocinadas do Início permanecem. Nada aqui as remove.

Pacotes que parecem candidatos, mas foram mantidos, com o motivo: `com.yandex.tv.home` e
`com.yandex.tv.services`, `.platform`, `.privileged` (launcher, Alice, serviços da plataforma; os processos
`AppMetrica` que rodam dentro deles não podem ser separados), `com.yandex.devices.appstore` (a única loja de
aplicativos), `com.yandex.tv.live`, `com.yandex.tv.input.efir` e `com.mediatek.wwtv.tvcenter` (TV aberta e a
entrada de antena), `com.yandex.tv.webplayer`, `.videoplayer`, `.ytplayer` (os reprodutores; o reprodutor do
YouTube é um build leve do Cobalt e não era a causa da reprodução lenta), `com.yandex.tv.music`,
`ru.yandex.androidkeyboard.tv`, `com.mediatek.tv.service`, `com.mediatek.tvinput`.

## Por que as fileiras de anúncios não podem ser cortadas na rede

Verificado pelo roteador: as conexões da TV não passam pelo proxy do roteador. Ela tem um endereço IPv6 global e
os próprios resolvedores (`77.88.8.8` e `8.8.8.8` por DHCP, DNS privado em automático), e os sockets abertos são em
sua maioria das faixas IPv6 da própria Yandex (`2a02:6b8::/32`). O conteúdo do feed, a Alice e os anúncios vêm dos
mesmos servidores, então não há um host que separe "anúncio" de "conteúdo"; um bloqueio de domínio ou não faz nada
ou quebra as fileiras e a busca por voz.

## Outras coisas que vale saber

- **O armazenamento adotado não funciona.** O kernel (4.19.116) não tem o alvo `default-key` do device-mapper,
  então `sm partition disk:X private` cria um volume `unmountable` (`failed to setup metadata encryption`). Uma
  unidade USB funciona apenas como armazenamento de mídia portátil, não para aplicativos.
- Aplicativos de um build "TV" de um pacote de APKs são instalados com `adb install-multiple` quando precisam de
  APKs divididos; escolha o split de configuração `armeabi_v7a`, o split de densidade `xhdpi` (tela de 320 dpi) e
  os splits de idioma.
- Não há Play Store nem Play Services neste aparelho, então compras dentro do aplicativo e placares não funcionam
  nos jogos, mas os jogos em si abrem.
- O `screencap` imprime uma linha curta `Init wrapper...` antes do PNG; corte tudo antes da assinatura `\x89PNG`,
  ou o arquivo não é reconhecido.
- O controle remoto IR funciona com o Início original; nenhum dos assistentes de teclas foi ativado.

## Não estabelecido

Se outras unidades `TQ55UFGSV1` ou outros aparelhos Tuvio no chassi CVTE CV9632 vêm com o mesmo firmware, se a
sequência de teclas do menu de serviço é a mesma neles, e se os quatro pacotes da Yandex acima podem ser
desativados em vez de removidos. Uma lista de vários dias precisa de um segundo dono ou de um uso mais longo.
