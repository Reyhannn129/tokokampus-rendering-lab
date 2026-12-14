# ADR-001: Pemilihan Strategi Rendering Modern

**Tanggal:** 2026-12-15  
**Penyusun:** [Reyhan] ([60900124096])  
**Proyek / Repositori:** [https://github.com/Reyhannn129/tokokampus-rendering-lab.git]

## 1. Context (Konteks & Permasalahan)

### Ringkasan Kebutuhan Aplikasi
- **Jenis Aplikasi:** E-Commerce Kampus (*TokoKampus*)
- **Kebutuhan SEO:** **Tinggi** pada halaman publik (katalog produk, panduan belanja, dan halaman *flash sale*) agar mudah ditemukan melalui mesin pencari.
- **Karakteristik Data:** Campuran — informasi kebijakan/garansi bersifat **statis**, katalog produk berubah **periodik** (menit), sementara stok *flash sale* dan ulasan bersifat **dinamis/*real-time***.

### Temuan Baseline Profiling (Kondisi Awal)
*(Detail metrik dan tangkapan layar tersedia pada `./baseline-profiling/laporan-profiling.md`)*

| Halaman / Rute | Strategi Awal | LCP | TBT | CLS | TTFB | Hambatan Utama (Bottleneck) |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `/baseline-csr` | CSR (Unoptimized) | 0.8 s | 80 ms | 0.121 | 180.89 ms | Banner promo terlambat memicu CLS `0.121`; *Long Task* `223.18 ms` saat interaksi; konten produk menunggu `products?delay=1500`. |

## 2. Decision (Keputusan Arsitektur)

Kami memutuskan untuk menerapkan pendekatan **hybrid rendering** pada aplikasi TokoKampus dengan pemetaan sebagai berikut:

| Halaman / Rute | Strategi Terpilih | Teknik Pendukung (Caching / Streaming / Hydration) |
| :--- | :--- | :--- |
| `/ssg` (Panduan & Garansi) | **SSG** (`force-static`) | CDN Edge Caching, HTML statis saat *build-time*. |
| `/isr` (Katalog Produk) | **ISR** (`revalidate = 30`) | `s-maxage=30, stale-while-revalidate` + *On-Demand Revalidation* saat katalog diubah admin. |
| `/ssr` (Flash Sale & Stok Live) | **SSR** (`force-dynamic`) | Render penuh di server per *request* agar stok selalu akurat. |
| `/streaming` (Detail Produk & Ulasan) | **SSR + Streaming** | *HTML Streaming* dengan `React Suspense` agar konten utama tampil instan sementara ulasan lambat menyusul. |
| Fitur Keranjang / Interaksi Klien | **CSR** (Terkontrol) | *Code splitting* dan pemecahan komputasi berat agar tidak memicu *Long Task* > 50 ms. |

## 3. Justification (Justifikasi Metrik & Arsitektur)

### Halaman `/ssg` (Panduan Belanja & Kebijakan Garansi) menggunakan SSG:
- **Alasan Performa:** Menghasilkan TTFB tercepat (`167.58 ms`) karena HTML sudah tersedia tanpa komputasi server saat *runtime*.
- **Alasan Bisnis/SEO:** Konten jarang berubah namun perlu indeksasi SEO yang baik.

### Halaman `/isr` (Katalog Produk) menggunakan ISR (`revalidate = 30`):
- **Alasan Performa:** Berdasarkan hasil pengujian, `/isr` mencapai skor Performance `98`, SEO `100`, `CLS = 0`, dan TTFB `280.91 ms`, menghilangkan masalah pergeseran tata letak (`0.121`) pada `/baseline-csr`.
- **Alasan Bisnis/SEO:** HTML katalog langsung terbaca mesin pencari dan data harga/katalog tetap diperbarui secara periodik tanpa membebani server di setiap *request*.

### Halaman `/ssr` (Flash Sale) & `/streaming` menggunakan SSR / Streaming:
- **Alasan Performa:** SSR murni memiliki TTFB tinggi (`971.73 ms`); untuk halaman yang memiliki komponen lambat seperti ulasan, *Streaming* dengan React Suspense menjaga agar konten utama langsung tampil tanpa menunggu komponen ulasan selesai dimuat.
- **Alasan Bisnis/SEO:** Menjamin akurasi stok *real-time* pada momen *flash sale* sekaligus mempertahankan SEO.

## 4. Consequences (Konsekuensi & Mitigasi)

### Dampak Positif
- Stabilitas visual membaik signifikan (`CLS` turun dari `0.121` menjadi `0` pada `/isr`).
- Beban server berkurang karena halaman informasi statis dan katalog tidak dirender ulang pada setiap permintaan pengguna.
- Kualitas SEO meningkat karena seluruh halaman publik sudah mengirimkan HTML lengkap dari server.

### Dampak Negatif (Trade-off) & Rencana Mitigasi
- **Risiko 1:** Pada halaman `/isr`, pengguna pertama yang mengakses setelah masa *cache* 30 detik habis masih melihat versi *stale* sebelum regenerasi latar belakang selesai.
  - **Mitigasi:** Menerapkan *On-Demand Revalidation* (`revalidatePath` / `revalidateTag`) saat admin memperbarui stok atau harga di *database*.
- **Risiko 2:** Halaman `/ssr` tetap memiliki TTFB tinggi (`971.73 ms`) dan beban server meningkat saat lonjakan trafik.
  - **Mitigasi:** Membatasi penggunaan `force-dynamic` hanya pada data stok kritis, serta memanfaatkan *Streaming* (`Suspense`) dan optimasi *query* *database*.
- **Risiko 3:** Eksekusi JavaScript sinkron pada komponen klien (seperti tombol keranjang) berisiko memicu *Long Task* (`223.18 ms`).
  - **Mitigasi:** Memindahkan komputasi berat keluar dari *event handler* sinkron (menggunakan *debouncing*, *Web Worker*, atau memecah tugas) agar INP tetap di bawah 200 ms.

## 5. Referensi & Lampiran
- **Matriks Perbandingan:** [./matriks-perbandingan.md](./matriks-perbandingan.md)
- **Hasil Baseline Profiling:** [./baseline-profiling/laporan-profiling.md](./baseline-profiling/laporan-profiling.md)