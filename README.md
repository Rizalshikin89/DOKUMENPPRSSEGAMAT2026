# Sistem Pengurusan PPRS — GitHub Pages

Versi statik untuk GitHub Pages. Sistem ini menggunakan HTML, CSS dan JavaScript; tiada Python atau Flask diperlukan pada komputer pengguna.

## Kandungan

- `index.html` — aplikasi PPRS.
- `data.js` — senarai medan borang dan 12 dokumen (11 dokumen asal dan Baucar Bayaran PPRS).
- `templates/` — 12 templat (11 dokumen asal dan Baucar Bayaran PPRS). Jangan ubah nama atau kandungan fail asal.
- `.nojekyll` — memastikan GitHub Pages menerbitkan fail templat secara terus.

## Cara terbitkan ke GitHub Pages

1. Ekstrak fail ZIP ini.
2. Buka repository GitHub yang hendak digunakan.
3. Muat naik **semua kandungan folder ini** ke direktori utama repository (root), bukan folder bersarang `PPRS-GitHub-Pages`.
4. Pastikan `index.html`, `data.js` dan folder `templates` berada pada aras yang sama.
5. Commit perubahan ke branch `main`.
6. Buka **Settings → Pages**.
7. Pada **Build and deployment**, pilih **Deploy from a branch**.
8. Pilih branch `main` dan folder `/ (root)`, kemudian tekan **Save**.
9. Tunggu sehingga GitHub Pages memberikan pautan laman.

## Cara guna

1. Buka pautan GitHub Pages.
2. Masuk ke tab **Maklumat Projek** dan isi maklumat peserta/projek.
3. Simpan rekod jika mahu digunakan semula pada peranti yang sama.
4. Pergi ke **Jana Dokumen**, pilih rekod dan dokumen.
5. Tekan **Jana dokumen terpilih (.ZIP)**.
6. Buka ZIP dan semak `STATUS_SEMAKAN.txt` serta setiap dokumen.

## Privasi dan had penggunaan

- Rekod projek disimpan dalam `localStorage` pada pelayar/peranti semasa.
- Data peserta tidak dihantar ke GitHub atau mana-mana pelayan oleh aplikasi ini.
- Elakkan komputer awam dan buat backup JSON secara berkala.
- GitHub Pages ialah hosting statik; tiada login, pangkalan data berpusat, kawalan peranan atau penyegerakan antara pegawai.
- Penjana ZIP menggunakan pustaka JSZip yang disimpan bersama fail dalam repository GitHub (`jszip.min.js`); tiada CDN luaran diperlukan untuk fungsi penjanaan ZIP.
- Baucar Bayaran PPRS mengisi ruangan bertanda merah sahaja; formula, helaian dan format lain dikekalkan. Medan tarikh/nombor baucar dan pengesahan yang bukan ruangan merah kekal untuk tindakan manual.
- Lampiran Q1 (`.doc`) disalin tanpa isian automatik kerana format Word lama.
- Surat Ikatan Serah Hak (D.O.A) disalin tanpa isian automatik kerana templat mengandungi butiran pihak dan nilai contoh yang perlu disahkan.
- Borang Penilaian Kontraktor hanya mengisi maklumat asas; markah dan pengesahan pegawai perlu dilengkapkan manual.
- Ruangan tandatangan, cop, saksi, pengesahan luar, keputusan dan kelulusan tidak dijana.

## Peringatan

Dokumen yang dijana ialah draf. Semak susun atur, semua nilai, pilihan, tarikh dan kandungan berbanding dokumen asal sebelum dicetak, ditandatangani atau digunakan secara rasmi. Templat asal dalam `templates/` tidak diubah oleh aplikasi.
