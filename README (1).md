# Warga Kost Big Country

Aplikasi untuk anak kost: melihat peraturan, mengirim aduan anonim (dengan foto),
dan melaporkan kerusakan (dengan nomor kamar). Laporan dikirim ke email pemilik kost.

## Cara deploy di Streamlit
1. Pastikan repository ini berisi: streamlit_app.py, requirements.txt, README.md.
2. Buka share.streamlit.io > Create app > pilih repository ini, branch main.
3. Main file path: streamlit_app.py > Deploy.
4. Setelah muncul, buka App settings > Secrets, isi sesuai contoh_secrets.txt, lalu Save.

## Menyiapkan email penerima (Gmail)
1. Akun Google > Keamanan > aktifkan Verifikasi 2 Langkah.
2. Cari "Sandi aplikasi" (App passwords), buat satu, salin 16 karakternya.
3. Pakai sandi itu di kolom password pada Secrets (bukan sandi login Gmail).

## Mengubah peraturan
Edit bagian RULES di streamlit_app.py (tanda **teks** = cetak tebal).
