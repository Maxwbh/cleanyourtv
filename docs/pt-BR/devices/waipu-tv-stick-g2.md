> Tradução para o português do Brasil de [docs/devices/waipu-tv-stick-g2.md](../../devices/waipu-tv-stick-g2.md). Em caso de divergência, prevalece a página em inglês.

# waipu.tv Stick G2 (SEID00DWP, Amlogic S905X5M, Android 14)

Notas do dispositivo baseadas em testes iniciais em 2026-12-05 e verificação com reinício em 2026-12-06 com o app waipu original ativado. São resultados observados, não uma lista de debloat recomendada.

## Identificação do dispositivo

| Campo | Valor |
|---|---|
| Nome de varejo | waipu.tv Stick G2 |
| Fabricante | SEI |
| Dispositivo/produto | `SEID00DWP` |
| SoC | Amlogic `AMLS905X5M` |
| Android | 14 (SDK 34) |
| Build | `UKG3.250518.001/2597` |
| Fingerprint | `waiputv/SEID00DWP/SEID00DWP:14/UKG3.250518.001/2597:user/release-keys` |
| Patch de segurança | 2026-06-05 |
| ABI | `armeabi-v7a`, `armeabi` (somente 32 bits) |
| Densidade da tela | 320 dpi |

## Restrições do gerenciador de pacotes

O firmware recusa o comando usual de desativação de pacotes:

```sh
pm disable-user --user 0 <package>
```

Ele retorna:

`Warning! This command is illegal!`

`pm uninstall --user 0 <package>` também é recusado para pacotes pré-instalados classificados pelo firmware como aplicativos essenciais. Uma tentativa de desinstalação de outro pacote também retornou `DELETE_FAILED_INTERNAL_ERROR`.

Como resultado, o fluxo normal do `tools/disable.sh`, que usa `pm disable-user`, não pode ser usado para desativar pacotes neste firmware do jeito usual.

### Suspensão manual de pacotes

Os comandos a seguir funcionaram durante os testes:

```sh
pm suspend --user 0 <package>
cmd appops set <package> RUN_ANY_IN_BACKGROUND ignore
cmd appops write-settings
```

O gerenciador de pacotes retornou `new suspended state: true` e as mudanças de AppOps foram aceitas.

Para verificar o estado, inspecione a seção `User 0` de:

```sh
dumpsys package <package>
```

Os pacotes suspensos mostravam `suspended=true`. Neste firmware, `pm list packages -d` continuou vazio mesmo para pacotes suspensos e, portanto, não é um método de verificação confiável.

Para reverter uma suspensão manual:

```sh
pm unsuspend --user 0 <package>
cmd appops set <package> RUN_ANY_IN_BACKGROUND allow
cmd appops write-settings
```

Estas são mudanças manuais no gerenciador de pacotes, separadas do fluxo normal de desativar/restaurar do CleanYourTV. Anote os pacotes suspensos manualmente e reverta-os explicitamente quando necessário. Não presuma que o fluxo de restauração padrão reverte suspensões manuais.

Nenhuma lista de pacotes é proposta aqui. As escolhas de pacotes dependem de quais recursos do dispositivo o dono usa. Em especial, mantenha o app waipu original instalado e ativado se a TV ao vivo da waipu for necessária.

## Launcher CleanYourTV e Home

O CleanYourTV 3.6 foi instalado deixando o pacote de Home original instalado e ativado. O comando de instalação usado foi:

```sh
TV_ADB_BINARY="$(command -v adb)" \
TV_HOST=<wireless-debugging TLS endpoint> \
STOCK_LAUNCHER=none \
HOME_KEY_SERVICE=1 \
launcher/build-and-install.sh
```

A instalação foi concluída com sucesso. A atividade Home resolvida foi:

`com.gathin.tvhome/.MainActivity`

O `HomeKeyService` foi ativado e apareceu como um serviço de acessibilidade vinculado.

Um reinício com o app waipu original (`de.exaring.waipu`) ativado confirmou que o CleanYourTV continuou sendo o launcher Home ativo. A tela inicial do CleanYourTV permaneceu exibida. A entrada Live TV em Sources abriu o app waipu, e pressionar a tecla Início voltou ao CleanYourTV.

Donos que querem a TV ao vivo da waipu devem manter `de.exaring.waipu` instalado e ativado. O tema pode conservar a integração com Live TV:

```json
{
  "live_tv_package": "de.exaring.waipu",
  "power_on_home": true
}
```

Isto confirma que o receiver de boot ativo da waipu e o HomeKeyService do CleanYourTV funcionam juntos neste modelo exato na configuração testada.

## Serviços do fabricante e de hardware

Os seguintes pacotes do fabricante e relacionados a hardware estavam presentes e ficaram intocados durante os testes:

- `com.nes.coreservice`
- `com.nes.tvglobalkeyhandler`
- `com.nes.blerc`
- `com.nes.remoteota.waipu`
- `com.nes.skywayclient`
- `com.nes.leanbacklauncher.partnercustomizer`
- `com.standard.irtvcontrol`
- `com.sei.hdmi.services`
- `com.droidlogic.updater`
- `com.dolby.android.audio.service`

`com.utsmta.app` também ficou intocado como componente de teste de fábrica.

`com.nes.coreservice` estava presente durante a verificação com reinício; o launcher CleanYourTV instalado continuou disponível depois.

## Depuração sem fio

O dispositivo usa a Depuração sem fio do Android 14 com uma conexão ADB TLS pareada.

Ao invocar ferramentas do repositório que usam ADB, informe explicitamente o binário ADB local:

```sh
TV_ADB_BINARY="$(command -v adb)"
```

Defina `TV_HOST` como o endpoint TLS atual da Depuração sem fio. O endereço e a porta são específicos da sessão e não devem ser copiados para a documentação do dispositivo.
