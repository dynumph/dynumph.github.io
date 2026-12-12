# Rancangan DYNUMPH

Kedai: **DYNUMPH** · "Cheese on, stress gone" · WhatsApp 011-3551 6790
Bayaran: DuitNow QR (nama: dynumph) atau Transfer TNG eWallet 9988001014432.

## Siap
- Salinan penuh sistem GSB: laman order, laman cop di kedai (chop), app admin (PWA), kad DYNUMPH Club, laporan jualan.
- Warna ikut logo: hijau gelap + oren. Logo tulisan DYNUMPH di atas laman; ikon app huruf "D".
- Menu ikut kategori: Makanan, Cheese Foam, Original, Taufufa, Refreshing. Semua item boleh diorder sendiri (tiada add-on).
- Kad cop: semua item dapat cop **kecuali Refreshing**. 12 cop = 1 minuman percuma (teks hadiah dalam `kad.js` dan `admin.html`, pemboleh ubah `HADIAH`).
- Editor menu dalam app: ada ruang Kategori, dan pilihan "Dapat cop / Tiada cop".
- Tiada stok ayam bersama; guna butang Habis setiap menu.
- Banner asal: gambar Dynumph dengan dua cawan cheesefoam (img/banner.jpg). Owner boleh tukar dari app.
- No. pesanan bermula `DYN-`. Simpanan telefon (`dyn_*`) dan cache (`dyn-*`) berasingan dari GSB.

- Apps Script deploy dalam akaun Google adik (versi 1), `API_URL` diisi. Laman live di https://dynumph.github.io/.
- Repo dipindah ke organisasi `dynumph` (nama repo `dynumph.github.io`).
- Poster QR A4 (PDF + PNG) untuk ORDER dan COP, diserahkan kepada owner.
- Panduan penuh: `PANDUAN-A-Z.md`.

## Belum siap
- Pasang GitHub App Claude pada organisasi `dynumph` supaya Claude boleh push.
- Order ujian sebenar dari telefon (pastikan Sheet dan folder resit terbina).

## Owner tak mahu
- (belum ada)
