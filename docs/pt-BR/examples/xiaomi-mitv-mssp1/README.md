> Tradução para o português do Brasil de [examples/xiaomi-mitv-mssp1/README.md](../../../../examples/xiaomi-mitv-mssp1/README.md). Em caso de divergência, prevalece a página em inglês.

# Xiaomi MiTV-MSSP1 (nino): notas

## A tecla MI depois que o PatchWall é desativado

A tecla MI do controle envia o keycode 191. O `com.xiaomi.android.tvsetup.partnercustomizer` da Xiaomi a
captura e abre o PatchWall enquanto a configuração global `patchwall_enable` for `true`. Com
`com.mitv.tvhome.atv` desativado, a tecla então não faz nada. A lista mantém o partnercustomizer ativado, e
isto precisa dele.

Testado na segunda unidade (Mi TV 4S) com o controle real:

1. `tools/tv.py 'settings put global patchwall_enable false'` faz a tecla abrir a TV ao vivo no lugar.
2. Para abrir o menu Inputs do launcher no lugar, ligue o `InputKeyService` do launcher com
   `tools/tv.py 'settings put secure enabled_accessibility_services com.gathin.tvhome/.InputKeyService'`
   (veja "Input button" em `docs/TROUBLESHOOTING.md`; isso substitui a lista inteira, então mantenha qualquer
   serviço que já esteja em `settings get secure enabled_accessibility_services`, separado por `:`) e adicione
   isto ao `config.json` do tema antes de enviá-lo com `tools/theme.sh`:

   ```json
   "app_keys": ["191:inputs"]
   ```

   `"191:input:com.mediatek.tvinput/.hdmi.HDMIInputService/HW3"` vai direto para o HDMI 2 no lugar
   (HW2 é HDMI 1, HW4 é HDMI 3).

Enviar outro tema substitui o `config.json`, então mescle `app_keys` em cada tema que você enviar. Forçar a
parada do launcher desliga o serviço de acessibilidade; ligue-o de novo depois.

Para desfazer, volte `patchwall_enable` para `true`, desligue o serviço e envie um tema sem `app_keys`.
