> Tradução para o português do Brasil de [docs/devices/sony-xr-75x91k-cn.md](../../devices/sony-xr-75x91k-cn.md). Em caso de divergência, prevalece a página em inglês.

# Sony XR-75X91K (firmware da China): notas de compatibilidade do launcher

Este é um relato de aparelho apenas sobre o launcher (tela inicial), não uma lista de debloat testada. O
modelo comercial foi informado pelo dono; o Android expõe um modelo genérico da plataforma. As observações
abaixo foram feitas usando um launcher personalizado localmente, derivado do commit upstream
`31eb392042009d41bc4ab4b9afadc253db7ab6d6`. Elas não constituem um teste do branch main atual do upstream.

## Firmware observado

| Campo | Valor observado |
|---|---|
| Modelo comercial informado pelo dono | Sony `XR-75X91K` |
| Fabricante | `Sony` |
| Modelo Android | `BRAVIA 4K VH21` |
| Device | `BRAVIA_VH21` |
| Android / API | `12` / `31` |
| Build do firmware | `BRAVIA_VH21_M_CN-user 12 STT2.230505.001.S136 682241 release-keys` |
| ABIs de aplicativo | `armeabi-v7a,armeabi` |

O exemplo existente `sony-bravia-4k-vh21` descreve uma KD-65X85K com firmware australiano `M_PA` e um
pacote de tela inicial original diferente. Compartilhar `BRAVIA_VH21` não estabelece que as escolhas de
debloat dele se apliquem a este firmware `M_CN`.

## Tela inicial original e passagem

O componente original da tela inicial nesta unidade era:

```text
com.dangbei.TVHomeLauncher/com.dangbei.leard.leradlauncher.ui.sony.main.MainActivity
```

O APK do launcher de referência foi instalado com sucesso, e uma abertura explícita de
`com.gathin.tvhome/.MainActivity` terminou com `Status: ok`. Estes comandos foram então usados no shell ADB
da TV:

```sh
cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity
cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
input keyevent 3
```

O resolvedor e a activity em primeiro plano identificaram ambos o novo launcher depois da tecla Início
injetada. O pacote original `com.dangbei.TVHomeLauncher` permaneceu ativado. Nenhum outro pacote foi
desativado para essa configuração, e os assistentes de acessibilidade opcionais de Início/Entrada do
launcher não foram ativados.

Ao usar um script de instalação que normalmente desativa um launcher original, use a opção de deixar o
original ativado (`STOCK_LAUNCHER=none`) e verifique de forma independente quem é o dono da tela inicial.
Neste build testado, desativar pacotes foi desnecessário.

Para planejar a restauração, registre o componente original e o estado de ativação antes de fazer
alterações. O componente original acima é o destino pretendido para restaurar a tela inicial; voltar a
tela inicial para ele não foi exercitado neste relato.

## TV ao vivo e HDMI

O pacote de TV ao vivo/player é `com.sony.dtv.tvx`; a activity de abertura dele é resolvida para
`com.sony.dtv.tvx/.MainActivity`. Use `live_tv_package=com.sony.dtv.tvx` no `config.xml` e, opcionalmente,
inclua esse pacote em `hidden_apps` para que o bloco dele seja representado pelo menu Inputs.

O menu Inputs listava HDMI 1-4, AV e Live TV. Selecionar HDMI 2 trouxe o player de TV da Sony para o
primeiro plano com a sessão de entrada externa correspondente
(`com.sony.dtv.tvinput.external/.ExternalTvInputService/HW3`). Uma tecla Início injetada então voltou ao
launcher personalizado. Isso verifica o roteamento, não a qualidade de imagem/áudio da fonte externa nem a
recepção do sintonizador.

A TV não retornou uma captura de tela utilizável enquanto mostrava a entrada HDMI naquela verificação. A
activity do player e a sessão de entrada foram usadas como evidência; capturas de tela do launcher ficaram
disponíveis depois de voltar para o Início.

## Escopo da validação

- Instalação do APK, abertura explícita do launcher, resolução da tela inicial preferida e retorno por uma
  tecla Início injetada via ADB foram verificados nesta unidade.
- Navegação direcional básica, abertura de app instalado e retorno à tela inicial foram exercitados. Essas
  verificações não estabelecem reprodução de vídeo nem login em conta.
- Reiniciar o processo do launcher manteve as configurações locais do launcher.
- Não são fornecidas novas recomendações de debloat. Os estados existentes de apps/serviços foram
  preservados; nenhum inventário bruto de pacotes está incluído.
- Boot a frio, reinício da TV, espera/despertar, transmissão (cast), entrada de voz, atualizações de
  firmware, periféricos USB, recepção do sintonizador, cada tecla do controle físico e estabilidade ao
  longo de vários dias não foram verificados de forma independente.

Este relato omite de propósito endereços de rede, números de série de hardware, IDs Android, detalhes de
conta, preferências de apps instalados, capturas de tela e dumps brutos.
