# Promo-skapare för Anthias

Ett fristående, webbläsarbaserat verktyg (`promo_maker.html`) för att skapa korta promovideor (4 bilder eller videoklipp med zoom, svartvitt filter, fade in/out och animerad text) anpassade för **Anthias** (digital signage på Raspberry Pi).

## Funktioner

* **4 scener med bild eller video:** Stöd för både stillbilder och videoklipp i `16:9` (1920×1080 / 1280×720) samt `9:16` (1080×1920).
* **Visuella effekter:** Ken Burns-inzoomning (på/av), svartvitt/gråskalefilter med kontrastökning, mörk tonplatta för läsbarhet samt global Fade In och Fade Out.
* **Animerad text:** Valbar storlek (Liten, Mellan, Stor), riktning (Upp, Ner, Vänster, Höger, Ingen) och rörelsemängd (Lite, Mellan, Mycket).
* **Automatisk sparning i webbläsaren:** Alla inställningar och texter sparas i `localStorage`, och valda mediefiler lagras lokalt i `IndexedDB` mellan sessioner.
* **Fristående MP4-export:** Renderar H.264 (`avc1`) direkt i webbläsaren via WebCodecs utan externa CDN-beroenden.

---

## Kom igång

1. Öppna `promo_maker.html` i **Google Chrome** eller **Microsoft Edge**.
2. Välj 4 bilder eller videoklipp och fyll i respektive rubriktext.
3. Justera parametrarna i sidopanelen – förhandsgranskningen uppdateras i realtid.
4. Klicka på **Exportera video** för att ladda ner `promo-anthias.mp4`.

---

## Viktigt: Remuxa MP4-filen före uppladdning till Anthias

Den inbyggda MP4-muxern i webbläsaren skapar en minimal MP4-container för snabb lokal export. När filen laddas upp till **Anthias** kör servern en validering med `ffprobe`/FFmpeg som kan avvisa filen (`Processing failed`) eller misslyckas med att läsa videons längd (`duration: 0`) om inte MP4-headern och `moov`-atomen standardiseras först.

Kör därför alltid en snabb **remux** med `ffmpeg` (tar under 1 sekund och kodar inte om bilden, så kvaliteten förblir helt oförändrad):

```bash
ffmpeg -y -i promo-anthias.mp4 -c copy -movflags +faststart promo-klar.mp4
```

* `-c copy` kopierar videoströmmen rakt av utan kvalitetsförlust.
* `-movflags +faststart` flyttar videons metadata (`moov`-atom) till början av filen så att Raspberry Pi och Anthias kan läsa längd och starta uppspelningen direkt.

---

## Automatisk uppladdning till Anthias (PowerShell)

Anthias API v2 (`/api/v2/assets`) hämtar videofiler via en HTTP-länk (`uri`). Beroende på om du sitter på distans (via Tailscale) eller på samma lokala nätverk som Anthias-spelaren finns två färdiga PowerShell-skript (`upload-to-anthias.ps1`).

### Variant A: Via intern brygg-Pi (`pi-vit-tab`) över Tailscale

Använd denna variant när du sitter på distans och bara når Anthias (`192.168.1.154`) via din lokala Raspberry Pi (`wils@100.119.187.17`). Skriptet kopierar över filen, kör `ffmpeg`-remuxen på Pi:n, startar en tillfällig webbserver och registrerar videon i Anthias:

```powershell
param(
    [string]$VideoFile = "promo-anthias.mp4",
    [string]$Title = "Promo Tabernaklet",
    [int]$Duration = 16
)

$PiHost = "wils@100.119.187.17"
$AnthiasIp = "192.168.1.154"

if (-not (Test-Path $VideoFile)) {
    Write-Host "Hittar inte filen: $VideoFile" -ForegroundColor Red
    exit 1
}

Write-Host "1. Skickar $VideoFile till vita Pi..." -ForegroundColor Cyan
scp $VideoFile "${PiHost}:~/Video/promo-upload.mp4"

Write-Host "2. Remuxar MP4 och skickar till Anthias ($AnthiasIp)..." -ForegroundColor Cyan
$remoteCmd = @"
ffmpeg -y -i ~/Video/promo-upload.mp4 -c copy -movflags +faststart ~/Video/promo-klar.mp4 -loglevel error
MY_IP=`$(hostname -I | grep -oE '192\.168\.[0-9]+\.[0-9]+' | head -n1)
python3 -m http.server 8099 --directory ~/Video >/dev/null 2>&1 &
SERVER_PID=`$!
sleep 1
curl -s -X POST http://$AnthiasIp/api/v2/assets \
  -H "Content-Type: application/json" \
  -d "{
    \"name\": \"$Title\",
    \"uri\": \"http://`$MY_IP:8099/promo-klar.mp4\",
    \"mimetype\": \"video\",
    \"is_enabled\": 1,
    \"is_active\": 1,
    \"start_date\": \"2026-01-01T00:00:00.000Z\",
    \"end_date\": \"2030-01-01T00:00:00.000Z\",
    \"duration\": \"$Duration\"
  }"
sleep 5
kill `$SERVER_PID 2>/dev/null
"@

ssh $PiHost $remoteCmd
Write-Host "`nKlart! Videon har skickats till Anthias." -ForegroundColor Green
```

### Variant B: Direkt från Windows-datorn (LAN eller Tailscale Subnet Router)

Använd denna variant om din dator kan nå `192.168.1.154` direkt (antingen på samma lokala nätverk eller om Tailscale exponerar subnätet `192.168.1.0/24`). Kräver att `ffmpeg` och `python` finns i PATH på Windows:

```powershell
param(
    [string]$VideoFile = "promo-anthias.mp4",
    [string]$Title = "Promo Tabernaklet",
    [int]$Duration = 16
)

$AnthiasIp = "192.168.1.154"
$CleanFile = "promo-klar.mp4"

if (-not (Test-Path $VideoFile)) {
    Write-Host "Hittar inte filen: $VideoFile" -ForegroundColor Red
    exit 1
}

Write-Host "1. Remuxar MP4 med faststart..." -ForegroundColor Cyan
ffmpeg -y -i $VideoFile -c copy -movflags +faststart$CleanFile -loglevel error

$MyIp = (Get-NetIPAddress -AddressFamily IPv4 \vert{} Where-Object {$_.IPAddress -like "192.168.1.*" } | Select-Object -First 1).IPAddress
if (-not $MyIp) {
    $MyIp = (Get-NetIPAddress -AddressFamily IPv4 \vert{} Where-Object {$_.IPAddress -like "100.*" } | Select-Object -First 1).IPAddress
}

Write-Host "2. Startar tillfällig webbserver på ${MyIp}:8099..." -ForegroundColor Cyan
$pyJob = Start-Job -ScriptBlock {
    param($dir)
    Set-Location $dir
    python -m http.server 8099
} -ArgumentList (Get-Location).Path

Start-Sleep -Seconds 1

$body = @{
    name       = $Title
    uri        = "http://${MyIp}:8099/$CleanFile"
    mimetype   = "video"
    is_enabled = 1
    is_active  = 1
    start_date = "2026-01-01T00:00:00.000Z"
    end_date   = "2030-01-01T00:00:00.000Z"
    duration   = "$Duration"
} | ConvertTo-Json

Write-Host "3. Registrerar i Anthias ($AnthiasIp)..." -ForegroundColor Cyan
Invoke-RestMethod -Uri "http://$AnthiasIp/api/v2/assets" -Method Post -ContentType "application/json" -Body $body

Start-Sleep -Seconds 5
Stop-Job $pyJob
Remove-Job $pyJob
Write-Host "Klart! Videon ligger nu i Anthias." -ForegroundColor Green
```

### Användning i PowerShell

```powershell
.\upload-to-anthias.ps1 -Title "Söndagsmöte" -Duration 16
```
