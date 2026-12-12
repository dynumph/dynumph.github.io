# DYNUMPH: Panduan A–Z

Sistem pesanan dalam talian untuk kedai **DYNUMPH** ("Cheese on, stress gone").
Ia salinan sistem Ayam Gepuk GSB, tetapi berdiri sendiri sepenuhnya (repo, laman, Google Sheet, Drive dan PIN berasingan).
Fail ini ditulis supaya sesi Claude baru boleh faham semua perkara tanpa perlu baca perbualan lama.

---

## A. Link penting

| Apa | Link |
|---|---|
| Laman order (customer) | https://dynumph.github.io/ |
| App admin (owner + staf, PWA) | https://dynumph.github.io/admin.html |
| Laman cop di kedai (customer imbas QR) | https://dynumph.github.io/chop.html |
| Kemas kini sistem (panduan deploy semula Apps Script) | https://dynumph.github.io/kemaskini.html |
| Repo GitHub | https://github.com/dynumph/dynumph.github.io (organisasi `dynumph`, milik akaun `shaifulyusri`) |
| Tetapan GitHub Pages | https://github.com/dynumph/dynumph.github.io/settings/pages (branch `main`, folder `/`) |
| Apps Script (backend) | Dalam akaun Google **adik owner**, projek "Pesanan DYNUMPH", Web app **versi 1** |

URL Web app Apps Script disimpan dalam `config.js` (`API_URL`).

## B. Maklumat kedai

- Nama: **DYNUMPH**, slogan: "Cheese on, stress gone"
- WhatsApp order: **011-3551 6790** (`601135516790`). Owner boleh tukar dari app: Tetapan kedai → WhatsApp.
- Bayaran:
  - DuitNow QR (nama pemilik: dynumph), gambar dalam `img/duitnow-qr.jpg`
  - Transfer **TNG eWallet 9988001014432** (nama: dynumph). Ditetapkan dalam `index.html`, pemboleh ubah `BANK`.
- Cara ambil: ambil sendiri di kedai (secepat mungkin, atau pilih masa).

## C. Menu asal (21 item)

Ditetapkan dalam `apps-script/Code.gs` (`DEFAULT_MENU`) dan `index.html` (`MENU`, sebagai cadangan sebelum data server sampai).
Selepas deploy, menu sebenar disimpan dalam Apps Script, dan owner ubah dari app (tab **Menu**).

| Kategori | Item | Harga | Dapat cop? |
|---|---|---|---|
| Makanan | Chicken Tenders | RM17 | Ya |
| Makanan | Mini Chicken Tenders | RM11 | Ya |
| Makanan | Kaki Ayam Tanpa Tulang Crispy | RM10 | Ya |
| Makanan | Chezzy Chicken Bowl | RM9 | Ya |
| Makanan | Chezzy Fries | RM5 | Ya |
| Cheese Foam | Thai Green Tea / Thai Red Tea / Taro / Chocolate / Coffee Cheesefoam | RM9 setiap satu | Ya |
| Original | Thai Red Tea / Thai Green Tea / Chocolate / Taro / Coffee | RM7 setiap satu | Ya |
| Taufufa | Thai Green Tea / Thai Red Tea / Taro / Chocolate Taufufa | RM8 setiap satu | Ya |
| Refreshing | Iced Peach Tea / Iced Lemon Tea | RM4 setiap satu | **Tidak** |

- Semua item boleh diorder sendiri (tiada konsep add-on).
- Laman order paparkan menu ikut kategori, dengan tajuk dan ikon (🍗 🧀 🥤 🍮 🍋).
- Tiada stok ayam bersama. Setiap menu ada butang **Habis**.

## D. Kad cop: DYNUMPH Club

- **1 item = 1 cop**, kecuali kategori Refreshing.
- **12 cop = 1 MINUMAN PERCUMA** (customer pilih mana-mana satu minuman).
  Teks hadiah ada di DUA tempat, dan kedua-duanya mesti sama: `kad.js` dan `admin.html` (pemboleh ubah `HADIAH`).
- Cop order online masuk sebagai permintaan. Owner tekan **Terima cop** selepas semak bayaran.
- Cop beli di kedai: customer imbas poster QR COP (`chop.html`), isi nama dan telefon, kemudian staf tekan **Sahkan cop**.
- Cop luput: kad yang belum penuh hangus jika tiada pembelian selama 3 bulan.
- Tahap kad: Ahli (kad pertama), Silver (penuh 1 kad), Gold (penuh 3 kad), Black (penuh 5 kad).
- Customer semak kad dan status order sendiri di laman order (butang "DYNUMPH Club & semak order saya").

## E. App admin (Rekod Pesanan DYNUMPH)

- Login guna PIN. **PIN pertama yang login menjadi PIN Owner**, dan owner dah tetapkan PIN ini. Jangan sekali-kali minta PIN dalam chat.
- Owner tambah staf (nama + PIN) dalam tab Club.
- Tab bawah:
  - **Pesanan**: Baru / Siap / Diambil, bukti bayaran, WhatsApp customer, batal atau padam
  - **Jualan**: laporan harian, mingguan dan bulanan; eksport gambar, PDF dan Excel
  - **Club**: terima cop, tambah cop terus, hadiah, log, senarai ahli, Excel ahli, staf
  - **Menu**: nama, kategori, penerangan, harga, "Dapat cop / Tiada cop", butang Habis
- **Tetapan kedai** (owner sahaja): waktu buka/tutup automatik dan hari cuti, pengumuman, banner, nombor WhatsApp, lokasi Google Maps.
- Suis buka/tutup kedai secara manual: berkuat kuasa sehingga waktu jadual seterusnya.
- Boleh dipasang sebagai app di telefon: butang **📲 Pasang App**, atau menu browser → "Add to Home screen". Ikon app ialah huruf "D".

## F. Data dan storan (dalam akaun Google adik owner)

- Google Sheet **"Pesanan DYNUMPH (Rekod)"**, tab "Pesanan". Dibuat sendiri pada order pertama.
- Folder Drive **"Bukti Pembayaran DYNUMPH"** untuk gambar resit. Dibuat sendiri dan kekal **peribadi**.
- Gambar resit dikecilkan dalam telefon (1280px, JPEG 0.7, kira-kira 0.2MB setiap satu).
- No. pesanan bermula `DYN-` (contoh `DYN-1212-0001`).

## G. Fail dalam repo

| Fail | Guna |
|---|---|
| `index.html` | Laman order |
| `chop.html` | Laman cop di kedai |
| `admin.html` | App admin (PWA) |
| `kad.js`, `kad.css` | Kad DYNUMPH Club (dikongsi laman order dan laman cop) |
| `config.js` | `API_URL` Apps Script DYNUMPH |
| `sw.js`, `admin.webmanifest` | Service worker (cache `dyn-admin-v1`) dan manifest app |
| `apps-script/Code.gs` | Kod backend. Salin ke Apps Script bila ada perubahan |
| `kemaskini.html`, `salin-kod.html` | Panduan salin kod dan deploy |
| `lib/` | exceljs, html2canvas, jsPDF |
| `img/` | `wordmark.png` (logo tulisan), `logo-clear.png` dan `logo.png` (huruf D), `icon.png`, ikon app 192/512, `banner.jpg`, `duitnow-qr.jpg` |

- Warna: hijau gelap `#012e07` dan oren `#ff6f12`.
- Semua kunci simpanan telefon bermula `dyn_` (contoh `dyn_pin`, `dyn_cust`, `dyn_banner`), dan cache bermula `dyn-`.

## H. Cara ubah sesuatu

1. **Teks, warna atau laman** (`index.html`, `admin.html`, `chop.html`, `kad.js`): ubah, commit, dan push ke `main`. GitHub Pages kemas kini dalam 1 hingga 2 minit.
   Telefon mungkin simpan versi lama sehingga 10 minit.
2. **Backend** (`apps-script/Code.gs`): selepas push, kod mesti disalin ke Apps Script dalam akaun adik, kemudian:
   Deploy → **Manage deployments** → ✏️ edit → Version: **New version** → Deploy.
   Jangan buat "New deployment", sebab URL akan berubah dan `config.js` perlu ditukar.
3. **Menu dan harga**: tak perlu ubah kod. Guna tab Menu dalam app. Sebaiknya ubah semasa kedai tutup.
4. **Hadiah 12 cop**: ubah `HADIAH` dalam `kad.js` DAN `admin.html`.

## I. Poster QR (A4, PDF + PNG)

- **Poster ORDER**: QR ke https://dynumph.github.io/
- **Poster COP**: QR ke https://dynumph.github.io/chop.html (12 cop = 1 minuman percuma, tahap kad)
- Kedua-duanya dah diserahkan kepada owner. Jika link berubah, poster perlu dibuat semula.

## J. Sejarah ringkas

- 12 Dis 2026: sistem disalin dari GSB dan dijenamakan semula. Apps Script versi 1 deploy dalam akaun adik.
  Repo dipindah dari `shaifulyusri/dynumph` ke organisasi `dynumph` dan dinamakan `dynumph.github.io`.
  Laman live di https://dynumph.github.io/.

## K. Perkara belum siap / perlu diingat

- Claude perlukan **GitHub App Claude** dipasang pada organisasi `dynumph` untuk push dari sesi cloud:
  https://github.com/apps/claude/installations/select_target → pilih `dynumph` → beri akses kepada repo `dynumph.github.io`.
- Order ujian sebenar dari telefon: pastikan Sheet dan folder resit terbina dalam Drive adik.
- Logo atas laman order (tulisan oren) berbeza gaya dengan logo dalam banner (tulisan hijau). Owner pilih kekalkan saiz kecil (Contoh A).
