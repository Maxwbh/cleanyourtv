> Tradução para o português do Brasil de [docs/faq.md](../faq.md). Em caso de divergência, prevalece a página em inglês.

# Perguntas frequentes: as respostas longas

[Voltar ao README](../../README.pt-BR.md#perguntas-frequentes)

O README traz uma resposta curta para cada pergunta. Estas são as que precisam de mais espaço.

## Isso é seguro? Pode inutilizar a TV?

Nada é gravado no firmware, não há root nem exclusões; os pacotes são desativados
no perfil do usuário. O risco é desativar algo de que a TV depende, e é por isso que as listas são
aplicadas em pequenos lotes, com um script de restauração à mão. A própria página Configurações → Apps da TV
pode reativar pacotes mesmo sem as ferramentas.

Se a TV não inicia mais o suficiente para isso, nem para o ADB, uma restauração de fábrica pelo menu de
recuperação costuma ser o caminho de volta ([#1578](https://github.com/Gathin23/cleanyourtv/issues/1578)):

- Tudo o que estas ferramentas alteram fica nos dados do usuário que a restauração apaga; então todos os
  aplicativos desativados voltam e o novo launcher some, junto com seus próprios aplicativos e contas.
- Uma TV que continua reiniciando em loop depois da restauração aponta para o hardware, e não para o debloat
  ([#1592](https://github.com/Gathin23/cleanyourtv/issues/1592)).

A página de [solução de problemas](TROUBLESHOOTING.md#trabalhando-na-tv) reúne os casos vistos até agora.

## O acesso ADB não é uma falha de segurança?

É um toque explícito em "permitir este computador" na TV, o
mesmo que se faz ao desenvolver um aplicativo Android. O ADB pela rede trafega em texto puro na porta 5555 e, em
firmware com `ro.adb.secure=0` (ou sem esse valor definido, em um build de depuração ou no Android 4.4), qualquer
dispositivo da rede local consegue um shell. Por isso, feche-o quando terminar:

1. Na TV: Opções do desenvolvedor → desative **Depuração USB**, **Depuração de rede/ADB** e
   **Depuração sem fio**, as que a TV tiver, e revogue as autorizações de depuração USB.
   - A Depuração sem fio escuta em uma porta própria e continua aberta quando a Depuração USB é desativada (visto
     em um Chromecast with Google TV 4K).
   - Anote essa porta antes de desativá-la (`adb mdns services` a lista como `_adb-tls-connect._tcp`)
     e verifique-a logo em seguida, antes de reiniciar: `python3 tools/adb-closed.py <tv ip> <port>` precisa
     dizer que essa porta está fechada.
   - Depois de reiniciar, o número antigo aparece fechado de qualquer forma: a Depuração sem fio usa uma porta
     nova cada vez que inicia.
2. Reinicie a TV e confirme pelo computador que a porta sumiu:
   `python3 tools/adb-closed.py <tv ip>` precisa dizer que a porta está fechada.
   - A Depuração sem fio precisa continuar desativada nas Opções do desenvolvedor, e `adb mdns services` não pode
     listar nenhuma entrada `_adb-tls-connect._tcp` da TV; se ela voltou, desative-a e verifique a nova porta como
     na etapa 1.
   - Com `nc -vz <tv ip> 5555`, só "Connection refused" conta: no macOS, a privacidade de Rede Local pode
     bloquear o `nc` e fazê-lo falhar com "No route to host" mesmo com a porta aberta.

O launcher continua funcionando sem a depuração.

## Também dá para bloquear anúncios dentro dos aplicativos?

Em parte, com o DNS privado do Android (Android 9 e mais recentes). Aponte-o
para um resolvedor que bloqueia anúncios, como o [AdGuard DNS](https://adguard-dns.io), e os domínios de anúncios
e rastreadores de todos os aplicativos deixam de ser resolvidos, no sistema inteiro, mesmo depois de reiniciar. A
contrapartida: esse resolvedor passa a ver todas as consultas de DNS que a TV faz.

```bash
tools/tv.py 'settings put global private_dns_specifier dns.adguard-dns.com'
tools/tv.py 'settings put global private_dns_mode hostname'
```

Isso não remove os anúncios do YouTube, que vêm dos mesmos servidores que os vídeos.

Quando a TV informa "Sem internet", o resolvedor está fora do ar ou inacessível — ou, em um box sem relógio
mantido por bateria depois de uma queda de energia (ou com `auto_time` desativado), o relógio voltou para a data
do build do firmware: o DNS sobre TLS rejeita o certificado do resolvedor por ainda não ser válido, enquanto o NTP
não consegue resolver o servidor dele para acertar a hora. Voltar atrás restaura tudo:
`tools/tv.py 'settings put global private_dns_mode opportunistic; settings put global auto_time 1'`.

- Essa linha exige a depuração ativada de novo, porque o aplicativo Configurações do Android TV não tem página de
  DNS privado (nem no AOSP, nem no Google TV 14 em um Chromecast with Google TV 4K).
- O ADB vai direto ao endereço da TV, então conecta mesmo com o resolvedor fora do ar.

Um resolvedor que responde ainda pode quebrar um único aplicativo por conta própria. Se só um aplicativo falha
enquanto o resto funciona, veja
[um aplicativo se recusa a reproduzir](TROUBLESHOOTING.md#um-app-se-recusa-a-reproduzir-enquanto-o-resto-da-tv-está-online)
antes de depurar o aplicativo.

## Há opções nas próprias Configurações da TV que também vale a pena mudar?

Algumas. Elas não precisam de ADB, o controle as desfaz e o debloat não mexe nelas
(exceto Uso e diagnóstico e o Modo somente apps): as páginas delas pertencem às Configurações e ao Play Services,
que toda lista mantém. Os caminhos são os do Google TV; outros builds do Android TV mudam alguns de lugar.

- **Configurações → Privacidade → Anúncios**: exclua o ID de publicidade ou ative a opção de desativar a
  personalização de anúncios. No Android TV fica em Sobre → Informações legais → Anúncios (em Preferências do
  dispositivo, em alguns aparelhos).
- **Configurações → Privacidade → Localização** desativada. O indicador de rede do launcher pode então mostrar
  "Wi-Fi" em vez do nome da rede.
- **Configurações → Privacidade → Uso e diagnóstico** desativado, antes do debloat. Em um Chromecast with Google TV
  4K, a página vem do setupwraith, que a maioria das listas de Google TV desativa para a troca de launcher, e em uma
  [Hisense 50A6H4](../../examples/hisense-smarttv-4k-ffm-android11/debloat.txt) ela não abria nada depois do
  debloat. As [notas do Xiaomi TV Box S 3ª geração](../../examples/xiaomi-mitv-afmu0/README.md#usage--diagnostics-after-the-debloat)
  trazem uma ordem testada para mudar isso depois.
- **Configurações → Rede e internet → Busca sempre disponível** desativada. Ela deixa o serviço de localização do
  Google e outros aplicativos procurarem redes Wi-Fi mesmo com o Wi-Fi desligado, então importa mais em uma TV
  ligada por Ethernet.
- **Configurações → Contas e login → seu perfil → Modo somente apps**, onde o launcherx continua ativado
  (`stock_home_redirect` ou o `debloat-keep-cast.txt` do Chromecast). A tela inicial do próprio Google TV deixa de
  mostrar recomendações personalizadas e a transmissão continua funcionando, mas a Pesquisa e o Assistente são
  desligados. A opção fica no launcherx, então uma lista que desativa o launcherx a remove.

No Fire OS: Settings → Preferences → Privacy Settings, com Interest-based Ads, Device Usage Data e
Collect App Usage Data desativados. Eles sincronizam com a conta da Amazon, então mude-os no menu, não com
`settings put`.
