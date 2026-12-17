# Catatan pengerjaan

Notebook `notebooks/10_dataset_final.ipynb` sudah disesuaikan:
- identitas penanggung jawab memakai nama RICKY dan NIM 2501010152;
- email diminta saat notebook dijalankan dan divalidasi;
- pengecekan dataset input diberi pesan prasyarat;
- data dictionary dihentikan bila definisi/satuan/sumber kolom belum lengkap;
- verifikasi memeriksa nama, NIM, dan email.

## Urutan menjalankan
1. Lengkapi folder `data/raw/` dengan berkas mentah dan provenance asli.
2. Jalankan `08_cleaning.ipynb`.
3. Jalankan `09_transformasi.ipynb`.
4. Jalankan `10_dataset_final.ipynb`.
5. Jalankan `11_sqlite.ipynb`.
6. Jalankan `12_nosql_json.ipynb` jika seluruh masukan JSON/SQLite yang dibutuhkan tersedia.

**Penting:** folder `data/raw` belum berisi data sumber pada paket yang diterima. Karena itu notebook belum dapat dieksekusi sampai menghasilkan CSV/SQLite final. Jangan mengarang atau mengganti data mentah. File raw wajib dipertahankan sesuai aturan README.
