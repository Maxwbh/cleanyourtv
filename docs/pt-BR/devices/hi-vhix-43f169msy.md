> Tradução para o português do Brasil de [docs/devices/hi-vhix-43f169msy.md](../../devices/hi-vhix-43f169msy.md). Em caso de divergência, prevalece a página em inglês.

# Hi VHIX-43F169MSY: Yandex TV em uma placa CVTE de 1 GB

Observado em um único aparelho operado pelo dono, de 20 a 22 de outubro de 2026. Este é um relato de
aparelho, não uma lista de debloat geral: o conjunto desativado tem apenas cerca de dois dias de uso, e o
launcher 2.6 teve só uma sessão curta de verificação. Sem root nem gravação de firmware.

## Confira a placa e o firmware

- Modelo: `VHIX-43F169MSY`, vendido como Hi / Yandex TV.
- `ro.cvte.boardname`: `TP.SK506S.PB802`.
- `ro.hardware` e `ro.board.platform`: `m5621`.
- Android 9, API 28; display ID `PPR2.180905.006.A1 dev-keys`, patch de segurança
  `2019-06-01`; build incremental `1475236709`, data da build 7 de outubro de 2022.
- `armeabi-v7a`, quatro núcleos Cortex-A53, `ro.config.low_ram=true`.
- `/proc/meminfo`: 915396 kB de RAM total; capacidade de swap 204796 kB.
- `/data` tem cerca de 2,9 GB. A versão instalada do Yandex TV Home era `2.255.81`.

Essas observações não estabelecem compatibilidade com outro modelo Hi, outra
placa CVTE ou um modelo UHD de nome parecido.

## Home e configurações

O componente Home original é `com.yandex.tv.home/.HomeActivity`. O substituto
`com.gathin.tvhome/.MainActivity` foi aberto primeiro, definido como Início, e o pacote
original foi desativado para o usuário 0. Home e o ADB pela rede voltaram após reinicializações com os
launchers 2.4 e 2.6. Nenhum assistente de teclas de acessibilidade foi adicionado nessas sessões.

O firmware também expõe `com.example.user.myapplication/.FallbackHome` como uma
Home de reserva. Este é um componente observado, não uma garantia de recuperação; mantenha o
launcher original instalado e não conte com o FallbackHome para consertar uma inicialização quebrada.

O intent genérico de Settings resolve para `com.android.tv.settings/.MainSettings`,
mas esse APK trava neste aparelho com classes do fabricante/framework ausentes, incluindo
`ConnectivityListener$2` e `MtkTvAipqTypes$SourceActivity`. A activity de rede dele
também falhou. A causa dessas classes ausentes não foi determinada.

A activity de configurações da TV que funciona é:

```text
com.cvte.tv.customer.settings/com.yandex.tv.settings.MainActivity
```

Ela abre as configurações de imagem, som, HDMI CEC e canais. Não é um caminho verificado
para as configurações de Wi-Fi. A build do launcher testada localmente direcionou a pílula Settings para
este componente; **o upstream 2.6 sem modificações não foi testado com esse roteamento**. Este
relato não adiciona ao launcher um fallback global fixo do fabricante.

O popup Inputs lista HDMI 1–3, Component, Composite e VGA. Listar essas fileiras
não é um teste de sinal conectado, áudio HDMI ou CEC. A recepção do sintonizador, a transmissão (casting),
o pareamento Bluetooth, os botões físicos de apps e as ações de manter pressionado não foram verificados.

Para voltar à tela Início original enquanto o ADB ainda estiver disponível:

```sh
adb shell pm enable --user 0 com.yandex.tv.home
adb shell cmd package set-home-activity --user 0 com.yandex.tv.home/.HomeActivity
adb shell input keyevent KEYCODE_HOME
```

## Pacotes observados como desativados

Os itens a seguir são escolhas do dono, não uma lista pronta para aplicar. A busca por voz,
o Yandex Music, a proteção de tela da Yandex e o DLNA não eram necessários para este dono.
Desativá-los faz perder os recursos correspondentes.

- `com.yandex.tv.bugreportsender`
- `com.yandex.prebuiltstub`
- `com.yandex.tv.daydream`
- `com.yandex.android.advid`
- `com.yandex.tv.alice`
- `com.yandex.tv.music`
- `com.yandex.tv.webplayer`
- `com.yandex.tv.videoplayer`
- `com.cvte.dssshare.dlna`
- `com.yandex.tv.home` (somente depois que a tela Início substituta estava funcionando)
- `com.yandex.launcher.updaterapp` (atualizações desativadas de propósito pelo dono;
  deixe ativado se quiser atualizações, e reative antes de atualizar)

O Kinopoisk foi mantido e abriu com sucesso. O único cliente YouTube instalado
era `com.yandex.tv.ytplayer`; não o remova supondo que um pacote do
Google YouTube esteja disponível no lugar.

`com.yandex.io.sdk` foi inicialmente desativado, depois **reativado**: serviços do Yandex TV
tentaram se vincular ao serviço de configuração dele. Mantenha-o ativado nesta configuração.
O processo observado `com.yandex.tv.services.platform` também se vincula a
`com.yandex.io.sdk/.YandexIoConfigService` e hospeda o `TvHdmiService`.

Mantenha `com.yandex.tv.services`, `com.yandex.tv.services.platform`,
`com.yandex.tv.setupwizard`, `com.yandex.tv.vendor.config`,
`ru.yandex.androidkeyboard.tv`, a pilha de entradas/teclas de atalho da MediaTek e os serviços de
TV/entrada da CVTE. Tentativas de desativar componentes individuais do AppMetrica foram recusadas pelo
shell; nenhum contorno com root foi usado. Pacotes de fábrica/teste não foram abertos como parte
deste acompanhamento.

## Comportamento com pouca memória e o acompanhamento com 2.6

Após quase dois dias de uso, com o VK Video em primeiro plano e um serviço em primeiro plano de VPN
rodando, a RAM disponível era de cerca de 164 MB e o uso de swap cerca de 202 de 205 MB. Havia
também um registro salvo `Last ANR service` para o `AppMeasurementService` do VK, enquanto
`dumpsys activity lastanr` não informou nenhum ANR desde a inicialização. Isso não prova que o VK ou
a VPN causaram cada atraso. A CPU de quatro núcleos ainda tinha um tempo ocioso considerável;
uma média de carga em torno de 60 neste aparelho não é evidência de 60 tarefas de CPU executáveis.

O acompanhamento instalou uma release 2.6 compilada localmente com o roteamento de configurações
acima e a ordem do dock do dono. `reduced_motion` foi ativado, `ambient_glow`
desativado, e os efeitos avançados deixados desligados. As três escalas de animação do sistema foram
alteradas de 0.5 para 0. O VK e o Yandex Live em cache foram parados durante o diagnóstico;
os dados dos apps e os dados de assinatura da VPN foram mantidos.

Uma sequência curta de doze teclas do D-pad, com o `gfxinfo` zerado antes, resultou em:

- Antes: 79/133 quadros com engasgo (59.40%), p50 20 ms, p95 48 ms.
- Após as mudanças combinadas, antes de reiniciar: 19/67 (28.36%), p50 9 ms, p95 27 ms.

O número de quadros renderizados difere porque o movimento mudou. São amostras pequenas e
não controladas da intervenção inteira, **não um benchmark isolado de 2.4 contra 2.6**
nem prova de que a pressão de memória de longo prazo foi resolvida. Um início a frio do launcher
(`am start -W`, `ThisTime`) foi de 1708 ms antes e 1172 ms depois, também antes
de reiniciar.

Após reiniciar, antes de abrir a interface da VPN, a RAM disponível era de cerca de 301 MB e o uso de
swap cerca de 55 MB. Depois de abrir a VPN, o Kinopoisk, o Jellyfin e as configurações da TV,
o swap estava em cerca de 150 MB; a memória recuperada ao reiniciar não é uma economia duradoura.
Kinopoisk e Jellyfin abriram com sucesso. Os retornos medidos à tela inicial variaram de
123 a 2619 ms, portanto este relato não afirma um retorno instantâneo em todos os casos.
O serviço em primeiro plano da VPN e o túnel estavam presentes após abrir a interface dela;
a inicialização automática da VPN sem intervenção não foi estabelecida.

Um experimento anterior com `activity_manager_constants=max_cached_processes=2` voltou
como `null` após reiniciar. Não é uma otimização persistente verificada para
este firmware e não foi repetido. Nenhum encerrador periódico de tarefas nem tarefa de reinício automático
foi instalado. É preciso observar por mais tempo antes de promover este relato a uma
lista de pacotes.
