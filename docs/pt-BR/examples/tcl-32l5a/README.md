> Tradução para o português do Brasil de [examples/tcl-32l5a/README.md](../../../../examples/tcl-32l5a/README.md). Em caso de divergência, prevalece a página em inglês.

# TCL 32L5A (Android TV 11)

**Modelo do aparelho:** TCL 32L5A  
**Plataforma:** C06 / C06_2K_GB  
**Versão do sistema:** Android TV 11 (SDK 30, build AR2101)  
**RAM:** 1 GB  

---

## 1. Visão geral

Este diretório contém a configuração de debloat e a documentação da TV Android **TCL 32L5A**. A TV passou pelo
debloat, removendo a telemetria do fabricante, o bloat em segundo plano e os serviços de propaganda, e o
launcher (tela inicial) original (`com.google.android.tvlauncher`) foi substituído por um **launcher nativo no
estilo Apple TV 4K**, limpo.

---

## 2. Detalhes do debloat

### Pacotes desativados
- `com.tcl.usercenter` — serviço de conta e login da TCL
- `com.tcl.guard` — limpador em segundo plano TGuard
- `com.tcl.partnercustomizer` — fileiras promocionais do launcher original
- `com.tcl.waterfall.overseas` — feed de vídeos da web da TCL / TCL Channel
- `com.tcl.esticker` — app de adesivos de demonstração de loja
- `com.tcl.copydatatotv` — utilitário promocional de cópia de dados
- `com.tcl.t_solo` — T-Solo "listen alone": o som da TV para fones Bluetooth
- `com.internet.tvbrowser` — navegador pré-instalado
- `com.tcl.browser` — TCL Browser
- `com.google.android.feedback` — coletor de feedback do usuário
- `com.google.android.play.games` — serviço Google Play Games para TV
- `com.google.android.tvrecommendations` — feed de recomendações/propaganda do Google

### Pacotes mantidos intactos
- **TV ao vivo e entradas de hardware:** `com.tcl.tv`, `com.tcl.tvinput` (HDMI 1, HDMI 2, AV, sintonizador)
- **Controle remoto e Bluetooth:** `com.tcl.tcl_bt_rcu_service`, `com.tcl.autopair`
- **Configurações e infraestrutura:** `com.tcl.settings`, `com.android.tv.settings`, `com.tcl.system.server`, `com.tcl.dashboard`
- **Teclados e métodos de entrada:** `com.tcl.inputmethod.international`, `com.google.android.inputmethod.latin`
- **Serviços principais do Google:** Google Play Store (`com.android.vending`), Play Services (`com.google.android.gms`), Google Assistente (`com.google.android.katniss`), Chromecast (`com.google.android.apps.mediashell`)
- **Apps de streaming:** Netflix, YouTube, YouTube Music, Prime Video, Spotify, Crunchyroll, MovieBox TV, NetMirror TV, Kick, Tamasha TV, GES Live TV

---

## 3. Como reativar qualquer app desativado

### Reativar um único pacote
Via ADB ou `tools/tv.py`:
```powershell
tools\venv\Scripts\python.exe -I tools\tv.py "pm enable com.tcl.usercenter"
```

### Restaurar todos os pacotes desativados
Rode o script de restauração:
```powershell
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost <tv ip> examples\tcl-32l5a\debloat.txt
```

---

## 4. Como recompilar e reinstalar o launcher

Para recompilar e reinstalar o launcher com configurações ou mapeamentos de teclas atualizados:
```powershell
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost <tv ip> -InputKeyService -HomeKeyService
```

Se o Gradle não encontrar um JDK 17, aponte primeiro `JAVA_HOME` para um:
```powershell
$env:JAVA_HOME='<path to JDK 17>'
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost <tv ip> -InputKeyService -HomeKeyService
```

---

## 5. Como mudar a ordem da dock ou os apps fixados

Para personalizar os 4 apps fixados na dock, na parte de baixo da tela:

1. Abra `launcher/app/src/main/res/values/config.xml`.
2. Edite o array `dock_apps`:
   ```xml
   <string-array name="dock_apps">
       <item>com.netflix.ninja</item>
       <item>com.google.android.youtube.tv</item>
       <item>com.crunchyroll.crunchyroid</item>
       <item>com.spotify.tv.android</item>
   </string-array>
   ```
3. Recompile e reinstale com o comando da seção 4 para aplicar a mudança.

Como alternativa, você pode colocar um `config.json` na TV em `/sdcard/Android/data/com.gathin.tvhome/files/config.json`:
```json
{
  "dock_apps": [
    "com.netflix.ninja",
    "com.google.android.youtube.tv",
    "com.crunchyroll.crunchyroid",
    "com.spotify.tv.android"
  ]
}
```

---

## 6. Como mudar ou definir o papel de parede

Para definir um papel de parede personalizado:

1. Coloque sua imagem JPEG chamada `wallpaper.jpg` em `/sdcard/Android/data/com.gathin.tvhome/files/`.
2. Envie um arquivo `config.json` para a mesma pasta contendo:
   ```json
   {
     "wallpaper": true,
     "wallpaper_dim": 30
   }
   ```
3. Reinicie o launcher ou pressione Início no controle.

---

## 7. Desfazer o DNS privado de bloqueio de propaganda (opcional)

Se o DNS privado foi configurado para o AdGuard (`dns.adguard-dns.com`), você pode voltar ao modo automático padrão a qualquer momento com:
```powershell
tools\venv\Scripts\python.exe -I tools\tv.py "settings put global private_dns_mode opportunistic"
```

---

## 8. Fechando o ADB pela rede e protegendo a TV

Para segurança na porta 5555 em texto puro, feche o ADB pela rede quando terminar:

1. Na TV, vá em **Settings → Device Preferences → Developer options** (Configurações → Preferências do dispositivo → Opções do desenvolvedor).
2. DESLIGUE a **USB debugging** (Depuração USB).
3. DESLIGUE a **Network ADB debugging** (Depuração de rede).
4. Selecione **Revoke USB debugging authorizations** (Revogar autorizações de depuração USB).
5. Reinicie a TV.
