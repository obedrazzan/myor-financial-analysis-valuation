# Analisis dan Valuasi PT Mayora Indah Tbk (MYOR)

Dua proyek Excel tentang satu perusahaan makanan dan minuman yang tercatat di Bursa Efek Indonesia:

1. **Analisis rasio** laporan keuangan 2021–2025: bagaimana kinerja Mayora, dan apa penyebabnya?
2. **Valuasi DCF**: berapa nilai wajar sahamnya, dan asumsi mana yang paling menentukan?

## Ringkasan hasil

- Penjualan naik 39% dari 2021 ke 2025, tetapi laba bersih turun dua tahun berturut-turut sejak 2023.
- Penyebab utamanya biaya produksi, yang naik dari 73,3% menjadi 78,0% penjualan (2023–2025).
- Nilai wajar menurut model adalah **Rp1.855** per saham, 24% di atas harga Rp1.495 (dilihat 26 Desember 2026).
- Hasil itu bergantung pada pemulihan margin laba usaha dari 9,6% ke 11,5%. Jika margin tetap 9,6%, nilai wajarnya sekitar Rp1.461, sedikit di bawah harga pasar.

## Isi repositori

| File | Isi |
|---|---|
| `Proyek1_Analisis_Rasio_MYOR.xlsx` | 33 rasio, analisis vertikal, horizontal, tren, dan DuPont |
| `Proyek2_Valuasi_FCFF_MYOR.xlsx` | Model DCF 10 tahun, biaya modal, dan skenario |
| `Proyek1_Analisis_Rasio_MYOR.pdf`, `Proyek2_Valuasi_FCFF_MYOR.pdf` | Isi yang sama, bisa dibaca langsung di GitHub |

File Excel perlu diunduh dulu supaya grafik dan rumusnya terlihat.

## Proyek 1: Analisis rasio

![Empat grafik utama Proyek 1](Grafik_Proyek1.png)

| Rasio | 2021 | 2023 | 2025 |
|---|---|---|---|
| Margin laba kotor | 24,8% | 26,7% | 22,0% |
| Margin laba usaha | 6,4% | 13,7% | 9,6% |
| Laba atas ekuitas pemilik | 10,7% | 21,2% | 15,8% |
| Hari persediaan | 53 | 56 | 73 |
| Utang berbunga ÷ ekuitas | 0,45x | 0,28x | 0,46x |

Laba atas ekuitas turun terutama karena margin laba, bukan karena perubahan utang. Utang masih terkendali: laba usaha 2025 menutup beban bunga 6,3 kali.

## Proyek 2: Valuasi DCF

Model memproyeksikan arus kas bebas (FCFF) selama 10 tahun, lalu mendiskontokannya dengan biaya modal.

| Asumsi utama | Nilai |
|---|---|
| Pertumbuhan penjualan 2026 | 4,0% |
| Pertumbuhan penjualan 2027–2030 | 6,6% per tahun |
| Margin laba usaha | 11,5% |
| Risk-free rate | 6,4% |
| Beta | 0,57 |
| Biaya modal (WACC) | 9,3%, naik ke 10,6% di tahun terminal |
| Pertumbuhan jangka panjang | 5,0% |

**Skenario risk-free dan beta** (margin 11,5%)

| Risk-free | Beta | Nilai wajar | Dibanding harga |
|---|---|---|---|
| 8,0% | 0,80 | Rp1.447 | -3% |
| 8,0% | 0,57 | Rp1.550 | +4% |
| 6,4% | 0,80 | Rp1.729 | +16% |
| **6,4%** | **0,57** | **Rp1.855** | **+24%** |

**Skenario margin laba usaha** (risk-free 6,4%, beta 0,57)

| Margin | Nilai wajar | Dibanding harga |
|---|---|---|
| 9,6% (tetap seperti 2025) | Rp1.461 | -2% |
| 10,0% | Rp1.540 | +3% |
| 10,5% | Rp1.645 | +10% |
| 11,0% | Rp1.750 | +17% |
| **11,5%** | **Rp1.855** | **+24%** |

Aturan model menyebut "Beli" jika nilai wajar lebih dari 15% di atas harga. Batas itu tercapai jika margin minimal sekitar 10,9%.

## Keterbatasan

- Tanggal valuasi 31 Desember 2025, sedangkan harga saham dari Desember 2026.
- Beta 0,57 sudah disesuaikan dengan metode Blume. IHSG hanya menjelaskan sekitar 7% gerakan saham MYOR, jadi angkanya tidak pasti.
- Pembanding industri memakai perusahaan makanan Amerika Serikat.
- Sebagian rasio tahun 2021 kosong karena membutuhkan data 2020.

## Referensi

- Struktur Proyek 1 diadaptasi dari [template analisis rasio Asian Paints](https://www.wallstreetmojo.com/ratio-analysis-excel-template-asian-paints/), WallStreetMojo.
- Struktur Proyek 2 diadaptasi dari model `fcffsimpleginzu` karya [Aswath Damodaran](https://pages.stern.nyu.edu/~adamodar/), NYU Stern.
- Data keuangan: laporan tahunan PT Mayora Indah Tbk 2021, 2023, dan 2025.
- [Premi risiko](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/ctryprem.html) dan [biaya modal industri](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/wacc.html): Damodaran, Januari 2026.
- Kinerja 9 bulan 2026: [Kontan, 17 Desember 2026](https://investasi.kontan.co.id/news/bahan-baku-dan-promosi-jadi-tantangan-mayora-indah-bagaimana-prospek-saham-myor).
- Harga saham: [Ajaib](https://ajaib.co.id/saham/aset/MYOR).
- Dikerjakan dengan bantuan AI (Claude) untuk penyusunan model dan format.

Proyek ini dibuat untuk tujuan belajar, bukan rekomendasi investasi.
