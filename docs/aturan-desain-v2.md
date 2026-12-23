# Aturan Keras Desain & Token Konsistensi — Diajak (v2)

Dokumen ini adalah **satu-satunya sumber kebenaran** untuk seluruh layar, komponen, dan pembaruan kode.
Aturan main: Tidak ada angka, ukuran, atau warna di luar blok token ini. Komponen baru dibuat hanya setelah seluruh nilainya punya token.

## 0. Tentang Produk (Diajak)
Marketplace aktivitas dan komunitas dengan 3 pilar:
- **Ajak**: pengguna membuat aktivitas.
- **Diajak**: pengguna lain mengikuti aktivitas.
- **Jejak**: setelah mengikuti aktivitas, pengguna membuat ulasan teks, foto, dan linimasa pin di peta.

## 1. Aturan Keras Implementasi (Android / Jetpack Compose)
- Dilarang keras mengimpor `androidx.compose.material3.*` dan `androidx.compose.material.icons.*`.
- Hanya gunakan `androidx.compose.ui.*`, `androidx.compose.foundation.*`, dan `androidx.compose.runtime.*` (plus `animation`, `lifecycle`, `activity.compose`).
- Dilarang memakai komponen bawaan M3: `Scaffold`, `Card`, `Button`, `IconButton`, `TextField`, `OutlinedTextField`, `NavigationBar`, `TopAppBar`, `ModalBottomSheet`, `AlertDialog`, `Snackbar`, `Switch`, `Checkbox`, `RadioButton`, `Chip`, `Divider`, `Surface`.
- Semua komponen dibuat sendiri dari `Box`, `Row`, `Column`, `BasicText`, `BasicTextField`, `Canvas`, dan `Modifier`.
- **Tema terang saja (Light Only)**. Tanpa warna dinamis (Material You). Tanpa mode gelap otomatis.
- **Tanpa shadow** (`elevation = 0.dp`) dan **tanpa ripple** (`indication = null`).

## 2. Prinsip Layout: Elevated Tanpa Shadow
- **Halaman depan / eksplorasi** (Beranda, Aktivitas, Help Center, Detail):
  - Background: `#FFFFFF` (`surface_white`)
  - Pemisah item: garis `1.dp` `#EBEBEB` (`gray_border`)
  - Area menjorok (search bar, input, kotak info): `#F6F7F8` (`gray_surface`)
  - Kontrol/chip nonaktif: `#FFFFFF` + border `1.dp` `#EBEBEB`
- **Halaman administrasi / profil / keamanan / form / pembayaran**:
  - Background: `#F6F7F8` (`gray_surface`)
  - Kontainer putih: `#FFFFFF` (+ border opsional `1.dp` `#EBEBEB`) -> tampak timbul tanpa shadow.
  - Kotak info menjorok di dalam kontainer putih: `#F6F7F8` (`gray_surface`).

## 3. Palet Warna (Terkunci)
### 5 Token Netral (Audit-friendly — dilarang menambah abu-abu lain)
- `surface_white` = `#FFFFFF` -> background halaman depan, kontainer putih, bottom bar, sheet
- `gray_surface` = `#F6F7F8` -> background halaman admin/form/bayar & elemen menjorok (search, input, callout)
- `gray_border` = `#EBEBEB` -> divider `1.dp`, border kontainer, border tombol/chip nonaktif
- `gray_text` = `#676767` -> teks sekunder/penjelas, placeholder, ikon pencarian/nonaktif, nav nonaktif
- `text_primary` = `#1C1C1C` -> teks utama, judul, angka penting, ikon aktif netral

### Slot Brand & Semantik (Wajib hemat — maksimal <= 5% area layar)
- ~85% layar wajib netral, ~10% warna alami dari foto & maskot, <= 5% warna brand (hanya CTA utama, tab/chip aktif, link penting, pin utama).
- `brand_primary` = `#31A645` (SEMENTARA — opsi kuat untuk Diajak: Ungu `#6D28D9` / `#7C3AED` agar unik dari Gojek/Grab & serasi dengan maskot `IMG_7112`)
- `brand_soft` = `#EAF7EC` (SEMENTARA — jika ungu: `#F3EEFF`)
- `brand_border` = `#BFE3C5` (SEMENTARA — jika ungu: `#DDD0FF`)
- `danger_accent` = `#E54848` -> diskon, error, favorit aktif
- `warning_accent` = `#F7A928` -> bintang rating, peringatan

## 4. Tipografi (Plus Jakarta Sans — 5 File `.ttf` Statis Asli)
Wajib menggunakan 5 file `.ttf` statis terpisah (`400`, `500`, `600`, `700`, `800`), bukan 1 file Regular.
- `heroTitle` = `26.sp`, ExtraBold (800), lineHeight `32.sp`, tracking `-0.5.sp`
- `displayPrice` = `22.sp`, ExtraBold (800), lineHeight `28.sp`, tracking `-0.4.sp`
- `screenTitle` = `21.sp`, ExtraBold (800), lineHeight `27.sp`, tracking `-0.4.sp`
- `sectionTitle` = `18.sp`, Bold (700), lineHeight `24.sp`, tracking `-0.3.sp`
- `cardTitle` = `16.sp`, Bold (700), lineHeight `22.sp`, tracking `-0.2.sp`
- `priceInline` = `15.sp`, ExtraBold (800), lineHeight `20.sp`, tracking `-0.2.sp`
- `body` = `14.sp`, Regular (400), lineHeight `21.sp`
- `bodyMuted` = `13.sp`, Medium (500), lineHeight `18.sp`, warna `#676767`
- `buttonLabel` = `14.5.sp`, Bold (700), lineHeight `18.sp`, tracking `-0.1.sp`
- `chipLabel` = `13.sp`, SemiBold (600), lineHeight `16.sp`
- `caption` = `12.sp`, SemiBold (600), lineHeight `15.sp`

## 5. Spacing, Margin & Rhythm Vertikal (Grid 4.dp — Anti-Renggang)
Atur jarak melalui `Arrangement.spacedBy(...)` pada container induk (jangan `Spacer`/padding bawah acak per elemen) agar layout otomatis rapat saat item ditambah/dihapus. Divider `1.dp` `#EBEBEB` hanya dirender di antara item (`index < lastIndex`).
- `screen_margin` = `16.dp` (margin kiri/kanan & horizontal carousel)
- `header_height` = `56.dp` (di bawah `statusBarsPadding()`)
- `header_to_content` = `16.dp` (header -> konten pertama)
- `header_to_control` = `12.dp` (header -> search/tab; lalu control -> konten `16.dp`)
- `section_gap` = `24.dp` (antar section besar)
- `title_to_subtitle` = `4.dp`
- `section_header_to_content` = `12.dp` (judul/subjudul section -> konten pertama)
- `element_gap_lg` = `12.dp` (antar blok / antar item terpisah & carousel)
- `element_gap_sm` = `8.dp` (antar elemen berpasangan)
- `element_gap_xs` = `4.dp` (jarak mikro)
- `grid_col_gap` = `12.dp` | `grid_row_gap` = `16.dp`
- `bottom_safe_plain` = `24.dp` (+ `navigationBarsPadding()`)
- `bottom_safe_floating` = `96.dp` (jika ada floating bar/cart)

## 6. Ukuran Kontrol, Ikon, Avatar, Border & Radius
- Tinggi kontrol: `h_sm` = `32.dp`, `h_md` = `40.dp`, `h_lg` = `48.dp` (touch target min `48.dp`).
- Ikon: `ikon_sm` = `16.dp`, `ikon_md` = `20.dp`, `ikon_lg` = `24.dp`.
- Avatar & foto kecil: `avatar_sm` = `24.dp`, `avatar_md` = `40.dp`, `foto_sm` = `80.dp`.
- Garis/border: `border_1` = `1.dp` (utama), `border_2` = `2.dp` (fokus/selected tegas).
- Radius (6 tingkat): `radius_pill` = `999.dp`, `radius_sheet` = `24.dp`, `radius_card_lg` = `20.dp`, `radius_card_md` = `16.dp`, `radius_inner` = `12.dp`, `radius_badge_sm` = `6.dp`.

## 7. Keadaan, Varian Kontrol & Gerak
- Tanpa ripple. Efek tekan: skala mengecil ke **`0.97f`** selama **`100 ms`** (`tween(100)`).
- Disabled opacity: `0.40f`.
- Transisi halaman: `280 ms` (geser dari kanan ke kiri).
- Varian tombol: `utama`, `lembut`, `garis`, `teks` dalam ukuran `s` (`32.dp`), `m` (`40.dp`), `l` (`48.dp`), opsi `penuh` (`100%`).
- State chip: nonaktif (`#FFFFFF` + border `1.dp #EBEBEB`), aktif (`brand_soft` + border `1.dp brand_primary` atau fill `brand_primary`), disabled (`0.40f`).

## 8. Aturan Kartu
Ditunda sementara (model kartu menyesuaikan kebutuhan tiap halaman), namun tetap wajib: **tanpa shadow**, memakai `#FFFFFF` di atas `#F6F7F8` atau border `1.dp #EBEBEB` di atas `#FFFFFF`.

## 9. Ikonografi, Aset & Sub-Halaman
- **Jangan pelit menambahkan ikon**: ambil dan konversi seperlunya dari pustaka **`icon.zip`** di root proyek menjadi Vector Drawable `.xml` di `app/src/main/res/drawable/`.
- **Ilustrasi & maskot**: ambil seperlunya dari **`ilustrasi.zip`** di root proyek dan konversi ke PNG/WebP transparan di `app/src/main/res/drawable/`.
- **Jangan menumpuk di satu halaman — jangan pelit membuat sub-halaman**: pisahkan detail, daftar penuh, pencarian mendalam, form, dan pengaturan ke **sub-halaman yang bergeser dari kanan (`280 ms`)** lengkap dengan tombol kembali `<` dan `BackHandler`.
- **Bottom sheet** hanya dipakai untuk aksi ringan dan cepat (pilihan singkat, konfirmasi sederhana, filter ringkas).