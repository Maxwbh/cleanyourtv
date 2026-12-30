> Tradução para o português do Brasil de [docs/remote-keys.md](../remote-keys.md). Em caso de divergência, prevalece a página em inglês.

# Guia de teclas do controle

Quando você desativa o launcher original em uma Android TV ou Google TV, os botões dedicados do controle (YouTube, Prime Video, Google Play, Disney+, engrenagem/Configurações, TV ao vivo, Input etc.) muitas vezes param de responder, porque o firmware os encaminha para o launcher original.

O CleanYourTV restaura esses botões com assistentes de acessibilidade opcionais (`HomeKeyService` e `InputKeyService`) e as configurações `app_keys` / `settings_key_keycodes` / `settings_key_scancodes` em `launcher/app/src/main/res/values/config.xml`. O `config.json` de um tema também pode trazer `app_keys` e `settings_key_keycodes`; `settings_key_scancodes`, não, porque o `Config.java` lê esse array somente do `config.xml`, então um tema que o defina é ignorado sem nenhum aviso.

## 1. Verifique quais botões o firmware trata

Antes de mudar qualquer coisa, examine o encaminhamento global de teclas da TV:

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'dumpsys window policy'
```

Olhe em `mKeyMapping={...}`:

- Teclas mapeadas para o launcher original (por exemplo, `com.google.android.apps.tv.launcherx`) param de funcionar quando ele é desativado.
- Teclas mapeadas para um receptor do fabricante (por exemplo, `com.hisense.tv.smartsense` ou `com.mediatek.tv.service`) podem continuar funcionando ou, dependendo do aplicativo, não fazer nada sem avisar.
- Teclas ausentes de `mKeyMapping` (como `KEYCODE_INFO` / `165`) vão direto para o aplicativo em primeiro plano.

## 2. Capture os keycodes e scancodes exatos do seu controle real

Pressione cada botão no **controle real** (nunca confie em teclas injetadas) enquanto observa o WindowManager ou o `getevent`:

**Opção A — `logcat` (mostra o keycode do Android e o scancode do Linux):**

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'logcat -T 1 -v time -s WindowManager:D | grep interceptKeyTq'
```

Se a decodificação de vídeo ou serviços do fabricante encherem o buffer circular, grave o `logcat` em um arquivo no computador e pressione os botões com um segundo de intervalo, anotando a ordem.

**Opção B — `getevent` (para teclas que o `logcat` nunca mostra):**

```bash
TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'getevent -t'
```

Em uma linha `EV_KEY` (`0001 XXXX 00000001`), converta o código hexadecimal `XXXX` para decimal (por exemplo, `01ea` = `490`).

## 3. Mapeie os botões

Adicione entradas a `launcher/app/src/main/res/values/config.xml` (ou ao `config.json` de um tema — veja [themes/README.md](themes/README.md#chaves)):

```xml
<integer-array name="settings_key_keycodes">
    <item>83</item>
</integer-array>

<string-array name="app_keys" translatable="false">
    <item>scan:469:com.google.android.youtube.tv</item>
    <item>scan:468:com.amazon.amazonvideo.livingroom</item>
    <item>scan:466:com.android.vending</item>
</string-array>
```

Dicas:

- Prefira **`scan:<scancode>:<target>`** quando vários botões compartilham um mesmo keycode do Android (comum em controles Sony BRAVIA, Hisense/Toshiba e TCL). Entradas por scancode têm prioridade sobre entradas por keycode.
- Os destinos aceitos incluem um nome de pacote, `package/.Activity`, `input:<input id>`, `guide:<package>`, `action:<intent action>`, a palavra `inputs` (abre o menu Inputs, para um botão de fonte cuja tecla o Android não mapeia, por exemplo `scan:365:inputs`) ou palavras de ação embutidas (`back`, `home`, `recents`, `mute`, `sleep`, `screensaver`, `settings`, `wifi`, `library`, `ignore`, `notifications`).
- Use o prefixo `hold:` para um toque longo (500 ms) ou `front:` para o que um toque faz enquanto aquele aplicativo já está em primeiro plano (`HOME_KEY_SERVICE=1`).

## 4. Escolha o serviço assistente certo (e mantenha a repetição do volume)

Reinstale com o assistente de que você precisa:

```bash
TV_HOST=<tv ip> HOME_KEY_SERVICE=1 launcher/build-and-install.sh
```

- **`HOME_KEY_SERVICE=1`**: trata `app_keys`, `settings_key_keycodes`, `settings_key_scancodes`, `KEYCODE_SETTINGS` (sempre, com ou sem essas listas), `KEYCODE_ALL_APPS` e entradas `front:` / `hold:`.
- **`INPUT_KEY_SERVICE=1`**: trata também `KEYCODE_TV`, `KEYCODE_TV_INPUT` e `input_key_keycodes`.
- **Contrapartida na repetição do volume**: em alguns firmwares de Android TV / Google TV, ativar um assistente de teclas por acessibilidade faz com que manter Volume +/− pressionado deixe de repetir (avança um passo por toque). Em algumas placas (por exemplo, Hisense/Toshiba `songshan` com Android 11), vincular **somente o `HomeKeyService`** pode tratar `app_keys` sem ativar o `InputKeyService` — sempre teste o Volume + mantido pressionado no controle real. Veja [TROUBLESHOOTING.md](TROUBLESHOOTING.md) para notas específicas de cada placa.

## 5. Mantenha os assistentes ativos após a espera e as reinicializações

Alguns firmwares encerram aplicativos de terceiros na espera (por exemplo, a espera STR da Hisense) ou impedem que os assistentes se vinculem na inicialização:

- Adicione `<bool name="restore_key_services">true</bool>` em `config.xml` (ou `"restore_key_services": true` em um tema) e instale com `RESTORE_KEY_SERVICES=1` para que a tela inicial reative os assistentes que foram encerrados.
- Em aparelhos Hisense com Launch Management, adicione `BOOT_LISTING=1` na compilação para que o launcher apareça em Self-launched applications.
- Lembre-se: `am force-stop com.gathin.tvhome` desativa os assistentes de acessibilidade no Android. Reinicie a tela inicial com `tools/theme.sh` ou ative o assistente de novo depois.

## 6. Confira no controle real

1. Confirme que o assistente está **ativado e vinculado**:
   ```bash
   TV_HOST=<tv ip> tools/venv/bin/python -I tools/tv.py 'dumpsys accessibility'
   ```
   Procure `com.gathin.tvhome/.HomeKeyService` (ou `.InputKeyService`) tanto em `Enabled services` quanto em `Bound services`.
2. Pressione todos os botões mapeados no **controle real** (teclas injetadas por ADB não passam pelos assistentes de acessibilidade).
3. Teste manter **Volume +** pressionado por 2 segundos para confirmar a repetição.
4. Feche a depuração ADB quando terminar (`tools/adb-closed.py <tv ip>`).
