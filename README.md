# Jaket-Berita — Piket Online

Aplikasi web statis (`index.html` + halaman `admin.html` khusus
Administrator) untuk piket monitoring
berita Kemhan/TNI, dibuat dari nol menggantikan tampilan lama
Bank-Best di repo `Jaket-Berita/JAKET-BERITA`.

Nama aplikasi piket tetap **Jaket-Berita**. Bagian laporan dan
infografisnya memakai nama:

**DMI (Defense Media Insight)**
**Dek M Insight**

Nama bertumpuk itu tampil di kepala aplikasi, bagian laporan dan
hasil laporan/infografis, sampul infografis PDF, dan infografis PNG.
Semua tulisan Jaket-Berita di dalam bagian laporan/infografis
(termasuk infografis PNG dan nama berkas unduhannya) diganti
Dek M Insight / DMI (Defense Media Insight); judul aplikasi, menu,
tautan, dan nama repo GitHub tetap Jaket-Berita.

## Fitur

- Jam WIB berjalan dan jadwal piket 06.00–08.00 esok harinya.
- Tiga format laporan baru 18 Desember 2026 (versi 2026.12.18-dmi-dek-m-insight),
  mengikuti contoh Bang Best produk pertama Defense Media Insight (DMI)
  dari Digivla:
  - **LAPORAN 1 (Online & Medsos)** 08.00–18.00, selamat sore ke Karo
    Infohan, beserta infografis PDF.
  - **LAPORAN 2 (Online & Medsos)** 18.00–21.00, selamat malam ke Karo
    Infohan, beserta infografis PDF.
  - **LAPORAN 3 (Elektronik, Online, Medsos, E-Paper)** 08.00–06.00
    esoknya, selamat pagi ke Kabag Opini: rangkuman dan saran, juga
    berinfografis lengkap timeline media elektronik dan analisis e-paper.
  - Teks mengikuti pola redaksi contoh: komposisi bahan, isu dominan,
    tonalitas persen, pemberitaan Kemhan-TNI, nuansa negatif, platform
    media sosial dominan (Laporan 1); artikel dan tonalitas, isu
    terbanyak, isu menonjol, isu berisiko, penguatan komunikasi publik
    (Laporan 2); dua isu utama, risiko, hitungan entri dan tautan unik,
    saran dua paragraf (Laporan 3). Angka dihitung dari bahan dalam
    rentang laporan saja; nama Pawas/petugas input manual.
  - Pengaturan tanggal & jam tepat di atas tombol Laporan 1/2/3:
    Tanggal laporan, Jam mulai, Jam selesai, Tanggal selesai, plus
    panel hijau rentang aktif (mis. 17 Desember 2026 pukul
    08.00–18.00 WIB). Klik tanggal 17 menyaring otomatis hanya
    berita tanggal 17 sesuai jam terpilih. Jam bawaan Laporan 1
    08.00–18.00, Laporan 2 18.00–21.00, Laporan 3 08.00–06.00
    esoknya; bila jam diubah pengguna, preset yang diklik memakai
    jam pilihan itu (teks laporan dan infografis menyebut periode
    tanggal + jam pilihan persis), tombol Pakai jam bawaan laporan
    mengembalikan jam bawaan. Ganti tanggal/jam memuat ulang
    database dengan parameter dari/sampai persis rentang baru dan
    mengeluarkan berita di luar rentang.
  - **Anti-lawas:** hanya item dengan tanggal + jam terbit/tayang di
    dalam rentang laporan terpilih yang masuk hitungan, rangkuman,
    dan infografis. Pemuatan berita dari database mengirim parameter
    `dari`/`sampai` persis rentang itu ke API (API hanya mengembalikan
    1000 baris pertama, jadi tanpa rentang berita hari ini kalah oleh
    berita lama dan laporan kosong), lalu aplikasi memeriksa ulang
    tanggal + jam tiap item di klien;
    item lawas/di luar rentang dan tanpa tanggal dilewati dengan
    pemberitahuan jumlahnya di bagian 8. Laporan otomatis satu klik
    mulai dari bersih (state lama dikosongkan), mengganti
    format/tanggal/jam mengeluarkan item di luar rentang baru dan
    memuat ulang database pada rentang itu,
    dan jalur masukkan tercentang memeriksa ulang tanggalnya. Item
    manual tanpa tanggal ditandai `manualSengaja` dan hanya dipakai
    manual, tidak ikut laporan otomatis.
- Nama Pawas dan petugas piket **diinput manual**, tidak diisi dari
  contoh.
- Tombol pencarian berita per kata kunci hasil bedah infografis
  DMI Digivla, berkelompok: **inti Kemhan-TNI** (Kemhan,
  Kementerian Pertahanan, Menhan, Sjafrie Sjamsoeddin, Wamenhan,
  Karo/Biro Infohan, TNI, Panglima TNI, Mabes TNI, TNI AD/AL/AU,
  Kasad/Kasal/Kasau, Kababinkum TNI, Asrenum Panglima TNI,
  Yonif TP, Babinsa, Kodam/Korem/Kodim), **tematik pertahanan**
  (alutsista, Komcad, disiplin/oknum TNI, ketahanan pangan,
  bantuan kemanusiaan, karya bakti, TMMD, Papua/Wamena TNI,
  industri dan kerja sama pertahanan, S-400/F-35 Indonesia,
  Palestina Menhan, pengamanan Nataru TNI), dan **isu nasional
  pendukung** frasa persis (korupsi motor listrik BGN, kasus
  makar Prabowo, pengamanan/angkutan Nataru, dll.). Kata umum
  seperti Papua/Natal/korupsi tidak dicari berdiri sendiri.
- Tempel banyak tautan sekaligus: klasifikasi otomatis Media Online
  Nasional/Amatir/Media Sosial, deduplikasi, pengelompokan per isu.
  Berita dianggap duplikat hanya bila **judul, media, dan tautan
  sama persis**; tautan berbeda tidak dianggap sama, berlaku di
  tempel manual, memasukkan dari database, dan pengambilan RSS
  otomatis ke tab Berita.
- Kategori Nasional/Amatir ditentukan dari domain media di tab
  **SumberMedia** spreadsheet: media **Tier 1 dan Tier 2** masuk
  **Nasional**, situs resmi `.go.id`/`.mil.id` juga Nasional, media
  sosial masuk Media Sosial, dan domain lain yang tidak dikenal
  masuk **Amatir**. Daftar yang sama dipakai aplikasi untuk tempel
  tautan manual.
- Berita yang tidak masuk isu khusus masuk kelompok gabungan
  **Berita Kemhan-TNI**.
- Formulir Berita TV dan running text per stasiun dan jam tayang.
- E-paper otomatis: e-paper/koran digital publik relevan Kemhan/TNI
  dicari berkala (sekitar sekali per jam) dan lewat tombol **Cari
  e-paper otomatis** di bagian 6, disimpan di tab **Epaper** database,
  bisa dimuat, dicentang, dimasukkan ke data Laporan 3,
  dan ditandai dipilih/ditolak/baru. Formulir manual e-paper dan
  media sosial tetap ada. E-paper berlangganan tidak diakali; hanya
  judul/tautan publik yang diambil.
- Media sosial otomatis: unggahan publik Instagram, Facebook,
  Twitter (X), Youtube, dan TikTok yang relevan Kemhan/TNI dicari
  berkala (sekitar sekali per jam) dan lewat tombol **Cari media
  sosial otomatis** di bagian 6, disimpan di tab **MediaSosial**
  database, bisa dimuat, dicentang, dimasukkan ke laporan (dihitung
  dalam uraian Laporan 1/2/3 dan infografis Laporan 1/2, tanpa dobel), dan ditandai
  dipilih/ditolak/baru. Hanya unggahan
  publik yang terindeks yang diambil; login/paywall/privasi
  Instagram/Facebook/X/TikTok tidak diakali.
- Judul berita menonjol dipilihkan sistem dengan prioritas
  **Menhan → Wamenhan → Karo Infohan**, lalu isu terbanyak; hasil
  pilihan tetap bisa diubah manual.
- Uraian rangkuman otomatis dari data berita (jumlah kanal, isu dominan,
  berita menonjol), tetap bisa disunting; saran otomatis hanya Laporan 3.
- Infografis untuk **Laporan 1, 2, dan 3** persis contoh DMI Digivla
  Bang Best (18 Desember 2026): tombol **Buat Infografis (PDF)**
  membuka infografis multi-halaman A4 mendatar hijau gelap/merah/
  kuning — sampul foto penuh ditujukan kepada Yth. Kepala Biro
  Infohan Setjen Kemhan, Ringkasan Eksekutif 01/02/03, Lanskap
  Bahan Monitoring Media (total bahan, URL unik, distribusi sumber,
  donat komposisi), Peta Isu Strategis (batang isu + dominansi),
  Berita Menonjol; Laporan 1 ditambah Analisis Tren dan Implikasi
  Media Sosial (donat platform); Laporan 2/3 ditambah Isu Strategis
  1-3, Isu Lainnya & Dinamika Reputasi, Matriks Sentimen dan Risiko
  Komunikasi (plot urgensi/dampak), Kesimpulan; Laporan 3 ditambah
  Timeline Publikasi Media Elektronik, Analisis Isi Utama Media
  Elektronik, Analisis Media Cetak dan E-Paper. Lampiran berbentuk
  tabel No/Judul/Media/Tanggal/URL 10 baris per halaman bernomor
  urut: **A Media Online Nasional, B Media Online Lainnya, C Media
  Sosial** untuk Laporan 1/2/3, Laporan 3 ditambah **D Media
  Elektronik (TV & Radio)** dan **E E-Paper / Media Cetak**. Seluruh
  isi dari berita sesuai tanggal dan jam yang dipilih (anti-lawas);
  kanal kosong disebut belum ada bahan, tidak dikarang. Isu
  dibentuk dari klaster judul bahan terpilih; tonalitas Digivla
  dikoreksi konteks (penyelamatan/bantuan TNI positif, perkara
  oknum tetap negatif) dan bukan sentimen publik. Sampul memakai
  foto kegiatan menonjol terpilih (prioritas Menhan, Wamenhan, Karo
  Infohan) dari kolom gambar database, screenshot TV, atau og:image
  tautan terpilih; bila tidak ada tampil panel logo Kemhan. Ada
  tombol **Cetak / Simpan PDF** di jendela infografis dan
  **Infografis Gambar (PNG)** sebagai pilihan lain.
- Hasil laporan bisa disalin ke WhatsApp, diunduh sebagai .txt, atau
  dibuka di jendela cetak rapi lewat **Unduh PDF laporan** untuk
  disimpan sebagai PDF dari browser/HP.
- Data tersimpan di browser (localStorage).

## Cara pakai di GitHub Pages

Unggah `index.html` ini ke root repo `Jaket-Berita/JAKET-BERITA`
menggantikan `index.html` lama, lalu aktifkan GitHub Pages dari
branch utama. Folder `js/` lama aplikasi Bank-Best dapat dihapus
setelah tampilan baru terverifikasi.

## Database Google Spreadsheet

Berita online diambil otomatis tiap 15 menit oleh Google Apps Script
ke spreadsheet "Piket Online - Database Jaket-Berita". Di aplikasi,
buka bagian **2. Database Berita (Google Spreadsheet)**:

1. URL API sudah terisi bawaan.
2. Isi **token API** pada kolom password. Token tidak ditulis di
   repo/aplikasi; token hanya tersimpan di localStorage browser
   petugas yang memasukkannya.
3. Klik **Muat berita dari database**, saring menurut status,
   pencarian, dan pengaturan tanggal & jam laporan di bagian 1
   (panel di atas tombol Laporan 1/2/3) bila pimpinan meminta
   berita tanggal/jam tertentu.
4. Centang berita, lalu ketik **Judul Berita / kelompok isu tujuan**
   secara manual (misalnya "Menhan ke Wamena") atau pilih judul yang
   sudah ada dari daftar, kemudian klik **Masukkan tercentang ke
   Judul Berita ini**: berita ditandai dipilih, kelompok isunya
   tersimpan ke database, dan langsung masuk penyusun laporan.
   Kelompok isu/status/tanda menonjol per berita tetap bisa diatur
   dan disimpan dengan tombol **Simpan kelompok/status**, atau klik
   **Masukkan tercentang ke laporan** untuk memasukkan apa adanya.
   Di tiap berita juga ada kolom **Judul Berita tujuan** dengan tombol
   **Masukkan ke Judul Berita ini**: ketik judul baru (misalnya
   "Menhan ke…") atau pilih judul yang sudah ada, lalu klik tombol
   itu untuk memasukkan berita tersebut saja. Berita yang judulnya
   tidak diubah otomatis masuk kelompok **Berita Kemhan-TNI**.
5. Setelah laporan terbentuk, **Simpan laporan ke database**
   menyimpannya sebagai draf di tab Laporan.

## Bahan Digivla (tonalitas, isi artikel)

Bahan Digivla (export CSV Formal Media: Tanggal, Kategori, Judul,
Media, Halaman, Tonalitas Positif/Netral/Negatif, Jurnalis,
Tipe media, Tautan, Isi artikel — tanpa foto/reach) disimpan di tab
**Berita A:U**: kolom lama A:O tetap, kolom baru **P:U**
(`tonalitas`, `kategori_digivla`, `jurnalis`, `tipe_media`,
`isi_artikel`, `gambar`) menampung field Digivla; `gambar` diisi
dari og:image tautan/screenshot karena export tidak membawa foto.
Backend Apps Script memastikan header P:U ada (`setupPemicu()`, API
`berita`, `updateBerita`) tanpa menggeser kolom lama, API `berita`
mengembalikan field itu (tonalitas baris lama dibaca dari catatan
"Sumber: Digivla; tonalitas X; ..." bila kolom P masih kosong), dan
`updateBerita` boleh mengubah field P:U. Aplikasi membawa field itu
ke state laporan dan menandai badge "Digivla · tonalitas ..." di
daftar database. **Perlu deploy backend versi baru** (tempel kode,
jalankan `setupPemicu()` sekali, buat versi deployment baru pada
deployment yang sama) agar kolom P:U aktif di API; sebelum deploy,
infografis tetap membaca tonalitas dari catatan lama. Panduan
penarikan lengkap ada di berkas internal
`digivla-field-infografis.md` (folder hidden_files goal Piket
Online): pemetaan field CSV → kolom A:U, tonalitas jangan hanya di
catatan, foto dari og:image/screenshot, anti-lawas tanggal + jam.

## Arsip PDF + clear bulanan otomatis

Agar Spreadsheet tidak makin berat, Apps Script menjalankan arsip
bulanan setiap **tanggal 1 sekitar pukul 01.00 WIB**:

1. Berita dan laporan bulan sebelumnya diarsipkan menjadi **PDF**
   (ringkasan, tabel berita, daftar laporan) dan **CSV** cadangan
   berisi semua kolom Berita, disimpan di Google Drive folder
   **Arsip Piket Online/YYYY-MM** dan dicatat di tab **Arsip**.
2. Setelah PDF dan CSV berhasil dibuat, baris Berita bulan itu dan
   yang lebih lama **dibersihkan** dari tab Berita. Berita 3 hari
   terakhir tidak pernah ikut terhapus; sisanya ikut terarsip dan
   ter-clear pada bulan berikutnya. Tab Laporan tidak dihapus.
3. Di aplikasi, bagian **9. Arsip bulanan** menampilkan daftar arsip
   beserta tautan unduh PDF/CSV, dan tombol **Buat arsip uji (tanpa
   clear)** membuat PDF+CSV bulan berjalan tanpa menghapus data.

## Login, reset kata sandi, dan kelola akun

Aplikasi sekarang memakai akun petugas:

1. Buka aplikasi, masuk dengan **username dan kata sandi** pada layar
   login. **Login otomatis:** sesi berlaku 365 hari dan tersimpan di
   browser perangkat ini, jadi berikutnya aplikasi langsung masuk
   tanpa ketik ulang. Kata sandi tidak disimpan; yang tersimpan token
   sesi (di server hanya hash-nya). Klik **Keluar** untuk mencabut
   sesi; akun yang dinonaktifkan Administrator otomatis ditolak.
2. Akun baru (termasuk Administrator awal `bangbest`) wajib mengganti
   kata sandi awal saat login pertama.
3. Lupa kata sandi: klik **Lupa kata sandi?**, isi username atau email
   terdaftar, lalu buka tautan reset yang dikirim ke email. Tautan
   berlaku 1 jam dan hanya bisa dipakai sekali.
4. **Administrator** melihat tombol **Kelola akun** di halaman utama
   yang membuka halaman terpisah `admin.html`
   (https://jaket-berita.github.io/JAKET-BERITA/admin.html) untuk
   membuat akun petugas, mengubah nama/email/peran, mengaktifkan atau
   menonaktifkan akun, dan mereset kata sandi pengguna. Petugas biasa
   tidak melihat tombol ini dan ditolak di halaman admin. Administrator
   tidak bisa menonaktifkan dirinya sendiri atau Administrator aktif
   terakhir.
5. **Kata sandi lama tidak bisa dilihat siapa pun**, termasuk
   Administrator, karena tersimpan sebagai hash. Kolom kata sandi di
   halaman admin selalu kosong dan hanya untuk membuat akun baru atau
   mereset ke kata sandi baru.
6. Kata sandi tidak disimpan polos di Spreadsheet: yang tersimpan
   hanya salt dan hash SHA-256 beriterasi di tab **Pengguna**; token
   sesi dan token reset juga hanya disimpan hash-nya (tab **Sesi**).
7. Token API lama tetap diterima sebagai jalan masuk cadangan di
   bagian 2, tetapi petugas sehari-hari cukup login dengan akunnya.
8. **Login otomatis untuk semua petugas:** cukup login biasa sekali;
   sesi 365 hari tersimpan di browser perangkat itu sehingga aplikasi
   berikutnya langsung masuk tanpa ketik ulang dan tanpa kode apa pun.
   Klik **Keluar** untuk menghapus sesi, misalnya di perangkat bersama.

## Tanya Dek M

Di halaman utama ada tombol melayang **💬 Tanya Dek M** (juga di bilah
pengguna) yang membuka panel chat bantuan seputar aplikasi:

1. Klik pertanyaan cepat atau ketik pertanyaan, misalnya cara
   memasukkan berita ke laporan, membuat judul berita dan kelompok
   isu (contoh kelompok "Kemhan - TNI", judul "Menhan ke Wamena"),
   atur tanggal dan jam laporan, lupa kata sandi, arsip PDF, atau kelola akun. Dek M
   menjawab langsung dari basis pengetahuan aplikasi.
2. Judul berita dan kelompok isu tiap berita di bagian **4. Berita
   online** bisa diedit langsung pada kolomnya; perubahan tersimpan
   otomatis di browser dan dipakai saat **Buat laporan** serta
   kandidat berita menonjol.
3. Bila pertanyaan belum terjawab, klik **Kirim pertanyaan ke Dek M**.
   Pertanyaan tersimpan di tab **Pertanyaan** database dan dijawab
   Administrator dari bagian **Pertanyaan ke Dek M** di `admin.html`;
   jawabannya tampil kembali di panel lewat tombol **Pertanyaan saya**.
   Mengirim dan melihat pertanyaan wajib login dengan akun petugas.

## Database TV (Vidio + YouTube resmi)

Hasil pengambilan berita TV terjadwal pukul **06.00, 10.00, 14.00,
18.00, dan 20.00 WIB** dari Vidio (TVOne, SCTV, Garuda TV, Metro TV
teruji bisa diputar; TVRI, RCTI, dan iNews TV memakai cadangan kanal
YouTube resmi bila Vidio membatasi tayangan) tersimpan di tab
**BeritaTV** database, termasuk contoh running text pada jam
pemeriksaan. Rancangan lengkapnya ada di `jadwal-tv.md` pada folder
proyek.

Di aplikasi, bagian **5. Media elektronik / TV**:

1. Klik **Muat berita TV dari database** untuk melihat hasil
   pengambilan (stasiun, jam tayang, jenis berita/running text,
   judul/teks, program, dan sumber Vidio/YouTube). Filter tanggal dan jam laporan
   di bagian 1 ikut berlaku bila diisi.
2. Centang item yang mau dipakai, lalu **Masukkan TV tercentang ke
   laporan**; yang dobel dengan catatan TV yang sudah ada otomatis
   dilewati, dan item bertanda menonjol mengisi kolom Berita
   menonjol.
3. Status item bisa ditandai **dipilih/ditolak** dan tersimpan balik
   ke tab BeritaTV. Formulir isi manual berita TV dan running text
   tetap tersedia di bagian yang sama.

## Absensi Apel Pagi

Menu tambahan **Absensi Apel Pagi** (`absensi.html`, tombol hijau di
bilah atas aplikasi utama) mengelola kehadiran apel Biro Infohan:
total kuat, hadir/tidak hadir, persen kehadiran, cari personel,
saringan per bagian dan status, ketuk personel untuk ubah status,
tambah/impor personel (satu baris `Nama | Bagian`), laporan WA siap
salin, dan riwayat tersimpan di browser petugas.
