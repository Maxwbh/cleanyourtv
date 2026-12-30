> Tradução para o português do Brasil de [docs/devices/sankey-cled40sid3.md](../../devices/sankey-cled40sid3.md). Em caso de divergência, prevalece a página em inglês.

# Sankey CLED40SID3 (CVTE PB805, MediaTek MT5863)

Um CLED40SID3 informou Android 7.0 (API 24), um userspace ARM de 32 bits,
aproximadamente 1 GB de RAM e o build `NRD90M eng.builde.20200813.201058`.
Ele usava `com.cvte.tv.launcher/.AppActivity` como Início de fábrica.
Mantenha o launcher da CVTE ativado. Veja [o relato anterior do CVTE PB801](mtek-mk32cs1nb.md)
para uma placa parecida e [a orientação de solução de problemas do Android 7](../TROUBLESHOOTING.md)
para os requisitos do launcher do projeto.

## Activity nativa da TV

A lista de entradas de TV do Android expôs HDMI 1, 2 e 3 como HW4, HW5 e HW6.
Esses são identificadores de hardware do framework. A equivalência deles com os números de fonte
da CVTE e a imagem e o som nas três portas não foram verificados.
Nenhuma porta AV foi verificada.

O firmware CVTE observado abre a tela nativa de TV com este intent:

```text
am start -a android.intent.action.MAIN -c android.intent.category.TV_HOME -p com.cvte.tv.androidsetting --ez isLauncherGoToTv true
```

O intent abriu `com.cvte.tv.androidsetting/.TvSettingActivity` no
aparelho relatado. Ele entra na tela de TV de fábrica, onde o menu de fontes de fábrica
controla a seleção de fonte e de sintonizador. A recepção ATV/DTV e a busca de canais
não foram testadas. Nenhuma configuração de canal nem dado de sintonia existente foi alterado.

O launcher precisa de Android 8.0 ou posterior, então ele não é instalado neste aparelho com Android 7.0; mantenha o launcher da CVTE como Home.

A navegação por ADB usou teclas injetadas. A navegação nas bordas com o controle físico e a
reprodução por HDMI e coaxial ficaram fora desta verificação. Veja
[como restaurar sua TV](../restore.md) para o fluxo geral de recuperação.
