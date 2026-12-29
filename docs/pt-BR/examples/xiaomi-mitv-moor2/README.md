> Tradução para o português do Brasil de [examples/xiaomi-mitv-moor2/README.md](../../../../examples/xiaomi-mitv-moor2/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MOOR2: redirecionamento do Início com a Google TV mantida ativada

Testado em um MiTV-MOOR2, Google TV / Android 11, firmware
`RTM5.220609.003.1300`, em 24 de outubro de 2026. O launcher (tela inicial) v2.7 foi compilado a partir de
[`c965ef4b`](https://github.com/Gathin23/cleanyourtv/commit/c965ef4b11acc0ab34d6964f1dda745904111a46).
Este é um relato de roteamento do Início de uma única sessão; a lista de pacotes `.2674` em
[`debloat.txt`](../../../../examples/xiaomi-mitv-moor2/debloat.txt) não foi testada neste firmware.

## Configuração

Tanto `com.google.android.apps.tv.launcherx` quanto
`com.google.android.tungsten.setupwraith` continuaram ativados. Em
[`config.xml`](../../../../launcher/app/src/main/res/values/config.xml):

```xml
<string name="stock_home_redirect" translatable="false">com.google.android.apps.tv.launcherx</string>
<bool name="key_filter">false</bool>
```

Apenas `com.gathin.tvhome/.HomeKeyService` foi ativado, por Settings → System →
Accessibility → Home button. O `InputKeyService` ficou desligado, `app_keys` ficou vazio
e `restore_key_services` ficou false. Não foram adicionados mapeamentos de teclas nem permissão de reparo
automático de serviços.

Na revisão testada, instalar com `STOCK_LAUNCHER=none` instalou o APK, mas
falhou na verificação de HOME registrado. Depois de confirmar que o launcher instalado abria,
o serviço do botão Início foi ativado manualmente; nenhuma proteção do Início foi contornada.
O Android continua resolvendo a Google TV como HOME. Eventos de estado de janela trazem o CleanYourTV
para a frente quando o Início original aparece, então confira a tela visível além da resolução.

## Verificações e acesso à Google TV

- Início a partir das Configurações, do YouTube e do Netflix: 15/15 verificações injetadas, cinco por app;
  o proprietário também confirmou as verificações pedidas com o Início físico.
- Três reinicializações por ADB: o CleanYourTV foi a janela em foco automaticamente, sem um
  toque manual em Início nem abertura do launcher após a inicialização.
- Dois ciclos físicos de suspensão/despertar, Input a partir de um app de streaming, atalhos de apps,
  repetição do volume mantido pressionado e reprodução real de streaming: aprovados segundo o proprietário.
- Accessibility → Home button **DESLIGADO**, depois Início: a Google TV original e sua
  busca/perfis/lista para assistir/recomendações funcionaram. **LIGADO**, depois Início: grade limpa.
  Essa é a forma local de suspender o redirecionamento. Forçar a parada do launcher também pode
  desativar o assistente dele; reative-o localmente se necessário.

## Com a Google TV desligada: os botões do controle e uma tecla de volume mantida

O mesmo proprietário voltou em 2026-11-21 com a lista aplicada em vez do redirecionamento: tanto
`com.google.android.apps.tv.launcherx` quanto `com.google.android.tungsten.setupwraith` desligados,
o CleanYourTV dono direto do Início, launcher 3.6 (versionCode 15) compilado a partir de
[`f63a1ebc`](https://github.com/Gathin23/cleanyourtv/commit/f63a1ebc), firmware
`RTM5.220609.003.2674`, e os dois serviços de teclas vinculados (`HOME_KEY_SERVICE=1 INPUT_KEY_SERVICE=1`).
O `config.json` do tema:

```json
{
  "key_filter": true,
  "volume_pauses_filter": true,
  "consume_volume_keys": false,
  "app_keys": ["190:com.google.android.youtube.tv"]
}
```

Medido com o controle físico:

- o primeiro toque no volume muda um passo;
- um segundo toque, ou manter pressionado, nos quatro segundos seguintes faz o volume subir continuamente, e a
  rampa para quando o botão é solto;
- cinco segundos após a última mudança, os botões YouTube, Configurações, Input, Netflix e Prime Video
  voltam a responder;
- o mesmo comportamento se manteve após uma reinicialização, com o CleanYourTV ainda como Início direto.

Isto é uma contrapartida, não um conserto: enquanto a pausa dura, os botões que precisam do filtro de teclas
não respondem. Sem `volume_pauses_filter`, as duas configurações se excluem neste firmware:
`key_filter` true mantém os botões e custa a rampa, então uma tecla de Volume mantida avança um passo por
toque, que é o que as sessões do MOOR4 e do MOOR6 em [`debloat.txt`](../../../../examples/xiaomi-mitv-moor2/debloat.txt) registraram, enquanto
`key_filter` false mantém a rampa e deixa esses botões sem função, porque era o Início original que os
atendia. O mecanismo, e o que os quatro segundos abrangem, estão em
[A key helper is bound and a held remote button stopped repeating](../../TROUBLESHOOTING.md#um-assistente-de-teclas-está-vinculado-e-um-botão-do-controle-mantido-pressionado-parou-de-repetir).

Uma tecla continua sem função nesta configuração: com a Google TV desligada, nada atende o botão Guide
(EPG) do controle, o que dois proprietários na mesma issue confirmaram. O launcher pode receber essa tecla em
`app_keys` ([`themes/README.md`](../../themes/README.md)); isso não foi tentado nesta unidade.

O HDMI explicitamente não foi testado; a transmissão, a busca por voz e outros caminhos de periféricos
não foram confirmados individualmente nesta rodada de roteamento. As Configurações/Wi-Fi ficaram
lentas durante a sessão, continuaram lentas com o assistente desligado e normalizaram após uma
reinicialização; as verificações finais com o assistente ligado foram fluidas. A causa e a recorrência são
desconhecidas. Este relato não faz nenhuma afirmação de desempenho nem recomendação de debloat de vários dias.
