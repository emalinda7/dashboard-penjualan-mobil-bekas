# Dashboard Penjualan Mobil Bekas 2014–2015

Dashboard Power BI untuk menganalisis penjualan mobil bekas: merek apa yang paling laku, bagaimana tren penjualan bulanan, dan apakah mobil dijual di atas atau di bawah harga pasar.

![Dashboard](Dashboard_Penjualan_Mobil.png)

## Dataset
- Sumber: [Vehicle Sales Data – Kaggle](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data)
- ±550 ribu transaksi penjualan kendaraan di Amerika Serikat
- Kolom utama: merek, model, tipe body, transmisi, harga jual, harga pasar (MMR), tanggal jual

## Tools
- Power BI Desktop
- Power Query (data cleaning)
- DAX (measure)

## Proses
1. **Data cleaning (Power Query)**
   - Menghapus baris dengan merek atau harga jual kosong
   - Menyeragamkan penulisan merek dan tipe body (misal: "ford" → "Ford", "Bmw" → "BMW", "Chev Truck" → "Chevrolet")
   - Mengubah kolom tanggal dari teks panjang menjadi format Date
   - Mengisi nilai transmisi yang kosong dengan "Unknown"
2. **Measure DAX**: Total Penjualan, Jumlah Unit, Rata-rata Harga, Selisih vs Harga Pasar
3. **Visualisasi**: KPI card, Top 10 merek, tren bulanan, komposisi tipe body, slicer tahun mobil dan transmisi

## Insight
1. **Ford merek terlaris** dengan ±94 ribu unit, hampir 1,5× Chevrolet di posisi kedua.
2. **Sedan (53%) dan SUV (32%) mendominasi**, sekitar 85% dari unit pada 5 tipe body teratas.
3. **Harga jual mendekati harga pasar.** Total selisih –$87 juta, atau rata-rata ±$160 per unit (±1% dari rata-rata harga $14 ribu).
4. **Penjualan memuncak pada Jan–Feb 2015**, lalu turun tajam di Maret–April. Sebagian besar data berada di rentang Des 2014–Jul 2015, sehingga tren tahunan belum dapat disimpulkan.

## File
- `Dashboard Penjualan Mobil Bekas.pbix`: file Power BI (buka dengan Power BI Desktop)
- `Dashboard_Penjualan_Mobil.png`: screenshot dashboard
