# Catatan Kegiatan Teknisi CPCM MOI

PWA tema dark, frontend statis untuk Vercel, penyimpanan Google Sheets melalui Google Apps Script.

## 1. Siapkan Google Spreadsheet
1. Buat Google Spreadsheet baru, misalnya `Catatan Kegiatan Teknisi CPCM MOI`.
2. Buka **Extensions → Apps Script**.
3. Hapus kode awal, lalu salin seluruh isi `Code.gs` ke editor Apps Script.
4. Klik **Save**.

Sheet `Kegiatan` dan header kolom akan dibuat otomatis saat pertama kali endpoint dipanggil.

## 2. Deploy Apps Script sebagai API
1. Di Apps Script klik **Deploy → New deployment**.
2. Pilih jenis **Web app**.
3. Execute as: **Me**.
4. Who has access: **Anyone**.
5. Klik Deploy, berikan izin akses Google jika diminta.
6. Salin URL Web app yang berakhiran `/exec`.

Catatan keamanan: endpoint ini dapat menerima catatan dari siapa pun yang mengetahui URL. Jangan menyimpan data rahasia. Untuk penggunaan internal yang lebih ketat, tambahkan autentikasi/token dan batasi akses sesuai kebijakan organisasi.

## 3. Hubungkan frontend
1. Buka `index.html`.
2. Cari baris:
   `const API_URL = "PASTE_URL_WEB_APP_GOOGLE_APPS_SCRIPT_DI_SINI";`
3. Ganti teks placeholder dengan URL `/exec` hasil deploy Apps Script.
4. Simpan file.

## 4. Deploy ke Vercel
1. Upload seluruh isi folder project ini ke repository GitHub.
2. Di Vercel pilih **Add New → Project**, lalu import repository.
3. Framework Preset: **Other**. Build Command dan Output Directory dikosongkan (static site).
4. Klik Deploy.
5. Buka URL Vercel melalui Chrome Android. Pilih menu browser **Install app / Tambahkan ke layar utama**.

## 5. Cara menggunakan
- Isi nama teknisi, shift, kegiatan, dan status, lalu tekan Simpan Kegiatan.
- Rekap menampilkan catatan hari ini; filter dapat digunakan untuk melihat shift tertentu.
- Pilih shift pada bagian Laporan Siap Disalin, lalu tekan Copy Laporan.
- Shift 1 dan 2 memakai sapaan `Selamat sore`; Shift 3 memakai `Selamat malam`.
- Status Pending ditampilkan sebagai `(PENDING)` dalam laporan; status Done ditampilkan tanpa label tambahan.
- Tombol ubah status mengirim perubahan ke spreadsheet.

## Catatan teknis
- Tanggal memakai zona waktu perangkat untuk tampilan dan tanggal input. Atur zona waktu Spreadsheet ke **Asia/Jakarta**.
- Pembacaan memakai JSONP. Penambahan/perubahan memakai POST form sederhana (`no-cors`) agar tidak terkena preflight CORS. Karena browser tidak mengizinkan frontend membaca respons POST lintas domain, aplikasi menampilkan bahwa permintaan dikirim lalu memuat ulang data untuk memverifikasi hasil.
- Jika data belum muncul, pastikan URL `/exec` benar, deployment Apps Script sudah diperbarui, akses Web app `Anyone`, dan izin Google telah diberikan.
- Untuk menerapkan perubahan `Code.gs`, lakukan **Deploy → Manage deployments → Edit → New version → Deploy**.
