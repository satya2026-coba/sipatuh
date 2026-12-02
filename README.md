# Dashboard Pemantauan Kepatuhan PBJT 2026

Tampilan dashboard di **GitHub Pages**, data di **Google Sheet**, dihubungkan lewat **Google Apps Script**.

```
index.html              Tampilan (GitHub Pages)
config.js               Isi URL Apps Script di sini  ← satu-satunya file yang perlu diedit
apps-script/Code.gs     API untuk Google Sheet (tempel ke Apps Script)
apps-script/appsscript.json   Manifest (opsional, untuk clasp)
```

## Langkah pemasangan

### A. Google Sheet + Apps Script
1. Unggah `Data_PBJT_2026.xlsx` ke Google Drive → buka → **File → Simpan sebagai Google Sheets**.
2. Di sheet tersebut: **Ekstensi → Apps Script**. Hapus isi default, tempel seluruh isi `apps-script/Code.gs`, klik **Simpan**.
3. Muat ulang Google Sheet. Menu **PBJT 2026** muncul. Jalankan:
   - **1. Siapkan sheet** (setujui izin yang diminta)
   - **2. Atur kode akses** (kode untuk masuk ke dashboard)
4. Di Apps Script: **Deploy → Deployment baru → jenis: Aplikasi web**
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja**
5. Salin **URL aplikasi web** (berakhiran `/exec`).

### B. GitHub
1. Buat repositori baru, unggah semua file di folder ini (**Add file → Upload files**).
2. Buka `config.js` di GitHub, klik ikon pensil, tempel URL dari langkah A5 pada `API_URL`, lalu **Commit**.
3. **Settings → Pages → Build and deployment**: Source **Deploy from a branch**, Branch **main** / **(root)** → **Save**.
4. Tunggu ±1 menit. Alamat dashboard: `https://USERNAME.github.io/NAMA-REPO/`

Buka alamat tersebut, isi nama petugas dan kode akses.

## Pembaruan kode
- Tampilan: edit file di GitHub → otomatis terbit.
- Apps Script: tempel `Code.gs` baru → **Deploy → Kelola deployment → Edit → Versi baru** (URL tidak berubah).

## Keamanan
- Repositori ini **tidak berisi data**; data hanya ada di Google Sheet dan hanya dapat dibaca dengan kode akses.
- Jangan membagikan kode akses di luar petugas berwenang; ganti lewat menu **PBJT 2026 → Atur kode akses** bila perlu.
- Jangan meng-commit file data (sudah diabaikan `.gitignore`).
