> Tradução para o português do Brasil de [addons/neon-dream/README.md](../../../../addons/neon-dream/README.md). Em caso de divergência, prevalece a página em inglês.

# Neon Dream

Uma proteção de tela com uma cidade neon na chuva, ou um sol synthwave sobre uma grade brilhante, com o relógio flutuando
por cima. É desenhada na TV a cerca de 30 quadros por segundo, sem imagens nem fontes para baixar.

Na tela inicial do cleanyourtv ela também é um cartão de módulo, **Neon Dream**: aperte OK para abrir a tela dela, onde você define

- **Cena**: Cidade na chuva ou Grade neon;
- **Cores**: Magenta, Âmbar ou Verde;
- **Relógio**: Ativado ou Desativado;
- **Prévia**: a proteção de tela na hora com estas opções, Voltar para sair;
- **Escolher proteção de tela…**: abre o menu de proteção de tela da própria TV, onde você escolhe Neon Dream.

As mudanças valem a partir da próxima vez que a proteção de tela iniciar. Isto começou como um recurso do launcher
([#2262](https://github.com/Gathin23/cleanyourtv/pull/2262)) e veio para cá para que o launcher ficasse intocado.

- Pacote: `io.github.smartgenius2.neondream`
- Autor: [@SmartGenius2](https://github.com/SmartGenius2)
- Testado em: Challenger R3 (Android TV 11)

## Permissões

Nenhuma. Nenhum acesso à rede (sem a permissão `INTERNET`): nada sai da TV. Nenhum serviço em segundo plano: ela só roda
enquanto a proteção de tela ou a prévia está sendo exibida. As opções ficam guardadas nas preferências do próprio app.

## Compilar e instalar

JDK 17 e Android SDK 34, como para o launcher. A partir da raiz do repositório:

```bash
cd addons/neon-dream && ./gradlew assembleRelease && cd ../..
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py --push addons/neon-dream/app/build/outputs/apk/release/app-release.apk /data/local/tmp/addon.apk
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm install -r /data/local/tmp/addon.apk; rm -f /data/local/tmp/addon.apk'
```

Aperte Home: o launcher pergunta uma vez se deve mostrar o cartão.

## Usar como proteção de tela

Abra o cartão e escolha **Escolher proteção de tela…**, depois selecione **Neon Dream** (o nome do menu depende da TV), ou:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'settings put secure screensaver_components io.github.smartgenius2.neondream/.NeonDream'
```

Para vê-la sem esperar, inicie a proteção de tela agora:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'am start -n com.android.systemui/.Somnambulator'
```

## Remover

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'pm uninstall io.github.smartgenius2.neondream'
```

Se ela era a proteção de tela, escolha outra nas Configurações.
