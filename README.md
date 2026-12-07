# Jaket-Berita — Piket Online

Aplikasi web statis satu berkas (`index.html`) untuk piket monitoring
berita Kemhan/TNI, dibuat dari nol menggantikan tampilan lama
Bank-Best di repo `Jaket-Berita/JAKET-BERITA`.

## Fitur

- Jam WIB berjalan dan jadwal piket 06.00–08.00 esok harinya.
- Tiga format laporan:
  - Sore 08.00–18.00 khusus media online ke Karo Infohan.
  - WhatsApp 06.00–21.00 gabungan elektronik/online/e-paper.
  - Pagi gabungan 08.00–06.00 esoknya ke Kabag Opini.
- Nama Pawas dan petugas piket **diinput manual**, tidak diisi dari
  contoh.
- Tombol pencarian berita per kata kunci (Kemhan, TNI, Menhan,
  Wamenhan, Karo Infohan, Panglima TNI, dll.).
- Tempel banyak tautan sekaligus: klasifikasi otomatis Media Online
  Nasional/Amatir/Media Sosial, deduplikasi, pengelompokan per isu.
- Berita yang tidak masuk isu khusus masuk kelompok gabungan
  **Berita Kemhan-TNI**.
- Formulir Berita TV dan running text per stasiun dan jam tayang.
- Formulir e-paper dan media sosial.
- Judul berita menonjol dipilihkan sistem dengan prioritas
  **Menhan → Wamenhan → Karo Infohan**, lalu isu terbanyak; hasil
  pilihan tetap bisa diubah manual.
- Draf analisa dan saran dari data berita, tetap bisa disunting.
- Hasil laporan bisa disalin ke WhatsApp atau diunduh sebagai .txt.
- Data tersimpan di browser (localStorage).

## Cara pakai di GitHub Pages

Unggah `index.html` ini ke root repo `Jaket-Berita/JAKET-BERITA`
menggantikan `index.html` lama, lalu aktifkan GitHub Pages dari
branch utama. Folder `js/` lama aplikasi Bank-Best dapat dihapus
setelah tampilan baru terverifikasi.
