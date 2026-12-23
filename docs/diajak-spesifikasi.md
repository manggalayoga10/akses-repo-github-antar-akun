# Diajak — Spesifikasi Logika Bisnis & Alur Navigasi

Diambil dari prototipe HTML `Diajak_2.html` (versi terakhir yang kamu unggah) pada 22 Des 2026.
Isinya hanya logika dan alur. Tampilan tidak dibahas: semua tampilan mengikuti **Aturan Keras Desain & Token Konsistensi v2**.

Tanda di dokumen ini:
- **[KONFLIK]**: aturan di prototipe saling bertentangan. Perlu keputusanmu sebelum dibangun.
- **[CATATAN]**: perilaku khusus prototipe (data contoh, simulasi). Jangan dibawa ke aplikasi asli.

---

## 1. Istilah

| Istilah | Arti |
|---|---|
| **Diajak** | Mode peserta: mencari dan mengikuti aktivitas. Ini juga nama aplikasinya. |
| **Ajak** | Mode penyelenggara (kreator): membuat dan mengelola aktivitas. |
| **Aktivitas** | Acara yang dibuat penyelenggara. Bisa punya satu atau beberapa tanggal. |
| **Tag** | Tiket peserta. Satu pesanan bisa berisi 1–4 tag, dan tiap tag punya kode check-in sendiri. |
| **Jejak** | Ulasan peserta setelah aktivitas selesai: bintang 1–5, teks, dan maksimal 4 foto. |
| **Teman** | Sebutan untuk peserta lain atau calon peserta. |
| **Saldo / Dompet** | Pendapatan penyelenggara yang sudah cair dan bisa ditarik. |

---

## 2. Model data

### 2.1 Aktivitas
| Field | Tipe | Keterangan |
|---|---|---|
| id | String/Int | |
| kategori | List<Kategori> | Minimal 1. Pilihannya: Wisata, Kebugaran, Kuliner, Hiburan, Edukasi, Karier, Sosial, Gaya Hidup. |
| judul | String | Wajib. |
| deskripsi | String | Opsional. |
| foto | List<Foto> | Minimal 3 saat dibuat. Ada indeks foto sampul. |
| lokasi | nama + lat/lng | Wajib. Titik kumpul dipilih lewat pin di peta. |
| tanggal | List<LocalDate> | Minimal 1. Satu aktivitas bisa punya banyak tanggal. |
| jamMulai, jamSelesai | LocalTime | jamSelesai harus setelah jamMulai. |
| kuota | Int per tanggal | Harus > 0. Kuota tiap tanggal boleh berbeda. |
| termasuk | List<String> | Contoh: Medali, Matras, Makan siang. Bisa ditambah sendiri. |
| harga | Int (Rupiah) | 0 = Gratis. |
| terisi | Int | Jumlah peserta aktif. |
| rating, jumlahJejak | | Dihitung dari Jejak. |
| penyelenggara | User | |
| status | enum | Lihat 3.1. |
| pengaturanLanjutan | objek | Lihat 2.5. |

### 2.2 Pesanan (booking) milik peserta
| Field | Keterangan |
|---|---|
| aktivitasId, tanggalTerpilih | Untuk aktivitas multi-tanggal, sesinya terikat ke tanggal yang dipilih. Default: tanggal terdekat yang belum lewat. |
| qty | 1–4. Batasnya `min(4, sisa kuota)`. |
| namaPemesan, telepon | Wajib. Telepon minimal 9 digit. |
| tags | List: {nama, kode}. Kode berformat `DJK-XXXXXX` (6 karakter alfanumerik huruf besar). Tag 2–4 untuk teman yang ikut didaftarkan. |
| pembayaran | subtotal = harga × qty; diskon (kode promo, dalam %); biaya layanan; add-on; metode; waktu; no. transaksi `D-xxxxxxxx`. |

### 2.3 Status peserta (satu baris per tag)
| Kode | Nama | Tab di halaman Peserta |
|---|---|---|
| 0 | Nunggu (menunggu persetujuan) | Nunggu |
| 1 / 2 | Diterima | Diterima |
| 3 | Hadir (sudah check-in, jam check-in dicatat) | Hadir |
| 9 | Batal | Batal |

**[CATATAN]** Prototipe memakai dua kode untuk "Diterima": 1 dari tombol Terima satu-satu, 2 dari "Terima semua". Di Android cukup satu status, DITERIMA.

**Alasan batal (status 9)**, dipakai untuk teks dan untuk aturan refund:
| Alasan | Teks untuk peserta | Refund |
|---|---|---|
| Aktivitas dibatalkan penyelenggara | "Penyelenggara membatalkan aktivitas ini." | Penuh |
| Pilih refund karena jadwal berubah | "Kamu memilih refund karena jadwal berubah." | Penuh |
| Batal sendiri ≥ H-2 | "Kamu membatalkan pendaftaran." | Penuh |
| Batal sendiri < H-2 (hangus) | "Kamu membatalkan lewat H-2, dana tidak dikembalikan." | Tidak. Dianggap tidak hadir. |
| Tidak dijawab sampai batas waktu | "Penyelenggara tidak menjawab sampai batas waktu." | Penuh |
| Ditolak | "Penyelenggara belum bisa menerimamu kali ini." | Penuh |

### 2.4 Metode pembayaran (akun peserta)
- E-wallet tersambung: GoPay, OVO, DANA, ShopeePay. Disimpan dengan nomor HP.
- Kartu: merek, 4 digit terakhir, Debit/Kredit, masa berlaku. **Nomor kartu tidak disimpan penuh.**
- Selalu tersedia tanpa disimpan: QRIS, Transfer bank (Virtual Account BCA/BNI/BRI/Mandiri), E-wallet sekali bayar.
- Satu metode bisa dijadikan **metode utama**. Metode utama terpilih otomatis dan tampil paling atas saat bayar.
- Memutuskan e-wallet atau menghapus kartu membuang datanya dari akun.

### 2.5 Pengaturan lanjutan aktivitas (penyelenggara)
| Grup | Isi |
|---|---|
| Label | Daftar label. Label ikut dicari. |
| Waktu tambahan | Zona waktu (WIB/WITA/WIT), tanggal selesai, jam berakhir (untuk aktivitas lebih dari satu hari), nama lokasi. |
| Batas dan antrean | Batas akhir pendaftaran (switch, tanggal, dan jam tutup); **Permintaan untuk bergabung** (switch: peserta perlu disetujui dulu); Daftar tunggu (switch); Jumlah minimal peserta, termasuk penyelenggara; Batalkan otomatis kalau jumlah minimal tidak tercapai. |
| Aturan teman | Daftar bareng; Kirim tempat ke orang lain; Nonaktifkan keluar; Izinkan jadwal ulang; Tampilkan daftar teman ke publik. |
| Formulir pendaftaran | Pilih data yang wajib diisi peserta: Instagram, Tanggal lahir, Gender, Kota domisili, Berat, Tinggi, Alamat, Golongan darah, Kontak darurat, Kartu identitas, Ukuran sepatu, Kewarganegaraan. Bisa menambah pertanyaan sendiri (format "Pertanyaan: pilihan1, pilihan2"). Switch: isi otomatis dari jawaban sebelumnya; data hanya untuk satu orang saat daftar bareng. |
| Add-on | Nama, deskripsi, harga (0 = gratis), stok (kosong = bebas). |
| Diskon dan promo | Diskon grup (minimal jumlah teman, potongan %); Promo teman baru (Ikuti akun / Aktif / Nonaktif); Afiliasi (komisi %, dibayar setelah aktivitas selesai). |
| Fee dan invoice | Fee wajib di luar harga tiket, sekali per pesanan (nama + jumlah); Kirim invoice ke peserta lewat email/WhatsApp, Rp1.500 per transaksi. |
| Staf | Nama atau nomor HP. Staf membantu check-in dan mengelola peserta. |
| Posting | Tampil ke: Publik / Hanya undangan. Ada juga pilihan privat (hanya lewat tautan, tidak tampil di pencarian). |
| Template | Simpan pengaturan sebagai template untuk ajakan berikutnya. |
| Check-in | Jendela check-in dibuka 30 menit / 1 / 2 / 3 jam sebelum mulai. Default 2 jam. |

### 2.6 Dokumen penyelenggara
KTP + buku tabungan: nama bank, nomor rekening (maksimal 16 digit), nama pemilik rekening.
- **Wajib** untuk aktivitas berbayar dan untuk tarik saldo.
- Nama pemilik rekening harus sama dengan nama di KTP.

---

## 3. Aturan bisnis

### 3.1 Status aktivitas (sisi penyelenggara)
| Status | Kondisi |
|---|---|
| Aktif | Default. Bisa diberi label "Hari ini" kalau berlangsung hari ini. |
| Dijeda | Dijeda manual, **atau** aktivitas berbayar sementara dokumen belum lengkap (otomatis). |
| Selesai | Semua tanggal sudah lewat. |
| Dibatalkan | Dibatalkan penyelenggara. Final, tidak bisa dibuka lagi. |

- Melanjutkan aktivitas yang dijeda ditolak kalau semua tanggalnya sudah lewat ("Perbarui tanggal dulu supaya bisa dilanjutkan") atau dokumen belum lengkap (muncul gerbang "Dokumen belum lengkap").

### 3.2 Pendaftaran & persetujuan
- Kalau "Permintaan untuk bergabung" mati: peserta langsung Diterima setelah bayar.
- Kalau nyala: peserta masuk Nunggu. Penyelenggara menekan Terima atau Tolak, satu per satu atau "Terima semua".
- Permintaan yang tidak dijawab **dalam 24 jam, atau sampai aktivitas dimulai** (mana yang lebih dulu), batal otomatis dengan alasan "tidak dijawab". Dana kembali penuh.
- Menerima peserta menambah `terisi`.
- Satu pesanan berisi beberapa tag diterima atau ditolak sekaligus sebagai satu grup.

### 3.3 Checkout (peserta)
Langkahnya:
- Berbayar: **Cek dulu → Cara bayar → Bayar**.
- Gratis: **Cek dulu → Siap ikut?**.

1. **Cek dulu**: jumlah tag (1–4; kalau lewat batas muncul toast "Maksimal N tag"), nama tiap tag, nama pemesan, dan telepon. Validasi: nama wajib; telepon minimal 9 digit.
2. **Cara bayar**: pilih metode (urutan di 2.4, metode utama paling atas).
3. **Bayar**: rincian tagihan:
   - Tiket = harga × qty (prototipe juga memisahkan Dewasa/Anak-anak).
   - − Promo = subtotal × % kode promo.
   - \+ Biaya layanan **Rp2.500 per pesanan**, hanya untuk aktivitas berbayar.
   - \+ Add-on / fee penyelenggara.
   - = **Total**.
4. Untuk QRIS, Transfer bank, dan E-wallet muncul layar menunggu pembayaran dengan hitung mundur. Kalau waktu habis: "Waktu habis. Pilih metode lagi".
5. Setelah berhasil:
   - pesanan dan tag dibuat;
   - riwayat pembayaran tercatat;
   - notifikasi "Bukti pembayaran" dikirim;
   - layar tiket (tag) dibuka.

**[KONFLIK]** Batas waktu menunggu bayar di prototipe 15 menit untuk semua metode. Teks Pusat bantuan bilang nomor VA berlaku **24 jam**. Pilih salah satu.

### 3.4 Batal sendiri (peserta)
- Boleh kalau status belum Hadir, belum Batal, belum ada laporan, dan aktivitas belum selesai.
- **H-2 aturannya**: batal paling lambat 2 hari sebelum tanggal mulai → dana kembali penuh. Lewat dari itu → dana hangus dan peserta dianggap tidak hadir.
- Aktivitas gratis: "Tempatmu akan dilepas untuk peserta lain."
- Setelah batal: semua tag dalam pesanan itu jadi Batal, `terisi` dikurangi, dan pesanan dihapus dari daftar aktif.

### 3.5 Pengembalian dana (refund)
Dana kembali **penuh ke metode pembayaran asal dalam 1×24 jam** jika:
- pendaftaran ditolak;
- tidak dijawab sampai batas waktu;
- aktivitas dibatalkan penyelenggara;
- peserta memilih refund saat jadwal diubah;
- peserta batal sendiri ≥ H-2.

Refund hanya berlaku untuk aktivitas berbayar yang tidak hangus.

### 3.6 Check-in
- Jendela check-in: dibuka **X jam sebelum mulai** (pengaturan, default 2 jam) sampai **jam selesai**. Sebelum jendela dibuka: belum bisa. Setelah selesai: tutup.
- Cara check-in: peserta memindai **QR penyelenggara** di lokasi dari halaman tag-nya.
- Penyelenggara bisa "Tandai hadir semua" untuk semua peserta Diterima. Ada konfirmasi dua langkah.
- Yang tidak check-in sampai selesai tercatat **Tidak hadir**.
- Check-in hanya dibuka setelah peserta Diterima.

### 3.7 Progres peserta (di Agenda › Tag)
**Nunggu → Diterima → Hari H → Hadir / Tidak hadir → Selesai**
- Kalau gagal (status 9): **Nunggu → [Ditolak / Batal / Refund / Dibatalkan]**, ditambah teks alasan dan "Dana kembali penuh" kalau berlaku.
- Setelah Selesai dan peserta Hadir: tombol **Tulis jejak** muncul.

### 3.8 Jejak (ulasan)
- Hanya bisa ditulis **setelah aktivitas selesai** dan **peserta tercatat hadir**.
- Isinya bintang 1–5, teks, dan **maksimal 4 foto** (diperkecil ke sisi terpanjang 1000px).
- Bisa diubah ("Ubah jejak").
- Penyelenggara bisa membalas. Peserta dapat notifikasi "balasan kreator".

### 3.9 Melaporkan masalah
- Laporan paling lambat **24 jam setelah aktivitas selesai**.
- Selama laporan diperiksa, dana aktivitas **ditahan** (teks: "Ditahan, ada laporan").
- Profil orang lain juga bisa dilaporkan ("Laporkan profil").

### 3.10 Mengubah aktivitas (penyelenggara)
- Kalau sudah ada peserta, jadwal hanya boleh **dimajukan paling cepat 3 hari dari sekarang**. Kalau lebih cepat dari itu, ditolak dengan sheet "Jadwal belum bisa dimajukan". **Mengundur** jadwal bisa kapan saja.
- Setiap perubahan waktu, tempat, atau harga mengabari peserta. Saat jadwal berubah, tiap peserta memilih **ikut jadwal baru** atau **refund**.
- Mengubah aktivitas jadi gratis **tidak** otomatis mengembalikan dana peserta.

### 3.11 Membatalkan aktivitas (penyelenggara)
- Semua peserta jadi Batal (alasan: dibatalkan penyelenggara) dan mendapat refund penuh.
- `terisi` = 0. Aktivitas ditandai Dibatalkan dan dijeda permanen.
- Pesan sistem dikirim ke grup aktivitas, dan notifikasi "Aktivitas dibatalkan" dikirim ke peserta.
- Kalau jumlah minimal tidak tercapai dan "Batalkan otomatis" nyala: aktivitas batal otomatis dengan aturan yang sama.

### 3.12 Pendapatan & pencairan (penyelenggara)
- Pendapatan per peserta = **harga × 90%** (potongan biaya layanan 10%).
- Yang dihitung: peserta **Diterima atau Hadir** (kehadiran tidak memengaruhi), ditambah peserta yang batal hangus (< H-2).
- Yang tidak dihitung: ditolak, belum dikonfirmasi, refund, dan peserta yang dilaporkan.
- Pendapatan tercatat sejak peserta diterima.
- Status dana per aktivitas, berurutan:
  1. **Tertahan sampai aktivitas selesai**
  2. **Cair dalam N jam/hari**: dana cair ke saldo **24 jam setelah jam selesai di tanggal terakhir**.
  3. **Ditinjau, [alasan]**: dana ditahan dan tidak cair otomatis jika:
     - ada laporan "acara tidak terjadi", atau
     - tidak ada satu pun peserta check-in, atau
     - jadwal pernah diubah dan check-in **di bawah 30%** dari peserta yang dihitung.
  4. **Masuk saldo**
  5. **Sudah ditarik**
  6. Aktivitas dibatalkan: "Dibatalkan, dana kembali ke peserta".
- Laporan riwayat pendapatan dibagi Harian (7 hari terakhir) dan Mingguan.

### 3.13 Tarik saldo
- Butuh dokumen lengkap. Rekening tujuan **hanya rekening atas nama sendiri**, yaitu rekening dari dokumen.
- Minimal penarikan **Rp50.000**. Biaya penarikan **gratis**.
- Progres: **Dibuat → Diproses → Berhasil**.
- Teks dana tiba: "1–2 hari kerja setelah penarikan diproses".

**[KONFLIK]** Sheet "Diproses" bilang dana masuk "maksimal 1×24 jam", sedangkan Pusat bantuan bilang "1–2 hari kerja". Samakan.

### 3.14 Pesan & notifikasi
- Ada grup chat per aktivitas (pesan sistem masuk ke sini), pesan pribadi antar-teman (bisa dimatikan di Privasi), dan status "sudah dibaca" (bisa dimatikan).
- Jenis notifikasi (masing-masing bisa dimatikan): pengingat aktivitas (H-1 dan beberapa jam sebelum), kuota hampir penuh, rekomendasi, pesan baru, pengingat menulis jejak, balasan kreator, permintaan bergabung (penyelenggara), pembayaran.

### 3.15 Ajak lagi teman lama (penyelenggara)
Dari aktivitas yang sudah selesai, penyelenggara memilih peserta lama lalu mengirim undangan ke aktivitas baru. Tombolnya: "Kirim ke N teman".

### 3.16 Wizard membuat aktivitas (Ajak)
Ada 11 langkah. Tombol Lanjut ditolak dengan pesan berikut kalau syaratnya belum terpenuhi:

| # | Langkah | Validasi |
|---|---|---|
| 1 | Kategori | "Pilih kategori" |
| 2 | Judul | "Isi judul aktivitas" |
| 3 | Cerita (deskripsi) | — |
| 4 | Foto | "Tambahkan minimal 3 foto" |
| 5 | Lokasi (pin di peta, bisa pakai lokasi saat ini; kalau gagal, pin ke pusat peta) | "Tentukan lokasi" |
| 6 | Tanggal (boleh lebih dari satu) | "Tentukan tanggal" |
| 7 | Jam mulai–selesai | "Jam selesai harus setelah jam mulai" |
| 8 | Kuota per tanggal | "Isi kuota teman" |
| 9 | Termasuk | — |
| 10 | Biaya (Gratis/Berbayar) | Berbayar tanpa angka: "Isi biaya aktivitas" |
| 11 | Pratinjau | — |

- Draf tersimpan otomatis (daftar DRAFTS).
- Mode edit memakai editor per bagian, tidak memakai wizard.
- **[KONFLIK]** Langkah 11 di prototipe memakai teks "Siap diterbitkan!" / "diterbitkan". Ini melanggar aturanmu sendiri ("diperbarui/dibuat"). Sebaiknya diganti, misalnya "Siap dibuat!" dan "Cek lagi sebelum dibuat".

---

## 4. Peta navigasi

### 4.1 Mode Diajak (peserta): navigasi bawah 5 tab
```
Beranda ─ Favorit ─ Agenda ─ Pesan ─ Profil
```
**Beranda**
- Kartu aktivitas per rak/kategori, filter kategori, dan pencarian.
- → **Jelajah (peta)**: pin aktivitas, pencarian, filter (sheet); kartu pratinjau → Detail.
- → **Detail aktivitas**: foto (galeri layar penuh), info, peta lokasi, termasuk, penyelenggara (→ Profil publik), Jejak (semua jejak dan filter bintang), Favorit (hati).
  - → **Checkout** (Cek dulu → Cara bayar → Bayar / Siap ikut?) → Menunggu bayar → **Tag (tiket)**.

**Favorit**
- Daftar aktivitas yang disimpan. Kosong → tombol ke Beranda.

**Agenda**: 2 tab, **Tag** dan **Jejak**
- Tag: aktivitas aktif dan selesai, beserta progres (3.7). Aksi: Lihat tag, Detail, Batalkan ikut (sheet), Check-in (pindai QR).
- Jejak: aktivitas selesai → Tulis/Ubah jejak (sheet).

**Pesan**
- Daftar percakapan (grup aktivitas dan pribadi) dan notifikasi → **Thread chat**.

**Profil**
- Kepala profil → **Profilmu** (form edit: foto, nama, tentang, minat).
- → **Profil publik** (orang lain atau diri sendiri): aktivitas diikuti, jejak, salin tautan, laporkan.
- Baris menu:
  - Favorit, Tag (pintasan);
  - **Ajak** (masuk mode penyelenggara);
  - **Dokumen**;
  - **Dompet / Metode pembayaran** (tambah e-wallet, kartu; jadikan utama; hapus);
  - Preferensi: **Notifikasi**, **Bahasa & terjemahan**, **Privasi**;
  - **Pusat bantuan** (topik, lihat Lampiran A), Kebijakan Privasi, Syarat;
  - **Keluar**.
- **[CATATAN]** Ada juga "Mode pengguna baru" (switch untuk menguji data kosong). Ini alat uji, jangan dibawa.

### 4.2 Mode Ajak (penyelenggara)
Masuk dari Profil › Ajak. Tombol di kanan atas kembali ke mode Diajak.
- **Beranda Ajak / Kelola**: daftar aktivitasku dengan status (3.1), tombol + (buat baru).
  - → **Wizard buat aktivitas** (3.16).
  - → **Kelola aktivitas**:
    - Ubah (editor per bagian + Pengaturan lanjutan 2.5), Jeda/Lanjutkan, Batalkan (sheet konfirmasi).
    - **Peserta**: tab Nunggu / Diterima / Hadir / Batal; Terima/Tolak, Terima semua, Tandai hadir semua; → profil peserta.
    - QR check-in.
    - Ajak lagi teman lama (sheet).
    - Kabari peserta / chat grup.
- **Hari ini**: aktivitas yang berlangsung hari ini, jendela check-in, jumlah Nunggu/Diterima/Hadir, linimasa.
- **Pendapatan**: ringkasan, riwayat Harian/Mingguan, rincian per aktivitas dan per peserta (3.12).
- **Dompet**: saldo, → **Tarik** (sheet) → Diproses → **Rincian penarikan**; riwayat penarikan.
- **Dokumen**: KTP dan rekening (2.6). Diminta lewat gerbang saat berbayar atau saat tarik saldo.
- **Jejak masuk**: daftar ulasan dan balas.

### 4.3 Aturan navigasi (selaras dengan desain v2)
- Halaman turunan masuk dari kanan, dengan tombol kembali "<" dan BackHandler. Halaman yang padat dipecah jadi sub-halaman, jangan dijejalkan.
- Bottom sheet hanya untuk aksi ringan: konfirmasi batal, filter, pilih metode, tarik saldo, tulis jejak.
- Tidak ada yang hilang dari daftar setelah aksi. Contoh: peserta yang diterima pindah tab, tidak lenyap. Pesanan yang dibatalkan tetap tampil dengan status Batal.
- Teks di aplikasi memakai kata "dibuat/diperbarui", bukan "diterbitkan/published".

---

## 5. Data contoh prototipe [CATATAN]
Delapan aktivitas contoh (Fun Run Pagi Ayodya 5K, Yoga Sunrise, Futsal, Hiking Bukit Pinus, Mabar E-Sport, Piknik & Sketsa (gratis), Jogging Senayan, Lari Malam Kemayoran). Akun contoh menyelenggarakan id 1, 7, 8. Jam simulasi tetap di 18 Des 2026. Tombol "Simulasikan langkah berikutnya" hanya untuk demo. Semua ini **tidak** dibawa ke Android, kecuali sebagai data dummy saat pengembangan.

## 6. Masalah terbuka (perlu keputusanmu)
1. Batas waktu bayar: 15 menit atau 24 jam untuk VA? (3.3)
2. Waktu dana tarik tiba: 1×24 jam atau 1–2 hari kerja? (3.13)
3. Teks "Siap diterbitkan!" di wizard diganti? (3.16)
4. Bug tanggal invoice di prototipe (tercetak 12 Des padahal tanggal aktivitas 19 Des). Pastikan di Android tanggal invoice = tanggal bayar, dan tanggal aktivitas = tanggal sesi terpilih.
5. Filter bintang di daftar Jejak: dipertahankan atau dihapus (seperti chip filter Peserta)?
6. Warna brand final: hijau #31A645 (sementara) atau ungu #6D28D9 / #7C3AED?

---

## Lampiran A — Teks Pusat bantuan (sumber aturan, salinan dari prototipe)

### Untuk peserta
**Mendaftar dan konfirmasi**: Ada aktivitas yang langsung menerima pendaftar. Ada juga yang memakai persetujuan, jadi pendaftaranmu menunggu diterima penyelenggara. Permintaan yang tidak dijawab dalam 24 jam, atau sampai aktivitas dimulai, batal otomatis. Dananya kembali penuh.

**Pembayaran**: QRIS: scan kodenya dari aplikasi e-wallet atau m-banking apa pun. E-wallet: setujui pembayaran di aplikasi e-wallet di teleponmu. Transfer bank: buka m-banking atau ATM, pilih Transfer lalu Virtual Account, dan masukkan nomornya. Nomor dibuat saat kamu membayar dan berlaku 24 jam. Harga dan biaya layanan tampil sebelum kamu membayar. Metode bisa diganti sebelum menekan Bayar.

**Pengembalian dana**: Dana kembali penuh ke metode pembayaranmu dalam 1×24 jam jika pendaftaran ditolak, tidak dijawab sampai batas waktu, aktivitas dibatalkan, atau kamu memilih refund saat jadwal diubah. Batal sendiri paling lambat H-2: dana kembali penuh. Lewat dari itu dana tidak dikembalikan dan kamu dianggap tidak hadir.

**Check-in**: Check-in dibuka sebelum aktivitas mulai dan tetap terbuka sampai aktivitas selesai. Pindai QR penyelenggara di lokasi. Yang tidak check-in tercatat tidak hadir.

**Jejak**: Jejak bisa ditulis setelah aktivitas selesai, jika kamu tercatat hadir. Jejak membantu teman lain memilih aktivitas.

**Melaporkan masalah**: Laporkan paling lambat 24 jam setelah aktivitas selesai. Dana aktivitas ditahan sampai laporan selesai diperiksa.

### Untuk penyelenggara
**Konfirmasi pendaftaran**: Jika persetujuan pendaftaran aktif, kamu menerima dulu setiap permintaan di halaman Peserta. Permintaan yang tidak dikonfirmasi dalam 24 jam, atau sampai aktivitas dimulai, batal otomatis dan dana kembali penuh ke peserta.

**Mengubah aktivitas**: Kabari peserta yang sudah terdaftar jika waktu, tempat, atau harga berubah. Jika sudah ada peserta, jadwal hanya bisa dimajukan paling cepat 3 hari dari sekarang. Mengundur jadwal bisa kapan saja. Tiap peserta bisa memilih ikut jadwal baru atau refund. Mengubah ke gratis tidak mengembalikan dana peserta secara otomatis.

**Membatalkan aktivitas**: Semua peserta dikabari otomatis dan mendapat pengembalian dana penuh. Pendaftaran ditutup dan aktivitas tidak bisa dibuka lagi. Jika jumlah minimal peserta tidak tercapai, aktivitas bisa batal otomatis sesuai pengaturanmu.

**Pendapatan**: Pendapatan dipotong biaya layanan 10%. Pendapatan tercatat sejak peserta diterima, hadir atau tidak. Dana cair ke saldo 24 jam setelah aktivitas selesai. Jika check-in di bawah 30% setelah jadwal diubah, dana ditinjau dulu sebelum cair. Peserta yang ditolak, belum dikonfirmasi, atau dilaporkan tidak dihitung.

**Tarik saldo**: Saldo hanya bisa ditarik ke rekening atas namamu. Dana tiba 1–2 hari kerja setelah penarikan diproses.

**Dokumen**: KTP dan buku tabungan wajib untuk aktivitas berbayar dan tarik saldo. Aktivitas berbayar dijeda sampai dokumen lengkap. Nama pemilik rekening harus sama dengan nama di KTP. Pastikan foto dokumen jelas dan tidak buram.

**Check-in peserta**: Tunjukkan QR check-in ke peserta. Mereka memindainya dari tag di aplikasi. Kamu bisa menandai hadir semua peserta yang diterima sekaligus, untuk yang lupa membuka aplikasi.

**Pengaturan aktivitas**: Kuota tiap tanggal bisa berbeda. Semua tanggal tampil di satu halaman detail. Untuk edisi yang berbeda, buat aktivitas baru. Label menjelaskan aktivitas dan ikut dicari. Template menyimpan pengaturan untuk ajakan berikutnya. Batas dan antrean mengatur waktu tutup pendaftaran dan daftar tunggu. Formulir mengatur data yang diisi teman saat bergabung. Staf bisa membantu check-in dan mengelola peserta. Lokasi yang tepat membuat titik kumpul terlihat di peta sebelum teman bergabung. Mesin pencarian bisa menampilkan aktivitasmu jika diizinkan.

### Akun
**Notifikasi**: Pengingat aktivitas dikirim sehari dan beberapa jam sebelum mulai. Kabar lain: kuota hampir penuh, rekomendasi aktivitas, pesan baru, pengingat menulis jejak, balasan kreator, permintaan bergabung, dan pembayaran.

**Privasi**: Status sudah dibaca memberi tahu pengirim kapan pesannya kamu baca. Teman dari aktivitas yang sama bisa mengirim pesan jika diizinkan. Aktivitas yang kamu ikuti dan jejak yang kamu tulis bisa tampil di profilmu.

**Bahasa dan terjemahan**: Bahasa aplikasi mengikuti pengaturan perangkat. Terjemahan otomatis menerjemahkan jejak, deskripsi aktivitas, dan pesan. Bahasa yang kamu kuasai tidak diterjemahkan.

**Metode pembayaran**: Metode utama terpilih otomatis saat membayar. Nomor kartu tidak disimpan penuh, hanya 4 digit terakhir. Memutuskan e-wallet atau menghapus kartu membuang datanya dari akunmu.
