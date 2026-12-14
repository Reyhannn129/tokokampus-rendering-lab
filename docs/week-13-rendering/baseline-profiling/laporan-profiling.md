# Laporan Baseline Browser Profiling â€” Pekan 13

**Tanggal:** 2026-12-15  
**Penyusun:** [Reyhan] ([60900124096])  
**Rute yang Diuji:** `/baseline-csr` (Baseline) vs `/isr`, `/ssg`, `/ssr` (Pembanding)

## 1. Tabel Perbandingan Metrik Performa

| Rute | Strategi | Performance | SEO | FCP | LCP | TBT | CLS | TTFB |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `/baseline-csr` | CSR (Unoptimized) | 96 | 100 | 0.8 s | 0.8 s | 80 ms | 0.121 | 180.89 ms |
| `/isr` | ISR (`revalidate = 30`) | 98 | 100 | 1.1 s | 1.1 s | 160 ms | 0 | 280.91 ms |
| `/ssg` | SSG (`force-static`) | - | - | - | - | - | - | 167.58 ms |
| `/ssr` | SSR (`force-dynamic`) | - | - | - | - | - | - | 971.73 ms |

## 2. Lampiran Tangkapan Layar (Baseline `/baseline-csr`)

### A. Hasil Audit Lighthouse
![Lighthouse Baseline CSR](./lighthouse-baseline-csr.png)

### B. Flame Chart Tab Performance (Long Task)
![Performance Flame Chart CSR](./performance-flamechart-csr.png)
## 3. Identifikasi Bottleneck Utama & Penyebab Teknis

1. **Cumulative Layout Shift Tinggi (`CLS = 0.121`) pada `/baseline-csr`**
   - **Temuan:** Pada hasil audit Lighthouse Mobile, `/baseline-csr` mencatat nilai CLS sebesar `0.121` (status oranye/perlu perbaikan), sedangkan `/isr` mencatat `0`.
   - **Penyebab Teknis:** Banner promo muncul terlambat di sisi klien (~1,8 detik setelah muat awal) tanpa reservasi ruang/tinggi elemen terlebih dahulu, sehingga menggeser tata letak katalog produk di bawahnya.

2. **Long Task pada Main-Thread (`223.18 ms`) yang Mengganggu Interaktivitas (INP)**
   - **Temuan:** Pada rekaman tab Performance dengan *CPU 4x slowdown*, terdeteksi *Long Task* berdurasi `223.18 ms` (melewati ambang batas 50 ms) pada jalur *Main*.
   - **Penyebab Teknis:** Eksekusi skrip dan komputasi sinkron di sisi klien saat interaksi tombol `+ Tambah ke Keranjang` memblokir *main-thread*, sehingga browser tidak bisa merespons input pengguna secara instan.

3. **Ketergantungan Client-Side Fetch (`products?delay=1500`) & Trade-off TTFB SSR**
   - **Temuan:** Pada tab Network, HTML awal `/baseline-csr` hanya berisi *shell* halaman dan harus menunggu request API `products?delay=1500` selesai di browser. Sebaliknya, `/ssg` (`167.58 ms`) dan `/isr` (`280.91 ms`) langsung mengirim HTML utuh, sementara `/ssr` memiliki TTFB tertinggi (`971.73 ms`) karena merender ulang data di server setiap kali ada permintaan.


