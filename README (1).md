# Aduin Yuk - Warga Kost Big Country

Aplikasi untuk anak kost Big Country Kost:
- Melihat peraturan kost
- Mengirim aduan anonim (dengan foto) jika ada penghuni lain yang melanggar atau mengganggu
- Melaporkan kerusakan di kamar atau lingkungan kost (dengan nomor kamar dan foto)

Laporan dikirim ke email pemilik kost. Aplikasi tidak menyimpan data pengirim aduan.

## Isi repository
- streamlit_app.py : aplikasi utama
- requirements.txt : library yang dibutuhkan
- contoh_secrets.txt : contoh pengaturan email (isi asli diisi di Streamlit, bukan di sini)

## Deploy di Streamlit Cloud
1. share.streamlit.io > Create app > pilih repository ini, branch main.
2. Main file path: streamlit_app.py > Deploy.
3. App settings > Secrets > isi sesuai contoh_secrets.txt > Save.

## Mengubah peraturan
Edit bagian RULES di streamlit_app.py (tanda **teks** = cetak tebal).
