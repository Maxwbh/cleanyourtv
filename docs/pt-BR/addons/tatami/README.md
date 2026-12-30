> Tradução para o português do Brasil de [addons/tatami/README.md](../../../../addons/tatami/README.md). Em caso de divergência, prevalece a página em inglês.

# Tatami

Uma proteção de tela para Android TV e um cartão na tela inicial do cleanyourtv. Quartinhos se rearranjam em movimento
lento e silencioso, desenhados ao vivo na TV. Inspirado no encerramento de *The Tatami Galaxy* (2010). Tem dois visuais e, por
padrão, eles se alternam:

- **Nagaya**: fileiras de quartos pequenos e aconchegantes, como casas geminadas. Algumas paredes por vez deslizam para novos lugares, cada uma no
  seu próprio tempo, e depois descansam. As portas abrem e fecham em uma onda lenta, e a câmera gira, dá zoom e
  se desloca devagar.
- **Yojōhan**: quartos cor de oliva recortados como tatames em volta de meio tatame. Um quarto cresce enquanto o quarto ao lado
  encolhe.

![Tatami em tela cheia: as paredes de Nagaya deslizam e as portas balançam, um escurecimento o troca por Yojōhan, e um quarto cresce enquanto o seguinte encolhe](https://raw.githubusercontent.com/PBandDev/tatami-home/bf3b3d9eaa09572d4a962dc57241dd48c000991c/docs/tatami.webp)

- Pacote: `io.github.pbanddev.tatami`
- Autor: [PBandDev](https://github.com/PBandDev) ([issues](https://github.com/PBandDev/tatami-home/issues))
- Testado em: Sony Android TV 10 (modelo não divulgado), 1080p, 60 fps constantes

## Permissões

Nenhuma. Nenhum acesso à rede (sem a permissão `INTERNET`): nada sai da TV. Nenhum serviço em segundo plano: o Tatami só
roda enquanto a proteção de tela ou a própria tela dele está sendo exibida. Ele é desenhado ao vivo com OpenGL ES 2.0 e não usa nenhuma cena
da série.

## Instalar

A partir da sua cópia do cleanyourtv, com o `tools/venv` configurado como diz o README dela:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/manage.py install tatami
```

Ou diga ao seu agente de programação: *Instale o complemento Tatami de addons/tatami na minha TV em \<tv ip\>.*

Ou rode você mesmo o script dele:

```bash
TV_HOST=<tv ip> addons/tatami/install.sh                        # macOS, Linux, Git Bash
powershell -ExecutionPolicy Bypass -File addons\tatami\install.ps1 -TvHost <tv ip>   # Windows
```

Não tem JDK nem Android SDK neste computador? Compile com o Docker e depois instale o resultado:

```bash
tools/docker-build.sh addons/tatami
SKIP_BUILD=1 TV_HOST=<tv ip> addons/tatami/install.sh
```

O script compila o Tatami, instala, torna-o a proteção de tela da TV (ele guarda a antiga, para o desfazer abaixo),
informa quando a proteção de tela começa e abre o Tatami uma vez para você ver. Depois aperte Home: o launcher pergunta uma vez
se deve mostrar o cartão do Tatami.

## Como usar

- **O cartão:** aperte OK nele para ver o Tatami em tela cheia. Aperte OK de novo para os efeitos, Voltar para sair.
- **Os efeitos:** a primeira linha escolhe o **Visual**: Ambos (o padrão), Nagaya ou Yojōhan. A seguinte define de quanto em
  quanto tempo Ambos troca de visual: a cada 5, 10, 30 ou 60 minutos, com um breve escurecimento. Abaixo delas, ative ou desative cada efeito
  e veja a mudança atrás da lista: granulação de filme, vinheta, bordas tilt-shift, portas, luminárias, e deslocamento e zoom
  da câmera. Em Nagaya, a opção de vinheta ativa e desativa a camada de cor, a opção de câmera mantém a
  vista parada (as paredes e as portas continuam se movendo), e as luminárias não fazem nada.
- **A proteção de tela** usa o mesmo visual e os mesmos efeitos. Ela começa quando termina o tempo de espera da própria TV: Configurações >
  Preferências do dispositivo > Proteção de tela > Quando iniciar. Para vê-la agora:
  `TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'am start -n com.android.systemui/.Somnambulator'`
- **Qualquer launcher:** o Tatami também é um bloco de app comum, e a proteção de tela funciona com qualquer launcher.

## Remover

```bash
TV_HOST=<tv ip> addons/tatami/install.sh --uninstall    # a proteção de tela antiga de volta, Tatami removido
```

## Tatami atrás dos seus apps

Quer o Tatami em movimento atrás dos apps na tela inicial, e não só como proteção de tela? O [Tatami Home](https://github.com/PBandDev/tatami-home)
é o launcher do cleanyourtv com o Tatami embutido. Você só precisa de um dos dois.

## Licença

MIT: [LICENSE](../../../../addons/tatami/LICENSE). Como o Tatami é desenhado e testado: [como funciona](https://github.com/PBandDev/tatami-home/blob/main/docs/how-it-works.md).
