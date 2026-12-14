# Teman Syariah: Akad, Zakat, Infak

Aplikasi web statis (satu file HTML, tanpa build) untuk:
- menentukan akad syariah lewat pohon keputusan Ya/Tidak dan melihat contoh jurnal PSAK Syariah,
- menghitung zakat (penghasilan, harta simpanan, perdagangan, pertanian, fitrah),
- memahami infak, sedekah, wakaf, hibah, dan qardh beserta penyalurannya.

## Cara hosting di GitHub Pages

1. Buat repositori baru di GitHub (misalnya `teman-syariah`), set ke **Public**.
2. Unggah file `index.html`, `.nojekyll`, dan `README.md` ke akar (root) repositori.
   - Lewat web: **Add file > Upload files**, seret ketiga file, lalu **Commit changes**.
3. Buka **Settings > Pages**.
4. Pada **Build and deployment**, pilih **Source: Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
6. Tunggu 1 sampai 2 menit. Alamat situs akan muncul di halaman yang sama:
   `https://USERNAME.github.io/teman-syariah/`

Catatan:
- File `index.html` harus berada di root dan bernama persis `index.html`.
- File `.nojekyll` menyuruh GitHub menyajikan file apa adanya (tanpa Jekyll).
- Font memakai Google Fonts. Jika offline, tampilan tetap berfungsi dengan font bawaan perangkat.

## Perbarui angka zakat

Beberapa angka bisa berubah dan perlu diperiksa berkala di file `index.html`:
- `7640144` : nisab zakat penghasilan per bulan (BAZNAS, SK No. 15 Tahun 2026).
- `2495000` : harga emas awal per gram (Antam, 14 Desember 2026), muncul di dua tempat pada objek `ZT`.
- `653` : nisab pertanian (kg gabah kering giling).

## Penafian

Alat bantu belajar. Angka dalam contoh hanya ilustrasi. Untuk transaksi nyata, rujuk PSAK Syariah versi terbaru dan fatwa DSN-MUI, atau tanyakan kepada akuntan atau Dewan Pengawas Syariah.
