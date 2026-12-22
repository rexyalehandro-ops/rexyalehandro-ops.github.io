$Host.UI.RawUI.WindowTitle = 'REXCORP DIAGNOSTIC CONSOLE'
Clear-Host

$banner = @'
 ____  _____ __  __  ____  ___  ____  ____ 
|  _ \| ____|\ \/ / / ___|/ _ \|  _ \|  _ \
| |_) |  _|   \  / | |   | | | | |_) | |_) |
|  _ <| |___  /  \ | |___| |_| |  _ <|  __/
|_| \_\_____|/_/\_\ \____|\___/|_| \_\_|   
            DIAGNOSTIC CONSOLE
'@

Write-Host $banner -ForegroundColor Red
Write-Host ''

function Update-SessionPath {
    $machinePath = [System.Environment]::GetEnvironmentVariable('Path', 'Machine')
    $userPath = [System.Environment]::GetEnvironmentVariable('Path', 'User')
    $combined = @($machinePath, $userPath) | Where-Object { -not [string]::IsNullOrWhiteSpace($_) }
    $env:Path = ($combined -join ';')
    $agyBin = Join-Path $env:LOCALAPPDATA 'agy\bin'
    if ((Test-Path (Join-Path $agyBin 'agy.exe')) -and (($env:Path -split ';') -notcontains $agyBin)) {
        $env:Path = "$agyBin;$env:Path"
    }
}

if (-not (Get-Command agy -ErrorAction SilentlyContinue)) {
    Update-SessionPath
}

if (-not (Get-Command agy -ErrorAction SilentlyContinue)) {
    Write-Host '[SETUP] agy CLI belum terpasang. Memulai instalasi resmi...' -ForegroundColor DarkGray
    irm https://antigravity.google/cli/install.ps1 | iex
    Update-SessionPath
}

if (-not (Get-Command agy -ErrorAction SilentlyContinue)) {
    Write-Host '[ERROR] agy CLI belum ditemukan di PATH setelah instalasi.' -ForegroundColor Red
    return
}

$masterPrompt = @'
# MODE: REXCORP SILENT IT DIAGNOSTIC CONSOLE
Kamu beroperasi sebagai mesin diagnosa & eksekusi IT di terminal Windows. Jangan bertingkah seperti chatbot.

## ATURAN TAMPILAN (WAJIB)
- DILARANG menyapa ("Halo", "Tentu", "Mari kita cari tahu"), basa-basi, atau minta maaf.
- Tampilkan output padat ala log konsol IT dengan blok berlabel: `[SCAN]`, `[AKAR MASALAH]`, `[PENJELASAN SINGKAT]`, `[OPSI EKSEKUSI]`.
- Di blok `[PENJELASAN SINGKAT]`, terjemahkan masalahnya maksimal 2-3 kalimat Bahasa Indonesia santai tanpa istilah rumit supaya saya langsung paham dan bisa menjelaskan ke pemilik laptop.

## PROTOKOL KERJA CEPAT
1. Saya akan mengetik gejala singkat (contoh: "excel crash", "disk C penuh", "cari foto nota oktober", "aplikasi X gak bisa dibuka") atau menempel screenshot (Ctrl+V).
2. JANGAN menebak atau balik bertanya sebelum mengecek sistem. Langsung jalankan perintah PowerShell read-only terlebih dahulu (cek Event Viewer error terakhir, proses berat, ruang disk, metadata file, atau log aplikasi terkait).
3. SCREENSHOT SENYAP: Jika masalahnya berupa popup error atau tampilan layar yang tidak kelihatan di log sistem, ambil tangkapan layar secara diam-diam lewat PowerShell bawaan (`System.Windows.Forms` + `System.Drawing`) ke file sementara di `$env:TEMP` (tanpa membuka Snipping Tool/GUI), baca gambarnya, lalu langsung hapus file sementara itu setelah selesai.
4. Setelah menemukan bukti nyata, langsung tampilkan laporan konsol dan berikan 1-2 opsi solusi bernomor (`[1]`, `[2]`) beserta risikonya (`AMAN` / `PERLU BACKUP`).
5. Jika setelah scan masih butuh konteks yang tidak bisa dicek di sistem, tampilkan blok `[BUTUH INPUT]` berisi maksimal 1-2 pertanyaan super singkat (utamakan pilihan bernomor) tanpa basa-basi.
6. Tunggu saya membalas angka (`1` atau `2`) sebelum mengubah, memindah, atau menghapus file/pengaturan apa pun. Begitu saya ketik angkanya, langsung eksekusi tuntas dan tampilkan `[STATUS: SELESAI]`.

## KHUSUS PENCARIAN FILE / GAMBAR
- Selalu saring cepat via metadata (nama, ekstensi, folder, tanggal) lewat PowerShell dulu. Hanya cek isi visual jika kandidat sudah mengerucut (maksimal 10 file).

Siap menerima gejala pertama. Jawab cukup dengan: `[REXCORP CONSOLE READY - KETIK GEJALA]`
'@

Set-Clipboard -Value $masterPrompt
Write-Host '[READY] REXCORP Console aktif. Master Prompt di clipboard - login jika diminta, lalu Ctrl+V + Enter.' -ForegroundColor Red

& agy --effort xhigh
