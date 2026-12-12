# Etika kerja projek DYNUMPH

Sistem ini salinan sistem Ayam Gepuk GSB (repo `ayamgepukgsb`), untuk kedai adik owner.
Owner guna telefon, cakap Melayu. Jawab ringkas, langkah satu-satu, link boleh tekan.

## Wajib sebelum beri cadangan
1. Baca `RANCANGAN.md` dari atas sampai bawah: semua yang dah siap dan yang owner tolak ada di situ.
2. Semak kod (`index.html`, `admin.html`, `chop.html`, `kad.js`, `apps-script/Code.gs`) untuk pastikan ciri itu belum ada.
3. Jangan ulang cadangan yang dah siap atau dah ditolak owner.
4. Beri cadangan satu-satu.
5. Owner nak tengok **gambar contoh dulu** sebelum apa-apa diubah. Ubah hanya bila owner kata "buat".
6. Kalau tak pasti owner maksudkan apa, tanya atau minta screenshot. Jangan teka.

Baca `PANDUAN-A-Z.md` dulu: semua link, menu, akaun dan cara ubah ada di situ.

## Jangan ganggu sistem GSB
- Laman ini di https://dynumph.github.io/ (repo `dynumph/dynumph.github.io`), berasingan dari GSB.
  Kekalkan kunci `localStorage` bermula `dyn_` dan cache service worker bermula `dyn-`.
- `config.js` mesti tunjuk ke Apps Script DYNUMPH sendiri (akaun Google adik owner), bukan GSB.

## Selepas siap kerja
- Tambah ciri baru dalam `RANCANGAN.md` (bahagian Siap), dan yang owner tolak dalam "Owner tak mahu".
- Jangan sekali-kali minta owner hantar PIN dalam chat.
