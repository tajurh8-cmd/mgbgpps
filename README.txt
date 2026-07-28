PPS Dashboard PWA V3.1.2

FUNGSI
- Aplikasi dapat dipasang ke layar utama Android.
- Tampilan standalone seperti aplikasi.
- Ikon PWA sudah tersedia.
- Shell aplikasi tersedia saat offline.
- Data Google Sheets tetap memerlukan internet.
- Isi aplikasi berasal dari URL Apps Script /exec melalui iframe.

CARA PASANG
1. Buka file config.js.
2. Ganti:
   TEMPEL_URL_APPS_SCRIPT_EXEC_DI_SINI
   dengan URL Google Apps Script yang berakhir /exec.
3. Upload seluruh isi folder ini ke Netlify.
4. Buka alamat Netlify menggunakan Chrome Android.
5. Tekan tombol "Pasang Aplikasi", atau menu Chrome > Tambahkan ke layar utama.

CATATAN
- Jangan memasukkan Index.html Apps Script ke Netlify karena google.script.run hanya bekerja dari Apps Script.
- Netlify hanya menjadi PWA shell. Aplikasi utama tetap dijalankan dari Apps Script.
- Jika Apps Script menolak tampil di iframe, pastikan doGet() memakai:
  .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)
