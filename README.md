# indonesia-coffee-chain-pricing-analysis
Statistical analysis of 13,000 observations across 5 major Indonesian coffee chains (Tomoro, Kopi Kenangan, Fore, Point, Janji Jiwa) using R: EDA, Welch ANOVA, Multiple Linear Regression, Robust SE (HC3), and Price-Brand Interaction.

# Analisis Faktor Persaingan dan Strategi Harga terhadap Performa Bisnis Coffee Chain di Indonesia

Analisis statistik eksploratif dan inferensial terhadap **13.000 observasi dan 26 variabel** dari lima jaringan kedai kopi besar di Indonesia: **Tomoro Coffee**, **Kopi Kenangan**, **Fore Coffee**, **Point Coffee**, dan **Kopi Janji Jiwa**.

Proyek ini bertujuan memahami bagaimana perbedaan merek, strategi harga, diskon, kepadatan kompetitor, serta format gerai berhubungan dengan **volume penjualan harian (`daily_cups_sold`)** dan **margin operasional (`outlet_operating_margin_estimate_pct`)**.

---

## Ringkasan Temuan Utama

| Brand | Jumlah Data | Rata-rata Penjualan/Hari | Rata-rata Harga Bersih | Rata-rata Pendapatan/Hari | Estimasi Margin |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Tomoro Coffee | 4.011 | 798 cup | Rp9.457 | Rp7.440.609 | 25,1% |
| Kopi Kenangan | 3.510 | 583 cup | Rp16.997 | Rp9.853.852 | 30,8% |
| Point Coffee | 1.709 | 439 cup | Rp16.103 | Rp7.037.778 | 36,1% |
| Fore Coffee | 2.420 | 409 cup | Rp20.841 | Rp8.466.536 | 26,8% |
| Kopi Janji Jiwa | 1.350 | 370 cup | Rp16.048 | Rp5.904.101 | 35,9% |

* **Volume vs Margin:** Tomoro Coffee unggul pada volume penjualan berkat harga bersih termurah, namun mencatat margin operasional terendah (25,1%). Sebaliknya, Point Coffee (36,1%) dan Kopi Janji Jiwa (35,9%) unggul dalam efisiensi margin, sementara Kopi Kenangan memimpin pendapatan harian rata-rata (Rp9,85 juta/hari).
* **Sensitivitas Harga (Model Interaksi):** Penambahan efek interaksi *brand* × harga meningkatkan *Adjusted R-squared* dari 0,7794 menjadi **0,7865** (ANOVA, F = 143,7531, p < 0,05). Per kenaikan harga bersih Rp1.000:
  * **Tomoro Coffee:** -28,8 cup/hari (paling sensitif)
  * **Kopi Kenangan:** -16,6 cup/hari
  * **Point Coffee:** -16,1 cup/hari
  * **Kopi Janji Jiwa:** -15,2 cup/hari
  * **Fore Coffee:** -10,8 cup/hari (paling tahan kenaikan harga)
* **Diskon & Format Gerai terhadap Margin:** Model regresi margin operasional mencatat *Adjusted R-squared* sebesar **0,9398** (F = 13.537,43, p < 0,05). Diskon berhubungan negatif dengan margin (-0,35 poin persentase per 1% diskon), dan format gerai fisik seperti *Mall Kiosk* (-9,98%) serta *Office Tower Lobby* (-7,95%) memiliki margin lebih rendah dibandingkan *Cloud Kitchen*.
* **Kepadatan Kompetitor:** Menunjukkan hubungan positif kecil namun signifikan terhadap penjualan (+0,95 cup per tambahan kompetitor dalam radius 500 m, p < 0,05).

---

## Metodologi Statistik (R)

1. **Data Preprocessing:** Pengecekan *missing values* (0) dan duplikasi ID transaksi (0), serta konversi variabel kategorik ke `factor`.
2. **Exploratory Data Analysis (EDA):** Statistik deskriptif, *boxplot* penjualan antarbrand, *scatter plot* harga vs penjualan, dan *jitter plot* kepadatan kompetitor.
3. **Analisis Korelasi:** Matriks korelasi Spearman (`corrplot`).
4. **Uji Beda Antarbrand:** One-Way ANOVA, uji homogenitas Levene, uji normalitas Shapiro-Wilk, dilanjutkan **Welch ANOVA** dan uji lanjut **Games-Howell**.
5. **Pemodelan Regresi:**
   * Regresi Linear Berganda untuk `daily_cups_sold` (termasuk perbandingan model alternatif tanpa persentase diskon).
   * Regresi Linear Berganda untuk `outlet_operating_margin_estimate_pct`.
   * Uji Asumsi & Diagnostik: VIF, Breusch-Pagan, Normal Q-Q Plot, *Cook's distance* & *leverage*, serta **Robust Standard Error (HC3)**.
   * Analisis Interaksi (`coffee_brand * net_discounted_price_idr`) dan *simple slopes* (`emmeans::emtrends`).

---

## Package R yang Digunakan

`tidyverse`, `readr`, `janitor`, `psych`, `car`, `lmtest`, `sandwich`, `broom`, `corrplot`, `performance`, `effectsize`, `knitr`, `rstatix`, `emmeans`

---

## Catatan Metodologis

* Seluruh koefisien merepresentasikan hubungan asosiatif/bersyarat dalam data, bukan bukti kausalitas mutlak.
* Harga bersih (`net_discounted_price_idr`) terbentuk dari harga dasar dan diskon (`discount_voucher_pct`), sehingga interpretasi keduanya perlu mempertimbangkan keterkaitan matematis antarvariabel.

---

## Tautan Terkait

* **Laporan Lengkap (RPubs):** https://rpubs.com/safira_salsabila/analisis-strategi-harga-kopi-indonesia
* **Artikel Blog (Medium):** https://medium.com/@reynisfjaralumaemuhammad/perang-harga-kopi-kekinian-siapa-yang-paling-untung-dan-siapa-yang-paling-sensitif-diskon-c67e5814969d?sharedUserId=reynisfjaralumaemuhammad
* **Author:** Safira Khoirulanisa Salsabila
