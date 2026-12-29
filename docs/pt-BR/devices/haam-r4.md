> Tradução para o português do Brasil de [docs/devices/haam-r4.md](../../devices/haam-r4.md). Em caso de divergência, prevalece a página em inglês.

# HAAM HM4K75S11TND: selecionando o sintonizador de satélite

Verificado em um HM4K75S11TND de varejo cujo modelo Android é `R4`, Android 11 / API 30,
Realtek `rtd2851m`, software `V8-T851MGL-0001103`, fingerprint
`HAAM/HAAM/R4:11/RTT7.221026.001/3172:user/release-keys`.
Estas são observações sobre o roteamento do launcher, não uma lista de debloat nem uma afirmação de
compatibilidade de firmware.

![Menu Inputs no HAAM R4 testado](../../devices/haam-r4-inputs.png)

## Vários sintonizadores, um só app de TV ao vivo

O player é `com.apps.livetv`. Ele é separado dos pacotes que fornecem as
entradas. Este firmware registra todas estas quatro como entradas de sistema `TYPE_TUNER`:

| Rótulo | ID da entrada |
|---|---|
| ATV | `com.apps.atv/.atvinput.AtvInputService/HW33619968` |
| CABLE | `com.apps.dtv/.tvinput.DTVTvInputService/HW33685504` |
| ANTENNA | `com.apps.dtv/.tvinput.DTVTvInputService/HW33685505` |
| SATELLITE | `com.apps.dtv/.tvinput.DTVTvInputService/HW33685506` |

A heurística automática de sintonizador escolhe ATV aqui: o ID dele não contém `analog`.
Mesmo preferindo uma entrada digital, o launcher não saberia em qual de cabo,
antena ou satélite está ligada a parabólica do dono. Enviar uma URI passthrough
para a entrada de satélite também abriu AV neste firmware. O caminho que funciona é
a **coleção de canais** da entrada de satélite, usando `TvContract.buildChannelsUriForInput`
e `TvContract.Channels.CONTENT_TYPE`, restrita a `com.apps.livetv`.

Para exatamente esta configuração, mescle estas chaves no `config.json` do seu tema:

```json
{
  "live_tv_package": "com.apps.livetv",
  "live_tv_input_id": "com.apps.dtv/.tvinput.DTVTvInputService/HW33685506"
}
```

Ou defina as strings equivalentes em `launcher/app/src/main/res/values/config.xml`.
O ID precisa corresponder exatamente a um sintonizador de sistema registrado; obtenha os seus IDs com
`tools/tv.py 'dumpsys tv_input'` em vez de copiar um número de outro modelo.
Se a entrada escolhida não existir, ou se o player configurado não conseguir resolver a
coleção de canais, a fileira abre o app normal de TV ao vivo. Ela não escolhe
outro sintonizador em silêncio. Deixe `live_tv_input_id` vazio para manter a seleção
automática atual e o roteamento do fabricante.

Uma entrada estar registrada não significa que esteja configurada ou utilizável. Um ID errado, mas
existente, pode ser aceito pelo app de TV ao vivo e abrir uma tela vazia de configuração do
sintonizador, e então o fallback acima não é executado. Use um sintonizador verificado na sua própria TV,
ou limpe `live_tv_input_id` para restaurar a seleção automática. Em uma
[verificação da comunidade em um Philips 65PUS8102/12](https://github.com/Gathin23/cleanyourtv/pull/534#issuecomment-6315693748)
(Android TV 8.0, TPM171E / MediaTek), HW0 abriu o player, enquanto o HW9
registrado abriu uma tela de configuração vazia. Isso foi uma checagem de intent e de activity em foco,
não uma checagem de imagem, e esses IDs não devem ser copiados para outras TVs.

Isto seleciona uma entrada, não um programa, posição orbital de satélite ou
frequência específicos. O banco de canais e o player da própria TV continuam controlando a sintonia. Não
faz busca, não renumera canais, não substitui driver de sintonizador nem muda as configurações da
parabólica.

## Evidências e limitações

No launcher personalizado do dono, selecionar a coleção de satélite depois de AV
abriu a entrada de satélite e um programa existente. O dono confirmou imagem
e som normais. A sessão nativa de entrada de TV informou `HW33685506`.
A mudança proposta também foi compilada sobre o commit upstream `687b5ee` e testada
como um aplicativo separado na mesma TV. Com o ID de satélite explícito, a
abertura da activity usou a URI de coleção de canais restrita ao pacote, e a sessão ativa
de entrada de TV informou `HW33685506`. Com um ID inexistente de propósito, o
launcher em vez disso enviou o intent normal de abertura leanback ao app de TV ao
vivo configurado. Cima/Baixo/Esquerda/Direita foram verificados na primeira e na última fileira do popup
Inputs; Voltar fechou o popup. A captura de tela acima é dessa build de teste.

A confirmação de imagem/som acima pertence à build personalizada anterior;
a build de teste separada foi verificada pelo intent de abertura e pela sessão de entrada.
Não trate uma captura de tela vazia do plano de vídeo como falha de recepção; verifique
a sessão e pergunte à pessoa que está assistindo à TV.

A TV informa AV como conectado mesmo com o conector vazio. As portas HDMI inativas informam
espera, haja ou não um cabo ligado. Esses informes de estado não permitem
determinar a presença física de um cabo. Esta mudança de seleção de sintonizador não altera
os indicadores de conexão nem esconde nenhuma fileira de entrada.
